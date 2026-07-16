# Mobile Client Integration (Flutter / WebAuthn)

Client-side half of HiTRUST VeriFido integration: Flutter + native WebAuthn bridge, calling the BFF only (never VeriFido).

BFF contract: [reference-bff-contract.md](reference-bff-contract.md).  
Platform trust: [reference-platform-prerequisites.md](reference-platform-prerequisites.md).  
Security: [reference-security.md](reference-security.md).

For **web** clients, use `navigator.credentials.create/get` against the same BFF contract; skip MethodChannel. For React Native / native-only apps, mirror the same flows with platform WebAuthn APIs.

## Architecture

```
Login / Bind UI
  → Flow notifier / view-model     # holds in-memory tx state
  → Auth / FIDO API client         # HTTP → BFF /auth/fido/*
  → Passkey native bridge          # MethodChannel (or equivalent)
  → iOS ASAuthorization / Android Credential Manager
  → PasskeyAccountIndex (optional) # UX cache only — not authorization
  → Optional local biometric gate  # UX only; not part of FIDO protocol
```

Prefer a **custom native bridge** to platform WebAuthn APIs over a third-party Passkey package unless the target project already standardized on one.

MethodChannel name is project-specific (e.g. `app/passkey_bridge`).

## Native bridge

| Method | Purpose | Native API |
|--------|---------|------------|
| `createCredential` | Bind | Android `CreatePublicKeyCredentialRequest`; iOS `ASAuthorizationPlatformPublicKeyCredentialProvider` |
| `getAssertion` | Login | Android `GetPublicKeyCredentialOption`; iOS discoverable assertion request |

Payload keys returned to Dart/JS: `id`, `type`, `rawId`, `clientDataJSON`, `attestationObject` (bind), `authenticatorData`, `signature`, `userHandle` (login).

Use **base64url** consistently for binary WebAuthn fields (no padding in transit).

### Prefer server-returned options

Native bridge should consume BFF `bind/options` / `login/options` fields:

| Field | Use |
|-------|-----|
| `challenge`, `rpId` / `rp.id` | Required |
| `pubKeyCredParams` | Registration |
| `authenticatorSelection` | Registration (`residentKey: required` for discoverable login) |
| `excludeCredentials` | Re-registration guard |
| `allowCredentials` | Android targeted assertion |
| `timeout`, `attestation`, `userVerification` | Ceremony parameters |

Hardcode WebAuthn JSON only as **fallback** when server omits fields — hardcoding causes drift from BFF/VeriFido policy.

## Platform setup

| Platform | Configuration |
|----------|----------------|
| iOS Associated Domains | `webcredentials:<rpId>` per flavor (+ `?mode=developer` for debug) |
| Android Digital Asset Links | Flavor-specific `asset_statements` / assetlinks host matching `rpId` |

- `rpId` comes from **bind/login options response** — never from API base URL host
- BFF API host and association `rpId` domain **may differ** — both must be correct for their role
- `GET /auth/fido/config`: recommended startup check
- `deviceType`: `ios` | `android` | `web`
- `deviceId`: send only if token claims require it

Android: use `FragmentActivity` (e.g. `FlutterFragmentActivity`).

iOS: `ASAuthorizationPlatformPublicKeyCredentialProvider` requires iOS 16+.

Release builds: run passkey smoke on signed release binaries (minify/ProGuard may affect Credential Manager — verify keep rules if obfuscation enabled).

## txId persistence (critical)

BFF is typically **stateless**. Step 2 requires echoed `txId`, `rpTxId`, `challenge`.

**Recommended: in-memory only** for single-screen async flows.

### Bind — store in flow state

After `bind/options` succeeds, keep until `bind/result`:

```
bindTxId, bindRpTxId, bindChallenge, bindRpId,
bindUserId, bindUserName, bindUserDisplayName
```

### Login — keep options in local scope

```dart
final options = await api.getLoginOptions(...);
final assertion = await bridge.getAssertion(
  challenge: options.challenge,
  rpId: options.rpId,
  allowCredentialIds: options.allowCredentials?.map((c) => c.id).toList(),
);
await api.submitLoginResult(
  txId: options.txId,
  rpTxId: options.rpTxId,
  challenge: options.challenge,
  // ...credential fields
);
```

Secure storage for tx ids only if the app must survive process death mid-ceremony.

## PasskeyAccountIndex (optional UX helper)

**Not an authorization source.** Server decides identity from VeriFido assertion.

Maps bound passkey → member email for discoverable login when account field is empty.

After successful bind, persist (secure storage):

