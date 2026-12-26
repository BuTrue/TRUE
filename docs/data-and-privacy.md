# Data and privacy in TRUE

**Status: TRUE 0.2.9 release candidate validated (26 December 2026).** This page describes TRUE 0.2.9 on Windows 10/11 x64. TRUE 0.2.9 bundles a new default LightGBM lick model and parameter-based model display names and computes lick statistics directly from manual peak annotations; signal processing and model inference remain entirely on your machine. Storage paths and the current project-file format were checked against the 0.2.0 application source and are expected to be unchanged. TRUE 0.2.6 adds a dual update channel (GitHub and Gitee). The published-release 0.1.0 install, update, and preservation path passed end-to-end testing on 2026-12-09, and isolated installer/upgrade/uninstall preservation passed for 0.2.6; the live post-publication updater run passed on both channels, while clean-machine installation remains pending. Keep backups of important work.

For the update flow itself, see [Updating TRUE](updates.md). For signatures, checksums, and vulnerability reporting, see [Security and trust](security.md).

## Summary

- TRUE is a local analysis workspace. Signal processing, detection, scoring, and analysis run on your machine.
- TRUE does not require an account and does not upload recordings, annotations, projects, analysis results, settings, or logs.
- The application design has no analytics or telemetry reporting path. The only application-initiated network feature is the release update check and, if you accept an update, the update download from one of TRUE's two official release channels (GitHub or Gitee, selected in **Settings > Updates**).
- Recordings are opened where they are stored. TRUE does not copy them into its installation folder.
- Settings, logs, and project keys live in your Windows user profile. HRV sidecars, autosave drafts, behavior workbooks, and analysis caches live beside your recordings by default; analysis caches can be redirected to a separate folder. Review-queue archives and annotation export packages live in the application configuration folder.
- New `.sl` projects and `.hmu` autosave drafts are written as plaintext JSON (the current format since 2026-12-08); legacy sealed containers remain readable when the Windows-user keyring is available. Settings, logs, annotation sidecars, review-queue archives, caches, and workbooks are not encrypted by TRUE.
- Uninstalling TRUE is intended to remove the application, not your settings, projects, recordings, or annotations. Preservation passed byte-for-byte in the published-release 0.1.0 end-to-end run on 2026-12-09 and in isolated 0.2.6 installer/upgrade/uninstall checks; a clean-machine run remains an acceptance item.

## Status at a glance

| Area | Status in this documentation |
|---|---|
| Local storage paths and file names | Checked against the 0.2.0 application source |
| Project and autosave file format | New saves are plaintext JSON; checked against the 0.2.0 application source. Legacy sealed files remain readable. |
| No in-app analytics or telemetry reporting path | Source review found no reporting path; ONNX Runtime telemetry is disabled. This is not a third-party audit or compliance certification. |
| Update check and update download | Implemented; the published-release 0.1.0 path passed E2E on 2026-12-09. TRUE 0.2.6 adds a dual channel (GitHub + Gitee); the live post-publication updater run passed on both channels. |
| Overwrite-install and uninstall preservation | Verified byte-for-byte on 0.1.0 on 2026-12-09; isolated installer/upgrade/uninstall preservation passed for 0.2.6; a clean-machine run remains an acceptance item. |
| ADI SDK DLL, approved TRUE models, and ONNX Runtime in the installer | Bundled with third-party notices. ONNX Runtime byte-level provenance and license verified (hash-identical to the official PyPI CPU wheel DLL, MIT notices preserved); clean-machine behavior still pending verification. The HRV R-peak model is excluded. |

## Where TRUE stores data

On a normal Windows install, `%APPDATA%` is the per-user Roaming AppData folder and `%LOCALAPPDATA%` is the per-user LocalAppData folder. The application folder name comes from the application identifier. If a build changes that identifier, the folder name changes with it.

