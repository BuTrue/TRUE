<p align="center">
  <img src="assets/true-icon.png" alt="TRUE icon" width="88">
</p>

<h1 align="center">TRUE</h1>

<p align="center">
  <strong>ECG / HRV · Respiration · Sleep · Drinking (lick)</strong><br>
  Local-first Windows desktop workspace for physiological waveform review and analysis
</p>

<p align="center">
  <a href="https://github.com/BuTrue/TRUE/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/BuTrue/TRUE?label=release&color=16A34A&style=flat-square"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-0078D6?style=flat-square">
  <img alt="Local first" src="https://img.shields.io/badge/data-local--only-0E7490?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/BuTrue/TRUE/releases/latest"><strong>Download for Windows</strong></a>
  &nbsp;·&nbsp;
  <a href="https://gitee.com/MeRanSeTi/TRUE/releases">Gitee</a>
  &nbsp;·&nbsp;
  <a href="#features">Features</a>
  &nbsp;·&nbsp;
  <a href="#formats">Formats</a>
  &nbsp;·&nbsp;
  <a href="#quick-start">Quick start</a>
  &nbsp;·&nbsp;
  <a href="#documentation">Docs</a>
</p>

<p align="center">
  <a href="README.zh-CN.md">简体中文</a> | <strong>English</strong>
</p>

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/workspace-dark.png">
  <img src="assets/screenshots/workspace-light.png" alt="TRUE multi-channel waveform workspace" width="100%">
</picture>

TRUE combines multi-channel waveform viewing, detection and model-based analysis, manual annotation, and publication-ready export in one desktop application. Recordings stay on your computer: no account, no cloud upload, and no telemetry.

> This repository is the public release channel for TRUE. It distributes Windows installers, update metadata, screenshots, and user documentation. Application source code and model training data are not published here.

## Features

| Domain | Highlights |
| --- | --- |
| **ECG / HRV** | Multi-channel ECG review, R-peak detection and manual peak/noise editing, time- and frequency-domain HRV, nonlinear metrics, phase and long-term analysis, report and per-beat export |
| **Respiration** | Breath detection and per-breath metrics, behavior annotations from companion workbooks, spectrum and signal-quality views, sigh / pause / sniff review, crop and export |
| **Sleep** | Manual scoring with custom labels and quick keys, threshold-based and ONNX staging, EEG/EMG spectral views, sleep hypnogram, stage-transition and continuous-bout tables with one-click Excel copy, agreement against DB3 scores |
| **Drinking (lick)** | Lick detection, burst and microstructure metrics, single- and dual-bottle analysis, multi-channel water roles, laser on/off comparison, lick rasters and group statistics |

Across all four domains:

- **One shared workflow** — unified menus, sidebars, waveform navigation, zoom/pan, baselines, markers, annotation boxes, batch directory processing, and export queues.
- **Project files (`.sl`)** — group recordings, channel roles, view state, model choices, and annotations together so a session can be reopened intact.
- **Local inference** — bundled ONNX Runtime and domain models run on your machine; optional R-peak ONNX models can be supplied by the user.

## Formats

| Input | Notes |
| --- | --- |
| LabChart `.adicht` | Multi-segment recordings, mixed per-channel sample rates, ECG / sleep / respiration / drinking |
| `.edf`, `.bdf` (EDF+) | Sleep PSG and multichannel physiological recordings (16-bit EDF, 24-bit BDF) |
| emka `.mkt` | Respiration recordings |
| `.txt`, `.csv`, `.tsv`, `.dat` | Delimited text waveforms (UTF-8, GBK fallback, optional time column) |
| `.npy` | One-dimensional NumPy arrays (assumes 1000 Hz and warns; use a format with sample rate metadata when different) |
| `.sl` | TRUE project files referencing source recordings |
| Companion `.db3`, `.xlsx`, `.deepsleep` | SleepSign DB3 scores, behavior/scoring workbooks, DeepSleep annotations |

## System requirements

- **OS:** Windows 10 or Windows 11, 64-bit (x64)
- **Runtime:** Microsoft Edge WebView2 Runtime (preinstalled on Windows 11; the installer downloads it when missing)
- **Memory & disk:** enough RAM and free disk space for your recordings and local caches; large multi-hour recordings are supported through bounded resident windows with clear on-screen coverage reporting

## Install

1. Open [**Releases on GitHub**](https://github.com/BuTrue/TRUE/releases/latest) or [**Releases on Gitee**](https://gitee.com/MeRanSeTi/TRUE/releases) and download `TRUE_<version>_x64-setup.exe`. Both are official channels and carry the same signed installer and signature; you can download manually from either release page.
2. *(Optional)* Verify the SHA-256 checksum against `SHA256SUMS.txt` in the release assets:
   ```powershell
   Get-FileHash .\TRUE_<version>_x64-setup.exe -Algorithm SHA256
   ```
3. Run the installer. It installs per user under `%LOCALAPPDATA%\Programs\TRUE` (no administrator rights required).
4. Launch **TRUE** from the Start menu.

If SmartScreen displays an unknown-publisher notice, verify that the file came from this repository and compare its checksum before continuing. Do not disable SmartScreen globally.

## Quick start

1. **Open a recording** with **File → Open Recording…** (`Ctrl+O`), drag a file into the window, or pick one from **Recent**.
2. **Choose the domain and channels.** Sleep and HRV workflows prompt you to assign EEG / EMG or ECG channels. Recent sleep files reuse your previous channel roles automatically.
3. **Run analysis** with the sidebar action or `F5`, or annotate directly on the waveform and sleep hypnogram.
4. **Save and export.** Use `.sl` project files to keep sessions reproducible and export metrics, bouts, and charts to Excel or images.

The interface defaults to **Simplified Chinese**. A partial English interface is available under **Settings → General → Language**; some analysis panels still use Chinese labels.

## Privacy

- All signal processing, staging, and model inference run **locally**.
- TRUE does not upload your recordings, annotations, or results and includes no telemetry or analytics client.
- Network access is limited to update checks/downloads from the official GitHub or Gitee release channels (configured in **Settings → Updates**; the default **auto** tries Gitee first and can fall back to the other official channel) and, when missing, the WebView2 runtime download from Microsoft. Update checks send no recordings, annotations, projects, settings, logs, or local filenames.
- See [Data and privacy](docs/data-and-privacy.md) for cache locations and project file details.

## Documentation

| Guide | Contents |
| --- | --- |
| [Getting started](docs/getting-started.md) | Installation, first recording, first analysis |
| [User guide](docs/user-guide.md) | Workflows for all four domains, settings, shortcuts |
| [FAQ](docs/faq.md) | Common questions and troubleshooting |
| [Troubleshooting](docs/troubleshooting.md) | Startup, device, SDK, and display issues |
| [Release notes](docs/release-notes.md) | Highlights from published releases |
| [Security](docs/security.md) | Update verification and vulnerability reporting |
| [Data and privacy](docs/data-and-privacy.md) | Local storage and privacy details |
| [中文说明](README.zh-CN.md) | 简体中文说明与文档入口 |

## Support

Found a bug or have a feature request? Open an [issue](https://github.com/BuTrue/TRUE/issues) with your TRUE version, Windows version, input format, and steps to reproduce. For security vulnerabilities, follow [SECURITY.md](SECURITY.md) and report privately instead of opening a public issue.

## License

TRUE is proprietary software. All rights reserved. Installers and documentation in this repository are provided for use with TRUE; no source code license is granted.
