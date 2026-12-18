<div align="center">

<img src="docs/brand.webp" alt="BlackIce Sonora Logo" width="210" />

# BlackIce Sonora

### Your music. Your server. Your control.

**10.0.3 · Security Update · Hybrid Protected Edition · Closed Source**

**Private use only · Individual DEB license · Universal Docker license**

Developed by **Malte Speck**

![Go](https://img.shields.io/badge/Go-1.27.5-00ADD8?logo=go&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-Hybrid-777BB4?logo=php&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-amd64%20%2F%20arm64-FCC624?logo=linux&logoColor=black)
[![Docker](https://img.shields.io/badge/Docker-AMD64%20%2F%20ARM64-2496ED?logo=docker&logoColor=white)](https://github.com/users/JeromeX/packages/container/package/blackice-sonora)
[![Docker Hub pulls](https://img.shields.io/docker/pulls/meerheimatliebe/blackice-sonora?logo=docker&label=Docker%20Hub%20pulls)](https://hub.docker.com/r/meerheimatliebe/blackice-sonora)
![SQLite](https://img.shields.io/badge/SQLite-supported-003B57?logo=sqlite)
![MariaDB](https://img.shields.io/badge/MariaDB-supported-003545?logo=mariadb)
![License](https://img.shields.io/badge/License-Closed%20Source-263244)
![Version](https://img.shields.io/badge/Version-10.0.3-0891b2)

**English** · [Deutsch](README.de.md)

[Features](#features) · [Technology](#technology-and-architecture) · [Requirements](#system-requirements) · [Installation](#installation) · [Docker](docs/DOCKER.md#english)

</div>

## Your music. Your server.

BlackIce Sonora is a self-hosted music server for personal music collections. It combines a responsive web interface, a local music archive, an integrated audio player and a Subsonic-compatible API. Music files and library data stay on your own server; local playback does not require a cloud account.

![Overview](screenshots/2026-12-16%2022_51_05-BlackIce%20Sonora%20und%204%20weitere%20Seiten%20-%20Pers%C3%B6nlich%20%E2%80%93%20Microsoft%E2%80%8B%20Edge.png)

## Universal Docker Edition

**Now available on Docker Hub and GitHub Container Registry: Linux AMD64 and ARM64.**

- One multiarch image, automatic architecture selection.
- Integrated universal license for private, non-commercial use; no license request.
- Prebuilt images, no local build.
- Persistent storage, HTTPS and a one-time setup link via the installer.

    docker pull meerheimatliebe/blackice-sonora:10.0.3

Alternatively via GHCR:

    docker pull ghcr.io/jeromex/blackice-sonora:10.0.3-docker

**[Docker installation guide](docs/DOCKER.md#english)** · [Docker Hub](https://hub.docker.com/r/meerheimatliebe/blackice-sonora) · [GHCR package](https://github.com/users/JeromeX/packages/container/package/blackice-sonora) · [Release downloads](https://github.com/JeromeX/BlackIce-Sonora/releases/tag/v10.0.3)

**[Download the Docker Online installer (BLACKICE-SONORA-Docker-10.0.3-Online.zip)](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-Docker-10.0.3-Online.zip)** · [SHA-256 file](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-Docker-10.0.3-Online.zip.sha256)

Pulling alone does not configure a container. Extract the Online ZIP and run `sudo bash install.sh` from the extracted `BLACKICE-SONORA-Docker` directory (GHCR by default). For Docker Hub, use `sudo SONORA_REGISTRY=dockerhub bash install.sh` instead. Internet access is required.

## Features

| | Area | Capabilities |
| :--: | :-- | :-- |
| 🎵 | Music library | Albums, artists, tracks, search, filters, favorites |
| 💿 | Album views | Grid, list, folder hierarchy, Orbit, cover flow |
| 🎧 | Web player | Queue, playlists, shuffle, repeat, volume, seeking |
| 📱 | Streaming | Subsonic-compatible API; MP3 and FLAC integration-tested |
| 🔎 | Native scanner | Incremental indexing, live counters, cancellation, resumption |
| 🏷️ | Metadata | FFprobe analysis, manual library metadata editing |
| 🖼️ | Artwork | Native extraction, artwork fingerprints, uploads and manual overrides |
| 📁 | Music sources | Multiple sources, import, relative folder navigation |
| 👥 | Administration | User management, roles, setup, database reset |
| 🗄️ | Storage | SQLite or MariaDB, encrypted library records |
| 🎨 | Interface | German/English, responsive design, themes, saved preferences |
| 🔐 | Protection | Offline licensing, digital signatures, integrity verification, HTTPS |

## Video demonstration

[![BlackIce Sonora – Video demonstration](https://img.youtube.com/vi/w-nq0OkvJHQ/hqdefault.jpg)](https://www.youtube.com/watch?v=w-nq0OkvJHQ)

**[Watch the product demo on YouTube](https://www.youtube.com/watch?v=w-nq0OkvJHQ)** · English subtitles available.

## Screenshots

### Overview
![Overview](screenshots/2026-12-16%2022_51_05-BlackIce%20Sonora%20und%204%20weitere%20Seiten%20-%20Pers%C3%B6nlich%20%E2%80%93%20Microsoft%E2%80%8B%20Edge.png)

### Albums
![Albums](screenshots/2026-12-16%2022_51_16-BlackIce%20Sonora%20und%204%20weitere%20Seiten%20-%20Pers%C3%B6nlich%20%E2%80%93%20Microsoft%E2%80%8B%20Edge.png)

### Tracks
![Tracks](screenshots/2026-12-16%2022_51_28-BlackIce%20Sonora%20und%204%20weitere%20Seiten%20-%20Pers%C3%B6nlich%20%E2%80%93%20Microsoft%E2%80%8B%20Edge.png)

### Administration
![Administration](screenshots/2026-12-16%2022_51_39-BlackIce%20Sonora%20und%204%20weitere%20Seiten%20-%20Pers%C3%B6nlich%20%E2%80%93%20Microsoft%E2%80%8B%20Edge.png)

### Now playing
![Now playing](screenshots/2026-12-16%2022_52_03-BlackIce%20Sonora%20und%204%20weitere%20Seiten%20-%20Pers%C3%B6nlich%20%E2%80%93%20Microsoft%E2%80%8B%20Edge.png)

## Technology and architecture

**Go is the native core; PHP remains the active web and compatibility layer.** The DEB distribution includes three compiled, stripped Linux amd64 executables built with Go 1.27.5. The Docker edition provides native executables for AMD64 and ARM64.

| Technology | Purpose |
| --- | --- |
| **Go 1.27.5** | Native licensing/integrity, media validation, metadata, artwork, database access, authentication and sessions |
| **Apache 2 / PHP** | Active HTTPS entry point, APIs, setup, worker orchestration and online jobs |
| **HTML / CSS / JavaScript** | Browser player, responsive interface and visualizations |
| **SQLite / MariaDB** | Library storage, native access and reset |
| **libsodium / libcrypt / OpenSSL** | Authenticated encryption, password verification and cryptographic infrastructure |
| **FFmpeg / FFprobe / Chromaprint** | Media analysis, artwork processing and audio fingerprinting tools |
| **systemd** | Background worker, timers and integrity checks |

```mermaid
flowchart TD
    A["Web browser · HTML/CSS/JS"] --> B["Apache · HTTPS :8443"]
    S["Subsonic clients"] --> B
    B --> C["PHP · Web API and orchestration"]
    W["systemd · Worker"] --> C
    C --> G["Go · Native Guard"]
    C --> D["Go · Native State"]
    G --> F["FFmpeg / FFprobe · Media"]
    D --> E["libsodium · Encryption"]
    E --> Q["SQLite"]
    E --> M["MariaDB"]
    P["Go HTTP Gateway · experimental"] -. optional .-> D
```

The native Go gateway is disabled by default. Apache/PHP remains the active entry point. Go does not need to be installed on the target server.

## System requirements

The following table applies to the standalone DEB installation. Docker requirements: [Docker guide](docs/DOCKER.md#requirements).

| Component | Requirement |
| --- | --- |
| Operating system | Debian/Ubuntu with APT and systemd; exact release matrix not yet validated |
| Architecture | DEB: x86-64 / amd64; Docker: amd64 and arm64 |
| RAM | Recommended: 2 GB for initial testing, 4 GB+ for larger libraries (not benchmarked) |
| Storage | Space for music, database, artwork and backups; SSD recommended |
| Access | Root/sudo, PHP CLI with OpenSSL and proc_open, www-data group |
| Network | Available TCP port 8443, access to APT repositories |
| Database | SQLite or MariaDB; MariaDB server is a package dependency |
| Browser | HTML5 audio; Chromium tested, Edge validation pending |
| License | Valid server-bound license issued by Malte Speck |

Package dependencies include Apache, PHP, MariaDB, SQLite libraries, libsodium, libcrypt, FFmpeg, Chromaprint, OpenSSL, util-linux, systemd, Python 3 and curl.

## Installation

### Docker (AMD64 / ARM64)

[Docker installation guide](docs/DOCKER.md#english) — embedded universal license, no separate license request.

### DEB (AMD64)

> **Release notice:** 10.0.3 updates build dependencies and retains the production signing keys of the published 10.0.1 DEB release. Valid server-bound 10.0.1 licenses remain valid on the same server. The local build reported successful signature, license, tamper-resistance and www-data tests. Always back up before updating.

1. [Download the DEB distribution](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BlackIce-Sonora-10.0.3-Protected-Distribution.zip) · [SHA-256 file](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BlackIce-Sonora-10.0.3-Protected-Distribution.zip.sha256). Transfer both files to your server.
2. Check and extract the ZIP file:

```bash
sudo -i
apt update
apt install -y unzip php-cli openssl
cd /root
printf '%s  %s\n' '990a58bab4a97413f6a99cb629ce027e956deab791c073fa248c84f035be5da7' 'BlackIce-Sonora-10.0.3-Protected-Distribution.zip' | sha256sum -c -
unzip BlackIce-Sonora-10.0.3-Protected-Distribution.zip
cd BlackIce-Sonora-10.0.3
```

3. For a new installation without a valid DEB license, obtain the server fingerprint and request a license from Malte Speck by emailing [support@meerheimatliebe.de](mailto:support@meerheimatliebe.de?subject=BlackIce%20Sonora%20License%20Request). Share the fingerprint privately only.

```bash
bash fingerprint.sh
```

4. Confirm the release public key through an independent trusted source before installation.

```bash
openssl pkey -pubin -in release-public.pem -outform DER | sha256sum
```

Expected SHA-256 fingerprint:

`75ffeedc1946077266e850d4b98af6a9dd3a009c87fb57b51feb33ac00696900`

5. Place the license file at `/root/BlackIce-Sonora.license` and start installation.

```bash
bash install-protected.sh /root/BlackIce-Sonora.license
blackice-sonora-security verify
```

6. Open the one-time setup link printed in the terminal. Select SQLite or MariaDB, create an administrator account and configure the library. Keep the link confidential.

`https://SERVER-IP:8443/`

Default music directory: `/srv/sonora/music`. Additional sources can be configured in Administration. The default Apache configuration restricts access to local and private networks. Import the public CA certificate `/etc/sonora/BlackIce-Sonora-CA.crt` on clients only after verifying its authenticity; do not permanently bypass certificate warnings.

## Updates and troubleshooting

For Docker, see the [Docker guide](docs/DOCKER.md#administration-installation-directory). The following commands apply to DEB.

Before updating, back up the library, database (including a separate dump for MariaDB), `/etc/sonora`, encryption keys and music files. Valid DEB licenses for the published 10.0.1 release remain valid on the same server. Confirm the upgrade procedure before replacing a production installation. A reset is not intended for routine updates.

```bash
systemctl status apache2 blackice-sonora-worker.timer blackice-sonora-worker.path
journalctl -u blackice-sonora-worker.service -n 50 --no-pager
blackice-sonora-security verify
```

## Closed source and security

The production architecture combines Apache/PHP with compiled Go core components. Digital package signatures, license verification (server-bound for DEB, shared for Docker), integrity verification, HTTPS and encrypted library data provide protection. The music files themselves are not encrypted by these measures. PHP and browser code are minified, not encrypted; compiled programs are not inherently immune to reverse engineering.

## Release status

10.0.3: AMD64 and ARM64 Docker builds and automated release checks passed. Docker Scout reported 139 unique CVE IDs per architecture versus 188 for 10.0.2, with no newly reported IDs; open findings remain. The signed AMD64 DEB is a separate distribution and these Docker scan results do not apply to a DEB host. Back up before upgrades; full production compatibility is not certified.

## Support and licensing

> **License terms: Private, non-commercial use only.** DEB: one server-bound license per user, no license sharing. Docker: integrated public universal license, no individual license request or technical server binding. No commercial use; mandatory statutory rights remain unaffected.

**DEB only:** **[License request template](LICENSE-REQUEST.md#english)** · [Request a license by email](mailto:support@meerheimatliebe.de?subject=BlackIce%20Sonora%20-%20License%20Request)

Report issues through [GitHub Issues](../../issues). Include the version, operating system and sanitized error messages; never publish license files, keys, setup links or credentials.

**Proprietary software – all rights reserved.** This repository provides documentation and distribution, not the development source code. See the [copyright notice](COPYRIGHT-PROPRIETARY.txt). Third-party components retain their respective licenses.

---

<div align="center">

**BlackIce Sonora · © 2026 Malte Speck · All rights reserved**

**Closed Source · Proprietary Software**

</div>


## Current downloads

- [BLACKICE-SONORA-Docker-10.0.3-Online.zip](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-Docker-10.0.3-Online.zip) · [SHA256](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-Docker-10.0.3-Online.zip.sha256)
- [BLACKICE-SONORA-Docker-10.0.3-Offline.zip](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-Docker-10.0.3-Offline.zip) · [SHA256](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-Docker-10.0.3-Offline.zip.sha256)
- [BlackIce-Sonora-10.0.3-Protected-Distribution.zip](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BlackIce-Sonora-10.0.3-Protected-Distribution.zip) · [SHA256](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BlackIce-Sonora-10.0.3-Protected-Distribution.zip.sha256)
- [BLACKICE-SONORA-10.0.3-Security-Sources.zip](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-10.0.3-Security-Sources.zip) · [SHA256](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-10.0.3-Security-Sources.zip.sha256)
