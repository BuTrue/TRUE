# Security and trust in TRUE

**Status: TRUE 0.2.0 is published.** The published-release 0.1.0 update and upgrade/uninstall data-preservation flows passed end-to-end testing on 2026-12-09. A genuine 0.1.0 → 0.2.0 upgrade, a 0.2.0 overwrite/uninstall run, and clean-machine installation remain pending; statements about those unvalidated flows describe the release design, not verified behavior.

This page explains what TRUE does with your data, where its installers and updates come from, and how updates are verified. See [Updating TRUE](updates.md) for the update flow itself.

## Local processing and network access

TRUE is a local analysis workspace. All signal processing, detection, scoring, and HRV/sleep/respiration/lick analysis run on your machine. There is no account, no telemetry, and no upload of recordings, annotations, or analysis results.

The only intended network activity is release-related:

- **Update checks and update downloads** contact one of TRUE's two official release channels (GitHub or Gitee) over HTTPS.
- **WebView2 bootstrap** — if the Microsoft Edge WebView2 Runtime is missing (possible on Windows 10), the installer runs Microsoft's online bootstrapper, which downloads the runtime from Microsoft. The 0.2.0 installer does not embed an offline copy of WebView2.

Apart from those, TRUE does not initiate connections. This is a design statement about intended behavior; it is not a certification, and no compliance standard is claimed.

## Where to download TRUE

Download installers and updates **only** from an official release page over HTTPS:

- GitHub: `https://github.com/BuTrue/TRUE/releases`
- Gitee: `https://gitee.com/MeRanSeTi/TRUE/releases`

Do not use mirrors, third-party download sites, or files sent by other people. Do not disable Windows SmartScreen to get past a warning; review the warning and the download source instead.

## Two different signatures

Windows and TRUE verify two different things. A warning from one does not mean the other failed.

| Check | What it verifies | When it runs | If it fails |
|---|---|---|---|
| Windows SmartScreen / Authenticode | Publisher identity and reputation of the installer, based on a Windows code-signing certificate | When you run the `.exe` installer | Windows may show **Unknown publisher** or **Windows protected your PC**; you decide whether to trust the file |
| TRUE update signature (minisign, via the Tauri updater) | That the update package (the signed NSIS installer, `.exe` with its `.sig`) was signed with TRUE's update key and was not altered after signing | Before TRUE installs an in-app update | TRUE is designed to refuse the update and report an error |

Key points:

- **The 0.2.0 installer is not Authenticode-signed.** Buying a commercial code-signing certificate is outside the 0.2.0 scope, so Windows SmartScreen may warn about an unknown publisher. This is expected for 0.2.0 and does not mean the file is corrupt.
- **The updater signature check is implemented and separate.** The update package (the NSIS installer itself, `.exe`) carries a minisign signature (`.exe.sig`) that the updater is designed to verify against the public key shipped inside TRUE before installation. An unsigned Windows installer does not remove the updater-signature check.
- The minisign signature signs the updater installer package; it does not give Windows a publisher identity and does not remove SmartScreen warnings on the installer. SmartScreen and the updater signature solve different problems.
- Manual installer downloads are not checked by the in-app updater. That is why downloads should come only from an official release page (GitHub or Gitee), and why checksum verification (below) matters.
- **Verification status:** the updater's signature-rejection path (unsigned or tampered update must be refused) is part of the pending end-to-end release validation. Until the release notes state it is verified, treat it as designed behavior.

## Verifying a downloaded file with a checksum

When a release publishes a checksum file, compare the downloaded file's SHA-256 with the published value before running it. On Windows (PowerShell), with a generic example filename:

```powershell
Get-FileHash .\TRUE-Setup.exe -Algorithm SHA256
```

Compare the printed hash with the value published on the same release. Use the exact filename of the asset you downloaded.

What this does and does not do:

- A **match** confirms the download is byte-identical to the published asset (no corruption, no truncated download).
- A checksum is **not** a publisher-identity check. If you downloaded the file and its checksum from the same untrusted mirror, the checksum adds no trust. Get both from an official release page.
- A checksum cannot protect you from a compromised official release; the signature mechanisms above are the tamper-evidence layer for updates.

