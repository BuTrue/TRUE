# Frequently asked questions

**Status: 10 December 2026.** Storage paths and the current project-file format below were checked against the TRUE 0.2.0 application source. The published-release 0.1.0 install, update, and preservation path passed end-to-end testing on 2026-12-09; a genuine 0.1.0 → 0.2.0 upgrade and a 0.2.0 overwrite/uninstall run remain pending. Keep backups.

For details, see [Data and privacy](data-and-privacy.md), [Updating TRUE](updates.md), [Troubleshooting](troubleshooting.md), [Security and trust](security.md), and the [README](../README.md).

## About TRUE

### What is TRUE?

TRUE is a Windows desktop workspace for analyzing physiological recordings across four domains: ECG / HRV, respiration, sleep, and drinking (lick). It combines multi-channel waveform review, domain-specific detection and analysis, annotation, and export. All analysis runs locally. See the [README](../README.md) for the feature overview.

### Does TRUE need an internet connection?

No for analysis. Detection, scoring, metrics, annotation, and export run locally. An internet connection is needed for update checks and updates, and for the first install if the Microsoft Edge WebView2 Runtime must be downloaded.

### Does TRUE require an account?

No. TRUE has no sign-in, no cloud workspace, and no account-based sync.

### Which Windows versions are supported?

Windows 10 and Windows 11, 64-bit (x64). The 0.2.0 release does not target macOS, Linux, or Windows ARM64.

### Is TRUE a medical device?

No. TRUE is a signal-analysis workspace for research and laboratory data. It reports computational measurements and does not provide diagnosis or treatment advice.

### How does TRUE perform?

Model inference runs locally. The application provides configurable CPU thread counts, LOD caching, bounded memory, task cancellation, streaming reads, metadata caching, and parallel LOD construction to keep long recordings and multichannel data usable. Performance depends on recording size, channel count, and hardware; this documentation does not claim unverified speedup factors.

## Files and formats

### Which recording formats can I open?

| Format | Support | Notes |
|---|---|---|
| LabChart `.adicht` | Bundled ADI SDK; clean-machine verification pending | The 0.2.0 package includes a hash-matched ADI SDK DLL and its third-party notice. Clean-machine behavior is pending verification. If the installer's SDK DLL is missing or fails to load, reinstall the official installer; do not substitute a DLL from another source. |
| emka `.mkt` | Supported | Typically used for respiration. |
| EDF / EDF+ / BDF | Supported | Multichannel recordings, typically sleep. EDF is 16-bit; BDF is 24-bit. |
| NumPy `.npy` | Supported with limits | Numeric arrays only. The file carries no sample rate; see below. |
| Text `.txt`, `.csv`, `.tsv`, `.dat` | Supported | UTF-8 is preferred, with a GBK fallback for text files. |
| `.sl` | TRUE project | References source recordings; does not embed waveform samples. |
| `*.hrv_anno.json` | HRV annotation sidecar | Holds corrected peaks, noise regions, and selection metadata. |
| `.db3`, `.deepsleep` | Sleep scoring files | SleepSign DB3 scores and Hypnos `.deepsleep` annotations. |
| XLSX / XLS / ODS | Behavior or sleep workbooks | Imported as workbooks; behavior edits are written as XLSX. |

### Are the ADI SDK, models, and ONNX Runtime included?

The 0.2.0 package includes a hash-matched ADI SDK DLL with its third-party notice, approved TRUE sleep/sigh model files, and the ONNX Runtime DLL and notices. The ONNX Runtime DLL's byte-level provenance and license are verified (SHA-256-identical to the DLL in the official PyPI CPU wheel `onnxruntime-1.26.0`, MIT notices preserved). Clean-machine behavior has not completed end-to-end verification. The HRV R-peak ONNX model is excluded from this release.

If an analysis cannot find a required model or runtime, TRUE reports an error. It does not download models automatically.

### Why won't my `.adicht` file open?

`.adicht` is a proprietary LabChart format. TRUE reads it through the ADInstruments `ADIDatIOWin64.dll`. The 0.2.0 release includes a specific hash-matched DLL with its notice, but this path has not completed clean-machine end-to-end testing. A separate LabChart installation is not intended to be required.

If your build still cannot open `.adicht`:

