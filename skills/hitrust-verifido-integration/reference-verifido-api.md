# HiTRUST VeriFido HTTP API Reference

HiTRUST VeriFido Server API — the **only** FIDO backend this skill targets.

Base URL example: `https://t-fido.hitrustpay.com.tw/veri-fido-api`

All endpoints: **POST**, `Content-Type: application/json`, header `ApiKey: {rpId}||{apiKey}` when ApiKey is configured.

Optional: propagate `X-Correlation-Id` from inbound request.

**Do not invent request/response fields** not shown in official HiTRUST documentation or confirmed by integration tests. When uncertain, ask HiTRUST or capture a redacted fixture before coding.

## Gateway methods vs upstream paths

| # | VeriFido path | Purpose | Gateway method |
|---|---------------|---------|----------------|
| 1 | `/fido2/attestation/options` | Bind Step 1 | `GetAttestationOptions` |
| 2 | `/fido2/attestation/result` | Bind Step 2 | `SubmitAttestationResult` |
| 3 | `/fido2/assertion/options` | Login Step 1 | `GetLoginOptions` |
| 4 | `/fido2/assertion/result` | Login Step 2 | `SubmitLoginResult` |
| 5a | `/fido2/rpMessage` | Client error (direct) | `ReportClientMessage` |
| 5b | `/fido2/clientMessage` | Client error (RP proxy) | `ReportClientMessage` |
| 6 | `/fido2/user/remove` | Deregister user | `RemoveUser` |

**6 gateway methods**, **7 upstream URL paths** (client-message branches on `UseRpProxy`).

## Attestation Options request

```json
{
  "rpId": "<domain>",
  "rpTxId": "<guid>",
  "rpUsername": "<email>",
  "username": "<email>",
  "displayName": "<name>",
  "attestation": "direct",
  "extensions": {
    "deviceType": "ios|android|web",
    "systemId": "<systemId>"
  },
  "isPaymentFromRp": false,
  "dsn": null
}
```

Generate `rpTxId` server-side (GUID). Return VeriFido’s `txId` to the client for Step 2 correlation.

## Attestation Result request

Required: `txId`, `rpTxId`, `username`, `id` (credentialId), `response`, `type`.

```json
{
  "rpId": "...",
  "rpTxId": "...",
  "rpUsername": "...",
  "txId": "...",
  "username": "...",
  "displayName": "...",
  "systemId": "...",
  "isPaymentFromRp": false,
  "id": "<credentialId>",
  "type": "public-key",
  "response": {
    "clientDataJSON": "...",
    "attestationObject": "..."
  }
}
```

Optional (confirm with HiTRUST before exposing to app API): `fido2auth`, `fido2authPwd`.

## Assertion Options request

```json
{
  "rpId": "...",
  "rpTxId": "<guid>",
  "rpUsername": "<email-or-empty>",
  "username": "<email-or-empty>",
  "isPaymentFromRp": false,
  "extensions": {
    "deviceType": "ios",
    "systemId": "...",
    "credentialsId": null
  }
}
```

## Assertion Result request

```json
{
  "rpId": "...",
  "rpTxId": "...",
  "rpUsername": "...",
  "txId": "...",
  "username": "...",
  "displayName": "...",
  "id": "<credentialId>",
  "rawId": "...",
  "type": "public-key",
  "extensions": { "deviceType": "...", "systemId": "..." },
  "response": {
    "clientDataJSON": "...",
    "authenticatorData": "...",
    "signature": "...",
    "userHandle": "..."
  }
}
```

## Assertion Result response (identity)

Typical success envelope includes:

```json
{
  "returnCode": "0",
  "status": "...",
  "errorMessage": null,
  "userData": {
    "username": "...",
    "displayName": "...",
    "id": "..."
  },
  "rpTxId": "..."
}
```

- `userData` is the **authoritative** identity source after assertion success.
- `userData.username` may be internal id or email — confirm semantics with HiTRUST for your tenant.
- `userData.id` may be stable internal identifier — prefer for mapping when email unavailable.

## User Remove request

```json
{
  "rpId": "...",
  "rpTxId": "<guid>",
  "rpUsername": "...",
  "username": "...",
  "systemId": "...",
  "operator": "<username>",
  "operatorSource": "VeriFIDO API"
}
```

## RP Message / Client Message request

```json
{
  "rpId": "...",
  "rpTxId": "<guid>",
  "txId": "...",
  "clientStep": "...",
  "messageData": "..."
}
```

BFF generates new `rpTxId` per report if client did not supply one.

## Response envelope (all flows)

Common fields across attestation/assertion/message/remove responses:

