# Security Architecture: OAuth 2.1/OIDC, Zero Trust, Secrets & Multi-Tenant Isolation — System Design Notes

> Goal: design authentication, authorization, secrets management and tenant isolation for modern distributed systems; know which OAuth/OIDC flows to use and why; apply zero-trust principles to users, devices and workloads; and explain trade-offs clearly in interviews.
>
> Progression: **Security Principles & Threat Modeling → Identity Basics (AuthN vs AuthZ) → OAuth 2.0 → OAuth 2.1 & Security BCP → Flows by Client Type → Tokens (JWT, opaque, lifetimes, revocation) → Sender-Constrained Tokens (DPoP, mTLS) → Advanced OAuth (PAR, RAR, token exchange, step-up) → OpenID Connect → Browser & SPA Patterns (BFF) → Service-to-Service & Workload Identity → Authorization Models (RBAC, ABAC, ReBAC, policy engines) → Zero Trust → Secrets Management → Encryption & Key Management → Multi-Tenant Isolation → Supply Chain & Platform Security → Audit & Compliance → Worked Example → Interview Q&A**
>
> Related notes: `tls-system-design-notes.md` (mTLS, certificates, SPIFFE), `api-gateway-rate-limiting-api-design-notes.md` (gateway auth, OWASP API Top 10), `service-discovery-service-mesh-notes.md` (mesh identity & authz), `observability-system-design-notes.md` (PHI in telemetry, audit logs), `database-scaling-system-design-notes.md` (tenant sharding).

---

## 1. Security Principles

| Principle | Meaning in practice |
|---|---|
| **Least privilege** | Every user, service and token gets only the permissions it needs, for only as long as it needs them |
| **Defense in depth** | Multiple independent layers (edge WAF, gateway auth, service authz, DB permissions, encryption) so one failure isn't a breach |
| **Zero trust** | Never trust based on network location; verify identity and context on every request |
| **Secure by default** | Deny by default; safe defaults in libraries, templates and infrastructure modules |
| **Minimize attack surface** | Fewer exposed endpoints, ports, dependencies, privileges and stored data |
| **Separation of duties** | No single person/system can complete a sensitive action alone (deploy approvals, key custodians) |
| **Fail securely** | Errors deny access rather than allow it (but avoid making auth outages total outages — design for availability of auth) |
| **Short-lived credentials** | Prefer tokens/certificates that expire in minutes/hours over long-lived secrets |
| **Assume breach** | Design to limit blast radius and detect lateral movement |
| **Data minimization** | Don't collect or retain what you don't need (especially PII/PHI) |

### Threat modeling (do it early)
**STRIDE** per component/data flow:
| Threat | Violates | Example | Mitigation |
|---|---|---|---|
| **S**poofing | Authentication | Forged JWT, stolen API key | Strong authN, signature validation, MFA, mTLS |
| **T**ampering | Integrity | Modified request/message in transit | TLS, signatures, integrity checks |
| **R**epudiation | Non-repudiation | User denies an action | Audit logs, signed records |
| **I**nformation disclosure | Confidentiality | IDOR exposing other tenants' data | Authorization checks, encryption, minimization |
| **D**enial of service | Availability | API flooding, expensive queries | Rate limits, quotas, WAF, timeouts |
| **E**levation of privilege | Authorization | User calls admin endpoint | Function-level authz, least privilege |

Process: draw data-flow diagram → mark **trust boundaries** (internet ↔ edge, service ↔ DB, tenant ↔ tenant) → enumerate threats per boundary → mitigations → track as backlog items. Revisit on architecture changes.

---

## 2. Identity Basics

| Term | Meaning |
|---|---|
| **Authentication (AuthN)** | Proving who you are (user, device, workload) |
| **Authorization (AuthZ)** | Deciding what you may do |
| Identity Provider (IdP) | System that authenticates users and issues identity assertions (Microsoft Entra ID, Okta, Auth0, Keycloak, Amazon Cognito, Google, Ping) |
| Authorization Server (AS) | OAuth component that issues access tokens (often the same product as the IdP) |
| Resource Server (RS) | API that accepts access tokens |
| Client | Application requesting tokens (web app, SPA, mobile app, service, CLI) |
| Federation | Trusting identities from another domain (SAML, OIDC between organizations, hospital IdP → SaaS) |
| SSO | One login across many apps |
| MFA | Multiple factors: knowledge (password), possession (device/key), inherence (biometric) |

### Authentication methods (strength order, roughly)
| Method | Notes |
|---|---|
| Password only | Weak; phishable; credential stuffing |
| Password + SMS/email OTP | Better; SMS vulnerable to SIM swap |
| TOTP authenticator apps | Better; still phishable via real-time proxies |
| Push notifications with number matching | Good; mitigates MFA fatigue attacks |
| **Passkeys / WebAuthn / FIDO2** | **Phishing-resistant** (origin-bound public-key credentials); recommended direction |
| Smart cards / hardware keys, certificate-based auth | Phishing-resistant; enterprise/government |

---

## 3. OAuth 2.0 Fundamentals

OAuth 2.0 (RFC 6749) is a **delegated authorization** framework: a client obtains an **access token** to call an API on behalf of a user (or itself), **without handling the user's password**.

> OAuth is **not** an authentication protocol by itself — OpenID Connect adds authentication on top.

### Roles & flow (Authorization Code)
```
User (Resource Owner)      Client (App)            Authorization Server         Resource Server (API)
       │  1. click "Login"     │                           │                              │
       │◄──────────────────────│ 2. redirect to /authorize │                              │
       │──────────── 3. authenticate + consent ───────────►│                              │
       │◄─────────── 4. redirect back with ?code=… ────────│                              │
       │──────────────────────►│ 5. POST /token (code +    │                              │
       │                       │    code_verifier/secret) ►│                              │
       │                       │◄── 6. access token (+ refresh token, + ID token if OIDC)  │
       │                       │── 7. GET /patients  Authorization: Bearer <token> ──────►│
       │                       │◄───────────────── 8. data (after validating token) ──────│
```

