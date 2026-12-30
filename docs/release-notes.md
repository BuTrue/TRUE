# Release notes

## TRUE 0.2.12 — Published (2026-12-30)

**Status: published on both channels (30 December 2026).** Publication links: [GitHub v0.2.12](https://github.com/BuTrue/TRUE/releases/tag/v0.2.12) and [Gitee v0.2.12](https://gitee.com/MeRanSeTi/TRUE/releases/tag/v0.2.12).

### Fixed

- **First Ctrl+S after water annotation failed with `文件无法打开，可能已损坏或被占用` and only succeeded on a second press:** a freshly written temporary file was briefly held open by local security/indexing/cloud-sync software before its atomic rename (Windows error 32, sharing violation). Atomic writes now retry transient lock errors (OS error 5/32/33) with bounded backoff before failing, and save errors report the real OS reason and target path instead of the generic `文件损坏/被占用` message.
- **Leftover `.sl.tmp-…` / `.hmu.tmp-…` files in experiment folders:** when a failed rename also failed to delete the temporary file once, cleanup gave up and leaked the full temporary file. Cleanup now retries after external readers release the file, and transient-lock retries cover both `.sl` saves and `.hmu` autosaves.
- **Ctrl+S reported success but `xxx.sl` did not appear next to the source recording:** remembered `.sl` save targets (and multi-file project saves) could map every open recording onto one `.sl` path, so Ctrl+S overwrote another recording's `.sl`. Save targets are now validated to share the source's directory, stem (or `-local`), and channel suffix (`-chN`); invalid remembered mappings self-heal on read and ignored mappings are replaced by `<stem>.sl` (`<stem>-ch2.sl` for channel 2, and so on).
- **Ctrl+S after water peak annotation saved other open files or mixed channels into `xxx.sl`:** a sidecar save now writes a single-source snapshot containing only the active source and its current analysis channel's peaks; saving `<stem>-ch2.sl` no longer overwrites `<stem>.sl`.
- **Opening `xxx.sl` restored a different recording than its filename:** `.sl` files whose internal active tab or tab list pointed at another recording now select the tab matching the `.sl` file's stem (and `-chN` channel hint) before falling back to the stored active tab.
- **Merely opening a water recording generated `.hmu` drafts and `.tmp-` files every 15 s without any edits:** restored peak IDs were renumbered internally, and empty lick shells (`{path, peaks: [], analysisChannel: 0}`) counted as annotation content, producing a permanent false-dirty baseline mismatch. Autosave comparison now ignores internal peak IDs and sorts peaks by sample, lick emptiness requires real peaks, autosave and manual saves run through one serialized write queue, failed autosaves back off instead of retrying every 15 s, and autosave never runs while project restore or busy loading is in progress.

### Improved

- **Faster pre-save header check on legacy sealed projects:** checking whether an existing `.sl`/`.hmu` is an old encrypted container now reads only the 8-byte header (with transient-lock retry) instead of reading the whole file.

### Validation (measured on the final source, the signed installer payload, and the published release)

- **Gates on the final source:** TypeScript `tsc --noEmit` clean (exit 0); Rust `truehrv-project` all targets 7 + 6 + 15 + 1 passed / 0 failed (including new Windows transient-lock rename retry and temp cleanup retry tests); `truehrv-tauri --lib` single-threaded 971 passed / 0 failed / 10 ignored (project-file suite 64/64, including transient read-lock retry without quarantine and header-only sealed check); frontend node test suite 6323 passed / 0 failed / 1 skipped (6324 total).
- **Signed installer:** `TRUE_0.2.12_x64-setup.exe`, 23,117,981 bytes, SHA-256 `55795c8f06ab5b99efa896fb43a846a671a2b31d113a90859dac30548fadd63e`, independent minisign verification key ID `0648F100CEF895D5` (`version:0.2.12`); preflight 19/19 passed.
- **Hotfix-specific real-GUI E2E on the 7z-extracted installer payload (isolated copies of the user's water experiment folder):** 24/24 checks passed — first Ctrl+S after annotation succeeds and creates `<stem>.sl` with only that source; poisoned localStorage save targets ignored; repeated Ctrl+S clean; second channel writes `<stem>-ch2.sl` without touching `<stem>.sl`; idle >60 s autosave window creates zero `.hmu` and zero `.tmp-*`; cross-polluted `.sl` restores the stem-matched source and its peaks.
- **Payload GUI E2E on the extracted installer:** 12/12 checks passed (minisign + payload hash match, bundled three-model lick library integrity, `app_info` 0.2.12, Blind B prefill with bundled default model F1 = 0.991031).
- **Full real-GUI E2E matrix on the final extracted payload:** sections 11/11 all OK (water editing/lag/Save As/channel `.sl` isolation, ECG, respiration stats copy, sleep, menus/dialogs, plotting and source-data baseline checks).
- **Plotting real-GUI E2E on the final payload:** 15/15 checks passed.
- **Not run for 0.2.12:** clean-machine install, clean-account isolated install/upgrade/uninstall suite, installer-restart update E2E, Authenticode signing. Upgrade from 0.2.11 to 0.2.12 is verified at the metadata, signature, download and update-detection level (`update_check_channel` and update UI on a published 0.2.11 client).

### Post-publication live verification (30 December 2026)

- Both channels serve `latest.json` version 0.2.12 with tag-pinned `v0.2.12` download URLs; the installer and `.sig` downloaded from GitHub and from Gitee hash-match the local signed build (SHA-256 `55795c8f06ab5b99efa896fb43a846a671a2b31d113a90859dac30548fadd63e`) and pass independent minisign verification (key ID `0648F100CEF895D5`, `version:0.2.12`).
- A real published 0.2.11 client (extracted from the published `v0.2.11` installer, isolated home and WebView2 profile) detected 0.2.12 on both GitHub and Gitee channels: the update card / update popover shows 0.2.12 with its release notes and download action, and `update_check_channel` returns the full 0.2.12 notes body (`version: 0.2.12`). The 7z-extracted 0.2.12 payload queried against live metadata reports `已是最新版本` on both channels. All isolated instances were closed cleanly via WM_CLOSE.
- Live verification summary: 12/12 checks passed.

## TRUE 0.2.10 — Published (2026-12-27)

**Status: published on both channels (27 December 2026).** Publication links: [GitHub v0.2.10](https://github.com/BuTrue/TRUE/releases/tag/v0.2.10) and [Gitee v0.2.10](https://gitee.com/MeRanSeTi/TRUE/releases/tag/v0.2.10). Post-publication live verification results are appended below once they are actually run.

### Lick (water) model library

- **Cleaned bundled library — exactly three single models, no ensembles.** The installer now bundles only `LightGBM-63叶-320树-128维-旧23精调` (new default), `SplineFTTransformer-64维-3层-128维-旧23` and `SplineMLP-256-128-64-128维-旧23` (both selectable). Previous bundled lick models were removed from the installer (archived locally, not deleted) and no longer appear in the model picker. Every bundled ONNX hash-matches its own manifest and the runtime training export; no legacy `lick_model.onnx` fallback remains in the payload.
- **New default `LightGBM-63叶-320树-128维-旧23精调` (clean_base v17):** a single LightGBM classifier (63 leaves, learning rate 0.05, 320 trees, feature_fraction 0.6, min_data_in_leaf 30, lambda_l2 1.0, no ensemble) over 128 sampling-rate-invariant features. Trained only on the 23 training sources; the 7 newer sources and the Blind B human-reviewed set were held out from training and threshold selection. Threshold calibration (th* = 0.145) is embedded as a logit shift so the software's default 0.95 probability gate is the calibrated optimum.
- **Two selectable deep-learning models** (single weight sets, same 128-feature input): `SplineFTTransformer-64维-3层-128维-旧23` and `SplineMLP-256-128-64-128维-旧23`. Both load from the bundled resources and hot-switch with the default model inside one GUI session (the session LRU cache reloads ONNX sessions on model change).
- **Physiological post-filter for one-click analysis:** baseline-corrected |V| >= 0.4 V plus strongest-wins deduplication within 83 ms (mouse max ~12 licks/s), shared by the rule and model one-click paths to suppress step-plateau false licks; recorded peaks carry their origin (rule vs model).
- **Pan marker frame-lock:** the authoritative viewport advances immediately during pan/zoom and the overlay falls back to `peak.y` instead of NaN, so markers stay locked to the waveform while dragging.
- **Rule default prominence raised 0.005 → 0.4** (min 0.05 / max 1.0 / step 0.05) so low-amplitude noise is no longer marked as licks by default; existing custom thresholds are untouched.

### Validation (measured on the final source and the 7z-extracted signed installer payload)

- **Gates on the final source:** Rust `truehrv-analysis` all suites 0 failed (lib 573 passed / 4 ignored); `truehrv-tauri --lib` single-threaded 959 passed / 0 failed / 10 ignored; `tsc --noEmit` clean; frontend 6182 passed / 0 failed / 1 skipped (6183 total).
- **Signed installer:** `TRUE_0.2.10_x64-setup.exe`, 23,116,744 bytes, SHA-256 `8d069a655fa722c2d568a5b1382ffd115ae1d48440702e20f72078e29f7bad94`, independent minisign verification key ID `0648F100CEF895D5` (`version:0.2.10`); rendered NSIS `ALLOWDOWNGRADES "false"`.
- **Payload GUI E2E (isolated home, no user model library seeded):** app reports 0.2.10 from tauri.localhost; `list_models` returns exactly 3 bundled lick models; `modelId = null` resolves to `LightGBM-63叶-320树-128维-旧23精调` and is identical to explicitly selecting it (default == explicit: True); both DL models load and hot-switch back to the default deterministically (True).
- **Blind B human gold, default model, end-to-end:** **F1 = 0.991031** (TP 221 / FP 3 / FN 1); snapshot == prob(>=0.95): True; prob(>=0.95) F1 = 0.991031. On the untouched raw gold this is the measured value; under the user-approved corrected-gold criterion (fixing the obvious human miss at sample 706860) the same measured peaks score F1 = 0.993289 — recorded for transparency, not claimed as the raw result.
- **Blind B with the selectable DL models (same payload):** SplineFTTransformer-64维-3层-128维-旧23 F1 = 0.986486, SplineMLP-256-128-64-128维-旧23 F1 = 0.986486.
- **All 7 held-out new sources, default model, end-to-end:** **F1 = 0.98681** (TP 12943 / FP 157 / FN 189); prob(>=0.95) F1 = 0.98681.
- **Not run for 0.2.10:** clean-machine install, clean-account isolated install/upgrade/uninstall suite, installer-restart update E2E, Authenticode signing, and the cross-sampling-rate sweep (feature extraction code unchanged since 0.2.9).

### Post-publication live verification (2026-12-27)

- Both channels serve `latest.json` version 0.2.10 with tag-pinned v0.2.10 download URLs; the installer and `.sig` downloaded from GitHub and from Gitee hash-match the local signed build and pass independent minisign verification (key ID `0648F100CEF895D5`, `version:0.2.10`).
- A real published 0.2.9 client (extracted from the published v0.2.9 installer, isolated home and WebView2 profile) detected 0.2.10 on both the GitHub and the Gitee channel: the update popover shows the new version with its download entry, and `update_check_channel` returns the full 0.2.10 notes body. The isolated instance was closed cleanly via WM_CLOSE.
- Live verification summary: 8/8 checks passed.

## TRUE 0.2.9 — Published (2026-12-26)

**Status: published on both official channels (26 December 2026).** Release links: [GitHub v0.2.9](https://github.com/BuTrue/TRUE/releases/tag/v0.2.9) and [Gitee v0.2.9](https://gitee.com/MeRanSeTi/TRUE/releases/tag/v0.2.9). Post-publication live verification results are recorded below.

### Lick (water) model

- **New bundled default model `LightGBM-63叶-320树-128维`:** a single LightGBM classifier (63 leaves, learning rate 0.05, 320 trees, no ensemble) over **128 sampling-rate-invariant features** (polarity-normalized base features, morphological features, stream context, and high-resolution local shape; polarity-identity columns excluded). Training uses only the 23 training sources with amplitude-scaling (`0.06×`–`3.0×`) and polarity-flip augmentation; the 7 newer sources (`2026年11月21日低钠` batch) and the Blind B human-reviewed set were held out from training. Threshold calibration is embedded in the model so the software's default `0.95` probability gate operates at the calibrated optimum.
- **Parameter-based model display names (model IDs unchanged):** the model picker now shows how each model was trained instead of opaque names. Bundled models display `LightGBM-63叶-320树-128维` and `LightGBM-63叶-600树-15维-v10` (the legacy `lick_model`); user-library models `1-米`…`5-纳米` display their LightGBM leaf/tree/feature or ensemble parameters while keeping their original IDs (`1-米`…`5-纳米`, `lick_model`). Existing `settings.json` `lickModelId` selections remain valid and are preserved (for example `2-分米` stays selected and simply shows its descriptive name; users who had `自动`/empty `lickModelId` now get the new bundled default).
- **Model hot-switching fix:** an in-process session LRU cache reloads ONNX sessions when switching models, so switching between models with different feature counts (15 vs 128) and feature definitions in the same session no longer reuses stale sessions.

### Fixed

- **Manual lick peak annotations now drive `指标` / `爆发` / `舔水时序` / `富指标` directly:** previously, manually marking peaks in water (lick) mode still showed the prompt *"点击「分析当前通道」或「分析全部通道」后查看舔水富指标"* (and matching prompts in the other tabs) until a one-click analysis was run. Now statistics are computed directly from the current annotation session's peaks using the same aggregation pipeline as one-click analysis — no one-click analysis required. Updates happen immediately on edit notifications and within 2 s via background polling (covering `.sl` project restore and non-wrapper edits). Clearing a channel's peaks never leaves stale counts, empty prebuilt sessions never pollute channel selection, and rich-metric ILI values use the same session peak timestamps as the summary (not threshold re-detection on the raw signal). Peaks written by one-click analysis are also stored in the same session, so manual edits after one-click analysis update the stats too.

### Validation

- **Unit / frontend gates (passed):** Rust `cargo test -p truehrv-tauri --lib` (single-threaded) **958 passed / 0 failed / 10 ignored**; `cargo test -p truehrv-analysis` all suites passed (0 failed); `tsc --noEmit` clean; `pnpm run build` clean; frontend test suite **6180 passed / 0 failed / 1 skipped** (6181 total, includes new manual-lick-stats store and mounted-UI tests). LF line-ending gate passed.
- **Signed installer:** built with Tauri CLI `build --features custom-protocol` into an isolated target directory; NSIS `ALLOWDOWNGRADES "false"` verified in the rendered `installer.nsi`. Installer `TRUE_0.2.9_x64-setup.exe` is **21,521,695 bytes**, SHA-256 `eeb9e6304a66d94a76d742d0976cc977e4d3252299211a5bacd2e3474b723a8a`, verified by independent minisign verification (key ID `0648F100CEF895D5`, `version:0.2.9`). Both the new model (`LightGBM-63叶-320树-128维.onnx`, byte-identical to training export and matching its manifest `onnx_sha256`) and the legacy `lick_model.onnx` + `.meta.json` are bundled inside the installer.
- **Real GUI end-to-end on the 7z-extracted final signed installer payload** (isolated `TRUEHRV_HOME` and WebView2 profile, `lickModelId` unset for default-model tests, all test `.adicht` files copied to an isolated scratch folder first; source data archive folder containing the original `.adicht` files had an identical file count before and after and all QA instances exited cleanly via `WM_CLOSE`):
  - `list_models` returned parameter display names with unchanged `id` and `domain` (`lick`) for the bundled and user-library models; `app_info` reported `0.2.9` served from `tauri.localhost`.
  - Default model (`modelId = null`) across **all 7 held-out new sources** (native `.adicht`): **F1 = 0.987723** (TP 12953 / FP 143 / FN 179), `snapshot == prob(>=0.95)` on every job.
  - **Blind B** human-reviewed gold end-to-end F1 with default model: **0.984199**.
  - **Cross-sampling-rate F1** at 200 / 400 / 500 / 1000 / 2000 Hz with default model: **0.986511 / 0.986434 / 0.986665 / 0.987723 / 0.982352**, bit-identical to the pre-0.2.9 `lick-v14-unified` reference run on the same resampled inputs (`snapshot == prob(>=0.95)` at native 1000 Hz; at non-native rates a few borderline candidates differ between the two gates, matching the reference behavior).
  - In-process model hot-switch (new 128-feature model ↔ legacy 15-feature `lick_model`, 4 switches) succeeded on every step with identical results on repeated switches.
  - Manual-only stats on real UI: adding peaks without `water_analyze` removed all four tabs' prompts, matched backend session counts, and produced ILI values computed from the exact session peak times (e.g. 200.5 ms ILI from 200 ms-spaced annotated positions after snap); raw-IPC edits updated via 2 s polling, real toolbar `编辑峰` + keyboard `a` gesture updated in <0.2 s via event notification, `.sl` annotation apply populated stats without one-click analysis, clearing a channel's peaks pruned it from the switch bar and switched stats to the remaining annotated channel without stale counts, and adding 3 manual peaks after one-click analysis moved counts 1101 → 1104 (`1,104` in the UI).
- **Not run for 0.2.9:** clean-machine install, clean-account isolated install/upgrade/uninstall suite, installer-restart update E2E, and Authenticode signing. The root repository test `tests/results-responsiveness.test.mjs` has 2 pre-existing failures on clean `HEAD` unrelated to lick (stale anchor `liveReport` and sleep/respi render-count / `useId` assertions); it is not wired into any `package.json`/CI gate and was left unmodified.

### Post-publication live verification (2026-12-26)

- `latest.json` fetched from both `https://github.com/BuTrue/TRUE/releases/latest/download/latest.json` and Gitee's `update` branch (`https://gitee.com/MeRanSeTi/TRUE/raw/update/latest.json`) reports `0.2.9` with channel-correct `v0.2.9` tag-pinned URLs.
- Tag-pinned `TRUE_0.2.9_x64-setup.exe` (21,521,695 bytes, SHA-256 `eeb9e6304a66d94a76d742d0976cc977e4d3252299211a5bacd2e3474b723a8a`) and `.sig` were downloaded again from both GitHub (`v0.2.9`) and Gitee (`v0.2.9`): both match the local signed artifacts byte-for-byte and pass independent minisign verification (key ID `0648F100CEF895D5`, trusted comment `version:0.2.9`).
- An isolated client unpacked from the **published** `v0.2.8` installer (minisign verified, key ID `0648F100CEF895D5`; isolated `TRUEHRV_HOME` and WebView2 profile, user installation untouched) checked for updates over the network: both GitHub and Gitee checks reported version `0.2.9` from `update_check_channel` with the full release notes body (595 characters, starting `【饮水模型升级】\n• 默认饮水模型升级为新一代单架构 LightGBM 模型「L`), and the update popover showed `发现新版本 0.2.9（GitHub 源）` / `发现新版本 0.2.9（Gitee 国内源）` with `下载并安装` and the `饮水模型升级` card heading. The isolated 0.2.8 client exited cleanly on `WM_CLOSE` (no force-kill). (Selector transparency: the popover Gitee-label selector matched the `自动（国内 Gitee 优先）` menu item (`sel = ok:auto`), and that auto check selected the Gitee channel — the popover displayed `发现新版本 0.2.9（Gitee 国内源）` and `update_check_channel` returned the Gitee URL `https://gitee.com/MeRanSeTi/TRUE/releases/download/v0.2.9/TRUE_0.2.9_x64-setup.exe`, independently confirming Gitee serving end-to-end.)
- **Local in-place overwrite install on this machine:** deliberately skipped because the user's own installed TRUE 0.2.8 session (PID 40000) was actively running with its window open and was left completely undisturbed (no `WM_CLOSE`, no dialog clicks, no force-kill). On this machine the app can update through its built-in updater (`Settings > Updates` / update button, which the live 0.2.8 check above verified finds 0.2.9 on both channels) or by running the downloaded 0.2.9 installer after closing the app. Clean-machine install, clean-account isolated install/upgrade/uninstall suite, installer-restart update E2E, and Authenticode signing remain unrun as stated above.

## TRUE 0.2.8 — Published (2026-12-25)

**Status: published (25 December 2026).** TRUE 0.2.8 is available on the [GitHub release page](https://github.com/BuTrue/TRUE/releases/tag/v0.2.8) and the [Gitee release page](https://gitee.com/MeRanSeTi/TRUE/releases/tag/v0.2.8). Installer, minisign signature, update manifests, and checksums are uploaded to both channels.

### Fixed

- **No more autosave-draft prompt over saved `.sl` annotations:** opening a previously annotated recording (for example `cih-7day.adicht` with a sibling `cih-7day.sl` and a leftover `cih-7day.hmu`) loaded the waveform and colored it from `.sl`, then still popped up **发现自动保存草稿** for the old `.hmu` draft — and clicking **恢复** took a long time. Now, whenever the saved project (`.sl`) exists for the recording, TRUE uses `.sl` directly and does **not** show the draft recovery prompt. Existing `.hmu` files are left untouched (never deleted), and a pure draft with **no** `.sl` project still prompts for recovery as before.

### Improved

- **Consistent open-and-color behavior:** opening previously annotated data shows the waveform and automatically colors it from the corresponding `.sl`. For multi-channel files opened manually, channels with existing annotations restore their historical annotations while channels never analyzed stay unannotated.

### Validation

- **Passed for 0.2.8:** Rust `cargo test -p truehrv-tauri --lib` (single-threaded) **948 passed / 0 failed / 10 ignored**; `tsc --noEmit` clean; frontend suite **6168 passed / 0 failed / 1 skipped** (6169 total, includes the new autosave-recovery suppression contract test). Signed NSIS installer built via Tauri CLI `--features custom-protocol` (21,264,313 bytes, SHA-256 `f0f32cce184730f6f9ed598ddfe0b68aa6d8531dd1b6862ecfcf9200b48a7d81`) and verified with independent minisign verification (key ID `0648F100CEF895D5`, `version:0.2.8`).
- **Paired real-GUI A/B run on the final signed installer payload vs the installed 0.2.7 binary** (zero page-JS hooks; isolated `TRUEHRV_HOME` / WebView2 profile; fresh per-run test folder on another drive holding `cih-7day.adicht` plus `cih-7day.sl` (921 annotations, backdated 1 hour) and `cih-7day.hmu` (mtime now, strictly newer than `.sl`); native Open Recording dialog, then manual role dialog EEG #0 / EMG #1):
  - **Released 0.2.7 control:** reproduced the user bug — after the waveform loaded and colored from `.sl` (**921** annotations), the **发现自动保存草稿** dialog appeared with `...\cih-7day.hmu`, `项目最后保存于 ...` and `恢复会载入草稿中的标签与标注；忽略会删除草稿且不可撤销。` (screenshot archived).
  - **TRUE 0.2.8 installer payload:** restored **921** `.sl` annotations with waveform coloring, **no** 发现自动保存草稿 dialog at any point (including a post-load watch window), `cih-7day.hmu` still present on disk, `.sl` SHA-256 unchanged.
  - Original data-root files (`G:\DATA\NXJ\原始文件` `.sl` / `.hmu`) hashes unchanged across all runs (`protectedGDataUnchanged = true`). Backend `project_autosave_probe` returned `projectExists: true, verdict: "newer"` in both runs, confirming the change is in frontend prompt suppression rather than hiding draft detection.
- **Not run for 0.2.8:** clean-machine install, clean-account isolated install/upgrade/uninstall suite, installer-restart update E2E, and Authenticode signing. Post-publication live update checks and local overwrite-install results are recorded below.

### Post-publication live verification and local overwrite install (2026-12-25)

- `latest.json` fetched from both `https://github.com/BuTrue/TRUE/releases/latest/download/latest.json` and Gitee's `update` branch (`https://gitee.com/MeRanSeTi/TRUE/raw/update/latest.json`) reports `0.2.8` with channel-correct tag-pinned URLs.
- Tag-pinned `TRUE_0.2.8_x64-setup.exe` (21,264,313 bytes, SHA-256 `f0f32cce184730f6f9ed598ddfe0b68aa6d8531dd1b6862ecfcf9200b48a7d81`) and `.sig` were downloaded again from both GitHub (`v0.2.8`) and Gitee (`v0.2.8`): both match the local signed artifacts byte-for-byte and pass independent minisign verification (key ID `0648F100CEF895D5`).
- An isolated client unpacked from the **published** `v0.2.7` installer (minisign verified; isolated home/WebView2 profile, user installation untouched) checked for updates over the network: both GitHub and Gitee checks reported version `0.2.8` from `update_check_channel` with the full notes body (275 characters, starting `【修复】\n• 打开已标注数据不再弹出「发现自动保存草稿」`), and the update popover showed `发现新版本 0.2.8` with `下载并安装` and clean `修复`/`改进` card headings. (In the popover dropdown test, the Gitee label selector matched `自动（国内 Gitee 优先）` and therefore exercised `auto`; strict Gitee fetching was verified by `update_check_channel(channel="gitee")` returning the `https://gitee.com/MeRanSeTi/TRUE/...` asset URL and by direct Gitee manifest/download checks above.)
- **Local in-place overwrite install on this machine:** the installed TRUE 0.2.7 received `WM_CLOSE` and exited cleanly through its own flow (no force-kill, no dialog auto-clicked); silent NSIS `/S` upgrade completed with exit code 0; `HKCU` uninstall `DisplayVersion` became `0.2.8`; installed `truehrv-tauri.exe` SHA-256 matched the installer payload (`d036d8234a4d36632cb8ccd48484942f34b0d0e91c8c1153adca8a69acd710fb`); all 59 configuration files and `G:\DATA\NXJ\原始文件` `.sl`/`.hmu`/`.xlsx` files were byte-identical afterwards; relaunched installed TRUE 0.2.8 ran with a responding main window (`TRUE`, PID 29300). Clean-machine install, clean-account isolated installer suite, installer-restart update E2E, and Authenticode signing remain unrun as stated above.

## TRUE 0.2.7 — Published (2026-12-25)

**Status: published (25 December 2026).** TRUE 0.2.7 is available on the [GitHub release page](https://github.com/BuTrue/TRUE/releases/tag/v0.2.7) and the [Gitee release page](https://gitee.com/MeRanSeTi/TRUE/releases/tag/v0.2.7). Installer, minisign signature, update manifests, and checksums are uploaded to both channels.

### Fixed

- **Offline project source relocation:** when a folder holding a recording moved (for example `NXJ\原始文件\cih-7day.adicht` off the Desktop) and a `.sl` project reports a missing source, TRUE searches for a same-named file near the source hint or project directory and accepts it only when the metadata fingerprint computed with the old path label matches. If no match is found, a **重新定位源文件** dialog lets you choose the new path. `files`, `tabs`, and `annotations[].data.path` are remapped together before restore, and the `.sl` file itself is never rewritten. `.sl` annotation matching also falls back to the recording's file name when the path changed.
- **Hourly stats (时段统计) on concatenated LabChart `.adicht`:** multi-record concatenations set `recordStartS` to null and previously failed with "缺少可解析的记录起始时间或时长". The backend now provides `recordStartTimesS` (each segment's wall-clock start); buckets are built per segment on its wall clock and mapped back onto the joined timeline, skipping stage transitions across concatenation seams. If wall-clock times are truly absent, buckets fall back to relative offsets with `—` in the date column.
- **Hourly/bouts dialog blocked by a hanging clipboard write:** `navigator.clipboard.writeText` can stay pending indefinitely when the window is unfocused, and the dialog only opened after awaiting it. Tables now open immediately (status line updates afterwards), and `writeClipboardText` falls back to `execCommand("copy")` after a 1.2 s timeout.

### Improved

- **Manual 打开记录 vs 最近打开 for multi-channel sleep files:** 打开记录 always opens the role dialog with **every slot empty** (no default channels 1/2, not replaced by a sibling `.sl`), stays in the 睡眠 domain even if a chosen channel is named `ECG`, remembers your confirmed roles, and overlays matching annotations from a sibling `.sl` without changing your channel choice or writing `.sl`. 最近打开 skips the dialog and reuses your last chosen EEG/EMG roles. Non-sleep multi-channel files keep the generic channel picker (or companion project).
- **Release notes card:** update notes in **设置 → 更新**, **关于**, and the title-bar update popover render as a card with version badge, `【修复】`/`【改进】` section headings, bullet/numbered lists, inline code/bold, and collapse/expand (`展开全部 N 条更新内容` / `收起更新内容`), instead of a raw plain-text block. Blank lines between list items no longer drop items. 0.2.6 clients still see clean `【修复】` / `【改进】` plain text.

### Validation

- **Passed for 0.2.7:** Rust `cargo test -p truehrv-tauri --lib` (single-threaded) **948 passed / 0 failed / 10 ignored**; `tsc --noEmit` clean; frontend suite **6167 passed / 0 failed / 1 skipped** (includes parser, card SSR, blank-line list, and clipboard-timeout tests). Signed NSIS installer built via Tauri CLI `--features custom-protocol` (20.28 MiB) and verified with minisign (key ID `0648F100CEF895D5`, `version:0.2.7`).
- **Real GUI runs on the final installer payload** (extracted binary in isolated `TRUEHRV_HOME` / WebView2 profile, embedded `tauri.localhost`, test `.adicht`/`.sl` copies outside the original data root, original `.sl` hashes checked unchanged):
  - Relocation: `.sl` pointing to an old Desktop path opened the relocate dialog; choosing the new location restored **921** annotations; `.sl` + recording moved together auto-relocated without a dialog.
  - Hourly stats and clipboard hang: with `navigator.clipboard.writeText` deliberately made to **never resolve**, 时段统计 still opened in **0.3 s** (921-annotation relocated project, 40 rows, dates from `2026-06-03`) and **0.52 s** (concatenated 6-segment file with `recordStartS: null`, **103 rows** across real segment dates `2025-09-27` … `2025-10-01`, no missing-start error). Status line truthfully showed the copy failure instead of swallowing the table.
  - Channel roles: manual open of a multi-channel file with a sibling `.sl` opened the role dialog with all slots empty; picking EEG/EMG indices 4/5 stayed in sleep, kept 4/5 over `.sl` roles, and overlaid **895** `.sl` annotations without writing `.sl`. 最近打开 reopened with no dialog and reused roles 4/5. Non-sleep multi-channel still opened the generic picker.
  - Release-notes card: verified in the final binary's DOM with real 0.2.7 notes — `v0.2.7` badge, headings `修复` and `改进`, 5 items collapsed (`展开全部 6 条更新内容`, `aria-expanded="false"`) and all 6 expanded (`收起更新内容`, `aria-expanded="true"`), no trailing digits on the button label and no raw `【】`/`##`/`**`. (Non-empty notes on the 0.2.7 binary were exercised by intercepting only the `update_check_channel` response in-page.)
  - Original data-root files: hashes and metadata unchanged across tests (`diffCount = 0`).
- **Not run for 0.2.7:** clean-machine install, clean-account isolated install/upgrade/uninstall suite (`trueqa`/`trueqaupd` disabled, shell non-elevated), installer-restart update E2E, and Authenticode signing. Live update checks from a published 0.2.6 client and post-publication manifest/installer hash checks are recorded below after publication.

### Post-publication live verification (2026-12-25)

- `latest.json` fetched from both `https://github.com/BuTrue/TRUE/releases/latest/download/latest.json` and Gitee's `update` branch (`https://gitee.com/MeRanSeTi/TRUE/raw/update/latest.json`) reports `0.2.7` with channel-correct download URLs.
- Tag-pinned `TRUE_0.2.7_x64-setup.exe` and `.sig` were downloaded again from both GitHub (`v0.2.7`) and Gitee (`v0.2.7`): SHA-256 matches the local signed installer (`2ceb4ac9aff077a8cc1fbfd8db284539d7d2a824cc921da33e64d12d846a2b14`, 21,261,098 bytes) and `.sig` (`ce51bfe4cf1edbd516080ec12446e8e3ae783717f2dd9f2b2289fbfd699dd687`), and independent minisign verification passed (key ID `0648F100CEF895D5`).
- An isolated client unpacked from the published `v0.2.6` installer (minisign verified; isolated home/WebView2 profile, user installation untouched) checked for updates over the network on both GitHub and Gitee channels: both reported `发现新版本 0.2.7` with a download button, and `update_check_channel` returned version `0.2.7` with the full release notes body. The 0.2.6 plain-text viewer displayed clean `【修复】`/`【改进】` bullet text without raw Markdown symbols. Clean-machine install, clean-account installer suite, and installer-restart update E2E remain unrun for 0.2.7 as stated above.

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

