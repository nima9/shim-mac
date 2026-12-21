# Shim: Alt+Tab for Mac and 10 more Mac essentials

Shim is 11 Mac essentials in one small native app, formerly called **alt-tabr**. It starts with a Command+Tab window switcher that shows every window, minimized ones included, and adds browser tab switching, window snapping, lid-closed awake, external mouse fixes and an instant Caps Lock. Turn on only the tools you want.

It uses 23 MB of memory at idle (under 40 MB while switching), never asks to record your screen, and has no account and no tracking.

**[Download free](https://useshim.app/download?utm_source=github&utm_medium=repo)** · [Website](https://useshim.app/?utm_source=github&utm_medium=repo) · [Pricing](https://useshim.app/pricing) · [Changelog](https://useshim.app/changelog) · [Report a bug](../../issues/new?template=bug.yml)

```sh
brew install --cask nima9/tap/shim
```

![Shim's Glass window switcher showing every open window](docs/shim-glass.jpg)

## What's in it

1. **Window switcher:** Command+Tab shows every window, minimized ones included, not just every app.
2. **Browser tab switcher:** Command+` jumps between tabs in Safari, Chrome, Arc, Firefox and more.
3. **Window snapping:** fill the screen, or split windows into halves and thirds.
4. **Lid-closed awake:** keep a MacBook running with the lid shut.
5. **Sleep:** turns Bluetooth, Wi-Fi and AirDrop off while your Mac sleeps.
6. **Mouse fixes:** reverse an external mouse's scrolling without flipping your trackpad, and turn off acceleration.
7. **Instant Caps Lock:** removes the macOS delay, so a quick tap works.
8. **Color picker:** grab any color on screen.
9. **Camera mirror:** check your face before a call.
10. **Clean Keyboard:** lock the keys while you wipe them.
11. **Nuke All:** force-quit a list of apps and their background helpers with one button.

It also adds clipboard history and a one-click emoji picker. Each tool turns on or off on its own in Settings.

## A Mac window switcher that shows every window

The built-in Command+Tab switches between apps: three Safari windows are one icon, and a minimized window stays in the Dock. Shim lists each window on its own, minimized ones included, and opens the one you pick.

- Keep Command+Tab, or use Option+Tab if your hands remember Windows Alt+Tab.
- While the switcher is open: W closes a window, M minimizes it, H hides the app, Q quits it.
- Show every window, or only the windows on the Space you're on.
- Turn on previews to bring each window to the front as you Tab past it. Esc puts everything back.

Guide: [Windows Alt+Tab on a Mac](https://useshim.app/guides/windows-alt-tab-on-mac)

## Built for the MacBook notch

Choose how the switcher looks:

- **Notch** (default): hangs from the camera notch, one row per window.
- **Carousel:** icons only, on either side of the notch.
- **Glass Icons** and **Glass List:** a Liquid Glass panel in the middle of the screen on macOS 26 and later, with system blur on earlier versions.

| Notch | Carousel |
|---|---|
| ![Notch switcher](docs/shim-notch.jpg) | ![Carousel switcher](docs/shim-carousel.jpg) |

## Never asks to record your screen

Shim needs one permission to switch windows: Accessibility. It never asks for Screen Recording, so it shows window titles and app icons instead of live thumbnails.

Every permission Shim can ask for, and why, is in [PERMISSIONS.md](PERMISSIONS.md).

## Switch tabs across every browser window

Command+` (the key above Tab) switches between the tabs of every open window in Safari, Chrome, Arc, Firefox, Brave, Edge, Vivaldi, Opera, Orion, Zen, Helium and more. It shows site icons and live previews, and W closes the selected tab. It's off by default; turn it on in Settings > Tabs.

Guide: [Switch browser tabs on a Mac](https://useshim.app/guides/switch-browser-tabs-mac)

## Keep a MacBook awake with the lid closed

Keep downloads, builds or an external display running with the lid shut. The screen and keyboard light turn off while it's closed and come back when you open it. If the battery drops to 10%, Shim turns this off and lets the Mac sleep.

Guide: [Keep a MacBook awake with the lid closed](https://useshim.app/guides/keep-macbook-awake-lid-closed)

## Reverse scrolling for a mouse, not the trackpad

Reverse an external mouse's scroll wheel and turn off pointer acceleration, while the trackpad keeps scrolling the way macOS sets it.

Guide: [Reverse mouse scroll on a Mac](https://useshim.app/guides/reverse-mouse-scroll-mac)

## Caps Lock without the delay

macOS waits a moment before Caps Lock turns on, so quick taps get missed. The Terminal fix for it resets at every restart. Shim removes the delay with one click, and the fix stays even when Shim isn't running. This tool is free.

Guide: [Turn off the Caps Lock delay](https://useshim.app/guides/disable-caps-lock-delay-mac)

## Window snapping

Fill the screen with one shortcut and press it again to restore the window. Cycle through 1/2, 2/3 and 1/3 widths, or hold Shift to send a window to the next display. Works on macOS 13 and later.

Guide: [Window snapping on a Mac](https://useshim.app/guides/mac-window-snapping)

## How light is it?

Measured on an Apple M1 Pro, macOS 27.0.1. The raw data is public.

**At idle, next to the apps it replaces** (December 18, 2026, about 5.5 minutes idle):

| App | Memory | Processor use |
|---|---|---|
| Shim | 15 MB | 0.000% |
| AltTab | 25 MB | 0.029% |
| The 10 single-purpose apps Shim replaces, together | 237 MB | 0.17% |

Shim measured 15 MB in this run and 22.9 MB in the Vorssaint run below; the website quotes the higher number. Raw data: [idle-stack-2026-12-18.json](https://useshim.app/benchmarks/idle-stack-2026-12-18.json). See what your own apps use: [Menu bar tax](https://useshim.app/menu-bar-tax).

**Against Vorssaint, with the same features on** (December 17, 2026, 30 switcher opens and 30 window moves):

| | Shim | Vorssaint |
|---|---|---|
| App size | 2.5 MB | 92.1 MB |
| Memory at idle | 22.9 MB | 26.6 MB |
| Processor time per switcher open | 29.6 ms | 309.9 ms |
| Energy for the whole workload | 120 mJ | 20,004 mJ |

Method and every number: [Shim vs Vorssaint](https://useshim.app/guides/shim-vs-vorssaint). Raw data: [shim-vs-vorssaint-2026-12-17.json](https://useshim.app/benchmarks/shim-vs-vorssaint-2026-12-17.json).

## Price

- **Free forever:** the Notch window switcher and the Caps Lock fix. No card, no account.
- **Full version:** $29 for 1 Mac or $49 for 3 Macs, paid once, with lifetime updates. No subscription.
- **Teams:** 10, 20 or 30 Macs for $149, $269 or $369.
- **30-day refund.**

Details: [useshim.app/pricing](https://useshim.app/pricing)

## Requirements

- macOS 13 Ventura or later
- Apple silicon or Intel (separate native builds)
- 10 languages: English, 日本語, 한국어, 简体中文, Français, Deutsch, Español, Svenska, Dansk, Suomi

## Install and update

- Download: [useshim.app/download](https://useshim.app/download?utm_source=github&utm_medium=repo)
- Homebrew: `brew install --cask nima9/tap/shim`, then update with `brew upgrade` or `shim --update`.

## Formerly alt-tabr

Shim was called alt-tabr until December 2026, when it grew from a window switcher into a set of Mac tools. alt-tabr license keys work in Shim. [Read the announcement](https://useshim.app/blog/alt-tabr-is-now-shim).

## Comparisons

- [Shim vs AltTab](https://useshim.app/guides/shim-vs-alttab)
- [Shim vs Vorssaint](https://useshim.app/guides/shim-vs-vorssaint)
- [Shim vs Rectangle](https://useshim.app/guides/shim-vs-rectangle) · [Shim vs Magnet](https://useshim.app/guides/shim-vs-magnet)
- [Shim vs Amphetamine](https://useshim.app/guides/shim-vs-amphetamine)
- [Shim vs Mos](https://useshim.app/guides/shim-vs-mos) · [Shim vs LinearMouse](https://useshim.app/guides/shim-vs-linearmouse)

Shim is an independent app. It isn't affiliated with AltTab or any other app named here.

## Report a bug or request a feature

This repository is Shim's public issue tracker. The app's source code isn't public.

- **Bug:** [open a bug report](../../issues/new?template=bug.yml). The form asks for your macOS version, your Mac (Apple silicon or Intel), your Shim version and the switcher style you use.
- **Feature:** search the [existing requests](../../issues?q=is%3Aissue+label%3Aenhancement) first and add a 👍 if it's there; the most-requested features get built first. Otherwise, [open a feature request](../../issues/new?template=feature.yml).
- **Not on GitHub?** Email [nima@useshim.app](mailto:nima@useshim.app).

Please don't post your license key or anything private. For license or refund questions, email instead.