```
cred:{credentialId} → email
uid:{userId}        → email
```

Email source priority for index write:
1. Authenticated session email (post-login token claims)
2. Bind options `user.name` if email-shaped
3. Skip index write if no reliable email — discoverable login may fail later

On login, resolve **hint** for request `username` (server still validates):

```
1. if account field contains '@' → send as hint
2. else PasskeyAccountIndex.resolveEmail(credentialId, userHandle)
3. else decode userHandle from base64url (if utf8 email)
4. else omit / send null (discoverable)
```

On unbind: remove **only** entries for that account/credential — do not `clearAll()` on multi-account devices unless product is single-account only.

Synced passkeys / new device: index may be stale — server assertion identity is authoritative; refresh index after successful login.

## Bind flow (recommended UX)

Steps: `serviceTerms` → `otpVerification` → `binding`

| Step | Action |
|------|--------|
| 1 Terms | User agrees to passkey / biometric binding terms |
| 2 OTP | `verification/send` → enter code → `verification/verify` |
| 3 Binding | `bind/options` → optional local biometric → WebAuthn create → `bind/result` |

After OTP verify succeeds, prefetch `bind/options` (Step 1 of FIDO).

Optional: local biometric (`local_auth`) before WebAuthn register as UX confirm — OS still prompts during ceremony.

OTP resend: `resendAfterSeconds` from send response (default **300**).

Bind/result: echo `txId`, `rpTxId`, `challenge`. Username may be omitted (Bearer identifies account).

## Login flow

```
1. login/options (username optional)
2. native getAssertion
3. resolve username hint (field / account index / userHandle)
4. login/result with echoed txId/rpTxId/challenge + assertion fields
5. store accessToken + refreshToken from response
```

### Platform assertion differences

| Platform | allowCredentials | Behavior |
|----------|------------------|----------|
| **Android** | Pass `allowCredentialIds` from options | Targeted credential |
| **iOS** | Often ignore allow list | Discoverable assertion (challenge + rpId) |

Register with `residentKey: required` so iOS discoverable login works.

### Android registration defaults (fallback only)

- `pubKeyCredParams`: ES256 (-7), RS256 (-257)
- `residentKey`: `"required"`
- `userVerification`: `"preferred"`
- `attestation`: `"direct"`
- `timeout`: 60000

## Error UX (differentiate — do not collapse)

| Condition | User-facing | Also |
|-----------|-------------|------|
| Login options 400 (no credentials) | Passkey not bound | — |
| Login result 401 | Invalid / unbound / identity issue | Log detail |
| User cancel (`PlatformException`) | Silent or "Cancelled" | **Do not** show "not bound" |
| Network / timeout | Retry message | Distinguish from unbound |
| Association / `invalid_challenge` | Contact support / reinstall hint | `POST /client-message` |
| Bind OTP invalid | Invalid code; retry within cooldown | — |
| WebAuthn native error | Friendly message | `POST /client-message` recommended |

Keep richer internal logs than user-facing copy.

## Endpoints the client should wire

| Endpoint | Priority |
|----------|----------|
| POST `/auth/fido/verification/send` | **Required** (bind) |
| POST `/auth/fido/verification/verify` | **Required** (bind) |
| POST `/auth/fido/bind/options` | **Required** |
| POST `/auth/fido/bind/result` | **Required** |
| POST `/auth/fido/login/options` | **Required** |
| POST `/auth/fido/login/result` | **Required** |
| GET `/auth/fido/binding-status` | **Required** (settings) |
| POST `/auth/fido/remove` | **Required** |
| GET `/auth/fido/config` | Recommended |
| POST `/auth/fido/client-message` | Recommended (errors) |

## Mobile verification checklist

- [ ] MethodChannel (or equiv.) on iOS + Android with base64url payloads
- [ ] Native bridge consumes server WebAuthn options (not only hardcoded JSON)
- [ ] Associated Domains / assetlinks match environment **rpId** (not only API host)
- [ ] Bind: OTP → verify → bind/options → (optional local bio) → createCredential → bind/result
- [ ] txId/rpTxId/challenge held until result
- [ ] PasskeyAccountIndex: save on bind when email known; per-account clear on remove
- [ ] Login username hint resolves to email when possible; server validates identity
- [ ] Android passes allowCredentialIds; iOS discoverable path tested
- [ ] deviceType always sent
- [ ] User cancel ≠ unbound ≠ network error in UX
- [ ] client-message wired for ceremony failures (recommended)
- [ ] Release/signed build passkey smoke on real device
- [ ] Unit tests for account index + bind state machine