| Data | Default location | What it contains | Back up? |
|---|---|---|---|
| Settings and preferences | `%APPDATA%\com.truehrv.desktop\settings.json` | Language, theme, analysis parameters, band presets, thresholds, selected models, annotation options, cache-folder choices, and update-check settings. Written with a temporary file and rename; a missing or unreadable file falls back to defaults. | Yes, if you want to keep preferences |
| Imported models and model metadata | `%APPDATA%\com.truehrv.desktop\models\` and `model-library.json` | Model files you imported and their display metadata. Models included with the installer live in the installation folder, not here. | Yes, if you imported your own models |
| HRV annotation sidecars | `<source folder>\<stem>[_r<record>_c<channel>].hrv_anno.json` | Corrected R peaks, noise regions, analysis selection, source reference, and source fingerprint. Waveform samples are not copied into the sidecar. The record and channel numbers are 1-based. | Yes |
| Project files | Wherever you save the `.sl` file | Open recordings by reference, view state, analysis selections, settings overrides, and annotation payloads. Waveform samples are not embedded. Plaintext JSON for new saves; legacy sealed files remain readable. | Yes |
| Autosave drafts | `<source folder>\<stem>.hmu`, or `%APPDATA%\com.truehrv.desktop\autosave\current.hmu` when no source is associated | Recovery copy of unsaved project state. Plaintext JSON for new drafts; legacy sealed drafts remain readable. A successful save of the captured project clears the corresponding draft. | Recovery data only; not a backup |
| Review-queue archives | `%APPDATA%\com.truehrv.desktop\annotation\<domain>\<stem>__r<record>__c<channel>.json` | HRV and lick window-review state. Versioned backups are kept under a `backups\auto` subfolder, up to 10 per archive. These are separate from the `.hrv_anno.json` sidecars. | Yes, for review history |
| Annotation export packages | `%APPDATA%\com.truehrv.desktop\annotation\export\<timestamp>-true-anno\` by default | Training-package exports of finalized annotation windows. You can choose a different output folder in the export flow. | Copy them out if they matter |
| Project keyring | `%APPDATA%\com.truehrv.desktop\project-key.bin` plus generation backups | Legacy key material for sealed projects and autosaves, protected with Windows Data Protection API (DPAPI) for the current Windows user. New plaintext saves do not require it. Treat it as sensitive. | Yes, securely, together with legacy sealed projects |
| Logs | `%LOCALAPPDATA%\TRUE\logs\true.log.<date>` | Daily rolling application logs, including startup, analysis, updater check/download/signature diagnostics, and error messages. Logs can contain local file paths and recording names. | Only when troubleshooting |
| WebView2 profile and local cache | `%LOCALAPPDATA%\com.truehrv.desktop` | WebView2 profile and cache used to render the interface, plus the fallback inference score cache under a `score-cache` subfolder. | Not usually |
| Windowed analysis caches | `<source folder>\<stem>[_r<record>_c<channel>].hrvcache\` by default | Derived analysis output: `Window_Wide.csv`, `RR.parquet`, `Metadata.json`, and a `Cache.json` manifest with integrity hashes. If you configure a separate cache folder in Settings > Storage, new caches go there instead. | No; derived and rebuildable |
| Behavior annotation workbooks | `<source folder>\<stem>.xlsx` or `<stem>_behavior.xlsx` | Respiration behavior annotations. TRUE imports XLSX, XLS, and ODS, but writes edits as XLSX. If a same-name XLSX exists, TRUE reuses it; XLS and ODS inputs are not overwritten in their original format. | Yes, before editing |
| Sleep scoring files | Where you open or save them: SleepSign `.db3`, Hypnos `.deepsleep`, or XLSX/XLS/ODS workbooks | Imported sleep scores and score exports. DB3 export saves a new file and refuses to overwrite an existing target; TRUE does not modify the source recording or its companion score file. Score exports also use CSV or XLSX. | Yes |
| Exports | Wherever you choose in the save dialog | CSV, JSON, XLSX, PDF, Parquet, PNG, and other analysis outputs. | Yes, if they matter |

### How the paths behave

- Source recordings are opened in place. TRUE does not move or rewrite them.
- If a recording is in a location TRUE treats as protected read-only source storage, TRUE refuses to write a sidecar, cache, autosave, or behavior workbook there and reports a read-only source error. Move a working copy to a writable folder, or export to a location you choose.
- When you move or rename a recording, keep its companion files with it and preserve the base name. TRUE finds sidecars and companion files by name and location.
- Caches contain derived analysis output, not a copy of the source waveform. Deleting a `.hrvcache` folder does not delete the recording, its sidecar, or its project.
- The application installation folder is for program files. Do not store the only copy of a recording, project, or annotation there.

## Projects, autosave, and file format

### Projects

A `.sl` project stores analysis state, tab and view state, model choices, settings overrides, and annotation payloads. It references source recordings by path and a metadata fingerprint; it does not embed waveform samples. Keep the source recordings accessible when you reopen a project.

New project saves are plaintext JSON (the current format since 2026-12-08). Legacy sealed projects can still be opened when the Windows-user keyring is available; saving them writes the current plaintext format, after TRUE backs up the sealed file as `<name>.sealed-bak-<UTC>`. Plaintext saves are not encrypted by TRUE; use Windows disk encryption or your laboratory's controls if you need encryption at rest.

### Autosave drafts

An autosave draft (`.hmu`) is a recovery copy for unsaved project edits. New drafts are plaintext JSON; legacy sealed drafts remain readable when the Windows-user keyring is available. A successful project save clears the autosave drafts captured by that save. Autosave reduces the chance of losing unsaved work, but it is not a substitute for saving and is not a backup.

### The project keyring

The keyring is stored in the application configuration folder as `project-key.bin`, with generation backups alongside it. It is key material, not an ordinary support file.

- Do not attach the keyring or its backups to a bug report or share them.
- Back it up together with legacy sealed projects if you need to reopen them later.
- DPAPI protects the keyring to the current Windows user profile. A legacy sealed project copied to another Windows account or another machine may not open, even if the project file is intact, because the keyring may not decrypt there. New plaintext saves are not affected.
- Losing the keyring can make legacy sealed projects and autosaves permanently unreadable; new plaintext saves are unaffected. TRUE refuses to silently replace a lost keyring when it finds evidence that sealed data depends on it.

## Annotations, review queues, and score files

TRUE uses several different annotation carriers. They are not interchangeable:

- **HRV sidecars** (`*.hrv_anno.json`) sit next to the recording and hold corrected peaks and noise regions for that recording, record, and channel.
- **Review-queue archives** live in the application configuration folder and hold window-by-window HRV or lick review state. They are not the same file as the HRV sidecar.
- **Behavior workbooks** sit next to the recording and hold respiration behavior intervals.
- **Sleep scoring files** are `.db3`, `.deepsleep`, or workbook files that you open. Sleep score exports use CSV, XLSX, or a new DB3 file; DB3 export refuses to overwrite an existing target.
- **Projects and autosaves** can carry annotation payloads as part of project state.

Annotation sidecars, review-queue archives, behavior workbooks, and sleep score files are not encrypted by TRUE. They can contain experimental metadata, animal identifiers in file names, local file paths, annotator names, and label text. Apply your laboratory's data-handling rules.

## Analysis caches

TRUE has two cache concepts:

1. **Windowed analysis caches** (`.hrvcache` folders) store derived window tables, RR data, metadata, and a manifest with integrity hashes. They live beside the source by default. You can point new caches to a separate folder in Settings > Storage. Windowed caches have no automatic expiry or eviction; delete them manually when you no longer need them or when you want to reclaim space.
2. **Inference score cache** stores model-inference results and falls back to the application local cache folder. It has configurable retention and a clear action in Settings > Storage.

Caches are derived data. A missing, stale, or corrupt cache does not change the source recording; TRUE verifies the cache manifest and recomputes when needed. Cache failures are reported in the interface and logs; they do not make the analysis result invalid.

## Logs and local application data

Logs are written to `%LOCALAPPDATA%\TRUE\logs` in daily files. They are local and are not uploaded automatically. Logs can include:

- Local file paths and recording file names.
- Analysis settings, model identifiers, and timing information.
- Updater diagnostics: check, download, signature-verification, install, and relaunch events.
- HTTP status and error details.
- Technical error text.

TRUE does not automatically delete old log files. Remove them manually if you no longer need them. Review and redact logs before sharing them.

The WebView2 profile and cache are stored under `%LOCALAPPDATA%\com.truehrv.desktop`. Deleting that folder can reset interface state, remove the fallback inference cache, and force the app to recreate its web cache. Do not delete it while TRUE is running.

## What TRUE sends for update checks

TRUE checks and downloads updates from one of its two official channels, selected in **Settings > Updates** (**auto**, **gitee**, or **github**; **auto** prefers Gitee and can fall back to the other official channel). The public update manifests are:

- GitHub: `https://github.com/BuTrue/TRUE/releases/latest/download/latest.json`
- Gitee (stable): `https://gitee.com/MeRanSeTi/TRUE/raw/update/latest.json`

