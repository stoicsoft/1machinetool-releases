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
**Latest: [v2.5.0](https://github.com/stoicsoft/1machinetool-releases/releases/tag/v2.5.0)**, released January 1, 2027.

| Platform | Download | Size |
|---|---|---|
| macOS, Apple silicon | [`1MachineTool_2.5.0_aarch64.dmg`](https://github.com/stoicsoft/1machinetool-releases/releases/download/v2.5.0/1MachineTool_2.5.0_aarch64.dmg) | 139 MB |
| macOS, Intel | [`1MachineTool_2.5.0_x64.dmg`](https://github.com/stoicsoft/1machinetool-releases/releases/download/v2.5.0/1MachineTool_2.5.0_x64.dmg) | 144 MB |
| Windows on Arm, installer | [`1MachineTool_2.5.0_arm64-setup.exe`](https://github.com/stoicsoft/1machinetool-releases/releases/download/v2.5.0/1MachineTool_2.5.0_arm64-setup.exe) | 110 MB |
| Windows installer | [`1MachineTool_2.5.0_x64-setup.exe`](https://github.com/stoicsoft/1machinetool-releases/releases/download/v2.5.0/1MachineTool_2.5.0_x64-setup.exe) | 162 MB |
| Windows, MSI (managed installs) | [`1MachineTool_2.5.0_x64_en-US.msi`](https://github.com/stoicsoft/1machinetool-releases/releases/download/v2.5.0/1MachineTool_2.5.0_x64_en-US.msi) | 223 MB |
| Linux, AppImage | [`1MachineTool_2.5.0_amd64.AppImage`](https://github.com/stoicsoft/1machinetool-releases/releases/download/v2.5.0/1MachineTool_2.5.0_amd64.AppImage) | 273 MB |
| Linux, Debian and Ubuntu (.deb) | [`1MachineTool_2.5.0_amd64.deb`](https://github.com/stoicsoft/1machinetool-releases/releases/download/v2.5.0/1MachineTool_2.5.0_amd64.deb) | 217 MB |
<!-- /release:download -->

On a Mac, pick the `aarch64` DMG for Apple silicon or the `x64` DMG for Intel; both are signed and notarized. VMs need an Apple silicon Mac. The Windows build is early: more modules arrive in later releases, and each page says what works on Windows today. The Windows installers are not code-signed yet, so SmartScreen may stop the first launch: choose **More info**, then **Run anyway**. The Linux builds are for 64-bit PCs and are built and tested on Ubuntu with GNOME; on Wayland, each page says what the session allows. The `.app.tar.gz` files are what the in-app updater downloads.

Older versions are on the [Releases](https://github.com/stoicsoft/1machinetool-releases/releases) page.

<!-- release:notes -->
## What's new in 2.5.0

- **A second style, Minimalist.** Black, white and greys, small corners and an engraving of Lindos over a new tab.
- **A new tab for working.** In Minimalist a new tab has your sites, pages to go on with, and a card each for Files, Machine, Chats, Computer use and Flows.
- **A bookmarks bar.** In Minimalist your bookmarks stand under the address field, with the folders you imported.
- **Enter opens the address you typed.** The first page from your history was opened instead, such as 1devtool.com/docs for 1devtool.com.
- **A new tab starts with an empty address.** After a web page and then one of the app's own places, a new tab still held the last address, and what you typed was added to its end.
- **The launcher takes your typing at once.** Its search has the keyboard each time you open Machine › Launcher or the floating launcher, without a click first.

[Full release notes](https://github.com/stoicsoft/1machinetool-releases/releases/tag/v2.5.0)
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

<p align="center"><img src="images/screenshots/01-today-diagnosis.jpg" alt="The Today page: the verdict Your Mac is fine, one thing is worth a look, a finding that Chrome Helper has used 90% CPU for 2 hours with Fix: quit it and Slow it down, cards for CPU, memory, disk and battery, and the fix-it toolbox" width="100%"></p>
<p align="center"><sub><b>Today.</b> One sentence on how the computer is doing, the finding worth a look with its evidence, and fixes you can undo.</sub></p>

<table>
  <tr>
    <td width="50%" valign="top"><img src="images/ask-why.jpg" alt="The launcher answering why is my mac slow: a CPU chart for Chrome Helper, the evidence beside it, and Quit it, Slow it down and Ignore buttons" width="380"><br><sub><b>Ask why.</b> Type the question into the launcher and it checks the likely causes, explains what it found and offers Quit it, Slow it down or Ignore.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/02-clipboard.jpg" alt="The Clipboard page listing copied text, a link, a screenshot, a PDF, a colour and a shell command, with one text item open beside the list" width="380"><br><sub><b>Clipboard history.</b> Everything you copy, searchable and filtered by type, encrypted on disk, with password fields never recorded.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/03-window-snapping.jpg" alt="The Windows page with snap targets for halves, thirds and quarters, and saved layouts named Desk, Laptop only and Calls" width="380"><br><sub><b>Window snapping.</b> Snap targets with their shortcuts, and saved layouts that come back when the same displays are connected.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/04-power-keep-awake.jpg" alt="The Power page keeping the machine awake until a macOS update finishes downloading, with timed and app-based keep-awake options and the lid-closed mode card" width="380"><br><sub><b>Keep awake.</b> Keep the machine awake for a set time, while an app runs, or until a download or copy finishes.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/05-displays.jpg" alt="The Displays page with brightness, contrast and volume sliders for two displays, presets, Night Shift, Grayscale, True Tone and a saved arrangement" width="380"><br><sub><b>Displays.</b> Brightness, contrast and presets for each display, colour switches, and a saved arrangement.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/06-monitor.jpg" alt="The Monitor page with charts for CPU, memory pressure, energy, network, battery and temperature over 24 hours, and the apps behind the load" width="380"><br><sub><b>Monitor.</b> Readings every 30 seconds, kept for 30 days, with the apps behind the load listed by name.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/07-clean.jpg" alt="The Clean page with a map of what fills the disk and a Safe to clean list adding up to 28.6 GB to move to quarantine" width="380"><br><sub><b>Clean.</b> A map of where the space went and a list of what is safe to clean; anything removed waits 30 days in quarantine.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/08-security-check.jpg" alt="The Security check page: 5 of 8 checks look good, with rows for Firewall, Software updates, App signatures, Disk encryption and Gatekeeper" width="380"><br><sub><b>Security check.</b> Each check says what it found, with the fix or the exact command when something could be better.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/09-network.jpg" alt="The Network page with Wi-Fi quality over 24 hours, signal and speed readings, and a note that the channel gets crowded every evening" width="380"><br><sub><b>Network.</b> Wi-Fi quality over the last day, signal and speed readings, and a plain note when a crowded channel is the cause.</sub></td>
    <td width="50%" valign="top"><img src="images/menu-bar.jpg" alt="The menu bar panel with CPU, memory, disk, network, battery and temperature, the apps using the most CPU, and Keep awake and Pause clipboard switches" width="380"><br><sub><b>Menu bar panel.</b> Every reading one click away, what is using the most, and quick switches like Keep awake.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/10-vms.jpg" alt="The VMs page with a running macOS machine, stopped Linux machines, a safe point to restore and a list of snapshots" width="380"><br><sub><b>VMs.</b> Guest machines with linked clones, a safe point to go back to, and snapshots.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/11-chat.jpg" alt="A chat with another computer showing Markdown, a code block, two files in transfer with their progress, and the list of machines on the network" width="380"><br><sub><b>Chat.</b> Messages and files of any size between the machines on your network, with no account or server.</sub></td>
  </tr>
</table>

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
