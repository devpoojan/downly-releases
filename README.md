<div align="center">
  <img src="./assets/downly-logo.png" alt="Downly logo" width="96" />

  <h1>Downly Releases</h1>

  <p><strong>Built to move.</strong></p>
  <p>Official Downly installers, release notes, and desktop updates for macOS and Windows.</p>

  <p><a href="https://github.com/devpoojan/downly-releases/releases"><strong>Browse releases and download Downly</strong></a></p>
</div>

## Download Downly

Open the [Releases page](https://github.com/devpoojan/downly-releases/releases), choose a release, and expand **Assets**. Select the installer listed for your operating system and processor. The assets and notes on each release page tell you which platforms are available for that build.

| Platform | Installer | What to choose |
| --- | --- | --- |
| macOS | `.dmg` | Choose the build marked for your Mac, such as Apple Silicon or Intel, when listed. |
| Windows | Setup `.exe` | Choose the installer for your Windows architecture, such as x64, when listed. |

For a regular installation, choose the Downly installer under **Assets**. GitHub may also show automatically generated source archives.

## Release channels

| Channel | Example tag | Who it’s for |
| --- | --- | --- |
| Stable | `v1.1.0` | Everyday use. Choose Stable when one is available for your platform. |
| Beta | `v1.1.0-beta.1` | Early access to upcoming features and fixes. Read the known issues before installing. |
| Alpha | `v1.1.0-alpha.1` | Early testing of work in progress. Use the release notes to see which workflows are ready to try. |

Alpha and Beta builds appear as **Pre-release** on GitHub. If you’re looking for a testing build, open the full releases list and select the tag you want.

## Install or update

### macOS

1. Download the matching `.dmg` from the release assets.
2. Quit Downly if it is running. Let any active work finish or pause it before quitting.
3. Open the disk image and drag **Downly** into **Applications**. For an upgrade, use the same application location and follow the replacement prompt.
4. Launch Downly from **Applications** and check the version under **About Downly**.
5. If macOS displays a security warning, refer to the installation notes for that exact build before continuing.

### Windows

1. Download the matching Downly Setup `.exe` from the release assets.
2. Quit Downly if it is running. Let any active work finish or pause it before quitting.
3. Run the installer and follow its prompts. Use the existing installation location for an upgrade.
4. Open Downly from the Start menu and check the version under **About Downly**.

### From inside Downly

In builds with the release checker, open **Updates & What’s New** and select **Check for Updates**. When a compatible update is offered, review the changes and select **Download Update**. Open the downloaded installer to finish the upgrade.

Each Downly release bundles the components it needs for downloading, conversion, and playback. App and component fixes arrive together through the Downly installer.

## What’s in each release

Read the release notes before installing a test build. Look for the supported platforms, new features, fixes, known issues, and any build-specific install or upgrade instructions.

When a SHA-256 checksum is published with a release, compare it with the checksum of your downloaded installer. Substitute the exact filename in these examples.

**macOS**

```bash
shasum -a 256 "Downly-macOS.dmg"
```

**Windows PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Downly-Setup.exe"
```

## Report a beta issue

In Downly, open **Report a Bug**. Include the app version and build number, your operating system and architecture, the action you took, and what you expected to happen. A short sequence of steps and the exact error message help reproduce the issue.

If Downly cannot open, use the reporting instructions in that build’s release notes. Remove private URLs, account information, and other sensitive details before sharing screenshots or diagnostics.

Third-party credits and notices are available with the app or its distribution package.

---

<div align="center">
  <strong>Downly</strong> · Built to move.
</div>
