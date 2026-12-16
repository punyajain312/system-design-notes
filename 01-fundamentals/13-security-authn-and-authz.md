# Security: authentication and authorization

> Authentication proves who is calling. Authorization decides what that caller may do. Around those two sit the basics every design needs: safe password storage, tokens that cannot be forged or misused, encryption, secrets kept out of code, and isolation between customers.

## Why it matters

Most serious breaches are not exotic cryptography attacks. They are a missing permission check on one endpoint, a token that never expires, a database password committed to git, or a query built by string concatenation. These are design decisions, and they are much cheaper to get right on the whiteboard than after an incident.

In interviews, security rarely gets its own question, but "how does the service know the user is allowed to see this document?" is a common follow-up, and a crisp answer stands out.

## Authentication versus authorization

- **Authentication (authn):** verifying identity. "This request comes from user 42" or "this call comes from the billing service". Done with passwords, passkeys, one-time codes, client certificates or signed tokens.
- **Authorization (authz):** deciding permissions. "User 42 may edit document 9 but only view document 10".

Authentication usually happens once per session at the edge. Authorization happens on every request, close to the data, because only the service owning the data knows enough to decide.

A useful rule: authorization checks must run on the server for every operation and every object. Hiding a button in the UI is not authorization.

## Sessions versus tokens

After login, the server needs a way to recognise the user on later requests.

**Server-side sessions:** the server creates a random session ID, stores session data (user ID, expiry) in a store such as Redis or a database, and sends the ID in a cookie. Each request looks up the session.

**Self-contained tokens:** the server issues a signed token (usually a JWT) that carries the claims itself. Any service with the verification key can check it without a lookup.

| Aspect | Server-side session | Self-contained token (JWT) |
| --- | --- | --- |
| Lookup per request | Yes, a fast key-value read | No, just verify a signature |
| Revocation | Instant: delete the session | Hard: valid until expiry unless you add a denylist |
| Size on the wire | Small random ID | Hundreds of bytes to a few KB |
| Works across many services | Needs a shared session store | Yes, any service can verify |
| Typical use | Browser apps on one domain | APIs, service-to-service, federated login |

For browsers, store the session ID or token in a cookie with **HttpOnly** (JavaScript cannot read it, which limits theft through XSS), **Secure** (HTTPS only) and **SameSite=Lax or Strict** (not sent on most cross-site requests, which blocks most CSRF). Storing tokens in `localStorage` exposes them to any script injected into the page.

A common hybrid: short-lived JWT **access tokens** (5 to 15 minutes) for APIs, plus a long-lived **refresh token** stored server-side that can be revoked. Revocation then takes effect within one access-token lifetime.

## JWT

A **JSON Web Token** is three base64url-encoded parts separated by dots: `header.payload.signature`.

- **Header:** the algorithm and token type, for example `{"alg": "RS256", "typ": "JWT", "kid": "key-2026-11"}`. The `kid` names which key signed it, so keys can be rotated.
- **Payload:** claims. Registered ones include `iss` (issuer), `sub` (subject, the user ID), `aud` (intended audience), `exp` (expiry), `iat` (issued at) and `jti` (unique token ID). You can add your own, such as `tenant_id` or `scope`.
- **Signature:** computed over `header.payload` with a key.

Signing algorithms:

- **HS256 (HMAC with SHA-256):** one shared secret both signs and verifies. Anyone who can verify can also forge, so only use it when issuer and verifier are the same service.
- **RS256 or ES256 (RSA or elliptic-curve signatures):** a private key signs, a public key verifies. Issuers publish public keys at a JWKS (JSON Web Key Set) endpoint. This is the normal choice when many services verify.

### Pitfalls

