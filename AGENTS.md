# How to Implement HUKS Attestation

HarmonyOS smart watch codelab for TEE key attestation with Universal Keystore Kit: one page with two buttons. "Attest (device)" takes a random nonce from a simulated server, generates a fresh ECC P-256 key in the TEE and calls `huks.anonAttestKeyItem` with the nonce as challenge, which returns an X.509 certificate chain. "Verify (server)" parses the chain with Device Certificate Kit, validates it against the pinned Huawei attestation root CA, reads the challenge from the attestation extension of the leaf certificate and compares it with the issued nonce. Both sides run on the watch. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `@ComponentV2` single page |
| SDK | HarmonyOS 6.1.1(24) target, 6.0.0(20) compatible (`build-profile.json5`) |
| Kits | Universal Keystore Kit (`huks`), Device Certificate Kit (`cert`), Localization Kit (`resourceManager`), ArkTS (`util`), Basic Services Kit |
| Permissions | `ohos.permission.INTERNET` (declared; the code makes no network calls) |
| Third-party packages | None |
| Tested on | Huawei Watch 5/6, Huawei Watch Kids X1 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Attest and Verify buttons, status text; keeps the PEM chain between the two steps |
| `entry/src/main/ets/attest/app/HuksAttestation.ets` | Device side: delete and regenerate key `tee-attest-demo-key`, then `anonAttestKeyItem` with `HUKS_TAG_ATTESTATION_CHALLENGE` |
| `entry/src/main/ets/attest/server/AttestationServer.ets` | Simulated backend: issues the nonce (random UUID without dashes), forwards to the verifier |
| `entry/src/main/ets/attest/server/AttestationVerifier.ets` | Parses the PEM chain, validates it with `X509CertChain` against the root CA, checks the challenge, previews the leaf public key |
| `entry/src/main/ets/attest/server/Asn1.ets` | Minimal DER reader: finds extension OID 1.3.6.1.4.1.2011.2.376.1.3 (`ATTESTATION_EXT_OID`) and extracts the challenge |
| `entry/src/main/resources/rawfile/huawei_attest_root_ca.pem` | Pinned Huawei attestation root CA (public certificate) |

## Before it runs

- Needs a real watch with a TEE; on the emulator attestation fails and the page shows "needs a real TEE device".
- The verifier runs on the device only for the demo. In a real system the server issues the nonce and verifies the chain; never trust a verification done on the device being attested.

## How attestation works here

- Anonymous attestation needs a newly generated key, so `generateFreshKey` deletes the alias before every attestation. Reusing the key makes `anonAttestKeyItem` fail.
- `anonAttestKeyItem` needs no extra permission; `attestKeyItem` would need `ohos.permission.ATTEST_KEY`.
- Verification reports two separate results: chain trusted and nonce matched. Both must be true for the device to count as genuine and the attestation as fresh.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later (README: 6.1.1 Release); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`) or private keys; the root CA PEM is public and stays.
- Do not log full certificate chains in production code; `HuksAttestation.ets` prints them with `console.info` for the demo.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
