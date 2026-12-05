<p align="center">
  <a href="https://1machinetool.com"><img src="images/banner.png" alt="1MachineTool: Keep the computer you work on fast, cool and tidy." width="100%"></a>
</p>

<h1 align="center">1MachineTool</h1>

<p align="center"><strong>Everything your computer should have come with: eleven tools behind one hotkey.</strong></p>

<p align="center">
  <a href="https://github.com/stoicsoft/1machinetool-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/stoicsoft/1machinetool-releases?label=latest&color=2F6B4F"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux-2F6B4F">
</p>

<p align="center">
  <a href="https://github.com/stoicsoft/1machinetool-releases/releases/latest"><strong>Download</strong></a>
  &nbsp;·&nbsp;
  <a href="https://1machinetool.com">Website</a>
  &nbsp;·&nbsp;
  <a href="https://1machinetool.com/changelog">Changelog</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/stoicsoft/1machinetool-releases/issues">Report an issue</a>
</p>

---

1MachineTool keeps the computer you work on fast, tidy and healthy. Ask it why the machine is slow, hot, full or draining, and it answers in one sentence, shows the evidence and offers a fix you can undo. A launcher, clipboard history, window snapping, a monitor, a cleaner, power and battery tools, a security check and more live in one app behind one hotkey, on macOS and Linux, with an early Windows build. Your own AI agent can use it too, through the `1machine` CLI and MCP.

- **Explains before it acts.** Every finding says what is happening, the evidence for it, and what changes if you fix it. No AI is involved unless you turn it on and choose the provider, and then only facts such as names, sizes and percentages are sent.
- **Never deletes outright.** Anything Clean removes waits 30 days in quarantine, and any item comes back in one click.
- **Bought once, no account.** Every module works on Free within daily limits, Pro is a one-time license, and everything runs locally.

## Download