- **It is signed, not encrypted.** Anyone can base64-decode the payload. Never put secrets or sensitive personal data in it.
- **No built-in revocation.** A stolen token works until `exp`. Keep access tokens short-lived, and keep a denylist of `jti` values for emergencies.
- **`alg: none`.** Some old libraries accepted unsigned tokens if the header said so.
- **Algorithm confusion.** If a server verifies RS256 tokens but trusts the header's `alg`, an attacker can send an HS256 token signed with the server's *public* key used as an HMAC secret, and a naive library accepts it. Always pin the expected algorithms on the server.
- **Skipping claim checks.** Verify `exp`, `iss` and `aud`, or a token issued for another app is accepted by yours.

The sketch below shows what verification involves, using only the standard library. It runs, but it is for learning: in production use a maintained library (such as PyJWT) and still pass the allowed algorithms explicitly.

```python
import base64
import hashlib
import hmac
import json
import time


def b64url(data: bytes) -> str:
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode()


def b64url_decode(text: str) -> bytes:
    return base64.urlsafe_b64decode(text + "=" * (-len(text) % 4))


def sign_hs256(claims: dict, key: bytes) -> str:
    header = b64url(json.dumps({"alg": "HS256", "typ": "JWT"}).encode())
    payload = b64url(json.dumps(claims).encode())
    sig = hmac.new(key, f"{header}.{payload}".encode(), hashlib.sha256).digest()
    return f"{header}.{payload}.{b64url(sig)}"


def verify_hs256(token: str, key: bytes, audience: str) -> dict:
    header_b64, payload_b64, sig_b64 = token.split(".")
    if json.loads(b64url_decode(header_b64)).get("alg") != "HS256":
        raise ValueError("unexpected algorithm")  # pinned, never taken from the token
    expected = hmac.new(key, f"{header_b64}.{payload_b64}".encode(), hashlib.sha256).digest()
    if not hmac.compare_digest(expected, b64url_decode(sig_b64)):  # constant-time compare
        raise ValueError("bad signature")
    claims = json.loads(b64url_decode(payload_b64))
    if claims["exp"] < time.time():
        raise ValueError("expired")
    if claims.get("aud") != audience:
        raise ValueError("wrong audience")
    return claims


key = b"a-32-byte-or-longer-random-secret-key"
token = sign_hs256({"sub": "user-42", "aud": "orders-api", "exp": time.time() + 300}, key)
print(verify_hs256(token, key, "orders-api")["sub"])  # user-42

tampered = token.split(".")
tampered[1] = b64url(json.dumps({"sub": "admin", "aud": "orders-api", "exp": 9e9}).encode())
try:
    verify_hs256(".".join(tampered), key, "orders-api")
except ValueError as err:
    print("rejected:", err)  # rejected: bad signature
```

## OAuth 2.0 and OpenID Connect

**OAuth 2.0** is a framework for **delegated authorization**: letting an application act on a user's behalf at another service without ever seeing the user's password. "Let this calendar app read my Google contacts" is OAuth.

The roles:

- **Resource owner:** the user.
- **Client:** the application that wants access.
- **Authorization server:** issues tokens after the user logs in and consents (Google, Okta, Keycloak, Auth0, your own).
- **Resource server:** the API that accepts access tokens.

