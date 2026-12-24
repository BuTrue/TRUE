# Release notes

## TRUE 0.2.6 — Published (2026-12-25)

**Status: published (25 December 2026).** TRUE 0.2.6 is available on the [GitHub release page](https://github.com/BuTrue/TRUE/releases/tag/v0.2.6) and the [Gitee release page](https://gitee.com/MeRanSeTi/TRUE/releases/tag/v0.2.6); the installer, minisign signature, update manifests, and checksums are uploaded and verified on both channels. TRUE 0.2.6 adds a dual update channel (GitHub and Gitee) with a configurable channel, saves sleep annotations automatically as `.sl` and discovers a same-named `.sl` when a raw recording opens, adds custom behavior labels and micro-arousal metrics to the stage and continuous-bout copy tables, fixes EMG tail display and different-sample-rate adaptation, uses a local disk cache when memory is short (released after the file closes), adds "show more" in Recent with a remembered EEG/EMG channel choice, and continues to refine the sleep timeline, colors, and close-confirmation interaction. The installer and the updater both refuse downgrades; the update package continues to be signature- and version-checked.

**Validation.** Published on both official channels (GitHub `BuTrue/TRUE` v0.2.6 and Gitee `MeRanSeTi/TRUE` v0.2.6). The tag-pinned installer URLs and their `.sig` files hash-match locally, and both `latest.json` manifests report 0.2.6 with the same verified signature (key ID `0648F100CEF895D5`, signed version 0.2.6). The isolated installer suite passed 15 / 0 / 1 — the one blocked item (a restart on a private window station) was later covered on WinSta0 — covering fresh install, the 0.2.5 → 0.2.6 upgrade, downgrade refusal, uninstall preservation, and real-user non-interference. The live post-publication WinSta0 updater end-to-end run passed for both selected channels: a 0.2.5 test driver found 0.2.6 on the GitHub channel and the Gitee channel, downloaded it, verified the signature, installed, restarted under a new QA-owned PID, matched the installed payload SHA-256 to the signed release, reported version 0.2.6, persisted the selected channel, reported up to date on the next check, and left the `.sl` sentinel unchanged.

Still open gates: clean-machine installation (including clean-machine `.adicht` import) and Authenticode signing. Bad-signature rejection and network-fallback are covered by unit tests, not a live end-to-end run.

### Update channels

The same signed installer and signature are published on both official channels. Choose the channel in **Settings > Updates** — **auto**, **gitee**, or **github**:

- **auto** (default) prefers Gitee and can fall back to the other official channel on a transport failure.
- **gitee** and **github** prefer the selected mirror and also have transport-level fallback to the other official channel.

Fallback is limited to transport failures within the same version; signature or version failures never switch mirrors.

| Channel | Release page | Update manifest |
|---|---|---|
| GitHub | `https://github.com/BuTrue/TRUE/releases/latest` | `https://github.com/BuTrue/TRUE/releases/latest/download/latest.json` |
| Gitee | `https://gitee.com/MeRanSeTi/TRUE/releases` | `https://gitee.com/MeRanSeTi/TRUE/raw/update/latest.json` (stable) |

Release asset URLs are pinned to a version tag. Update checks and downloads send no recordings, annotations, projects, settings, logs, or local filenames.

## TRUE 0.2.5 — Published (2026-12-23)

Windows x64 feature and fix release. Adds **时段统计 / 连续段** one-click Excel copy with preview in the sleep toolbar, custom behavior labels with automatic registration from existing annotations and live updates across sidebar, rich metrics and visualization exports. Drinking (lick) analysis adds multi-channel water roles and export, Y-axis zoom memory, dual-bottle 2 s filtering and peak-marker synchronization, and bundles the water v10 classification model. Published on the [v0.2.5 release page](https://github.com/BuTrue/TRUE/releases/tag/v0.2.5).

## TRUE 0.2.4 — Published (2026-12-22)

Adds the sleep visual analytics workbench, visual analytics for respiration, drinking and ECG/HRV, and group statistics, plus drinking per-minute data and five-sheet Excel export and waveform annotation interaction fixes. Published on the [v0.2.4 release page](https://github.com/BuTrue/TRUE/releases/tag/v0.2.4).

## TRUE 0.2.3 — Published (2026-12-17)

Improves the sleep analysis workflow, EEG-specific baseline correction, rich metrics and advanced visualization, waveform rendering performance, dialogs and progress feedback, high-DPI scaling, and menus/settings across ECG, respiration and drinking modules. Published on the [v0.2.3 release page](https://github.com/BuTrue/TRUE/releases/tag/v0.2.3).

## TRUE 0.2.2 — Published (2026-12-14)

Reworks wide-viewport panning rendering, fixes dense waveform performance, and fixes rich-metric export and copy issues. Published on the [v0.2.2 release page](https://github.com/BuTrue/TRUE/releases/tag/v0.2.2).

## TRUE 0.2.1 — Published (2026-12-12)

Fixes stutter when dragging and wheel-panning wide-span EEG/EMG waveforms in maximized or fullscreen windows. Published on the [v0.2.1 release page](https://github.com/BuTrue/TRUE/releases/tag/v0.2.1).

## TRUE 0.2.0 — Published

**Status: published (10 December 2026).** TRUE 0.2.0 is available on the [GitHub Releases page](https://github.com/BuTrue/TRUE/releases/tag/v0.2.0). The installer, minisign signature, update manifest, and checksums are uploaded and verified.

### Release scope

- **Platform:** Windows 10 / 11, 64-bit (x64) only.
- **Installer:** Windows NSIS `.exe`, current-user install under `%LOCALAPPDATA%\Programs\TRUE`; administrator rights are not expected. The installer is **not Authenticode-signed**, so Windows SmartScreen may show an unknown-publisher warning. The update package has a separate minisign signature verified by the in-app updater.
- **Automatic updates:** startup and manual checks read this repository's `latest.json`. The updater downloads the signed installer only after you choose to continue, verifies `.exe.sig`, installs over the current version, and relaunches TRUE once.
- **Models:** TRUE's own sleep-staging models and sigh ensemble models are bundled with the ONNX Runtime. The HRV R-peak ONNX model remains excluded; the built-in R-peak detector is available.

### What's new

- **Sleep-stage quick labels (W/N/R/C):** with a waveform or hypnogram selection, the buttons label or clear only that selection. Without one, W/N/R confirm before labeling every remaining unscored epoch, and C confirms before clearing the file's sleep annotations. Each action is one undo step.
- **Closing a file cancels its staging run:** closing a file or tab that is running threshold or ONNX sleep staging cancels that record's inference immediately; late results cannot reach the closed workspace.
- **Top-bar update entry:** an update button next to the theme toggle shows the current version and release notes, checks for updates, and downloads and installs over the current version.
- **Waveforms:** dense EEG/EMG envelopes stay filled after zooming instead of turning into a hollow outline; the configured line width is honored, and wide-lane panning is smoother.
- **Stage strip:** shows annotation color blocks only; summary statistics were removed from that strip, while hourly details remain in the metrics tab.
- **Sleep project restore:** loads only the saved EEG/EMG roles, so long multichannel recordings are no longer truncated by loading every channel.
- **Sleep score export:** saves a new SleepSign DB3 file without overwriting the recording's companion score file.
- **Project file format:** new `.sl` project and `.hmu` autosave saves are plaintext JSON (the format since 2026-12-08). Legacy sealed files remain readable and are backed up as `<name>.sealed-bak-<UTC>` before the first plaintext overwrite. Use Windows disk encryption if you need encryption at rest.

### Validation status

- The published-release 0.1.0 install, update, signature rejection, overwrite install, uninstall preservation, and clean-app-data `.adicht` import passed on 2026-12-09.
- The 0.2.0 installer and update manifest were checked offline for signature and version consistency. A genuine 0.1.0 → 0.2.0 in-app upgrade and a 0.2.0 overwrite/uninstall preservation run remain pending.
- Clean-machine installation, the WebView2 online-bootstrapper path, and clean-machine `.adicht` import remain pending.

### Published assets

| Asset | Purpose |
|---|---|
| `TRUE_0.2.0_x64-setup.exe` | Windows NSIS installer; also the package the in-app updater downloads and installs |
| `TRUE_0.2.0_x64-setup.exe.sig` | Minisign signature for the updater package |
| `latest.json` | Automatic-update manifest, produced by the release tooling |
| `SHA256SUMS.txt` | SHA-256 integrity hashes for the published assets |

There is **no** separate `.nsis.zip` updater artifact. The authoritative, version-specific notes are on the [v0.2.0 release page](https://github.com/BuTrue/TRUE/releases/tag/v0.2.0).

## TRUE 0.1.0 — Published

**Status: published.** TRUE 0.1.0 is available on the [GitHub Releases page](https://github.com/BuTrue/TRUE/releases/tag/v0.1.0). The installer, minisign signature, update manifest, and checksums have been uploaded and verified. The validation items below remain release-acceptance gates.

### Release scope

- **Platform:** Windows 10 / 11, 64-bit (x64) only. No macOS, Linux, or ARM64 build is planned for this release.
- **Application:** the TRUE desktop workspace for physiological signal analysis across four domains — ECG / HRV, respiration, sleep, and drinking (lick) — with waveform review, annotation, and export. All analysis runs locally.
- **Installer:** Windows NSIS `.exe` with a custom installer script, installed for the current user only (expected under `Programs\TRUE`); administrator rights are not expected. The 0.1.0 installer is **not Authenticode-signed**, so Windows SmartScreen may show an unknown-publisher warning. If the Microsoft Edge WebView2 Runtime is missing, the installer uses Microsoft's online bootstrapper (internet required on that machine). The custom NSIS uninstaller is intended to remove the application and has no "Delete app data" option, so uninstalling leaves your data in place; preservation of settings, projects, and annotations was verified byte-for-byte on 2026-12-09.
- **Automatic updates:** the updater UI is implemented: TRUE checks this repository's releases at startup and through manual checks in **Help > About TRUE** and **Settings > Updates**. The package the updater is designed to verify and install is the signed NSIS installer itself — Tauri's updater signs the `.exe` with minisign, producing `.exe` + `.exe.sig` (no separate `.nsis.zip`). The published `latest.json` manifest is produced by the release tooling, not by the Tauri CLI. Manual installer downloads are not checked by the in-app updater; use the official Releases page, compare the published SHA-256 checksum, and treat Windows SmartScreen separately.
- **Performance:** model inference runs locally. Configurable CPU thread counts, LOD caching, bounded memory, task cancellation, streaming reads, metadata caching, and parallel LOD construction support long recordings and multichannel data. No unverified speedup factor is claimed here.
- **Models:** TRUE's own sleep-staging models and sigh ensemble models are implemented and bundled as documented. SleepGPT and other optional models remain planned and are not integrated. The HRV R-peak ONNX model is excluded from this release.

### Validation status (as of 10 December 2026)

The published-release 0.1.0 path passed on 2026-12-09: update check → download → signature verification → overwrite install → restart; rejection of an unsigned or tampered update package; and byte-for-byte preservation of settings, projects, and annotations across overwrite install and normal uninstall. A clean-app-data `.adicht` import and synthetic positive/negative updater cases also passed.

Still pending as release-acceptance gates:

- a genuine 0.1.0 → 0.2.0 in-app upgrade on an installed app, and a 0.2.0 overwrite/uninstall preservation run;
- clean-machine installation: per-user NSIS install without administrator rights and the WebView2 online-bootstrapper path;
- clean-machine LabChart `.adicht` import through the bundled ADI SDK;
- SmartScreen observation on the published binary (machine-specific).

Until a future revision of this page records these as verified, keep backups of important recordings, projects, and annotation files. See [Updating TRUE](updates.md) for the intended flows and [Security and trust](security.md) for the signature model.

### Bundled runtime components

- The ADInstruments Simple Data File SDK runtime DLL (`ADIDatIOWin64.dll`) is bundled with the installer, together with the vendor's license text. Redistribution is license-cleared for that exact DLL build (verified against the ADInstruments-signed SDK installer and its `License.rtf`); LabChart `.adicht` support is therefore intended to work on a clean machine. **Clean-machine `.adicht` import is still an acceptance gate — end-to-end validation pending.**
- Approved own sleep and sigh ONNX models and the ONNX Runtime are bundled with their notices. The ONNX Runtime DLL's byte-level provenance and license are verified: the staged `onnxruntime.dll` (SHA-256 `b7dfcb4dea88f8488812c99e2c9016b9a30a374c83b888d39664df3238bcb48b`) is byte-identical to `onnxruntime/capi/onnxruntime.dll` in the official PyPI CPU wheel `onnxruntime-1.26.0-cp311-cp311-win_amd64.whl` (wheel SHA-256 `e6456718125fd777c673f3b78d4a9ab58d6adea641e9afae85ee6444f0e0e9a9`), and the MIT license and third-party notices are preserved. Runtime CPU inference and clean-machine acceptance on the published release are still pending verification.
- The HRV R-peak ONNX model remains **excluded** from this release.

### Known limitations for 0.1.0

- The published-release update path, bad-signature rejection, and overwrite/uninstall preservation passed on 2026-12-09. A genuine 0.1.0 → 0.2.0 upgrade and a 0.2.0 overwrite/uninstall run remain pending.
- Clean-machine LabChart `.adicht` opening uses the bundled SDK DLL, but its end-to-end test is still pending (see above).
- Optional ONNX-based analyses depend on the bundled ONNX Runtime and model files; availability varies by analysis — check the release assets.

### Published assets

| Asset | Purpose |
|---|---|
| `.exe` | Windows installer (NSIS, custom script). Also the updater package — the file the in-app updater is designed to download, verify, and install |
| `.exe.sig` | Minisign signature for the installer/updater package (produced by Tauri's `createUpdaterArtifacts`) |
| `latest.json` | Automatic-update manifest, produced by the release tooling (not by the Tauri CLI) |
| Checksum file | Published SHA-256 integrity verification for downloaded assets |

There is **no** separate `.nsis.zip` updater artifact.

The authoritative, version-specific notes are available on the [GitHub Releases page](https://github.com/BuTrue/TRUE/releases/tag/v0.1.0).

