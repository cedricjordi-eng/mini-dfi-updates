# Mini DFI firmware distribution

This public repository distributes signed firmware updates for Mini DFI.

The private source repository is separate. This repository contains only
distribution artifacts:

- `manifest.json`: signed release manifest
- `firmware/mini-dfi-1.1.1-signed.bin`: signed application image
- `firmware/mini-dfi-1.1.2-signed.bin`: signed application image
- `checksums.sha256`: public checksums
- `index.html`: GitHub Pages landing page

Updates are cryptographically signed with the production RSA-3072 key.
The device trust anchor is the embedded public key, not this repository.

## Current publication

| Item | Value |
| --- | --- |
| Published version | 1.1.2 |
| Approval status | approved (`"approved": true`) |
| SHA-256 | `2fb3c15214d1424a0b11c3fc45f22fd632d708e91a4d57682f8b90b671a3ba63` |
| Firmware URL | https://cedricjordi-eng.github.io/mini-dfi-updates/firmware/mini-dfi-1.1.2-signed.bin |
| Manifest URL | https://cedricjordi-eng.github.io/mini-dfi-updates/manifest.json |
| Publication date | 19 December 2026 |

The published manifest is signed and explicitly approved. A configured
device may install this release at its next eligible OTA check after it
verifies the manifest signature, owner approval, version, and firmware
signature.

The previous signed firmware `1.1.1` remains available:

- https://cedricjordi-eng.github.io/mini-dfi-updates/firmware/mini-dfi-1.1.1-signed.bin

Do not upload source code, private keys, Wi-Fi credentials, NVS dumps,
or flash backups to this repository.
