<p align="center">
  <img src="./assets/downly-releases-banner.png" alt="Downly. Built to move. Desktop releases for macOS and Windows." width="100%" />
</p>

<h1 align="center">Downly Releases</h1>

<p align="center">
  Download, convert, and play media in one desktop app.
</p>

<p align="center">
  <strong><a href="https://github.com/devpoojan/downly-releases/releases">Browse releases &amp; download</a></strong>
  &nbsp;·&nbsp;
  <a href="#release-channels">Release channels</a>
  &nbsp;·&nbsp;
  <a href="#install-or-update">Install guide</a>
  &nbsp;·&nbsp;
  <a href="#report-an-issue">Report an issue</a>
</p>

## Download Downly

Open [GitHub Releases](https://github.com/devpoojan/downly-releases/releases), choose a build, and expand **Assets**. Each release lists the installers available for that build.

| Platform | Download from Assets | Check before downloading |
| --- | --- | --- |
| **macOS** | Downly disk image (`.dmg`) | Match the installer to your Mac, such as Apple Silicon or Intel, where listed. |
| **Windows** | Downly Setup (`.exe`) | Match the installer to your system architecture, such as x64, where listed. |

If you see several downloads, use the installer listed for your platform. It sits alongside any source archives or checksum files.

## Release channels

| Channel | Who it’s for | Example tag |
| --- | --- | --- |
| **Stable** | Everyday use once a Stable build is available for your platform. | `v1.1.0` |
| **Beta** | Trying upcoming changes and helping verify fixes. Check the known issues for the build. | `v1.1.0-beta.2` |
| **Alpha** | Early testing of features still in development. Check the release notes for testing scope. | `v1.1.0-alpha.1` |

Alpha and Beta builds appear with a **Pre-release** label on the releases page. The tags above illustrate the naming format.

## Install or update

### macOS

1. Download the matching `.dmg` and open it.
2. If you’re upgrading, finish or pause active work and quit Downly.
3. Drag **Downly** to **Applications**. If macOS asks to replace the existing copy, follow the prompt.
4. Open Downly from **Applications** and check the version in **About Downly**. If macOS shows a security warning, check the notes for that specific build.

### Windows

1. Download the matching Downly Setup `.exe`.
2. If you’re upgrading, finish or pause active work and quit Downly.
3. Run Setup and follow its prompts. Keep the existing install location when upgrading.
4. Open Downly from the Start menu and check the version in **About Downly**.

### Updates from inside Downly

In a build with the update checker, open **Updates & What’s New → Check for Updates**. When an update is offered for your channel and platform, review What’s New, download the installer, and follow the platform steps above.

## What's New

The notes on each [release page](https://github.com/devpoojan/downly-releases/releases) are the changelog for that build. Read them for what changed, known issues, and any install steps specific to that version.

<details>
<summary><strong>Verify an installer checksum</strong></summary>

When a release includes a SHA-256 checksum, compare it with the hash of the installer you downloaded. Replace the example filename with the actual filename.

**macOS**

```bash
shasum -a 256 "Downly-macOS.dmg"
```

**Windows PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Downly-Setup.exe"
```

The two hashes should match before you open the installer.

</details>

## Report an issue

Open **Report a Bug** in Downly. Include the version and build from **About Downly**, your OS and architecture, the steps you took, and what you expected to happen. For a download or conversion issue, include the selected preset or source and output formats where relevant. If an error appeared, include the exact text.

If Downly cannot open, check the release notes for that build’s reporting instructions. Remove private links and account details from any logs or screenshots you share.

Third-party credits and notices are available with the app or its distribution package.

---

<p align="center">
  <img src="./assets/downly-logo.png" alt="Downly mark" width="32" /><br />
  <strong>Downly</strong> · Built to move.
</p>
