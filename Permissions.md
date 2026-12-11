# Permissions

## Accessibility

**Needed for:** Minimize all windows, Close all windows. Quit and force quit work without it.

macOS only lets apps read and change other apps' windows through the Accessibility API, and only with your permission.

1. Menu bar icon → **Grant Accessibility Access…** (shown until access is granted; a blocked Minimize or Close opens the same pane). Or **Settings…** → **General** → **Grant Access…**, or **Allow Accessibility…** in the Welcome window.
2. macOS shows its prompt and opens the Accessibility pane.
3. In System Settings → Privacy & Security → **Accessibility**, turn on **Window Organizer**.

The status in Settings → General updates when you come back to the app.

## After an update

Since 0.2.0 every release is signed with the same certificate, so the grant survives updates. Coming from 0.1.0 (ad-hoc signed), macOS may silently stop trusting the old grant: the switch still looks on, but minimize/close do nothing and the app keeps asking. Fix it once by resetting and granting again:

```bash
tccutil reset Accessibility com.padina.window-organizer
```

Then open Window Organizer and grant Accessibility again.

## What it does not need

No Screen Recording, no Automation (Apple Events), no Full Disk Access. Network use is limited to the update check (only if you allow it when asked), one anonymous usage report a day (you can turn it off in Settings → General) and the bug reports you choose to send; see [Privacy](https://github.com/roypadina/window-organizer#privacy).
