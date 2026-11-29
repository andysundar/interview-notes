# TLS (Transport Layer Security): System Design Notes

> Goal: understand TLS well enough to design secure service-to-service and client-to-edge communication, reason about handshake latency, manage certificates at scale, and implement mTLS / zero-trust.
>
> Progression: **What TLS Provides → Crypto Building Blocks → TLS 1.3 Handshake → Resumption & 0-RTT → TLS 1.2 (for contrast) → Certificates & PKI → Validation & Revocation → Certificate Lifecycle at Scale → mTLS → Termination Patterns → Performance → Attacks & Hardening → Interview Q&A**

---

## 1. What TLS Provides

TLS sits between the transport (TCP, or inside QUIC) and the application (HTTP, gRPC, SMTP, Postgres, Kafka…).

| Property | Meaning | Mechanism |
|---|---|---|
| **Confidentiality** | Eavesdroppers can't read data | Symmetric encryption (AES-GCM, ChaCha20-Poly1305) |
| **Integrity** | Tampering is detected | AEAD authentication tags |
| **Authentication** | You're talking to the real server (and optionally client) | Certificates + digital signatures |
| **Forward secrecy** | Stealing the server's private key later can't decrypt past traffic | Ephemeral (EC)DHE key exchange |

### What TLS does NOT provide
- **Authorization** — TLS proves *who* the peer is; your app decides *what* they may do.
- **Protection at endpoints** — data is plaintext after termination (on the LB, in memory, in logs).
- **Hiding metadata completely** — IPs, timing, sizes, and (without ECH) the server name (SNI) are visible.
- **Non-repudiation of messages** — session keys are shared; either side could have produced a record.

### Versions
| Version | Status |
|---|---|
| SSL 2.0 / 3.0 | Broken — disabled everywhere (POODLE etc.) |
| TLS 1.0 / 1.1 | **Deprecated (RFC 8996, 2021)** — browsers removed support |
| **TLS 1.2** (2008, RFC 5246) | Still widely used; secure only with modern cipher suites |
| **TLS 1.3** (2018, RFC 8446) | Current standard: faster, simpler, safer. Mandatory inside QUIC |

> "SSL" is still used colloquially ("SSL certificate", "SSL offload") — it means TLS.

---

## 2. Cryptographic Building Blocks

| Primitive | Role in TLS | Examples |
|---|---|---|
| **Asymmetric key exchange** | Agree on a shared secret over an open network | ECDHE with **X25519** or P-256; hybrid post-quantum **X25519MLKEM768** |
| **Digital signatures** | Prove identity (server signs handshake transcript) and CAs sign certificates | ECDSA (P-256), RSA-PSS, Ed25519 |
| **Symmetric AEAD cipher** | Encrypt + authenticate bulk data | **AES-128/256-GCM**, **ChaCha20-Poly1305** (fast without AES hardware, e.g., older mobile) |
| **Hash / KDF** | Derive keys from the shared secret; transcript hashing | SHA-256 / SHA-384, **HKDF** |

### Why both asymmetric and symmetric?
- Asymmetric crypto solves "how do two strangers agree on a key" but is **slow**.
- Symmetric crypto is **fast** (GB/s with AES-NI) but needs a shared key.
- TLS: use asymmetric crypto **once** in the handshake → derive symmetric keys → encrypt everything else symmetrically.

### Forward secrecy (critical concept)
- **Old RSA key exchange (TLS 1.2 and earlier):** client encrypts the pre-master secret with the server's RSA public key. Anyone who later obtains the private key (or recorded traffic + subpoena/breach) can decrypt **all past sessions**.
- **Ephemeral Diffie-Hellman (ECDHE):** new key pair per handshake, discarded afterward. The certificate key only **signs**; it never decrypts session keys. Past traffic stays safe.
- **TLS 1.3 removed RSA key exchange entirely** — forward secrecy is mandatory.

### TLS 1.3 cipher suites (only 5 defined, 3 common)
```
TLS_AES_128_GCM_SHA256
TLS_AES_256_GCM_SHA384
TLS_CHACHA20_POLY1305_SHA256
```
Key exchange and signature algorithms are negotiated separately (via `supported_groups` and `signature_algorithms` extensions), not baked into the suite name as in TLS 1.2 (`TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`).

### Post-quantum note
- Threat: "**harvest now, decrypt later**" — adversaries record traffic today to decrypt with future quantum computers.
- Response: **hybrid key exchange** combining classical X25519 with **ML-KEM** (Kyber, NIST FIPS 203). Already enabled by default in major browsers and CDNs.
- Signatures/certificates are not yet post-quantum in mainstream WebPKI (ML-DSA certificates are larger and still being rolled out).
- Design impact: bigger ClientHello (~1 KB extra) → can trip buggy middleboxes or exceed one packet.

---

## 3. TLS 1.3 Full Handshake (1-RTT)

