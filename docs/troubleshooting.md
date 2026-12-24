# Troubleshooting TRUE

This page covers update, installation, startup, and data-preservation problems for TRUE 0.2.0 on Windows 10/11 x64. It also explains the difference between Windows SmartScreen and TRUE's update signature, and how bundled LabChart `.adicht` support is packaged.

## Release status

The published-release 0.1.0 update path, bad-signature rejection, and overwrite/uninstall preservation passed end-to-end testing on 2026-12-09. A genuine 0.1.0 → 0.2.0 upgrade, a 0.2.0 overwrite/uninstall run, and clean-machine installation remain pending. Installation requirements, the WebView2 mode, and the signature distinction come from the release configuration and Tauri behavior. See [Updating TRUE](updates.md#release-status) for the status table.

## Quick reference

| Symptom | First action | Section |
|---|---|---|
| "Windows protected your PC" or "Unknown publisher" | Confirm the download came from an official release page (GitHub or Gitee); open **More info** and continue only if you trust the source | [SmartScreen](#windows-smartscreen-and-unknown-publisher) |
| "Could not check for updates" or no update notice | Check internet, proxy/VPN, firewall, GitHub/Gitee access, and system time; retry from **Help > About TRUE** or **Settings > Updates**; install manually if needed | [Network and update check failures](#network-and-update-check-failures) |
| Update found, but download stops or fails | Retry; check disk space and network; use the manual installer | [Download and install failures](#download-and-install-failures) |
| "Update signature could not be verified" | Stop; retry; download the installer from the official release; report with logs | [Signature verification failures](#signature-verification-failures) |
| Installer stops at WebView2 | Connect to the internet and retry, or install the WebView2 Runtime first | [WebView2 problems](#webview2-problems) |
| App does not start or shows a blank window after an update | Reinstall the latest installer; check WebView2; read the logs | [Startup and relaunch problems](#startup-and-relaunch-problems) |
| `.adicht` file will not open | Verify the bundled SDK files and reinstall TRUE; check the logs | [LabChart](#labchart-adicht-support) |
| Need the previous version | Back up first; reinstall the older installer if available | [Repair, reinstall, and rollback](#repair-reinstall-and-rollback) |

## Network and update check failures

### What you may see

- A manual check reports that it could not reach the update source, timed out, or received an invalid response.
- The startup check fails silently; there is no prompt, and the application continues normally.
- An update is found, but the download does not start or stops partway.

### What to try

1. Confirm the machine has internet access and can open the selected channel's release page (GitHub `https://github.com/BuTrue/TRUE/releases` or Gitee `https://gitee.com/MeRanSeTi/TRUE/releases`). The update check requests that channel's public manifest: GitHub `https://github.com/BuTrue/TRUE/releases/latest/download/latest.json` or Gitee `https://gitee.com/MeRanSeTi/TRUE/raw/update/latest.json`.
2. Retry the manual check from **Help > About TRUE** or **Settings > Updates**.
3. Check proxy, VPN, firewall, and DNS settings. Corporate networks and some regions block GitHub or Gitee or their release download hosts. Allow `github.com` and `gitee.com` and their release asset downloads, or use a network that can reach them.
4. Confirm the Windows date and time are correct. A large clock error can cause TLS certificate failures.
5. If a proxy or TLS-inspection appliance is in use, try a direct connection or ask your network administrator to allow the release endpoints (GitHub or Gitee).
6. If the check still fails, download the `.exe` installer from an official release page (GitHub or Gitee) on another machine and copy it over. Verify the SHA-256 checksum against the published `SHA256SUMS.txt`.
7. On an offline machine, install the WebView2 Runtime first if it is missing, then run the TRUE installer.

### Why no update appeared

- TRUE compares the installed version with the version in the public update manifest. A release with the same or lower version is not offered.
- On the GitHub channel, the `latest` release endpoint excludes drafts and pre-releases. A version that is still a draft or marked pre-release is not offered to normal update checks.
- The release tooling must publish a valid `latest.json` alongside the signed installer. The Tauri CLI does not generate `latest.json`; if the manifest is missing or points to a missing file, the check fails or reports no usable update.
- If a newer installer exists but is not offered, use the manual installer and report the version and date.

## WebView2 problems

TRUE's interface runs in Microsoft Edge WebView2. The TRUE installer uses the online WebView2 bootstrapper when the runtime is missing.

### Symptoms

- The installer stops or fails while setting up WebView2.
- TRUE installs but the window is blank, never appears, or closes immediately.
- An error mentions WebView2, Edge, or the WebView2 Runtime.

### What to try

1. Connect to the internet and run the TRUE installer again. The bootstrapper downloads the runtime from Microsoft.
2. If the download is blocked, install the **Microsoft Edge WebView2 Runtime** (Evergreen Standalone Installer) from Microsoft's WebView2 page, then run the TRUE installer again.
3. Restart Windows after installing WebView2, then start TRUE.
4. On an offline machine, install the WebView2 Runtime before TRUE. The 0.2.0 TRUE installer does not embed the offline WebView2 runtime.
5. If WebView2 is already installed but TRUE still shows a blank window, reinstall the latest TRUE installer and check the logs. Do not delete the WebView2 Runtime folder manually.

Windows 11 normally includes WebView2. Windows 10 may not, especially on older or managed images. The updater is expected to run the same NSIS installer, which also uses the online bootstrapper, but a running TRUE already has WebView2, so an update normally does not download it again.

## Windows SmartScreen and unknown publisher

### Why the warning appears

The 0.2.0 release is not Authenticode-signed. Windows SmartScreen checks the installer's Windows code-signing certificate and reputation. Without a certificate, Windows may show:

- **Windows protected your PC** (SmartScreen).
- **Unknown publisher** in a User Account Control prompt.
- A warning that the app is not commonly downloaded.

This is separate from TRUE's in-app update signature. The updater signature verifies the signed installer; it does not give the installer a Windows publisher identity.

### What to do

1. Confirm the file came from an official TRUE release page ([GitHub](https://github.com/BuTrue/TRUE/releases) or [Gitee](https://gitee.com/MeRanSeTi/TRUE/releases)). Do not use third-party download sites.
2. If the release publishes a checksum file, compare the installer's SHA-256 value with the published value.
3. For a SmartScreen warning, select **More info** and review the app and publisher. Continue only if you trust the source.
4. If Windows asks for administrator rights, stop and verify the file. TRUE is designed as a per-user install and does not require administrator rights; an unexpected elevation prompt is a reason to re-check the download.
5. Do not disable SmartScreen globally to install TRUE. If an organizational policy blocks the installer, contact your administrator.

A checksum confirms that the download matches the published file; it does not prove who published it. The official release page and HTTPS are part of the trust path.

## Signature verification failures

### What it means

Before installing an in-app update, TRUE verifies the signed installer with the Tauri updater's minisign public key. If the signature is missing, invalid, or does not match the installer, TRUE is designed to refuse the install. The signature check is implemented; the bad-signature rejection test is still pending. This is intended behavior, not a warning you should bypass.

Possible causes:

- The download was corrupted or incomplete.
- `latest.json` and the signed installer do not match.
- The release was built with a different update key.
- The release asset or manifest was altered after signing.

### What to do

1. Do not edit `latest.json` or the `.exe.sig` file, and do not try to disable signature checking.
2. Retry the check and download on a stable connection.
3. If you need to keep working, download the `.exe` installer from an official release page (GitHub or Gitee), verify its SHA-256 checksum against the published value, and install manually. The manual installer is not checked by the in-app updater; treat SmartScreen separately. If the checksum is unavailable or does not match, stop and report the signature failure instead of installing.
4. If the error repeats, record the version, time, exact message, and relevant log lines, and report it. A persistent signature failure may indicate a release-packaging problem that must be fixed by the distributor.

## Download and install failures

### Download stops or fails

- Retry the update check and download.
- Check free space on the system drive; the installer and temporary files need room.
- Disable or reconfigure a VPN/proxy that blocks the release downloads (GitHub or Gitee), then retry.
- If the in-app download keeps failing, install manually from an official release page (GitHub or Gitee).

The updater is expected to reject a partial download. If the version in **About TRUE** has not changed, the update was not applied.

### Installer fails, exits early, or reports access denied

- Close TRUE before running a manual installer. Save your work first.
- If TRUE does not exit, save your work, then end the TRUE process in Task Manager and try again.
- Make sure the installer is running as your normal user. TRUE's custom NSIS installer is designed to install for the current user under `%LOCALAPPDATA%\Programs\TRUE`; administrator rights are not expected.
- Check that security software is not locking the installer or the install folder. Do not disable security software permanently; allow the official installer if your policy permits it.
- Check free disk space and retry.
- If the installer still fails, restart Windows and retry. If it continues to fail, keep the logs and report the exact message.

### Another version or another installation

If Windows reports that another version is installed, or the installer cannot replace the current files, do not delete the install folder manually. Try the latest installer again, or use **Apps > Installed apps** to remove the old entry, then reinstall. The custom uninstaller is designed to keep application data. Back up projects and annotations first.

## Startup and relaunch problems

### TRUE does not restart after an update

1. Wait for the installer to finish; do not force-quit during installation.
2. Start TRUE from the Start menu.
3. If it does not start, run the latest installer again. A repair-style overwrite install is expected to keep settings, projects, and annotations.
4. If the window is blank or closes immediately, check WebView2 and read the logs.

### TRUE does not start at all

- Confirm Windows 10/11 x64 and that WebView2 is installed.
- Reinstall the latest installer over the existing installation.
- Check the logs (next section) for startup errors.
- If the app still fails, uninstall and reinstall; the custom uninstaller is designed to keep application data. Back up projects and exported annotations first.
- If the problem started after an update, see the rollback guidance below.

## Repair, reinstall, and rollback

### Repair or overwrite install

Running the latest `.exe` installer over the current installation replaces application files. This is the first repair step. Your settings, projects, and annotations are expected to remain. This preservation behavior passed byte-for-byte on 0.1.0 on 2026-12-09; a 0.2.0 run remains an acceptance item.

### Reinstall

1. Save your work and close TRUE.
2. Back up projects (`.sl`), exported annotations, and any source recordings you need.
3. Uninstall TRUE. The custom NSIS uninstaller is designed to remove application files only and has no "delete app data" option; settings are expected to remain in your user profile.
4. Install the latest `.exe` from an official release page (GitHub or Gitee).
5. Open a project and confirm your annotations and settings.

Projects and exported annotations live outside the install folder, so removing the application is not expected to remove them. Settings live in your Windows user profile. This preservation behavior passed on 0.1.0 on 2026-12-09; a 0.2.0 run remains pending.

### Rollback to an earlier version

TRUE does not promise automatic rollback; do not rely on a previous-version copy being retained. If a new version causes a problem:

1. Back up projects and export critical annotations.
2. Check an official release page (GitHub or Gitee) for the earlier `.exe` installer.
3. Install the earlier version over the current one, or uninstall and reinstall it; the custom uninstaller is designed to keep application data.
4. Open a copy of a project and verify it. Older versions may not read project files saved by a newer version, and newer settings may not be understood by older builds.
5. If the earlier version is not available, install the latest fixed release.

If an update fails before replacing the application, the previous version may still be installed and usable. Try starting it before reinstalling.

## Preserving settings, projects, and annotations

### Where your data lives

| Data | Location | Notes |
|---|---|---|
| Settings | `%APPDATA%\com.truehrv.desktop\settings.json` | Per-user settings; outside the install folder |
| Logs | `%LOCALAPPDATA%\TRUE\logs` | Daily log files; see below |
| Projects | Wherever you saved the `.sl` file | Stores analysis state, view memory, settings overrides, and annotations; not waveform samples |
| Autosave drafts | Next to the source recording or in the application data folder (`.hmu`) | Recovery data; do not delete while recovering unsaved work |
| Annotations | In projects and in files you export | Export CSV/Excel copies for critical annotations |
| Source recordings | Wherever you store them | TRUE updates do not modify them |

### Before an update, uninstall, or rollback

- Save open projects and export any annotations you cannot afford to lose.
- Keep source recordings accessible; a project references them and does not contain the waveform samples.
- Back up the `.sl` project and your exported annotation files.
- If you plan to remove application data for a clean reset, back up `%APPDATA%\com.truehrv.desktop` first.

### Caches

Temporary caches may be rebuilt after an update. A slower first launch, or a re-analysis prompt, can be normal. Do not treat a cache folder as a project backup.

## Logs

### Opening the logs

- In TRUE, open **Tools > View Logs…** or press **Ctrl+Shift+L**.
- Select **Open folder** to open `%LOCALAPPDATA%\TRUE\logs`.
- Logs are written to daily files. Reproduce the problem, then check the end of the current file.

### What to look for

- Update check: connection, timeout, HTTP status, manifest parsing.
- Download: interrupted transfer, disk-space or permission error.
- Signature verification: signature mismatch or verification failure.
- Installer and relaunch: installer exit, access denied, process still running.
- Startup: WebView2 initialization or window creation errors.
- LabChart `.adicht`: missing or corrupt bundled `ADIDatIOWin64.dll`, or an SDK load failure.

### Sharing logs

Logs are local; TRUE does not upload them automatically. They may contain local file paths, recording names, and other details about your work. Review and redact anything sensitive before sharing. Never share credentials, license files, or private configuration.

When reporting a problem, include:

- TRUE version from **About TRUE**.
- Windows version and architecture.
- Time of the failure.
- Whether the check was manual or at startup.
- The exact message shown.
- Whether a proxy, VPN, or firewall is in use.
- Relevant log lines, with sensitive paths redacted.

## LabChart `.adicht` support

### The SDK is bundled

TRUE reads LabChart `.adicht` recordings through ADInstruments' `ADIDatIOWin64.dll`. The 0.2.0 installer is intended to include the license-cleared, hash-matched copy of this DLL and its vendor notice. A separate LabChart installation is not intended to be required. Clean-machine end-to-end validation is still pending; treat this as intended behavior until the release notes confirm it.

### What this means

- On a supported Windows x64 machine, `.adicht` files should open without a separate ADInstruments installation.
- The installer is expected to include the vendor notice for the bundled SDK. Keep the installed files and notice together.
- If only `.adicht` files fail while text/CSV, EDF/BDF, and other built-in formats open normally, the problem is likely in the bundled SDK path or in how that file is read (for example a missing, blocked, or incompatible DLL), not in the other format readers.
- Do not replace the bundled DLL with a copy from another LabChart installation, a third-party site, or an older build. The distributed copy is license-cleared and hash-matched to the release.

### If `.adicht` will not open

1. Confirm you are running TRUE 0.2.0 or later on 64-bit Windows. Check the version in **Help > About TRUE**.
2. Confirm the file is a real LabChart `.adicht` file, not a renamed file of another format.
3. Reinstall the latest `.exe` over the current installation. This restores missing or damaged bundled SDK files without removing your settings or projects.
4. Check whether security software quarantined or blocked `ADIDatIOWin64.dll`. If it did, allow the official installer and reinstall.
5. If `TRUEHRV_ADICHT_DLL` is set on the machine, clear it and restart TRUE so the bundled copy is used. An override is only for diagnostics.
6. Check the logs for a missing-DLL, load-failure, or SDK-path error.
7. If the problem persists, report the TRUE version, Windows version, exact message, and log lines. Do not install an arbitrary DLL from an unofficial source.

## When to contact support

For release and installation problems, open an issue at `https://github.com/BuTrue/TRUE/issues`. Include the information from [Sharing logs](#sharing-logs). Do not send credentials, license files, private configuration, or recordings; a written description, redacted log lines, or a minimal synthetic example is enough. Report security vulnerabilities through the repository's private vulnerability reporting channel, not a public issue.

## Related documentation

- [Updating TRUE](updates.md): update checks, signatures, installation, preservation, and rollback.
- [Security and trust](security.md): signature model, checksum verification, and private vulnerability reporting.
- [Data and privacy](data-and-privacy.md): data locations, backups, and log content.
- [FAQ](faq.md): short answers about formats, data, updates, and support.
- [Release notes](release-notes.md): published scope and pending validation.