### Key concepts
| Concept | Meaning |
|---|---|
| **Access token** | Short-lived credential presented to APIs (JWT or opaque) |
| **Refresh token** | Longer-lived credential to obtain new access tokens without user interaction |
| **Scopes** | Coarse permissions requested by the client (`orders:read`, `patient/Observation.rs`) |
| **Audience (`aud`)** | Which API the token is for — APIs must reject tokens meant for others |
| Redirect URI | Where the AS sends the user back; must be **exactly registered** |
| `state` | CSRF protection for the redirect |
| Confidential client | Can keep a secret (server-side web app, backend service) |
| Public client | Can't keep a secret (SPA, mobile, desktop, CLI) |
| Consent | User approves the client's requested scopes (often skipped for first-party apps) |

---

## 4. OAuth 2.1 and the Security BCP

**OAuth 2.1** (IETF draft consolidating years of best practice; verify current status) and the **OAuth 2.0 Security Best Current Practice (RFC 9700, 2025)** change what "correct OAuth" means:

| Change | Reason |
|---|---|
| **PKCE required for all clients using authorization code** (RFC 7636) | Prevents authorization code interception/injection, even for confidential clients |
| **Implicit grant removed** (`response_type=token`) | Tokens in URL fragments leak (history, referrers, extensions); no sender binding |
| **Resource Owner Password Credentials grant removed** | Client handles user passwords; breaks MFA/SSO; phishing-friendly |
| **Exact redirect URI matching** | No wildcard/partial matching (open redirect & code theft) |
| **Bearer tokens not allowed in query strings** | URLs get logged/leaked |
| **Refresh tokens for public clients must be sender-constrained or rotated** | Stolen refresh tokens are long-lived keys |
| Recommend sender-constrained access tokens (DPoP/mTLS) | Mitigate token theft/replay |
| Avoid open redirectors, use `state`/PKCE for CSRF | Redirect-based attacks |

### PKCE (Proof Key for Code Exchange)
```
1. Client generates random code_verifier (43–128 chars)
2. code_challenge = BASE64URL(SHA256(code_verifier)), method S256
3. /authorize?…&code_challenge=…&code_challenge_method=S256
4. /token with code + code_verifier → AS checks hash matches
```
An attacker who steals the `code` can't redeem it without the verifier.

---

## 5. Choosing the Right Flow

| Client type | Flow | Notes |
|---|---|---|
| **Server-side web app** (ASP.NET Core MVC, Spring) | Authorization Code + PKCE (confidential client) | Tokens stay on the server; session cookie to browser |
| **SPA** (React/Angular) | Authorization Code + PKCE — **preferably via a BFF** (§9) | Avoid storing tokens in browser storage |
| **Mobile / desktop app** | Authorization Code + PKCE using the **system browser** (ASWebAuthenticationSession, Custom Tabs) — RFC 8252 | Never embedded WebViews for login (credential capture risk); claimed HTTPS redirect URIs / app links |
| **Service-to-service (no user)** | **Client Credentials** | Prefer private_key_jwt or mTLS client auth over shared secrets; or workload identity federation |
| **Devices with limited input** (TVs, CLIs, IoT consoles) | **Device Authorization Grant** (RFC 8628) | User completes login on a phone/laptop; beware device-code phishing |
| Backend acting on behalf of a user calling another API | **Token Exchange** (RFC 8693) / On-Behalf-Of (Entra OBO) | Downscoped tokens with correct audience per hop |
| Decoupled auth (call center, POS) | CIBA (Client-Initiated Backchannel Authentication) | User approves on their own device |
| Healthcare apps (EHR launch) | **SMART on FHIR** (Authorization Code + PKCE, launch context, FHIR scopes) | `patient/*.rs`, `user/*.cruds`, `launch/patient` |
| ❌ Implicit, ❌ Password grant | Don't use | Removed in OAuth 2.1 |

### Client authentication to the token endpoint (strongest → weakest)
| Method | Notes |
|---|---|
| **mTLS** (`tls_client_auth`, `self_signed_tls_client_auth`) | Certificate-based, enables certificate-bound tokens |
| **private_key_jwt** | Client signs a JWT assertion with its private key; no shared secret transmitted |
| Workload identity federation | Client presents a platform-issued token (Kubernetes SA token, GitHub OIDC token) instead of a stored secret |
| client_secret_basic/post | Shared secret — must be stored, rotated, can leak |

---

## 6. Tokens

### JWT vs opaque access tokens
| | **JWT (self-contained)** | **Opaque (reference)** |
|---|---|---|
| Validation | Locally: verify signature (JWKS), `iss`, `aud`, `exp`, `nbf` | Call AS **introspection** endpoint (RFC 7662), cache results |
| Latency | No network call | Introspection call (cache helps) |
| Revocation | Hard — valid until expiry | Immediate (AS lookup) |
| Size | Larger (claims) | Small |
| Privacy | Claims readable by anyone holding it (base64, not encrypted) | Contents hidden |
| Typical | APIs at scale, microservices | High-security/revocation-sensitive, third-party clients ("phantom token": opaque outside, JWT inside via gateway exchange) |

### JWT anatomy & validation checklist
```
header.payload.signature
{ "alg": "RS256", "kid": "2026-11-key", "typ": "at+jwt" }
{ "iss": "https://login.example.com", "sub": "user-8f3a", "aud": "https://api.example.com",
  "exp": 1764660000, "iat": 1764659100, "nbf": 1764659100, "jti": "a1b2…",
  "client_id": "portal-web", "scope": "appointments:read appointments:write",
  "tenant_id": "hosp-042", "roles": ["clinician"] }
```
Validation must check:
1. **Signature** with keys from the issuer's **JWKS** (cache, honor `kid`, handle rotation).
2. **`alg` allow-list** — never accept `none`; don't let the token choose between HMAC/RSA (algorithm confusion attacks).
3. **`iss`** equals the expected issuer.
4. **`aud`** contains this API's identifier.
5. **`exp`/`nbf`** with small clock skew allowance.
6. `typ` = `at+jwt` (RFC 9068) to avoid accepting ID tokens as access tokens.
7. Required scopes/claims for the operation.
8. Tenant claim matches the resource's tenant (multi-tenancy).

Use well-tested libraries (Microsoft.IdentityModel / `AddJwtBearer`, Nimbus, jose) — never hand-roll JWT validation.

### Token lifetimes (typical)
| Token | Lifetime | Notes |
|---|---|---|
| Access token | **5–60 minutes** | Short limits damage of theft; JWTs can't be easily revoked |
| Refresh token | Hours → weeks (sliding + absolute max) | **Rotation**: each use returns a new refresh token; reuse of an old one = theft signal → revoke the family |
| ID token | Minutes | For the client only |
| Authorization code | ≤ 1 minute, single use | |
| Session cookie (BFF) | Session-length with idle timeout | Server-side session |

