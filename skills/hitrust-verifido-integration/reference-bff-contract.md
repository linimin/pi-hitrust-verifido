# App-Facing BFF Contract (Reference)

BFF layer in front of HiTRUST VeriFido — client calls these endpoints; BFF translates to VeriFido `/fido2/*`.

Base path example: `/auth/fido` or `/app/auth/fido`. Adapt prefix to the target project.

All JSON fields: **camelCase**. Support API versioning if the project uses it.

Security rules: [reference-security.md](reference-security.md).

## Endpoints (10)

### GET /config
- **Auth**: none
- **Response 200**:
  ```json
  { "rpId": "...", "systemId": "...", "connectorId": "..." }
  ```
- Only non-secret config. Never expose ApiKey.
- **Client**: recommended for startup validation; not required if options return `rpId`.

### POST /verification/send
- **Auth**: Bearer required
- **Body**: `{}` (account from token; tenant/org context from token if needed by OTP provider)
- **Response 200**:
  ```json
  { "success": true, "message": "...", "maskedEmail": "t***@example.com", "resendAfterSeconds": 300 }
  ```
- **429**: rate limited (prefer structured upstream code mapping)
- **401**: no token
- **Behavior**: clear prior verified state before send

### POST /verification/verify
- **Auth**: Bearer required
- **Body**: `{ "token": "<otp-code>" }` (e.g. 6-digit numeric)
- **Response 200**: `{ "success": true, "message": "..." }`
- **400**: invalid/expired token; OTP account ≠ Bearer account

### POST /bind/options
- **Auth**: Bearer + OTP verified
- **Body**:
  ```json
  {
    "username": "user@example.com",
    "displayName": "Name",
    "deviceType": "ios|android|web",
    "deviceId": "optional"
  }
  ```
- Controller overwrites `username`/`displayName` from token when omitted
- `deviceId`: app contract field; use for JWT claims if required — typically **not** forwarded to VeriFido
- **Response 200** (WebAuthn creation options):
  ```json
  {
    "success": true,
    "challenge": "...",
    "txId": "...",
    "rpTxId": "...",
    "rp": { "id": "...", "name": "..." },
    "user": { "id": "...", "name": "...", "displayName": "..." },
    "pubKeyCredParams": [{ "type": "public-key", "alg": -7 }],
    "authenticatorSelection": { "residentKey": "required", "userVerification": "preferred" },
    "timeout": 60000,
    "attestation": "direct",
    "excludeCredentials": [{ "type": "public-key", "id": "..." }]
  }
  ```
- **400**: not verified, VeriFido error, username mismatch

### POST /bind/result
- **Auth**: Bearer + OTP verified
- **Body** (must echo Step 1 ids):
  ```json
  {
    "username": "...",
    "displayName": "...",
    "deviceType": "ios",
    "txId": "...",
    "rpTxId": "...",
    "challenge": "...",
    "credentialId": "...",
    "type": "public-key",
    "response": {
      "clientDataJSON": "...",
      "attestationObject": "..."
    }
  }
  ```
- **Nested alternative** (normalize both shapes in workflow):
  ```json
  { "credential": { "id": "...", "type": "public-key", "response": { ... } } }
  ```
- Client **may omit** `username` on bind/result when Bearer identifies the account (controller overwrites).
- `challenge`: echoed for correlation; server may not validate unless ceremony store used.
- **Response 200**: `{ "success": true, "username": "...", "displayName": "..." }`
- Clears OTP verification state on success

### POST /login/options
- **Auth**: none
- **Body**: `{ "username": "optional-for-discoverable", "deviceType": "ios", "deviceId": "optional" }`
- **Response 200**:
  ```json
  {
    "success": true,
    "challenge": "...",
    "txId": "...",
    "rpTxId": "...",
    "rpId": "...",
    "allowCredentials": [{ "type": "public-key", "id": "..." }],
    "userVerification": "preferred",
    "timeout": 60000
  }
  ```
- Empty `username` → discoverable login allowed
- Username provided but `allowCredentials` empty → **400** "No passkey bound for this account"

