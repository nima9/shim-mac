# Shim's permissions

**Short answer:** Shim needs one permission to switch windows, **Accessibility**. It never asks for **Screen Recording**: there's no window capture anywhere in the app. Every other permission belongs to a single tool that's off until you turn it on, and you can say no to it.

| Permission | Needed for | When it's asked | If you say no |
|---|---|---|---|
| **Accessibility** | The window switcher, window snapping, keyboard shortcuts, Clean Keyboard | On first launch | Shim can't see or move windows |
| **Automation** (one prompt per browser) | Browser tab switching with Command+` in Safari and Chrome-based browsers | The first time you switch tabs in that browser | Shim falls back to Accessibility to read the tabs |
| **Camera** | Camera mirror | The first time you open the mirror | The mirror stays blank. Nothing is ever recorded or saved. |
| **Bluetooth** | Sleep: turning Bluetooth off while the Mac sleeps | When you turn that option on | Bluetooth is left alone |
| **Background item** (one-time approval in System Settings > General > Login Items & Extensions) | Lid-closed awake | When you turn lid-closed awake on | The Mac sleeps when you close the lid, as usual |
| **Full Disk Access** (optional, never prompted) | Safari site icons in the tab switcher | Never. You add Shim yourself if you want the icons. | Safari tabs show without site icons |

## Never asked for

- **Screen Recording.** Shim shows window titles and app icons, not live thumbnails, so it never needs to capture your screen. The color picker uses the eyedropper built into macOS, which doesn't need Screen Recording either.

## What goes over the internet

- **License check:** at launch, Shim confirms your license with Dodo Payments, the payment company. If it can't reach them, Shim keeps working offline.
- **Update check:** Shim checks a signed update feed at launch, when Settings opens (at most once a day) and once a month. You can turn each check off.
- **Nothing else:** no analytics, no tracking, no account.

## How the lid-closed tool works

Keeping a Mac awake with the lid shut needs a system setting only an administrator can change. Shim installs a small helper that macOS starts only when you flip the switch, changes that one setting, and exits. It doesn't keep running in the background. You approve it once in System Settings > General > Login Items & Extensions.

## How the Caps Lock fix works

Shim removes the Caps Lock delay with a small macOS startup item, so the fix survives restarts, even if Shim isn't running. Turn the fix off in Settings > Keyboard to remove it.

Questions: [nima@useshim.app](mailto:nima@useshim.app) · [useshim.app/privacy](https://useshim.app/privacy)
