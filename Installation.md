# Installation

**Requirements:** macOS 14 Sonoma or later · Apple Silicon and Intel (universal binary).

## Homebrew (recommended)

```bash
brew install --cask roypadina/tap/window-organizer
```

## Release zip

Download `Window-Organizer.zip` from the [latest release](https://github.com/roypadina/window-organizer/releases/latest), unzip it and move `Window Organizer.app` to `/Applications`.

## First launch (not notarized)

The app is self-signed, not notarized, so macOS may block the first launch. Either:

- open System Settings → Privacy & Security and click **Open Anyway** (right-click → Open no longer works on macOS 15+), or
- clear the quarantine flag once:

```bash
xattr -dr com.apple.quarantine "/Applications/Window Organizer.app"
```

Then grant Accessibility: see [Permissions](Permissions).

## Open at Login

Settings… → General → **Open at Login**. It uses the native login item API (`SMAppService`), so it shows up in System Settings → General → Login Items.

## Upgrade

Window Organizer 0.4.0 and later ask once whether to check for updates automatically; with your yes they check once a day and ask before installing a new version. Check by hand with **Check for Updates…** in the About window or Settings → About. An update installed this way needs no `xattr` step, and the Accessibility grant survives it (same signature).

```bash
brew upgrade --cask window-organizer
```

After an upgrade, re-check Accessibility (see [Permissions → After an update](Permissions#after-an-update)).

## Uninstall

```bash
brew uninstall --zap --cask window-organizer
```

Or quit it from its menu, drag `/Applications/Window Organizer.app` to the Trash, and remove it from Login Items. Preferences live in the defaults domain `com.padina.window-organizer` (`defaults delete com.padina.window-organizer`).