## Validation status

The table separates facts verified in the current source and configuration from release-design claims that still need end-to-end validation.

| Claim | Status |
|---|---|
| Analysis runs locally; no telemetry or upload path is present | **Verified** in the 0.2.0 source tree and configuration |
| App content is restricted by a content security policy | **Verified** in the Tauri configuration |
| Update checks and downloads use an official release channel (GitHub or Gitee) over HTTPS | Implemented; passed end-to-end on 0.1.0 (2026-12-09); 0.2.6 dual-channel live run verified on both channels |
| The minisign signature is checked before install, and an invalid signature is rejected | Implemented; bad-signature rejection verified on 0.1.0 (2026-12-09) |
| Per-user NSIS install is designed to work without administrator rights (custom NSIS script, expected under `Programs\TRUE`) | Release design; clean-machine validation pending |
| Normal uninstall removes the app and is designed to leave user data in place (the custom uninstaller has no "Delete app data" option; settings/projects/annotations preserved) | Verified byte-for-byte on 0.1.0 (2026-12-09); 0.2.0 run pending |
| The unsigned installer may trigger a SmartScreen unknown-publisher warning | Expected; must be observed on the published binary |
| Checksum and `.sig` assets are present in each release | Verified on the published 0.1.0 assets; re-verify on the published release page for each release |
| ADInstruments SDK DLL (`ADIDatIOWin64.dll`) bundled with the vendor license; redistribution license-cleared for that exact DLL build | License verified against the ADInstruments-signed SDK installer and `License.rtf`; clean-machine `.adicht` end-to-end test pending |
| Approved own sleep/sigh ONNX models and ONNX Runtime bundled with notices | Bundled; ONNX Runtime byte-level provenance/license verified (official PyPI CPU wheel, hash-identical DLL, MIT notices preserved); asset presence verified; clean-machine runtime behavior pending |

## Data and privacy boundaries

| Data | Where it lives | Shared? |
|---|---|---|
| Source recordings | Wherever you keep them; opened in place, never copied into the install folder | Never uploaded |
| Settings and preferences | Per-user Windows application-data folders | Local only |
| Projects (`.sl`) and autosave drafts | Where you save projects; autosave in application data or next to the source | Local only |
| Annotation and score sidecars (`*.hrv_anno.json`, `*_behavior.xlsx`, `*.db3`, `.deepsleep`) | Next to the source recording | Local only |
| Exports (CSV, JSON, XLSX, PDF, Parquet, PNG) | Written only to the location you choose in a save dialog | Local only |
| Logs | Per-user application-data folder | Local only; never sent automatically |

Notes:

- Logs can contain **file paths and recording filenames** (the log directory records daily `true.log` files under the per-user application-data folder). Review them before sharing, and remove or redact those if you attach any log lines to an issue.
- The desktop application writes local log files. It does not install a crash-report hook, so it does not promise stack-trace crash dumps; if the application stops unexpectedly, the logs are the primary local diagnostic. Any crash-dump support that may be added later would still stay on the device.
- Your recordings, annotations, and analysis results leave your device only if you explicitly share them (for example, by attaching a file to an issue or sending it to someone). The update check/downloads and the WebView2 bootstrapper still make the network requests described above.

## Reporting a vulnerability

Please report security vulnerabilities **privately** through this repository's **Security** tab → **Report a vulnerability** (GitHub private vulnerability reporting). Do not post vulnerability details, proof-of-concept files, or affected data in a public issue.

No response-time commitment is made at this time.

## Related documentation

- [Updating TRUE](updates.md): update checks, signatures, installation, and preservation behavior.
- [Data and privacy](data-and-privacy.md): data locations, project file format, backups, and what an update check sends to the selected update provider.
- [Troubleshooting](troubleshooting.md): SmartScreen, WebView2, signature errors, logs, and `.adicht` support.
- [FAQ](faq.md): short answers about updates, privacy, and support.
- [Release notes](release-notes.md): published scope and pending validation.
- [README](../README.md): download, install, and release-asset overview.
