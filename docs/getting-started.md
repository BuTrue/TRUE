# Getting started with TRUE

> **Status: TRUE 0.2.0 is published.** The installer, minisign signature, update manifest, and checksums are on the [Releases page](https://github.com/BuTrue/TRUE/releases). The published-release 0.1.0 update and data-preservation path passed end-to-end testing on 2026-12-09; a genuine 0.1.0 → 0.2.0 upgrade and a 0.2.0 overwrite/uninstall run remain pending. Back up important recordings, projects, and annotation files before upgrading. See [Release notes](release-notes.md) for published scope and pending validation.

TRUE is a local Windows desktop workspace for physiological recordings across four analysis domains: ECG / HRV, respiration, sleep, and drinking (lick). It brings waveform review, domain-specific analysis, annotation, and export into one application. Analysis runs on your machine; no account is required, and your recordings are not uploaded.

This page gets you from download to a first analysis. For the full reference, see the [user guide](user-guide.md). Background reading: [Data and privacy](data-and-privacy.md), [Updates](updates.md), [Troubleshooting](troubleshooting.md), and the [FAQ](faq.md).

> **UI language note.** The first launch uses Simplified Chinese. To switch to English, open **Tools > Settings… > General > Language** and choose **English**. The shell (settings, top bar, status bar, and empty states) is translated; some analysis panels still show Chinese labels in this release. This guide uses English labels and gives the Chinese label in parentheses where it helps.

## 1. Before you install

### Requirements

- Windows 10 or Windows 11, 64-bit (x64). Windows ARM64 is not supported by this release.
- A display of at least 1080 × 680; a larger display is recommended.
- Microsoft Edge WebView2 Runtime. Windows 11 normally includes it. Windows 10 may not. The installer is intended to run Microsoft's online WebView2 bootstrapper when the runtime is missing, so the first install needs internet on such a machine. On an offline machine, install the Microsoft Evergreen WebView2 Runtime first.
- Enough disk space for the installer, local caches, logs, and the exports you create.
- Enough memory for the recording's channel count and sample rate. Very large recordings may be opened as a bounded working window; the status bar reports the loaded interval and the source duration.
- An internet connection for update checks, and for the first install if WebView2 must be downloaded.

You do **not** need an account, a network sign-in, a cloud service, or a separate Python installation.

### About LabChart `.adicht` files

Reading `.adicht` files uses the ADInstruments Data File SDK runtime. The 0.2.0 package includes the license-cleared, hash-matched ADInstruments runtime and its vendor notice, so a clean machine should not need a separate LabChart installation. **Clean-machine end-to-end verification is still pending.** Treat bundled `.adicht` support as provided but not yet verified until the release notes say otherwise. Do not download the DLL from unofficial mirrors.

### About optional models

Core detection and threshold-based analyses work without ONNX. The 0.2.0 package bundles the ONNX Runtime and approved sleep and sigh models. The HRV R-peak ONNX model is **not** included; the built-in Hamilton–Tompkins R-peak detector remains available. Other optional models may require additional `.onnx` files. Check the [release notes](release-notes.md) for the final asset list.

## 2. Download and verify

1. Open the latest release on [GitHub](https://github.com/BuTrue/TRUE/releases/latest) or [Gitee](https://gitee.com/MeRanSeTi/TRUE/releases).
2. Download the `.exe` installer attached to that release. The 0.2.0 asset name is `TRUE_0.2.0_x64-setup.exe`.
3. Compare the downloaded installer with the published SHA-256 checksum file before running the installer. In PowerShell, with the actual asset filename:

   ```powershell
   Get-FileHash .\TRUE_0.2.0_x64-setup.exe -Algorithm SHA256
   ```

   A match confirms that the download is byte-identical to the published file. It does not prove who published it; download only from an official release page (GitHub or Gitee).

4. The 0.2.0 installer is not Authenticode-signed, so Windows SmartScreen may show **Windows protected your PC** or **Unknown publisher**. Review the source and publisher information, choose **More info** if you want to inspect the file, and continue only if you trust this repository. Do not disable SmartScreen globally. TRUE is designed as a per-user install; an unexpected administrator-elevation prompt is a reason to stop and re-check the download.
5. The in-app update signature is separate from Windows SmartScreen. The updater is intended to verify the signed `.exe` before installing an update; see [Security and trust](security.md).

## 3. Install

1. Run the installer and follow the prompts.
2. The custom NSIS installer is configured to install for the current Windows user under `%LOCALAPPDATA%\Programs\TRUE`; administrator rights are not expected. If WebView2 is missing, expect the installer to download it, so stay online for the first install.
3. Launch TRUE from the Start menu.
4. The custom uninstaller has no "delete app data" option. A normal uninstall is intended to remove the application while leaving settings, projects, recordings, and annotations in place. This preservation behavior passed byte-for-byte on 0.1.0 on 2026-12-09; a 0.2.0 run remains an acceptance item. Keep backups.

## 4. First launch

When TRUE starts, you see an empty workspace and an **Open Recording** (打开记录) button. The domain selector starts on **ECG HRV**.

To change the interface language:

1. Open **Tools > Settings…** (工具 > 设置…).
2. Select **General** (常规).
3. Under **Language** (语言), choose **English** or **Chinese (Simplified)**. The change takes effect immediately.

Some analysis panels are not translated yet and will still show Chinese labels. The guide gives both labels where the distinction matters.

## 5. Open a recording or project

### Open a recording

- Click **Open Recording** (打开记录), choose **File > Open Recording…** (文件 > 打开记录…), or press `Ctrl+O`.
- You can also drag a file into the window, or use **Recent** (最近打开) to reopen a recent file. The recent list keeps the last 10 entries.
- For multi-channel recordings, TRUE may ask which channels to load before the waveform opens. See [Confirm the domain and channels](#6-confirm-the-domain-and-channels).

### Open a project

- Choose **File > Open Project…** (文件 > 打开项目…) or press `Ctrl+Shift+O`, then select a `.sl` project.
- If a project's source recordings are missing, TRUE reports the missing paths and lets you open the available tabs individually instead of inventing data.
- You can optionally register the `.sl` file association in **Tools > Settings… > General > Associate .sl project files** (关联 .sl 项目文件). Registration is per-user and does not require administrator rights. After registration, double-clicking a `.sl` file opens TRUE.

A project stores analysis state, tab and view state, model choices, settings overrides, and annotation payloads. It references source recordings by path; it does **not** embed waveform samples. Keep the source recordings accessible, and keep companion files with them.

### Supported recording formats

| Format | Typical use | Notes |
|---|---|---|
| LabChart `.adicht` | ECG, respiration, drinking | Read through the bundled ADInstruments SDK runtime; clean-machine end-to-end verification pending. Multi-segment files can contain several records. |
| EDF / EDF+ / BDF | Sleep EEG/EMG; other multichannel signals | EDF is 16-bit; BDF is 24-bit. |
| emka `.mkt` | Respiration | Usually paired with emka text exports. |
| Text `.txt`, `.csv`, `.tsv`, `.dat` | Generic waveforms and respiration | UTF-8 is preferred; text files may fall back to GBK. A time column can supply the sample rate. |
| NumPy `.npy` | One- or two-dimensional numeric arrays | The file does not store a sample rate. TRUE defaults to 1000 Hz and shows a warning. 2-D arrays are supported when TRUE can take the signal column; `.npz` is not supported. The open dialog has no sample-rate field; convert to a format that carries a rate if 1000 Hz is wrong. |
| TRUE project `.sl` | Project state | References recordings; does not embed waveform samples. |

Companion files include `<stem>_behavior.xlsx` (respiration behavior), `<stem>_sleep.xlsx` (sleep scoring workbook), `<stem>.db3` or `<stem> scores.db3` (SleepSign scores), `.deepsleep` (Hypnos annotations), `*.hrv_anno.json` (HRV peak/noise sidecars), and `.hmu` autosave drafts. Keep respiration behavior workbooks, HRV sidecars, and autosave drafts next to the source recording and preserve the base name so TRUE can find them. Sleep scoring files (`.db3`, `.deepsleep`, or XLSX/XLS/ODS workbooks) can live wherever you open or save them; a same-name `.db3` or `.deepsleep` next to the recording may be offered for loading.

## 6. Confirm the domain and channels

TRUE selects a default analysis domain from the file type:

| File type | Default analysis domain |
|---|---|
| `.txt`, `.csv`, `.tsv`, `.dat`, `.mkt` | Respiration |
| `.edf`, `.bdf` | Sleep |
| `.adicht` | Keeps the current domain; ECG and drinking share this file type, so TRUE does not guess between them |
| Other formats | Keeps the current domain |

Change the domain from the **analysis mode** selector in the top bar: **ECG**, **Resp**, **Sleep**, or **Drink**. Switching the domain does not change the recording; it changes which analysis pipeline and result tabs are active. Rerun the analysis after switching.

### Channel selection

For multi-channel files, the channel picker separates the analysis target from channels that are only displayed:

- **ECG, respiration, and drinking:** check the channels to load. The **first checked channel is the primary analysis channel** (the R-peak or domain-analysis target). Check order sets the waveform lane order. You can use **Set as primary** (设为主通道) on another checked row. Unchecked channels are not read. Checking more channels adds display lanes; it does not add analysis targets.
- **Sleep:** assign the **EEG** and **EMG** channels in the sleep channel-role dialog. Both are required. Optional **AUX1** and **AUX2** channels are display-only. TRUE can match roles by channel label, but you must choose manually when labels are missing, duplicated, or conflicting. The staging run uses the selected EEG and EMG; other loaded lanes do not participate in staging.
- Changing the loaded channels reloads the recording and discards the previous analysis result. Reopen the picker from **Analysis > Channel Selection…** (分析 > 通道选择…) when needed.

### Segments

Multi-segment LabChart files show a **Segment** (片段) selector in the left **Data** (数据) card. Switching segments re-reads that segment and discards the previous result. How a multi-record file opens initially depends on its size and the resident-memory limit: small files may be combined end-to-end, while large files load one record (the longest unless a record was requested). Use the Segment selector to switch records when it is available.

## 7. Run an analysis

1. Confirm the domain and the analysis channel (or EEG/EMG pair for sleep).
2. Adjust domain settings if needed. For ECG, the sidebar shows the species derived from the band preset, the analysis model, **Analysis settings…** (分析设置…), and the band preset. For sleep, choose the staging method and epoch length. For drinking, choose single- or dual-bottle mode and bottle names.
3. Run the analysis from the sidebar button, press `F5`, or choose **Analysis > Run Analysis** (分析 > 运行分析). The sidebar button is named by domain:
   - **Run detection analysis** (运行检测分析) for ECG / HRV
   - **Run respiration analysis** (运行呼吸分析) for respiration
   - **Run sleep staging** (运行睡眠分期) for sleep
   - **Run drinking analysis** (运行舔水分析) for drinking
4. Progress appears in the sidebar and status bar. Long analyses can be cancelled from the progress area.
5. Review the result tabs below the waveform. The tabs depend on the domain; the [user guide](user-guide.md) lists them and explains the practical workflows.
6. If you change the band preset, channel, segment, or domain after a run, the result is marked stale. Rerun the analysis.

## 8. Save, export, and continue

### Save your work

- **Save a project:** choose **File > Save Project…** (文件 > 保存项目…) or press `Ctrl+Shift+S`, then choose the `.sl` location. A project groups open recordings, view state, model choices, settings overrides, and unsaved annotation edits. It references the source files; keep them accessible.
- **Save annotations or scores:** in the respiration domain, `Ctrl+S` writes the behavior annotation workbook. In the sleep domain, `Ctrl+S` writes the sleep score workbook. In the ECG domain, use the **Annotation File** (标注文件) tools to save corrected peaks and noise regions to the HRV sidecar. There is no single global "save everything" key; check the domain.
- **Autosave:** TRUE writes `.hmu` autosave drafts while you work. The default interval is 300 seconds; you can change it in **Settings > General > Autosave** (0 disables it; range 60–3600 seconds). If a draft is found when you reopen a source recording, TRUE compares the draft time with the project time and offers **Restore** (恢复), **Ignore and delete** (忽略并删除), or **Later** (稍后) as appropriate. An autosave is recovery data, not a backup.

### Export

- The **File > Export** submenu contains the ECG report exports, the per-breath Excel export, the current waveform PNG, and the crop/export workflows.
- The top-bar **Export** control is for ECG/HRV reports. For respiration, sleep, and drinking, use the **Export results** card in the sidebar.
- Report and crop exports use a save dialog or output-folder picker and append a numeric suffix instead of silently overwriting an existing file. Annotation/score save actions update their companion workbooks; exports write new files.
- Export formats depend on the domain. The ECG report can be CSV, JSON, XLSX, PDF, or per-beat Parquet; the PDF report requires a CJK TrueType font. See the [user guide](user-guide.md#export-formats) and [Troubleshooting](troubleshooting.md) if an export is unavailable or fails.
- Per-beat Parquet requires at least two detected R peaks.

## 9. Updates and uninstall

TRUE checks for updates at startup and through manual checks in **Help > About TRUE** and **Settings > Updates**. Updates come from the official GitHub or Gitee channel selected in **Settings > Updates** (the default **auto** prefers Gitee and can fall back to the other official channel). Startup checks are enabled by default and can be disabled in **Settings > Updates**. The implemented update flow downloads the installer with its minisign updater signature, verifies its `.exe.sig` signature, installs over the current version, and restarts. An update that fails signature verification is designed to be refused. **The published-release 0.1.0 update path, bad-signature rejection, and preservation checks passed on 2026-12-09. A genuine 0.1.0 → 0.2.0 in-app upgrade and a 0.2.0 overwrite/uninstall run remain pending.**

Updates are intended to replace application files only, leaving settings, projects, and annotations in place. This preservation behavior passed byte-for-byte on 0.1.0 on 2026-12-09; a 0.2.0 run remains an acceptance item. Save your work and back up important recordings, projects, and annotation files before updating. If you prefer to install manually, download the `.exe` from an official release page (GitHub or Gitee), close TRUE, and run it. See [Updates](updates.md) for the intended flow and [Troubleshooting](troubleshooting.md) for update errors.

Windows SmartScreen and the in-app update signature are different checks. An unsigned Windows installer does not remove the separate update-signature check. See [Security and trust](security.md).

## 10. Where to get help

- **In the application:** **Help > Shortcuts and Terms…** (帮助 > 快捷键与术语说明…) lists the current shortcuts and glossary. **Help > About TRUE…** (帮助 > 关于 TRUE…) shows the version. **Tools > View Logs…** (工具 > 查看日志…) or `Ctrl+Shift+L` opens the log panel; logs are stored under `%LOCALAPPDATA%\TRUE\logs` in daily files.
- **Documentation:** [User guide](user-guide.md), [Troubleshooting](troubleshooting.md), [FAQ](faq.md), [Data and privacy](data-and-privacy.md), [Updates](updates.md), [Release notes](release-notes.md), and [Security and trust](security.md).
- **Report a problem:** open an issue at `https://github.com/BuTrue/TRUE/issues/new/choose`: choose **Bug report** for application problems or **Documentation issue** for corrections. Include the TRUE version from **Help > About TRUE…**, your Windows version, exact steps, and the exact error text. Logs can contain file paths and recording names; review and redact them before sharing. Do not attach confidential recordings, personal data, credentials, license files, or private configuration.
- **Security vulnerability:** use the repository's **Security** tab and private vulnerability reporting, not a public issue.

TRUE is a signal-analysis workspace for research and laboratory data. It reports computational measurements; it does not provide automated diagnosis or replace clinical judgment.
