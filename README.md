# pi-hitrust-verifido

Pi package containing the `hitrust-verifido-integration` skill.

## Contents

- `skills/hitrust-verifido-integration/SKILL.md`
- Supporting references used by the skill:
  - `reference-bff-contract.md`
  - `reference-verifido-api.md`
  - `reference-platform-prerequisites.md`
  - `reference-mobile-flutter.md`
  - `verification-checklist.md`

## Install locally in pi

```bash
pi install /Users/linimin/dev/pi-hitrust-verifido
```

Or from the repo root:

```bash
pi install .
```

## Install from npm in pi

```bash
pi install npm:pi-hitrust-verifido
```

## Use the skill

```bash
/skill:hitrust-verifido-integration
```

You can also ask pi to use the skill when implementing HiTRUST VeriFido / FIDO2 / WebAuthn / passkey integrations.

## Publish to npm

```bash
cd /Users/linimin/dev/pi-hitrust-verifido
npm login
npm publish
```

Preview the published tarball contents first:

```bash
npm run pack:check
```

## Notes

- Package name `pi-hitrust-verifido` should be checked before publishing (`npm view pi-hitrust-verifido`).
- This package publishes only the skill resources, README, and LICENSE.
- The skill is self-contained: no external sample repository is required.
