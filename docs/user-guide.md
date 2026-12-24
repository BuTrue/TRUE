# TRUE user guide

> **Status: TRUE 0.2.0 is published.** This guide describes the behavior of the published Windows x64 release. The published-release 0.1.0 update and data-preservation path passed end-to-end testing on 2026-12-09; a genuine 0.1.0 → 0.2.0 upgrade and a 0.2.0 overwrite/uninstall run remain pending. LabChart `.adicht` support through the bundled ADInstruments runtime, and the bundling of the ONNX Runtime and approved sleep/sigh models, are included in the 0.2.0 package; their clean-machine behavior is still pending verification. Back up important recordings, projects, and annotation files before upgrading. See [Release notes](release-notes.md) for the current status.

This guide assumes you have installed TRUE and opened a first recording. If not, start with [Getting started](getting-started.md).

> **UI language note.** The first launch uses Simplified Chinese. **Tools > Settings… > General > Language** switches between English and Chinese (Simplified). The shell is translated; some analysis panels still show Chinese labels in this release. Menu and button names below are English, with the Chinese label in parentheses where it helps. The in-app **Help > Shortcuts and Terms…** page is the authoritative list for the build you are running.

## Contents

- [Workspace and navigation](#workspace-and-navigation)
- [Shared waveform and view controls](#shared-waveform-and-view-controls)
- [Channels, segments, and displayed lanes](#channels-segments-and-displayed-lanes)
- [ECG and HRV](#ecg-and-hrv)
- [Respiration](#respiration)
- [Sleep](#sleep)
- [Drinking (lick)](#drinking-lick)
- [Annotations, projects, and autosave](#annotations-projects-and-autosave)
- [Settings and models](#settings-and-models)
- [Export formats](#export-formats)
- [Backups and privacy](#backups-and-privacy)
- [Troubleshooting and help](#troubleshooting-and-help)
- [Known limitations and what is not verified](#known-limitations-and-what-is-not-verified)

## Workspace and navigation

The main window has five regions:

1. **Menu bar** (top): File, Edit, Analysis, View, Tools, and Help.
2. **Top bar** (quick commands): Open Recording, Open Annotation, Recent, Annotation File, analysis mode, Export, Crop, theme, and menu/toolbar collapse.
3. **Left sidebar**: collapsible cards for the current domain — Data, analysis settings and results, annotation labels, and Export. Cards can be collapsed, expanded, and reordered; the order is remembered.
4. **Waveform area**: the lane canvas, waveform toolbar, time ruler, and timeline slider.
5. **Results panel** below the waveform: domain-specific tabs. The status bar at the bottom shows the file, loaded interval, viewport span, memory estimate, and task progress.

The menu bar and quick toolbar can be collapsed independently with `Ctrl+Shift+M` and `Ctrl+Shift+T`. The collapse controls remain in the top bar when the toolbar is hidden.

### Menu reference

| Menu | Main commands |
|---|---|
| **File** (文件) | **Open Recording…** (`Ctrl+O`), Recent, **Open Project…** (`Ctrl+Shift+O`), **Save Project…** (`Ctrl+Shift+S`), **Close Recording** (`Ctrl+W`), **Export** submenu, Exit |
| **Edit** (编辑) | Copy selection waveform (SVG) (`Ctrl+C`), Copy selection data (TSV) (`Ctrl+Shift+D`), Copy Viewport Time Range (`Ctrl+Shift+C`) |
| **Analysis** (分析) | **Run Analysis** (`F5`), **Channel Selection…**, **HRV Analysis Settings…** (ECG domain) |
| **View** (视图) | Zoom In, Zoom Out, Fit Window, Zoom All (`Ctrl+0`), Pan Up/Down Half Viewport, Grid, Baseline Stable, Invert Waveform, Channel Layout, Time Base, Zoom to selection, Show Sidebar, Show Results Panel, Theme |
| **Tools** (工具) | **View Logs…** (`Ctrl+Shift+L`), **Clear Sleep/Respiration Annotations…**, **Batch Directory…**, **Group Statistics…**, **Batch Extract DB3 Scores…**, **Settings…** |
| **Help** (帮助) | **Shortcuts and Terms…**, **Memory and Performance…**, **About TRUE…** |

The **File > Export** submenu contains the ECG/HRV report exports, the respiration per-breath Excel export, the current waveform PNG, and the crop/export workflows. The top-bar **Export** control is limited to ECG/HRV reports; for respiration, sleep, and drinking, use the **Export results** card in the sidebar.

### Language, theme, and layout

- **Language:** **Tools > Settings… > General > Language**. The Settings Center, top bar, status bar, and empty states are translated; other modules may still fall back to Chinese.
- **Theme:** **View > Theme** or the top-bar theme button. Light and dark themes share the same layout.
- **Font size, accent color, waveform line width, and channel colors:** **Tools > Settings… > Appearance**.
- **Daily/nightly boundary:** **Tools > Settings… > General**. The rich-metrics panel uses this boundary for day/night summaries; cross-midnight ranges are supported.

## Shared waveform and view controls

### Waveform toolbar

The toolbar above the waveform applies to all four domains. Exact controls and availability depend on the loaded channels and domain.

| Control | What it does |
|---|---|
| Collapse/expand sidebar | Gives the waveform the full width or restores the left panel. |
| Layout | Cycles **Stack** (one lane per channel), **Overlay** (first three channels in one area), and **Single Channel** (first channel only). |
| Play / Pause | Advances the viewport by 1/8 of its span per second. Zooming, panning, or selecting stops playback. |
| Zoom in / Zoom out | Narrows or widens the time viewport. The same actions are in **View** and on `Ctrl+=` / `Ctrl+-`. |
| Fit window | Fits the whole recording in the viewport without changing the Y range. |
| Previous/next page | Moves the viewport by half a span; the shortcut is `PgUp` / `PgDn`. |
| Grid | Shows or hides grid lines. |
| Baseline stabilization | Toggles the stabilized waveform used to reduce slow baseline drift. The source recording is not modified. The adjacent **Strength** and **Channel** controls set the cutoff percentage and target channel; global options are in **Settings > Baseline stability**. |
| Invert waveform | Flips the display vertically without changing the data. |
| Time base | Switches between **Relative** time (from 00:00:00) and **Recording** time (wall clock from the file's start time). Recording time is unavailable when the file has no start time. |
| Epoch length | Sets the staging/annotation epoch length for sleep and respiration. Changes apply to the next analysis or annotation; sleep staging must be rerun. |
| Y-axis controls | Zoom Y in/out, fit the current window height, toggle persistent auto-fit, or reset a manual Y offset. |
| Behavior annotation | Enters the respiration behavior annotation mode. |
| Peak annotation | Opens the annotation queue and peak-editing mode for HRV or drinking. |
| Edit peaks | Enters direct R-peak/lick-peak editing. |
| Snap | Sets the snap window (5–100 ms) used when adding or moving a peak. |
| Peak count | Shows how many editable peaks are in the current viewport; if the edit limit is exceeded, zoom in. |

**Baseline stabilization** is described differently by the menu hint and the toolbar hint: the menu calls it a display-only aid; the toolbar calls it analysis-grade. Both state that the raw recording is unchanged. If the distinction matters for a result, record which setting was active when you ran the analysis.

### Mouse and trackpad

| Gesture | Action |
|---|---|
| Wheel | Pan the time axis. |
| `Ctrl` + wheel | Zoom the time axis around the cursor. |
| `Shift` + wheel | Zoom the Y axis around the cursor and turn off persistent auto-fit. |
| Middle-button drag | Pan. |
| Left-button drag | Draw a time selection (marquee). |
| Right-click | Open the waveform context menu (fit, zoom, copy time, channel settings, auto-fit Y, baseline stabilization, time base). |
| Double-click the left Y-axis area | Restore the Y-axis fit. |
| Double-click the waveform | In annotation mode, place the active annotation box; in sleep mode, jump to the active epoch. It is **not** a fit-window shortcut. |

### Keyboard

The following shortcuts are global or shared across domains. Domain-specific keys are listed in the domain sections and in **Help > Shortcuts and Terms…**.

| Shortcut | Action |
|---|---|
| `Ctrl+O` | Open Recording… |
| `Ctrl+Shift+O` | Open Project… |
| `Ctrl+Shift+S` | Save Project… (choose the `.sl` location) |
| `Ctrl+W` | Close the recording (does not exit the application; unsaved annotations/scores are checked first) |
| `F5` | Run Analysis for the current domain |
| `Ctrl+=` / `Ctrl+-` | Zoom in / out (hold `Ctrl`) |
| `Ctrl+0` | Zoom All: reset the viewport and restore Y auto-fit |
| `PgUp` / `PgDn` | Pan up/down by half a viewport |
| `←` / `→` | Pan left/right by 8% (10% when the timeline slider has focus) |
| `Home` / `End` | Jump to the start/end when the timeline slider has focus |
| `Ctrl+Shift+M` / `Ctrl+Shift+T` | Collapse/expand the menu bar / quick toolbar |
| `Ctrl+Shift+C` | Copy the viewport time range as two-column TSV |
| `Ctrl+Shift+D` | Copy the selected samples as TSV; with no selection, copies the current viewport |
| `Ctrl+C` | Copy the waveform selection as SVG |
| `Ctrl+Shift+K` | Open Crop and Export… |
| `Ctrl+Shift+L` | Open the log panel |
| `Ctrl+S` | Save the current domain's annotations/scores: respiration behavior workbook or sleep score workbook. It does **not** save the project. |
| `Esc` | Close a dialog, cancel channel selection, close the context menu, or clear a sleep selection |

When the results tab strip has focus, use `←` / `→` to move between tabs and `Home` / `End` to jump to the first or last tab. `Tab` itself is not intercepted; it moves focus as usual.

### Selections

Left-drag on the waveform to create a time selection. You can copy the selection waveform as SVG (`Ctrl+C`), copy the selected raw samples as TSV (`Ctrl+Shift+D`), or use **View > Zoom to selection** to set the time viewport to the selection. A selection is also used when saving an HRV annotation sidecar. It does not automatically create an annotation.

### Long recordings

Very large recordings may be opened as a bounded working window. The status bar reports the loaded interval and the source duration, and the Data card shows the loaded sample count and duration. Waveform display and ordinary analysis cover the loaded interval. Where supported, long-recording analysis can stream from disk; for ECG, see [Long-term analysis](#long-term-analysis). The source recording is never rewritten.

## Channels, segments, and displayed lanes

TRUE separates the **analysis target** from channels that are only displayed.

- **Analysis target:** one channel for ECG, respiration, or drinking; an EEG/EMG pair for sleep. Detection, metrics, and domain analysis use only this target.
- **Auxiliary/display channels:** loaded and drawn as additional lanes, but not used for analysis.
- **Unloaded channels:** not read, which saves memory and load time.

### Opening a multi-channel file

The channel picker appears before the waveform is built. Its behavior depends on the domain:

- **ECG, respiration, drinking:** check the channels to load. **The first checked channel is the primary analysis channel.** Check order sets the lane order. Use **Set as primary** (设为主通道) on another checked row to change the analysis target. Unchecking the primary promotes the next checked channel.
- **Sleep:** a sleep channel-role dialog asks for **EEG** and **EMG**; both are required. **AUX1** and **AUX2** are optional and display-only. TRUE matches channels by label when it can, and asks you to choose when labels are missing, duplicated, or conflicting. Only the selected channels are loaded; all loaded channels are displayed, but only EEG and EMG participate in staging.
- **Two-channel sleep recordings:** the three-state control is hidden; the two channels are treated as the EEG/EMG pair. For two-channel ECG, respiration, or drinking files, the role control remains available so you can correct the primary channel.

Reopen the picker with **Analysis > Channel Selection…** (分析 > 通道选择…) or the waveform's channel settings entry. Changing the loaded channels **reloads the recording and discards the current analysis result**. Rerun the analysis afterward.

### Segments

Multi-segment LabChart `.adicht` files show a **Segment** (片段) selector in the **Data** card. Switching segments re-reads that segment and discards the previous result. How a multi-record file opens initially depends on its size and the resident-memory limit: small files may be combined end-to-end, while large files load one record (the longest unless a record was requested). Use the Segment selector to switch records when it is available. Non-LabChart formats have no segment selector.

### Data card

The **Data** (数据) card shows the file name, format, active channel, sample rate, sample count, duration, and segment. Warnings such as a missing ECG channel or a low sample rate appear above the card. The status bar repeats the loaded interval and, when the recording was truncated, marks the span as truncated.

### Channel display names and colors

Right-click a channel name at the left of the waveform to change that channel's display name, color, and line width. Per-channel settings override per-domain and global settings. Clearing an override returns the channel to the defaults in **Settings > Appearance**.

## ECG and HRV

### Supported input

- LabChart `.adicht` (intended through the bundled ADInstruments SDK runtime; clean-machine verification pending)
- EDF/BDF
- NumPy `.npy` (defaults to 1000 Hz with a warning)
- Text `.txt`, `.csv`, `.tsv`, `.dat`

Companion files: `*.hrv_anno.json` HRV sidecars and optional ONNX model files.

### Workflow

1. Open the recording and select the **ECG** analysis mode.
2. Confirm the primary channel. In the channel picker, TRUE may pre-check a channel labeled ECG; among checked channels, the first checked channel is the primary analysis channel (use **Set as primary** to change it). If no ECG label is detected, TRUE uses the first loaded channel and shows a warning. Check that the selected channel is really the ECG signal.
3. Choose the **analysis model**:
   - **Default detector (no model selected)** uses the built-in Hamilton–Tompkins detector.
   - **Deep-learning model** uses an explicitly selected `.onnx` model. An explicit model that cannot be loaded is reported instead of silently falling back.
4. Choose the band preset and, if needed, adjust the detection parameters.
5. Run **Run detection analysis** (运行检测分析), press `F5`, or choose **Analysis > Run Analysis**.
6. Review the result tabs and correct peaks if necessary.
7. Export the report or per-beat data.

### Bands and species

The species is derived from the selected band; there is no separate species control.

| Preset | VLF upper | LF upper | HF upper | Derived species |
|---|---:|---:|---:|---|
| **Mouse circadian (default)** | 0.4 Hz | 1.5 Hz | 5.0 Hz | Mouse |
| **Thireau (Kubios-aligned)** | 0.15 Hz | 1.5 Hz | 5.0 Hz | Mouse |
| **Human standard** | 0.04 Hz | 0.15 Hz | 0.45 Hz | Human |

Double-click a VLF/LF/HF value to edit it; the edges must satisfy VLF < LF < HF. A band change marks the current result stale. **Frequency-domain values from different band presets are not directly comparable.** Custom presets are supported and persist across restarts.

### HRV Analysis Settings

Open **Analysis > HRV Analysis Settings…** or the sidebar's **Analysis settings…** (分析设置…) button. The dialog has four tabs:

- **Analysis:** pNN threshold, SDARR segment length, minimum beats per SDARR segment, and histogram bin width.
- **Beat classification (not connected):** RR and complexity thresholds are kept for reference, but the current backend performs beat classification automatically; the controls do not change results.
- **Beat detection:** typical QRS width, normalization window, peak height, and minimum period. These affect detection sensitivity; use a species preset when unsure.
- **Spectrum:** VLF/LF/HF upper bounds; the edges must be ordered.

The **Scheme** selector offers **Mouse short-term**, **Clinical human**, and **Custom**. Choosing a scheme overwrites the fields; editing any field switches the scheme to Custom. The SDARR segmentation convention is marked in the dialog as not yet verified against official LabChart results and is a project parameter only.

### Result tabs

After a successful run, the results panel shows:

| Tab | Content |
|---|---|
| **Metrics** (指标) | Time-domain, frequency-domain, nonlinear, and available respiratory metrics; the report quality state (good/degraded/unusable) and band label. |
| **Rich metrics** (富指标) | Additional literature-based metrics, including geometric, symbolic, entropy/DFA, and cosinor views where applicable. Missing values are shown with a reason instead of a placeholder zero. |
| **Phases** (阶段) | Multi-phase analysis: baseline/stimulation/recovery phases, phase metrics, phase comparisons, dynamic curves, and long-term analysis. |
| **Spectrum** (频谱) | Lomb–Scargle power spectrum. |
| **Trend** (时变) | Average heart rate, RMSSD, and SDNN over selectable windows (1 min, 3 min, 5 min, 1 h). |
| **RR series** (RR 时序) | RR intervals over time, with a mean-RR reference. |
| **Beats** (逐拍) | Per-beat table (time, RR, ΔRR). The table is capped for display; use the per-beat Parquet export for the full series. |
| **Poincaré** | RR(n) versus RR(n+1). |
| **Histogram** (直方图) | RR distribution with the configured bin width. |

If you change the channel, segment, band preset, or analysis parameters after a run, the result is marked stale. Rerun the analysis; stale results are not silently reused.

### Peak and noise editing

Enable **Edit peaks** (编辑峰) in the waveform toolbar:

- Click to add a peak.
- Drag a peak to move it.
- `A` adds a peak at the cursor; `S` moves the selected peak to the cursor; `D` deletes the selected peak.
- `C` deletes all peaks in the current box; `Esc` clears the box.
- `Ctrl` + drag marks a noise segment.
- `Ctrl+Z` / `Ctrl+Shift+Z` undo/redo peak edits.
- **Snap** controls how far TRUE looks for the strongest local extremum when adding or moving a peak.

Peak editing changes the analysis input. Rerun the analysis to refresh metrics. To persist corrected peaks and noise regions in the HRV sidecar, use the **Annotation File** tools (see [Annotations, projects, and autosave](#annotations-projects-and-autosave)).

### Peak annotation queue

**Peak annotation** (峰标注) opens a window-by-window review workflow:

- Move between windows with the left/right arrow keys.
- `Space` or `Enter` finalises the current window; `X` skips it as artifact; `R` reopens a final window as a draft.
- **Save** stores the current draft.
- **Apply to peak table** replaces the resident peak table with the peaks from all final windows. It is a two-step confirmation and cannot be undone; rerun the analysis afterward.
- **Export annotation package** writes a `true-anno/v1` package. Draft and skipped windows are excluded.

The queue is for review and training-data preparation; finalising a window does not by itself recompute HRV metrics.

### Long-term analysis

For ADICHT recordings of 24 hours or more, the **Phases** tab offers **Long-term analysis (file streaming)**. It streams the recording from disk instead of relying on the resident waveform prefix, and reports SDANN, the SDNN index, and day/night comparisons. The waveform may still show only the resident prefix; long-term results cover the file. Long-term streaming is currently limited to ADICHT recordings and requires a recording start time for the day/night comparison.

### ECG exports

From **File > Export**:

- **Excel Workbook…**: metrics plus a per-beat sheet.
- **PDF Report…**: a fixed four-page report. PDF export needs a CJK TrueType font; if none is found, set `TRUEHRV_PDF_FONT` to a suitable `.ttf` and retry.
- **CSV Report…**: metric/value pairs.
- **JSON Report…**: the full analysis result with detection and report provenance.
- **Per-beat Parquet Table…**: the full beat series (`sample_index`, `rri_ms`, `quality_flag`, `source`); requires at least two detected R peaks.
- **Current Waveform PNG…**: the current waveform view.

Report exports use a save dialog and append a numeric suffix instead of silently overwriting an existing file.

## Respiration

### Supported input

- emka `.mkt`
- Text `.txt`, `.csv`, `.tsv`, `.dat`
- LabChart `.adicht`
- Behavior annotation workbooks: XLSX, XLS, ODS (read); edits are written as XLSX

### Workflow

1. Open the recording and select **Resp** (呼吸).
2. Confirm the primary channel. Respiration analysis uses the selected analysis channel.
3. If a same-named behavior workbook is found, TRUE may ask whether to load it. You can also load it later from the behavior annotation tab.
4. Choose the analysis model. The default is morphology-derived detection and needs no model; optional respiration models can be selected from the sidebar.
5. Run **Run respiration analysis** (运行呼吸分析).
6. Review the result tabs, annotate behavior if needed, and export per-breath or summary results.

### Respiration metric channels

The **Respiration metric channels** (呼吸指标通道) card selects which derived metric lanes appear under the waveform. Available metrics include tidal volume (TV), minute ventilation (MV), breathing rate (f), inspiratory time (Ti), expiratory time (Te), peak inspiratory flow (PIF), peak expiratory flow (PEF), relaxation time (RT), enhanced pause (Penh), and mid-expiratory flow (EF50).

### Behavior annotation

Enable **Behavior annotation** (行为标注) in the waveform toolbar:

- Double-click the waveform to place the active box.
- Apply a label with the built-in shortcuts: `a` moving, `s` grooming, `3` sniff, `4` eupnea, `5` sleep, `6` wake-sigh, `7` sleep-sigh, `8` sigh candidate.
- Drag or resize the active box; the annotation grid follows the configured epoch length.
- `Delete` removes the selected annotation; `Ctrl+Z` / `Ctrl+Y` undo/redo.
- **Ctrl+S** writes the behavior annotation workbook to the companion file.

The annotation labels, colors, order, and shortcuts can be edited in the **Annotation labels** card and in **Settings > Annotation**. Custom labels are saved with the workbook. If the workbook contains labels outside the current label table, TRUE shows a warning instead of silently dropping them.

Companion workbook naming:

- A same-name `.xlsx` next to the recording is reused.
- Otherwise TRUE creates `<stem>_behavior.xlsx`.
- XLS and ODS inputs are read but not overwritten in their original format.

### Result tabs

| Tab | Content |
|---|---|
| **Metrics** (指标) | Breath count, breathing rate, tidal volume, inspiratory/expiratory timing, and channel summaries. |
| **Summary** (汇总指标) | Rich respiration summary derived from the real per-breath table; unavailable metrics are listed with a reason. |
| **Breaths** (逐呼吸) | Per-breath parameter table in the emka column convention. The display is capped; export for the full table. |
| **Spectrum** (频谱) | Respiration spectrum. |
| **Signal quality** (信号质量) | Per-channel signal-quality and artifact views. |
| **Special events** (特殊事件) | Sigh, pause, sniff, and related event review. |
| **Behavior annotation** (行为标注) | Editable behavior annotation timeline and statistics. |
| **Rich metrics** (富指标) | Additional respiration metrics and distributions. |

### Respiration exports

- **Export per-breath parameters** (导出逐呼吸参数): 26 per-breath columns using the emka convention (Ti/Te/PIF/PEF/TV/EV/RT and related fields).
- **Export annotation analysis workbook** (导出标注分析工作簿): a five-sheet workbook (events, per-minute bins, summary, not applicable, parameters).
- **Export results** card: current-domain metrics as XLSX.
- **GraphPad preset**: breathing-rate trend (XY), ready to import in Prism.
- **File > Export > Per-breath Parameters (Excel)…** is also available when a respiration result exists.
- Crop/export: text, MKT, and LabChart sources can be cropped to TXT, EDF+, or HDF5. HDF5 is this project's own layout; use EDF+ to exchange data with LabChart.

## Sleep

### Supported input

- EDF / EDF+ / BDF EEG/EMG recordings
- Same-name SleepSign `.db3` scores or `<stem> scores.db3`
- Hypnos `.deepsleep` annotation files
- Sleep scoring workbooks: XLSX, XLS, ODS (read); score exports use XLSX, CSV, or a new DB3 file

DB3 export writes a new file and refuses to overwrite an existing target; TRUE does not modify the source recording or its companion score file.

### Workflow

1. Open the EDF/BDF recording and select **Sleep** (睡眠).
2. Assign the **EEG** and **EMG** channels in the sleep channel-role dialog. Both are required. AUX1/AUX2 are optional display channels.
3. Choose the **staging method**:
   - **Threshold rules** (阈值规则): EEG/EMG thresholds with median filtering and minimum-duration post-processing. This method does not use a model.
   - **Deep-learning model** (深度学习模型): an ONNX staging model; analyses the full recording and requires the ONNX Runtime and a model file.
4. Choose the **epoch length** in the waveform toolbar. The staging grid and hypnogram follow this value; rerun staging after changing it.
5. If a same-named DB3 or `.deepsleep` file is found, TRUE may prompt to load it. You can also use **Load score file** (载入评分文件) in the Sleep results card.
6. Run **Run sleep staging** (运行睡眠分期). The button follows the selected method: **Run sleep staging (threshold)** or **Run sleep staging (deep learning)**.
7. Review the metrics, hypnogram, and agreement with DB3, then score or correct stages if needed.

The threshold and deep-learning results are mutually exclusive on screen: switching the method clears the other result to avoid mixing two staging conventions.

### Results and manual scoring

- The Sleep results card shows the number of epochs, total duration, Wake/NREM/REM epoch counts and percentages, and — when a DB3 score is loaded — agreement and kappa.
- The **Hypnogram** (分期序列) tab shows the stage sequence and the scoring grid.
- Default scoring keys: `W` Wake, `N` NREM, `R` REM, `U` Undefined/unscored. These can be changed in **Settings > Annotation**.
- `F9` / `F10` jump to the next/previous unscored epoch.
- `Delete` / `Backspace` clear the current epoch score; the configurable clear-annotation key can clear annotations inside a waveform selection.
- `Space` accepts the current region preview where applicable.
- `Ctrl+Z` / `Ctrl+Y` undo/redo scoring changes.
- **Ctrl+S** writes the score workbook. The write-back is refused if the scoring document is not bound to the current recording.

Manual scores take precedence over model scores in the export source when manual annotations exist. DB3 and `.deepsleep` scores remain separate sources and are not silently merged.

### Sleep exports

- **Export XLSX** / **Export CSV**: per-epoch scores.
- **Export DB3**: per-epoch scores as a new SleepSign DB3 file. TRUE refuses to overwrite an existing target; the source recording and its companion score file are not modified.
- **Export full Excel report**: a multi-sheet report (summary, per-epoch, per-minute, time bins, day/night, state transitions) with configurable sheets.
- **GraphPad preset**: hypnogram (XY) and stage durations (Column), ready for Prism.

## Drinking (lick)

### Supported input

- LabChart `.adicht` multi-channel recordings. Drinking data is usually stored alongside lick-contact, Laser, and other channels.

### Workflow

1. Open the recording, select **Drink** (饮水), and load the drinking channel plus any auxiliary channels (for example a Laser channel) in the channel picker.
2. Confirm the primary analysis channel. Drinking analysis runs on this channel; auxiliary channels are displayed only.
3. Choose the analysis mode:
   - **Dual bottle (positive/negative peaks + preference)** is the default.
   - **Single bottle (positive peaks)** for a single-bottle session.
4. For dual-bottle analysis, set the two bottle names. Peak polarity is fixed: positive peak = bottle 1, negative peak = bottle 2.
5. Adjust detection thresholds or the analysis model if needed.
6. Run **Run drinking analysis** (运行舔水分析).
7. Review metrics, bursts, and the lick raster; annotate peaks if needed; export the results.

### Results

The drinking result tabs are **Metrics** (指标), **Bursts** (爆发), **Lick raster** (舔水时序), and **Rich metrics** (富指标). Depending on the loaded channels and mode, the metrics can include:

- Lick count and rate.
- Bursts, meals, within-burst rate, and mean lick duration.
- Estimated volume and cumulative volume.
- Dual-bottle preference ratio.
- Laser on/off comparison: stimulation ratio and p value when a Laser channel is available.

Missing values are shown with a reason; they are not silently replaced with zero.

### Drinking annotation

**Peak annotation** opens the review queue for drinking peaks. You can prefill draft windows with the drinking model, review and finalise windows, and export a `true-anno/v1` annotation package. The package excludes draft and skipped windows. The **Current drinking model** is read-only in Settings; manage model files in the model library.

### Drinking exports

- **Export results** card: current-domain metrics as XLSX.
- **GraphPad preset**: cumulative drinking volume (XY), ready for Prism.
- **Export annotation package** from the annotation queue.
- LabChart crop/export from **File > Export > LabChart Crop and Export…**.

## Annotations, projects, and autosave

### Annotation carriers

The top-bar **Open Annotation** control opens an annotation or score file (for example JSON, XLSX, or DB3) as a reference overlay; it does not change the current analysis. The separate **Annotation File** control opens the HRV annotation tools used to save/load sidecars and export training samples.

TRUE uses several different annotation carriers. They are not interchangeable.

| Carrier | Where it lives | What it holds |
|---|---|---|
| HRV sidecar (`*.hrv_anno.json`) | Next to the recording: `<stem>_r<record>_c<channel>.hrv_anno.json` or `<stem>.hrv_anno.json` | Corrected R peaks, noise regions, analysis selection, source reference, and source fingerprint. One-based record/channel numbers. |
| Behavior workbook | Next to the recording: `<stem>.xlsx` or `<stem>_behavior.xlsx` | Respiration behavior intervals. XLSX/XLS/ODS are read; edits are written as XLSX. |
| Sleep scores | Where you open or save them: `<stem>_sleep.xlsx`, `.db3`, `.deepsleep` | Per-epoch sleep stages. DB3 export saves a new file and refuses to overwrite an existing target. |
| Review-queue archive | `%APPDATA%\com.truehrv.desktop\annotation\<domain>\<stem>__r<record>__c<channel>.json` | Window-by-window HRV or drinking review state. Up to 10 versioned backups under `backups\auto`. |
| Annotation export package | Default under `%APPDATA%\com.truehrv.desktop\annotation\export\<timestamp>-true-anno\` | `true-anno/v1` training/review packages of finalised windows. |
| Project payload | Inside the `.sl` project | Annotation payloads saved as part of project state. |

To save HRV corrections, open the **Annotation File** (标注文件) tools in the top bar, make a time selection, and use **Save annotation** (保存标注). The sidecar path and peak count are reported. **Load** and **Apply** restore a sidecar into the resident peak table; applying can replace the current peaks, so confirm after checking the source fingerprint.

### Projects

A `.sl` project stores open recordings by reference, view state, model choices, settings overrides, and annotation payloads. It does not embed waveform samples.

- **Save Project…** (`Ctrl+Shift+S`) opens a save dialog and writes the `.sl` file.
- **Open Project…** (`Ctrl+Shift+O`) restores the project's tabs. Missing source recordings are reported; available tabs can still open.
- New project saves and autosave drafts are plaintext JSON (the current format since 2026-12-08); legacy sealed projects remain readable when the Windows-user keyring is available. Plaintext saves are not encrypted by TRUE; use Windows disk encryption if you need encryption at rest.
- A legacy sealed project may not open under a different Windows account or machine, even if the project file is intact, because the keyring may not decrypt there. New plaintext saves do not depend on the keyring. Export critical annotations and results to CSV/XLSX/JSON before moving work.
- Do not copy only the `.sl` file and expect the recordings to travel with it; keep the source recordings and their companion files.

### Autosave

- `.hmu` autosave drafts are written next to the source recording (`<stem>.hmu`) or, when no source is associated, under `%APPDATA%\com.truehrv.desktop\autosave\current.hmu`.
- The default interval is 300 seconds. **Settings > General > Autosave** accepts 60–3600 seconds; 0 disables autosave.
- When a draft is found on reopen, TRUE shows the draft time, the project time (if any), and the risk. **Restore** is offered only when the draft is newer or the project is missing; otherwise you can **Ignore and delete** or choose **Later**.
- Autosave is recovery data, not a backup. A successful project save clears the drafts captured by that save.

### Clearing annotations

**Tools > Clear Sleep/Respiration Annotations…** removes sleep and respiration annotations from the current file. It does not remove HRV sidecars. HRV sidecars, behavior workbooks, and score files are ordinary files; back them up before deleting or clearing.

## Settings and models

Open **Tools > Settings…** (工具 > 设置…). The Settings Center groups its tabs as follows:

| Group | Tabs |
|---|---|
| **Appearance** | Appearance |
| **Behavior** | General, Shortcuts |
| **Analysis** | ECG analysis, Sleep, Drinking, Performance, Annotation, Baseline stability |
| **System** | Models, Storage, Updates, Model library |

### General

- **Language**, **interface font size**, and the **day/night boundary**.
- **Annotation follow anchor** for sleep annotation navigation.
- **Autosave interval** (0 = off; 60–3600 seconds; default 300).
- **Companion-annotation import prompt** reset.
- **Clear all preferences…**: restores theme, colors, thresholds, labels, recent directories, open tabs, view/panel layout, model path/history, baseline settings, and export options to defaults. It does not delete data or annotation files.
- **Associate `.sl` project files**: registers the current-user open-with handler. Double-clicking a `.sl` file in Explorer then opens TRUE.

### Models

The **Models** tab covers:

- **Default HRV (R-peak) model**: the same selection as the sidebar detector picker.
- **Custom model path**: pin a single `.onnx` file. This applies only when the sidebar does not explicitly select a model.
- **Drinking (Lick) model**: read-only; the drinking pipeline manages it.
- **Model confidence thresholds**: per domain; threshold changes recolor cached inference probabilities where available and otherwise apply on the next analysis.
- **Actual model source**: the model or custom path used by the latest analysis.

The **Model library** tab lists models by domain. You can search, show only enabled models, import an `.onnx` file into a domain, set a per-domain default, enable/disable a model, and archive a model. Archiving moves the file to an archive path; it does not physically delete it.

Approved sleep and sigh models are bundled for sleep and sigh analysis. The HRV R-peak ONNX model is excluded; the built-in detector remains available. TRUE does not download models automatically. If a required model or runtime is missing, the analysis reports an error.

### Analysis settings

- **ECG analysis**: default ECG parameters.
- **Sleep**: staging method, epoch grid, and per-stage thresholds for the threshold method.
- **Drinking**: bottle mode, detection thresholds, and bottle names.
- **Performance**: analysis share of this machine (5–100% in 5% steps; thread count is derived from logical cores, capped at 64). Changes take effect after restart.
- **Baseline stability**: stabilization algorithm and parameters per analysis domain.
- **Annotation**: annotation colors and sleep-stage scoring shortcuts.

**Analysis > HRV Analysis Settings…** is the detailed pre-run dialog for pNN, SDARR, histogram bin width, beat detection, and spectrum bands. It is separate from the default ECG parameters in Settings.

### Storage and updates

- **Storage**: analysis cache (`.hrvcache`) location and inference score cache location, limits, and clear actions. The analysis cache is derived and rebuildable; it is not a backup.
- **Updates**: current version, update source/manifest URL, manual **Check for updates** (also in **Help > About TRUE**), and the startup-check toggle. The published-release 0.1.0 update path, bad-signature rejection, and preservation checks passed on 2026-12-09; a genuine 0.1.0 → 0.2.0 upgrade remains pending. See [Updates](updates.md).

## Export formats

Export availability depends on the domain and on a completed analysis. Report and crop exports use a save dialog or output-folder picker; if the chosen name already exists, TRUE appends a numeric suffix instead of silently overwriting. Annotation/score save actions update their companion workbooks; exports write new files.

| Domain / action | Formats | Content and preconditions |
|---|---|---|
| ECG / HRV report | CSV, JSON, XLSX, PDF, Parquet | CSV metric/value pairs; JSON full result; XLSX metrics + per-beat sheet; PDF fixed four-page report (CJK font required); Parquet per-beat table (requires ≥2 R peaks). |
| ECG waveform | PNG | Current waveform view. |
| Respiration results | XLSX | Current-domain metrics; rich-metric tables also offer CSV/XLSX. |
| Respiration per-breath | XLSX | 26 per-breath columns in the emka convention. |
| Respiration annotation analysis | XLSX | Five sheets: events, per-minute bins, summary, not applicable, parameters. |
| Respiration GraphPad | Prism-ready tables | Breathing-rate trend (XY). |
| Sleep scores | XLSX, CSV, DB3 | Per-epoch scores. DB3 export saves a new file and refuses to overwrite an existing target. |
| Sleep full report | XLSX | Multi-sheet report: summary, per-epoch, per-minute, time bins, day/night, state transitions. Configurable sheets. |
| Sleep GraphPad | Prism-ready tables | Hypnogram (XY) and stage durations (Column). |
| Drinking results | XLSX | Current-domain metrics; rich-metric tables also offer CSV/XLSX. |
| Drinking GraphPad | Prism-ready tables | Cumulative drinking volume (XY). |
| Drinking annotation | `true-anno/v1` package | Finalised windows only; drafts and skipped windows are excluded. |
| Crop (text/MKT/LabChart) | TXT, EDF+, HDF5, `.adicht` | Text/MKT/LabChart sources can be cropped to TXT, EDF+, or HDF5. LabChart crop/export writes `.adicht`. HDF5 is this project's own layout; use EDF+ for exchange. |

### Batch processing

- **Tools > Batch Directory…** scans the current recording's directory, runs the current domain's pipeline on every file of the same type, and exports a summary table. Batch progress and cancellation appear in the sidebar/status bar.
- **Tools > Group Statistics…** splits the successful files from the latest batch by filename keywords and runs Mann–Whitney U / Kruskal–Wallis comparisons.
- **Tools > Batch Extract DB3 Scores…** extracts DB3 scores in bulk without modifying the original score files.

## Backups and privacy

TRUE processes recordings locally. It does not require an account, does not upload recordings or analysis results, and contains no analytics or telemetry reporting client. The intended network activity is the release update check/download and, if WebView2 is missing, the installer's Microsoft bootstrapper. See [Data and privacy](data-and-privacy.md) for the full statement.

### Where data lives

| Data | Default location |
|---|---|
| Settings and preferences | `%APPDATA%\com.truehrv.desktop\settings.json` |
| Imported models and metadata | `%APPDATA%\com.truehrv.desktop\models\` and `model-library.json` |
| HRV annotation sidecars | Next to the source recording: `<stem>[_r<record>_c<channel>].hrv_anno.json` |
| Projects | Wherever you save the `.sl` file |
| Autosave drafts | `<source folder>\<stem>.hmu`, or `%APPDATA%\com.truehrv.desktop\autosave\current.hmu` |
| Review-queue archives | `%APPDATA%\com.truehrv.desktop\annotation\<domain>\` |
| Annotation export packages | `%APPDATA%\com.truehrv.desktop\annotation\export\<timestamp>-true-anno\` |
| Project keyring | `%APPDATA%\com.truehrv.desktop\project-key.bin` plus generation backups |
| Logs | `%LOCALAPPDATA%\TRUE\logs\true.log.<date>` |
| WebView2 profile and local cache | `%LOCALAPPDATA%\com.truehrv.desktop` |
| Windowed analysis caches | Next to the source: `<stem>[_r<record>_c<channel>].hrvcache\` |
| Behavior workbooks | Next to the source recording: `<stem>.xlsx` or `<stem>_behavior.xlsx` |
| Sleep score and workbook files | Wherever you open or save them (for example `<stem>_sleep.xlsx`, `.db3`, `.deepsleep`) |
| Exports | Wherever you save them |

### What to back up

1. **Source recordings and companion files.** Keep each recording with its `*.hrv_anno.json`, `.hmu`, behavior workbook, `.db3`, and `.deepsleep` files. Preserve the base names.
2. **Projects.** Copy every `.sl` file you need.
3. **Application configuration, if you need it.** Copy `%APPDATA%\com.truehrv.desktop`. This includes settings, imported models, review-queue archives, annotation exports, and the project keyring. Treat it as sensitive.
4. **Exports.** Copy CSV, XLSX, JSON, PDF, Parquet, PNG, and other outputs you created.
5. **Caches are optional.** `.hrvcache` folders can be rebuilt; do not treat them as a backup.

### File format and moving data

- New `.sl` projects and `.hmu` autosaves are **plaintext JSON** (the current format since 2026-12-08). Legacy sealed projects can still be opened when the Windows-user keyring is available. Settings, logs, sidecars, review-queue archives, workbooks, caches, and exports are ordinary local files and are not encrypted by TRUE. Use Windows disk encryption or your laboratory's controls if you need encryption at rest for those files.
- The project keyring is protected with Windows DPAPI for the current Windows user. A legacy sealed project may not open under another account or machine; new plaintext saves do not depend on the keyring. If you must move work, copy the source recordings and companion files, copy the `.sl` file, and export critical annotations/results to CSV, XLSX, or JSON as an independent copy.
- Do not delete the keyring while legacy sealed projects still need it. Losing it can make those projects and autosaves permanently unreadable.

### Upgrade and uninstall

Overwrite installation and normal uninstall are intended to preserve settings, projects, recordings, annotations, and exports. Preservation passed byte-for-byte on 0.1.0 on 2026-12-09; a 0.2.0 overwrite/uninstall run remains an acceptance item. Back up important work before upgrading, uninstalling, or repairing. The custom uninstaller has no "delete app data" option; logs, caches, the WebView2 profile, and the application configuration folder may remain and can be removed manually after backing up.

Logs are local but can contain file paths, recording names, model identifiers, and error details. Review and redact them before sharing. TRUE does not implement guaranteed secure deletion.

## Troubleshooting and help

| Symptom | Where to look |
|---|---|
| Windows SmartScreen or unknown publisher | [Troubleshooting: SmartScreen](troubleshooting.md#windows-smartscreen-and-unknown-publisher) |
| Blank window, WebView2 error, or app does not start | [Troubleshooting: WebView2](troubleshooting.md#webview2-problems) and [startup problems](troubleshooting.md#startup-and-relaunch-problems) |
| `.adicht` file will not open | [Troubleshooting: LabChart `.adicht` support](troubleshooting.md#labchart-adicht-support) |
| Update check fails or an update signature is refused | [Troubleshooting: network/update](troubleshooting.md#network-and-update-check-failures) and [signature failures](troubleshooting.md#signature-verification-failures) |
| Need the logs | **Tools > View Logs…** (`Ctrl+Shift+L`); see [Troubleshooting: logs](troubleshooting.md#logs) |
| `.npy` time axis looks wrong | [FAQ: `.npy` sample rate](faq.md#why-does-my-npy-file-show-the-wrong-time-axis) |
| Which formats can I open? | [FAQ: recording formats](faq.md#which-recording-formats-can-i-open) |
| ADI SDK, models, or ONNX Runtime missing | [FAQ: bundled components](faq.md#are-the-adi-sdk-models-and-onnx-runtime-included) |
| PDF export fails with a CJK font error | Set `TRUEHRV_PDF_FONT` to a CJK TrueType font (for example a SimHei-compatible `.ttf`) and retry. |
| Analysis result is stale | The channel, segment, band preset, or parameters changed. Rerun the analysis. |
| Export button is greyed out | Run the current domain's analysis first; per-beat Parquet also needs at least two R peaks. |
| Project will not open after moving it | The source recording may be missing, or a legacy sealed project's keyring may not decrypt under the current Windows account. Restore a backup and test on a copy. See [Data and privacy](data-and-privacy.md#projects-autosave-and-file-format). |

**In-app help:** **Help > Shortcuts and Terms…**, **Help > Memory and Performance…**, and **Help > About TRUE…** (version). The About dialog shows the TRUE version to include in a report.

**Report a problem:** use `https://github.com/BuTrue/TRUE/issues/new/choose` for installation, update, and reproducible application problems; choose **Bug report** for application problems or **Documentation issue** for corrections. Include the TRUE version, Windows version, exact steps, and exact error text. Do not attach confidential recordings, personal data, credentials, license files, or private configuration. Report security vulnerabilities through the repository's **Security** tab and private vulnerability reporting rather than a public issue. See [Security and trust](security.md).

## Known limitations and what is not verified

- **TRUE 0.2.0 is published.** The release notes describe the published scope and the validation items still pending.
- **0.1.0 updater and preservation checks passed; the genuine 0.2.0 upgrade is still pending.** The published-release 0.1.0 update path, rejection of an unsigned or tampered update, and preservation across overwrite install/uninstall passed on 2026-12-09. A genuine 0.1.0 → 0.2.0 in-app upgrade and a 0.2.0 overwrite/uninstall run remain acceptance items; keep backups.
- **Clean-machine LabChart `.adicht` opening is pending.** The published package includes the license-cleared, hash-matched ADInstruments SDK runtime and its notice. Do not substitute a DLL from another source.
- **Bundled ONNX assets are included.** Approved sleep and sigh models and the ONNX Runtime are bundled. The ONNX Runtime DLL's byte-level provenance and license are verified (SHA-256-identical to the DLL in the official PyPI CPU wheel `onnxruntime-1.26.0`, MIT notices preserved); clean-machine runtime acceptance is still pending. The HRV R-peak ONNX model is excluded; the built-in detector remains available. Other optional models may require additional files.
- **The English UI is partial.** The shell is translated; some analysis panels still show Chinese labels.
- **The 0.2.0 installer is not Authenticode-signed.** SmartScreen may warn. The installer is per-user; an unexpected administrator prompt is a reason to re-check the download.
- **No automatic rollback.** Keep backups and earlier installers if you may need to return to a previous version. Older versions may not read projects saved by a newer version.
- **Large recordings may be shown as a bounded working window.** The status bar reports the loaded interval; ordinary analysis covers that interval. Long-term streaming is available only where the domain supports it (for ECG, ADICHT recordings of 24 hours or more).
- **Not a medical device.** TRUE reports computational measurements for research and laboratory data; it does not provide automated diagnosis or replace clinical judgment.
- **No compliance certification.** The documentation describes intended behavior and source-level findings; it is not a claim of HIPAA, GDPR, or other compliance.

For the current release status, see [Release notes](release-notes.md), [Updates](updates.md), and the official release pages ([GitHub](https://github.com/BuTrue/TRUE/releases) or [Gitee](https://gitee.com/MeRanSeTi/TRUE/releases)).
