# Platform Prerequisites (RP Domain / ADM / Passkey Association)

Native Passkeys require OS-level trust between the app and the RP domain (`rpId`).  
**API success does not equal Passkey UI success.** Complete this before calling bind/login done.

## Checklist

```
Platform prerequisites:
- [ ] 1. Choose rpId per environment (dev/staging/prod domains)
- [ ] 2. Register RP in HiTRUST VeriFido ADM (systemId, ApiKey, domains)
- [ ] 3. Serve AASA on rpId (iOS)
- [ ] 4. Serve assetlinks.json on rpId (Android)
- [ ] 5. Register Android APK signing cert hash in VeriFido ADM
- [ ] 6. Configure iOS Associated Domains entitlements per flavor
- [ ] 7. Configure Android asset_statements / intent-filter per flavor
- [ ] 8. Cross-validate: BFF options rpId == association domain for each flavor
- [ ] 9. Smoke-fetch .well-known URLs and confirm 200 + correct body
```

## 1. rpId = WebAuthn relying party id

- Must be a domain serving HTTPS with `.well-known` association files
- Must match what VeriFido returns in bind/login options (`rp.id` / `rpId`)
- Use **separate** domains (or separate association files) for non-prod vs prod
- Client takes `rpId` from options response — native entitlements must list every environment `rpId` the app may hit

Example placeholders:
- prod: `api.example.com`
- non-prod: `fido-dev.example.com`

## 2. BFF API host vs rpId (common split)

Many deployments use **different hosts**:

| Role | Example | Used for |
|------|---------|----------|
| BFF API base URL | `https://api.example.com/app` | REST calls |
| rpId / association domain | `https://fido.example.com` | WebAuthn + AASA + assetlinks |

This is valid when:

- BFF dev/staging returns `rpId` matching the association domain for that flavor
- ADM registers the association domain (not necessarily the API host)
- Client never assumes `rpId` = API hostname

**Failure mode:** API calls succeed, options return `rpId=A`, but app association lists domain `B` → OS never shows passkey UI.

Fill the environment matrix with **both** API base URL and rpId per flavor.

## 3. HiTRUST VeriFido ADM

Obtain from HiTRUST / VeriFido ops (secrets — not in git):

| Item | Used for |
|------|----------|
| `ApiKey` | `ApiKey: {rpId}||{apiKey}` header |
| `SystemId` | extensions / remove / options |
| `ConnectorId` | optional device connector |
| RP domain list | must include every environment `rpId` |
| Android APK Key Hash | **separate** from assetlinks — register in ADM |

Failing to register the APK key hash in ADM while only fixing `assetlinks.json` is a common “Android still broken” cause.

## 4. iOS — apple-app-site-association

Serve at:

```
https://<rpId>/.well-known/apple-app-site-association
```

(often mirrored at `https://<rpId>/apple-app-site-association`)

Minimum `webcredentials` content:

```json
{
  "webcredentials": {
    "apps": [
      "<TEAMID>.<bundle.id>",
      "<TEAMID>.<bundle.id.dev>"
    ]
  }
}
```

App entitlements must include:

```
webcredentials:<rpId>
```

Debug: `webcredentials:<rpId>?mode=developer`

Requirements:
- iOS 16+ for `ASAuthorizationPlatformPublicKeyCredentialProvider`
- Content-Type typically `application/json` (no `.json` extension on AASA file)
- Register **every** bundle id (prod + dev flavors) referenced in AASA

## 5. Android — Digital Asset Links

Serve at:

```
https://<rpId>/.well-known/assetlinks.json
```

Example (`android_app` namespace):

```json
[
  {
    "relation": ["delegate_permission/common.get_login_creds"],
    "target": {
      "namespace": "android_app",
      "package_name": "com.example.app",
      "sha256_cert_fingerprints": ["AA:BB:CC:..."]
    }
  }
]
```

Some projects use `asset_statements` with `namespace: "web"` pointing at `https://<rpId>` — both patterns exist; match your app's manifest/resources format.

App side:
- Flavor-specific `asset_statements` pointing at the correct **rpId** host
- `applicationId` (not Gradle `namespace`) must match assetlinks `package_name`
- Matching `autoVerify` intent-filter / asset statements meta-data
- `FragmentActivity` (or `FlutterFragmentActivity`)

Android aggressively caches asset links. After fingerprint/JSON changes: reinstall app, wait, or clear Google Play Services cache when debugging.

Optional debug: HTTP-GET assetlinks on app start in debug builds (log status only — not required in prod).

## 6. BFF static hosting

If the BFF owns the rpId domain, serve `.well-known` files without auth:

```
wwwroot/.well-known/apple-app-site-association
wwwroot/.well-known/assetlinks.json
```

If CDN/reverse proxy owns the domain, host files there — OS fetches from `https://<rpId>/...`.

## 7. Environment matrix (required)

| Env | BFF API base URL | rpId (options) | AASA apps | Android applicationId + fingerprint | VeriFido ApiBaseUrl | UseRpProxy |
|-----|------------------|----------------|-----------|-------------------------------------|---------------------|------------|
| Dev | … | … | … | … | RP proxy or VeriFido UAT | matched |
| Staging | … | … | … | … | … | … |
| Prod | … | … | … | … | VeriFido prod | usually false |

Cross-check: for each row, `rpId` column == association domain in AASA/assetlinks/entitlements for that flavor.

## 8. CI / flavor alignment

Document how build flavors map to:

- `applicationId` / bundle id
- Association domain (`rpId`)
- BFF API base URL
- Signing certificate (debug vs release fingerprints)

Smoke test the flavor you ship to testers, not only debug builds.

## 9. Smoke checks

```bash
curl -sI "https://<rpId>/.well-known/apple-app-site-association"
curl -s  "https://<rpId>/.well-known/assetlinks.json"
```

Compare response bodies against environment matrix before device testing.

## 10. Done criteria for platform

- [ ] AASA returns 200 with expected TeamID + bundle IDs
- [ ] assetlinks returns 200 with expected package + SHA-256
- [ ] ADM lists matching rpId domains and Android key hash
- [ ] BFF `/config` or login/options `rpId` matches association domain for target flavor
- [ ] Bind ceremony shows OS passkey UI on a real device (signed build for release)
- [ ] Login ceremony finds the bound credential on the same device
