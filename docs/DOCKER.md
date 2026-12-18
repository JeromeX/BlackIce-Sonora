# BlackIce Sonora 10.0.3 — Universal Docker Edition

[Deutsch](#deutsch) · [English](#english) · [Docker Hub](https://hub.docker.com/r/meerheimatliebe/blackice-sonora) · [GitHub Container Registry](https://github.com/users/JeromeX/packages/container/package/blackice-sonora) · [Release v10.0.3](https://github.com/JeromeX/BlackIce-Sonora/releases/tag/v10.0.3)

| | |
| --- | --- |
| GHCR | `ghcr.io/jeromex/blackice-sonora:10.0.3-docker` |
| Docker Hub | `meerheimatliebe/blackice-sonora:10.0.3` / `latest` |
| Platforms | `linux/amd64`, `linux/arm64` |
| Container | `BLACKICE-SONORA` |
| HTTPS | TCP 8443 |
| License | Integrated shared offline license; private, non-commercial use only |

## Deutsch

### Voraussetzungen

Linux AMD64 oder ARM64, laufende Docker Engine, Docker Compose v2 mit `--wait-timeout`, Bash, unzip. Für die automatische Installation fehlender Systempakete unterstützt das Skript Ubuntu 24.04 und Debian 12; Root-Rechte und Bestätigung sind erforderlich. Keine Entwicklungswerkzeuge, QEMU, Buildx oder individuelle Lizenzanfrage nötig. Für die Standardinstallation SQLite verwenden.

### Download und Installation

Den veröffentlichten [Online-Installer](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-Docker-10.0.3-Online.zip) und die [SHA256-Datei](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-Docker-10.0.3-Online.zip.sha256) herunterladen. Internetzugang ist erforderlich. Im Download-Verzeichnis ausführen:

    printf '%s  %s\n' '7055353bd07d9e192d9b410f46642b0ff09b7cf3c75ef9a0ce6bd268f6697395' 'BLACKICE-SONORA-Docker-10.0.3-Online.zip' | sha256sum -c -
    unzip BLACKICE-SONORA-Docker-10.0.3-Online.zip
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

Vor dem Update Datenbank, Datenvolumes, Konfiguration, Schlüssel und Musik sichern. Für ein Online-Update von 10.0.2 die neue Online-ZIP prüfen und separat entpacken. `install.sh`, `config-digest.py`, `release-public.pem`, `images.identity` und `images.identity.sig` gemeinsam in das bisherige Installationsverzeichnis kopieren. Dort `sudo bash install.sh update` ausführen. Für Offline-Installationen die neue Offline-ZIP verwenden und zusätzlich `images/`, `images.sha256` und `images.sha256.sig` gemeinsam übernehmen.

### Docker Hub

[Öffentliches Docker-Hub-Repository](https://hub.docker.com/r/meerheimatliebe/blackice-sonora). Beide Architekturen werden automatisch ausgewählt. Für reproduzierbare Installationen den Versionstag verwenden; `latest` kann sich ändern.

    docker pull meerheimatliebe/blackice-sonora:10.0.3
    docker pull meerheimatliebe/blackice-sonora:latest

Der Online-Installer verwendet standardmäßig GHCR. Für eine Neuinstallation über Docker Hub im entpackten Verzeichnis alternativ ausführen:

    sudo SONORA_REGISTRY=dockerhub bash install.sh

Ein Pull allein ersetzt weder die Compose-Konfiguration noch die Ersteinrichtung.

### Registry direkt prüfen

    docker manifest inspect ghcr.io/jeromex/blackice-sonora:10.0.3-docker
    docker pull ghcr.io/jeromex/blackice-sonora:10.0.3-docker

Der Pull allein richtet keine persistente Installation ein. Dafür den Installer verwenden.

## English

### Requirements

Linux AMD64 or ARM64, running Docker Engine, Docker Compose v2 supporting `--wait-timeout`, Bash and unzip. The installer supports prompted APT dependency installation on Ubuntu 24.04 and Debian 12 as root. No development tools, QEMU, Buildx or individual license request required. SQLite is recommended for the initial setup.

### Download and installation

Download the published [Online installer](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-Docker-10.0.3-Online.zip) and [SHA256 file](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-Docker-10.0.3-Online.zip.sha256). Internet access is required. Run from the download directory:

    printf '%s  %s\n' '7055353bd07d9e192d9b410f46642b0ff09b7cf3c75ef9a0ce6bd268f6697395' 'BLACKICE-SONORA-Docker-10.0.3-Online.zip' | sha256sum -c -
    unzip BLACKICE-SONORA-Docker-10.0.3-Online.zip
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

Back up the database, volumes, configuration, keys and music before updating. For an online upgrade from 10.0.2, verify and extract the new Online ZIP separately. Copy `install.sh`, `config-digest.py`, `release-public.pem`, `images.identity` and `images.identity.sig` together into the existing installation directory. Run `sudo bash install.sh update` there. For offline installations use the Offline ZIP and also copy `images/`, `images.sha256` and `images.sha256.sig` together.

### Docker Hub

[Public Docker Hub repository](https://hub.docker.com/r/meerheimatliebe/blackice-sonora). The appropriate architecture is selected automatically. Prefer the version tag for reproducibility; `latest` may change.

    docker pull meerheimatliebe/blackice-sonora:10.0.3
    docker pull meerheimatliebe/blackice-sonora:latest

The Online installer uses GHCR by default. For a new installation from Docker Hub, run this instead in the extracted directory:

    sudo SONORA_REGISTRY=dockerhub bash install.sh

Pulling alone does not replace Compose configuration or initial setup.

### Registry verification

    docker manifest inspect ghcr.io/jeromex/blackice-sonora:10.0.3-docker
    docker pull ghcr.io/jeromex/blackice-sonora:10.0.3-docker

Pulling alone does not configure persistent storage or initial setup; use the installer.

## Release status / Freigabestatus

10.0.3: AMD64 and ARM64 Docker builds and automated release checks passed. Docker Scout reported 139 unique CVE IDs per architecture versus 188 for 10.0.2, with no newly reported IDs; open findings remain. The signed AMD64 DEB is a separate distribution and these Docker scan results do not apply to a DEB host. Back up before upgrades; full production compatibility is not certified.

10.0.3: AMD64- und ARM64-Docker-Builds sowie automatische Release-Tests bestanden. Docker Scout meldete je Architektur 139 unterschiedliche CVE-IDs gegenüber 188 bei 10.0.2, keine neuen IDs; offene Befunde bleiben. Das signierte AMD64-DEB ist eine separate Distribution; die Docker-Scanergebnisse gelten nicht für das DEB-Hostsystem. Vor Updates sichern; keine vollständige Produktionszertifizierung.

Private non-commercial use; Docker has an integrated universal license, DEB requires a server-bound license.