### Revocation strategies
| Strategy | Notes |
|---|---|
| Short access token lifetimes | Main mitigation for JWTs |
| Refresh token revocation (RFC 7009) | Logout, password change, admin action |
| Introspection for sensitive APIs | Real-time status |
| Deny-lists of `jti`/`sub` with TTL ≤ token lifetime | Emergency revocation at gateways |
| **Continuous Access Evaluation** (CAEP / Shared Signals Framework; Entra CAE) | IdP pushes events (user disabled, risk detected, IP changed) → resources revoke sessions in near real time |

### Where clients store tokens
| Client | Storage |
|---|---|
| Server web app / BFF | Server-side session store (encrypted), cookie holds session ID |
| SPA without BFF | In memory (lost on refresh) — avoid localStorage/sessionStorage (XSS exfiltration) |
| Mobile | Keychain (iOS) / Keystore (Android) |
| Services | Memory; fetched at runtime from token endpoint |

---

## 7. Sender-Constrained Tokens

**Bearer token problem:** whoever holds the token can use it. Stolen tokens (logs, XSS, malicious proxies, compromised devices) are replayable.

| Mechanism | How | Use |
|---|---|---|
| **DPoP** (RFC 9449) | Client holds a key pair; each request includes a `DPoP` proof JWT signed with the private key (method, URL, timestamp, token hash); token is bound to the public key thumbprint (`cnf.jkt`) | SPAs, mobile, public clients (application-layer, no TLS client certs needed) |
| **mTLS certificate-bound tokens** (RFC 8705) | Token includes thumbprint of the client certificate (`cnf.x5t#S256`); API verifies the TLS client cert matches | B2B, open banking (FAPI), service-to-service |
| Token binding | Deprecated | — |

Required in high-security profiles such as **FAPI 2.0** (financial-grade API: PAR + PKCE + sender-constrained tokens + strict client auth).

---

## 8. Advanced OAuth Building Blocks

| Spec | Purpose |
|---|---|
| **PAR** – Pushed Authorization Requests (RFC 9126) | Client POSTs authorization parameters directly to the AS and gets a `request_uri` → parameters can't be tampered with in the browser, smaller URLs |
| **RAR** – Rich Authorization Requests (RFC 9396) | Fine-grained `authorization_details` JSON (e.g., "pay ₹5,000 to account X") instead of coarse scopes |
| **Resource Indicators** (RFC 8707) | Client specifies target API(s) → tokens with correct, narrow audience |
| **Token Exchange** (RFC 8693) | Exchange one token for another (impersonation/delegation, downscoping, cross-domain) — microservice call chains, gateway → internal tokens |
| **JWT Access Token profile** (RFC 9068) | Standard claims for JWT access tokens |
| **Step-Up Authentication** (RFC 9470) | API responds with `insufficient_user_authentication` requiring higher `acr` / recent `auth_time` → client re-authenticates with MFA (e.g., before viewing sensitive records or transferring money) |
| Dynamic Client Registration (RFC 7591) | Programmatic client onboarding (SMART on FHIR, open banking) |
| Authorization Server Metadata (RFC 8414) | Discovery document for endpoints and capabilities |
| JWT-Secured Authorization Request (JAR, RFC 9101) | Signed request objects |

---

## 9. OpenID Connect (OIDC)

OIDC = **authentication layer on top of OAuth 2.0**. Adds:
| Element | Purpose |
|---|---|
| `openid` scope | Turns an OAuth request into an OIDC authentication request |
| **ID token** (JWT) | Assertion **for the client** about the authentication event: `iss`, `sub`, `aud` (= client_id), `exp`, `iat`, `nonce`, `auth_time`, `acr`, `amr`, optional profile claims |
| **UserInfo endpoint** | Fetch user claims with the access token |
| Discovery (`/.well-known/openid-configuration`) | Endpoints, JWKS URI, supported algorithms |
| `nonce` | Binds ID token to the client's session (replay protection) |
| Standard scopes | `profile`, `email`, `address`, `phone`, `offline_access` (refresh tokens) |
| Logout | RP-initiated logout, front-channel and **back-channel logout** (IdP notifies apps server-to-server) |

### ID token vs access token (classic interview question)
| | ID token | Access token |
|---|---|---|
| Audience | **The client app** | **The API (resource server)** |
| Purpose | "Who logged in, how and when" | "What the bearer may access" |
| Sent to APIs? | **Never** | Yes |
| Format | Always JWT | JWT or opaque |

### OIDC vs SAML
| | OIDC | SAML 2.0 |
|---|---|---|
| Format | JSON/JWT | XML assertions |
| Best for | Modern web, mobile, SPAs, APIs | Enterprise SSO (legacy), many hospital/enterprise IdPs |
| Mobile/API friendliness | High | Low |
Many SaaS products support both for enterprise federation; an internal broker (Keycloak, Entra External ID, Auth0) can normalize to OIDC.

### Enterprise SaaS identity features
- **Per-tenant SSO**: each customer connects its own IdP (OIDC/SAML); home-realm discovery by email domain or tenant subdomain.
- **SCIM** (System for Cross-domain Identity Management) for automated user provisioning/deprovisioning from customer IdPs.
- Just-in-time provisioning on first login.

---

## 10. Browser & SPA Security Patterns

### The BFF (Backend-for-Frontend) / token handler pattern — recommended for SPAs
```
Browser (SPA) ──HTTP-only, Secure, SameSite cookie──► BFF (same site)
                                                       │ holds tokens server-side (session store)
                                                       │ OIDC code + PKCE as confidential client
                                                       └──► APIs with access token (Authorization: Bearer)
```
| Benefit | Detail |
|---|---|
| Tokens never reach JavaScript | XSS can't exfiltrate tokens (it can still act within the session while present) |
| Confidential client | Stronger client authentication, refresh tokens kept server-side |
| Simpler SPA | No token handling, silent renew or iframe hacks (third-party cookie restrictions break those anyway) |
Implementation examples: Duende BFF (ASP.NET Core), YARP-based BFFs, Curity token handler, Spring Cloud Gateway TokenRelay.