An update check is an HTTPS GET request for the selected channel's manifest. In the Tauri updater design, the request carries a generic updater user agent and asks for JSON. It does not include your recordings, annotations, project contents, settings, logs, or local file names.

The selected provider (GitHub or Gitee), like any HTTPS service, receives ordinary request metadata: for example, the requesting IP address, the time of the request, the requested URL, the user agent, and transport-level information. A proxy, VPN, firewall, or TLS-inspection appliance on your network can also observe or log the request. The provider's own privacy statement applies to its handling of that metadata.

If you accept an update, TRUE downloads the update package from the selected channel's release assets. That download also goes to that provider and exposes the same kind of request metadata. The update flow verifies the package against TRUE's update public key before installation; the published-release 0.1.0 path passed on 2026-12-09, and isolated installer/upgrade/uninstall preservation passed for 0.2.6, while the live post-publication updater run passed on both channels. See [Updating TRUE](updates.md) and [Security and trust](security.md) for the signature model.

Other network activity to be aware of:

- **WebView2 bootstrapper:** If the Microsoft Edge WebView2 Runtime is missing, the installer runs Microsoft's online bootstrapper, which downloads the runtime from Microsoft. This is installer behavior, not application analysis behavior.
- **Third-party platform behavior:** Windows, Microsoft Edge WebView2, GitHub, and Gitee may make their own network requests under their own terms. TRUE does not control those requests.

