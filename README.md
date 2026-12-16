# BlackIce Sonora | 10.0.1

**Hybrid Protected Edition**

**English** · [Deutsch](README.de.md)

![Version](https://img.shields.io/badge/version-10.0.1-0891b2) ![Platform](https://img.shields.io/badge/platform-Linux%20amd64-334155) ![License](https://img.shields.io/badge/license-proprietary-64748b)

## Your music. Your server.

BlackIce Sonora is a self-hosted music server for personal music collections. It combines a responsive web interface, a local music archive, an integrated audio player and a Subsonic-compatible API. Music files and library data stay on your own server; local playback does not require a cloud account.

![Overview](docs/screenshots/en-home.png)

## Features

| Area | Description |
| --- | --- |
| Music library | Albums, artists, tracks, search, filters and favorites |
| Album views | Grid, list, folders, Orbit and cover flow |
| Web player | Playback queue, playlists, shuffle, repeat, volume and seeking |
| Streaming | Subsonic-compatible API for compatible clients; MP3 and FLAC covered by integration tests |
| Scanner | Incremental indexing, live progress, cancellation and resumption; native Go metadata and artwork processing |
| Administration | User management, music import, sources, artwork and metadata editing |
| Database | SQLite or MariaDB; encrypted library data |
| Interface | German and English, responsive layouts and multiple color themes |

## Screenshots

### Albums
![Album library](docs/screenshots/en-albums.png)

### Album and track list
![Track list](docs/screenshots/en-album.png)

*Screenshots of the actual 10.0.1 frontend captured in Chromium with fictional music data and sample artwork; not a live server deployment.*

## Installation

**Requirements:** Debian/Ubuntu, Linux AMD64 (x86-64), root access, systemd, APT package access, a valid server-bound license and available HTTPS port 8443. Apache, PHP, MariaDB and FFmpeg are package dependencies; a separate Go installation is not required.

1. Download `BlackIce-Sonora-10.0.1-Protected-Distribution.zip` from [Releases](../../releases) and transfer it to your server.
2. Check and extract the ZIP file:

```bash
sudo -i
apt update
apt install -y unzip php-cli openssl
cd /root
printf '%s  %s\n' '370d69535704361286d199b20f216fd3b464e1784e4129657e239fb4f44f4810' 'BlackIce-Sonora-10.0.1-Protected-Distribution.zip' | sha256sum -c -
unzip BlackIce-Sonora-10.0.1-Protected-Distribution.zip
cd BlackIce-Sonora-10.0.1
```

3. Obtain the server fingerprint and request a license from the publisher. Do not post the fingerprint publicly.

```bash
bash fingerprint.sh
```

4. Confirm the release public key through an independent trusted source before installation.

```bash
openssl pkey -pubin -in release-public.pem -outform DER | sha256sum
```

Expected SHA-256 fingerprint:

`603c6ef3aed2e3bf228821b4d3be2f617ff71ff70d9a53aa4830f26ce89b3d5a`

5. Place the license file at `/root/BlackIce-Sonora.license` and start installation.

```bash
bash install-protected.sh /root/BlackIce-Sonora.license
blackice-sonora-security verify
```

6. Open the one-time setup link printed in the terminal. Select SQLite or MariaDB, create an administrator account and configure the library. Keep the link confidential.

`https://SERVER-IP:8443/`

Default music directory: `/srv/sonora/music`. Additional sources can be configured in Administration. The default Apache configuration restricts access to local and private networks. Import the public CA certificate `/etc/sonora/BlackIce-Sonora-CA.crt` on clients only after verifying its authenticity; do not permanently bypass certificate warnings.

## Updates and troubleshooting

Before updating, back up the library, database (including a separate dump for MariaDB), `/etc/sonora`, encryption keys and music files. Install the new signed package using your existing license. A reset is not intended for routine updates.

```bash
systemctl status apache2 blackice-sonora-worker.timer blackice-sonora-worker.path
journalctl -u blackice-sonora-worker.service -n 50 --no-pager
blackice-sonora-security verify
```

## Architecture and security

The production architecture combines Apache/PHP with compiled Go core components. Digital package signatures, server-bound licensing, integrity verification, HTTPS and encrypted library data provide protection. The music files themselves are not encrypted by these measures. PHP and browser code are minified, not encrypted; compiled programs are not inherently immune to reverse engineering.

## Release status

10.0.1 is a hybrid maintenance release, not a fully production-certified version. Package, license, integrity, SQLite, scanner and gateway integration tests are documented. Live MariaDB, installed Apache/systemd and Microsoft Edge have not been fully validated. The Go gateway is experimental and disabled by default. See the [test report](docs/TEST-RESULTS-PROTECTED.txt) and [release notes](docs/DISTRIBUTION.md).

## Support and licensing

Report issues through [GitHub Issues](../../issues). Include the version, operating system and sanitized error messages; never publish license files, keys, setup links or credentials.

**Proprietary software – all rights reserved.** This repository provides documentation and distribution, not the development source code. See the [copyright notice](COPYRIGHT-PROPRIETARY.txt). Third-party components retain their respective licenses.