### Cookie & browser hardening
| Control | Setting |
|---|---|
| Session cookie | `HttpOnly; Secure; SameSite=Lax/Strict; __Host-` prefix; short idle timeout |
| CSRF | SameSite cookies + anti-forgery tokens for state-changing requests (or custom header check) |
| XSS | Output encoding, framework auto-escaping, **Content Security Policy** (nonces/hashes, no `unsafe-inline`), Trusted Types |
| Clickjacking | `frame-ancestors` CSP |
| Transport | HSTS (preload), TLS 1.2+ |
| CORS | Allow-list specific origins; never `*` with credentials |
| Third-party scripts | Subresource Integrity, minimize, isolate |

---

## 11. Service-to-Service Authentication & Workload Identity

### Options
| Approach | How | Pros | Cons |
|---|---|---|---|
| Network trust (VPC/IP allow-lists) | "Inside the network = trusted" | Simple | **Not zero trust**; lateral movement after one compromise |
| Shared API keys/secrets | Static secret per caller | Simple | Leaks, rotation pain, no identity granularity |
| **mTLS with workload identity** | Each workload has an X.509 identity (SPIFFE ID) via mesh/SPIRE | Strong, transparent with a mesh, no secrets in apps | Certificate infrastructure |
| **OAuth client credentials** | Services get short-lived JWTs from the AS | Claims/scopes, works through proxies | Needs client credentials → use federation |
| **Workload identity federation** | Platform-issued identity token exchanged for cloud/AS tokens | **No stored secrets** | Platform-specific setup |
| Mesh + JWT | mTLS for workload identity + propagated user JWT for end-user context | Defense in depth | More moving parts |

### Workload identity federation (eliminate stored secrets)
| Platform | Mechanism |
|---|---|
| **Azure** | **Managed identities** (VMs, App Service, Functions, Container Apps); **AKS Workload Identity** (Kubernetes service account token federated to an Entra app/managed identity) |
| **AWS** | **IAM roles** for EC2/Lambda/ECS tasks; **EKS Pod Identity** / IRSA (service account → IAM role); IAM Roles Anywhere (X.509 for on-prem) |
| **GCP** | Service accounts attached to workloads; GKE Workload Identity Federation |
| **CI/CD** | **GitHub Actions / GitLab / Azure DevOps OIDC tokens** → federated credentials in Azure/AWS/GCP → deploy without long-lived cloud keys |
| Kubernetes | Projected service account tokens (audience-bound, short-lived) |
| Cross-platform | SPIFFE/SPIRE → JWT-SVIDs accepted by cloud providers via federation |

### Propagating user identity through service calls
| Pattern | Trade-off |
|---|---|
| Forward the original user token | Simple; but token audience must include downstream APIs (broad tokens), leaks if a service is compromised |
| **Token exchange / OBO per hop** | Downscoped, correct audience per service; more AS calls (cache) |
| Gateway mints internal token ("phantom token" / internal JWT) with user + tenant context | Central control; internal services trust gateway-signed tokens only (verify signature, not headers) |
| Headers like `X-User-Id` | ❌ Only if cryptographically protected (signed token) and channel authenticated (mTLS) — plain headers are spoofable |

**Confused deputy** risk: a service with broad privileges performs actions on behalf of a caller without checking the caller's rights → always authorize the **end user's** permissions for the target resource, not just the calling service.

---

## 12. Authorization Models

| Model | How decisions are made | Pros | Cons | Example |
|---|---|---|---|---|
| **RBAC** | Roles → permissions; users assigned roles | Simple, auditable | Role explosion; poor at per-resource rules | `admin`, `clinician`, `billing-clerk` |
| **ABAC** | Policies over attributes of subject, resource, action, environment | Expressive (time, location, department, sensitivity) | Harder to reason/audit | "Clinicians may read records of patients in their department during an active encounter" |
| **ReBAC** (Relationship-based) | Graph of relationships (Google **Zanzibar**) | Natural for sharing/hierarchies (docs, folders, orgs) at scale | Requires relationship store and consistency handling | "User can view doc if editor of parent folder" |
| ACLs | Per-resource lists of principals | Simple per object | Hard to manage at scale | File shares |
| PBAC (policy-based) | Externalized policies (any model) | Central, testable, versioned policies | Extra component/latency | OPA, Cedar |

### Policy engines & services
| Tool | Notes |
|---|---|
| **OPA (Open Policy Agent)** + Rego | General-purpose; Kubernetes admission (Gatekeeper), Envoy ext_authz, app sidecar/library |
| **Cedar** + Amazon Verified Permissions | Analyzable policy language (RBAC + ABAC), formal verification friendly |
| **OpenFGA**, SpiceDB, Permify | Zanzibar-style ReBAC |
| Casbin | Library-based (multiple models) |
| Cloud IAM | AWS IAM policies, Azure RBAC + ABAC conditions, GCP IAM |

### Where to enforce
```
Edge/Gateway:    authenticated? token valid? coarse scopes? rate limits?
Service:         function-level (may this user call this operation?)
Domain/data:     object-level (does this user/tenant own THIS record?)  ← most breaches here (BOLA/IDOR)
Database:        row-level security as a backstop, least-privilege DB roles
```
**Pattern:** PEP (policy enforcement point, in the service/gateway) asks PDP (policy decision point, engine) with subject/resource/action/context; cache decisions carefully; log decisions for audit.

### Healthcare-specific authorization
- **Break-the-glass**: emergency access override with mandatory justification, alerting and post-hoc review.
- Consent and sensitivity labels (e.g., mental health, HIV records with restricted access).
- Care-team relationships (ReBAC fits well) and encounter context.
- SMART on FHIR scopes for apps; patient-facing apps limited to the patient's own data.

---

## 13. Zero Trust Architecture

**Core idea (NIST SP 800-207, Google BeyondCorp):** no implicit trust based on network location. Every access request is **authenticated, authorized and encrypted**, using identity and context, evaluated continuously.

### Principles
| Principle | Implementation |
|---|---|
| **Verify explicitly** | Strong identity for users (MFA/passkeys), devices (managed, compliant), workloads (SPIFFE/managed identities) |
| **Least-privilege access** | Just-in-time / just-enough access, short-lived credentials, per-app access instead of network-level VPN |
| **Assume breach** | Microsegmentation, encryption everywhere, continuous monitoring, limit blast radius |
| Context-aware decisions | Device posture, location, risk score, time, behavior |
| Continuous evaluation | Re-evaluate sessions when context changes (CAE, session revocation) |

