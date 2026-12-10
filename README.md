[English](README.md) | [简体中文](README.zh-CN.md)

<p align="center">
  <a href="https://github.com/BuTrue/TRUE/releases">
    <img src="assets/true-banner.svg" alt="TRUE — a local-first Windows workspace for ECG and HRV, respiration, sleep, and drinking (lick) analysis" width="1200">
  </a>
</p>

<h1 align="center">TRUE</h1>

<p align="center">
  <strong>ECG / HRV · Respiration · Sleep · Drinking (lick)</strong><br>
  <strong>A local-first Windows desktop workspace for physiological signal review and analysis.</strong>
</p>

<p align="center">
  <a href="#release-status"><img src="https://img.shields.io/badge/release-0.2.0-16A34A?style=flat-square" alt="Release 0.2.0"></a>
  <a href="#windows-requirements"><img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows 10/11 x64"></a>
  <a href="#privacy-and-security"><img src="https://img.shields.io/badge/local--first-no%20telemetry-0E7490?style=flat-square" alt="Local-first, no telemetry"></a>
  <a href="#proprietary-license"><img src="https://img.shields.io/badge/license-proprietary-6B7280?style=flat-square" alt="Proprietary license"></a>
</p>

<p align="center">
  <a href="#install"><b>Download for Windows</b></a> &nbsp;·&nbsp;
  <a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
  <a href="#quick-start">Quick start</a> &nbsp;·&nbsp;
  <a href="#four-analysis-domains">Analysis domains</a> &nbsp;·&nbsp;
  <a href="#documentation">Documentation</a> &nbsp;·&nbsp;
  <a href="https://github.com/BuTrue/TRUE/releases">Releases</a>
</p>

