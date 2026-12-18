## Deutsch / English

**10.0.3 – Security & Headless Docker Update**

- Docker: Debian 13, Linux AMD64/ARM64, FFmpeg 7.1.6 headless; entfernte Grafik-, Geräte- und Netzwerkabhängigkeiten / removed unnecessary graphics, device and FFmpeg network dependencies.
- Scannergebnis / Scout: 188 → 139 unterschiedliche CVE-IDs pro Architektur (−26.1%); keine neuen CVE-IDs / no newly reported CVE IDs. 2 critical, 15 high, 34 medium, 87 low, 1 unspecified. Keine angebotenen Paketfixes laut damaligem Scan / no package fixes offered by the scan. Not a CVE-free release.
- Lokale Modulupdates / local module updates: Module::Load 0.40, File::Path 2.21, CPAN::Meta::YAML 0.021; Expat/Speex backports. Perl package findings remain reported; other risks remain open.
- Automatische Signatur-, Lizenz-, Audio-, Cover-, Fingerprint-, Start- und Archivprüfungen erfolgreich / automated signature, license, media, startup and archive checks passed. Keine unabhängige Produktionszertifizierung / no independent production certification.
- DEB: signed AMD64 distribution; existing server-bound license compatibility. Docker-only CVE results do not describe the DEB host.

### Downloads

| Edition | Platforms | File |
|---|---|---|
| Docker Online | AMD64 / ARM64 | `BLACKICE-SONORA-Docker-10.0.3-Online.zip` |
| Docker Offline | AMD64 / ARM64 | `BLACKICE-SONORA-Docker-10.0.3-Offline.zip` |
| Protected DEB | AMD64 | `BlackIce-Sonora-10.0.3-Protected-Distribution.zip` |
| Third-party security sources | AMD64 / ARM64 | `BLACKICE-SONORA-10.0.3-Security-Sources.zip` |

Each ZIP has a matching `.sha256` file. Verify before extraction. Back up persistent data before updating. For Docker use the matching installer and signed release metadata, not a bare image pull alone. See [Docker guide](https://github.com/JeromeX/BlackIce-Sonora/blob/main/docs/DOCKER.md).

```bash
docker pull meerheimatliebe/blackice-sonora:10.0.3
# or
docker pull ghcr.io/jeromex/blackice-sonora:10.0.3-docker
```

Private, non-commercial use only for BlackIce Sonora itself. Third-party components retain their own licenses. Proprietary application source and private signing keys are not release assets.