### Architecture components (NIST terms)
```
Subject (user/device/workload) ──► Policy Enforcement Point (PEP: identity-aware proxy, gateway, sidecar)
                                         │ asks
                                         ▼
                           Policy Decision Point (PDP: Policy Engine + Policy Administrator)
                                         │ uses signals
            Identity (IdP/MFA), device management (MDM/EDR), threat intel, SIEM, data classification
```

### Zero trust for different access paths
| Access | Traditional | Zero trust |
|---|---|---|
| Employees → internal apps | VPN into the network | **Identity-aware proxy / ZTNA** (Entra Private Access/App Proxy, Cloudflare Access, Zscaler Private Access, Google IAP) with SSO, MFA, device compliance per app |
| Admins → servers | SSH keys, bastions | Short-lived SSH certificates, just-in-time access (Entra PIM, AWS Systems Manager Session Manager, Teleport), session recording |
| Service → service | Flat network trust | mTLS workload identity + authorization policies (mesh), network policies as additional layer |
| Workload → cloud APIs | Access keys | Managed identities / workload identity federation |
| CI/CD → cloud | Long-lived deploy keys | OIDC federation, scoped roles, approvals |
| Data access | Network-protected DB | Identity-based DB auth (Entra auth for Azure SQL/Postgres, IAM DB auth), private endpoints, encryption, row-level security |

### Microsegmentation
- Kubernetes NetworkPolicies / Cilium policies (default deny per namespace).
- Cloud security groups/NSGs per tier; private endpoints instead of public service endpoints.
- Mesh AuthorizationPolicies (identity-based, not IP-based).

### Privileged access management
- No standing admin rights: **just-in-time elevation** with approval and time limits (Entra PIM, AWS IAM Identity Center with temporary elevation).
- Separate admin accounts and privileged access workstations.
- Break-glass accounts: few, monitored, stored offline credentials, tested regularly.

---

## 14. Secrets Management

### What counts as a secret
Database passwords, API keys, OAuth client secrets, signing keys, TLS private keys, encryption keys, webhook signing secrets, connection strings, SSH keys, tokens for third parties.

### Anti-patterns
| Anti-pattern | Risk |
|---|---|
| Secrets in source code / Git history | Leaked forever (public repos scanned by attackers within minutes) |
| Secrets in container images | Anyone with image access gets them |
| Secrets in plain environment variables visible in consoles, crash dumps, `/proc`, logs | Leakage |
| Shared secrets across environments/services | Blast radius, no attribution |
| Long-lived, never-rotated secrets | Indefinite exposure after leak |
| Secrets in CI logs | Leakage |
| Kubernetes Secrets assumed "encrypted" | Base64 by default; need encryption at rest (KMS provider) + RBAC |

### Hierarchy of better options
```
Best:  No secret at all — managed identity / workload identity federation / IAM roles
       ↓
       Short-lived dynamic credentials (Vault dynamic DB creds, cloud STS tokens) generated per workload
       ↓
       Secrets in a secrets manager, fetched at runtime with identity-based access, auto-rotated
       ↓
Worst: Static secrets in config/code
```

### Secret stores
| Tool | Notes |
|---|---|
| **Azure Key Vault** | Secrets, keys (HSM-backed option, Managed HSM), certificates; RBAC; managed identity access; rotation policies; Key Vault references in App Service/Functions |
| **AWS Secrets Manager** | Rotation via Lambda (native for RDS etc.); SSM Parameter Store for simpler config |
| GCP Secret Manager | Versioned secrets, IAM |
| **HashiCorp Vault / OpenBao** | Dynamic secrets (DB, cloud, PKI), leasing & revocation, transit encryption, many auth methods (Kubernetes, OIDC, AppRole) |
| Kubernetes integration | **Secrets Store CSI Driver** (mount from Key Vault/Secrets Manager/Vault), **External Secrets Operator** (sync to K8s Secrets), Vault Agent injector |
| GitOps-friendly encryption | SOPS (with KMS/age), Sealed Secrets |
| Developer machines | `dotnet user-secrets`, 1Password/Bitwarden CLI, `az login`/SSO-based local credentials (DefaultAzureCredential) |

### Rotation
| Practice | Detail |
|---|---|
| Automate rotation | Schedule + on-demand after incidents |
| **Dual-secret (overlap) rotation** | Support two valid secrets during rotation (create new → deploy consumers → revoke old) to avoid downtime |
| Short TTLs | Dynamic credentials with leases (hours) |
| Signing key rotation | JWKS with multiple keys (`kid`); publish new key before signing with it; retire old after tokens expire |
| Detect usage of old secrets | Audit logs before revocation |

### Secret leak prevention & response
- **Secret scanning**: pre-commit hooks (gitleaks, detect-secrets), GitHub secret scanning + push protection, CI scanning.
- Response playbook: **revoke/rotate first**, then investigate usage in audit logs, then clean history (cleaning history alone is insufficient).

---

## 15. Encryption & Key Management

| Layer | Practice |
|---|---|
| **In transit** | TLS 1.2+/1.3 everywhere (internal too), mTLS for service-to-service, HSTS |
| **At rest** | Storage/database encryption (TDE, disk/volume encryption) — protects against stolen disks/backups, **not** against application-level compromise |
| **Application/field-level** | Encrypt sensitive fields (SSN, diagnosis, notes) before storing → DB admins and SQL injection dumps see ciphertext; Always Encrypted (SQL Server/Azure SQL), client-side field-level encryption (MongoDB CSFLE/Queryable Encryption), app-level libraries |
| **Tokenization** | Replace sensitive values (card numbers) with tokens; real values in a vault (PCI scope reduction) |
| Hashing | Passwords with **Argon2id/bcrypt/scrypt** (never plain SHA); HMAC for lookups on encrypted data (blind indexes) |

### Envelope encryption
```
KMS master key (KEK, never leaves HSM/KMS)
   └─ encrypts → Data Encryption Key (DEK), stored alongside data (encrypted)
                   └─ encrypts → actual data (AES-256-GCM, locally, fast)
```
| Benefit | Detail |
|---|---|
| Performance | Bulk encryption local; KMS only wraps/unwraps small DEKs |
| Rotation | Rotate KEK by re-wrapping DEKs, not re-encrypting all data |
| Per-tenant isolation | DEK (or KEK) per tenant → **crypto-shredding**: delete the tenant's key to make their data unrecoverable |

