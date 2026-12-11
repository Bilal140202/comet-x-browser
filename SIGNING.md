# Signing

The Comet-X release key is not in this repo and must never be.

## Where it lives

| Copy | What it is | Where |
| --- | --- | --- |
| Private Drive folder | `cometx-release.jks`, `keystore.properties`, this note | the apps keystore folder in the owner's Drive |
| Repo secrets | `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD` | Bilal140202/comet-x-browser, Actions secrets |
| Vault | the keystore password as a saved login | vault entry "Comet-X release keystore password" |

## Identity

- Alias: `cometx`
- Algorithm: RSA 2048, self-signed, valid 10000 days
- Certificate SHA-256:
  `E1:21:F9:A9:16:5D:89:5C:56:FC:BE:71:F3:FA:EF:F3:73:3E:4D:B5:10:35:A2:27:2C:25:D3:4D:43:C7:75:66`

Every release APK must be signed with that certificate. CI verifies it and fails the build otherwise.

## How CI signs

`.github/workflows/ci.yml` passes the four secrets to the release build. `app/build.gradle.kts` decodes `KEYSTORE_BASE64` into `app/keystore/cometx-release.jks`, writes `keystore.properties` from the environment, and signs with it.

## Local builds

A local `assembleRelease` with no secrets present generates a throwaway key so the build still runs. An APK signed with a throwaway key cannot be installed over a real release. Never hand out or publish one.

## If the key is lost

Every published APK becomes un-updatable: Play Store rejects the update and sideloaded installs fail with a signature mismatch. There is no recovery short of a new applicationId. Keep all three copies current.
