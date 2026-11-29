# AGENTS.md

peephole-android is the Android companion app for peephole: QR pairing with a node, IP detail, lookups, probes and scans from a phone.

## Rules

This app follows the overcuriousity dev manifest **v2026.11.3**:
https://github.com/overcuriousity/overcuriousity-dev-manifest/tree/v2026.11.3/manifest

- Language: kotlin (a native mobile client, STK-05). Kind: mobile client of a web app.
- Colours come from peephole's token file; keep them in step with `assets/css/00-tokens.css` there.
- Versions are CalVer `YYYY.M.N` from the next tag. `versionCode` is `major*10000 + minor*100 + patch` (`release.yml`), so `2026.12.0` gives 20261200 and keeps climbing.

## Deviations

| Rule | Deviation | Why | Status |
|---|---|---|---|
| VIS-13 | Inter instead of Atkinson Hyperlegible Next. | Not aligned yet. | planned |
| OPS-01 | Tags so far are SemVer (`v0.4.0`). | Switches at the next tag. | planned |
| OPS-23 | No AIRGAP.md or THIRD-PARTY-LICENSES at the repo root (font licences ship in `app/src/main/assets/licenses/`). | Not written yet. | planned |

## Commands

- `./gradlew lintDebug testDebugUnitTest assembleDebug`
- Release: push the tag `vYYYY.M.N`; the workflow signs and publishes the APK.
