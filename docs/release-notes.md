# Release notes

## TRUE 0.1.0 — Upcoming, not yet released

**Status: upcoming.** TRUE 0.1.0 has not been published yet. Nothing below is a claim that a release exists, has been downloaded, or has passed acceptance testing.

### Planned scope

- **Platform:** Windows 10 / 11, 64-bit (x64) only. No macOS, Linux, or ARM64 build is planned for this release.
- **Application:** the TRUE desktop workspace for physiological signal analysis across four domains — ECG / HRV, respiration, sleep, and drinking (lick) — with waveform review, annotation, and export. All analysis runs locally.
- **Installer:** Windows NSIS `.exe` with a custom installer script, installed for the current user only (expected under `Programs\TRUE`); administrator rights are not expected. The planned 0.1.0 installer is **not Authenticode-signed**, so Windows SmartScreen may show an unknown-publisher warning. If the Microsoft Edge WebView2 Runtime is missing, the installer uses Microsoft's online bootstrapper (internet required on that machine). The custom NSIS uninstaller is intended to remove the application and has no "Delete app data" option, so uninstalling leaves your data in place; preservation of settings, projects, and annotations is **not yet verified end-to-end**.
- **Automatic updates:** the updater UI is implemented: TRUE checks this repository's releases at startup and through manual checks in **Help > About TRUE** and **Settings > Updates**. The package the updater is designed to verify and install is the signed NSIS installer itself — Tauri's updater signs the `.exe` with minisign, producing `.exe` + `.exe.sig` (no separate `.nsis.zip`). The published `latest.json` manifest is produced by the release tooling, not by the Tauri CLI. Manual installer downloads are not checked by the in-app updater; use the official Releases page, compare the SHA-256 checksum when the release publishes one, and treat Windows SmartScreen separately.

### Validation pending

The installer / updater / preservation end-to-end validation is **not complete** for 0.1.0. In particular, the following are release-acceptance requirements that have not yet been confirmed on a published, signed release:

- update check → download → signature verification of the signed `.exe` updater package → overwrite install → restart;
- rejection of an unsigned or tampered update package;
- preservation of settings, projects, and annotations across an overwrite install and a normal uninstall (including the custom uninstaller's removal behavior);
- clean-machine installation: per-user NSIS install without administrator rights and the WebView2 online-bootstrapper path;
- clean-machine LabChart `.adicht` import through the bundled ADI SDK;
- final asset presence (installer, `.exe.sig`, `latest.json`, checksum) and SmartScreen observation on the published binary.

Until a future revision of this page states these are verified, treat the unverified flows as implemented or intended, not release-accepted, and keep backups of important recordings, projects, and annotation files. See [Updating TRUE](updates.md) for the intended flows and [Security and trust](security.md) for the signature model.

### Bundled runtime components (planned)

- The ADInstruments Simple Data File SDK runtime DLL (`ADIDatIOWin64.dll`) is planned to be bundled with the installer, together with the vendor's license text. Redistribution is license-cleared for that exact DLL build (verified against the ADInstruments-signed SDK installer and its `License.rtf`); LabChart `.adicht` support is therefore intended to work on a clean machine. **Clean-machine `.adicht` import is still an acceptance gate — end-to-end validation pending.**
- Approved own sleep and sigh ONNX models and the ONNX Runtime are planned to be bundled with their notices. The ONNX Runtime build provenance is unresolved and still needs verification before release.
- The HRV R-peak ONNX model remains **excluded** from this release.

### Known limitations planned for 0.1.0

- The updater UI is implemented, but published-release update E2E, bad-signature rejection, and overwrite/uninstall preservation have not passed acceptance testing.
- Clean-machine LabChart `.adicht` opening is planned via the bundled SDK DLL, but its end-to-end test is still pending (see above).
- Optional ONNX-based analyses depend on the bundled ONNX Runtime and model files; availability varies by analysis — check the release assets.

### Assets planned for the release

| Asset | Purpose |
|---|---|
| `.exe` | Windows installer (NSIS, custom script). Also the updater package — the file the in-app updater is designed to download, verify, and install |
| `.exe.sig` | Minisign signature for the installer/updater package (produced by Tauri's `createUpdaterArtifacts`) |
| `latest.json` | Automatic-update manifest, produced by the release tooling (not by the Tauri CLI) |
| Checksum file | Planned SHA-256 integrity verification for downloaded assets |

There is **no** separate `.nsis.zip` updater artifact.

When 0.1.0 is published, the authoritative, version-specific notes will appear on the [GitHub Releases page](https://github.com/BuTrue/TRUE/releases).
