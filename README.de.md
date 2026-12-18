<div align="center">

<img src="docs/brand.webp" alt="BlackIce Sonora Logo" width="210" />

# BlackIce Sonora

### Deine Musik. Dein Server. Deine Kontrolle.

**10.0.3 · Security Update · Hybrid Protected Edition · Closed Source**

**Nur private Nutzung · DEB mit Einzellizenz · Docker mit Universallizenz**

Entwickelt von **Malte Speck**

![Go](https://img.shields.io/badge/Go-1.27.5-00ADD8?logo=go&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-Hybrid-777BB4?logo=php&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-amd64%20%2F%20arm64-FCC624?logo=linux&logoColor=black)
[![Docker](https://img.shields.io/badge/Docker-AMD64%20%2F%20ARM64-2496ED?logo=docker&logoColor=white)](https://github.com/users/JeromeX/packages/container/package/blackice-sonora)
[![Docker Hub pulls](https://img.shields.io/docker/pulls/meerheimatliebe/blackice-sonora?logo=docker&label=Docker%20Hub%20pulls)](https://hub.docker.com/r/meerheimatliebe/blackice-sonora)
![SQLite](https://img.shields.io/badge/SQLite-supported-003B57?logo=sqlite)
![MariaDB](https://img.shields.io/badge/MariaDB-supported-003545?logo=mariadb)
![License](https://img.shields.io/badge/License-Closed%20Source-263244)
![Version](https://img.shields.io/badge/Version-10.0.3-0891b2)

[English](README.md) · **Deutsch**

[Funktionen](#funktionen) · [Technologie](#technologie-und-architektur) · [Systemanforderungen](#systemanforderungen) · [Installation](#installation) · [Docker](docs/DOCKER.md#deutsch)

</div>

## Deine Musik. Dein Server.

BlackIce Sonora ist ein selbst gehosteter Musikserver für die persönliche Musiksammlung. Er verbindet eine responsive Weboberfläche mit einem lokalen Musikarchiv, einem integrierten Audioplayer und einer Subsonic-kompatiblen API. Musikdateien und Bibliotheksdaten bleiben auf dem eigenen Server; für lokale Wiedergabe ist kein Cloud-Konto erforderlich.

![Übersicht](screenshots/2026-12-16%2022_51_05-BlackIce%20Sonora%20und%204%20weitere%20Seiten%20-%20Pers%C3%B6nlich%20%E2%80%93%20Microsoft%E2%80%8B%20Edge.png)

## Universal Docker Edition

**Jetzt auf Docker Hub und GitHub Container Registry: Linux AMD64 und ARM64.**

- Ein Multiarch-Image, automatische Architekturwahl.
- Integrierte Universallizenz für private, nichtkommerzielle Nutzung; keine Lizenzanfrage.
- Vorgefertigte Images, kein lokaler Build.
- Persistente Daten, HTTPS und einmaliger Einrichtungslink über den Installer.

    docker pull meerheimatliebe/blackice-sonora:10.0.3

Alternativ über GHCR:

    docker pull ghcr.io/jeromex/blackice-sonora:10.0.3-docker

**[Docker-Installationsanleitung](docs/DOCKER.md#deutsch)** · [Docker Hub](https://hub.docker.com/r/meerheimatliebe/blackice-sonora) · [GHCR-Paket](https://github.com/users/JeromeX/packages/container/package/blackice-sonora) · [Release-Downloads](https://github.com/JeromeX/BlackIce-Sonora/releases/tag/v10.0.3)

**[Docker-Online-Installer herunterladen (BLACKICE-SONORA-Docker-10.0.3-Online.zip)](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-Docker-10.0.3-Online.zip)** · [SHA256-Datei](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-Docker-10.0.3-Online.zip.sha256)

Der Pull allein richtet keinen Container ein. Online-ZIP entpacken und im entpackten Verzeichnis `BLACKICE-SONORA-Docker` den Befehl `sudo bash install.sh` ausführen (Standard: GHCR). Für Docker Hub alternativ `sudo SONORA_REGISTRY=dockerhub bash install.sh` verwenden. Internetzugang ist erforderlich.

## Funktionen

| | Bereich | Leistungsumfang |
| :--: | :-- | :-- |
| 🎵 | Musikbibliothek | Alben, Interpreten, Titel, Suche, Filter, Favoriten |
| 💿 | Albumansichten | Raster, Liste, Ordnerstruktur, Orbit, Coverflow |
| 🎧 | Webplayer | Warteschlange, Playlists, Shuffle, Repeat, Lautstärke, Positionssteuerung |
| 📱 | Streaming | Subsonic-kompatible API; MP3 und FLAC im Integrationstest |
| 🔎 | Nativer Scanner | Inkrementelle Scans, Live-Zähler, Abbruch, Wiederaufnahme |
| 🏷️ | Metadaten | FFprobe-Auswertung, manuelle Bearbeitung in der Bibliothek |
| 🖼️ | Cover | Native Extraktion, Artwork-Fingerabdrücke, Upload und manuelle Overrides |
| 📁 | Musikquellen | Mehrere Quellen, Import, relative Ordnernavigation |
| 👥 | Administration | Benutzerverwaltung, Rollen, Einrichtung, Datenbank-Reset |
| 🗄️ | Datenbank | SQLite oder MariaDB, verschlüsselte Bibliotheksdaten |
| 🎨 | Oberfläche | Deutsch/Englisch, responsive Darstellung, Themes, gespeicherte Einstellungen |
| 🔐 | Schutz | Offline-Lizenz, digitale Signaturen, Integritätsprüfung, HTTPS |

## Video-Demonstration

[![BlackIce Sonora – Video-Demonstration](https://img.youtube.com/vi/w-nq0OkvJHQ/hqdefault.jpg)](https://www.youtube.com/watch?v=w-nq0OkvJHQ)

**[Produktvideo auf YouTube ansehen](https://www.youtube.com/watch?v=w-nq0OkvJHQ)** · Englische Untertitel verfügbar.

## Screenshots

### Übersicht
![Übersicht](screenshots/2026-12-16%2022_51_05-BlackIce%20Sonora%20und%204%20weitere%20Seiten%20-%20Pers%C3%B6nlich%20%E2%80%93%20Microsoft%E2%80%8B%20Edge.png)

### Alben
![Alben](screenshots/2026-12-16%2022_51_16-BlackIce%20Sonora%20und%204%20weitere%20Seiten%20-%20Pers%C3%B6nlich%20%E2%80%93%20Microsoft%E2%80%8B%20Edge.png)

### Titelliste
![Titelliste](screenshots/2026-12-16%2022_51_28-BlackIce%20Sonora%20und%204%20weitere%20Seiten%20-%20Pers%C3%B6nlich%20%E2%80%93%20Microsoft%E2%80%8B%20Edge.png)

### Administration
![Administration](screenshots/2026-12-16%2022_51_39-BlackIce%20Sonora%20und%204%20weitere%20Seiten%20-%20Pers%C3%B6nlich%20%E2%80%93%20Microsoft%E2%80%8B%20Edge.png)

### Wiedergabe
![Wiedergabe](screenshots/2026-12-16%2022_52_03-BlackIce%20Sonora%20und%204%20weitere%20Seiten%20-%20Pers%C3%B6nlich%20%E2%80%93%20Microsoft%E2%80%8B%20Edge.png)

## Technologie und Architektur

**Go ist der native Kern, PHP bleibt die aktive Web- und Kompatibilitätsschicht.** Die DEB-Distribution enthält drei kompilierte, symbolbereinigte Linux-AMD64-Binärdateien, gebaut mit Go 1.27.5. Die Docker-Edition enthält native Binärdateien für AMD64 und ARM64.

| Technologie | Aufgabe |
| --- | --- |
| **Go 1.27.5** | Native Module für Lizenz/Integrität, Medienprüfung, Metadaten, Cover, Datenbankzugriffe, Authentifizierung und Sessions |
| **Apache 2 / PHP** | Aktiver HTTPS-Webserver, APIs, Setup, Worker-Orchestrierung und Online-Jobs |
| **HTML / CSS / JavaScript** | Browserplayer, responsive Oberfläche, Visualisierungen |
| **SQLite / MariaDB** | Bibliotheksspeicherung, native Zugriffe und Reset |
| **libsodium / libcrypt / OpenSSL** | Authentifizierte Verschlüsselung, Passwortprüfung, kryptografische Infrastruktur |
| **FFmpeg / FFprobe / Chromaprint** | Medienanalyse, Cover-Verarbeitung, Audio-Fingerabdruck-Werkzeuge |
| **systemd** | Hintergrund-Worker, Timer, Integritätskontrolle |

```mermaid
flowchart TD
    A["Webbrowser · HTML/CSS/JS"] --> B["Apache · HTTPS :8443"]
    S["Subsonic-Clients"] --> B
    B --> C["PHP · Web-API und Orchestrierung"]
    W["systemd · Worker"] --> C
    C --> G["Go · Native Guard"]
    C --> D["Go · Native State"]
    G --> F["FFmpeg / FFprobe · Medien"]
    D --> E["libsodium · Verschlüsselung"]
    E --> Q["SQLite"]
    E --> M["MariaDB"]
    P["Go HTTP Gateway · experimentell"] -. optional .-> D
```

Der native Go-Gateway ist standardmäßig deaktiviert. Apache/PHP bleibt der aktive Zugang. Go muss nicht auf dem Zielserver installiert werden.

## Systemanforderungen

Die folgende Tabelle gilt für die eigenständige DEB-Installation. Docker-Voraussetzungen: [Docker-Anleitung](docs/DOCKER.md#voraussetzungen).

| Komponente | Voraussetzung |
| --- | --- |
| Betriebssystem | Debian/Ubuntu mit APT und systemd; genaue Versionsmatrix noch nicht validiert |
| Architektur | DEB: x86-64 / amd64; Docker: amd64 und arm64 |
| Arbeitsspeicher | Empfehlung: 2 GB für erste Tests, 4 GB+ für größere Bibliotheken (nicht benchmarkbasiert) |
| Speicher | Platz für Musik, Datenbank, Cover und Backups; SSD empfohlen |
| Rechte | Root/sudo, PHP CLI mit OpenSSL und proc_open, www-data-Gruppe |
| Netzwerk | Freier TCP-Port 8443, Zugriff auf APT-Paketquellen |
| Datenbank | SQLite oder MariaDB; MariaDB-Server ist Paketabhängigkeit |
| Browser | HTML5-Audio; Chromium getestet, Edge noch offen |
| Lizenz | Gültige servergebundene Lizenz von Malte Speck |

Die Paketabhängigkeiten umfassen Apache, PHP, MariaDB, SQLite-Bibliotheken, libsodium, libcrypt, FFmpeg, Chromaprint, OpenSSL, util-linux, systemd, Python 3 und curl.

## Installation

### Docker (AMD64 / ARM64)

[Docker-Installationsanleitung](docs/DOCKER.md#deutsch) — integrierte Universallizenz, keine separate Lizenzanfrage. 

### DEB (AMD64)

> **Freigabehinweis:** 10.0.3 aktualisiert Build-Abhängigkeiten und verwendet die ursprünglichen Produktionssignaturschlüssel des veröffentlichten DEB-Releases 10.0.1. Gültige servergebundene Lizenzen für 10.0.1 bleiben auf demselben Server gültig. Der lokale Build meldete erfolgreiche Signatur-, Lizenz-, Manipulations- und www-data-Tests. Vor Updates immer sichern.

1. [DEB-Distribution herunterladen](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BlackIce-Sonora-10.0.3-Protected-Distribution.zip) · [SHA256-Datei](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BlackIce-Sonora-10.0.3-Protected-Distribution.zip.sha256). Beide Dateien auf den Server übertragen.
2. Die ZIP-Datei prüfen und entpacken:

```bash
sudo -i
apt update
apt install -y unzip php-cli openssl
cd /root
printf '%s  %s\n' '990a58bab4a97413f6a99cb629ce027e956deab791c073fa248c84f035be5da7' 'BlackIce-Sonora-10.0.3-Protected-Distribution.zip' | sha256sum -c -
unzip BlackIce-Sonora-10.0.3-Protected-Distribution.zip
cd BlackIce-Sonora-10.0.3
```

3. Bei einer Neuinstallation ohne gültige DEB-Lizenz Server-Fingerabdruck ermitteln und eine Lizenz bei Malte Speck per E-Mail an [support@meerheimatliebe.de](mailto:support@meerheimatliebe.de?subject=BlackIce%20Sonora%20License%20Request) anfordern. Den Fingerabdruck ausschließlich privat übermitteln.

```bash
bash fingerprint.sh
```

4. Den öffentlichen Release-Schlüssel vor der Installation über eine unabhängige vertrauenswürdige Quelle bestätigen.

```bash
openssl pkey -pubin -in release-public.pem -outform DER | sha256sum
```

Erwarteter SHA-256-Fingerabdruck:

`75ffeedc1946077266e850d4b98af6a9dd3a009c87fb57b51feb33ac00696900`

5. Lizenzdatei unter `/root/BlackIce-Sonora.license` ablegen und die Installation starten.

```bash
bash install-protected.sh /root/BlackIce-Sonora.license
blackice-sonora-security verify
```

6. Den einmaligen Einrichtungslink aus dem Terminal öffnen. SQLite oder MariaDB auswählen, ein Administratorkonto anlegen und die Bibliothek konfigurieren. Den Link vertraulich behandeln.

`https://SERVER-IP:8443/`

Standard-Musikverzeichnis: `/srv/sonora/music`. Weitere Quellen können in der Administration eingerichtet werden. Der Standard-Apache-Zugang ist auf lokale und private Netzwerke begrenzt. Das öffentliche CA-Zertifikat `/etc/sonora/BlackIce-Sonora-CA.crt` erst nach vertrauenswürdiger Prüfung auf dem Client importieren; keine Zertifikatswarnungen dauerhaft umgehen.

## Updates und Diagnose

Docker: siehe [Docker-Anleitung](docs/DOCKER.md#verwaltung-im-installationsverzeichnis). Die folgenden Befehle gelten für DEB.

Vor jedem Update Bibliothek, Datenbank (bei MariaDB auch einen separaten Dump), `/etc/sonora`, Verschlüsselungsschlüssel und Musikdateien sichern. Gültige DEB-Lizenzen des veröffentlichten Releases 10.0.1 bleiben auf demselben Server gültig. Vor einer produktiven Aktualisierung den Upgrade-Ablauf prüfen. Ein Reset ist für reguläre Updates nicht vorgesehen.

```bash
systemctl status apache2 blackice-sonora-worker.timer blackice-sonora-worker.path
journalctl -u blackice-sonora-worker.service -n 50 --no-pager
blackice-sonora-security verify
```

## Closed Source und Sicherheit

Die produktive Architektur verbindet Apache/PHP mit kompilierten Go-Kernkomponenten. Digitale Paketsignaturen, Lizenzprüfung (servergebunden bei DEB, gemeinsam bei Docker), Integritätsprüfungen, HTTPS und verschlüsselte Bibliotheksdaten dienen dem Schutz. Musikdateien selbst werden dadurch nicht verschlüsselt. PHP und Browser-Code sind minimiert, aber nicht verschlüsselt; kompilierte Programme sind nicht grundsätzlich gegen Reverse Engineering geschützt.

## Release-Status

10.0.3: AMD64- und ARM64-Docker-Builds sowie automatische Release-Tests bestanden. Docker Scout meldete je Architektur 139 unterschiedliche CVE-IDs gegenüber 188 bei 10.0.2, keine neuen IDs; offene Befunde bleiben. Das signierte AMD64-DEB ist eine separate Distribution; die Docker-Scanergebnisse gelten nicht für das DEB-Hostsystem. Vor Updates sichern; keine vollständige Produktionszertifizierung.

## Support und Lizenz

> **Lizenzbedingungen: Ausschließlich private, nichtkommerzielle Nutzung.** DEB: maximal eine servergebundene Lizenz pro Benutzer; keine Lizenzweitergabe. Docker: integrierte öffentliche Universallizenz, keine individuelle Lizenzanfrage oder technische Serverbindung. Keine kommerzielle Nutzung; zwingende gesetzliche Rechte bleiben unberührt.

**Nur für DEB:** **[Lizenzanfrage – Vorlage](LICENSE-REQUEST.md#deutsch)** · [Lizenz per E-Mail anfordern](mailto:support@meerheimatliebe.de?subject=BlackIce%20Sonora%20-%20Lizenzanfrage)

**DEB-Lizenz anfordern:** [support@meerheimatliebe.de](mailto:support@meerheimatliebe.de?subject=BlackIce%20Sonora%20License%20Request) – bitte den Server-Fingerabdruck privat mitsenden.

Fehler können über [GitHub Issues](../../issues) gemeldet werden. Bitte Version, Betriebssystem und anonymisierte Fehlermeldungen angeben; keine Lizenzdateien, Schlüssel, Setup-Links oder Zugangsdaten veröffentlichen.

**Proprietäre Software – alle Rechte vorbehalten.** Dieses Repository dient der Dokumentation und Distribution, nicht der Veröffentlichung des Entwicklungsquellcodes. Es gilt der [Copyright-Hinweis](COPYRIGHT-PROPRIETARY.txt). Drittanbieterkomponenten behalten ihre jeweiligen Lizenzen.

---

<div align="center">

**BlackIce Sonora · © 2026 Malte Speck · Alle Rechte vorbehalten**

**Closed Source · Proprietary Software**

</div>


## Aktuelle Downloads

- [BLACKICE-SONORA-Docker-10.0.3-Online.zip](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-Docker-10.0.3-Online.zip) · [SHA256](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-Docker-10.0.3-Online.zip.sha256)
- [BLACKICE-SONORA-Docker-10.0.3-Offline.zip](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-Docker-10.0.3-Offline.zip) · [SHA256](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-Docker-10.0.3-Offline.zip.sha256)
- [BlackIce-Sonora-10.0.3-Protected-Distribution.zip](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BlackIce-Sonora-10.0.3-Protected-Distribution.zip) · [SHA256](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BlackIce-Sonora-10.0.3-Protected-Distribution.zip.sha256)
- [BLACKICE-SONORA-10.0.3-Security-Sources.zip](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-10.0.3-Security-Sources.zip) · [SHA256](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-10.0.3-Security-Sources.zip.sha256)