```
Client                                                  Server
  | ClientHello                                            |
  |   + supported versions, cipher suites                  |
  |   + key_share (client ECDHE public key, e.g. X25519)   |
  |   + server_name (SNI), ALPN (h2, http/1.1)             |
  |   + signature_algorithms, psk modes                    |
  |------------------------------------------------------->|
  |                                         ServerHello    |
  |                     + key_share (server ECDHE public)  |
  |      ── both sides now compute shared secret ──        |
  |      {EncryptedExtensions}  (ALPN result, etc.)        |
  |      {CertificateRequest}   (only for mTLS)            |
  |      {Certificate}          (server cert chain)        |
  |      {CertificateVerify}    (signature over transcript)|
  |      {Finished}             (MAC over transcript)      |
  |<-------------------------------------------------------|
  | {Certificate}, {CertificateVerify}  (only for mTLS)    |
  | {Finished}                                             |
  | [Application Data: HTTP request]                       |
  |------------------------------------------------------->|
  |                              [Application Data]        |
  |<-------------------------------------------------------|

{ } = encrypted with handshake keys   [ ] = encrypted with application keys
```

### Step by step
1. **ClientHello:** client *guesses* the key exchange group and sends its public key share immediately (this is what saves a round trip vs TLS 1.2).
2. **ServerHello:** server picks parameters and sends its key share. Both compute the ECDHE shared secret → derive handshake keys via HKDF.
3. **Everything after ServerHello is encrypted** — including the certificate (privacy improvement over TLS 1.2).
4. **Certificate + CertificateVerify:** server proves it owns the private key for its certificate by signing the handshake transcript.
5. **Finished:** MAC over the whole transcript → detects any tampering/downgrade.
6. Client verifies the certificate chain, hostname, signature, Finished → sends its Finished + first request.