### Key management services
AWS KMS, Azure Key Vault/Managed HSM, GCP Cloud KMS, HashiCorp Vault Transit, CloudHSM/Dedicated HSM (FIPS 140-3 Level 3 needs).

### Customer-managed keys
| Option | Meaning |
|---|---|
| Provider-managed keys | Default; simplest |
| **CMK (customer-managed keys)** | Customer controls key in their KMS/Key Vault; SaaS uses it via granted permissions; customer can revoke |
| **BYOK** | Customer imports their own key material |
| HYOK / external key management | Keys stay outside the cloud provider (EKM) — maximum control, availability risk |
Enterprise healthcare/finance customers often require per-tenant CMK in multi-tenant SaaS.

---

## 16. Multi-Tenant Isolation

### Tenancy models
| Model | Description | Isolation | Cost / ops | Fit |
|---|---|---|---|---|
| **Silo** | Dedicated stack (compute + data) per tenant | Strongest | Highest; many deployments to manage | Large/regulated customers, strict residency, custom SLAs |
| **Pool** | Shared compute and shared data stores; tenant ID on every row/request | Logical only | Lowest; easiest to operate | Many small tenants (SMB, self-serve) |
| **Bridge** (hybrid) | Shared compute, separate databases/schemas per tenant (or other mixes) | Medium-strong for data | Medium | Mid-market; common compromise |
| **Tiered / cell-based** | Tenants grouped into cells (complete stacks); premium tenants get dedicated cells | Blast radius limited per cell | Scales operationally | Large SaaS (AWS, Slack-style cells) |

### Data isolation options
| Option | How | Pros | Cons |
|---|---|---|---|
| Database per tenant | Separate DB instance/database | Strong isolation, per-tenant backup/restore, CMK, residency | Many DBs; connection/migration overhead (Azure SQL elastic pools help) |
| Schema per tenant | Shared DB, separate schemas | Moderate isolation | Schema migrations × tenants; catalog bloat at scale |
| **Shared tables + `tenant_id`** | Every row has tenant_id | Most efficient | Relies on every query filtering correctly → use **row-level security** as backstop |
| Shard by tenant | Tenants distributed across shards; large tenants on dedicated shards | Scales; flexible placement | Directory/routing layer |

### Enforcing isolation in a pooled model (defense in depth)
| Layer | Control |
|---|---|
| **Identity** | Tenant ID in tokens comes from the IdP/AS (trusted claim), never from client-supplied headers or body |
| Request context | Middleware extracts tenant from the validated token, puts it in a request-scoped context; **reject mismatches** between URL tenant and token tenant |
| **Data access layer** | Mandatory tenant filters (EF Core global query filters, Hibernate filters, repository base classes) — impossible to query without tenant |
| **Database** | **Row-Level Security** (PostgreSQL RLS policies using `current_setting('app.tenant_id')`, SQL Server/Azure SQL RLS security predicates); per-tenant DB roles where feasible |
| Caching | Tenant ID in every cache key; separate namespaces |
| Search indexes | Tenant filter enforced in query layer (or index per tenant) |
| Object storage | Prefix/container per tenant + scoped access (SAS/presigned URLs, IAM policies with tenant tags — **ABAC session tags** in AWS) |
| Messaging | Tenant ID in message metadata; consumers validate; per-tenant topics/queues for large tenants |
| Encryption | Per-tenant DEKs/CMKs |
| Logs/observability | Tenant attributes (tier/ID where allowed) for debugging; access controls on telemetry |
| **Testing** | Automated cross-tenant access tests (tenant A token against tenant B resources) in CI; penetration testing |

### Postgres RLS example
```sql
ALTER TABLE appointments ENABLE ROW LEVEL SECURITY;
ALTER TABLE appointments FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON appointments
  USING (tenant_id = current_setting('app.tenant_id')::uuid)
  WITH CHECK (tenant_id = current_setting('app.tenant_id')::uuid);
-- Per request/transaction (after authenticating): SET LOCAL app.tenant_id = '…';
-- App connects with a role that is NOT the table owner and lacks BYPASSRLS
```
Watch out: connection pooling must set the tenant per transaction (`SET LOCAL`), and owner/superuser roles bypass RLS.

### Compute & network isolation
| Concern | Control |
|---|---|
| Noisy neighbors | Per-tenant rate limits, quotas, concurrency limits, fair queuing, resource requests/limits, separate queues for large tenants |
| Kubernetes multi-tenancy | Namespace per tenant (soft), NetworkPolicies, ResourceQuotas, Pod Security Admission, separate node pools for premium/regulated tenants, sandboxed runtimes (gVisor, Kata Containers) for untrusted code, cluster per tenant for hard isolation |
| Untrusted tenant code (plugins, scripts) | Strong sandboxing (Firecracker microVMs, Wasm, V8 isolates), no access to internal networks/metadata endpoints |
| Control plane | Tenant management APIs strongly authorized; tenant onboarding automated and audited |

### Tenant lifecycle
Onboarding (provision resources, IdP federation, keys, residency placement) → operation (per-tenant metrics, quotas, billing) → offboarding (export, **verified deletion** or crypto-shredding, retention compliance).

### Data residency
Place tenants in region-specific cells/shards (EU, India, US); keep backups, logs and telemetry in-region; control support access across regions.

---

## 17. Supply Chain & Platform Security

| Area | Practices |
|---|---|
| Dependencies | SCA scanning (Dependabot, Snyk, OWASP Dependency-Check), pin versions, private package feeds, review new dependencies |
| **SBOM** | Generate (CycloneDX/SPDX) for every build; know what you ship |
| Build integrity | **SLSA** levels, hermetic builds, signed provenance |
| Artifact signing | **Sigstore/cosign**, Notation; verify signatures at deploy (admission controllers like Kyverno/Ratify) |
| Container security | Minimal/distroless images, non-root, read-only filesystems, image scanning, regular rebuilds |
| IaC security | Scan Terraform/Bicep (Checkov, tfsec), policy-as-code guardrails (Azure Policy, AWS SCPs/Config) |
| CI/CD | Least-privilege runners, OIDC federation (no static cloud keys), protected branches, required reviews, secrets scanning, isolated build environments |
| Runtime | EDR/CSPM/CNAPP (Defender for Cloud, GuardDuty, Wiz), Kubernetes runtime detection (Falco), patching cadence |
| App security testing | SAST, DAST, dependency review, threat modeling, penetration tests, bug bounty |

---