1. Confirm you are on 64-bit Windows and that the installer's 64-bit DLL is present.
2. Reinstall the official TRUE installer over the current installation to restore missing or damaged SDK files.
3. Check whether security software quarantined or blocked `ADIDatIOWin64.dll`. If it did, allow the official installer and reinstall.
4. If `TRUEHRV_ADICHT_DLL` is set on the machine, clear it and restart TRUE so the installer's copy is used. The override is a diagnostics option, not the normal path.
5. Check the logs for a missing-DLL, load-failure, or SDK-path error.

Do not replace the installer's DLL with a copy from another LabChart installation, a third-party site, or an older build. See [Troubleshooting](troubleshooting.md#labchart-adicht-support).

### Why does my `.npy` file show the wrong time axis?

A NumPy `.npy` file does not carry a sample rate. TRUE assumes 1000 Hz when no rate is supplied and shows a warning. The 0.2.0 open dialog does not provide a sample-rate field.

If the real rate is not 1000 Hz, convert the data to a format that carries a sample rate, such as a text table with a time column or an EDF/BDF file, before opening it. Do not rely on the default for timing-sensitive analysis.

Supported `.npy` content is limited to numeric 1-D arrays, or 2-D arrays where TRUE can take the signal column. Structured or object dtypes, Fortran-order arrays, zero-dimensional arrays, and more than two dimensions are rejected.

### Can I open `.npz` files?

No. A `.npz` file is a zip container. Save the array as a plain `.npy` file first.

### Can I open behavior annotation workbooks?

Yes. TRUE imports behavior annotations from XLSX, XLS, and ODS workbooks. When you save behavior edits, TRUE writes XLSX:

- If a same-name `.xlsx` workbook exists next to the recording, TRUE reuses it.
- Otherwise TRUE creates `<stem>_behavior.xlsx`.
- XLS and ODS inputs are read but are not overwritten in their original format.

Back up a workbook before editing if it is the only copy.

### Why did TRUE create files next to my recording?

TRUE writes companion files near the recording by default:

