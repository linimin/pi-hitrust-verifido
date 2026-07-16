# Security Reference (VeriFido Integration)

Mandatory security decisions for any HiTRUST VeriFido BFF + client integration.
Read alongside [SKILL.md](SKILL.md) and [reference-bff-contract.md](reference-bff-contract.md).

## 1. Identity binding (login)

`POST /login/result` is **public** — the request body is not authenticated.

### Source of truth

| Field | Trust level | Use |
|-------|-------------|-----|
| VeriFido assertion result (`userData.username`, `userData.id`, credential owner) | **Authoritative** after `returnCode` success | Token subject, directory lookup, audit |
| Request `username` | **Untrusted hint** | Narrow `login/options` credential search; pre-fill UX only |
| Client `PasskeyAccountIndex` / local cache | **Untrusted UX cache** | Discoverable-login convenience; never authorize alone |
| Decoded `userHandle` | **Hint only** | Fallback when VeriFido + server mapping unavailable |

### Required server behavior

After VeriFido assertion success:

1. Resolve `verifiedIdentity` from VeriFido response (and stable internal id if provided).
2. If request `username` is present and **conflicts** with `verifiedIdentity` → **401** (fail closed).
3. Map `verifiedIdentity` → directory user → token claims.
4. Never issue a token solely because the client sent an email-shaped `username`.

### Email-shaped identifiers

Directory lookup often needs an email. Prefer email from **verified** sources:

```
verifiedUsername = veriFidoUserData.username ?? veriFidoUserData.id
directoryKey     = first email-shaped value among:
                   - verifiedUsername
                   - server-side mapping from credentialId / userHandle
requestUsername  = hint only; reject on mismatch with verifiedIdentity
```

Do **not** implement `if requestUsername contains '@' → use as token subject` on public login.

### Directory lookup miss

Choose explicitly at project start:

| Policy | When to use | Token behavior |
|--------|-------------|----------------|
| **Fail closed** (recommended) | Enterprise, multi-tenant, regulated apps | `Issued=false` → login 401 |
| **Degraded claims** | Consumer apps with documented risk acceptance | Issue minimal token; log + alert; restrict scopes |

Document the choice in OpenAPI and test both paths.

## 2. Ceremony / transaction security

### Stateless echo (noop `IFidoTransactionStore`)

Valid only when **all** are true (confirm with HiTRUST / integration tests):

- VeriFido rejects replayed `txId` / `rpTxId` pairs
- Step-2 must match Step-1 purpose (attestation vs assertion)
- Step-2 is bound to the same `rpId` and principal
- Transactions expire within a bounded window

If any guarantee is unknown → use a **server-side ceremony store**.

### Shared ceremony store (Redis / cache)

If `IFidoTransactionStore` is not noop:

| Requirement | Rule |
|-------------|------|
| Key scope | Per ceremony: include `purpose` + `txId` or `rpTxId` + `username` — **never** a global key like `fido2.attestation` |
| TTL | Short (align with VeriFido tx lifetime; default ≤ 10 min) |
| Consumption | Atomic delete on Step-2 success **or** explicit one-time flag |
| Multi-instance | Store must be shared (Redis), not in-process memory |
| Fields stored | `{ purpose, rpTxId, txId, username, rpId, challengeHash?, expiresAt }` |

Reject Step-2 when:

- `txId` or `rpTxId` missing (noop store)
- Stored ceremony expired
- `purpose` mismatch (bind tx reused for login)
- `username` mismatch (when username was set in Step-1)
- Store entry already consumed

### Challenge

- Client should echo `challenge` in Step-2 body for correlation/debug.
- Server **may** optionally verify challenge hash against stored ceremony.
- Absence of server-side challenge validation is acceptable only when VeriFido enforces ceremony integrity — document the assumption.

## 3. OTP gate (bind)

OTP is project-owned, not VeriFido.

| Control | Requirement |
|---------|-------------|
| TTL | Verified flag expires (default 10 min) |
| Account binding | OTP verify account **must** match Bearer identity |
| One-time use | OTP/token consumed on successful verify |
| Attempt limit | Max tries per code (e.g. 5); lockout or cooldown |
| Resend cooldown | Default 300 s; return `resendAfterSeconds` |
| Resend behavior | Clear prior verified state before resend |
| Storage | Hashed OTP at rest if persisted; never log raw codes |
| Enumeration | Same error shape for wrong code vs wrong account when safe |

Reject bind when OTP provider returns valid but **empty account** unless product explicitly allows — otherwise account-binding check is bypassed.

## 4. Authenticated endpoint identity lock

For `bind/*`, `remove`, OTP verify:

- `input.username` must equal Bearer account (case-insensitive)
- Controller overwrites `username` from token before workflow
- Never bind/remove another user's passkey

## 5. Rate limiting & abuse

| Surface | Guidance |
|---------|----------|
| `/verification/send` | Per-account + per-IP limits → 429 |
| `/login/options` | Per-IP limit; avoid user enumeration via distinct error messages |
| `/login/result` | Per-IP limit; log repeated failures |
| `/client-message` | Per-IP limit; max body size; strip PII before forward |

Prefer structured upstream error codes over substring matching on error messages.

## 6. Logging & secrets

| Item | Rule |
|------|------|
| `ApiKey` | Header only; redact in logs (`rpId||****` + last 4) |
| Credential payloads | Do not log full `clientDataJSON`, `attestationObject`, `signature` at Info level |
| Correlation | Propagate `X-Correlation-Id` to VeriFido |
| Client-message | Truncate `messageData`; no secrets |

## 7. Client-message endpoint

BFF may return **HTTP 200** with `{ success: false }` in body when VeriFido forward fails.
Clients must check `success` in body, not HTTP status alone.

Sanitize `messageData` server-side before forwarding.

## 8. Platform trust

Native passkeys require OS association with `rpId`:

- **BFF API base URL** and **rpId association domain** may differ
- Client must use `rpId` from options response, not from API host
- Mismatch → “API green, OS never shows passkey”

See [reference-platform-prerequisites.md](reference-platform-prerequisites.md).

## 9. Mock / CI safety

| Mock | Requirement |
|------|-------------|
| OTP verify | Must return `account` when testing account-binding |
| VeriFido | Synthetic challenges OK; do not disable identity checks in CI |
| Token issuer | Test both lookup hit and lookup miss policies |

## 10. Security checklist (quick)

- [ ] Login token subject from VeriFido-verified identity only
- [ ] Request username mismatch → 401
- [ ] Directory lookup miss policy chosen and tested
- [ ] OTP account == Bearer account enforced
- [ ] Ceremony store keys scoped per tx (if not noop)
- [ ] No global `fido2.attestation` store key in multi-user deploy
- [ ] ApiKey never in response body or query
- [ ] client-message rate limited; body size capped
- [ ] PasskeyAccountIndex not used as authorization source
