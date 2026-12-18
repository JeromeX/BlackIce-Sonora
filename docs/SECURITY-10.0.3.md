# Security status / Sicherheitsstatus 10.0.3

10.0.3: AMD64 and ARM64 Docker builds and automated release checks passed. Docker Scout reported 139 unique CVE IDs per architecture versus 188 for 10.0.2, with no newly reported IDs; open findings remain. The signed AMD64 DEB is a separate distribution and these Docker scan results do not apply to a DEB host. Back up before upgrades; full production compatibility is not certified.

10.0.3: AMD64- und ARM64-Docker-Builds sowie automatische Release-Tests bestanden. Docker Scout meldete je Architektur 139 unterschiedliche CVE-IDs gegenüber 188 bei 10.0.2, keine neuen IDs; offene Befunde bleiben. Das signierte AMD64-DEB ist eine separate Distribution; die Docker-Scanergebnisse gelten nicht für das DEB-Hostsystem. Vor Updates sichern; keine vollständige Produktionszertifizierung.

Scout counts: critical 2, high 15, medium 34, low 87, unspecified 1. No CVE-free claim. Module::Load 0.40 is installed but Perl package-level findings remain. Third-party security source archive: [BLACKICE-SONORA-10.0.3-Security-Sources.zip](https://github.com/JeromeX/BlackIce-Sonora/releases/download/v10.0.3/BLACKICE-SONORA-10.0.3-Security-Sources.zip).