The 0.2.0 application source contains no analytics, advertising, or telemetry reporting client, and no upload path for recordings or analysis data. ONNX Runtime telemetry is explicitly disabled in the shared runtime setup. This is a source-level statement about TRUE, not a certification of Windows, WebView2, GitHub, Gitee, or other third-party components.

## Privacy boundaries

- **No account and no cloud workspace.** TRUE does not create a user account, sync projects to a server, or store a copy of your recordings in a cloud service.
- **Local analysis.** Detection, scoring, metrics, and exports run locally. An internet connection is not required for analysis.
- **Explicit sharing only.** Files leave your machine only when you copy, export, attach, or send them yourself.
- **Not all local files are encrypted.** New `.sl` projects and `.hmu` autosaves are plaintext JSON; legacy sealed files are the exception and depend on the Windows-user keyring. Settings, logs, sidecars, review queues, caches, and workbooks are ordinary local files. Use Windows disk encryption or your laboratory's controls if you need encryption at rest for those files.
- **No compliance certification.** This page describes intended behavior and source-level findings. It does not claim compliance with HIPAA, GDPR, or any other standard.
- **No guaranteed secure deletion.** Deleting a file removes it from the visible file system; TRUE does not implement secure erasure. Use your organization's tools if you need that guarantee.

## Install, overwrite, and uninstall behavior

### Install

TRUE 0.2.0 is distributed as a per-user NSIS installation for Windows x64. The installation folder is `%LOCALAPPDATA%\Programs\TRUE`; administrator rights are not expected. The 0.2.0 installer is not Authenticode-signed, so Windows SmartScreen may warn about an unknown publisher. The installer may download the WebView2 Runtime from Microsoft if it is missing.

The 0.2.0 package includes a hash-matched ADI SDK DLL with its third-party notice, approved TRUE model files, and the ONNX Runtime DLL and notices. The ONNX Runtime DLL's byte-level provenance and license are verified (SHA-256-identical to the DLL in the official PyPI CPU wheel `onnxruntime-1.26.0`, MIT license and notices preserved). Clean-machine behavior is still subject to release verification. The HRV R-peak model is excluded from this release.

### Overwrite installation

An overwrite installation is intended to replace application files only. It is designed not to delete:

- Settings in `%APPDATA%\com.truehrv.desktop`.
- Projects in the folders where you saved them.
- Annotation sidecars, behavior workbooks, and score files next to recordings.
- Review-queue archives and annotation exports in the application configuration folder.
- Source recordings and exports.

Caches may be rebuilt after an update, so the first launch may be slower. Preservation passed byte-for-byte on 0.1.0 on 2026-12-09; a 0.2.0 overwrite run remains an acceptance item.

### Uninstall

The custom NSIS installer/uninstaller for 0.2.0 has no delete-application-data option. A normal uninstall is intended to remove the application and its shortcuts; it is not designed to remove your settings, projects, recordings, annotations, or exports. Uninstall preservation passed byte-for-byte on 0.1.0 on 2026-12-09; a 0.2.0 uninstall run remains an acceptance item.

Some local data may remain after uninstall, including logs, caches, the WebView2 profile, and the application configuration folder. Remove those manually if you want a full cleanup and you have backed up anything you need.

Do not store the only copy of important work inside the installation folder. The uninstaller is expected to remove that folder.

## Backups

Back up before upgrading, uninstalling, repairing, or moving to another Windows account or machine.

