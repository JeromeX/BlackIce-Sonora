# BlackIce Sonora 10.0.2 — Universal Docker Edition

[Deutsch](#deutsch) · [English](#english) · [Docker Hub](https://hub.docker.com/r/meerheimatliebe/blackice-sonora) · [GitHub Container Registry](https://github.com/users/JeromeX/packages/container/package/blackice-sonora) · [Release v10.0.2](https://github.com/JeromeX/BlackIce-Sonora/releases/tag/v10.0.2)

| | |
| --- | --- |
| GHCR | `ghcr.io/jeromex/blackice-sonora:10.0.2-docker` |
| Docker Hub | `meerheimatliebe/blackice-sonora:10.0.2` / `latest` |
| Platforms | `linux/amd64`, `linux/arm64` |
| Container | `BLACKICE-SONORA` |
| HTTPS | TCP 8443 |
| License | Integrated shared offline license; private, non-commercial use only |

## Deutsch

### Voraussetzungen

Linux AMD64 oder ARM64, laufende Docker Engine, Docker Compose v2 mit `--wait-timeout`, Bash, unzip. Für die automatische Installation fehlender Systempakete unterstützt das Skript Ubuntu 24.04 und Debian 12; Root-Rechte und Bestätigung sind erforderlich. Keine Entwicklungswerkzeuge, QEMU, Buildx oder individuelle Lizenzanfrage nötig. Für die Standardinstallation SQLite verwenden.

### Download und Installation

Den veröffentlichten [Online-Installer](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.2/BLACKICE-SONORA-Docker-10.0.2-Online.zip) und die [SHA256-Datei](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.2/BLACKICE-SONORA-Docker-10.0.2-Online.zip.sha256) herunterladen. Internetzugang ist erforderlich. Im Download-Verzeichnis ausführen:

    printf '%s  %s\n' 'de72de93a096456671c4802e7616ff3f102860dc3e4c4ebebbee2715aedf4d8d' 'BLACKICE-SONORA-Docker-10.0.2-Online.zip' | sha256sum -c -
    unzip BLACKICE-SONORA-Docker-10.0.2-Online.zip
    cd BLACKICE-SONORA-Docker
    sudo bash install.sh

Die IP-Abfrage mit Enter für `127.0.0.1` bestätigen oder die tatsächliche private LAN-IPv4 des eigenen Docker-Hosts eingeben. Port 8443 muss frei sein. Das Image bleibt IP-unabhängig. Keine öffentliche Portfreigabe erforderlich. Bei lokalem Zugriff von einem anderen Rechner ggf. einen SSH-Tunnel verwenden.

Das Skript wählt AMD64/ARM64 automatisch aus, startet den Container, prüft die integrierte Lizenz und Integrität und gibt den einmaligen HTTPS-Einrichtungslink aus. Link vertraulich halten, SQLite und ein Administratorkonto einrichten, Musikdateien im Verzeichnis `music/` bereitstellen (für UID 33 lesbar) und den Scan in der Weboberfläche starten.

### Musikdateien und Fehlerbehebung

Das Host-Verzeichnis `music/` im entpackten Installationsverzeichnis ist als schreibgeschützter Bind-Mount unter `/srv/sonora/music` im Container eingebunden. Musik auf dem Host in `music/` kopieren, in Sonora exakt `/srv/sonora/music` als Musikquelle speichern. Dateien und Unterordner müssen für UID 33 lesbar bzw. durchsuchbar sein.

Wenn die Dateien auf dem Host vorhanden sind, aber im Container fehlen oder der Scan `Native library operation failed` meldet, im Installationsverzeichnis prüfen:

    find music -type f
    sudo docker inspect BLACKICE-SONORA --format '{{json .Mounts}}'
    sudo docker exec -u www-data BLACKICE-SONORA find /srv/sonora/music -type f

Ist der Bind-Mount korrekt konfiguriert, aber leer, den Container ohne Löschen der Volumes neu erstellen:

    sudo docker compose up -d --force-recreate --no-build
    sudo docker exec -u www-data BLACKICE-SONORA find /srv/sonora/music -type f

Danach den Bibliotheksscan erneut starten. Beim ARM64-Test von 10.0.1 war die Wiederherstellung nach erneutem Installer-Aufruf und Container-Neuerstellung erfolgreich; die ursprüngliche Ursache wurde nicht abschließend isoliert. Keine Datenvolumes löschen. Eine fehlende `.env` allein ist kein Nachweis eines Mount-Fehlers.

### Verwaltung (im Installationsverzeichnis)

    sudo bash install.sh status
    sudo bash install.sh setup
    sudo bash install.sh ca

Die CA nur auf vertrauenswürdigen Geräten nach Prüfung importieren. Bei Fehlern:

    sudo docker compose ps
    sudo docker compose logs --tail 100 sonora

Stoppen: `sudo bash install.sh stop`. Vor Updates Konfigurations- und Datenvolumes, Musikdateien, `.env` und `.private` sichern. Für das Online-Update von 10.0.1 die geprüfte 10.0.2-Online-ZIP separat entpacken und **nur die neue `install.sh`** in das bisherige Installationsverzeichnis kopieren. Dort `sudo bash install.sh update` ausführen. Der Installer verwendet die bisherige Registry, sichert `.env` vor dem Tagwechsel und behält die übrigen Einstellungen. `compose.yaml`, `.env`, `.private`, Musikverzeichnis und Datenvolumes nicht löschen. Für Offline-Installationen ist dieses Online-Update nicht geeignet. MariaDB ist optional; erfolgreiche MariaDB-Tests für 10.0.1 wurden gemeldet.

### Docker Hub

[Öffentliches Docker-Hub-Repository](https://hub.docker.com/r/meerheimatliebe/blackice-sonora). Beide Architekturen werden automatisch ausgewählt. Für reproduzierbare Installationen den Versionstag verwenden; `latest` kann sich ändern.

    docker pull meerheimatliebe/blackice-sonora:10.0.2
    docker pull meerheimatliebe/blackice-sonora:latest

Der Online-Installer verwendet standardmäßig GHCR. Für eine Neuinstallation über Docker Hub im entpackten Verzeichnis alternativ ausführen:

    sudo SONORA_REGISTRY=dockerhub bash install.sh

Ein Pull allein ersetzt weder die Compose-Konfiguration noch die Ersteinrichtung.

### Registry direkt prüfen

    docker manifest inspect ghcr.io/jeromex/blackice-sonora:10.0.2-docker
    docker pull ghcr.io/jeromex/blackice-sonora:10.0.2-docker

Der Pull allein richtet keine persistente Installation ein. Dafür den Installer verwenden.

## English

### Requirements

Linux AMD64 or ARM64, running Docker Engine, Docker Compose v2 supporting `--wait-timeout`, Bash and unzip. The installer supports prompted APT dependency installation on Ubuntu 24.04 and Debian 12 as root. No development tools, QEMU, Buildx or individual license request required. SQLite is recommended for the initial setup.

### Download and installation

Download the published [Online installer](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.2/BLACKICE-SONORA-Docker-10.0.2-Online.zip) and [SHA256 file](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.2/BLACKICE-SONORA-Docker-10.0.2-Online.zip.sha256). Internet access is required. Run from the download directory:

    printf '%s  %s\n' 'de72de93a096456671c4802e7616ff3f102860dc3e4c4ebebbee2715aedf4d8d' 'BLACKICE-SONORA-Docker-10.0.2-Online.zip' | sha256sum -c -
    unzip BLACKICE-SONORA-Docker-10.0.2-Online.zip
    cd BLACKICE-SONORA-Docker
    sudo bash install.sh

At the IP prompt, press Enter for local-only `127.0.0.1`, or enter the Docker host's actual private LAN IPv4. TCP 8443 must be available. The image is independent of the IP. No public port forwarding is required. Use an SSH tunnel when accessing a localhost-only installation remotely.

The installer selects AMD64 or ARM64, starts the container, verifies the embedded license and integrity, and prints the private one-time HTTPS setup link. Keep it confidential, select SQLite, create an administrator, place readable music files in `music/` (UID 33), then scan via the web interface.

### Music files and troubleshooting

The host `music/` directory inside the extracted installation directory is bind-mounted read-only at `/srv/sonora/music` in the container. Copy music into the host directory, then save exactly `/srv/sonora/music` as the music source in Sonora. Files and directories must be readable/traversable by UID 33.

If files exist on the host but are missing inside the container, or scanning reports `Native library operation failed`, check from the installation directory:

    find music -type f
    sudo docker inspect BLACKICE-SONORA --format '{{json .Mounts}}'
    sudo docker exec -u www-data BLACKICE-SONORA find /srv/sonora/music -type f

If the configured bind mount is correct but empty, recreate the container without deleting volumes:

    sudo docker compose up -d --force-recreate --no-build
    sudo docker exec -u www-data BLACKICE-SONORA find /srv/sonora/music -type f

Run the library scan again. The 10.0.1 ARM64 test recovered after rerunning the installer and recreating the container; the original cause has not been conclusively isolated. Do not delete data volumes. A missing `.env` alone does not establish a mount failure.

### Administration (installation directory)

    sudo bash install.sh status
    sudo bash install.sh setup
    sudo bash install.sh ca

Verify the CA before trusting it on your client. For troubleshooting:

    sudo docker compose ps
    sudo docker compose logs --tail 100 sonora

Stop with `sudo bash install.sh stop`. Back up configuration/data volumes, music, `.env` and `.private` before updating. For an Online upgrade from 10.0.1, extract the verified 10.0.2 Online ZIP separately and copy **only the new `install.sh`** into the existing installation directory. Run `sudo bash install.sh update` there. The installer retains the existing registry, backs up `.env` before changing the tag, and preserves other settings. Do not delete `compose.yaml`, `.env`, `.private`, music or volumes. This Online upgrade does not support prior Offline installations. MariaDB is optional; successful MariaDB testing was reported for 10.0.1.

### Docker Hub

[Public Docker Hub repository](https://hub.docker.com/r/meerheimatliebe/blackice-sonora). The appropriate architecture is selected automatically. Prefer the version tag for reproducibility; `latest` may change.

    docker pull meerheimatliebe/blackice-sonora:10.0.2
    docker pull meerheimatliebe/blackice-sonora:latest

The Online installer uses GHCR by default. For a new installation from Docker Hub, run this instead in the extracted directory:

    sudo SONORA_REGISTRY=dockerhub bash install.sh

Pulling alone does not replace Compose configuration or initial setup.

### Registry verification

    docker manifest inspect ghcr.io/jeromex/blackice-sonora:10.0.2-docker
    docker pull ghcr.io/jeromex/blackice-sonora:10.0.2-docker

Pulling alone does not configure persistent storage or initial setup; use the installer.

## Release status / Freigabestatus

**10.0.2:** Owner-reported native signed AMD64 and ARM64 builds, protection tests and anonymous GHCR pulls passed. Docker Hub 10.0.2 and latest were published; the registry manifest digest matches GHCR: `sha256:6f801c965430ed3569f42efca21fb6561839a69ad2e878523806c4a414158376`. Full playback, MariaDB and upgrade regression tests for 10.0.2 are not yet documented. The Offline ZIP is not a published release asset.

**10.0.1 (historical):** Public ARM64 Online installation, signature/license verification, SQLite setup, web login, library scan (four tracks, two albums), playback, AMD64 functional and MariaDB tests were reported successful.

**10.0.2:** Native signierte AMD64- und ARM64-Builds, Schutztests und anonyme GHCR-Pulls verliefen laut Entwickler erfolgreich. Docker Hub 10.0.2 und latest wurden veröffentlicht; der Manifest-Digest stimmt mit GHCR überein. Vollständige Wiedergabe-, MariaDB- und Upgrade-Regressionstests für 10.0.2 sind noch nicht dokumentiert. Die Offline-ZIP ist kein öffentliches Release-Asset.

**10.0.1 (historisch):** ARM64-Online-Neuinstallation, Signatur-/Lizenzprüfung, SQLite, Anmeldung, Bibliotheksscan (vier Titel, zwei Alben), Wiedergabe, AMD64-Funktionstest und MariaDB-Test wurden erfolgreich gemeldet.

The integrated Docker license is shared across installations; individual server binding and per-user technical enforcement do not apply to the Docker edition. Private non-commercial use only. The standalone DEB edition still requires its own server-bound license. See [license terms](../COPYRIGHT-PROPRIETARY.txt).
