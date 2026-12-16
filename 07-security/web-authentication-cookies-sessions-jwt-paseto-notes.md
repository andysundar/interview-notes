# Cookies, Sessions, JWT & PASETO: How Web Authentication Actually Works — System Design Notes

> Goal: understand exactly how a logged-in state is carried across stateless HTTP requests — cookies as the transport, server-side sessions vs self-contained tokens (JWT, PASETO) as the state model — and choose, secure and scale each correctly for browsers, mobile apps and APIs.
>
> Progression: **The Core Problem → Mental Model (transport vs state) → Cookies in Depth → Server-Side Sessions → JWT in Depth → JWT Attacks & Hardening → PASETO → Other Token Formats → Stateful vs Stateless Trade-offs → Where to Store Tokens → Revocation & Logout → Refresh Tokens → Recommended Architectures by Client Type → Scaling Sessions & Tokens → Framework Notes (.NET, Java) → Decision Guide → Interview Q&A**
>
> Related notes: `security-architecture-system-design-notes.md` (OAuth 2.1, OIDC, BFF, DPoP), `tls-system-design-notes.md`, `caching-strategies-system-design-notes.md` (Redis session stores), `api-gateway-rate-limiting-api-design-notes.md`.

---

## 1. The Core Problem

HTTP is **stateless**: each request is independent. After a user proves who they are (password, passkey, SSO), the server needs a way to recognize **subsequent requests** from the same user without asking for credentials every time.

Two fundamental approaches:
| Approach | Idea | Analogy |
|---|---|---|
| **Stateful (server-side session)** | Server stores the login state; client holds a **random reference** (session ID) | Coat-check ticket: the number means nothing alone; the cloakroom holds the coat |
| **Stateless (self-contained token)** | Server gives the client a **signed (or encrypted) token containing the claims**; server verifies it without lookup | Passport: carries your identity, verified by checking its security features |

Both need a **transport** to send the credential with each request: usually a **cookie** (browsers) or the **`Authorization` header** (APIs, mobile).

---

## 2. Mental Model: Transport vs State

The most common confusion: comparing "cookies vs JWT" as if they were alternatives. They're different layers.

| Layer | Options |
|---|---|
| **Transport** (how the credential travels) | Cookie (sent automatically by the browser) · `Authorization: Bearer …` header (sent explicitly by code) · (rarely) query string — avoid |
| **State model** (what the credential is) | Opaque session ID (server looks it up) · Opaque reference token (introspection) · Self-contained token (JWT, PASETO, encrypted cookie) |

Valid combinations:
| Combination | Example |
|---|---|
| Session ID **in a cookie** | Classic web apps, BFF pattern |
| JWT **in a cookie** | Some SPAs / SSR frameworks (needs CSRF protection) |
| JWT **in `Authorization` header** | APIs, mobile apps, service-to-service (OAuth access tokens) |
| Encrypted self-contained cookie | ASP.NET Core cookie authentication, Rails encrypted cookies |
| PASETO in header or cookie | Internal services, apps not tied to OAuth/OIDC ecosystems |

> Cookies are the **envelope**; sessions, JWTs and PASETOs are the **letter**.

---

## 3. Cookies in Depth

A cookie is a small name–value pair the server sets via a response header; the browser stores it and **automatically attaches it** to matching future requests.

```
HTTP/1.1 200 OK
Set-Cookie: __Host-sid=8f3kQ2…; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=3600

GET /dashboard HTTP/1.1
Cookie: __Host-sid=8f3kQ2…
```

