---
sidebar_position: 4
---

# Platform Releases

A [trust policy](../guides/verify-a-running-app.md) pins the platform an app runs on: the release version, the two sidecar images, the launch measurement and the policy-signing key. These values change with a platform release. This page lists them for the hosted platform (`app.enclava.dev`), so you can take them from here instead of from the app you are judging.

An app stays on the release it was last deployed on. A new release reaches it at its next `enclava deploy`, not before. `enclava describe https://<app-origin>` prints the release an app is on.

## Releases

Newest first. Releases signed before 30 October 2026 are not listed.

### `production-kata431-2026.12.22.1`

Signed on 22 December 2026. Apps on this release answer proof bundle v1 and [v2](#proof-bundle-v2).

Compared with `production-kata431-2026.12.15.1`, the release version and the attestation proxy digest changed. The other values are the same.

```json
{
  "amd": {
    "allowed_measurements": [
      "6320ad306e4526b581ce19c818048e99ef90f0b71b6c1f5930bd4cb7fee5b57c053d0bc257e7cdb1c1105c90047fcc0e"
    ]
  },
  "target": {
    "attestation_proxy_digests": [
      "sha256:84cb0171f8c4de3afc85be295593750618e0f66e9d500496c3def0c0e34e0731"
    ],
    "caddy_digests": [
      "sha256:e4ab07ae747da4299053b180048b4645d4ecfbd76de06894c22aedc83c075ef6"
    ],
    "platform_release_versions": ["production-kata431-2026.12.22.1"],
    "runtime_classes": ["kata-qemu-snp"]
  },
  "trusted_policy_signing_pubkeys": [
    "a30aa9b38838966d9c977cc6be20d3aa6049af3f5ee85ac9d1e29575c84953f7"
  ]
}
```

### `production-kata431-2026.12.15.1`

Signed on 15 December 2026. Apps on this release answer proof bundle v1 and [v2](#proof-bundle-v2).

Compared with `production-kata431-2026.10.30.1`, the release version and the attestation proxy digest changed. The other values are the same.

```json
{
  "amd": {
    "allowed_measurements": [
      "6320ad306e4526b581ce19c818048e99ef90f0b71b6c1f5930bd4cb7fee5b57c053d0bc257e7cdb1c1105c90047fcc0e"
    ]
  },
  "target": {
    "attestation_proxy_digests": [
      "sha256:17eb7357e01d3e75053ed7ee74b95b33bd37009f3e5b62ae9312bbd254a02319"
    ],
    "caddy_digests": [
      "sha256:e4ab07ae747da4299053b180048b4645d4ecfbd76de06894c22aedc83c075ef6"
    ],
    "platform_release_versions": ["production-kata431-2026.12.15.1"],
    "runtime_classes": ["kata-qemu-snp"]
  },
  "trusted_policy_signing_pubkeys": [
    "a30aa9b38838966d9c977cc6be20d3aa6049af3f5ee85ac9d1e29575c84953f7"
  ]
}
```

### `production-kata431-2026.10.30.1`

Signed on 30 October 2026. Apps on this release answer proof bundle v1.

A policy for an app on this release holds the values below. The fragment has the same shape as your policy file and shows only the fields a release sets.

```json
{
  "amd": {
    "allowed_measurements": [
      "6320ad306e4526b581ce19c818048e99ef90f0b71b6c1f5930bd4cb7fee5b57c053d0bc257e7cdb1c1105c90047fcc0e"
    ]
  },
  "target": {
    "attestation_proxy_digests": [
      "sha256:6c43310ec0abcede1b0c4678d05983b28f2210b0d139d9f0e68a85f1ce44ff48"
    ],
    "caddy_digests": [
      "sha256:e4ab07ae747da4299053b180048b4645d4ecfbd76de06894c22aedc83c075ef6"
    ],
    "platform_release_versions": ["production-kata431-2026.10.30.1"],
    "runtime_classes": ["kata-qemu-snp"]
  },
  "trusted_policy_signing_pubkeys": [
    "a30aa9b38838966d9c977cc6be20d3aa6049af3f5ee85ac9d1e29575c84953f7"
  ]
}
```

## When a new release appears here

Each of these fields is a list, and one matching entry is enough. So a policy can accept two releases at once:

1. Add the new release's values to your policy, next to the ones already there.
2. Redeploy the app.
3. Run `enclava verify`. Once it passes, remove the old values.

If you redeploy before step 1, verification fails until the policy lists the new values. Which check fails depends on what the release changed: `platform.release` with `PLATFORM_RELEASE_REJECTED`, `platform.sidecars` with `SIDECAR_DIGEST_REJECTED`, or `amd.measurement` with `SNP_MEASUREMENT_REJECTED`. The app is running as deployed; the policy is refusing a platform it has not been told about.

## Proof bundle v2

`enclava verify` appraises a proof bundle the app returns. With version 2 an app can serve far more verifications per second than with version 1: one hardware quote answers many requests, and the material that does not change between requests is served separately. Your policy file stays as it is and v1 keeps working. The contract and the measured capacity are in [`contracts-v2.md`](https://github.com/enclava-labs/cap/blob/main/docs/verification/contracts-v2.md).

To use v2:

1. Update the CLI to `v0.1.24` or later: `enclava update`. `v0.1.23` also asks for v2, but saves evidence differently (see [Saved evidence](#saved-evidence)).
2. When a release listed above says its apps answer v2, add its values to your policy.
3. Redeploy the app.

`enclava verify` then asks for v2 on its own. For an app that does not offer it, it falls back to v1.

### Saved evidence

`enclava verify --save-bundle <file>` saves a record that stands on its own: the run asks the app for a v1 bundle, which holds everything a later `enclava verify --bundle <file>` needs. That is also true for an app that answers v2.

CLI `v0.1.23` is the exception. It saved the v2 response, which names separately served material, and `enclava verify --bundle <file>` fetches that material from the app again. That works only while the app still serves it: until the app is redeployed or restarted, and sometimes less, because the material is refreshed from time to time. Save new records with `v0.1.24` or later. If you have to stay on `v0.1.23`, `enclava describe https://<app-origin> --save-bundle <file>` saves a record that stands on its own.
