# Lyrikr Studio Releases

This repository distributes official release assets for **Lyrikr Studio**, a local desktop workstation for designing lyric-driven music videos.

Lyrikr Studio brings media ingest, lyric alignment, a timeline editor, typography and motion design, local processing, and video export into one focused workflow. Start with a song or a video, shape its lyric timing and visual direction, then render the result locally.

> This is a release-assets repository. It does not contain the Lyrikr Studio source code.

## Current platform

The current experimental release supports **macOS on Apple Silicon** only (M-series Macs). The managed runtime for local analysis and export requires **macOS 26 or later**.

Support for Intel Macs, Windows, and Linux is planned for a later release.

## What's new in 2.3.2

- Move captions with **M** and resize them with **S**. Gold guides show when a clip or word snaps to the horizontal or vertical center. Hold **Option** to move freely. **Esc** cancels a drag and exits the tool.
- Set the preview format directly and check text placement with social platform overlays.
- Explore 16 new templates and six additional typefaces. Start from scratch or edit a preset without leaving your project behind.
- Choose voice material and analysis quality in Quick Transcribe.
- See missing or changed files in the Media panel and relink them without rebuilding the timeline.

## Install Lyrikr Studio

**Latest app version:** [v2.3.2](https://github.com/wlknbrch/lyrikr-studio-releases/releases/tag/v2.3.2) · [Download Lyrikr.Studio_2.3.2_aarch64.dmg](https://github.com/wlknbrch/lyrikr-studio-releases/releases/download/v2.3.2/Lyrikr.Studio_2.3.2_aarch64.dmg)

1. Open the [Lyrikr Studio v2.3.2 release](https://github.com/wlknbrch/lyrikr-studio-releases/releases/tag/v2.3.2) and download `Lyrikr.Studio_2.3.2_aarch64.dmg`.
2. Open the downloaded DMG.
3. Drag **Lyrikr Studio** to the **Applications** folder.
4. Open the app from Applications.

The first start may take a moment while macOS verifies the app.

### macOS security notice and local signing

These releases are currently **not notarized by Apple and do not have a Developer ID distribution signature**. macOS Gatekeeper may therefore block the first launch with a message such as “Apple cannot check this app for malicious software”, “the developer cannot be verified”, or “the app is damaged and can't be opened”. The dialog may offer **Move to Trash** without an **Open** option.

#### 1. Try the macOS approval option first

1. Download the DMG only from [this repository's official releases](https://github.com/wlknbrch/lyrikr-studio-releases/releases). Verify the SHA-256 checksum as described below.
2. Copy **Lyrikr Studio.app** to **Applications** and eject the DMG. Work with the installed copy, not the app inside the disk image.
3. Try opening the installed app once. Dismiss the warning without moving the app to Trash.
4. Open **System Settings → Privacy & Security**, scroll to **Security**, and select **Open Anyway** for Lyrikr Studio, if available. In German macOS this is **Systemeinstellungen → Datenschutz & Sicherheit → Dennoch öffnen**.
5. Confirm **Open** and authenticate if prompted.

Depending on the macOS version, Control-clicking the app and choosing **Open** may also work. If no approval option is available, or the installed copy remains blocked, continue below.

#### 2. Locally ad-hoc sign the installed app

Close Lyrikr Studio first, then open **Terminal** (Applications → Utilities). Copy the entire block below and press Return:

```bash
(
  APP="/Applications/Lyrikr Studio.app"

  if [ ! -d "$APP" ]; then
    printf 'App not found: %s\nCopy the app to Applications first.\n' "$APP" >&2
    exit 1
  fi

  /usr/bin/xattr -dr com.apple.quarantine "$APP" &&
  /usr/bin/codesign --force --deep --sign - --preserve-metadata=identifier,entitlements,flags "$APP" &&
  /usr/bin/codesign --verify --deep --strict --verbose=2 "$APP" &&
  /usr/bin/open "$APP"
)
```

This removes the download quarantine attribute **only from this app bundle**, replaces its local code signatures with ad-hoc signatures, verifies them, and opens the app only if those steps succeed. The existing identifier, entitlements, and signing flags are preserved when available. The `-` after `--sign` means **ad-hoc signing**: no Apple Developer subscription, Apple account, or signing certificate is required.

**Only do this for a download you trust.** Removing quarantine bypasses the normal downloaded-app Gatekeeper check for this copy; local signing does not notarize the app, verify its publisher, or prove that it is safe. Do not use these steps to override an explicit “will damage your computer” malware warning. Do not disable Gatekeeper globally.

#### Troubleshooting

- **Different installation location:** Change the `APP="..."` line to the actual path of the installed `.app`. Keep the quotation marks, especially if the path contains spaces.
- **Permission denied / Operation not permitted:** Make sure the app is closed and you are modifying the copy in Applications, not the read-only DMG. If the copy belongs to an administrator, an administrator can run the same `xattr` and `codesign --force ...` commands with `sudo` before each command, using the same quoted app path. Terminal does not display characters while an administrator password is entered.
- **Developer tools requested:** If macOS requests Command Line Tools when running `codesign`, install the free tools with `xcode-select --install`, finish the installation, and rerun the block. A paid developer membership is not required.
- **Signing or verification fails:** Stop and retain the exact Terminal error. Download a fresh copy from the official release and try again. If it still fails, [open an issue](https://github.com/wlknbrch/lyrikr-studio-releases/issues) with your macOS version, app version, and error. Recursive `--deep` signing is a local repair fallback; some bundled components may require a corrected release. A valid local signature does not guarantee that every runtime component will start.
- **After an update or reinstall:** The replacement app may need these steps again. They affect the installed app bundle, not your projects, models, or files in Application Support.

See [Apple's instructions for opening an unnotarized app](https://support.apple.com/en-us/102445).

## Local runtime setup

Lyrikr Studio uses a managed local runtime for analysis and export. It contains the local processing tools required for audio extraction, vocal separation, transcription, alignment, and rendering.

On first launch, Lyrikr Studio checks your local setup. If your runtime already works, no reinstallation is necessary. Otherwise choose **Setup Runtime** and then **Install Runtime**. If you have the matching archive or a compatible local environment, choose **Install from Archive…** or **Use Existing Folder…** instead.

The app and runtime have independent versions. Lyrikr Studio **v2.3.2** uses runtime **v2.0.4**, published separately under [Lyrikr Studio Runtime](https://github.com/wlknbrch/lyrikr-studio-releases/releases/tag/arm64-runtime). The release asset is [`lyrikr-runtime-darwin-aarch64-v2.0.4.tar.gz`](https://github.com/wlknbrch/lyrikr-studio-releases/releases/download/arm64-runtime/lyrikr-runtime-darwin-aarch64-v2.0.4.tar.gz). If runtime setup fails, check that you are using the matching version and include the runtime setup error when [reporting an issue](https://github.com/wlknbrch/lyrikr-studio-releases/issues).

The managed runtime is installed here:

```text
~/Library/Application Support/studio.lyrikr.app/runtime/darwin/aarch64/current
```

The runtime and processing stay on your Mac. Some optional AI model weights may download on demand when you explicitly choose a feature that needs them.

## Included assets

The macOS application and its matching local runtime are published as **separate GitHub releases**:

| Asset | Release | Purpose |
| --- | --- | --- |
| [`Lyrikr.Studio_2.3.2_aarch64.dmg`](https://github.com/wlknbrch/lyrikr-studio-releases/releases/download/v2.3.2/Lyrikr.Studio_2.3.2_aarch64.dmg) | [v2.3.2](https://github.com/wlknbrch/lyrikr-studio-releases/releases/tag/v2.3.2) | Desktop installer for Apple Silicon Macs. |
| [`lyrikr-runtime-darwin-aarch64-v2.0.4.tar.gz`](https://github.com/wlknbrch/lyrikr-studio-releases/releases/download/arm64-runtime/lyrikr-runtime-darwin-aarch64-v2.0.4.tar.gz) | [arm64-runtime](https://github.com/wlknbrch/lyrikr-studio-releases/releases/tag/arm64-runtime) (runtime v2.0.4) | Local processing runtime normally installed by the app during setup. |

### Verify download integrity (SHA-256)

GitHub provides these SHA-256 digests for the published assets:

| Asset | SHA-256 |
| --- | --- |
| `Lyrikr.Studio_2.3.2_aarch64.dmg` | `478494ead4794e10d3ff68bb851237dd0b0147679f3f23b0b1b293e3a43edf05` |
| `lyrikr-runtime-darwin-aarch64-v2.0.4.tar.gz` | `d7983a16ea9ab0e69b9716872343587975295c5ed1fe72db0e56a3911a2797a1` |

In Terminal, navigate to the directory containing the downloaded asset and run the matching check:

**Application installer:**

```bash
echo '478494ead4794e10d3ff68bb851237dd0b0147679f3f23b0b1b293e3a43edf05  Lyrikr.Studio_2.3.2_aarch64.dmg' | shasum -a 256 -c -
```

**Runtime archive (only if downloaded manually):**

```bash
echo 'd7983a16ea9ab0e69b9716872343587975295c5ed1fe72db0e56a3911a2797a1  lyrikr-runtime-darwin-aarch64-v2.0.4.tar.gz' | shasum -a 256 -c -
```

The check should report `OK`. A matching checksum verifies file integrity against the asset published on GitHub, but does not establish publisher identity or replace Apple's notarization checks.

## Responsible use

Only use audio, video, lyrics, and visual material you have permission to process. Lyrikr Studio is experimental software; keep backups of important projects and exported work.