### Attributes
| Attribute | Purpose | Recommendation for auth cookies |
|---|---|---|
| `Secure` | Only sent over HTTPS | **Always** |
| `HttpOnly` | Not readable by JavaScript (`document.cookie`) → XSS can't steal it | **Always** |
| `SameSite=Strict` | Never sent on cross-site requests (even top-level navigation from another site) | Strongest CSRF protection; can break inbound links (user appears logged out when arriving from email) |
| `SameSite=Lax` | Sent on top-level GET navigations from other sites, not on cross-site POSTs/iframes/fetches | **Good default** (browsers like Chrome default to Lax when unspecified) |
| `SameSite=None` | Sent in all contexts — **requires `Secure`** | Only for genuine cross-site needs (embedded widgets, third-party SSO iframes) |
| `Domain` | Which hosts receive it; if omitted → **host-only** (exact host) | Omit (host-only) unless sharing across subdomains is required — subdomain sharing widens attack surface |
| `Path` | URL path scope | `/` typically (path isn't a security boundary) |
| `Expires` / `Max-Age` | Persistence; without them it's a **session cookie** (cleared when the browser session ends — though browsers may restore sessions) | Short lifetimes; server-side expiry is the real control |
| `Partitioned` (CHIPS) | Third-party cookie stored per top-level site | Embedded cross-site scenarios |

### Cookie name prefixes (browser-enforced)
| Prefix | Requirement | Benefit |
|---|---|---|
| `__Secure-` | Must have `Secure` | Can't be set over HTTP |
| **`__Host-`** | `Secure`, `Path=/`, **no `Domain`** | Locked to the exact host — subdomains can't overwrite it (prevents cookie tossing) → **best for session cookies** |

### Limits & behavior
- ~4 KB per cookie; browsers cap cookies per domain; every matching request carries them (large cookies → bigger requests, `431` header-size errors at proxies).
- Sent automatically — convenient, but that's exactly why **CSRF** exists.
- Third-party cookie restrictions (Safari, Firefox by default; Chrome's plans have changed over time — check current status) break cross-site auth patterns like silent iframe renewals.

### Cookie threats
| Threat | Mitigation |
|---|---|
| **XSS** reading cookies | `HttpOnly`; CSP; output encoding |
| **CSRF** (attacker site triggers a request that carries the victim's cookie) | `SameSite=Lax/Strict`; anti-CSRF tokens for state-changing requests; check `Origin`/`Sec-Fetch-Site` headers; require custom headers for APIs |
| Network sniffing | `Secure` + HSTS |
| Subdomain cookie tossing/overwrite | `__Host-` prefix; avoid `Domain` |
| Session fixation | Regenerate session ID on login/privilege change |
| Cookie theft by malware (infostealers) | Short sessions, device binding (e.g., Device Bound Session Credentials efforts), re-auth for sensitive actions, anomaly detection |

---

## 4. Server-Side Sessions

### Flow
```
1. POST /login (credentials) → server verifies
2. Server creates session record: session_id (random, ≥128 bits) → { user_id, roles, created_at,
   last_seen, mfa_level, csrf_token, device info } in a session store
3. Set-Cookie: __Host-sid=<session_id>; Secure; HttpOnly; SameSite=Lax
4. Each request: cookie → lookup session store → user context
5. Logout: delete session record (instant revocation) + clear cookie
```

### Session ID requirements
| Requirement | Detail |
|---|---|
| Unpredictable | Cryptographically secure random, ≥ 128 bits entropy |
| Meaningless | No user data encoded |
| **Rotated** | New ID on login, privilege elevation (e.g., MFA step-up), and periodically — prevents **session fixation** |
| Server-side expiry | **Idle timeout** (e.g., 15–30 min for sensitive apps) + **absolute timeout** (e.g., 8–12 h) |
| Stored hashed (optional) | Store a hash of the ID so a session-store leak doesn't hand out live sessions |

### Session stores
| Store | Notes |
|---|---|
| In-process memory | Simple; lost on restart; requires sticky sessions → avoid for scaled services |
| **Redis / Valkey** | Common default: fast, TTL support, replication; plan HA (async replication can drop recent sessions on failover — usually acceptable) |
| Relational DB | Durable, simpler ops; higher latency; cache in front |
| Distributed cache services | Managed Redis offerings, Memcached |
| Encrypted client-side "session cookie" | State in the cookie itself (stateless) — see §9 |

### Pros & cons
| Pros | Cons |
|---|---|
| **Instant revocation** (delete the record) | Lookup on every request (≈ 0.5–1 ms with Redis; cache in-process for short periods) |
| Small cookie; no sensitive data client-side | Session store is a critical dependency (HA required) |
| Easy to update permissions/state server-side | Cross-domain/mobile/API use is awkward (cookies are browser-centric) |
| Mature, well-understood security model | Scaling requires a shared store (or sticky sessions) |
| Server can list/terminate a user's sessions ("log out other devices") | Multi-region needs session replication or region affinity |

---

## 5. JWT (JSON Web Token) in Depth

### What it is
**RFC 7519.** A compact, URL-safe token carrying **claims**, usually **signed** (JWS, RFC 7515), optionally encrypted (JWE, RFC 7516). Related: JWK (keys, RFC 7517), JWA (algorithms, RFC 7518), **JWT Best Current Practices (RFC 8725)**, JWT access token profile (RFC 9068).

```
base64url(header) . base64url(payload) . base64url(signature)

Header:  { "alg": "ES256", "typ": "at+jwt", "kid": "2026-12-key-1" }
Payload: { "iss": "https://login.example.com", "sub": "user-8f3a", "aud": "https://api.example.com",
           "exp": 1797000000, "iat": 1796999100, "nbf": 1796999100, "jti": "b7c1…",
           "scope": "appointments:read", "tenant_id": "hosp-042" }
Signature: sign(header.payload) with private key (ES256) or shared secret (HS256)
```

> **Signed ≠ encrypted.** Anyone holding a JWS can base64-decode and **read** the payload. Never put secrets or sensitive personal data (PHI) in it unless using JWE.

### Registered claims
| Claim | Meaning |
|---|---|
| `iss` | Issuer |
| `sub` | Subject (user/service ID) |
| `aud` | Intended audience (API identifier) — **must be validated** |
| `exp` | Expiry time |
| `nbf` | Not valid before |
| `iat` | Issued at |
| `jti` | Unique token ID (for replay detection/deny-lists) |

### Signing algorithms
| Algorithm | Type | Notes |
|---|---|---|
| HS256/384/512 | HMAC (shared secret) | Same secret signs and verifies → every verifier can mint tokens; only for single-party systems; secret must be long and random (weak secrets are brute-forced offline) |
| RS256 / PS256 | RSA signatures | Widely supported; large signatures/keys |
| **ES256** | ECDSA P-256 | Smaller signatures, fast verification; common modern choice |
| **EdDSA (Ed25519)** | Edwards-curve | Fast, safe defaults; support growing |
| `none` | Unsigned | **Never accept** |

**Asymmetric (RS/ES/EdDSA) is preferred** for distributed systems: the issuer keeps the private key; APIs verify with public keys from the issuer's **JWKS endpoint** (`/.well-known/jwks.json`), selected by `kid`.

### Validation checklist (APIs)
1. Parse with a well-maintained library (never hand-roll).
2. **Allow-list algorithms** (e.g., only `ES256`) — don't trust the token's `alg` to choose.
3. Verify signature with the key for `kid` from the trusted issuer's JWKS (cache; refresh on unknown `kid` with rate limits).
4. Check `iss`, `aud`, `exp`, `nbf` (small clock skew, e.g., ≤ 60 s).
5. Check `typ` (`at+jwt` for access tokens) to avoid accepting ID tokens or other JWT types.
6. Check scopes/roles/tenant for the requested operation.
7. Optionally check `jti` against a deny-list for emergency revocation.

### Pros & cons
| Pros | Cons |
|---|---|
| **Stateless verification** — no lookup; scales horizontally; works across services, regions and domains | **Hard to revoke** before expiry |
| Standard ecosystem (OAuth 2.0, OIDC, cloud IAM, gateways) | Larger than session IDs (hundreds of bytes to KBs) |
| Carries claims (roles, tenant) → fewer lookups | Claims go stale (permissions changed, user disabled) until expiry |
| Works for mobile, APIs, service-to-service | Footguns: algorithm confusion, `none`, weak HMAC keys, missing `aud` checks |
| Public-key verification lets many services verify without sharing secrets | Payload readable by holders → privacy considerations |

---

## 6. JWT Attacks & Hardening

| Attack | How it works | Defense |
|---|---|---|
| **`alg: none`** | Attacker strips signature and sets `alg` to `none`; naive libraries accept | Reject `none`; algorithm allow-list |
| **Algorithm confusion (RS256 → HS256)** | Server expects RSA; attacker signs with HMAC using the **public key** as the HMAC secret; vulnerable libraries verify with the public key as secret | Bind each key to one algorithm; allow-list; modern libraries |
| **Weak HMAC secrets** | Offline brute force of short secrets | ≥ 256-bit random secrets, or asymmetric keys |
| **`kid` injection** | `kid` used in file paths/SQL to load keys | Treat `kid` as an opaque lookup into a trusted key set only |
| **`jku` / `x5u` header abuse** | Token points to attacker-hosted keys | Ignore token-supplied key URLs; use configured JWKS endpoints only |
| Missing `aud`/`iss` checks | Token for API A accepted by API B | Validate audience and issuer |
| Token substitution (ID token used as access token) | Different token types confused | Validate `typ`, audience, and token purpose |
| Replay of stolen tokens | Bearer tokens usable by anyone | Short lifetimes, sender-constrained tokens (DPoP, mTLS), `jti` checks for one-time tokens |
| Sensitive data exposure | Payload is readable | Minimize claims; JWE if confidentiality needed |
| Long-lived tokens | Big theft window | Access tokens 5–15 min (up to ~60); refresh token rotation |

**Rule of thumb:** most "JWT is insecure" stories are **implementation/configuration** failures, not flaws in signed tokens per se — which is exactly the problem PASETO set out to reduce.

---

## 7. PASETO (Platform-Agnostic SEcurity TOkens)

### Motivation
Created by Scott Arciszewski (Paragon Initiative) as a response to JWT/JOSE's **cryptographic agility** problems: in JOSE, the token header chooses the algorithm from a large menu, which enables `none`, algorithm confusion and weak choices. PASETO removes those choices.

### Design principles
| Principle | Effect |
|---|---|
| **Versioned protocols instead of algorithm negotiation** | The version + purpose fully determine the cryptography; no `alg` header to manipulate |
| Only modern, safe primitives | No RSA-PKCS#1 v1.5, no `none`, no weak combinations |
| Two purposes | **`local`** = symmetric authenticated encryption (confidential + integrity); **`public`** = asymmetric signatures (integrity, payload readable) |
| Misuse resistance | Fewer knobs → fewer configuration mistakes |
| Keys typed by version & purpose | A key for `v4.public` can't be used as a `v4.local` key (libraries enforce) |

### Token format
```
version.purpose.payload[.footer]

v4.public.eyJzdWIiOiJ1c2VyLTEyMyIsImV4cCI6IjIwMjYtMTItMTZUMTM6MDA6MDBaIn0…sig.eyJraWQiOiJrMSJ9
└version┘└purpose┘└──────────── payload (+ signature) ─────────────┘└ footer (unencrypted, authenticated) ┘
```
| Part | Notes |
|---|---|
| Version | `v1`–`v4` (v1/v2 deprecated in favor of v3/v4) |
| Purpose | `local` or `public` |
| Payload | JSON claims (encrypted in `local`; signed but readable in `public`) |
| Footer | Optional, **authenticated but not encrypted** — e.g., key ID (`kid`) for key rotation |
| Implicit assertions (v3/v4) | Extra data bound to the token but **not stored in it** (e.g., tenant ID or device ID) — verification fails if the verifier's context differs |

### Versions (current)
| Version | `local` | `public` | When |
|---|---|---|---|
| **v4** (recommended default) | XChaCha20 encryption + BLAKE2b-MAC (encrypt-then-MAC) | **Ed25519** | Modern default |
| **v3** | AES-256-CTR + HMAC-SHA384 | ECDSA **P-384** | When NIST/FIPS-approved primitives are required |

(Check the current PASETO specification and your library for exact details.)

### Claims
Similar registered claims to JWT (`iss`, `sub`, `aud`, `exp`, `nbf`, `iat`, `jti`) but timestamps are **ISO 8601 strings**. Validation of claims (expiry, audience) is still **your responsibility** via library rules.

### Related specs
- **PASERK**: standard serialization for PASETO keys (wrapping, key IDs).

### PASETO vs JWT
| Aspect | JWT (JOSE) | PASETO |
|---|---|---|
| Algorithm selection | Header `alg` from many options → misconfiguration risk | Fixed by version/purpose → no algorithm confusion |
| Encryption | JWE (complex, many modes) | `local` purpose (simple authenticated encryption) |
| Standardization | **IETF RFCs**, universal support | Community spec (IETF draft not adopted as RFC); smaller ecosystem |
| Ecosystem | OAuth 2.0, OIDC, cloud IAM, API gateways, service meshes, identity providers | Libraries in major languages; **not usable where OAuth/OIDC require JWTs** (ID tokens, JWKS-based validation by third parties) |
| Key distribution | JWKS standard | PASERK + your own distribution |
| Revocation | Same problem (stateless) | Same problem (stateless) |
| Footguns | More | Fewer |

### When to use PASETO
| Use PASETO | Use JWT |
|---|---|
| Your own first-party system issues and verifies tokens (internal services, signed links, email verification tokens, password reset tokens, internal session tokens) | Interoperating with IdPs, OAuth 2.0/OIDC, SMART on FHIR, cloud services, gateways, partners |
| You want encrypted tokens simply (`local`) | Third parties must validate your tokens |
| Teams likely to misconfigure JOSE | Ecosystem tooling and standards compliance matter |

**Important nuance:** PASETO fixes **cryptographic misuse**, not the **architectural** issues of stateless tokens (revocation, staleness, theft/replay, where to store them in a browser).

---

## 8. Other Token Formats (awareness)

| Format | Idea | Use |
|---|---|---|
| **Opaque reference tokens** | Random string; server/AS looks it up (introspection, RFC 7662) | Revocable tokens; "phantom token" pattern (opaque outside, JWT inside behind gateway) |
| **Macaroons** (Google) | HMAC-chained tokens; holders can **add caveats** (attenuate: "only read, only until 5pm") | Delegation with restrictions |
| **Biscuit** | Public-key, offline attenuation, Datalog-based authorization rules | Decentralized authorization |
| Branca | Simple encrypted token (XChaCha20-Poly1305) | Fernet-like encrypted tokens |
| Fernet | Symmetric encrypted token (Python cryptography) | Simple internal use |
| Framework-encrypted cookies | ASP.NET Core Data Protection, Rails encrypted cookies, iron-session | Stateless sessions in cookies |
| SAML assertions | XML signed assertions | Enterprise SSO (not per-request API auth) |

---

## 9. Stateful vs Stateless: The Real Trade-offs

| Dimension | **Stateful sessions** | **Stateless tokens (JWT/PASETO/encrypted cookie)** |
|---|---|---|
| Lookup per request | Yes (store) | No (verify signature/decrypt) |
| Revocation | **Immediate** | Only at expiry (unless deny-list/introspection → reintroduces state) |
| Permission changes | Immediate | Stale until token refresh |
| Horizontal scaling | Needs shared store or sticky sessions | Any instance can verify |
| Cross-service / cross-domain | Hard (cookie scope, shared store) | Easy (token travels in headers) |
| Size on the wire | Tiny (~32–64 bytes) | Hundreds of bytes to KBs |
| Data exposure | Nothing client-side | Claims visible (JWS/PASETO public) unless encrypted |
| Operational dependency | Session store availability | Key management, JWKS availability, clock sync |
| Typical fit | Browser apps, BFFs, admin consoles | APIs, mobile, microservices, federated identity |

### The honest middle ground (what large systems do)
- **Short-lived stateless access tokens** (5–15 min) + **stateful refresh tokens/sessions** (revocable) → fast verification on hot paths, revocation within minutes.
- **Deny-lists** keyed by `jti` or `sub` for emergency revocation, with TTL = token lifetime (small, cache-friendly).
- **Continuous access evaluation** events from the IdP (user disabled, password reset) to invalidate sessions quickly.
- Browser → **BFF with server-side session**; BFF → APIs with **access tokens**.

> "Stateless JWTs for browser sessions" often ends up re-creating sessions badly: a deny-list (state), refresh logic, storage problems, and long expiries. For first-party web apps, server-side sessions are usually simpler and safer.

---

## 10. Where to Store Credentials on the Client

| Client | Recommended | Avoid |
|---|---|---|
| **Browser web app (server-rendered or SPA with BFF)** | **HttpOnly, Secure, SameSite, `__Host-` session cookie**; tokens kept server-side in BFF | Tokens in `localStorage`/`sessionStorage` (readable by any XSS) |
| SPA without backend (pure client) | Access token **in memory**; refresh via secure mechanisms (refresh token rotation; consider DPoP-bound tokens) | Long-lived tokens in storage; implicit flow |
| **Mobile apps** | OS secure storage: **iOS Keychain**, **Android Keystore** (EncryptedSharedPreferences/DataStore with Keystore keys) | Plain preferences/files |
| Desktop apps | OS credential stores (Windows Credential Manager/DPAPI, macOS Keychain) | Config files |
| CLIs | OS keychain or short-lived tokens via device flow | Plaintext in home directory (if unavoidable, restrict file permissions) |
| Services | Memory; fetched at runtime via workload identity | Hardcoded/static secrets |

### localStorage vs cookies (classic debate)
| | localStorage token | HttpOnly cookie |
|---|---|---|
| XSS | **Token exfiltrated** (attacker uses it anywhere, later) | Token not readable; XSS can still make requests **while the page is open** (session riding) |
| CSRF | Not vulnerable (not sent automatically) | Vulnerable → mitigate with SameSite + CSRF tokens |
| Verdict | XSS is common and impact is worse | **Preferred** with CSRF defenses |

---

## 11. Revocation & Logout

| Mechanism | Sessions | Stateless tokens |
|---|---|---|
| User logout | Delete session record; clear cookie | Clear client token; revoke refresh token; access token lives until expiry (keep it short) |
| "Log out all devices" | Delete all sessions for user | Revoke all refresh tokens; bump a per-user **token version/epoch** claim checked against a small cache (`token_version < current` → reject) |
| Account disabled / password reset | Delete sessions | Revoke refresh tokens + deny-list `sub` until max access-token lifetime passes; CAE events |
| Compromised signing key | — | Rotate keys (JWKS), invalidate all tokens signed with old `kid` |
| Emergency single-token revocation | Delete session | `jti` deny-list with TTL = remaining lifetime |

### Key rotation (JWT/PASETO)
```
1. Generate new key (kid = k2); publish public key in JWKS (or distribute) alongside k1
2. Wait for verifier caches to refresh
3. Start signing with k2
4. Keep k1 for verification until all k1 tokens expire
5. Remove k1
```

---

## 12. Refresh Tokens

| Practice | Detail |
|---|---|
| Purpose | Get new short-lived access tokens without re-login |
| Storage | Server-side (BFF) or secure OS storage (mobile); never in `localStorage` for public clients |
| **Rotation** | Each refresh returns a **new** refresh token; old one invalidated |
| **Reuse detection** | If an old (rotated) refresh token is presented → likely theft → revoke the whole token family, force re-login |
| Lifetimes | Sliding window (e.g., 14 days idle) + absolute maximum (e.g., 30–90 days) |
| Sender-constraining | DPoP or mTLS binding for public clients (OAuth 2.1 requires rotation or sender-constraining) |
| Scope downgrade | Refresh can return reduced scopes |
| Revocation endpoint | RFC 7009 |

---

## 13. Recommended Architectures by Client Type

### A. First-party web app (server-rendered or SPA) — **BFF / session pattern**
```
Browser ──(HttpOnly __Host- session cookie, SameSite=Lax, CSRF token)──► BFF / web server
                                                                           │ session store (Redis)
                                                                           │ holds OIDC tokens server-side
                                                                           ▼
                                                                   APIs (Authorization: Bearer <short-lived JWT>)
```
- Login via OIDC (Authorization Code + PKCE) performed by the server (confidential client).
- Browser never sees tokens; instant logout; small cookie.

### B. Mobile app
```
App ─(system browser OIDC + PKCE)→ IdP → access token (JWT, 10 min) + rotating refresh token (Keychain/Keystore)
App ─Authorization: Bearer (optionally DPoP-bound)─► API gateway → services
```

### C. Public/partner APIs
- OAuth 2.0 client credentials or authorization code → JWT access tokens (validated at gateway and services), or opaque tokens + introspection for revocability.
- High-security partners: mTLS-bound tokens.

### D. Service-to-service
- Workload identity (managed identity, Kubernetes service account federation) → short-lived JWTs; or mesh mTLS (SPIFFE) + propagated user tokens via token exchange.
- PASETO is a reasonable choice for **internal** tokens when you control both sides and don't need OAuth interoperability.

### E. One-time-use tokens (email verification, password reset, magic links, signed download links)
- Short TTL, single use (`jti` stored and marked used), bound to purpose; PASETO `local`/`public` or HMAC-signed tokens; never reusable across purposes.

---

## 14. Scaling Sessions & Tokens

| Concern | Sessions | Tokens |
|---|---|---|
| Throughput | Redis cluster handles 100K+ lookups/s per shard; add in-process cache with short TTL (seconds) for hot sessions | Signature verification: ECDSA/EdDSA verify ~tens of µs; cache validated tokens by hash for their lifetime |
| Availability | Session store HA (replicas, cluster); degraded mode policy if store unavailable (fail closed for auth) | JWKS cached locally; tolerate IdP outages until keys rotate; tokens remain verifiable |
| Multi-region | Region-affinity routing, or replicated session store (accept rare loss of sessions on failover = re-login) | Tokens verify anywhere; keys distributed globally |
| Load balancing | Avoid sticky sessions — use shared stores | No affinity needed |
| Size | Tiny cookies | Watch header sizes (large claim sets → `431` errors, CDN/proxy limits) |
| Session count | Memory ≈ active sessions × record size (e.g., 10M × 1 KB = 10 GB) | No server memory (except deny-lists) |

---

## 15. Framework Notes

### ASP.NET Core
| Topic | Detail |
|---|---|
| Cookie authentication | `AddAuthentication().AddCookie()` issues an **encrypted, signed authentication ticket in a cookie** (stateless by default) using the **Data Protection** API |
| **Data Protection key ring** | In a web farm/Kubernetes, **all instances must share the key ring** (e.g., persist to Azure Blob/Redis/database and protect with Key Vault); otherwise cookies issued by one pod fail on another and users get logged out after redeploys |
| Server-side session option | `ITicketStore` (`SessionStore`) to keep the ticket in Redis/DB and only a reference in the cookie → smaller cookies, revocation |
| JWT bearer | `AddJwtBearer()` with `Authority`/`Audience`; validation parameters (valid algorithms, issuers, clock skew) |
| Anti-forgery | Built-in CSRF tokens for forms; `[ValidateAntiForgeryToken]` |
| BFF | Duende BFF / YARP-based BFFs; OIDC handler (`AddOpenIdConnect`) with `SaveTokens` server-side |
| PASETO | Community libraries (e.g., Paseto.Core) — evaluate maintenance before adopting |

### Java / Spring
| Topic | Detail |
|---|---|
| Sessions | Servlet `HttpSession`; **Spring Session** with Redis/JDBC for shared sessions |
| JWT resource servers | Spring Security OAuth2 Resource Server (`jwt().jwkSetUri(...)`), Nimbus JOSE+JWT |
| CSRF | Enabled by default for browser sessions |
| PASETO | jpaseto, paseto4j |

---

## 16. Decision Guide

```
Who is the client?
├─ Browser, first-party app → Server-side session in __Host- HttpOnly SameSite cookie (BFF if APIs need tokens)
├─ Mobile/desktop app → OIDC + PKCE; short-lived JWT access token + rotating refresh token in OS secure storage
├─ Third-party/partner API client → OAuth 2.0 tokens (JWT or opaque + introspection); mTLS/DPoP for high security
├─ Internal service → Workload identity tokens / mesh mTLS; PASETO acceptable for first-party internal tokens
└─ One-time links (reset, verify) → Short-lived single-use signed tokens (PASETO or HMAC), purpose-bound

Need instant revocation for everything? → Sessions or opaque tokens (stateful)
Need verification across many services/regions without lookups? → Short-lived JWTs (+ refresh/revocation strategy)
Must interoperate with IdPs/OAuth/OIDC? → JWT
Full control of both ends, want fewer crypto footguns? → PASETO (v4)
```

---

## 17. Healthcare / Enterprise Considerations
- **PHI never in token payloads** (JWT and PASETO `public` payloads are readable); use opaque IDs.
- Shorter idle timeouts for clinical workstations; re-authentication or step-up for sensitive actions (viewing restricted records, e-prescribing).
- Shared workstation scenarios: fast user switching, automatic logoff, badge-tap re-auth (SSO with session lock).
- Audit logs of session creation, elevation and termination.
- SMART on FHIR apps use OAuth 2.0 JWT/opaque access tokens — PASETO is not an option there.
- Enterprise SSO (hospital IdPs via OIDC/SAML) → your app still creates its **own session** after federation.

---

## 18. Interview Usage

### Phrases to have ready
- "Cookies are a transport; sessions and tokens are state models — you can put a session ID or a JWT in a cookie."
- "For first-party browser apps I'd use a server-side session in a `__Host-`, HttpOnly, Secure, SameSite cookie, because it gives instant revocation and keeps tokens away from JavaScript."
- "JWTs shine for APIs and distributed verification: short-lived, asymmetric signatures, validated against JWKS with an algorithm allow-list, issuer, audience and type checks."
- "Most JWT vulnerabilities are misconfiguration — `none`, algorithm confusion, weak HMAC keys, missing audience checks."
- "PASETO removes algorithm agility by tying cryptography to versions; v4 uses Ed25519 for public tokens and XChaCha20 with BLAKE2b for local ones. It fixes crypto footguns, not revocation, and it doesn't fit OAuth/OIDC ecosystems."
- "Stateless tokens trade revocation for scalability, so I keep access tokens short and make refresh tokens rotating and revocable."
- "In ASP.NET Core on Kubernetes, the Data Protection key ring must be shared across pods or cookie auth breaks."

---

## 19. Practice Questions (with short answers)

**Q1. Are cookies and JWTs alternatives?**
No. Cookies are a transport mechanism; a JWT is a token format. A cookie can carry a session ID or a JWT; a JWT can travel in a cookie or an Authorization header.

**Q2. Why are server-side sessions still recommended for browser apps?**
Instant revocation, tiny cookies, no tokens exposed to JavaScript, simple permission changes, mature CSRF defenses — and scaling is solved with a shared store like Redis.

**Q3. What cookie attributes should a session cookie have?**
`Secure`, `HttpOnly`, `SameSite=Lax` (or `Strict`), `Path=/`, no `Domain`, `__Host-` prefix, short server-side idle and absolute timeouts.

**Q4. How does SameSite prevent CSRF, and why might you still need CSRF tokens?**
SameSite stops the browser sending the cookie on cross-site subresource requests/POSTs. Defense in depth is still recommended: Lax allows top-level GETs, older browsers vary, same-site subdomains can attack each other, and state-changing GETs exist in legacy apps.

**Q5. How do you revoke a JWT before it expires?**
Keep lifetimes short; revoke refresh tokens; use a `jti`/`sub` deny-list or per-user token version checked from a small cache; use introspection/opaque tokens where immediate revocation is mandatory; rotate keys for mass revocation.

**Q6. What is algorithm confusion?**
A verifier expecting RS256 is tricked into HS256 verification using the public key as the HMAC secret, letting attackers forge tokens. Prevent by binding keys to algorithms and allow-listing algorithms.

**Q7. HS256 or RS256/ES256?**
Asymmetric (ES256/EdDSA/RS256) when multiple services verify tokens — only the issuer can sign. HS256 only when the same party signs and verifies, with a strong random secret.

**Q8. What problem does PASETO solve, and what doesn't it solve?**
It removes cryptographic agility and unsafe options (no `alg` header, no `none`, versioned modern primitives, simple encryption). It doesn't solve revocation, theft, storage or staleness, and it lacks OAuth/OIDC interoperability.

**Q9. PASETO `local` vs `public`?**
`local`: symmetric authenticated encryption — payload confidential, only key holders can read/create. `public`: asymmetric signatures — payload readable, anyone with the public key can verify, only the private key holder can sign.

**Q10. Where should a SPA store tokens?**
Preferably nowhere in the browser: use a BFF with an HttpOnly session cookie. Without a BFF, keep access tokens in memory, use rotating (and ideally sender-constrained) refresh tokens, and harden against XSS.

**Q11. What's session fixation and how do you prevent it?**
An attacker plants a known session ID in the victim's browser before login, then uses it after the victim authenticates. Regenerate the session ID on login and privilege changes, and reject unknown IDs.

**Q12. Users get logged out randomly after scaling an ASP.NET Core app to multiple pods. Why?**
Cookie tickets are encrypted with Data Protection keys; each pod has its own key ring, so cookies issued by one pod can't be decrypted by another (and keys are lost on redeploy). Persist and share the key ring (blob storage/Redis/DB, protected by Key Vault).

---

## 20. One-Page Cheat Sheet

```
HTTP is stateless → carry login state per request
Transport (cookie vs Authorization header) ≠ state model (session ID vs self-contained token)
Cookies: Secure, HttpOnly, SameSite (Lax default; Strict; None needs Secure), host-only (no Domain), Path=/,
         __Host- prefix, ~4 KB; threats: XSS (HttpOnly), CSRF (SameSite + tokens + Origin checks),
         fixation (rotate ID), tossing (__Host-)
Sessions: random ≥128-bit ID → server store (Redis/DB); rotate on login/elevation; idle + absolute timeouts;
          instant revocation; shared store instead of sticky sessions
JWT (RFC 7519/7515/8725/9068): header.payload.signature; signed ≠ encrypted; claims iss/sub/aud/exp/nbf/iat/jti;
     prefer ES256/EdDSA (or RS256) + JWKS by kid; validate alg allow-list, sig, iss, aud, exp/nbf, typ, scopes, tenant
JWT attacks: alg none, RS→HS confusion, weak HMAC secrets, kid injection, jku/x5u, missing aud, token substitution, replay
PASETO: version.purpose.payload.footer; no alg header; v4 (local: XChaCha20+BLAKE2b, public: Ed25519), v3 (NIST: AES-CTR+HMAC-SHA384, P-384);
        footer for kid, implicit assertions; PASERK keys; fewer footguns; not an IETF RFC; not for OAuth/OIDC
Stateful vs stateless: revocation & freshness vs lookup-free scale; hybrid = short access tokens + revocable refresh/session
Storage: browser → HttpOnly cookie (BFF); mobile → Keychain/Keystore; never localStorage for long-lived tokens
Revocation: delete session; short tokens; refresh rotation + reuse detection; jti/sub deny-list; token version; key rotation
Architectures: web → BFF + session; mobile → OIDC+PKCE + rotating refresh; partners → OAuth (JWT/opaque);
               internal → workload identity/mTLS (PASETO OK first-party); one-time links → single-use purpose-bound tokens
ASP.NET Core: cookie auth = Data Protection-encrypted ticket → share key ring across pods; ITicketStore for server-side;
              AddJwtBearer for APIs; Spring Session for Java
Healthcare: no PHI in tokens, short idle timeouts, step-up for sensitive actions, audit, SMART on FHIR uses OAuth/JWT
```
