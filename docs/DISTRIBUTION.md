# BlackIce Sonora 10.0.2 — Security Update

10.0.2 is a maintenance release with updated build dependencies (Go 1.27.5 build toolchain and refreshed container packages). The hybrid Go/PHP architecture remains unchanged. Apache/PHP remains the production entry point; the Go gateway is experimental and disabled by default.

## Public release

[Release v10.0.2](https://github.com/JeromeX/BlackIce-Sonora/releases/tag/v10.0.2) contains the signed AMD64 DEB distribution and the AMD64/ARM64 Docker Online installer with separate SHA-256 files.

| Edition | Platforms | Download |
| --- | --- | --- |
| Protected DEB | Linux AMD64 | [ZIP](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.2/BlackIce-Sonora-10.0.2-Protected-Distribution.zip) · [SHA-256](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.2/BlackIce-Sonora-10.0.2-Protected-Distribution.zip.sha256) |
| Docker Online | Linux AMD64 / ARM64 | [ZIP](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.2/BLACKICE-SONORA-Docker-10.0.2-Online.zip) · [SHA-256](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.2/BLACKICE-SONORA-Docker-10.0.2-Online.zip.sha256) |

## Upgrade (standalone DEB, Linux AMD64)

Back up the library, encryption key, configuration, database and music. Independently confirm the release public key fingerprint. The published 10.0.1 production release and license signing keys were restored and reused; valid server-bound 10.0.1 licenses remain valid on the same server. Confirm the upgrade procedure before replacing an existing production installation. Run `bash install-protected.sh /etc/sonora/BlackIce-Sonora.license` as root, then `blackice-sonora-security verify`. PHP is minified, not encrypted. The public distribution contains no private keys or Go source. Keep private keys securely backed up and never publish them.

## Public DEB build verification

- ZIP SHA-256 (GitHub release asset digest): `79e68a4f02afdb2628fae6aa4755c12effa7970c1d860c6dfb076bb4aa380007`
- Release public key fingerprint (SHA-256 of DER): `75ffeedc1946077266e850d4b98af6a9dd3a009c87fb57b51feb33ac00696900`
- Owner-reported tests passed: build, package signature, license rejection, embedded trust anchors, tamper detection and native guard/state/PHP bridge under www-data. ZIP checksum verification passed.

## Universal Docker Edition (AMD64 and ARM64)

- GHCR: `ghcr.io/jeromex/blackice-sonora:10.0.2-docker`
- Docker Hub: [meerheimatliebe/blackice-sonora](https://hub.docker.com/r/meerheimatliebe/blackice-sonora), tags `10.0.2` and `latest`.
- Multiarch manifest digest: `sha256:6f801c965430ed3569f42efca21fb6561839a69ad2e878523806c4a414158376`.
- Online installer SHA-256 (GitHub release asset digest): `de72de93a096456671c4802e7616ff3f102860dc3e4c4ebebbee2715aedf4d8d`.
- Default GHCR installation: `sudo bash install.sh`. Alternative Docker Hub installation: `sudo SONORA_REGISTRY=dockerhub bash install.sh`.
- Docker uses separate signing keys and an integrated shared offline license for private non-commercial use; no individual license request. See the [bilingual Docker guide](DOCKER.md) for installation and updates. Offline ZIP is not released.

## Verification status

10.0.2 signed builds and protection tests for both Docker platforms, AMD64 DEB protection tests, public registry pulls and upload checksums were successful according to publisher logs. Full playback, MariaDB and upgrade regression tests for 10.0.2 are not yet documented. Earlier 10.0.1 functional test results are recorded separately in the [test report](TEST-RESULTS-PROTECTED.txt). This is not a production-final certification.

See also [10.0.2 release notes](RELEASE-v10.0.2.md) and [10.0.1 historical notes](RELEASE-v10.0.1.md).