<!-- release:download -->
**Latest: [v1.11.0](https://github.com/stoicsoft/1machinetool-releases/releases/tag/v1.11.0)**, released December 4, 2026.

| Platform | Download | Size |
|---|---|---|
| macOS, Apple silicon | [`1MachineTool_1.11.0_aarch64.dmg`](https://github.com/stoicsoft/1machinetool-releases/releases/download/v1.11.0/1MachineTool_1.11.0_aarch64.dmg) | 33 MB |
| macOS, Intel | [`1MachineTool_1.11.0_x64.dmg`](https://github.com/stoicsoft/1machinetool-releases/releases/download/v1.11.0/1MachineTool_1.11.0_x64.dmg) | 31 MB |
| Windows on Arm, installer | [`1MachineTool_1.11.0_arm64-setup.exe`](https://github.com/stoicsoft/1machinetool-releases/releases/download/v1.11.0/1MachineTool_1.11.0_arm64-setup.exe) | 18 MB |
| Windows installer | [`1MachineTool_1.11.0_x64-setup.exe`](https://github.com/stoicsoft/1machinetool-releases/releases/download/v1.11.0/1MachineTool_1.11.0_x64-setup.exe) | 21 MB |
| Windows, MSI (managed installs) | [`1MachineTool_1.11.0_x64_en-US.msi`](https://github.com/stoicsoft/1machinetool-releases/releases/download/v1.11.0/1MachineTool_1.11.0_x64_en-US.msi) | 29 MB |
| Linux, AppImage | [`1MachineTool_1.11.0_amd64.AppImage`](https://github.com/stoicsoft/1machinetool-releases/releases/download/v1.11.0/1MachineTool_1.11.0_amd64.AppImage) | 111 MB |
| Linux, Debian and Ubuntu (.deb) | [`1MachineTool_1.11.0_amd64.deb`](https://github.com/stoicsoft/1machinetool-releases/releases/download/v1.11.0/1MachineTool_1.11.0_amd64.deb) | 35 MB |
<!-- /release:download -->

On a Mac, pick the `aarch64` DMG for Apple silicon or the `x64` DMG for Intel; both are signed and notarized. VMs need an Apple silicon Mac. The Windows build is early: more modules arrive in later releases, and each page says what works on Windows today. The Windows installers are not code-signed yet, so SmartScreen may stop the first launch: choose **More info**, then **Run anyway**. The Linux builds are for 64-bit PCs and are built and tested on Ubuntu with GNOME; on Wayland, each page says what the session allows. The `.app.tar.gz` files are what the in-app updater downloads.

Older versions are on the [Releases](https://github.com/stoicsoft/1machinetool-releases/releases) page.

<!-- release:notes -->
## What's new in 1.11.0

- **Updates download by themselves and install when you quit.** When 1MachineTool finds a new version your license covers, it downloads it in the background and installs it the next time you quit 1MachineTool; closing its window does not count.
- **Install at once if you like.** Choose **Restart to update** in the Software update card in Settings › General. The notification now comes when the update is ready to install.
- **Download updates automatically.** A new switch in the same card, on by default, turns background downloads off; the app then tells you about a new version as before. Where your copy cannot replace itself without your password, new versions wait for **Install and restart**.
- **Fixed:** updates no longer stop with "403 Forbidden" on networks where several computers share a connection.

Recent releases:

- **1.10.2:** the MCP entry agents use is now `stoicsoft_1machinetool`, and existing `onemachinetool` entries move over by themselves, with backups.
- **1.9.0:** Agent control lets Claude Code or Codex work the apps on this computer, and Chat holds as many chats with your agent as you like, each with its own memory.

[Full release notes](https://github.com/stoicsoft/1machinetool-releases/releases/tag/v1.11.0)
<!-- /release:notes -->

## Features

### Everyday tools

- **Launcher.** ⌥Space on a Mac, Alt+Space on Windows, Ctrl+Space on Linux: apps, recent files, commands with arguments, a calculator, unit conversion, snippets, your own commands and the MCP commands of your other StoicSoft apps. "What does this say?" reads the words in the front window and explains them.
- **Clipboard history.** Text, rich text, images, files, links and colours, encrypted at rest. Secure fields and ignored apps are never recorded.
- **Window snapping.** Halves, thirds and corners, move to the next display, saved layouts per display setup, and dimming of background windows.
- **Power and battery.** Keep the machine awake until a download or an app finishes, schedules, battery health and wear, and a charge limit.
- **Sound, Bluetooth and Displays.** Switch outputs and microphones, set volume by app, connect and forget Bluetooth devices, and set brightness, refresh rate and arrangement.

### Upkeep and safety

- **Diagnosis.** Ask why the computer is slow, hot, draining, full, not sleeping or on bad Wi-Fi, and get findings with their evidence and fixes you can undo.
- **Monitor.** A menu bar readout, history, the apps using your CPU and memory, background jobs, drive health and temperatures.
- **Clean.** A space map, uninstall with leftovers and a privacy sweep, with every removal held in a 30-day quarantine.
- **Security, network and menu bar.** Firewall, disk encryption and updates checked; Wi-Fi strength, speed and who is on it; the menu bar icons you never click, hidden.
- **VMs.** macOS and Linux guests on Apple's Virtualization framework and Windows guests on the built-in engine, with linked clones and snapshots.

### Your machines and your agent

- **Share Screen and Chat.** Open a paired Mac or PC in the built-in viewer through 1MachineTool's own host (Pro), and chat and send files of any size between the machines on your network, sealed end to end, with no account or server.
- **Agent control.** Let Claude Code or Codex read windows, click, type and choose menu items. It is off until you turn it on, asks before it uses an app, can be stopped from any app, and every call is logged for 7 days.
- **CLI and MCP.** The `1machine` CLI and `1machine mcp` reach every module from the terminal and from your AI agent, on the same core as the app. The agent entry is `stoicsoft_1machinetool`.

## Screenshots

**Your Mac, in one sentence.** Today opens with a verdict, the one thing worth a look, the readings behind it, and a fix-it toolbox.

![The Today page: one finding about a busy helper process keeping the Mac awake, with CPU, memory, disk and battery cards](images/today.jpg)

**Ask why, get an answer.** Press ⌥Space, type "why is my mac slow", and the launcher checks six things and explains what it found, with Quit it, Slow it down and Ignore right there.

![The launcher answering "why is my mac slow" in front of its suggestions list](images/ask-why.jpg)

**See what your Mac has been doing.** CPU, memory, energy, network, battery and temperature, read every 30 seconds and kept for 30 days.

![The Monitor page with six charts over the last 24 hours](images/monitor.jpg)

**Free space without deleting anything outright.** See where the space went, pick what is safe to clean, and send it to quarantine.

![The Clean page: a treemap of the disk beside the "Safe to clean" list](images/clean.jpg)

**The whole machine, one click away.** The menu bar panel shows every reading, what is using the most, and quick switches like Keep awake.

![The menu bar panel with CPU, memory, disk, network, battery and temperature](images/menu-bar.jpg)

## Updates

1MachineTool updates itself. Each published release carries a signed `latest.json` manifest; the app reads it and verifies each update's `.sig` signature before installing. Since 1.11.0, updates your license covers download in the background and install when you quit. Only published releases are served; drafts are not.

## System requirements

- **macOS:** Apple silicon or Intel. VMs need Apple silicon.
- **Windows:** Windows 10 or 11 on x64, or Windows 11 on Arm. Early build.
- **Linux:** 64-bit PCs. Built and tested on Ubuntu with GNOME.

## Pricing

- **Free, for good:** every module within daily limits. The launcher, the monitor and the diagnosis question are unlimited; 100 clipboard items, 3 fixes, 1 cleanup, 2 scene runs and 3 agent jobs a day; 1 saved window layout, 1 VM with a snapshot, Share Screen to 2 machines and 2 linked Devices.
- **Pro, bought once:** $29 for one computer, $59 for three or $89 for five, in any mix of Mac, Windows and Linux, with one year of updates. Pro lifts every limit and adds the charge limit, lid-closed mode, custom DNS, window dimming, menu bar icons moved for you, the built-in screen viewer, sync to your other machines and the weekly report by email.

Details on [1machinetool.com](https://1machinetool.com/#pricing).

## Support

- **Bugs and requests:** [GitHub Issues](https://github.com/stoicsoft/1machinetool-releases/issues)
- **Feedback:** [feedback.stoicsoft.com](https://feedback.stoicsoft.com)

---

<p align="center">Made by <a href="https://stoicsoft.com">StoicSoft</a> · This repository hosts installers and the update feed; the source code lives elsewhere.</p>