> **Release status — TRUE 0.2.0 is published.** The Windows x64 installer, minisign signature, update manifest, and checksums are on the [Releases page](https://github.com/BuTrue/TRUE/releases). The 0.2.0 installer is not Authenticode-signed, so Windows SmartScreen may warn. Several release-acceptance checks are still pending; see [Release status](#release-status) and [Release notes](docs/release-notes.md) before upgrading, and back up important recordings, projects, and annotations.

TRUE brings multi-channel waveform review, domain-specific detection and analysis, annotation, and export into one desktop application. Analysis runs on your machine: no account, no cloud workspace, and no analytics or telemetry client.

This repository is the public release channel for TRUE. It contains user documentation, brand assets, and the published 0.2.0 installer and update metadata on the [Releases page](https://github.com/BuTrue/TRUE/releases). The application source code, model training data, and internal build configuration are not published here.

<a id="screenshots"></a>
## Screenshots

<p align="center">
  <img src="assets/screenshots/workspace-dark.png" alt="TRUE workspace: menu bar, domain switcher, data and analysis sidebar, multi-channel ECG waveform, and results tabs" width="100%">
</p>
<p align="center"><sub>Waveform workspace, dark theme. Demo recording; the interface defaults to Simplified Chinese and offers a partial English shell translation.</sub></p>

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/workspace-light.png" alt="TRUE waveform workspace in light theme" width="100%"></td>
    <td width="50%"><img src="assets/screenshots/settings-dark.png" alt="TRUE settings: theme, accent color, waveform line width, and channel colors" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><sub>Light theme</sub></td>
    <td align="center"><sub>Settings — theme, accent, line width, channel colors</sub></td>
  </tr>
</table>

<a id="why-true"></a>
## Why TRUE

| Design principle | What it means in practice |
|---|---|
| **One workspace, four domains** | ECG / HRV, respiration, sleep, and drinking (lick) recordings share a common waveform, annotation, project, and export workflow. |
| **Local by design** | Detection, scoring, metrics, annotation, and export run on your machine. Internet access is used only for update checks and downloads and, on some machines, the first install. |
| **Built for review, not just numbers** | Zoom, pan, selections, overlays, manual peak and noise editing, behavior annotations, sleep staging, hypnograms, and lick rasters stay close to the signal. |
| **Laboratory formats and companion files** | Open LabChart, EDF/BDF, emka, text, and NumPy inputs, and keep behavior, sleep-score, and annotation files beside the source recording. |
| **Explicit exports** | Export tables, reports, per-beat data, waveforms, and figures from saved analysis state and explicit settings. |

<a id="four-analysis-domains"></a>
## Four analysis domains

| **ECG / HRV**<br><sub>LabChart · EDF/BDF · NumPy · text</sub> | **Respiration**<br><sub>LabChart · emka · text</sub> | **Sleep**<br><sub>EDF/BDF EEG + EMG</sub> | **Drinking (lick)**<br><sub>LabChart</sub> |
|:---|:---|:---|:---|
| Multi-channel ECG review<br>R-peak detection with the built-in detector or an explicitly supplied compatible ONNX model<br>Manual peak and noise editing<br>Time-domain, frequency-domain, and nonlinear HRV metrics<br>Phase and long-term analysis<br>Report and per-beat exports | Breath detection<br>Per-breath and summary metrics<br>Behavior annotations from companion workbooks<br>Spectrum and signal-quality views<br>Sigh, pause, and sniff event review<br>Crop and export | Manual sleep scoring<br>Threshold-based staging<br>Optional ONNX staging<br>Hypnogram<br>Agreement statistics against DB3 scores | Lick detection<br>Burst and microstructure metrics<br>Single- and dual-bottle analysis<br>Laser on/off comparison<br>Lick raster and group comparison tools |

The shared workflow also includes analysis settings, model selection, batch directory processing, crop and export, task progress and cancellation, local logs, and project files (`.sl`) that group open recordings, view state, model choices, settings overrides, and unsaved annotation edits. Autosave drafts (`.hmu`) provide recovery for unsaved project state. See the [User guide](docs/user-guide.md) for workflows, result tabs, and domain-specific limits.

<a id="formats-and-companion-files"></a>
## Formats and companion files

| Input | Typical use | Status and notes |
|---|---|---|
| LabChart `.adicht` | ECG, respiration, drinking | Read through the bundled ADInstruments SDK runtime; clean-machine verification is pending. Multi-segment files can contain several records. |
| EDF / EDF+ / BDF | Sleep and other multichannel recordings | Supported. EDF is 16-bit; BDF is 24-bit. |
| emka `.mkt` | Respiration | Supported; usually paired with emka text exports. |
| Text `.txt`, `.csv`, `.tsv`, `.dat` | Generic waveforms and respiration | Supported. UTF-8 is preferred; text files may fall back to GBK. A time column can supply the sample rate. |
| NumPy `.npy` | One-dimensional numeric arrays | Supported with a limitation: the file does not carry a sample rate, so TRUE defaults to 1000 Hz and shows a warning. Convert to a format that carries a rate if 1000 Hz is wrong. |
| TRUE project `.sl` | Project state | References source recordings; does not embed waveform samples. |

Companion files include `<stem>_behavior.xlsx` (respiration behavior), `<stem>_sleep.xlsx` (sleep scoring), `<stem>.db3` or `<stem> scores.db3` (SleepSign scores), `.deepsleep` (sleep annotations), `*.hrv_anno.json` (HRV peak and noise sidecars), and `.hmu` autosave drafts. Keep respiration behavior workbooks, HRV sidecars, and autosave drafts next to the source recording and preserve the base name so TRUE can find them. Sleep scoring files can live wherever you open or save them; a same-name `.db3` or `.deepsleep` next to the recording may be offered for loading.

**LabChart `.adicht` status.** Reading `.adicht` files depends on the ADInstruments data-file SDK. The 0.2.0 package includes the license-cleared ADInstruments SDK runtime and its notices, so a clean machine should not need a separate LabChart installation to open `.adicht` files. **Clean-machine end-to-end verification is still pending.** Treat bundled `.adicht` support as provided but awaiting clean-machine acceptance, and do not substitute a DLL from an unofficial source.

**Optional model-based analyses.** Core detection and threshold-based analyses work without ONNX. The 0.2.0 package includes the ONNX Runtime and the approved sleep and sigh models, so those analyses can run without a separate ONNX installation. The ONNX Runtime DLL's byte-level provenance and license are verified: the staged DLL is byte-identical to the DLL in the official PyPI CPU wheel `onnxruntime-1.26.0-cp311-cp311-win_amd64.whl`, with the MIT license and third-party notices preserved. Runtime CPU inference and clean-machine acceptance remain pending. The HRV R-peak ONNX model is not included; the built-in R-peak detector remains available. Other optional models may require additional files. See the [Release notes](docs/release-notes.md) for the published asset list.

<a id="windows-requirements"></a>
## Windows requirements

TRUE 0.2.0 targets:

- Windows 10 or Windows 11, 64-bit (x64). Windows ARM64 builds are not provided; macOS and Linux builds are not part of this release.
- Microsoft Edge WebView2 Runtime. Windows 11 normally includes it; Windows 10 may not. The installer is intended to download it when missing, so the first install needs internet on a machine without WebView2. On an offline machine, install the Microsoft Evergreen WebView2 Runtime first.
- An internet connection for update checks and for the first install if WebView2 must be downloaded.
- A display of at least 1080 × 680; a larger display is recommended.
- Enough disk space for the installer, local caches, logs, and the exports you create. Recording size and channel count determine memory use.

Very large recordings may be loaded as a bounded working window for interactive review. The status bar reports the interval that is actually loaded, and long-recording analysis options can stream from disk where supported. No separate Python installation or account is required.

<a id="install"></a>
## Install

<p align="center">
  <a href="https://github.com/BuTrue/TRUE/releases/download/v0.2.0/TRUE_0.2.0_x64-setup.exe">
    <img src="https://img.shields.io/badge/Download-TRUE%200.2.0%20for%20Windows%20x64-0891B2?style=for-the-badge&logo=windows&logoColor=white" alt="Download TRUE 0.2.0 for Windows x64">
  </a>
</p>

TRUE 0.2.0 is published for Windows 10/11 x64.

1. Open the [Releases page](https://github.com/BuTrue/TRUE/releases) and select the 0.2.0 release.
2. Download `TRUE_0.2.0_x64-setup.exe`.
3. Verify the download before running it:

   ```powershell
   Get-FileHash .\TRUE_0.2.0_x64-setup.exe -Algorithm SHA256
   ```

   Compare the result with `SHA256SUMS.txt` in the release assets. A match confirms that the file is byte-identical to the published asset. It verifies integrity, not publisher identity.
4. Run the installer and follow the prompts. The custom NSIS installer installs for the current user under `%LOCALAPPDATA%\Programs\TRUE`; administrator rights are not expected.
5. Launch TRUE from the Start menu.

Only the `.exe` is needed for a manual install. The `.exe.sig` and `latest.json` assets are used by the in-app updater and are not run manually. There is no separate `.nsis.zip` updater package.

The 0.2.0 installer is not Authenticode-signed, so Windows SmartScreen may warn about an unknown publisher. Review the publisher information, confirm that the download came from this repository, and continue only if you trust the source. Do not disable SmartScreen globally to install TRUE. See [Security and trust](docs/security.md) for the signature model.

<a id="quick-start"></a>
## Quick start

After installation, the intended first-session path is:

1. **Launch TRUE.** The first interface language is Simplified Chinese. To switch to English, open **Tools > Settings… > General > Language** and choose **English**. The shell is translated, but some analysis panels still show Chinese labels.
2. **Open a recording.** Use **Open Recording** (`Ctrl+O`), drag a file into the window, or use **Recent**. Open an existing project (`.sl`) with **File > Open Project…** (`Ctrl+Shift+O`).
3. **Confirm the domain and channels.** Text and emka files default to Respiration; EDF/BDF files default to Sleep. `.adicht` keeps the current domain because ECG and drinking share this file type. For sleep, assign both EEG and EMG channels.
4. **Run the analysis.** Use the domain's **Run** action or `F5`. Progress appears in the sidebar and status bar; long analyses can be cancelled.
5. **Review and export.** Inspect the waveform, metrics, charts, and annotation panels. Save projects or annotations where needed, and export results to a location you choose.

For multi-channel recordings, TRUE may ask which channels to load before analysis. The analysis channel and displayed channels are separate; changing the loaded channels can reload the recording and mark the previous result stale. See the [Getting started guide](docs/getting-started.md) and [User guide](docs/user-guide.md) for details.

<a id="whats-new-in-020"></a>
## What's new in 0.2.0

- Sleep-stage quick labels **W / N / R / C**: with a waveform or hypnogram selection they label or clear only that selection; without one, W/N/R confirm before labeling every remaining unscored epoch, and C confirms before clearing the file's sleep annotations. Each action is one undo step.
- Closing a file or tab now cancels its running threshold or ONNX sleep staging immediately; late results cannot reach the closed workspace.
- A top-bar update button next to the theme toggle shows the current version and release notes, checks for updates, and downloads and installs over the current version.
- Dense EEG/EMG envelopes stay filled after zooming instead of turning into a hollow outline; the configured waveform line width is honored, and wide-lane panning is smoother.
- The sleep-stage strip below the waveform shows annotation color blocks only; summary statistics were removed from that strip, while hourly details remain in the metrics tab.
- Sleep projects restore only their saved EEG/EMG roles, so long multichannel recordings are no longer truncated by loading every channel.
- Sleep scores can be exported as a new SleepSign DB3 file without overwriting the recording's companion score file.
- New `.sl` project and `.hmu` autosave saves use plaintext JSON (the format since 2026-12-08); legacy sealed files remain readable and are backed up before the first plaintext overwrite. Use Windows disk encryption if you need encryption at rest.
- Unified ECG/HRV, respiration, sleep, and drinking/lick workflows with waveform review, annotation, projects, and exports.
- Faster EEG pan and zoom with higher-resolution envelope reuse and reduced redundant IPC and sidebar metric work.
- Configurable annotation epoch anchor (30% default; 50%/38% presets), selection-safe annotation, and a 5-second default sleep epoch.
- Improved startup recovery, dialogs, menus, settings, focus handling, floater window geometry, and Chinese UI coverage.
- Bounded export queues and hardened async lifecycles for annotation, analysis, cancellation, and record switching.

<a id="release-status"></a>
## Release status

TRUE 0.2.0 is published. This table separates what is implemented in the 0.2.0 application from what has completed release acceptance.

| Area | Status |
|---|---|
| Four-domain analysis workspace, annotation, projects, and exports | Implemented; behavior is documented in this repository for 0.2.0 |
| Per-user NSIS installer and WebView2 bootstrapper | Built and published; per-user installation verified on the test machine; clean-machine verification pending |
| Installer, minisign signature, update manifest, and checksums | Published and byte-level verified |
| Update interface: startup check, manual check from About TRUE and Update Settings, download progress, signature check, install, relaunch | Implemented and exercised in the 0.1.0 end-to-end run |
| Update end-to-end on a published, signed release | Verified on 0.1.0 (2026-12-09): download, signature check, overwrite install, and restart; a genuine 0.1.0 → 0.2.0 upgrade remains to be run |
| Rejection of an unsigned or tampered update package | Verified on 0.1.0 (2026-12-09): signed-version mismatch and a one-byte tamper were rejected without launching an installer |
| Settings, projects, and annotations across overwrite install and normal uninstall | Verified on 0.1.0 (2026-12-09): strict byte-level preservation on both test install locations; the 0.2.0 installer keeps the same data layout |
| Bundled ADInstruments SDK and clean-machine `.adicht` import | Bundled; clean-machine end-to-end testing pending |
| Bundled ONNX Runtime and approved sleep/sigh models | Bundled; byte-level provenance verified and CPU parity checked with the shipped runtime; clean-machine acceptance pending |
| Authenticode publisher signing | Not planned for 0.2.0; SmartScreen warning possible |

The pending items are release-acceptance gates, not optional polish. Until the [Release notes](docs/release-notes.md) and [Updates](docs/updates.md) page record them as verified, treat them as intended behavior and keep backups.

<a id="updates-and-trust"></a>
## Updates and trust

The implemented update interface is designed to check this repository at startup and on demand from **About TRUE** and **Update Settings**. When a newer release is available, TRUE shows the version and release notes, downloads the signed installer only after you choose to continue, displays progress, verifies the `.exe.sig` signature before installation, installs over the current version, and relaunches TRUE once.

The published-release 0.1.0 path was exercised end to end on 2026-12-09: download, signature check, overwrite install, and restart; a signed-version mismatch and a one-byte tamper were rejected without launching an installer. A genuine 0.1.0 → 0.2.0 in-app upgrade has not yet been run on an installed app. Signature rejection, download interruption, install failure, and relaunch behavior still require acceptance testing for each new release. The application is designed to refuse an update whose signature does not verify; do not bypass a signature error.

| Check | What it verifies | When it runs |
|---|---|---|
| Windows SmartScreen / Authenticode | Publisher identity and reputation, based on a Windows code-signing certificate | When you run the installer |
| TRUE update signature (minisign, `.exe.sig`) | That the update package was signed with TRUE's update key and was not altered after signing | Before TRUE installs an in-app update |
| SHA-256 checksum | That a download is byte-identical to the published file | When you choose to verify a manual download |

The 0.2.0 installer is not Authenticode-signed, so Windows may show **Unknown publisher** or **Windows protected your PC**. The update signature is separate: an unsigned Windows installer does not remove the in-app update-signature check. A checksum detects a corrupted download; it is not a publisher identity check. Manual installer downloads do not pass through the in-app updater's signature check, so download only from this repository's Releases page and compare the published checksum.

An overwrite installation is intended to replace application files without deleting your settings, projects, or annotations. The custom NSIS uninstaller has no “Delete app data” option; uninstalling is intended to remove the application while leaving user data in place. These preservation behaviors were verified byte-for-byte on 0.1.0 on 2026-12-09; the 0.2.0 installer keeps the same installation and data layout, but a 0.2.0 overwrite/uninstall run remains a release-acceptance item. Save open work before starting an update; autosave is not a substitute for saving. Automatic rollback is not promised. See [Updates](docs/updates.md) and [Data and privacy](docs/data-and-privacy.md) for the intended flows and backup guidance.

<a id="privacy-and-security"></a>
## Privacy and security

TRUE processes recordings locally. It does not require an account, does not upload recordings or analysis results, and does not include an analytics or telemetry reporting client. The only intended application-initiated network access is the update check and, if you accept an update, the update download from this repository's GitHub Releases. An update check requests the public `latest.json` manifest over HTTPS and does not include recordings, annotations, project contents, settings, logs, or local file names; GitHub receives ordinary request metadata such as IP address, time, requested URL, and user agent. The installer may download the WebView2 Runtime from Microsoft if it is missing.

| Data | Where it lives | Notes |
|---|---|---|
| Settings, model metadata, update preferences, project keyring | Per-user Windows application-data folder (`%APPDATA%\com.truehrv.desktop`) | Local only. The keyring holds legacy key material for sealed projects; new plaintext saves do not use it. Treat it as sensitive. |
| Projects (`.sl`) and autosave drafts (`.hmu`) | Where you save projects; autosave drafts beside the source or in the application-data folder | Reference source recordings rather than storing waveform samples. New saves are plaintext JSON (the current format since 2026-12-08); legacy sealed files remain readable when the Windows-user keyring is available. Plaintext saves are not encrypted by TRUE; use Windows disk encryption if you need encryption at rest. |
| Annotation and score files | Next to the source recording and inside projects | `*_behavior.xlsx`, `*_sleep.xlsx`, `*.hrv_anno.json`, `.db3`, and `.deepsleep` files. These companion files are not encrypted by TRUE. |
| Caches | Beside the source recording by default, or a configured cache folder | Derived analysis output. A `.hrvcache` folder can be deleted and rebuilt. |
| Logs | Per-user local application-data folder (`%LOCALAPPDATA%\TRUE\logs`) | Local only. They may contain file paths and recording names; review them before sharing. |
| Exports | Where you save them | CSV, JSON, XLSX, PDF, Parquet, PNG, and other formats. |

Recordings are opened in place; TRUE does not copy them into the installation folder. If you move or rename a source recording, keep its companion files with it and use the same base name so they can be discovered again. Do not store the only copy of important work inside the installation folder.

New project saves and autosave drafts are plaintext JSON (the current format since 2026-12-08); legacy sealed projects can still be opened when the Windows-user keyring is available. A legacy sealed project copied to another Windows account or machine may not open because the keyring may not decrypt there. Plaintext saves are not encrypted by TRUE; use Windows disk encryption if you need encryption at rest. Before moving a project, read [Data and privacy](docs/data-and-privacy.md) and keep an independent backup of the source recordings and annotations. Upgrade and uninstall preservation for 0.2.0 remains an acceptance item; back up important data before upgrading.

For security vulnerabilities, use the repository's **Security** tab and private vulnerability reporting instead of a public issue. Do not post vulnerability details, proof-of-concept files, or affected data publicly. See the [security policy](SECURITY.md). These statements describe documented behavior and design boundaries; they are not a compliance certification.

<a id="documentation"></a>
## Documentation

| Document | What it covers |
|---|---|
| [Getting started](docs/getting-started.md) | Requirements, installation, a first recording, and a basic analysis. |
| [User guide](docs/user-guide.md) | Analysis domains, waveform controls, settings, annotations, projects, and exports. |
| [Updates](docs/updates.md) | Update checks, signatures, overwrite installation, and backup guidance. |
| [Troubleshooting](docs/troubleshooting.md) | Common errors, WebView2, ADInstruments SDK, ONNX Runtime, logs, and export issues. |
| [Data and privacy](docs/data-and-privacy.md) | Data locations, companion files, projects, file format, backups, and uninstall behavior. |
| [FAQ](docs/faq.md) | Short answers to common questions and current limitations. |
| [Release notes](docs/release-notes.md) | 0.2.0 release scope, published assets, pending validation, and known limitations. |
| [Security and trust](docs/security.md) | Local processing, signatures, checksum verification, and vulnerability reporting. |
| [简体中文文档](docs/zh-CN/README.md) | Chinese documentation index, release status, model notes, and support channels. |
| [Releases page](https://github.com/BuTrue/TRUE/releases) | Published installers, signatures, update metadata, checksums, and version-specific release notes. |

<a id="known-limitations"></a>
## Known limitations

- **0.2.0 is published.** The release notes describe the published release scope and the validation items still pending.
- **0.1.0 updater and preservation checks passed; the genuine 0.2.0 upgrade is still pending.** The 0.1.0 published-release update path, signature rejection, and overwrite/uninstall preservation were verified on 2026-12-09. A real 0.1.0 → 0.2.0 in-app upgrade and a 0.2.0 overwrite/uninstall run remain acceptance items.
- **Clean-machine `.adicht` opening is pending.** The published package includes the license-cleared, hash-matched ADInstruments SDK runtime and its notice.
- **Bundled ONNX assets are included.** The approved sleep and sigh models and the ONNX Runtime are bundled; byte-level provenance and CPU parity with the shipped runtime were verified, while clean-machine acceptance remains pending. The HRV R-peak ONNX model is excluded; the built-in detector remains available.
- **The English UI is partial.** The shell is translated; some analysis panels still show Chinese labels.
- **The 0.2.0 installer is not Authenticode-signed.** SmartScreen may warn.
- **No automatic rollback is promised.** Keep backups and earlier installers if you may need to return to an earlier version.
- **Large recordings may be shown as a bounded working window.** The status bar reports the loaded interval; long-term streaming is available only where the domain supports it.
- **New project saves are plaintext JSON; legacy sealed files depend on the Windows-user keyring.** Losing the keyring can make legacy sealed projects and autosaves unreadable. New plaintext saves are not encrypted by TRUE; use Windows disk encryption if you need encryption at rest.
- **TRUE is not a medical device.** It reports computational measurements for research and laboratory data; it does not provide automated diagnosis or replace clinical judgment. No compliance certification is claimed.

<a id="support"></a>
## Support

Use the [issue tracker](https://github.com/BuTrue/TRUE/issues) for release, installation, and application problems or documentation corrections. Include the TRUE version, Windows version, steps to reproduce, and the exact error text. Do not post confidential recordings, personal data, credentials, license files, private configuration, or other sensitive files. Describe the problem or attach a minimal synthetic example instead. For security vulnerabilities, use the **Security** tab and private vulnerability reporting instead of a public issue.

**Supported here**

- Installation, update, and release problems for the Windows x64 build.
- Reproducible application errors with steps, the TRUE version, the Windows version, and the exact error text.
- Corrections and clarifications to the public documentation.

**Not supported here**

- Building TRUE from source or obtaining the private source code.
- Model training, custom model development, or custom integrations.
- macOS, Linux, or Windows ARM64 builds.
- Clinical interpretation, diagnosis, or treatment advice.

<a id="sponsors"></a>
## Sponsors

TRUE development is supported by the following research support programs:

| [Qoder Research Support Program](https://qoder.com/zh) | [StepThesis Research Support Program](https://platform.stepfun.com/stepthesis) |
|---|---|
| <a href="https://qoder.com/zh"><img src="assets/sponsors/qoder-research.png" alt="Qoder Research Support Program" height="36"></a> | <a href="https://platform.stepfun.com/stepthesis"><img src="assets/sponsors/stepthesis.svg" alt="StepThesis Research Support Program" height="36"></a> |
| Supports ongoing TRUE development. | Supports ongoing TRUE development. |

We thank both sponsors for supporting the project. Sponsorship does not change project ownership or decision-making and does not imply endorsement of the software or its outputs.

<a id="brand-assets"></a>
## Brand assets

<p align="left">
  <img src="assets/true-icon.png" alt="TRUE application icon" width="96">
</p>

- Banner: [true-banner.svg](assets/true-banner.svg)
- Icon: [true-icon.png](assets/true-icon.png)
- Social preview: [true-social-preview.png](assets/true-social-preview.png)
- Screenshots: [assets/screenshots](assets/screenshots)

<a id="proprietary-license"></a>
## Proprietary license

TRUE is proprietary software. All rights reserved. This repository distributes documentation, installers, and update metadata only. No source license is granted by this repository. The absence of a `LICENSE` file does not grant permission to copy, modify, or redistribute the application source.

<a id="third-party-components"></a>
## Third-party components

TRUE's Windows release depends on third-party components such as the ADInstruments SDK runtime, ONNX Runtime, and Microsoft Edge WebView2 Runtime. The ADInstruments SDK and ONNX Runtime are bundled; the installer may download WebView2 when it is missing. These components retain their own licenses. The published package includes the required third-party notices; installer contents and asset presence are verified. See [Release notes](docs/release-notes.md) and [Security and trust](docs/security.md) for the current status.
