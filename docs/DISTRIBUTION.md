# BlackIce Sonora 10.0.1 — Hybrid Protected Edition

Maintenance release of the 10.0 series. The PHP worker now delegates complete local track probing, cover extraction, atomic cover storage and artwork fingerprint generation to the Go guard in a single invocation. Existing track IDs, scan version and artwork signatures remain compatible; unchanged tracks are not re-probed. The PHP worker retains orchestration, incremental commits, mount checks, cancellation, and online jobs. The Go gateway passes signed-package integration tests on file and SQLite backends, but remains opt-in/experimental; Apache/PHP remains the production entry point. Native MariaDB creation/reset from 10.0.0 is retained. Live MariaDB and installed Apache/systemd/Edge are not tested here.

## Upgrade (Linux amd64)
Back up the library, encryption key, configuration, and music. Independently confirm the release public key fingerprint. Run `bash install-protected.sh /etc/sonora/BlackIce-Sonora.license` as root, then `blackice-sonora-security verify`. The public distribution was rebuilt locally by Malte Speck with new release and license signing keys. Previously issued licenses must be reissued. Confirm the upgrade procedure before replacing an existing installation. PHP is minified but not encrypted; no private keys or Go source are included in the public distribution. Store the PRIVATE-Owner archive securely; it contains private signing keys. This is not a production-final certification.

## Public build verification

- ZIP SHA-256: `d3afbcde3cd1a0833e64beae301b692bd11d8210feccfa0f04291c6b8ca0c175`
- Release public key fingerprint (SHA-256 of DER): `75ffeedc1946077266e850d4b98af6a9dd3a009c87fb57b51feb33ac00696900`
- Owner-reported local build: DEB built; package signature, license rejection, trust anchors, tamper detection and native guard/state/PHP bridge under www-data passed. ZIP checksum verification passed.
- The current ZIP itself was not independently inspected after the local rebuild. Live deployment validation remains pending.
