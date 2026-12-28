<div align="center">

<img src="docs/desktop.jpg" alt="The Lucid OS desktop" width="100%">

# Lucid OS

**The Windows 12 that Microsoft never made, so I made my own.**

A fast, good-looking desktop that feels like home if you're coming from Windows 11.<br>
Built on Arch Linux. You never have to touch a terminal.

### [Download Lucid OS](https://github.com/acerives/lucid-os/releases/latest)

</div>

## What you get

- **A desktop you already know.** Taskbar, Start, search, snapping, Settings, Files and right-click menus, all where you'd expect them.
- **Windows apps.** Turn them on once in Settings, then double-click an `.exe` and it opens. Many apps work; games with kernel anti-cheat and some big suites don't.
- **Your look.** Use any picture as your wallpaper and let windows match its colors. Ten themes, light or dark, frosted or liquid glass, and four taskbar styles.
- **More than one monitor.** Drag them in Settings to match how they sit on your desk.
- **Games.** Steam is built in, along with NVIDIA, AMD and Intel graphics drivers.
- **An app store.** Discord, Spotify, VLC and thousands more from Flathub, one click each.
- **Widgets.** Clock, weather, calendar, music, PC stats and to-dos, right on the desktop.
- **Updates that behave.** They arrive in Settings, and a restore point is saved first.

<table>
<tr>
<td width="50%"><img src="docs/start.jpg" alt="The Start menu"></td>
<td width="50%"><img src="docs/personalize.jpg" alt="Personalization in Settings"></td>
</tr>
<tr>
<td width="50%"><img src="docs/store.jpg" alt="The app store"></td>
<td width="50%"><img src="docs/light.jpg" alt="Files in light mode"></td>
</tr>
</table>

## Download

**The easy way, on Windows:** get [`Get-Lucid-OS.cmd`](https://github.com/acerives/lucid-os/releases/latest/download/Get-Lucid-OS.cmd) and double-click it. It downloads everything, puts it together and checks it for you. Windows may warn you because the file is new and not signed: choose **More info**, then **Run anyway**. You can open it in Notepad first to see exactly what it does.

<details>
<summary><b>By hand, or on Mac and Linux</b></summary>

GitHub only takes files under 2 GB, so the ISO comes in five pieces. Download them all, plus `Lucid-OS.iso.sha256`, from the [latest release](https://github.com/acerives/lucid-os/releases/latest) into one folder, then join them:

Windows (Command Prompt):
```
copy /b Lucid-OS.iso.001a + Lucid-OS.iso.001b + Lucid-OS.iso.001c + Lucid-OS.iso.001d + Lucid-OS.iso.002 Lucid-OS.iso
```
Mac and Linux:
```
cat Lucid-OS.iso.001a Lucid-OS.iso.001b Lucid-OS.iso.001c Lucid-OS.iso.001d Lucid-OS.iso.002 > Lucid-OS.iso
sha256sum -c Lucid-OS.iso.sha256
```
</details>

## Try it

It runs straight from the ISO, so you can look around before you install anything.

**In a virtual machine** (VMware, VirtualBox, Hyper-V)
1. Make a new machine: Linux, 64-bit, 4 GB of memory or more, 40 GB disk, UEFI on.
2. Turn on 3D graphics if there's a switch for it. It makes a big difference.
3. Pick `Lucid-OS.iso` as the CD and start it.

**On a real PC**
1. Write the ISO to a USB stick of 8 GB or more with [Rufus](https://rufus.ie) and pick **GPT** and **ISO mode**. This erases the stick. A faster stick means a faster start.
2. Turn **Secure Boot** off in your PC's firmware settings.
3. Start the PC from the stick.

Like it? Open **Install Lucid OS** on the desktop.

> [!WARNING]
> Installing on a whole disk erases everything on it. Back up first. Lucid OS is a young project that has been tested on virtual machines and one real PC so far, so don't make it the only home of anything you can't lose.

## Good to know

| | |
|---|---|
| **Needs** | 64-bit PC, 4 GB memory (8 is nicer), 25 GB of disk space |
| **Secure Boot** | Has to be off |
| **Something broke after an update?** | Restart, choose **Go back to an earlier version** in the boot menu, and pick the newest one. If it works, press **Keep this version** in Settings > Updates |
| **Found a bug?** | [Tell me about it](https://github.com/acerives/lucid-os/issues). A screenshot helps a lot |

## Thanks

Lucid OS stands on Arch Linux, KWin and KDE Frameworks, Qt, Wine, DXVK, VKD3D-Proton, Flatpak and Flathub. Each of them keeps its own license.

Lucid OS is free to download, use and share. Its name, logo, artwork and own code aren't free to rebrand or reuse: see the [terms](LICENSE).

Lucid OS is an independent fan-made project. It isn't made by, connected to or endorsed by Microsoft, Arch Linux, KDE, Valve or anyone else named here. Windows is a trademark of Microsoft.