### What to back up

1. **Source recordings and companion files.** Keep each recording with its `*.hrv_anno.json`, `.hmu`, behavior workbook, `.db3`, and `.deepsleep` files. Preserve the base names.
2. **Projects.** Copy every `.sl` file you need.
3. **Application configuration, if you need it.** Copy `%APPDATA%\com.truehrv.desktop`. This includes settings, imported models, review-queue archives, annotation exports, and the legacy project keyring. Treat this folder as sensitive.
4. **Exports.** Copy CSV, XLSX, JSON, PDF, Parquet, PNG, and other outputs you created.
5. **Caches are optional.** `.hrvcache` folders can be rebuilt. Do not treat them as a backup of your analysis or annotations.

### Restoring and moving data

- Restore recordings and companion files to the same relative locations and with the same base names.
- Restore the application configuration folder to the same Windows user profile if you need the project keyring to open legacy sealed projects.
- A legacy sealed project may not open under a different Windows account or machine, even with a copied `project-key.bin`, because DPAPI protects the key to the original profile. New plaintext saves do not depend on the keyring.
- If you must move work to another machine or account, copy the annotation files and export results to CSV, XLSX, or JSON first. Those copies are ordinary files and do not depend on the keyring.
- Test the restore on a copy before deleting the original data.

### Autosave is not a backup

An autosave draft is recovery data for the current session. It can be overwritten or cleared by a successful save. Legacy sealed drafts are tied to the same keyring as the project; new drafts are plaintext. Keep real backups of saved projects and exported annotations.

## Removing local data

| Goal | Action | Warning |
|---|---|---|
| Reset settings and preferences | Close TRUE, then rename or delete `%APPDATA%\com.truehrv.desktop` | This also removes imported models, review-queue archives, annotation exports, and the project keyring. Legacy sealed projects may become unreadable; new plaintext saves do not use the keyring. Back up first. |
| Remove logs | Close TRUE, then delete files under `%LOCALAPPDATA%\TRUE\logs` | Logs may be useful for troubleshooting. |
| Remove windowed caches | Close TRUE, then delete `.hrvcache` folders next to recordings | Derived data; the next analysis recomputes it. |
| Clear inference score cache | Use the clear action in Settings > Storage | Runtime cache only; it does not affect recordings or annotations. |
| Remove WebView2 profile and local cache | Close TRUE, then delete `%LOCALAPPDATA%\com.truehrv.desktop` | Can reset interface state and force a cache rebuild. |
| Remove annotations for one recording | Delete its `*.hrv_anno.json`, review-queue archive, or behavior workbook | Only do this if you have a project copy or export. These files are not regenerated from the recording. |
| Full application removal | Uninstall TRUE, then remove the folders above manually if desired | The uninstaller is intended to leave user data in place. |

Never delete a project keyring while you still need a legacy sealed project; new plaintext saves do not use it. Keep the original Windows profile or an exported copy of the annotations if you are unsure.

## Verification notes and limitations

- **Verified from source:** the storage paths and file names in this page, the plaintext JSON format for new `.sl` and `.hmu` saves, legacy sealed-file readability, and the absence of an in-app analytics or telemetry reporting path.
- **Verified end to end on 0.1.0 (2026-12-09):** update check, update download, signature rejection, overwrite installation, restart, and uninstall preservation. A genuine 0.1.0 → 0.2.0 upgrade and a 0.2.0 overwrite/uninstall run remain pending.
- **Verified in the published 0.1.0 package:** the hash-matched ADI SDK DLL with its notice, approved TRUE models, and the ONNX Runtime DLL and notices. Clean-machine behavior remains pending. The HRV R-peak model is excluded.
- **Not claimed:** that every local file is encrypted, that uninstall removes every trace, that updates can be rolled back automatically, or that TRUE meets a compliance standard.
- **Third-party components:** Windows, Microsoft Edge WebView2, GitHub, Gitee, and other components have their own behavior and terms.

For current release status, see [Release notes](release-notes.md) and the official release pages (GitHub or Gitee).

## Related documentation

- [Updating TRUE](updates.md): update checks, signatures, installation, and preservation behavior.
- [Security and trust](security.md): SmartScreen, checksums, update signatures, and vulnerability reporting.
- [Troubleshooting](troubleshooting.md): update, WebView2, log, and `.adicht` problems.
- [FAQ](faq.md): short answers about formats, projects, data locations, and the project file format.
- [README](../README.md): download, install, support, and license statements.
