# Updating TRUE

TRUE is a Windows desktop application for physiological signal analysis. This page describes how TRUE 0.2.12 checks for updates, what it verifies before installing one, and what happens to your data.

## Release status

**Status: TRUE 0.2.12 published on both channels (30 December 2026).** This page describes the update behavior of TRUE 0.2.12. The dual update channel (the same signed release on GitHub and Gitee) introduced in 0.2.6 and the release-notes card introduced in 0.2.7 are unchanged in 0.2.12. TRUE 0.2.12 fixes water Ctrl+S failing on the first press with a file-busy/damaged message and leaking `.sl.tmp-` / `.hmu.tmp-` files into experiment folders, Ctrl+S writing to another recording's `.sl` instead of `xxx.sl`, `.sl` restores opening the wrong recording, and mere file open causing `.hmu` autosave churn.

0.2.12 targets GitHub `BuTrue/TRUE` v0.2.12 and Gitee `MeRanSeTi/TRUE` v0.2.12; its signed build passed independent minisign verification, the 7z-extracted installer-payload GUI E2E, the hotfix-specific real-GUI E2E and the real-GUI end-to-end matrix, and it is now published on both channels; a published 0.2.11 client detected 0.2.12 on both GitHub and Gitee channels in post-publication live verification. Earlier status for 0.2.11: published on both channels (30 December 2026); its signed build passed minisign verification. Earlier status for 0.2.8: published on both official channels (25 December 2026) and its signed build passed minisign verification. Earlier status for 0.2.7: published on both official channels and its signed build passed minisign verification. For 0.2.6: published on both channels and verified as follows; the tag-pinned installer URLs and `.sig` files hash-match locally, and both `latest.json` manifests reported 0.2.6 with the same verified signature (key ID `0648F100CEF895D5`). The isolated installer suite passed 15 / 0 / 1 (the blocked item, a restart on a private window station, was later covered on WinSta0): fresh install, 0.2.5 → 0.2.6 upgrade, downgrade refusal, uninstall preservation, and real-user non-interference. The live post-publication WinSta0 updater end-to-end run passed for both selected channels. Still open: clean-machine installation (including clean-machine `.adicht` import) and Authenticode signing; bad-signature rejection and network-fallback are unit-tested, not run live. Earlier releases established the update path: the published-release 0.1.0 update, signature-rejection, overwrite-install, and uninstall-preservation run passed end-to-end on 2026-12-09.

| Area | Status |
|---|---|
| Windows x64 NSIS installer, current-user install, WebView2 online bootstrapper | Signed 0.2.12 build passed minisign, installer-payload GUI E2E and the real-GUI E2E matrix; isolated install/upgrade/uninstall passed on 0.2.6 (not re-run on clean accounts for 0.2.12); clean-machine verification pending |
| Startup check and manual checks from About or Settings > Updates | Implemented; exercised in the 0.1.0 published-release E2E run |
| Dual update channel (GitHub + Gitee; auto / Gitee / GitHub) | Implemented in 0.2.6; live post-publication download verified on both channels (WinSta0) |
| Update signature verification | Independent minisign verification of the 0.2.12, 0.2.11, and 0.2.10 builds passed; bad-signature rejection verified on 0.1.0 (2026-12-09) |
| Download, install over the current version, relaunch | Verified on 0.2.6 (isolated install/upgrade/uninstall plus live updater E2E on both channels, WinSta0); published 0.2.8 → 0.2.9 update check verified live on both GitHub and Gitee (popover + `update_check_channel`); full 0.2.12 installer-restart install E2E pending |
| NSIS downgrade refusal | Fixed and verified in 0.2.6 |
| Bundled ADI SDK for LabChart `.adicht` | License-cleared, hash-matched copy bundled with its vendor notice; clean-machine end-to-end testing still pending |
| Settings, projects, and annotation preservation | Isolated installer/upgrade/uninstall preservation passed for 0.2.6; a clean-machine run remains pending |

Button and status labels in this page describe the implemented update UI; minor wording may change between releases.

## Requirements