## 18. Audit, Detection & Compliance

### Audit logging
| Requirement | Practice |
|---|---|
| What to log | Authentication events, authorization decisions (especially denials), access to sensitive records (**who accessed which patient record, when, why**), admin actions, configuration/permission changes, key usage, data exports |
| Integrity | Append-only/immutable storage (WORM), tamper-evident (hash chains), separate account/subscription |
| Completeness | Not sampled; reliable delivery (outbox) |
| Retention | Per regulation (HIPAA documentation retention commonly 6 years; check legal requirements) |
| Privacy | Audit logs contain sensitive context → strict access control |
| Use | SIEM correlation (Microsoft Sentinel, Splunk, Elastic), anomaly detection (unusual access volume, off-hours access, impossible travel), patient access reports |

### Compliance frameworks (know the names)
| Framework | Scope |
|---|---|
| **HIPAA** (US) | PHI: administrative, physical, technical safeguards; BAAs with vendors; minimum necessary; audit controls |
| HITRUST | Healthcare security certification framework |
| **SOC 2** | Trust services criteria (security, availability, confidentiality…) for SaaS |
| ISO 27001 | Information security management system |
| PCI DSS | Card data |
| **GDPR** / **India DPDP Act 2023** | Personal data protection, consent, rights, cross-border transfer rules |
| FedRAMP | US government cloud |
| NIST CSF / NIST 800-53 | Control catalogs |

---

## 19. Worked Example: Multi-Tenant Healthcare SaaS (Hospitals + Patient App + Partner Apps)

```
Identity
  - Hospital staff: per-tenant SSO federation (hospital Entra ID/Okta via OIDC or SAML) through an
    identity broker; SCIM provisioning; MFA/passkeys enforced by tenant policy; step-up (RFC 9470)
    for break-the-glass and bulk exports
  - Patients: CIAM (Entra External ID / Auth0 / Cognito) with passkeys + OTP fallback
  - Partner/EHR-integrated apps: SMART on FHIR (auth code + PKCE, dynamic registration, scoped
    patient/user FHIR scopes); backend partners: client credentials with private_key_jwt or mTLS,
    sender-constrained tokens
  - Web portal: BFF (ASP.NET Core) — tokens server-side, HttpOnly SameSite cookies, CSP
  - Mobile app: auth code + PKCE via system browser, DPoP-bound tokens, refresh token rotation

Tokens & API protection
  - Access tokens: JWT (at+jwt), 10 min, aud per API, tenant_id + roles + scopes claims
  - Gateway: validate JWT, scopes, rate limits per tenant/client; strip client identity headers
  - Internal: token exchange per hop (downscoped aud) + mesh mTLS (SPIFFE IDs) + AuthorizationPolicies

Authorization
  - RBAC for staff roles, ReBAC for care-team relationships (OpenFGA), ABAC for sensitivity labels/
    consent (Cedar/OPA); object-level checks in every service; break-the-glass with justification + alert

Multi-tenancy
  - Bridge model: shared stateless services; database per large hospital, pooled DB with RLS for small clinics
  - Tenant context only from validated token; EF Core global filters + Postgres/Azure SQL RLS backstop
  - Per-tenant DEKs (envelope encryption, Key Vault), optional customer-managed keys for enterprise tenants
  - Residency: India/EU/US cells; backups, logs, telemetry in-region
  - Cross-tenant access tests in CI

Secrets & keys
  - Managed identities / AKS Workload Identity everywhere; GitHub OIDC → Azure for deployments
  - Remaining third-party API keys in Key Vault via CSI driver, automated rotation with overlap
  - JWT signing keys rotated via JWKS; Managed HSM for KEKs

Zero trust & platform
  - Staff admin access via identity-aware proxy + PIM just-in-time elevation; no VPN
  - Private endpoints for databases/Key Vault; default-deny network policies
  - Signed images (cosign), SBOMs, admission policies, Defender for Cloud

Audit
  - Immutable audit log of every PHI access (who/what/when/why/tenant), streamed to Sentinel;
    patient-facing access reports; anomaly alerts for unusual access patterns
```

---

## 20. Interview Usage

### Phrases to have ready
- "OAuth is delegated authorization; OpenID Connect adds authentication with an ID token for the client. APIs only accept access tokens, never ID tokens."
- "OAuth 2.1 makes PKCE mandatory, removes implicit and password grants, requires exact redirect URIs, and expects refresh tokens for public clients to be rotated or sender-constrained."
- "For SPAs I'd use a BFF so tokens stay server-side and the browser only holds an HttpOnly, SameSite session cookie."
- "APIs validate signature via JWKS, issuer, audience, expiry and the at+jwt type, then enforce object-level authorization — that's where most API breaches happen."
- "Bearer tokens can be replayed, so for high-risk clients I'd bind tokens with DPoP or mTLS."
- "Services don't hold secrets: they use managed identities or workload identity federation; CI/CD deploys with OIDC federation."
- "Zero trust means no implicit network trust: every request is authenticated, authorized and encrypted with identity and device context, and evaluated continuously."
- "In a pooled multi-tenant design, the tenant comes only from the validated token, every layer enforces it, and row-level security is the database backstop."
- "Per-tenant encryption keys enable customer-managed keys and crypto-shredding on offboarding."

---

## 21. Practice Questions (with short answers)

**Q1. OAuth vs OIDC?**
OAuth 2.0 is a delegated authorization framework issuing access tokens for APIs. OIDC builds on it to authenticate users, adding the ID token, UserInfo, discovery and standard claims.

**Q2. ID token vs access token?**
The ID token is for the client (who logged in and how); the access token is for the API (what the bearer can access). Never send ID tokens to APIs.

**Q3. Why is PKCE required even for confidential clients in OAuth 2.1?**
It binds the authorization code to the client instance that started the flow, preventing code interception and injection attacks that client secrets alone don't fully stop.

**Q4. Why were the implicit and password grants removed?**
Implicit returns tokens in URLs (leakage, no sender binding); password grant exposes user credentials to clients and breaks MFA/SSO. Authorization code + PKCE replaces both.

**Q5. JWT vs opaque access tokens?**
JWTs validate locally (fast, scalable) but are hard to revoke and expose claims; opaque tokens need introspection (latency) but allow immediate revocation and hide contents. Short-lived JWTs plus refresh token revocation is common.

