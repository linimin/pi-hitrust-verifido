# Common Anti-Patterns (Production Validation)

Patterns observed when validating VeriFido integrations against production-grade BFF + mobile implementations.
Use as a review checklist — **not** as project-specific documentation.

Severity: **P0** (security/correctness), **P1** (reliability/UX), **P2** (test/ops gap).

---

## P0 — Security / identity

### A1. Public login trusts client email

**Symptom:** `POST /login/result` uses `if requestUsername contains '@' → token subject`.

**Risk:** Attacker with any valid assertion artifact could pair it with arbitrary email if upstream binding is weak.

**Fix:** Token subject from VeriFido `userData` after assertion success; request username is hint only; mismatch → 401.

**Validate:** Integration test sends conflicting `username` + mock VeriFido identity → expect 401.

---

### A2. Directory lookup miss still issues full token

**Symptom:** Personnel/user lookup returns empty; issuer still `Issued=true` with fallback claims (e.g. `UserId=email`, default tenant).

**Risk:** Passkey login succeeds for unknown/disabled users; wrong tenant scope.

**Fix:** Choose fail-closed (recommended) or explicit degraded-claims policy with restricted scopes + alerting.

**Validate:** Test lookup miss path; assert 401 or documented minimal claims.

---

### A3. OTP account binding bypass

**Symptom:** OTP verify checks `result.Account != bearer` only when `Account` is non-empty.

**Risk:** Provider returns valid with empty account → any Bearer passes verify gate.

**Fix:** Require non-empty account from provider, or bind OTP session id to Bearer at send time.

**Validate:** Mock OTP success with null account → expect 400.

---

## P0 — Ceremony / transaction store

### A4. Global transaction store key

**Symptom:** `IFidoTransactionStore` key is `fido2.attestation` / `fido2.assertion` (no user/tx scope).

**Risk:** Multi-user or multi-instance BFF cross-wires ceremonies.

**Fix:** Key per ceremony: `fido:ceremony:{rpTxId}` with purpose + username + TTL; atomic consume.

**Validate:** Two parallel bind flows for different users → no cross-completion.

---

## P1 — Client / UX

### A5. All PlatformExceptions mapped to "not bound"

**Symptom:** User cancel, association failure, invalid challenge → same message as unbound account.

**Risk:** Masks misconfiguration; users cannot self-recover; support burden.

**Fix:** Branch on exception code/message; cancel = silent; association = specific guidance.

---

### A6. PasskeyAccountIndex skipped when session email missing

**Symptom:** After bind, index write skipped if token email empty; discoverable login later fails.

**Risk:** Bind appears successful; passkey login without account field breaks.

**Fix:** Require email source before bind completes, or use bind options `user.name` when email-shaped; block bind success UX if index cannot be written (product decision).

---

### A7. Unbind clears entire account index

**Symptom:** `clearAll()` on single-account unbind.

**Risk:** Multi-account device loses mappings for other users.

**Fix:** `clearForEmail(email)` / `clearCredential(credentialId)` only.

---

### A8. Unbind failure is silent

**Symptom:** Remove API failure → no UI feedback; local state unchanged.

**Risk:** User believes passkey removed; server still bound.

**Fix:** Surface error; refresh binding-status.

---

## P1 — Platform / environment

### A9. API host OK but rpId association mismatch

**Symptom:** BFF API on `api.example.com`; options return `rpId=fido.example.com`; app association only lists API host.

**Risk:** API green; OS never shows passkey sheet.

**Fix:** Environment matrix cross-check; client uses options `rpId`; entitlements list every rpId per flavor.

---

### A10. Android assetlinks package_name ≠ applicationId

**Symptom:** Gradle `namespace` used in docs; assetlinks uses wrong package.

**Risk:** Digital Asset Links verification fails.

**Fix:** assetlinks `package_name` = flavor `applicationId` + correct signing fingerprint.

---

## P1 — BFF / upstream

### A11. binding-status via assertion/options side effect

**Symptom:** Every status poll calls VeriFido assertion options.

**Risk:** Orphan transactions, audit noise, rate limits — confirm with HiTRUST.

**Fix:** Prefer local registry; throttle status polls; document fallback.

---

### A12. Rate limit via message substring

**Symptom:** 429 when upstream message contains `"rate limit"`.

**Risk:** Breaks when vendor changes copy.

**Fix:** Map structured error codes from OTP/upstream provider.

---

### A13. client-message success inferred from HTTP status only

**Symptom:** Client treats HTTP 200 as forward success.

**Risk:** Misses `{ success: false }` body.

**Fix:** Check response body `success` field.

---

## P2 — Test / CI gaps

### A14. Mock OTP omits account field

**Symptom:** `VerifyOtp` mock returns valid without `account`.

**Risk:** CI never tests OTP account ≠ Bearer rejection.

**Fix:** Mock must return account matching or conflicting Bearer for respective tests.

---

### A15. No login identity mismatch test

**Symptom:** Happy-path only integration tests.

**Fix:** Add explicit mismatch case (see A1).

---

### A16. No passkey ceremony integration test

**Symptom:** Tests named "fido" but only cover password login or webview.

**Fix:** Add device/manual test plan; unit-test state machine + account index.

---

## Review workflow

When validating a new or existing integration:

1. Scan for A1–A4 (P0) in BFF flow service + token issuer + OTP workflow.
2. Scan mobile for A5–A8 + A9–A10.
3. Confirm tests cover A14–A16.
4. Document any behavior that depends on undocumented VeriFido guarantees → ask HiTRUST before marking done.
