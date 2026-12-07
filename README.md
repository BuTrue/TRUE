<p align="center">
  <img src="assets/true-banner.svg" alt="TRUE: a local-first Windows workspace for ECG and HRV, respiration, sleep, and drinking (lick) analysis" width="1200">
</p>

# TRUE

**A local-first Windows workspace for ECG / HRV, respiration, sleep, and drinking (lick) analysis.**

TRUE brings multi-channel waveform review, domain-specific detection and analysis, annotation, and export into one desktop application. Analysis runs on your machine: no account, no cloud workspace, and no analytics or telemetry client.

This repository is the public release channel for the Windows application. It contains installers, update metadata, and user documentation. The application source code, model training data, and internal build configuration are not published here.

> **Release status: TRUE 0.1.0 is upcoming and has not been published.** The application and update interface are implemented, but release acceptance is not complete. End-to-end update on a published signed build, rejection of unsigned or tampered update packages, overwrite/uninstall data preservation, and clean-machine LabChart `.adicht` import are still pending. Statements in this README describe intended 0.1.0 behavior unless marked otherwise. Back up important recordings, projects, and annotation files before upgrading. See [Release notes](docs/release-notes.md) for the planned scope and pending validation.

**Quick links:** [Releases](https://github.com/BuTrue/TRUE/releases) · [Install](#install) · [Release status](#release-status) · [Documentation](#documentation) · [Data and privacy](#data-and-privacy) · [Support](#support)

## Why TRUE

- **One workspace, four domains.** ECG / HRV, respiration, sleep, and drinking (lick) recordings share a common waveform, annotation, project, and export workflow.
- **Local by design.** Detection, scoring, metrics, annotation, and export run on your machine. An internet connection is needed only for update checks and, on some machines, the first install.
- **Built for review, not just numbers.** Zoom, pan, selections, overlays, manual peak and noise editing, behavior annotations, sleep staging, hypnograms, and lick rasters stay close to the signal.
- **Laboratory formats and companion files.** Open LabChart, EDF/BDF, emka, text, and NumPy inputs, and keep behavior, sleep-score, and annotation files beside the source recording.
- **Reproducible outputs.** Export tables, reports, per-beat data, waveforms, and figures from saved analysis state and explicit settings.

## Analysis domains

| Domain | Typical recordings | Main capabilities |
|---|---|---|
| **ECG / HRV** | LabChart `.adicht` (planned bundled SDK runtime), EDF/BDF, NumPy `.npy`, text waveforms | Multi-channel review; R-peak detection with the built-in detector, or with an ONNX model when compatible model files are supplied; manual peak and noise editing; time-domain, frequency-domain, and nonlinear HRV metrics; phase and long-term analysis; report and per-beat exports |
| **Respiration** | Text/CSV/TSV/DAT, emka `.mkt`, LabChart `.adicht` | Breath detection; per-breath and summary metrics; behavior annotations from companion workbooks; spectrum and signal-quality views; sigh, pause, and sniff event review; crop and export |
| **Sleep** | EDF/BDF EEG/EMG; same-name `.db3` scores; `.deepsleep` annotations | Manual sleep scoring; threshold-based staging; optional ONNX staging; hypnogram; agreement statistics against DB3 scores |
| **Drinking (lick)** | LabChart `.adicht` | Lick detection; burst and microstructure metrics; single- and dual-bottle analysis; Laser on/off comparison; lick raster and group comparison tools |

## Shared workflow

- Multi-channel waveform review with zoom, pan, selections, overlays, and copy of selections as SVG or TSV.
- Analysis settings, model selection, batch directory processing, crop/export, task progress and cancellation, and local logs.
- Annotation tools for ECG peaks and noise, respiration behavior, sleep stages, and peak-review workflows.
- Project files (`.sl`) that group open recordings, view state, model choices, settings overrides, and unsaved annotation edits. Autosave drafts (`.hmu`) provide recovery for unsaved project state.
- Domain-dependent exports, including CSV, JSON, XLSX, PDF, per-beat Parquet, waveform PNG, and per-breath tables.

## Supported files and runtimes

| Input | Notes |
|---|---|
| LabChart `.adicht` | Intended through the bundled ADInstruments SDK runtime; clean-machine verification is pending. Multi-segment files can contain several records. |
| EDF / EDF+ / BDF | Multichannel recordings, typically sleep. EDF is 16-bit; BDF is 24-bit. |
| emka `.mkt` | Typically respiration; usually paired with emka text exports. |
| Text `.txt`, `.csv`, `.tsv`, `.dat` | Generic waveforms and respiration. UTF-8 is preferred; text files may fall back to GBK. A time column can supply the sample rate. |
| NumPy `.npy` | One-dimensional numeric arrays. The file does not carry a sample rate, so TRUE defaults to 1000 Hz and shows a warning. Convert to a format that carries a rate if 1000 Hz is wrong. |
| TRUE project `.sl` | Project state. References source recordings; does not embed waveform samples. |

Companion files include `<stem>_behavior.xlsx` (respiration behavior), `<stem>_sleep.xlsx` (sleep scoring), `<stem>.db3` or `<stem> scores.db3` (SleepSign scores), `.deepsleep` (sleep annotations), `*.hrv_anno.json` (HRV peak and noise sidecars), and `.hmu` autosave drafts. Keep respiration behavior workbooks, HRV sidecars, and autosave drafts next to the source recording and preserve the base name so TRUE can find them. Sleep scoring files can live wherever you open or save them; a same-name `.db3` or `.deepsleep` next to the recording may be offered for loading.

**LabChart `.adicht` status.** Reading `.adicht` files depends on the ADInstruments data-file SDK. The planned 0.1.0 package is intended to include the license-cleared ADInstruments SDK runtime and its notices, so a clean machine is intended to open `.adicht` files without a separate LabChart installation. **Clean-machine end-to-end verification is still pending.** Treat bundled `.adicht` support as intended rather than verified, and do not substitute a DLL from an unofficial source.

**Optional model-based analyses.** Core detection and threshold-based analyses work without ONNX. The planned 0.1.0 package is intended to include the ONNX Runtime and the approved sleep and sigh models, so those analyses can run without a separate ONNX installation. The ONNX Runtime build's official artifact provenance is still unresolved and must be verified before release. The HRV R-peak ONNX model is not included; the built-in R-peak detector remains available. Other optional models may require additional files. See the [release notes](docs/release-notes.md) for the planned asset list.

## Windows requirements

- Windows 10 or Windows 11, 64-bit (x64). The first release targets x64; Windows ARM64 builds are not provided.
- Microsoft Edge WebView2 Runtime. Windows 11 normally includes it; Windows 10 may not. The installer is intended to download it when missing, so the first install needs internet on a machine without WebView2. On an offline machine, install the Microsoft Evergreen WebView2 Runtime first.
- An internet connection for update checks and for the first install if WebView2 must be downloaded.
- The main window has a minimum size of 1080 × 680; a display at least that large is recommended.
- Enough disk space for the installer, local caches, logs, and the exports you create. Recording size and channel count determine memory use.

Very large recordings may be loaded as a bounded working window for interactive review. The status bar reports the interval that is actually loaded, and long-recording analysis options can stream from disk where supported. No separate Python installation or account is required.

## Install

TRUE 0.1.0 is not published yet. When it is:

1. Open the [Releases page](https://github.com/BuTrue/TRUE/releases) and select the 0.1.0 release.
2. Download the installer asset. The expected name is `TRUE_<version>_x64-setup.exe`, for example `TRUE_0.1.0_x64-setup.exe`.
3. If the release publishes a SHA-256 checksum, verify the download before running it. In PowerShell, with the actual asset filename:

   ```powershell
   Get-FileHash .\TRUE_0.1.0_x64-setup.exe -Algorithm SHA256
   ```

   A match confirms that the file is byte-identical to the published asset. It verifies integrity, not publisher identity.
4. Run the installer and follow the prompts. The custom NSIS installer is intended to install for the current user under `%LOCALAPPDATA%\Programs\TRUE`; administrator rights are not expected.
5. Launch TRUE from the Start menu.

Only the `.exe` is needed for a manual install. The `.exe.sig` and `latest.json` assets are used by the in-app updater and are not run manually. There is no separate `.nsis.zip` updater package: the updater downloads, verifies, and installs the signed `.exe` itself.

The planned 0.1.0 installer is not Authenticode-signed, so Windows SmartScreen may warn about an unknown publisher. Review the publisher information, confirm that the download came from this repository, and continue only if you trust the source. Do not disable SmartScreen globally to install TRUE. The updater uses a separate minisign signature (`.exe.sig`) that TRUE checks before installing an update. See [Security and trust](docs/security.md) for the signature model.

## First launch

1. Launch TRUE from the Start menu. The first interface language is Simplified Chinese. To switch to English, open **Tools > Settings… > General > Language** and choose **English**. The shell is translated, but some analysis panels still show Chinese labels in this release.
2. Open a recording with **Open Recording** (`Ctrl+O`), drag a file into the window, or use **Recent** (the last 10 files). Open an existing project (`.sl`) with **File > Open Project…** (`Ctrl+Shift+O`).
3. Confirm the analysis domain. TRUE selects a default from the file type:

| File type | Default analysis domain |
|---|---|
| `.txt`, `.csv`, `.tsv`, `.dat`, `.mkt` | Respiration |
| `.edf`, `.bdf` | Sleep |
| `.adicht` | Keeps the current domain; ECG and drinking share this file type, so TRUE does not guess between them |
| Other formats | Keeps the current domain |

4. Run the analysis with the domain's **Run** action or `F5`. Progress appears in the sidebar and status bar; long analyses can be cancelled.
5. Review the waveform, metrics, charts, and annotation panels. Export results where needed; exports are written only to the location you choose.
6. Adjust language, theme, analysis parameters, models, annotation options, autosave, and storage in Settings.

For multi-channel recordings, TRUE may ask which channels to load before analysis. The analysis channel and displayed channels are separate; changing the loaded channels can reload the recording and mark the previous result stale. See the [user guide](docs/user-guide.md) for channel, segment, and viewport behavior.

## Release status

TRUE 0.1.0 has not been published. This table separates what is implemented in the 0.1.0 application from what has completed release acceptance.

| Area | Status |
|---|---|
| Four-domain analysis workspace, annotation, projects, and exports | Implemented; behavior is documented in this repository for 0.1.0 |
| Per-user NSIS installer and WebView2 bootstrapper | Configured; installer not yet published or verified |
| Update interface: startup check, manual check from About TRUE and Update Settings, download progress, signature check, install, relaunch | Implemented |
| Update end-to-end on a published, signed release | Pending |
| Rejection of an unsigned or tampered update package | Pending verification |
| Settings, projects, and annotations across overwrite install and normal uninstall | Intended; end-to-end preservation testing pending |
| Bundled ADInstruments SDK and clean-machine `.adicht` import | Planned; clean-machine end-to-end testing pending |
| Authenticode publisher signing | Not planned for 0.1.0; SmartScreen warning possible |

The pending items are release-acceptance gates, not optional polish. Until the [release notes](docs/release-notes.md) and [Updates](docs/updates.md) page record them as verified, treat them as intended behavior and keep backups.

## Updates

The implemented update interface is designed to check this repository at startup and on demand from **About TRUE** and **Update Settings**. When a newer release is available, TRUE shows the version and release notes, downloads the signed installer only after you choose to continue, displays progress, verifies the `.exe.sig` signature before installation, installs over the current version, and relaunches TRUE once.

The published-release end-to-end path has not been verified. Signature rejection, download interruption, install failure, and relaunch behavior still require acceptance testing on a published, signed release. The application is designed to refuse an update whose signature does not verify; do not bypass a signature error.

An overwrite installation is intended to replace application files without deleting your settings, projects, or annotations. The custom NSIS uninstaller has no "Delete app data" option; uninstalling is intended to remove the application while leaving user data in place. These preservation behaviors are acceptance requirements and have not completed end-to-end testing. Save open work before starting an update; autosave is not a substitute for saving. Keep backups of important files. See [Updates](docs/updates.md) and [Data and privacy](docs/data-and-privacy.md) for the intended flows and backup guidance.

## Data and privacy

TRUE processes recordings locally. It does not require an account, does not upload recordings or analysis results, and does not include an analytics or telemetry reporting client. The only intended application-initiated network access is the update check and, if you accept an update, the update download from this repository's GitHub Releases. An update check requests the public `latest.json` manifest over HTTPS and does not include recordings, annotations, project contents, settings, logs, or local file names; GitHub receives ordinary request metadata such as IP address, time, requested URL, and user agent. The installer may download the WebView2 Runtime from Microsoft if it is missing.

| Data | Where it lives | Notes |
|---|---|---|
| Settings, model metadata, update preferences, project keyring | Per-user Windows application-data folder (`%APPDATA%\com.truehrv.desktop`) | Local only. The keyring holds key material for sealed projects; treat it as sensitive. |
| Projects (`.sl`) and autosave drafts (`.hmu`) | Where you save projects; autosave drafts beside the source or in the application-data folder | Reference source recordings rather than storing waveform samples. New saves are sealed at rest with AES-256-GCM; the keyring is protected with Windows DPAPI for the current Windows user. |
| Annotation and score files | Next to the source recording and inside projects | `*_behavior.xlsx`, `*_sleep.xlsx`, `*.hrv_anno.json`, `.db3`, and `.deepsleep` files. These companion files are not encrypted by TRUE. Keep them with the recording when moving data. |
| Caches | Beside the source recording by default, or a configured cache folder | Derived analysis output. A `.hrvcache` folder can be deleted and rebuilt. |
| Logs | Per-user local application-data folder (`%LOCALAPPDATA%\TRUE\logs`) | Local only. They may contain file paths and recording names; review them before sharing. |
| Exports | Where you save them | CSV, JSON, XLSX, PDF, Parquet, PNG, and other formats. |

Recordings are opened in place; TRUE does not copy them into the installation folder. If you move or rename a source recording, keep its companion files with it and use the same base name so they can be discovered again. Do not store the only copy of important work inside the installation folder.

New project saves and autosave drafts are sealed for the Windows user profile that created them; older plaintext projects can still be opened and are written back in the sealed format on the next save. A sealed project copied to another Windows account or machine may not open because the keyring may not decrypt there. Before moving a project, read [Data and privacy](docs/data-and-privacy.md) and keep an independent backup of the source recordings and annotations. Upgrade and uninstall preservation is intended but not yet verified; back up important data before upgrading.

## Security and trust

| Check | What it verifies | When it runs |
|---|---|---|
| Windows SmartScreen / Authenticode | Publisher identity and reputation, based on a Windows code-signing certificate | When you run the installer |
| TRUE update signature (minisign, `.exe.sig`) | That the update package was signed with TRUE's update key and was not altered after signing | Before TRUE installs an in-app update |
| SHA-256 checksum | That a download is byte-identical to the published file | When you choose to verify a manual download |

The planned 0.1.0 installer is not Authenticode-signed, so Windows may show **Unknown publisher** or **Windows protected your PC**. The update signature is separate: an unsigned Windows installer does not remove the in-app update-signature check. A checksum detects a corrupted download; it is not a publisher identity check. Manual installer downloads do not pass through the in-app updater's signature check, so download only from this repository's Releases page and compare the checksum when one is published. Do not disable SmartScreen globally or bypass a signature-verification error. See [Security and trust](docs/security.md) for details.

For security vulnerabilities, use the repository's **Security** tab and private vulnerability reporting instead of a public issue. Do not post vulnerability details, proof-of-concept files, or affected data publicly. See the [security policy](SECURITY.md).

## Release assets

A completed release is intended to publish the following assets on the GitHub Releases page:

| Asset | Purpose |
|---|---|
| `TRUE_<version>_x64-setup.exe` | Windows NSIS installer. The in-app updater downloads this same file and verifies its signature. |
| `TRUE_<version>_x64-setup.exe.sig` | Minisign signature for the installer/updater package. It is not a separate installer and is not run manually. |
| `latest.json` | Automatic-update manifest, generated by the release tooling. |
| SHA-256 checksum file | Integrity verification for downloaded assets. |

There is no separate `.nsis.zip` updater artifact. Asset names follow the release version; use the files attached to the release rather than constructing URLs manually. The release description may contain version-specific notes and known limitations.

GitHub may generate source archives for the release tag. This repository does not contain the application source; use the installer and updater assets for installation.

## Documentation

| Document | What it covers |
|---|---|
| [Getting started](docs/getting-started.md) | Install TRUE, open a first recording, and run a basic analysis. |
| [User guide](docs/user-guide.md) | Analysis domains, waveform controls, settings, annotations, projects, and exports. |
| [Updates](docs/updates.md) | Update checks, signatures, overwrite installation, and backup guidance. |
| [Troubleshooting](docs/troubleshooting.md) | Common errors, WebView2, ADInstruments SDK, ONNX Runtime, logs, and export issues. |
| [Data and privacy](docs/data-and-privacy.md) | Data locations, companion files, projects, encryption, backups, and uninstall behavior. |
| [FAQ](docs/faq.md) | Short answers to common questions and current limitations. |
| [Release notes](docs/release-notes.md) | Planned 0.1.0 scope, pending validation, and known limitations. |
| [Security and trust](docs/security.md) | Local processing, signatures, checksum verification, and vulnerability reporting. |
| [Published releases](https://github.com/BuTrue/TRUE/releases) | Published assets and version-specific release notes. |

## Support

Use the [issue tracker](https://github.com/BuTrue/TRUE/issues) for release and installation problems. Include the TRUE version, Windows version, steps to reproduce, and the exact error text. Do not post confidential recordings, personal data, credentials, license files, private configuration, or other sensitive files. Describe the problem or attach a minimal synthetic example instead. For security vulnerabilities, use the **Security** tab and private vulnerability reporting instead of a public issue.

**Supported here**

- Installation, update, and release problems for the published Windows x64 build.
- Reproducible application errors with steps, the TRUE version, the Windows version, and the exact error text.
- Corrections and clarifications to the public documentation.

**Not supported here**

- Building TRUE from source or obtaining the private source code.
- Model training, custom model development, or custom integrations.
- macOS and Linux builds.
- Clinical interpretation, diagnosis, or treatment advice.

**Known limitations for 0.1.0**

- LabChart `.adicht` support is planned to use the license-cleared ADInstruments SDK runtime in the package; clean-machine end-to-end verification is still pending.
- Optional ONNX analyses outside the bundled sleep and sigh models may require additional model files; the HRV R-peak ONNX model is not included, and the built-in R-peak detector remains available.
- The planned first-release installer is not Authenticode-signed and may trigger Windows SmartScreen.
- The update flow, signature rejection, and overwrite/uninstall preservation paths have not completed end-to-end acceptance testing.
- Automatic rollback is not promised; keep backups and earlier installers if you may need to return to an earlier version.
- Some analysis panels still show Chinese labels in this release.
- Sealed projects depend on the Windows-user keyring; losing it can make sealed projects and autosaves unreadable.

TRUE is a signal-analysis workspace for research and laboratory data. It reports computational measurements; it does not provide automated diagnosis or replace clinical judgment.

## License

TRUE is proprietary software. All rights reserved. This repository distributes installers and documentation only. No source license is granted by this repository. Third-party components, including the ADInstruments SDK runtime, retain their own licenses; the planned package is intended to include the required third-party notices.
