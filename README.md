# Mini DFI firmware distribution

This public repository distributes signed firmware updates for Mini DFI.

The private source repository is separate. This repository contains only
distribution artifacts:

- `manifest.json`: signed release manifest
- `firmware/mini-dfi-1.1.1-signed.bin`: signed application image
- `checksums.sha256`: public checksums
- `index.html`: GitHub Pages landing page

Updates are cryptographically signed with the production RSA-3072 key.
The device trust anchor is the embedded public key, not this repository.

Publication does not automatically authorize installation. The current
manifest is signed and explicitly unapproved (`"approved": false`).

Public URLs:

- https://cedricjordi-eng.github.io/mini-dfi-updates/manifest.json
- https://cedricjordi-eng.github.io/mini-dfi-updates/firmware/mini-dfi-1.1.1-signed.bin

Do not upload source code, private keys, Wi-Fi credentials, NVS dumps,
or flash backups to this repository.
