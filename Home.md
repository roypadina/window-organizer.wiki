# Window Organizer

**Clear the desk in one keystroke.** A small native macOS menu bar app that minimizes, closes, quits or force quits all your open apps and windows at once, from global shortcuts. It is not an app switcher.

```bash
brew install --cask roypadina/tap/window-organizer
```

## Pages

- **[Installation](Installation)**: Homebrew, release zip, first launch (not notarized), upgrade, uninstall.
- **[Usage and shortcuts](Usage-and-shortcuts)**: the four actions, default shortcuts, every Settings control.
- **[Permissions](Permissions)**: Accessibility, what needs it, what to do after an update.
- **[Troubleshooting](Troubleshooting)**: icon missing, shortcuts not firing, windows not minimizing.
- **[FAQ](FAQ)**: which apps are targeted, Spaces, safety, save dialogs.
- **[Building from source](Building-from-source)**: SwiftPM, tests, `package_app.sh`, signing, release zip.
- **[Feature requests and contributing](Feature-requests-and-contributing)**: how to ask, supporters first, PR rules.

## Quick start

1. Install with the command above and open **Window Organizer** from `/Applications`. A Welcome window opens on first launch, and a menu bar icon appears (no Dock icon, except while Settings or About is open).
2. Grant **Accessibility**: menu bar icon → **Grant Accessibility Access…** (shown until access is granted), or **Settings…** → **General** → **Grant Access…**. See [Permissions](Permissions).
3. Press **⌃⌥⌘M** to minimize every window, **⌃⌥⌘W** to close them, **⌃⌥⌘Q** to quit apps, **⌃⌥⌘⇧Q** to force quit (asks first).
4. Exclude apps you never want touched in **Settings… → Apps**.

## What it does

| Action | How | Needs Accessibility |
|---|---|---|
| Minimize all windows | Sets each window's minimized attribute | Yes |
| Close all windows | Presses each window's close button; apps keep running | Yes |
| Quit apps | Asks each app to quit normally (`NSRunningApplication.terminate`) | No |
| Force quit apps | Terminates immediately (`forceTerminate`), after a confirmation | No |

**Requirements:** macOS 14 Sonoma or later · Apple Silicon and Intel (universal binary). Anonymous usage data, once a day and easy to turn off; the update check, with your permission; and bug reports you choose to send. See [Privacy](https://github.com/roypadina/window-organizer#privacy).

## Support

If Window Organizer clears your desktop in one keystroke, you can support its development — it's optional and always appreciated.

Once in a while, Window Organizer asks too. A small receipt card shows up a few seconds after you minimize, close or quit apps. It only appears after you have done more than 20 clean-ups with it, and at most 3 times a year. "Ask me in 2 weeks" snoozes it, and "Nope, don't ask again" keeps it away until the next major version. If you start another bulk action while the card is still open, open one of its windows, start a call, step away for 2 minutes, or leave it unanswered for 5 minutes, it closes and counts as a snooze. It never takes keyboard focus.

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/roypadina)