### POST /login/result
- **Auth**: none (request body is **untrusted** for identity)
- **Body**:
  ```json
  {
    "username": "...",
    "deviceType": "ios",
    "deviceId": "...",
    "txId": "...",
    "rpTxId": "...",
    "challenge": "...",
    "credentialId": "...",
    "rawId": "...",
    "type": "public-key",
    "response": {
      "clientDataJSON": "...",
      "authenticatorData": "...",
      "signature": "...",
      "userHandle": "..."
    }
  }
  ```
- Supports nested `credential` shape (same as bind)
- **Response 200**:
  ```json
  {
    "success": true,
    "accessToken": "...",
    "refreshToken": "...",
    "tokenType": "Bearer",
    "expiresIn": 3600,
    "username": "...",
    "displayName": "..."
  }
  ```
- **401**: VeriFido failure, **verified identity mismatch**, token issuance failure (`Issued=false`)

#### Login identity rules (mandatory)

1. VeriFido assertion success → read `userData.username`, `userData.id` as verified identity.
2. Request `username` is a hint only (narrow options / UX).
3. If hint present and conflicts with verified identity → **401**.
4. Token subject from verified identity + directory lookup — see [reference-security.md](reference-security.md).
5. Response `username` field should reflect **verified** identity (not unvalidated client input).

### GET /binding-status
- **Auth**: Bearer
- **Response 200**: `{ "isBound": true, "credentialCount": 1 }`

#### Implementation options

| Approach | Pros | Cons |
|----------|------|------|
| **Assertion options probe** | No extra VeriFido API | May create orphan tx; audit noise; confirm no side effects with HiTRUST |
| **Local credential registry** | No upstream call | Requires storage at bind time |
| **Dedicated list API** | Cleanest | Only if VeriFido/ADM provides one |

If using assertion options probe: discard challenge; do not start client ceremony. Document as fallback, not default for high-traffic status polling.

### POST /remove
- **Auth**: Bearer
- **Body**: `{ "username": "optional-defaults-to-token" }`
- **Response 200**: `{ "success": true, "message": "Passkey removed successfully" }`

### POST /client-message
- **Auth**: none (rate-limit recommended)
- **Body**: `{ "clientStep": "...", "messageData": "...", "txId": "optional" }`
- **Response**: typically **HTTP 200 always**:
  - `{ "success": true }` when forward OK
  - `{ "success": false, "errorMessage": "..." }` when VeriFido forward fails
- Clients must inspect `success` in body, not HTTP status alone.

## HTTP status conventions

| Case | Status |
|------|--------|
| Validation / business error (bind) | 400 |
| Login/auth failure / identity mismatch | 401 |
| Rate limit | 429 |
| Missing Bearer on protected route | 401 |

## Workflow constants (reference)

| Constant | Value |
|----------|-------|
| OTP verification TTL | 10 minutes |
| Resend cooldown | 300 seconds |
| VeriFido attestation mode | `"direct"` |
| Auth method claim | `"passkey"` |

## OpenAPI requirements

- Document all 10 routes with request/response schemas
- Mark Bearer security on protected routes
- Document nested `credential` alternative on bind/login result
- Include `deviceType` enum: ios, android, web
- Document login identity mismatch → 401
- Document directory lookup miss policy

## Controller identity rules

For `bind/options`, `bind/result`, and `remove`:

1. Require authenticated Bearer account
2. If body `username` is present and differs from Bearer account → `400`
3. Always overwrite `username` with Bearer account before calling the workflow

For OTP verify: reject if the OTP account does not match Bearer identity (when OTP provider returns account).

## Credential field normalization

Workflow should accept:

```
credentialId = input.CredentialId ?? input.Credential?.Id
type         = input.Type ?? input.Credential?.Type
response     = input.Response ?? input.Credential?.Response
rawId        = input.RawId ?? input.Credential?.RawId   // login only
```

Map app `clientDataJson` (Dart) → VeriFido `clientDataJSON` at gateway boundary.