- Windows 10 or Windows 11, 64-bit (x64).
- Microsoft Edge WebView2 Runtime. Windows 11 normally includes it; Windows 10 may not. The installer can download it if needed (see [WebView2 and the online bootstrapper](#webview2-and-the-online-bootstrapper)).
- An internet connection for update checks and downloads. The first install also needs internet if WebView2 is missing.
- Enough free space on the system drive for the installer and temporary files.
- No administrator rights are expected: the custom NSIS installer is designed to install for the current user under `%LOCALAPPDATA%\Programs\TRUE`.

This release targets Windows x64 only. It is not a macOS, Linux, or Windows ARM64 build.

## How TRUE checks for updates

TRUE has two official release channels: **GitHub** (`https://github.com/BuTrue/TRUE/releases/latest`) and **Gitee** (`https://gitee.com/MeRanSeTi/TRUE/releases`). It is designed to check at startup and when you ask it to; it does not continuously poll.

### Update channel

Choose the channel in **Settings > Updates**. The values are **auto**, **gitee**, and **github**.

- **auto** (the default) prefers Gitee and, if a check or download fails at the transport level, can fall back to the other official channel.
- **gitee** and **github** prefer the selected mirror and also have transport-level fallback to the other official channel.

Fallback applies only to transport failures and only within the same version: a download that fails for transport reasons may retry the other mirror for the same release. Signature and version failures never switch mirrors — a release that fails signature or version verification is refused, not retried elsewhere. Both channels publish the same signed installer and signature, so the update you install is identical whichever channel serves it.

The manifests TRUE reads are:

- GitHub: `https://github.com/BuTrue/TRUE/releases/latest/download/latest.json`
- Gitee (stable): `https://gitee.com/MeRanSeTi/TRUE/raw/update/latest.json`

Release asset URLs are pinned to a version tag, so a downloaded installer always corresponds to the release it belongs to. You can also download manually from either official release page.

### Startup check

The startup check is implemented and enabled by default; it can be disabled in **Settings > Updates**. It was exercised in the published-release 0.1.0 E2E run. When enabled, TRUE checks shortly after startup in the background for a newer release.

- The check does not block the window or interrupt analysis.
- If no update is available, TRUE stays quiet; the result remains available in **About TRUE** and **Settings > Updates**.
- If an update is available, TRUE shows a non-blocking notice announcing the new version and directing you to **About TRUE** or **Settings > Updates** for details. It does not download or install anything until you choose to continue.
- If the check fails (offline, proxy, or the selected update channel unreachable), TRUE also stays quiet; the error is shown in those update panels and the application remains usable. You can retry from either panel.

### Manual checks from About or Settings > Updates

Manual checks are implemented in both **Help > About TRUE** and **Settings > Updates**. They were exercised in the published-release 0.1.0 E2E run.

1. Open **Help > About TRUE**, or open **Settings > Updates**.
2. Check the version shown at the top.
3. Select **Check for updates**.
4. TRUE shows one of: checking, up to date, update available (with version and notes), or a check error.

Both locations use the update channel configured in **Settings > Updates**. If you install an update offered by the check, the updater applies the same signature verification. It is the quickest way to confirm whether a new version exists.

## Installing an update

The download, install, and relaunch flow passed end to end on the published 0.1.0 release on 2026-12-09. For 0.2.6, isolated installer/upgrade/uninstall preservation passed, and the live post-publication updater end-to-end run passed for both channels on WinSta0. The intended flow is:

When an update is available:

1. Review the new version and release notes.
2. Choose **Download and install**.
3. TRUE downloads the signed installer from the selected channel's public release assets and shows progress.
4. Before running the installer, TRUE verifies its update signature. If verification fails, TRUE is designed to refuse the install and report an error.
5. The installer replaces the application files in place, for the current user. It is expected not to remove your settings, projects, or annotations.
6. TRUE restarts and shows the new version in **About TRUE**.

If you close the notice or decline the update, TRUE continues on the installed version. The next startup check may offer the update again.

Save your work before starting an update. The application restarts during installation, and autosave is not a substitute for saving.

## Release assets

Each release publishes the same assets on both official channels, with names pinned to the version tag. The installer and signature follow the `TRUE_<version>_x64-setup.exe` and `TRUE_<version>_x64-setup.exe.sig` naming.

| Asset | Purpose |
|---|---|
| `TRUE_<version>_x64-setup.exe` | Windows NSIS installer. The updater is designed to download and run this same signed installer. |
| `TRUE_<version>_x64-setup.exe.sig` | Minisign signature for the updater. It is not a separate installer and is not run manually. |
| `latest.json` | Update manifest read by TRUE. It is generated by the release tooling, not by the Tauri CLI. |
| Checksum file | SHA-256 integrity check for downloads; published as `SHA256SUMS.txt`. |

Only the `.exe` is needed for a manual install. Do not rename or edit the `.exe.sig` or `latest.json`.

## Two different signatures

Windows and TRUE check two different things. A warning from one does not mean the other failed.

| Check | What it verifies | When it runs | If it fails |
|---|---|---|---|
| Windows SmartScreen / Authenticode | The publisher identity and reputation of the installer, based on a Windows code-signing certificate | When you run the installer | Windows may warn about an unknown publisher or an unrecognized app; you decide whether to trust the file |
| TRUE update signature (Tauri/minisign) | That the installer used for an update was signed with TRUE's update key and was not altered after signing | Before TRUE installs an in-app update | TRUE is designed to refuse the update |

Key points:

- TRUE is not Authenticode-signed; a commercial code-signing certificate is outside its release scope. Windows may therefore show **Unknown publisher** or **Windows protected your PC**.
- The updater signature check is implemented and separate. An unsigned Windows installer does not remove the updater-signature check.
- The updater signature does not give Windows a publisher identity, and it does not remove SmartScreen warnings. SmartScreen and the updater signature solve different problems.
- Manual installer downloads are not checked by the in-app updater. Download only from an official release page (GitHub or Gitee), and compare the published SHA-256 checksum. A checksum detects a corrupted download; it is not a publisher identity check.
- Do not disable SmartScreen globally, and do not bypass a signature-verification error. See [Troubleshooting](troubleshooting.md) if Windows or TRUE refuses the update.

## WebView2 and the online bootstrapper

TRUE uses Microsoft Edge WebView2 to display its interface.

- Windows 11 normally includes WebView2.
- Windows 10 may not. If WebView2 is missing, the TRUE installer runs Microsoft's WebView2 bootstrapper, which downloads and installs the runtime. This is the configured online `downloadBootstrapper` behavior.
- Because the bootstrapper downloads from Microsoft, the first install needs an internet connection on a machine without WebView2. The installer does not embed the offline WebView2 runtime.
- On a machine that is offline, install the Microsoft Edge WebView2 Runtime first (Microsoft publishes an Evergreen standalone installer), then run the TRUE installer.
- If WebView2 is already installed, TRUE can use the installed runtime without downloading it again. The updater is designed to run the same NSIS installer, which also uses the online bootstrapper, but a running TRUE already has WebView2.

## What is preserved

The release is designed so that an overwrite install and a normal uninstall do not remove your work. Preservation passed byte-for-byte on 0.1.0 on 2026-12-09, and isolated installer/upgrade/uninstall preservation passed for 0.2.6; a clean-machine run remains an acceptance item.

| Data | Where it lives | Expected effect of an update |
|---|---|---|
| Settings | Your Windows user profile (Roaming AppData), outside the install folder | Expected to be preserved |
| Projects (`.sl`) | Wherever you saved them | Expected to be preserved; the installer is expected not to touch them |
| Annotations | Saved in projects and in files you export | Expected to be preserved |
| Source recordings | Wherever they are stored | Expected to be unchanged by TRUE updates |
| Exported tables and reports | Wherever you saved them | Expected to be preserved |
| Temporary caches | Application data | May be rebuilt after an update; the first launch may be slower |

Notes:

- Project files (`.sl`) store analysis state, view memory, settings overrides, and annotation payloads, not the waveform samples. Keep the source recordings accessible; a project reopens them by reference.
- The custom NSIS uninstaller is designed to remove application files from `%LOCALAPPDATA%\Programs\TRUE` and has no "delete app data" option; settings are expected to remain in your user profile, and projects, annotations, and source recordings remain where you saved them. This preservation behavior passed on 0.1.0 on 2026-12-09 and in isolated 0.2.6 installer/upgrade/uninstall checks; a clean-machine run remains pending.
- Back up projects and exported annotations before a downgrade, manual cleanup, or repair that removes application files.
- Do not store the only copy of important work inside the installation folder.

## Manual installation

If you prefer not to use the in-app updater:

1. Open the latest release on [GitHub](https://github.com/BuTrue/TRUE/releases/latest) or [Gitee](https://gitee.com/MeRanSeTi/TRUE/releases).
2. Download the `.exe` installer (`TRUE_<version>_x64-setup.exe`). The matching `.exe.sig` and `latest.json` assets are for the updater, not for manual installation.
3. Compare the installer's SHA-256 value with the published checksum file before running it.
4. Close TRUE.
5. Run the installer and follow the prompts. The installer is per-user; administrator rights are not expected.
6. Start TRUE and confirm the version in **Help > About TRUE**.

A manual install follows the same expected preservation rules as an in-app update. Windows SmartScreen may warn because the installer is not Authenticode-signed.

## Rollback and failed updates

TRUE does not promise automatic rollback. If an update fails or a new version causes a problem:

- The previous version may still be installed and usable; try starting TRUE again.
- If the application is missing or will not start, reinstall the current or previous installer from an official release page.
- To return to an earlier version, install that version's `.exe` if it is still available, after backing up projects and exporting critical annotations. Older versions may not read project files saved by a newer version.
- Do not delete application data or the install folder as a first response. See [Troubleshooting](troubleshooting.md) for logs and recovery steps.

## Related documentation

- [Troubleshooting](troubleshooting.md): SmartScreen, WebView2, network failures, signature errors, reinstall, rollback, logs, and `.adicht` support, including the bundled ADI SDK.
- [Security and trust](security.md): local processing, signature model, checksum verification, and vulnerability reporting.
- [Data and privacy](data-and-privacy.md): data locations, backup guidance, and what an update check sends to the selected update provider.
- [FAQ](faq.md): short answers about updates, installation, and data.
- [README](../README.md): download and install overview.
