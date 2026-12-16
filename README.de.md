# BlackIce Sonora | 10.0.1

**Hybrid Protected Edition**

[English](README.md) · **Deutsch**

![Version](https://img.shields.io/badge/version-10.0.1-0891b2) ![Platform](https://img.shields.io/badge/platform-Linux%20amd64-334155) ![License](https://img.shields.io/badge/license-proprietary-64748b)

## Deine Musik. Dein Server.

BlackIce Sonora ist ein selbst gehosteter Musikserver für die persönliche Musiksammlung. Er verbindet eine responsive Weboberfläche mit einem lokalen Musikarchiv, einem integrierten Audioplayer und einer Subsonic-kompatiblen API. Musikdateien und Bibliotheksdaten bleiben auf dem eigenen Server; für lokale Wiedergabe ist kein Cloud-Konto erforderlich.

![Startseite](docs/screenshots/de-home.png)

## Funktionen

| Bereich | Beschreibung |
| --- | --- |
| Musikbibliothek | Alben, Interpreten, Titel, Suche, Filter und Favoriten |
| Albumansichten | Raster, Liste, Ordner, Orbit und Coverflow |
| Webplayer | Warteschlange, Playlists, Zufallswiedergabe, Wiederholung, Lautstärke und Positionssteuerung |
| Streaming | Subsonic-kompatible API für passende Clients; MP3 und FLAC im Integrationstest |
| Scanner | Inkrementelle Erfassung, Live-Fortschritt, Abbruch und Wiederaufnahme; Metadaten und Cover über native Go-Komponenten |
| Administration | Benutzerverwaltung, Musikimport, Quellen, Cover- und Metadatenbearbeitung |
| Datenbank | SQLite oder MariaDB; verschlüsselte Bibliotheksdaten |
| Oberfläche | Deutsch und Englisch, responsive Darstellung und mehrere Farbschemata |

## Screenshots

### Alben
![Albumübersicht](docs/screenshots/de-albums.png)

### Album und Titelliste
![Titelliste](docs/screenshots/de-album.png)

*Screenshots der tatsächlichen 10.0.1-Weboberfläche im Chromium-Testbrowser mit fiktiven Musikdaten und Beispielcovern; keine Live-Serveraufnahme.*

## Installation

**Voraussetzungen:** Debian/Ubuntu, Linux AMD64 (x86-64), Root-Rechte, systemd, APT-Paketzugriff, gültige servergebundene Lizenz und freier HTTPS-Port 8443. Apache, PHP, MariaDB und FFmpeg sind Paketabhängigkeiten; Go muss nicht separat installiert werden.

1. Unter [Releases](../../releases) das Archiv `BlackIce-Sonora-10.0.1-Protected-Distribution.zip` herunterladen und auf den Server übertragen.
2. Die ZIP-Datei prüfen und entpacken:

```bash
sudo -i
apt update
apt install -y unzip php-cli openssl
cd /root
printf '%s  %s\n' '370d69535704361286d199b20f216fd3b464e1784e4129657e239fb4f44f4810' 'BlackIce-Sonora-10.0.1-Protected-Distribution.zip' | sha256sum -c -
unzip BlackIce-Sonora-10.0.1-Protected-Distribution.zip
cd BlackIce-Sonora-10.0.1
```

3. Server-Fingerabdruck ermitteln und beim Herausgeber eine Lizenz anfordern. Den Fingerabdruck nicht öffentlich posten.

```bash
bash fingerprint.sh
```

4. Den öffentlichen Release-Schlüssel vor der Installation über eine unabhängige vertrauenswürdige Quelle bestätigen.

```bash
openssl pkey -pubin -in release-public.pem -outform DER | sha256sum
```

Erwarteter SHA-256-Fingerabdruck:

`603c6ef3aed2e3bf228821b4d3be2f617ff71ff70d9a53aa4830f26ce89b3d5a`

5. Lizenzdatei unter `/root/BlackIce-Sonora.license` ablegen und die Installation starten.

```bash
bash install-protected.sh /root/BlackIce-Sonora.license
blackice-sonora-security verify
```

6. Den einmaligen Einrichtungslink aus dem Terminal öffnen. SQLite oder MariaDB auswählen, ein Administratorkonto anlegen und die Bibliothek konfigurieren. Den Link vertraulich behandeln.

`https://SERVER-IP:8443/`

Standard-Musikverzeichnis: `/srv/sonora/music`. Weitere Quellen können in der Administration eingerichtet werden. Der Standard-Apache-Zugang ist auf lokale und private Netzwerke begrenzt. Das öffentliche CA-Zertifikat `/etc/sonora/BlackIce-Sonora-CA.crt` erst nach vertrauenswürdiger Prüfung auf dem Client importieren; keine Zertifikatswarnungen dauerhaft umgehen.

## Updates und Diagnose

Vor jedem Update Bibliothek, Datenbank (bei MariaDB auch einen separaten Dump), `/etc/sonora`, Verschlüsselungsschlüssel und Musikdateien sichern. Das neue signierte Paket mit der bestehenden Lizenz installieren. Ein Reset ist für reguläre Updates nicht vorgesehen.

```bash
systemctl status apache2 blackice-sonora-worker.timer blackice-sonora-worker.path
journalctl -u blackice-sonora-worker.service -n 50 --no-pager
blackice-sonora-security verify
```

## Architektur und Sicherheit

Die produktive Architektur verbindet Apache/PHP mit kompilierten Go-Kernkomponenten. Digitale Paketsignaturen, servergebundene Lizenzierung, Integritätsprüfungen, HTTPS und verschlüsselte Bibliotheksdaten dienen dem Schutz. Musikdateien selbst werden dadurch nicht verschlüsselt. PHP und Browser-Code sind minimiert, aber nicht verschlüsselt; kompilierte Programme sind nicht grundsätzlich gegen Reverse Engineering geschützt.

## Release-Status

10.0.1 ist ein Hybrid-Wartungsrelease, keine abschließend produktiv zertifizierte Version. Paket-, Lizenz-, Integritäts-, SQLite-, Scanner- und Gateway-Integrationstests sind dokumentiert. Live-MariaDB, installierter Apache/systemd und Microsoft Edge wurden nicht abschließend geprüft. Das Go-Gateway ist experimentell und standardmäßig deaktiviert. Siehe [Testbericht](docs/TEST-RESULTS-PROTECTED.txt) und [Release-Hinweise](docs/DISTRIBUTION.md).

## Support und Lizenz

Fehler können über [GitHub Issues](../../issues) gemeldet werden. Bitte Version, Betriebssystem und anonymisierte Fehlermeldungen angeben; keine Lizenzdateien, Schlüssel, Setup-Links oder Zugangsdaten veröffentlichen.

**Proprietäre Software – alle Rechte vorbehalten.** Dieses Repository dient der Dokumentation und Distribution, nicht der Veröffentlichung des Entwicklungsquellcodes. Es gilt der [Copyright-Hinweis](COPYRIGHT-PROPRIETARY.txt). Drittanbieterkomponenten behalten ihre jeweiligen Lizenzen.