- `*.hrv_anno.json` for HRV peak and noise corrections.
- `<stem>.hmu` for an autosave draft.
- `<stem>[_rN_cM].hrvcache\` for derived analysis caches.
- Behavior workbooks for respiration annotations.

The source recording itself is not modified. If the recording is in a location TRUE treats as protected read-only source storage, TRUE refuses to write these companion files there and reports a read-only source error. Move a working copy to a writable folder, or export to a location you choose.

### Can I delete `.hrvcache` folders?

Yes. They contain derived analysis output and can be rebuilt. Deleting them does not delete the recording, its annotation sidecar, or its project. Windowed caches have no automatic expiry, so manual deletion is also how you reclaim space.

### Can I delete `.hmu` files?

Only if you do not need the unsaved project state they contain. An `.hmu` file is a recovery draft, not a backup. A successful project save normally clears the drafts captured by that save.

### Can I delete `.hrv_anno.json` files?

Only if you have another copy of those annotations, such as an exported file or a project that carries them. TRUE does not regenerate annotation sidecars from the recording.

### Does TRUE modify my source recordings?

TRUE opens source recordings in place and does not rewrite them. It writes companion files and new exports. Crop and export operations create new output files at the locations you choose.

## Projects and annotations

### What is a `.sl` project?

A `.sl` project stores analysis state, tab and view state, model choices, settings overrides, and annotation payloads. It references source recordings by path and a metadata fingerprint; it does not embed waveform samples. Keep the source recordings accessible when you reopen a project.

New project saves are plaintext JSON (the current format since 2026-12-08). Legacy sealed projects can still be opened when the Windows-user keyring is available; saving one writes the current plaintext format after backing up the sealed file as `<name>.sealed-bak-<UTC>`. Plaintext saves are not encrypted by TRUE; use Windows disk encryption if you need encryption at rest.

### What is a `.hmu` autosave?

A `.hmu` file is a recovery draft for unsaved project state. It can live next to the source recording or in the application data folder when no source is associated. New drafts are plaintext JSON; legacy sealed drafts remain readable when the Windows-user keyring is available. It is not a substitute for saving and is not a backup.

### Where are my annotations saved?

| Annotation type | Where it lives |
|---|---|
| HRV peak and noise corrections | `*.hrv_anno.json` next to the recording |
| HRV and lick window review | Review-queue archives in `%APPDATA%\com.truehrv.desktop\annotation\<domain>\` |
| Respiration behavior intervals | Behavior workbook next to the recording |
| Sleep scores | `.db3`, `.deepsleep`, or workbook files you open; exports as CSV, XLSX, or a new DB3 file |
| Project-level annotation payloads | Inside the `.sl` project and its autosave |

Annotation files are not encrypted by TRUE. See [Data and privacy](data-and-privacy.md) for the full map.

### Can I move a project to another computer?

You can move the `.sl` file, but a legacy sealed project may not open under a different Windows account or machine. The project keyring is protected with Windows DPAPI for the current user profile, so copying `project-key.bin` alone may not be enough. New plaintext saves do not depend on the keyring.

To move work safely:

1. Copy the source recordings and their companion files, keeping the same base names.
2. Copy the `.sl` project.
3. Copy the annotation files and export critical results to CSV, XLSX, or JSON as an independent copy.
4. If you need a legacy sealed project itself, keep the original Windows profile and keyring, or test the move on a copy before relying on it.

### Why can't TRUE open my project after I copied it?

Common causes:

- The source recording was moved or renamed, so the project's reference no longer resolves.
- Companion files were not moved with the recording.
- The project keyring is missing or cannot be decrypted under the current Windows account.
- The project was saved by a newer version with a format the older build does not understand.

Do not delete the project or keyring as a first response. Restore a backup and test on a copy.

### Does saving a project embed the recordings?

No. The project references the source recordings; it does not contain the waveform samples. Keep the recordings available.

### Can I undo a save?

There is no general undo for saved projects or annotation files. Some data has versioned backups:

- Review-queue archives keep up to 10 versioned backups under `backups\auto`.
- The project keyring keeps generation backups.
- HRV sidecars, behavior workbooks, and most exports do not have automatic version history.

Keep your own backups of important work.

## Updates and installation

### How do I update TRUE?

See [Updating TRUE](updates.md). The 0.2.0 updater UI is implemented: TRUE checks for updates at startup and through manual checks in **Help > About TRUE** and **Settings > Updates**. When an update is offered, TRUE downloads the package after you choose to continue, verifies its signature, installs over the current version, and restarts. The published-release 0.1.0 path passed end-to-end testing on 2026-12-09; a genuine 0.1.0 → 0.2.0 upgrade remains pending.

### Is automatic update working in 0.2.0?

The updater UI is implemented, and the published-release 0.1.0 update path passed end-to-end testing on 2026-12-09. A genuine 0.1.0 → 0.2.0 in-app upgrade and a 0.2.0 overwrite/uninstall run are still pending. Keep backups, and use manual installation from an official release page (GitHub or Gitee) as the intended fallback.

### What does TRUE send when it checks for updates?

TRUE checks and downloads updates from one of its two official channels (GitHub or Gitee), selected in **Settings > Updates**. The manifests are `https://github.com/BuTrue/TRUE/releases/latest/download/latest.json` (GitHub) and `https://gitee.com/MeRanSeTi/TRUE/raw/update/latest.json` (Gitee, stable), both over HTTPS. The request does not include your recordings, annotations, project contents, settings, logs, or local file names. The selected provider receives ordinary request metadata such as IP address, time, requested URL, and user agent. See [Data and privacy](data-and-privacy.md#what-true-sends-for-update-checks).

### Why does Windows SmartScreen warn about the installer?

The 0.2.0 installer is not Authenticode-signed, so Windows may show **Unknown publisher** or **Windows protected your PC**. This is separate from TRUE's update signature. Confirm the download came from an official release page (GitHub or Gitee), compare the published SHA-256 checksum, and continue only if you trust the source. Do not disable SmartScreen globally. See [Security and trust](security.md).

### Will updating or uninstalling delete my data?