**OpenID Connect (OIDC)** is a thin identity layer on top of OAuth 2.0. OAuth alone says "this token may read contacts", not who the user is. OIDC adds an **ID token** (a JWT about the user's identity, meant for the client), a standard `userinfo` endpoint and a discovery document. "Sign in with Google" is OIDC.

### Authorization code flow with PKCE

The recommended flow for web apps, single-page apps and mobile apps. **PKCE** (Proof Key for Code Exchange, pronounced "pixy") protects against a stolen authorization code: the client creates a random secret (`code_verifier`), sends only its hash (`code_challenge`) at the start, and must present the original secret to redeem the code.

```mermaid
sequenceDiagram
    participant U as User browser
    participant C as Client app
    participant AS as Authorization server
    participant API as Resource server
    U->>C: click Sign in
    C->>C: make code_verifier, code_challenge = SHA256(verifier), state
    C->>U: redirect to /authorize with client_id, scope, state, code_challenge
    U->>AS: follow redirect, log in, consent
    AS->>U: redirect to redirect_uri with code and state
    U->>C: deliver code and state
    C->>C: check state matches the one it sent
    C->>AS: POST /token with code and code_verifier
    AS->>AS: SHA256(code_verifier) equals stored code_challenge?
    AS-->>C: access token, refresh token, ID token
    C->>API: request with Bearer access token
    API->>API: verify signature, exp, aud, scope
    API-->>C: protected data
```

- The **state** parameter ties the response to the request and blocks login CSRF.
- The **redirect URI** must exactly match one registered for the client.
- Generating the PKCE pair takes a few lines:

```python
import base64
import hashlib
import secrets

code_verifier = secrets.token_urlsafe(64)  # 86 characters, the spec allows 43 to 128
digest = hashlib.sha256(code_verifier.encode()).digest()
code_challenge = base64.urlsafe_b64encode(digest).rstrip(b"=").decode()
print(len(code_verifier), code_challenge)  # sent with code_challenge_method=S256
```

Other flows: **client credentials** for service-to-service calls with no user involved, and **device authorization** for TVs and CLIs. The older **implicit** flow and the **password** grant are deprecated by current OAuth security guidance and dropped in the OAuth 2.1 draft.

## Authorization models

| Model | Decision based on | Example rule | Strengths | Weaknesses |
| --- | --- | --- | --- | --- |
| RBAC (role-based) | The user's roles | Editors can update articles | Simple, easy to audit | Role explosion when rules depend on context |
| ABAC (attribute-based) | Attributes of user, resource, action and environment | Doctors may read records of patients in their department during their shift | Very expressive | Policies get hard to reason about and test |
| ReBAC (relationship-based) | A graph of relationships | You can view a doc if you are a member of a team that owns its parent folder | Natural for sharing, nested folders, orgs | Needs a graph store and careful caching |

In practice:

- Most products start with RBAC per tenant (owner, admin, member, viewer) and add attribute or relationship checks where needed.
- ReBAC at scale is described in Google's Zanzibar paper. OpenFGA and SpiceDB are open-source systems in that style.
- **Policy engines** such as Open Policy Agent and Cedar let you write rules as code, separate from application logic, and test them.
- Always check **object-level** access: "may this user read *this* invoice?", not just "may users read invoices?". Missing object checks, where changing `/invoices/1001` to `/invoices/1002` shows someone else's data, are called IDOR or BOLA and are among the most common API flaws.

## Password storage

Never store passwords in plain text, and never encrypt them (encryption is reversible, and the key lives near the data). Store a **slow, salted hash**.

- **Salt:** a random value per password, stored next to the hash, so identical passwords hash differently and precomputed tables are useless.
- **Slow and memory-hard:** fast hashes like SHA-256 let an attacker with a GPU try billions of guesses per second. Password hashing functions are tuned to be deliberately expensive.

Choices, in order of preference:

1. **Argon2id.** The current default recommendation. OWASP's minimum suggestion is about 19 MiB of memory, 2 iterations, parallelism 1. Library defaults are often stronger.
2. **scrypt.** Memory-hard, in Python's standard library as `hashlib.scrypt`.
3. **bcrypt.** Widely available and still acceptable with a work factor of 10 or more. It ignores input beyond 72 bytes.
4. **PBKDF2.** Use only when FIPS compliance requires it, with a high iteration count.

With the `argon2-cffi` library (a third-party package):

```python
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher()  # Argon2id, defaults: 64 MiB memory, 3 iterations, 4 lanes
stored = ph.hash("correct horse battery staple")
print(stored[:30], "...")  # $argon2id$v=19$m=65536,t=3,p=4$...

try:
    ph.verify(stored, "wrong guess")
except VerifyMismatchError:
    print("login failed")
if ph.verify(stored, "correct horse battery staple") and ph.check_needs_rehash(stored):
    stored = ph.hash("correct horse battery staple")  # upgrade parameters on login
```

The parameters are stored inside the hash string, so you can raise them over time and rehash each user at their next successful login. Add rate limiting and lockouts on login, and prefer passkeys or a second factor where you can.

## Encryption in transit and at rest

**In transit:** use TLS everywhere, including inside the datacenter. TLS 1.3 (or at least 1.2), HSTS so browsers never fall back to HTTP, and **mutual TLS (mTLS)** between services so each side proves its identity with a certificate. Service meshes such as Istio and Linkerd automate mTLS and certificate rotation.

**At rest:** disk or volume encryption protects against stolen drives and is usually one setting in a cloud provider. It does nothing against an attacker who gets database credentials, because the database decrypts transparently for anyone it lets in. For sensitive fields (national IDs, card data), add **application-level encryption** so the database only ever sees ciphertext.

Application-level encryption is usually done with **envelope encryption**:

```mermaid
flowchart LR
    APP["Application"] -->|"Step 1: ask for a data key"| KMS["KMS holds the key-encryption key, never exported"]
    KMS -->|"Step 2: plaintext DEK and wrapped DEK"| APP
    APP -->|"Step 3: encrypt record with DEK, then discard plaintext DEK"| DB["Database row: ciphertext plus wrapped DEK"]
    APP -->|"Step 4: on read, send the wrapped DEK to KMS to unwrap it"| KMS
```

A **data encryption key (DEK)** encrypts the data locally, fast. A **key encryption key (KEK)** inside a key management service (AWS KMS, Google Cloud KMS, HashiCorp Vault) encrypts the DEK. Rotating the KEK only rewraps small DEKs, and every unwrap is access-controlled and audited. Per-tenant DEKs also let you "crypto-shred" a tenant's data by destroying their key.

## Secrets management

Secrets are database passwords, API keys, signing keys and certificates.

- **Never in source code, container images or plain environment files in git.** Secret scanners in CI catch many leaks, but prevention is better.
- **Use a secrets manager:** HashiCorp Vault, AWS Secrets Manager, Google Secret Manager or Azure Key Vault. Apps fetch secrets at startup or through a sidecar, with access controlled by the workload's identity.
- **Prefer short-lived credentials:** dynamic database users issued per service with a TTL, and cloud workload identity instead of long-lived access keys.
- **Rotate,** and make rotation routine and automated so you can do it in minutes after a leak.
- **Least privilege:** each service gets only the secrets and permissions it needs.

## Common web risks

The OWASP Top 10 list is revised every few years. The recurring themes:

| Risk | Example | Main defence |
| --- | --- | --- |
| Broken access control | Changing an ID in the URL shows another user's data | Object-level checks on the server, deny by default |
| Injection | SQL built by string concatenation | Parameterised queries, never interpolate input |
| Cross-site scripting (XSS) | User comment containing a script runs in other users' browsers | Context-aware output encoding, Content Security Policy |
| Cross-site request forgery (CSRF) | A malicious site submits a form to your app using the victim's cookie | SameSite cookies, CSRF tokens for cookie-authenticated forms |
| Server-side request forgery (SSRF) | A "fetch this URL" feature is pointed at the cloud metadata endpoint | Allowlist destinations, block internal address ranges |
| Cryptographic failures | Sensitive data over HTTP, weak or home-made crypto | TLS everywhere, standard libraries, managed keys |
| Security misconfiguration | Public storage bucket, default admin password, verbose errors | Hardened defaults, infrastructure as code, reviews |
| Vulnerable dependencies | An old library with a known exploit | Dependency scanning, pinned versions, quick patching |
| Weak authentication | No rate limit on login, credential stuffing | Rate limits, MFA, breached-password checks |
| Missing logging | An attack goes unnoticed for months | Audit logs for auth and permission changes, alerts |

## Multi-tenancy isolation

In a SaaS product, one customer must never see another's data. Three common layouts:

- **Silo:** a separate database (or even account) per tenant. Strongest isolation, per-tenant backups and keys, but expensive and heavy to operate at thousands of tenants.
- **Pool:** all tenants share tables, and every row carries a `tenant_id`. Cheapest and simplest to run, but one missing `WHERE tenant_id = ?` is a data leak.
- **Bridge:** shared infrastructure with a schema per tenant, or pooled small tenants plus silos for large or regulated ones.

Making the pool model safe:

- Take the tenant from the **authenticated token**, never from a request parameter the client controls.
- Enforce the filter in one place: a data-access layer that always adds it, or database **row-level security** (PostgreSQL supports policies that filter every query by a session variable).
- Include `tenant_id` in cache keys, search indexes, object storage paths and log fields.
- Apply per-tenant rate limits and quotas so one tenant cannot degrade others (the noisy neighbour problem).
- Write tests that try to read tenant B's data with tenant A's credentials.

## Trade-offs

| Decision | Option A | Option B |
| --- | --- | --- |
| Session state | Server sessions: instant revocation, a lookup per request | JWTs: stateless verification, hard revocation |
| JWT signing | HS256: simple, shared secret | RS256 or ES256: public verification, key distribution via JWKS |
| Authorization model | RBAC: simple, coarse | ReBAC or ABAC: fine-grained, more infrastructure |
| Tenant isolation | Silo: strong isolation, high cost | Pool: cheap, relies on correct filtering everywhere |
| Field encryption | Disk-level only: transparent | Application-level: protects against DB credential theft, harder querying |

## Common mistakes

- Doing authorization in the frontend or only at the gateway, with no object-level check in the service.
- Putting sensitive data in JWT payloads, or issuing JWTs that last for days with no revocation path.
- Trusting the `alg` header, or not checking `aud` and `exp`.
- Hashing passwords with SHA-256 or MD5, with or without salt.
- Committing secrets to git, then "fixing" it by deleting the file while the secret stays in history. Rotate it.
- Taking `tenant_id` from the request body.
- Building a custom crypto scheme instead of using standard libraries and a KMS.

## Interview angle

State the flow once: "users log in through OIDC with the authorization code flow and PKCE, the gateway validates short-lived JWT access tokens, and each service does object-level authorization using the user and tenant from the token." Then mention TLS, a secrets manager and tenant isolation in one sentence each.

Likely follow-ups:

- **How do you revoke a JWT?** Short expiry plus refresh tokens you can revoke, and a `jti` denylist for emergencies.
- **Why PKCE?** Public clients (SPAs, mobile) cannot keep a client secret. PKCE ensures only the app that started the flow can redeem the code.
- **OAuth versus OIDC?** OAuth grants access to resources. OIDC adds a standard way to learn who the user is (ID token).
- **How would you model Google Drive sharing?** ReBAC: users, groups, folders and documents as a graph, with permissions inherited through parent folders.
- **How do you store passwords?** Argon2id (or bcrypt) with a per-user salt and tuned cost, rehashing when parameters change.

## Related notes

- [Networking, APIs and protocols](03-networking-apis-and-protocols.md)
- [Reliability patterns](11-reliability-patterns.md)
- [Observability](12-observability.md)
- [Payment system case study](../03-case-studies/06-payment-system.md)
- [File storage and sync case study](../03-case-studies/07-file-storage-and-sync.md)
- [Guardrails and safety for LLM systems](../04-llm-systems/08-guardrails-and-safety.md)

## Further reading

- The OAuth 2.0 Authorization Framework (RFC 6749) and OAuth 2.0 Security Best Current Practice (RFC 9700)
- OpenID Connect Core 1.0
- Zanzibar: Google's Consistent, Global Authorization System, Pang et al.
- OWASP Cheat Sheet Series (Password Storage, Authentication, Authorization)
- Security Engineering, Ross Anderson
