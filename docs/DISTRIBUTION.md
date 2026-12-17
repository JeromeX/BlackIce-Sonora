# BlackIce Sonora 10.0.1 — Hybrid Protected Edition

Maintenance release of the 10.0 series. The PHP worker now delegates complete local track probing, cover extraction, atomic cover storage and artwork fingerprint generation to the Go guard in a single invocation. Existing track IDs, scan version and artwork signatures remain compatible; unchanged tracks are not re-probed. The PHP worker retains orchestration, incremental commits, mount checks, cancellation, and online jobs. The Go gateway passes signed-package integration tests on file and SQLite backends, but remains opt-in/experimental; Apache/PHP remains the production entry point. Native MariaDB creation/reset from 10.0.0 is retained. Live MariaDB and installed Apache/systemd/Edge are not tested here.

## Upgrade (standalone DEB, Linux amd64)
Back up the library, encryption key, configuration, and music. Independently confirm the release public key fingerprint. Run `bash install-protected.sh /etc/sonora/BlackIce-Sonora.license` as root, then `blackice-sonora-security verify`. The public distribution was rebuilt locally by Malte Speck with new release and license signing keys. Previously issued licenses must be reissued. Confirm the upgrade procedure before replacing an existing installation. PHP is minified but not encrypted; no private keys or Go source are included in the public distribution. Store the PRIVATE-Owner archive securely; it contains private signing keys. This is not a production-final certification.

## Public DEB build verification

- ZIP SHA-256: `d3afbcde3cd1a0833e64beae301b692bd11d8210feccfa0f04291c6b8ca0c175`
- Release public key fingerprint (SHA-256 of DER): `75ffeedc1946077266e850d4b98af6a9dd3a009c87fb57b51feb33ac00696900`
- Owner-reported local build: DEB built; package signature, license rejection, trust anchors, tamper detection and native guard/state/PHP bridge under www-data passed. ZIP checksum verification passed.
- The current ZIP itself was not independently inspected after the local rebuild. Live deployment validation remains pending.

## Universal Docker Edition (AMD64 and ARM64)

Public GHCR multiarch tag: `ghcr.io/jeromex/blackice-sonora:10.0.1-docker`. The Docker distribution uses its own signing keys and an integrated shared offline license for private, non-commercial use. The DEB checksum and signing-key fingerprint above apply only to the standalone DEB distribution. No individual Docker license request is required. The publisher reported successful builds and manifest creation for both architectures. ARM64: Public Online installation, signature/license verification, SQLite setup, web login and library scan of four MP3/FLAC files in two albums succeeded (0 scan errors after restoring the music mount). The publisher subsequently confirmed successful ARM64 playback, AMD64 functional testing and MariaDB testing in the Docker edition. Detailed logs for these additional tests were not supplied. See the [bilingual Docker installation guide](DOCKER.md).

Published Docker Online installer: [BLACKICE-SONORA-Docker-10.0.1-Online.zip](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.1/BLACKICE-SONORA-Docker-10.0.1-Online.zip)

SHA-256 (GitHub release asset digest): `5f400d5e71495f1f50ea3742391f63ea11202659e9de953937a2fa108a70ca46`.

Docker Hub mirror: [meerheimatliebe/blackice-sonora](https://hub.docker.com/r/meerheimatliebe/blackice-sonora), tags `10.0.1` and `latest`. The publisher's registry output confirms AMD64 and ARM64 manifests. The Online installer continues to use GHCR.
