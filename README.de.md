<div align="center">

<img src="docs/brand.webp" alt="BlackIce Sonora Logo" width="210" />

# BlackIce Sonora

### Deine Musik. Dein Server. Deine Kontrolle.

**10.0.1 · Hybrid Protected Edition · Closed Source**

**Nur private Nutzung · Eine Lizenz pro Benutzer**

Entwickelt von **Malte Speck**

![Go](https://img.shields.io/badge/Go-1.23.2-00ADD8?logo=go&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-Hybrid-777BB4?logo=php&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-amd64-FCC624?logo=linux&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-supported-003B57?logo=sqlite)
![MariaDB](https://img.shields.io/badge/MariaDB-supported-003545?logo=mariadb)
![License](https://img.shields.io/badge/License-Closed%20Source-263244)
![Version](https://img.shields.io/badge/Version-10.0.1-0891b2)

[English](README.md) · **Deutsch**

[Funktionen](#funktionen) · [Technologie](#technologie-und-architektur) · [Systemanforderungen](#systemanforderungen) · [Installation](#installation)

</div>

## Deine Musik. Dein Server.

BlackIce Sonora ist ein selbst gehosteter Musikserver für die persönliche Musiksammlung. Er verbindet eine responsive Weboberfläche mit einem lokalen Musikarchiv, einem integrierten Audioplayer und einer Subsonic-kompatiblen API. Musikdateien und Bibliotheksdaten bleiben auf dem eigenen Server; für lokale Wiedergabe ist kein Cloud-Konto erforderlich.

![Übersicht](screenshots/2026-12-16%2022_51_05-BlackIce%20Sonora%20und%204%20weitere%20Seiten%20-%20Pers%C3%B6nlich%20%E2%80%93%20Microsoft%E2%80%8B%20Edge.png)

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

**Go ist der native Kern, PHP bleibt die aktive Web- und Kompatibilitätsschicht.** Die Distribution enthält drei kompilierte, symbolbereinigte Linux-AMD64-Binärdateien, gebaut mit Go 1.23.2.

| Technologie | Aufgabe |
| --- | --- |
| **Go 1.23.2** | Native Module für Lizenz/Integrität, Medienprüfung, Metadaten, Cover, Datenbankzugriffe, Authentifizierung und Sessions |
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

| Komponente | Voraussetzung |
| --- | --- |
| Betriebssystem | Debian/Ubuntu mit APT und systemd; genaue Versionsmatrix noch nicht validiert |
| Architektur | x86-64 / amd64; kein ARM-Paket |
| Arbeitsspeicher | Empfehlung: 2 GB für erste Tests, 4 GB+ für größere Bibliotheken (nicht benchmarkbasiert) |
| Speicher | Platz für Musik, Datenbank, Cover und Backups; SSD empfohlen |
| Rechte | Root/sudo, PHP CLI mit OpenSSL und proc_open, www-data-Gruppe |
| Netzwerk | Freier TCP-Port 8443, Zugriff auf APT-Paketquellen |
| Datenbank | SQLite oder MariaDB; MariaDB-Server ist Paketabhängigkeit |
| Browser | HTML5-Audio; Chromium getestet, Edge noch offen |
| Lizenz | Gültige servergebundene Lizenz von Malte Speck |

Die Paketabhängigkeiten umfassen Apache, PHP, MariaDB, SQLite-Bibliotheken, libsodium, libcrypt, FFmpeg, Chromaprint, OpenSSL, util-linux, systemd, Python 3 und curl.

## Installation

> **Freigabehinweis:** Die öffentliche Distribution wurde lokal vom Entwickler mit neu erzeugten Release- und Lizenzsignaturschlüsseln gebaut. Der lokale Build meldete erfolgreiche Signatur-, Lizenz-, Manipulations- und www-data-Tests. Alte Lizenzen müssen neu ausgestellt werden. Bestehende Installationen nicht ohne Backup und geklärten Migrationsablauf überschreiben. Das Release-Paket wird vom Entwickler hochgeladen.

1. Unter [Releases](../../releases) das Archiv `BlackIce-Sonora-10.0.1-Protected-Distribution.zip` herunterladen und auf den Server übertragen.
2. Die ZIP-Datei prüfen und entpacken:

```bash
sudo -i
apt update
apt install -y unzip php-cli openssl
cd /root
printf '%s  %s\n' 'd3afbcde3cd1a0833e64beae301b692bd11d8210feccfa0f04291c6b8ca0c175' 'BlackIce-Sonora-10.0.1-Protected-Distribution.zip' | sha256sum -c -
unzip BlackIce-Sonora-10.0.1-Protected-Distribution.zip
cd BlackIce-Sonora-10.0.1
```

3. Server-Fingerabdruck ermitteln und eine Lizenz bei Malte Speck per E-Mail an [support@meerheimatliebe.de](mailto:support@meerheimatliebe.de?subject=BlackIce%20Sonora%20License%20Request) anfordern. Den Fingerabdruck ausschließlich privat übermitteln.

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

Vor jedem Update Bibliothek, Datenbank (bei MariaDB auch einen separaten Dump), `/etc/sonora`, Verschlüsselungsschlüssel und Musikdateien sichern. Bei diesem Schlüsselwechsel vor der Installation eine neue Lizenz anfordern und den unterstützten Upgrade-Ablauf mit dem Entwickler klären. Mit dem alten Schlüssel signierte Lizenzen gelten nicht für das neue Paket. Ein Reset ist für reguläre Updates nicht vorgesehen.

```bash
systemctl status apache2 blackice-sonora-worker.timer blackice-sonora-worker.path
journalctl -u blackice-sonora-worker.service -n 50 --no-pager
blackice-sonora-security verify
```

## Closed Source und Sicherheit

Die produktive Architektur verbindet Apache/PHP mit kompilierten Go-Kernkomponenten. Digitale Paketsignaturen, servergebundene Lizenzierung, Integritätsprüfungen, HTTPS und verschlüsselte Bibliotheksdaten dienen dem Schutz. Musikdateien selbst werden dadurch nicht verschlüsselt. PHP und Browser-Code sind minimiert, aber nicht verschlüsselt; kompilierte Programme sind nicht grundsätzlich gegen Reverse Engineering geschützt.

## Release-Status

10.0.1 ist ein Hybrid-Wartungsrelease, keine abschließend produktiv zertifizierte Version. Paket-, Lizenz-, Integritäts-, SQLite-, Scanner- und Gateway-Integrationstests sind dokumentiert. Live-MariaDB, installierter Apache/systemd und Microsoft Edge wurden nicht abschließend geprüft. Das Go-Gateway ist experimentell und standardmäßig deaktiviert. Siehe [Testbericht](docs/TEST-RESULTS-PROTECTED.txt) und [Release-Hinweise](docs/DISTRIBUTION.md).

## Support und Lizenz

> **Lizenzbedingungen: Ausschließlich private Nutzung.** Maximal eine servergebundene Lizenz pro Benutzer. Gewerbliche und sonstige kommerzielle Nutzung sowie die Weitergabe der Lizenz an Dritte sind untersagt, vorbehaltlich zwingender gesetzlicher Rechte.

**[Lizenzanfrage – Vorlage](LICENSE-REQUEST.md#deutsch)** · [Lizenz per E-Mail anfordern](mailto:support@meerheimatliebe.de?subject=BlackIce%20Sonora%20-%20Lizenzanfrage)

**Lizenz anfordern:** [support@meerheimatliebe.de](mailto:support@meerheimatliebe.de?subject=BlackIce%20Sonora%20License%20Request) – bitte den Server-Fingerabdruck privat mitsenden.

Fehler können über [GitHub Issues](../../issues) gemeldet werden. Bitte Version, Betriebssystem und anonymisierte Fehlermeldungen angeben; keine Lizenzdateien, Schlüssel, Setup-Links oder Zugangsdaten veröffentlichen.

**Proprietäre Software – alle Rechte vorbehalten.** Dieses Repository dient der Dokumentation und Distribution, nicht der Veröffentlichung des Entwicklungsquellcodes. Es gilt der [Copyright-Hinweis](COPYRIGHT-PROPRIETARY.txt). Drittanbieterkomponenten behalten ihre jeweiligen Lizenzen.

---

<div align="center">

**BlackIce Sonora · © 2026 Malte Speck · Alle Rechte vorbehalten**

**Closed Source · Proprietary Software**

</div>
