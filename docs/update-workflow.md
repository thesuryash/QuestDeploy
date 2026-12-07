# Update Workflow

QuestDeploy uses GitHub Releases as its stable update channel. Installers are not committed to a deployment branch.

## Application Flow

The **About > Check for updates** button requests:

```text
https://github.com/thesuryash/QuestDeploy/releases/latest/download/QuestDeploy-update.json
```

When the manifest reports a newer semantic version, the application:

1. Confirms the installer URL uses HTTPS and belongs to this repository's GitHub Releases path.
2. Asks the user before downloading anything.
3. Downloads the installer to the current user's temporary directory.
4. Calculates SHA-256 and compares it with the manifest.
5. Starts the installer visibly with the current process ID and exits the application.
6. Setup waits for that process to end before transactionally replacing the installed application.

The updater never silently installs software, never runs an installer with a hash mismatch, and does not require an update service running in the background.

Quest headset casting is video-only. scrcpy audio capture can fail on Quest firmware when Android cannot create an `AudioRecord`; passing `--no-audio` prevents this unsupported audio path from terminating video casting.

## Installer Working-Directory Lock

The updater must not launch setup with QuestDeploy's installation directory as its working directory. When QuestDeploy is started from its installed shortcut, the installer can inherit that directory as its current directory; Windows then prevents setup from renaming the directory during replacement and reports that a file is in use. The updater launches setup with the system temporary directory as its working directory, and setup switches to that directory before touching the installed files. Setup also stops the bundled ADB server before replacing the installation. This was fixed in v0.10.7 and confirmed by a successful update installation.

Normal installation and updates place replaceable program files in `%LOCALAPPDATA%\Programs\QuestDeploy`. Start Menu and Desktop shortcuts point directly to the installed executable. Remembered headset data stays separately in `%LOCALAPPDATA%\QuestDeploy`.

## Publishing A Release

1. Update and merge the source on `main`.
2. Choose a new `MAJOR.MINOR.PATCH` version.
3. Create and push a matching tag:

```powershell
git tag v0.10.4
git push origin v0.10.4
```

The `Build and publish Windows release` GitHub Actions workflow then:

- Verifies the tag format.
- Installs .NET 10 on a Windows runner.
- Builds the self-contained app and installer.
- Bundles Android Platform Tools from the runner's Android SDK.
- Downloads the pinned official scrcpy Windows archive, verifies its published SHA-256, and bundles it with its license.
- Generates `QuestDeploy-update.json` with the installer URL and SHA-256.
- Creates the GitHub Release and marks it as latest.
- Uploads the installer, portable ZIP, and update manifest.

Use a higher version for every release. Do not replace an existing release asset in place because already-published manifests and hashes should remain immutable.