| Field | Type | Notes |
|-------|------|-------|
| `returnCode` | string | **Source of truth** for success/failure |
| `status` | string | Informational; do not rely on alone |
| `errorMessage` | string? | Safe message for logs; map to client-safe text |
| `timeout` | int | Options responses |
| `txId` | string? | Step 1; echo to client |
| `rpTxId` | string? | Fill from server context if empty in response |

### Success codes

`0`, `0000`, `ok` (case-insensitive).

### HTTP status handling

| HTTP | Behavior |
|------|----------|
| 2xx + success `returnCode` | Success |
| 2xx + non-success `returnCode` | Domain failure — surface safe error |
| Non-2xx | Log body (redact secrets); deserialize if possible; treat empty body as failure |
| Network timeout | Retry only idempotent-safe operations; Step-2 may not be safely retried without idempotency key — confirm with HiTRUST |

Do **not** assume HTTP 200 means success.

### Empty / malformed body

Deserialize failure or empty `returnCode` → treat as failure; log correlation id.

If response `rpTxId` empty, fill from request context before returning to client.

## JSON property names

VeriFido uses camelCase JSON with explicit names, e.g.:
- `clientDataJSON` (not `clientDataJson`)
- `attestationObject`
- `authenticatorData`
- `isPaymentFromRp`
- `fido2auth`, `fido2authPwd` (attestation result, optional)

Do not apply a global PascalCase→camelCase policy that overrides explicit `[JsonPropertyName]` / attribute mappings.

Serializer: `PropertyNamingPolicy = null` (System.Text.Json) or equivalent — honor explicit wire names.

## Auth header

```
ApiKey: {RpId}||{ApiKey}
```

- Header name is literally `ApiKey` (not `Authorization`)
- Value is pipe-delimited composite of RP id and secret
- Attach only when ApiKey is non-empty (empty config → silent auth failure risk in dev)
- Log redaction: show `rpId||****` + last 4 chars of key at most

## RP Proxy vs Direct

| Setting | ApiBaseUrl points to | client-message path |
|---------|---------------------|---------------------|
| `UseRpProxy=false` | VeriFido host | `/fido2/rpMessage` |
| `UseRpProxy=true` | Your RP proxy host | `/fido2/clientMessage` |

This is the **only** VeriFido path that branches on proxy mode. All other `/fido2/*` paths stay the same.

### Startup validator (both directions)

| Misconfiguration | Prod | Dev |
|------------------|------|-----|
| `UseRpProxy=false` + RP-proxy-like host | throw | warn |
| `UseRpProxy=true` + VeriFido-direct host | throw (recommended) | warn |

Heuristics (tune per project):
- RP host signals: `fido.` prefix, `*-rp`, localhost without VeriFido path
- VeriFido host signals: `hitrustpay`, `veri-fido`, `verifido`

## Shared settings mapping

```
FidoSharedSettings.RpId            ← VeriFido:RpId
FidoSharedSettings.SystemId        ← VeriFido:SystemId
FidoSharedSettings.ConnectorId     ← VeriFido:ConnectorId
FidoSharedSettings.IsPaymentFromRp ← VeriFido:IsPayment
```

## Transaction store

`IFidoTransactionStore` options:

### A. Noop (default when VeriFido guarantees documented)

- Client echoes `txId` + `rpTxId` (+ `challenge`)
- Reject Step 2 if ids missing
- Document which VeriFido guarantees were confirmed

### B. Shared ceremony store (Redis/cache)

Store per ceremony, e.g. key `fido:ceremony:{rpTxId}`:

```json
{
  "purpose": "attestation|assertion",
  "rpTxId": "...",
  "txId": "...",
  "username": "...",
  "rpId": "...",
  "challengeHash": "...",
  "expiresAt": "..."
}
```

**Never** use a global key per flow type (`fido2.attestation`) — causes cross-user collisions in multi-instance deploys.

Still accept client echo; store is authoritative for validation when enabled.

## Mock / test doubles

- `UseMockVeriFido` flag separate from general repository mocks
- Return synthetic challenges + success `returnCode`
- OTP mock must return `account` when testing account-binding
- Fixture tests for each upstream path and proxy branch

## HttpClient defaults

- Timeout: ~30s
- Content-Type: `application/json`
- Propagate `X-Correlation-Id`
- Do not log full credential payloads at Info level

## OpenAPI / app DTO mapping note

BFF OpenAPI may expose `authenticatorSelection.residentKey` as enum string.
VeriFido wire DTO may use `requireResidentKey: bool` internally.
Keep VeriFido shapes in gateway layer; expose WebAuthn-shaped app DTOs at controller.