**Cost: 1 RTT** for TLS (on top of TCP's 1 RTT) → request sent after **2 RTTs total** over TCP; **1 RTT total** with QUIC (handshakes merged).

### HelloRetryRequest (HRR)
If the server doesn't support the client's guessed group, it replies with HRR asking for a different key share → **+1 RTT**. Clients send likely-supported groups (X25519) to avoid this.

### Key extensions to know
| Extension | Purpose |
|---|---|
| **SNI** (Server Name Indication) | Which hostname the client wants → lets one IP host many certificates (virtual hosting, CDNs, ingress controllers). Sent in **plaintext** unless ECH |
| **ALPN** (Application-Layer Protocol Negotiation) | Agree on `h2`, `http/1.1`, `h3`, `grpc` (h2) during the handshake → no extra round trip |
| **ECH** (Encrypted Client Hello) | Encrypts the inner ClientHello (incl. SNI) using a public key from DNS HTTPS records |
| `supported_groups`, `key_share` | Key exchange negotiation |
| `signature_algorithms` | Allowed signature schemes |
| `pre_shared_key`, `early_data` | Resumption and 0-RTT |
| `status_request` | Ask for a stapled OCSP response |

---

## 4. Session Resumption & 0-RTT

### Resumption (PSK)
- After a handshake, the server sends a **NewSessionTicket** (encrypted state or a lookup ID).
- On reconnect, the client presents the ticket as a **pre-shared key (PSK)** → skips certificate exchange and signature verification (saves CPU and bytes). Still 1 RTT, usually with a fresh ECDHE (`psk_dhe_ke`) to retain forward secrecy.

### 0-RTT (early data)
```
Client                                       Server
  | ClientHello + PSK + key_share           |
  | (early_data) [HTTP GET request]  ───────► processed immediately
  |<──────────────────── ServerHello ... response
```
- Request sent in the **first flight** → no TLS round trip.
- ⚠️ **Not forward secret** for the early data (encrypted under the PSK only) and **replayable**: an attacker can resend the captured first flight.
- **Rules:** allow only **idempotent/safe** requests (GET without side effects), reject or defer others (`425 Too Early` in HTTP), use single-use tickets / anti-replay windows. Many APIs disable 0-RTT entirely; it's mostly valuable for CDNs serving GETs.

### Scaling resumption across a fleet
| Mechanism | Scale concern |
|---|---|
| **Session tickets** (stateless) | All servers behind the LB must share the **ticket encryption key (STEK)**; rotate it frequently (hours), since a stolen STEK can decrypt resumed sessions → undermines forward secrecy |
| Session IDs / cache (TLS 1.2 stateful) | Needs a shared cache (e.g., Redis/memcached) or sticky sessions |

---

## 5. TLS 1.2 Handshake (for contrast and legacy systems)

```
Client                                   Server
  | ClientHello                            |
  |--------------------------------------->|
  |  ServerHello, Certificate,             |
  |  ServerKeyExchange, ServerHelloDone    |
  |<---------------------------------------|
  | ClientKeyExchange, ChangeCipherSpec,   |
  | Finished                               |
  |--------------------------------------->|
  |         ChangeCipherSpec, Finished     |
  |<---------------------------------------|
  | Application Data                       |
```
**2 RTTs** (3 total with TCP). Certificate sent in plaintext.

### TLS 1.2 vs TLS 1.3
| Aspect | TLS 1.2 | TLS 1.3 |
|---|---|---|
| Full handshake | 2 RTT | **1 RTT** |
| Resumption | 1 RTT | 1 RTT, or **0-RTT** |
| RSA key exchange | Allowed (no forward secrecy) | **Removed** |
| Cipher suites | Dozens, many weak (CBC, RC4, 3DES, export) | 5 AEAD-only |
| Certificate | Plaintext | **Encrypted** |
| Renegotiation | Yes (attack surface) | Removed (replaced by KeyUpdate, post-handshake auth) |
| Compression | Possible (CRIME attack) | Removed |
| Downgrade protection | Weaker | Built in (ServerHello random sentinel) |

### Secure TLS 1.2 configuration (if you must support it)
- ECDHE only (forward secrecy), AEAD ciphers only (AES-GCM, ChaCha20-Poly1305).
- Disable CBC suites, RC4, 3DES, export, NULL, anonymous suites, compression, insecure renegotiation.
- Follow Mozilla's "Intermediate" server config profile as a baseline.

---

## 6. Certificates & PKI

### What a certificate is
An **X.509 certificate** binds a **public key** to an **identity**, signed by a **Certificate Authority (CA)**.

### Key fields
| Field | Meaning |
|---|---|
| Subject | Identity (legacy; CN is no longer used for hostname matching) |
| **Subject Alternative Name (SAN)** | **The** list of hostnames/IPs/URIs the cert is valid for (`DNS:api.example.com`, `DNS:*.example.com`, `URI:spiffe://...`) |
| Issuer | CA that signed it |
| Validity | `notBefore` / `notAfter` |
| Public Key | Key algorithm and value (RSA 2048+/ECDSA P-256) |
| Key Usage / Extended Key Usage | e.g., `digitalSignature`; EKU `serverAuth`, `clientAuth` |
| Basic Constraints | `CA:TRUE/FALSE`, path length |
| Serial Number | Unique per CA (used in revocation) |
| AIA | Where to fetch the issuer cert and OCSP responder |
| CRL Distribution Points | Where to fetch revocation lists |
| SCTs | Certificate Transparency proofs |
| Signature | CA's signature over all of the above |

### Chain of trust
```
Root CA            (self-signed, in OS/browser trust store, kept offline)
   │ signs
Intermediate CA    (online issuing CA; can be revoked/rotated without replacing roots)
   │ signs
Leaf / end-entity  (api.example.com)
```
- The **server must send leaf + intermediates** (not the root). A missing intermediate is a classic bug: works in browsers (they may fetch/cache intermediates via AIA), **fails in API clients, Java, curl, mobile apps**.
- Trust stores: OS (Windows, macOS, Linux `ca-certificates`), browsers (Mozilla NSS, Chrome Root Store), language runtimes (Java `cacerts`, Python `certifi`), container images (often minimal → missing CA bundle errors).

### Certificate types by validation level
| Type | Validation | Notes |
|---|---|---|
| **DV** (Domain Validated) | Prove control of the domain (ACME HTTP-01, DNS-01, TLS-ALPN-01) | Automated, free (Let's Encrypt), the vast majority of the web |
| OV (Organization Validated) | + organization identity checks | Manual, paid |
| EV (Extended Validation) | + stricter checks | Browsers removed the special UI; little practical value now |

### Wildcards & SANs
- `*.example.com` covers `a.example.com` but **not** `example.com` or `a.b.example.com`.
- Trade-off: wildcard = fewer certs, but **one compromised key exposes every subdomain**. Prefer per-service certs with automation.

### Certificate Transparency (CT)
- Publicly trusted CAs must log every cert to append-only public **CT logs**; browsers require SCTs (signed certificate timestamps).
- Lets domain owners **detect misissued certificates** (monitor via crt.sh, Cloudflare CT monitoring, Facebook CT monitor).
- Side effect: your internal hostnames on public certs become **public** → use a private CA for internal names.

### Public CA vs private CA
| | Public CA (Let's Encrypt, DigiCert, Sectigo, Google Trust Services) | Private CA (AWS Private CA, Azure Key Vault + CA, HashiCorp Vault PKI, step-ca, cert-manager CA issuer, SPIRE) |
|---|---|---|
| Trusted by | Everyone (browsers/OS) | Only clients you configure |
| Use | Internet-facing endpoints | Internal services, mTLS, devices, IoT |
| Names | Public DNS only | Anything (internal names, SPIFFE IDs, IPs) |
| Lifetime | Capped by CA/Browser Forum rules | Your policy (often hours to days) |
| CT logging | Required | Not required |

---

## 7. Certificate Validation (what the client checks)

1. **Chain building** to a trusted root (using intermediates the server sent).
2. **Signatures** valid at each level.
3. **Validity period** — not expired / not yet valid (clock skew breaks TLS! IoT devices without RTC, VMs with drifting clocks).
4. **Hostname matches a SAN entry** (`api.example.com` vs `DNS:` SANs; IP SANs for IP connections).
5. **Key usage / EKU** appropriate (`serverAuth` for servers, `clientAuth` for mTLS clients).
6. **Basic constraints** — intermediates are `CA:TRUE`, leaf isn't; name constraints honored.
7. **Revocation status** (with caveats below).
8. **CT** policy (browsers).

> ⚠️ The most common real-world TLS vulnerability: **disabling verification** in code (`InsecureSkipVerify: true`, `verify=False`, `ServerCertificateCustomValidationCallback = (...) => true`, `-k` in curl). Grep for it in code reviews.

### Revocation (the weak spot of PKI)
| Mechanism | How | Problems |
|---|---|---|
| **CRL** | CA publishes a signed list of revoked serials | Can be large; clients download periodically |
| **OCSP** | Client asks the CA "is serial X valid?" | Latency, privacy leak (CA sees what sites you visit), CA availability → browsers **soft-fail** (ignore errors), making it weak |
| **OCSP Stapling** | Server fetches and attaches a fresh signed OCSP response in the handshake | Fixes latency/privacy; requires server support |
| OCSP Must-Staple | Cert extension demanding a staple | Rarely used |
| **Browser-pushed lists** (CRLSets, CRLite) | Browser vendors aggregate revocations and push compressed sets | How browsers actually check today |
| **Short-lived certificates** | Certs expire before revocation matters | The industry direction |

Industry trend: Let's Encrypt has ended OCSP in favor of CRLs, and publicly trusted certificate lifetimes are being cut in stages (CA/B Forum ballot SC-081: max ~200 days from March 2026, ~100 days from 2027, **47 days by 2029**). Let's Encrypt also offers very short-lived (~6-day) certificates. **Takeaway: manual certificate renewal is no longer viable — automate everything.**

---

## 8. Certificate Lifecycle Management at Scale

### Why it matters
**Expired certificates are one of the most common causes of major outages** (examples over the years include outages at Microsoft Teams, Spotify, Ericsson/O2 mobile networks, Starlink, and many others). It's always an avoidable operational failure.

### Lifecycle
```
Generate key → CSR → Validate (ACME) → Issue → Deploy → Monitor → Renew (at ~2/3 of lifetime) → Revoke/Retire
```

### ACME protocol (RFC 8555)
Automates issuance and renewal (Let's Encrypt, Google Trust Services, ZeroSSL, many private CAs).
| Challenge | How it proves control | When to use |
|---|---|---|
| HTTP-01 | Serve a token at `http://domain/.well-known/acme-challenge/` | Simple public web servers; no wildcards |
| **DNS-01** | Create a `_acme-challenge` TXT record via DNS API | **Wildcards**, internal servers not reachable from the Internet, multi-region |
| TLS-ALPN-01 | Special cert on port 443 with `acme-tls/1` ALPN | When only port 443 is open |

### Tools
| Environment | Tool |
|---|---|
| Kubernetes | **cert-manager** (ACME, Vault, private CA issuers; auto-renews Secrets) |
| Linux servers | certbot, acme.sh, Caddy (automatic HTTPS built in) |
| AWS | **ACM** (free public certs for ALB/CloudFront/API Gateway, auto-renew; private keys never leave AWS), AWS Private CA |
| Azure | **Key Vault** certificates (auto-renew with integrated CAs), App Service managed certs, Front Door managed certs |
| GCP | Certificate Manager, Google-managed SSL certs |
| Multi-cloud / internal | HashiCorp Vault PKI, Smallstep step-ca, Venafi/Keyfactor (enterprise CLM) |

### Best practices
- **Automate issuance + renewal + deployment + reload** (hot reload without restarts).
- **Monitor expiry** from the outside (synthetic checks, Prometheus `blackbox_exporter` `probe_ssl_earliest_cert_expiry`), alert at 30/14/7 days.
- **Inventory** every certificate (CT logs help for public ones).
- **Protect private keys:** HSMs or cloud KMS for CA keys; Key Vault / Secrets Manager / K8s Secrets (encrypted at rest) for leaf keys; never commit to Git; restrict access.
- Use **ECDSA P-256** leaf keys (smaller, faster handshakes) and optionally serve RSA too for legacy clients.
- **Root/intermediate rotation plans** — clients must trust the new chain before you switch (e.g., Let's Encrypt's 2021 DST Root CA X3 expiry broke many old devices).
- **Don't pin leaf certificates in mobile apps** unless you have a robust rotation plan (pin to the CA/SPKI with backup pins, or don't pin at all — pinning outages are common).

---

## 9. mTLS (Mutual TLS)

### What it is
Standard TLS authenticates **only the server**. **mTLS also authenticates the client** with a certificate.

```
Client                                        Server
  | ClientHello                                  |
  |--------------------------------------------->|
  |  ServerHello, {EncryptedExtensions},         |
  |  {CertificateRequest}  ← asks for client cert|
  |  {Certificate}, {CertificateVerify},         |
  |  {Finished}                                  |
  |<---------------------------------------------|
  | {Certificate}        ← client cert chain     |
  | {CertificateVerify}  ← proves key possession |
  | {Finished}                                   |
  |--------------------------------------------->|
  | Server validates client cert against its     |
  | trusted client CA(s) → extracts identity     |
```

### Where mTLS is used
| Use case | Why |
|---|---|
| **Service-to-service in microservices** | Strong workload identity, encryption in transit inside the cluster (zero trust) |
| **Service mesh** (Istio, Linkerd, Consul Connect, Cilium) | Automatic mTLS between sidecars/nodes, no app changes |
| **B2B / partner APIs** | Banks, payment networks, **open banking** (FAPI), healthcare integrations, insurers |
| **IoT / devices** | Each device has a unique cert (AWS IoT Core, Azure IoT Hub) |
| **Zero-trust access** | Device certificates for corporate access (BeyondCorp-style) |
| **Kubernetes control plane** | API server ↔ kubelet ↔ etcd all use mTLS |
| **Databases / brokers** | Postgres `clientcert=verify-full`, Kafka SSL client auth, MongoDB X.509 auth |
| Edge → origin | Cloudflare Authenticated Origin Pulls, CDN-to-origin mTLS so only the CDN can reach your origin |

### mTLS vs other service authentication
| Method | Pros | Cons |
|---|---|---|
| **mTLS** | Transport-level, strong (key never transmitted), mutual, works for any TCP protocol, no shared secret | Cert distribution/rotation complexity; identity ends at TLS termination point; harder through L7 proxies |
| API keys | Simple | Shared secret, often long-lived, easily leaked, no mutual auth |
| OAuth2 client credentials / JWT | Rich claims, scopes, works through proxies, user + service context | Bearer tokens can be replayed if stolen; needs IdP |
| **mTLS + JWT** (common) | mTLS for workload identity and channel security; JWT for end-user identity / authorization claims | More moving parts |
| Certificate-bound tokens (RFC 8705) | OAuth tokens bound to the mTLS client cert → stolen token unusable without the key | Required in high-security FAPI profiles |

### Workload identity: SPIFFE / SPIRE
- **SPIFFE ID:** URI identity like `spiffe://prod.example.com/ns/payments/sa/api` carried in the cert's **URI SAN**.
- **SVID:** SPIFFE Verifiable Identity Document — short-lived X.509 cert (or JWT).
- **SPIRE:** issues and rotates SVIDs automatically after **attesting** the workload (K8s service account, AWS instance identity, process attributes).
- Istio uses SPIFFE-format identities internally.
- Benefit: identity based on **what the workload is**, not its IP → works across clusters, clouds, VMs.

### Authorization after mTLS
mTLS gives you *authenticated identity*; you still need *authorization*:
- Service mesh policies (Istio `AuthorizationPolicy`: "only `payments-api` may call `ledger` on `POST /entries`").
- OPA / custom middleware reading the peer certificate's SAN.
- Never authorize on "has any cert signed by our CA" alone — check the specific identity.

### mTLS challenges & design solutions
| Challenge | Solution |
|---|---|
| Issuing & rotating certs for thousands of workloads | Service mesh / SPIRE / cert-manager with short-lived certs (hours–days), automatic rotation |
| Trust bundle distribution | Mesh control plane / SPIFFE bundle endpoint; plan CA rotation with overlap (trust old + new) |
| TLS-terminating L7 load balancers break end-to-end mTLS | (a) Terminate at LB, LB forwards identity in a header (`X-Forwarded-Client-Cert` / `X-Client-Cert`) over a separate mTLS hop, and backends trust that header **only from the LB**; (b) TCP/L4 passthrough so the backend terminates |
| Debugging failures | Log handshake failure reasons (unknown CA, expired, wrong EKU, SAN mismatch); `openssl s_client -cert -key` |
| Client-side cert storage (devices/partners) | TPM/secure enclave/HSM; per-device certs; onboarding via EST/SCEP/ACME |
| Revocation for compromised workloads | Short-lived certs + deny via authorization policy |
| Performance | Extra signature verify per handshake — negligible with connection reuse |
| Legacy apps without TLS support | Sidecar proxy (Envoy) or mesh does it transparently |

### Service mesh mTLS flow (Istio-style)
```
Pod A                                        Pod B
[App] → localhost → [Envoy sidecar] ══mTLS══ [Envoy sidecar] → localhost → [App]
                         ▲                         ▲
                         └──── istiod: issues short-lived SPIFFE certs, rotates (~24h),
                                distributes trust bundles + authz policies
```
Modes: `PERMISSIVE` (accept plaintext + mTLS during migration) → `STRICT` (mTLS only). Ambient mesh (Istio) and Cilium move mTLS to node-level proxies (ztunnel) instead of per-pod sidecars.

---

## 10. TLS Termination Patterns

| Pattern | How | Pros | Cons | Use when |
|---|---|---|---|---|
| **Edge termination** | TLS ends at CDN / LB; plaintext to backends | Simple, central cert mgmt, LB can do L7 routing/WAF, offloads CPU | Plaintext inside network (fails zero-trust & many compliance regimes) | Low-sensitivity internal networks |
| **Re-encryption (TLS bridging)** | Terminate at LB, new TLS (or mTLS) to backend | L7 features + encryption everywhere | Two handshakes, two sets of certs; LB sees plaintext | **Default for regulated workloads** (HIPAA, PCI DSS) |
| **Passthrough** | L4 LB forwards encrypted bytes; backend terminates | True end-to-end encryption, backend sees client cert (mTLS) | No L7 routing/WAF at LB (only SNI-based routing), certs on every backend | End-to-end mTLS, strict compliance |
| **Sidecar / mesh termination** | Edge terminates external TLS; mesh does mTLS hop-to-hop | Zero trust inside, no app changes | Mesh operational complexity | Microservices on Kubernetes |

### Typical secure architecture
```
Client ─TLS 1.3 (public cert, HTTP/2 or 3)─► CDN/WAF
       ─mTLS (CDN origin cert)─────────────► Public LB / API Gateway (re-encrypt)
       ─mTLS (mesh, SPIFFE certs)──────────► Service A ─mTLS─► Service B
       ─TLS (verify-full)──────────────────► Database
```

### SNI-based routing
L4 proxies can read the **plaintext SNI** in the ClientHello and route without decrypting (Kubernetes ingress passthrough, NGINX `ssl_preread`, Envoy TLS inspector). ECH hides SNI from everyone except the ECH-terminating front end.

---

## 11. Performance

### Handshake costs
| Cost | Mitigation |
|---|---|
| **Round trips** (1 RTT TLS 1.3, 2 RTT TLS 1.2) | TLS 1.3, resumption, 0-RTT (idempotent only), QUIC (merged with transport), **connection reuse / pooling**, terminate near users (CDN) |
| **CPU for asymmetric crypto** (signature + ECDHE) | ECDSA P-256 instead of RSA 2048 (server signing much cheaper); resumption skips signatures; offload to LB; hardware acceleration |
| **Certificate chain size** | Short chains, ECDSA certs (smaller), avoid unnecessary intermediates; large chains can exceed TCP initial cwnd (~14 KB) → extra RTT |
| **OCSP lookups** | Stapling |
| **Bulk encryption** | Negligible with AES-NI (multiple GB/s/core); ChaCha20 for devices without AES hardware |
| Record size | Small TLS records (~1–4 KB) at connection start for faster time-to-first-byte; larger later for throughput (dynamic record sizing) |

**Rule of thumb:** with modern hardware, TLS bulk encryption overhead is ~1–2% CPU. The real cost is **handshakes** — so the dominant optimization is **reusing connections**.

### Key numbers
- New HTTPS connection over TCP + TLS 1.3 = **2 RTT** before the request; over a 200 ms RTT path ≈ 400 ms of setup.
- RSA-2048 signing: on the order of ~1K–2K ops/sec/core; ECDSA P-256 signing: many times faster (tens of thousands/sec/core). Verification is cheap for RSA.

### Hardware & offload options
- Cloud LBs (ALB, Azure App Gateway/Front Door, GCLB) handle TLS for you.
- Kernel TLS (**kTLS**) → enables `sendfile` zero-copy with encryption (Netflix uses it for video serving).
- NIC TLS offload, HSM-backed keys (AWS CloudHSM, Azure Managed HSM) for compliance.
- **Keyless SSL** (Cloudflare): CDN terminates TLS but the private key stays on the customer's key server, which signs remotely.

---

## 12. Attacks & Hardening

| Attack / issue | What happened | Defense |
|---|---|---|
| **Man-in-the-middle** | Attacker intercepts and presents their own cert | Proper certificate validation; HSTS; CT monitoring |
| **SSL stripping** | Downgrade user from HTTPS to HTTP on first request | **HSTS** (`Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`), HSTS preload list |
| Protocol downgrade (POODLE, FREAK, Logjam) | Force weak versions/ciphers | Disable old versions/ciphers; TLS 1.3 downgrade protection |
| **Heartbleed** (2014) | OpenSSL bug leaked server memory incl. private keys | Patch libraries; rotate keys; memory-safe implementations (rustls, BoringSSL hardening) |
| BEAST, Lucky13 | CBC mode weaknesses | AEAD ciphers only |
| CRIME / BREACH | Compression leaks secrets via size | TLS compression disabled; for BREACH, avoid reflecting secrets in compressed responses, CSRF token masking |
| ROBOT | RSA key exchange padding oracle | Remove RSA key exchange (TLS 1.3 does) |
| 0-RTT replay | Replay of early data | Idempotent-only, anti-replay |
| Misissued certificates | Compromised/rogue CA issues cert for your domain | CT monitoring; **CAA DNS records** (`example.com CAA 0 issue "letsencrypt.org"`) restrict which CAs may issue |
| Private key theft | Key leaked from server/Git | HSM/KMS, least privilege, short-lived certs, rotate |
| Disabled verification in code | Accepts any cert | Code review, linters, never ship `skip verify` |
| TLS interception by corporate proxies | Enterprise middleboxes re-sign traffic | Pinning/mTLS will fail through them; design for or detect it |

### Hardening checklist
- TLS 1.3 preferred, TLS 1.2 minimum, everything older disabled.
- AEAD ciphers + ECDHE only; ECDSA (and RSA fallback if needed) certs.
- HSTS (with preload for public sites), redirect HTTP → HTTPS.
- OCSP stapling (where still relevant), complete chains.
- CAA records, CT monitoring.
- Automated renewal + expiry alerting.
- Session ticket key rotation.
- Regularly scan: **SSL Labs**, `testssl.sh`, `sslyze`.
- Compliance mapping: **PCI DSS** requires strong cryptography (no early TLS); **HIPAA** expects encryption in transit for ePHI; **FIPS 140-3** validated modules for US government workloads (choose FIPS-approved ciphers/curves, e.g., AES-GCM + P-256/P-384).

---

## 13. TLS in System Design Interviews: Where It Shows Up

1. **"How do you secure communication?"** → "TLS 1.3 at the edge with managed public certs (ACM / Key Vault / cert-manager + ACME), HSTS; re-encrypt to backends; mTLS between services via a service mesh with SPIFFE identities and short-lived auto-rotated certs; TLS verify-full to databases."
2. **Latency discussions** → handshake RTTs, connection reuse, edge termination, TLS 1.3/QUIC, resumption, 0-RTT for idempotent GETs.
3. **Healthcare / fintech / B2B integrations** → mTLS with partners, certificate onboarding process, cert-bound OAuth tokens, compliance (HIPAA/PCI), audit logging of client identities.
4. **Multi-tenant SaaS with custom domains** → on-demand certificate issuance per customer domain via ACME (e.g., Cloudflare for SaaS, Caddy on-demand TLS), SNI-based cert selection, rate limits on CA issuance.
5. **IoT fleet** → per-device certificates provisioned at manufacturing (or via EST), stored in secure element, mTLS to the IoT hub, revocation by deny-list + short lifetimes.
6. **Zero trust** → identity-based (mTLS + workload identity) instead of network-based (IP allow-lists / VPN).
7. **Reliability** → certificate expiry as a top outage cause → automation + monitoring + CA rotation runbooks.

### Phrases to have ready
- "TLS 1.3 takes one round trip and makes forward secrecy mandatory, because it only uses ephemeral ECDHE."
- "The certificate key only signs the handshake; session keys come from ephemeral Diffie-Hellman."
- "mTLS authenticates the workload, but authorization is a separate policy decision."
- "I'd use short-lived, automatically rotated certificates so revocation matters less."
- "The biggest TLS cost is the handshake, so connection reuse matters more than cipher choice."
- "Certificate expiry is an operational risk, so issuance, renewal and monitoring must be automated."

---

## 14. Debugging Toolkit

| Command | Use |
|---|---|
| `openssl s_client -connect host:443 -servername host -showcerts` | See chain, negotiated version/cipher, verify result |
| `openssl s_client ... -tls1_3` / `-tls1_2` | Test specific versions |
| `openssl s_client ... -cert client.crt -key client.key` | Test mTLS |
| `openssl x509 -in cert.pem -noout -text` | Inspect certificate fields, SANs, expiry |
| `openssl x509 -enddate -noout -in cert.pem` | Expiry date |
| `openssl verify -CAfile chain.pem leaf.pem` | Verify chain offline |
| `curl -v https://host` / `curl --cacert ca.pem --cert c.pem --key k.pem` | Handshake details; mTLS |
| `curl -w "%{time_connect} %{time_appconnect}"` | TCP vs TLS handshake time |
| `testssl.sh host`, `sslyze`, SSL Labs | Config audit |
| `step certificate inspect` | Friendly cert inspection (Smallstep) |
| Wireshark + `SSLKEYLOGFILE` | Decrypt captured TLS for debugging |
| crt.sh | Search CT logs for certs issued for your domain |

### Common errors
| Error | Likely cause |
|---|---|
| `unable to get local issuer certificate` | Missing intermediate on server, or missing CA bundle on client (slim container images) |
| `certificate has expired` | Expired leaf/intermediate, or **client clock wrong** |
| `hostname mismatch` / `SAN does not match` | Connecting via IP/alias not in SANs; wrong SNI |
| `handshake failure` / `no shared cipher` | Version/cipher mismatch (old client vs TLS 1.3-only server) |
| `bad certificate` / `certificate required` / `unknown ca` (mTLS) | Client didn't send cert, cert not from trusted client CA, wrong EKU |
| `self-signed certificate in chain` | Corporate TLS-interception proxy or private CA not trusted |

---

## 15. Practice Questions (with short answers)

**Q1. Why is TLS 1.3 faster than TLS 1.2?**
The client sends its key share in the ClientHello, so the shared secret is established after one round trip (1 RTT vs 2). Resumed connections can even send data in 0-RTT.

**Q2. What is forward secrecy and how does TLS 1.3 guarantee it?**
Compromise of the long-term private key doesn't expose past sessions. TLS 1.3 only allows ephemeral (EC)DHE key exchange; the certificate key is used only for signing.

**Q3. Why is 0-RTT dangerous and when is it acceptable?**
Early data can be replayed and lacks forward secrecy. Acceptable only for idempotent requests (cacheable GETs); reject others with 425 Too Early or disable 0-RTT.

**Q4. A Java client fails with "PKIX path building failed" but browsers work. Why?**
Server isn't sending the intermediate certificate (browsers fetch/cache it, Java doesn't), or the CA isn't in the Java truststore (private CA / corporate proxy).

**Q5. How do you prevent certificate expiry outages across 500 services?**
Automate issuance and renewal (ACME / cert-manager / ACM / Key Vault / mesh), short-lived certs with auto-rotation, hot reload, external expiry monitoring and alerts, inventory via CT logs and CLM tooling, runbooks for CA rotation.

**Q6. Explain mTLS and when you'd use it.**
Both sides present certificates; the server validates the client cert against a trusted CA. Use for service-to-service zero trust, partner/B2B APIs, IoT devices, CDN-to-origin authentication, databases and brokers.

**Q7. Your L7 load balancer terminates TLS. How can backend services still know the client's certificate identity?**
LB validates the client cert and forwards identity in a header (e.g., `X-Forwarded-Client-Cert`); backends accept that header only over an authenticated mTLS connection from the LB. Alternatively use L4 passthrough so backends terminate mTLS themselves.

**Q8. mTLS vs JWT for service-to-service auth?**
mTLS: strong channel-bound workload identity, no bearer secret, transport-level. JWT: carries claims/scopes and end-user context through proxies but is a bearer token. Common pattern: mTLS for service identity + JWT for user/authorization context, or certificate-bound tokens.

**Q9. How does one IP address serve thousands of HTTPS domains?**
SNI in the ClientHello tells the server which hostname is requested, so it selects the right certificate (used by CDNs, ingress controllers, multi-tenant SaaS).

**Q10. Why are certificate lifetimes getting shorter?**
Revocation (CRL/OCSP) is unreliable at Internet scale; short lifetimes limit the window of misuse for compromised keys or misissued certs and force automation.

**Q11. What are CAA records and Certificate Transparency for?**
CAA restricts which CAs may issue for your domain. CT logs make all public certs auditable so you can detect misissuance.

**Q12. How would you rotate the CA used for internal mTLS without downtime?**
Introduce the new CA into all trust bundles first (trust old + new), then start issuing leaf certs from the new CA, wait until all old leaf certs expire/rotate, then remove the old CA from bundles. Cross-signing can help during transition.

**Q13. Where should TLS terminate for a HIPAA-regulated healthcare API?**
At the edge (WAF/CDN/API gateway) for public TLS, then **re-encrypt** to backends with TLS/mTLS (no plaintext ePHI on the network), TLS to databases with full verification, keys in HSM/KMS-backed stores, audit logging.

**Q14. Does HTTPS hide which website a user visits?**
Not entirely: IP addresses, DNS (unless encrypted DNS), and SNI (unless ECH) reveal the destination. Content, paths, headers and query strings are encrypted.

---

## 16. One-Page Cheat Sheet

```
TLS = confidentiality (AEAD) + integrity + authentication (certs) + forward secrecy (ECDHE)
Versions: TLS 1.3 preferred, TLS 1.2 minimum; ≤1.1 deprecated
TLS 1.3: 1 RTT full, 0-RTT resumption (replayable → idempotent only), no RSA kx, 5 AEAD suites,
         encrypted certificate, HRR = +1 RTT if key share guess wrong
TCP + TLS 1.3 = 2 RTT before request; QUIC = 1 RTT (0-RTT resumed)
Ciphers: AES-GCM / ChaCha20-Poly1305; kx: X25519 (hybrid X25519MLKEM768 for PQ); sig: ECDSA P-256 / RSA-PSS / Ed25519
SNI = hostname in ClientHello (plaintext unless ECH); ALPN = h2 / http/1.1 / h3
Cert = public key + identity (SAN!) signed by CA; chain: root → intermediate → leaf
Server sends leaf + intermediates; missing intermediate breaks non-browser clients
Validation: chain, signatures, dates (clock!), SAN match, EKU, revocation
Revocation is weak → short-lived certs; public cert lifetimes shrinking toward 47 days (2029)
Automate: ACME (HTTP-01, DNS-01 for wildcards), cert-manager, ACM, Key Vault, Vault PKI
Monitor expiry; CAA records; CT monitoring; keys in HSM/KMS; never skip verification
mTLS = client cert too; workload identity (SPIFFE IDs in URI SAN); authz still separate
Mesh (Istio/Linkerd) = automatic mTLS, short-lived certs, PERMISSIVE → STRICT
Termination: edge-only, re-encrypt (regulated default), passthrough (end-to-end mTLS)
Perf: handshakes dominate → connection reuse, resumption, ECDSA, edge termination; bulk crypto ~cheap
Hardening: HSTS, AEAD+ECDHE only, OCSP stapling, ticket key rotation, scan with testssl/SSL Labs
```

---

### Suggested next topics (in order)
1. HTTP/1.1 vs HTTP/2 vs HTTP/3 side by side (caching, headers, semantics)
2. DNS in depth (resolution, caching, DNSSEC, DoH/DoT, GeoDNS)
3. WebSockets, Server-Sent Events, WebTransport, long polling
4. Load balancers & proxies (L4 vs L7, Envoy, service mesh)
5. AuthN/AuthZ for APIs (OAuth2, OIDC, JWT, API gateways)
