# HiTRUST VeriFido Integration Checklist

Do not mark VeriFido integration complete until all applicable items pass.

See also: [reference-security.md](reference-security.md), [reference-anti-patterns.md](reference-anti-patterns.md).

## Platform prerequisites

See [reference-platform-prerequisites.md](reference-platform-prerequisites.md).

- [ ] Environment matrix filled (BFF API URL, rpId, ApiBaseUrl, UseRpProxy, package/bundle ids)
- [ ] BFF options `rpId` matches association domain per flavor (not only API host)
- [ ] AASA served on each environment rpId
- [ ] assetlinks.json served on each environment rpId
- [ ] VeriFido ADM: domains + Android APK key hash registered
- [ ] Real-device smoke: OS passkey sheet appears on bind and login
- [ ] Release/signed build passkey smoke (if obfuscation enabled)

## Contract / schema

- [ ] API documents all 10 BFF routes (adapt path prefix)
- [ ] Response fields are camelCase
- [ ] Contract tests validate each endpoint against schema
- [ ] Nested `credential` and flat credential fields both accepted on bind/login result
- [ ] `clientDataJSON` wire name preserved at VeriFido boundary

## Auth guards

- [ ] `/verification/send` → 401 without Bearer
- [ ] `/verification/verify` → 401 without Bearer
- [ ] `/bind/options`, `/bind/result` → 401 without Bearer
- [ ] `/binding-status`, `/remove` → 401 without Bearer
- [ ] `/login/options`, `/login/result`, `/config`, `/client-message` → public

## OTP gate

- [ ] `/bind/options` returns 400 when OTP not verified
- [ ] `/bind/result` returns 400 when OTP not verified
- [ ] Successful bind clears verification state
- [ ] `/verification/send` clears prior verification before resend
- [ ] OTP verify rejects when provider account ≠ Bearer account
- [ ] OTP verify rejects empty-account valid responses (unless explicitly allowed)
- [ ] Rate limit maps to 429 (structured code preferred over message substring)
- [ ] `resendAfterSeconds` = 300 on send success (or project-documented value)
- [ ] OTP attempt limit enforced (max tries per code)

## Identity safety

- [ ] Bind/remove reject username != Bearer account
- [ ] OTP verify rejects token account != Bearer account
- [ ] Controller overwrites username from token when binding
- [ ] Login: token subject from VeriFido verified identity only
- [ ] Login: request username mismatch with verified identity → 401
- [ ] PasskeyAccountIndex (if used) not treated as authorization source

## Ceremony / transaction security

- [ ] Bind/login Step 2 requires echoed txId + rpTxId (noop store)
- [ ] Step 2 fails when txId missing (stateless path)
- [ ] Replay of consumed txId/rpTxId rejected (test or documented VeriFido guarantee)
- [ ] Expired ceremony rejected (store TTL or upstream)
- [ ] Bind tx cannot complete login Step 2 (purpose mix-up)
- [ ] If shared tx store: per-ceremony key (not global `fido2.attestation`)
- [ ] If shared tx store: atomic one-time consumption
- [ ] Concurrent ceremonies for two users do not cross-contaminate (multi-instance)

## FIDO flows (mock or integration)

- [ ] Bind options returns challenge, txId, rpTxId
- [ ] Bind result succeeds with echoed txId/rpTxId
- [ ] Bind result fails without txId (stateless/noop store)
- [ ] Login options returns allowCredentials when user bound
- [ ] Login options allows empty username (discoverable)
- [ ] Login options returns 400 when username given but no credentials
- [ ] Login result returns accessToken + refreshToken on success
- [ ] Login result returns 401 on VeriFido failure
- [ ] Login result returns 401 on identity mismatch
- [ ] Remove returns success and calls VeriFido `/fido2/user/remove`
- [ ] Client-message forwards to correct path per UseRpProxy
- [ ] Client-message: HTTP 200 with `success:false` when forward fails (if that is BFF policy)

## Token issuance

- [ ] AuthSessionIssuer called after assertion success only
- [ ] Email-shaped directory key from verified sources when available
- [ ] Token claims include authMethod=passkey, deviceId when provided
- [ ] Issued=false surfaces as login 401, not 200 with empty tokens
- [ ] Directory lookup miss behavior documented and tested (fail closed or degraded)
- [ ] Degraded-claims policy logged and alertable if used

## Configuration

- [ ] VeriFido settings bound from config section
- [ ] Startup validator catches UseRpProxy=false + RP-proxy ApiBaseUrl (prod fail)
- [ ] Startup validator catches UseRpProxy=true + VeriFido-direct host (recommended)
- [ ] ApiKey never returned from /config
- [ ] ApiKey redacted in logs
- [ ] ApiKey header attached when configured (empty key fails loudly in prod)

## DI / environment

- [ ] Mock VeriFido repository swappable for CI (`UseMockVeriFido`)
- [ ] Mock OTP verify returns `account` when testing account binding
- [ ] Verification store uses Redis (or shared store) in multi-instance deploy; in-memory OK for single-node/dev
- [ ] HttpClient timeout configured (e.g. 30s)
- [ ] IFidoTransactionStore registered (noop or scoped ceremony store)

## Integration test matrix (minimum)

| Test | Expected |
|------|----------|
| GET /config | 200, rpId present, no ApiKey |
| POST verification/send + auth | 200, masked destination, resendAfterSeconds |
| POST verification/send no auth | 401 |
| POST bind/options no OTP | 400 |
| POST login/options unknown user | 400 when username policy requires credentials |
| POST login/options empty username | 200 (discoverable) |
| POST login/result identity mismatch | 401 |
| POST client-message | 200 (check body success) |
| Directory lookup miss | 401 or degraded per documented policy |

## Mobile / client (if in scope)

See [reference-mobile-flutter.md](reference-mobile-flutter.md).

- [ ] Native WebAuthn bridge (iOS ASAuthorization + Android Credential Manager) or web credentials API
- [ ] Bridge consumes server-returned WebAuthn options
- [ ] txId/rpTxId/challenge in in-memory flow state
- [ ] PasskeyAccountIndex: save on bind when email known; per-account clear on remove
- [ ] Bind: terms → OTP verify → bind/options → optional local bio → WebAuthn → bind/result
- [ ] deviceType sent; deviceId if required by token claims
- [ ] iOS discoverable assertion path; Android allowCredentialIds from options
- [ ] Associated Domains / assetlinks match environment **rpId**
- [ ] User cancel ≠ unbound ≠ network error in UX
- [ ] client-message wired on ceremony errors (recommended)
- [ ] Release build passkey smoke on target device

## Security review points

- [ ] No passkey bind without authenticated session + OTP
- [ ] No cross-account bind/remove
- [ ] No token issuance from unvalidated client username on public login
- [ ] VeriFido ApiKey in header only, not query/body
- [ ] Error messages do not leak internal ids or ApiKey
- [ ] CORS/auth policies consistent with other auth endpoints
- [ ] client-message rate limited and body size capped
- [ ] Credential payloads not logged at Info level
- [ ] Project adapters (OTP, directory, token) do not embed unrelated vendor APIs into VeriFido gateway layer

## Definition of done

All of the following must be true:

1. All 10 BFF endpoints implemented and tested
2. OTP gate enforced on both bind steps
3. Ceremony tx echo (or scoped shared store) verified with replay/mix-up coverage
4. Token issuance from VeriFido-verified identity with documented lookup-miss policy
5. Platform association smoke passed on target device(s) for correct `rpId`
6. Startup routing validator covers proxy misconfiguration (both directions recommended)
7. Client differentiates cancel / unbound / association / network errors
