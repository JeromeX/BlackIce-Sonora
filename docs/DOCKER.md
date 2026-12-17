# BlackIce Sonora 10.0.1 — Universal Docker Edition

[Deutsch](#deutsch) · [English](#english) · [GitHub Container Registry](https://github.com/users/JeromeX/packages/container/package/blackice-sonora) · [Release v10.0.1](https://github.com/JeromeX/BlackIce-Sonora/releases/tag/v10.0.1)

| | |
| --- | --- |
| Registry | `ghcr.io/jeromex/blackice-sonora:10.0.1-docker` |
| Platforms | `linux/amd64`, `linux/arm64` |
| Container | `BLACKICE-SONORA` |
| HTTPS | TCP 8443 |
| License | Integrated shared offline license; private, non-commercial use only |

## Deutsch

### Voraussetzungen

Linux AMD64 oder ARM64, laufende Docker Engine, Docker Compose v2 mit `--wait-timeout`, Bash, unzip. Für die automatische Installation fehlender Systempakete unterstützt das Skript Ubuntu 24.04 und Debian 12; Root-Rechte und Bestätigung sind erforderlich. Keine Entwicklungswerkzeuge, QEMU, Buildx oder individuelle Lizenzanfrage nötig. Für die Standardinstallation SQLite verwenden.

### Download und Installation

Zwei Distributionswege sind vorgesehen. Die ZIP-Dateien werden separat vom Entwickler als Release-Assets bereitgestellt:

- `BLACKICE-SONORA-Docker-10.0.1-Final.zip`: kleiner Installer für das öffentliche GHCR-Multiarch-Image; Internet erforderlich.
- `BLACKICE-SONORA-Docker-10.0.1-Universal.zip`: enthält beide fertigen Image-Archive und den Installer; kein GHCR-Download für Sonora nötig.

Nach dem Hochladen die gewünschte ZIP und ihre SHA256-Datei unter [Releases](https://github.com/JeromeX/BlackIce-Sonora/releases/tag/v10.0.1) herunterladen. Im Download-Verzeichnis eine der beiden Varianten ausführen:

**GHCR:**

    sha256sum -c BLACKICE-SONORA-Docker-10.0.1-Final.zip.sha256
    unzip BLACKICE-SONORA-Docker-10.0.1-Final.zip
    cd BLACKICE-SONORA-Docker
    sudo bash install.sh

**Universal (alternativ):**

    sha256sum -c BLACKICE-SONORA-Docker-10.0.1-Universal.zip.sha256
    unzip BLACKICE-SONORA-Docker-10.0.1-Universal.zip
    cd BLACKICE-SONORA-Docker
    sudo bash install.sh

Die IP-Abfrage mit Enter für `127.0.0.1` bestätigen oder die tatsächliche private LAN-IPv4 des eigenen Docker-Hosts eingeben. Port 8443 muss frei sein. Das Image bleibt IP-unabhängig. Keine öffentliche Portfreigabe erforderlich. Bei lokalem Zugriff von einem anderen Rechner ggf. einen SSH-Tunnel verwenden.

Das Skript wählt AMD64/ARM64 automatisch aus, startet den Container, prüft die integrierte Lizenz und Integrität und gibt den einmaligen HTTPS-Einrichtungslink aus. Link vertraulich halten, SQLite und ein Administratorkonto einrichten, Musikdateien im Verzeichnis `music/` bereitstellen (für UID 33 lesbar) und den Scan in der Weboberfläche starten.

### Verwaltung (im Installationsverzeichnis)

    sudo bash install.sh status
    sudo bash install.sh setup
    sudo bash install.sh ca

Die CA nur auf vertrauenswürdigen Geräten nach Prüfung importieren. Bei Fehlern:

    sudo docker compose ps
    sudo docker compose logs --tail 100 sonora

Stoppen: `sudo bash install.sh stop`. Vor Updates Konfigurations- und Datenvolumes, Musikdateien, `.env` und `.private` sichern. Eine neue ZIP desselben Typs verwenden und `sudo bash install.sh update` ausführen; keine Volumes löschen. MariaDB ist optional und benötigt ein zusätzliches Image und einen separaten Funktionstest.

### Registry direkt prüfen

    docker manifest inspect ghcr.io/jeromex/blackice-sonora:10.0.1-docker
    docker pull ghcr.io/jeromex/blackice-sonora:10.0.1-docker

Der Pull allein richtet keine persistente Installation ein. Dafür den Installer verwenden.

## English

### Requirements

Linux AMD64 or ARM64, running Docker Engine, Docker Compose v2 supporting `--wait-timeout`, Bash and unzip. The installer supports prompted APT dependency installation on Ubuntu 24.04 and Debian 12 as root. No development tools, QEMU, Buildx or individual license request required. SQLite is recommended for the initial setup.

### Download and installation

Two distribution methods are planned as separate release assets:

- `BLACKICE-SONORA-Docker-10.0.1-Final.zip`: small installer for the public GHCR multiarch image; internet required.
- `BLACKICE-SONORA-Docker-10.0.1-Universal.zip`: includes both prebuilt image archives and the installer; no Sonora registry download required.

Once the publisher attaches the files, download the chosen ZIP and matching SHA256 file from [Releases](https://github.com/JeromeX/BlackIce-Sonora/releases/tag/v10.0.1). Run one of the following from the download directory:

**GHCR:**

    sha256sum -c BLACKICE-SONORA-Docker-10.0.1-Final.zip.sha256
    unzip BLACKICE-SONORA-Docker-10.0.1-Final.zip
    cd BLACKICE-SONORA-Docker
    sudo bash install.sh

**Universal (alternative):**

    sha256sum -c BLACKICE-SONORA-Docker-10.0.1-Universal.zip.sha256
    unzip BLACKICE-SONORA-Docker-10.0.1-Universal.zip
    cd BLACKICE-SONORA-Docker
    sudo bash install.sh

At the IP prompt, press Enter for local-only `127.0.0.1`, or enter the Docker host's actual private LAN IPv4. TCP 8443 must be available. The image is independent of the IP. No public port forwarding is required. Use an SSH tunnel when accessing a localhost-only installation remotely.

The installer selects AMD64 or ARM64, starts the container, verifies the embedded license and integrity, and prints the private one-time HTTPS setup link. Keep it confidential, select SQLite, create an administrator, place readable music files in `music/` (UID 33), then scan via the web interface.

### Administration (installation directory)

    sudo bash install.sh status
    sudo bash install.sh setup
    sudo bash install.sh ca

Verify the CA before trusting it on your client. For troubleshooting:

    sudo docker compose ps
    sudo docker compose logs --tail 100 sonora

Stop with `sudo bash install.sh stop`. Back up configuration/data volumes, music, `.env` and `.private` before updating. Use the same distribution type and run `sudo bash install.sh update`. Do not delete volumes. Optional MariaDB requires an additional image and separate functional validation.

### Registry verification

    docker manifest inspect ghcr.io/jeromex/blackice-sonora:10.0.1-docker
    docker pull ghcr.io/jeromex/blackice-sonora:10.0.1-docker

Pulling alone does not configure persistent storage or initial setup; use the installer.

## Release status / Freigabestatus

The publisher reported successful image builds and a multiarch manifest for AMD64 and ARM64. The GHCR package is public. The earlier ARM64 universal preview passed license, integrity and HTTPS smoke checks. Full end-to-end testing of the final published images (setup, scan, playback, optional MariaDB) is not documented as complete.

Der Entwickler meldete erfolgreiche Builds und ein Multiarch-Manifest für AMD64 und ARM64. Das GHCR-Paket ist öffentlich. Ein früherer ARM64-Universal-Build bestand Lizenz-, Integritäts- und HTTPS-Smoke-Tests. Abschließende Funktionstests der finalen veröffentlichten Images (Setup, Scan, Wiedergabe, optionale MariaDB) sind noch nicht vollständig dokumentiert.

The integrated Docker license is shared across installations; individual server binding and per-user technical enforcement do not apply to the Docker edition. Private non-commercial use only. The standalone DEB edition still requires its own server-bound license. See [license terms](../COPYRIGHT-PROPRIETARY.txt).