The release is designed so that an overwrite install and a normal uninstall do not remove your settings, projects, recordings, annotations, or exports. Preservation passed byte-for-byte on 0.1.0 on 2026-12-09; a 0.2.0 overwrite/uninstall run remains an acceptance item. Back up important work before upgrading or uninstalling. See [Data and privacy](data-and-privacy.md#install-overwrite-and-uninstall-behavior).

### Where does TRUE install?

The expected per-user installation folder is `%LOCALAPPDATA%\Programs\TRUE`. Administrator rights are not expected. If Windows asks for elevation unexpectedly, stop and re-check the download.

### Does TRUE need administrator rights?

No. TRUE is designed as a per-user installation. An unexpected administrator prompt is a reason to verify the installer source.

### Can I roll back to an earlier version?

TRUE does not promise automatic rollback. Keep backups and an earlier installer if you may need to return to a previous version. Older versions may not read projects saved by a newer version. See [Troubleshooting](troubleshooting.md#repair-reinstall-and-rollback).

## Privacy

### Does TRUE upload my data?

No. Recordings, annotations, projects, analysis results, settings, and logs stay on your machine unless you copy, export, attach, or send them yourself.

### Does TRUE have telemetry?

The 0.2.0 application source contains no analytics, advertising, or telemetry reporting client. ONNX Runtime telemetry is explicitly disabled. The only application-initiated network feature is the update check and update download.

Windows, Microsoft Edge WebView2, GitHub, and other third-party components may make their own network requests under their own terms. This is not a compliance certification.

### Is my data encrypted?

New `.sl` projects and `.hmu` autosaves are plaintext JSON (the current format since 2026-12-08). Legacy sealed files can still be opened when the Windows-user keyring is available. Settings, logs, annotation sidecars, review-queue archives, caches, behavior workbooks, and exports are ordinary local files and are not encrypted by TRUE. Use Windows disk encryption or your laboratory's controls if you need encryption at rest for those files.

### Where are the logs?

`%LOCALAPPDATA%\TRUE\logs`, with daily files named like `true.log.<date>`. Logs are local and are not uploaded automatically. They can contain local file paths, recording names, model identifiers, updater diagnostics, and error details. Review and redact them before sharing. See [Troubleshooting](troubleshooting.md#logs).

### Does uninstall remove all traces?

No. The custom NSIS installer/uninstaller has no delete-application-data option. A normal uninstall is intended to remove the application and shortcuts, not user data. Logs, caches, the WebView2 profile, and the application configuration folder may remain. Remove them manually after backing up anything you need. See [Data and privacy](data-and-privacy.md#removing-local-data).

### Can I use TRUE offline?

Yes for analysis. Update checks and updates need internet access. A first install also needs internet if the WebView2 Runtime is missing and the installer has to download it from Microsoft.

## Troubleshooting and support

### TRUE does not start or shows a blank window

Check WebView2 first, then the logs. See [Troubleshooting](troubleshooting.md#startup-and-relaunch-problems).

### Update checks fail

Check internet access, proxy, VPN, firewall, DNS, and the Windows clock. See [Troubleshooting](troubleshooting.md#network-and-update-check-failures).

### Where do I report a bug?

Open an issue at `https://github.com/BuTrue/TRUE/issues/new/choose`: choose **Bug report** for application problems, **Documentation issue** for corrections, or **Feature request** for suggestions. Include the TRUE version, Windows version, exact error text, and steps to reproduce. Do not post recordings, personal data, credentials, license files, or private configuration; a description, redacted log lines, or a minimal synthetic example is enough.

### Is TRUE open source?

No. The application source code remains private, is not published in this repository, and is not offered through source-code requests or a phased publication plan. This repository distributes documentation, installers, and update metadata only; the 0.2.0 installer and update metadata are published on the Releases page. See the License section of the [README](../README.md#proprietary-license) for the current terms.

### Can I contribute or collaborate?

Yes. The maintainer welcomes problem reports and discussion of model training, adaptation, or integration of existing models. Use [@BuTrue on GitHub](https://github.com/BuTrue), the [Feature request form](https://github.com/BuTrue/TRUE/issues/new/choose), or the public email [BoolTrue@foxmail.com](mailto:BoolTrue@foxmail.com). Use these published channels rather than unprovided contact details.

### Does TRUE support macOS, Linux, or Windows ARM64?

No. The 0.2.0 release targets Windows 10/11 x64 only.

### Where can I find my TRUE version?

Open **Help > About TRUE**. The version is also listed in the release notes and installer asset names.

### What are the known limitations?

- LabChart `.adicht` support depends on the ADI SDK DLL. The 0.2.0 package includes a hash-matched DLL with its notice, but clean-machine end-to-end verification is pending.
- The HRV R-peak model is excluded from this release. Other optional analyses depend on the models and ONNX Runtime included or imported for that build.
- The installer is not Authenticode-signed, so SmartScreen may warn.
- Automatic rollback is not promised.
- The published-release 0.1.0 update path, bad-signature rejection, and upgrade/uninstall data preservation passed on 2026-12-09. A genuine 0.1.0 → 0.2.0 upgrade, a 0.2.0 overwrite/uninstall run, and clean-machine installation remain acceptance items.
