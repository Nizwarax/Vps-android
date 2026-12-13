# Changelog

All notable changes to Vps-android are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [1.2.3]

### Changed

- Every user-visible name now reads MORP VPS: theme, app class, backup/projects file names, HTTP user agent, and Debian hostname.
- Package ID, signing key, data directories (`/root/.avps`), and MariaDB config keys are unchanged so updates and existing backups keep working.

## [1.2.2]

### Fixed

- Home header and in-app changelog now read MORP VPS everywhere.
- Debian guest hostname is now morp-vps.
- Package ID, launcher icon, features, and release signing key are unchanged.

## [1.2.1]

### Fixed

- Home screen header now uses the MORP VPS app name.

## [1.1.0] - 2026-12-11

### Changed

- Promoted the release series to `1.1.0` with persistent release signing via GitHub
  Actions secrets (`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, and
  `KEY_PASSWORD`) so updates can be installed without uninstalling previous signed
  builds.
- Kept the 4096-bit RSA signing key (`alias: androidvps`) and SHA-256 certificate
  fingerprint `2F:7D:A9:80:3A:74:D9:88:C6:4B:51:F5:EF:44:92:6F:0C:EB:99:F0:C8:E8:1B:E8:66:47:09:38:5F:0E:E7:BD`.

### Notes

- If you are upgrading from an earlier signed release that used the same keystore
  and SHA-256 fingerprint, you can install the new APK directly over the existing app.
- If you previously installed a debug-signed build (`v0.5.0` or older), back up your
  projects, databases, and diagnostics first before reinstalling with the release key.

## [1.0.0] - 2026-12-11

### Added

- **Signed release APK.** The release workflow decodes the release keystore from
  GitHub secrets and builds `androidvps-v<version>.apk` with a dedicated 4096-bit RSA key
  instead of publishing a debug-signed fallback.
- Local release builds read the gitignored `keystore.properties`, so
  `./gradlew assembleRelease` produces the same signed APK outside CI.
- The signing certificate SHA-256 fingerprint is
  `2F:7D:A9:80:3A:74:D9:88:C6:4B:51:F5:EF:44:92:6F:0C:EB:99:F0:C8:E8:1B:E8:66:47:09:38:5F:0E:E7:BD`.

### Changed

- Promoted the release baseline to `1.0.0`.

### Notes

- Back up `KEYSTORE_BASE64`, `keystore/release.jks`, and `keystore.properties` somewhere
  safe. Losing the signing key prevents future in-place updates to installed APKs.

[Unreleased]: https://github.com/Nizwarax/Vps-android/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/Nizwarax/Vps-android/releases/tag/v1.1.0
[1.0.0]: https://github.com/Nizwarax/Vps-android/releases/tag/v1.0.0
