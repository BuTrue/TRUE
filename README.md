# TRUE desktop releases

This repository distributes the Windows desktop application **TRUE** and its automatic-update metadata. Application source code is not published here.

## Install

1. Open the [latest release](https://github.com/BuTrue/TRUE/releases/latest).
2. Download the `.exe` installer.
3. Run the installer and follow the prompts.

Windows 10/11 (x64) is required.

## Updates

TRUE checks this repository for new releases. When an update is available, the application verifies the update signature before installing it. An overwrite installation replaces application files without deleting user settings, projects, or annotations.

If Windows SmartScreen warns about an unsigned installer, review the publisher information and only continue if you trust the download source.

## Release assets

Each release may include:

- `.exe` — Windows installer
- `.nsis.zip` — updater package used by the application
- `.sig` — updater signature
- `latest.json` — automatic-update manifest
- checksums — downloaded-file integrity verification