**Q6. How do you secure tokens in a single-page application?**
Use a BFF: the server performs the OIDC flow as a confidential client, stores tokens server-side and gives the browser an HttpOnly, Secure, SameSite cookie; add CSP and CSRF protection. Avoid localStorage tokens.

**Q7. What are DPoP and certificate-bound tokens?**
Sender-constraining mechanisms: the token is bound to a client key (DPoP proof JWT per request) or TLS client certificate, so a stolen token can't be used without the private key.

**Q8. How should a microservice call another service on behalf of a user?**
Use token exchange/OBO to obtain a downscoped token for the downstream audience, over mTLS, and have the downstream service authorize the end user's permissions (avoid confused deputy).

**Q9. RBAC vs ABAC vs ReBAC?**
RBAC: roles → permissions (simple, coarse). ABAC: policies on attributes and context (expressive). ReBAC: permissions from relationships in a graph (sharing, hierarchies, care teams) — Zanzibar-style.

**Q10. What is zero trust?**
No implicit trust from network location; every access is authenticated (users, devices, workloads), authorized with least privilege using context, encrypted, and continuously evaluated, assuming breach.

**Q11. How do you eliminate secrets from your services?**
Managed identities/IAM roles and workload identity federation (Kubernetes service accounts, CI OIDC) to get short-lived tokens; remaining secrets in a secrets manager with runtime retrieval and automated rotation.

**Q12. A developer pushed an API key to a public repo. What do you do?**
Revoke/rotate the key immediately, check audit logs for misuse, then remove it from history, and add secret scanning with push protection to prevent recurrence.

**Q13. What is envelope encryption and why use it?**
Data is encrypted with a data key, which is encrypted by a master key in KMS/HSM. It's fast, supports key rotation by re-wrapping, and enables per-tenant keys and crypto-shredding.

**Q14. Silo vs pool vs bridge multi-tenancy?**
Silo: dedicated resources per tenant (strong isolation, high cost). Pool: everything shared with tenant IDs (efficient, logical isolation). Bridge: shared compute with separate data stores (middle ground). Cells/tiers mix them by tenant size.

**Q15. How do you prevent cross-tenant data leaks in a shared database?**
Tenant from the validated token only, mandatory query filters in the data layer, database row-level security, tenant-scoped cache keys and storage paths, per-tenant keys, and automated cross-tenant tests.

**Q16. How would you handle emergency access to restricted patient records?**
Break-the-glass: step-up authentication, mandatory justification, time-limited elevated access, real-time alerts to privacy officers, and post-hoc review via audit logs.

---

## 22. One-Page Cheat Sheet

```
Principles: least privilege, defense in depth, zero trust, secure defaults, short-lived creds, assume breach
Threat modeling: data flows + trust boundaries + STRIDE → mitigations backlog
AuthN (who) vs AuthZ (what); IdP/AS, resource server, client (confidential vs public); passkeys = phishing-resistant
OAuth 2.0: delegated authorization; access/refresh tokens, scopes, audience, redirect URI, state
OAuth 2.1 / RFC 9700: PKCE everywhere, no implicit, no password grant, exact redirects, no tokens in URLs,
                      refresh tokens rotated or sender-constrained
Flows: web app & SPA (via BFF) & mobile (system browser) → auth code + PKCE; services → client credentials
       (private_key_jwt/mTLS or federation); devices → device grant; user delegation chains → token exchange/OBO;
       healthcare → SMART on FHIR
Tokens: JWT (local validation: JWKS sig, alg allow-list, iss, aud, exp/nbf, typ at+jwt, scopes, tenant) vs opaque
        (introspection); access 5–60 min; refresh rotation + reuse detection; revocation, CAE/shared signals
Sender-constrained: DPoP (RFC 9449), mTLS-bound (RFC 8705); FAPI 2.0 for high security
Advanced: PAR, RAR, resource indicators, token exchange, JWT AT profile, step-up auth (RFC 9470), DCR
OIDC: openid scope, ID token (for client; nonce, auth_time, acr), UserInfo, discovery, back-channel logout;
      ID token ≠ access token; OIDC vs SAML; per-tenant SSO + SCIM
Browser: BFF/token handler, HttpOnly Secure SameSite __Host- cookies, CSRF tokens, CSP, CORS allow-list, HSTS
Services: mTLS + SPIFFE, client credentials, workload identity (managed identity, AKS WI, EKS Pod Identity, GitHub OIDC);
          never trust plain identity headers; avoid confused deputy
AuthZ: RBAC, ABAC, ReBAC (Zanzibar: OpenFGA/SpiceDB), PBAC (OPA, Cedar); enforce at gateway (coarse),
       service (function), domain (object-level/BOLA), DB (RLS); break-the-glass for healthcare
Zero trust (NIST 800-207): verify explicitly, least privilege, assume breach; PEP/PDP; ZTNA instead of VPN;
       JIT admin (PIM), microsegmentation, private endpoints, continuous evaluation
Secrets: best = no secrets (identities) → dynamic short-lived → secrets manager + rotation → never in code/images/logs;
         Key Vault, Secrets Manager, Vault, CSI driver, External Secrets, SOPS; dual-secret rotation; secret scanning
Encryption: TLS everywhere, at-rest, field-level/Always Encrypted, tokenization, Argon2id passwords;
            envelope encryption (KMS KEK → DEK), per-tenant keys, CMK/BYOK, crypto-shredding
Multi-tenancy: silo / pool / bridge / cells; DB-per-tenant vs schema vs shared + tenant_id + RLS;
               tenant from token only, global query filters, tenant cache keys, per-tenant quotas, K8s isolation,
               sandbox untrusted code, residency cells, cross-tenant tests, verified offboarding
Supply chain: SBOM, SLSA, cosign signing + admission verification, SCA/SAST/DAST, OIDC CI, IaC scanning
Audit: immutable, complete PHI access logs (who/what/when/why), SIEM detection; HIPAA, SOC 2, ISO 27001, GDPR, DPDP
```

---

### Suggested next topics (in order)
1. Storage engines & database internals (B-trees vs LSM-trees, WAL, MVCC)
2. Deployment & release engineering (CI/CD, canary, blue/green, feature flags)
3. Multi-region & disaster recovery architecture (RPO/RTO, active-active, cells)
4. NoSQL data modeling (DynamoDB/Cosmos DB/Cassandra access-pattern design)
5. Classic system design walkthroughs (URL shortener, chat, news feed, payments, healthcare scheduling)
