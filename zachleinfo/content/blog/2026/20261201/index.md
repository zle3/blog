---
title: "Deploy USB Toolkit: One Stick, a Fleet of Windows Installs"
date: 2026-12-01T17:34:35-08:00
tags: ["windows", "powershell", "python", "hardware", "security", "claude-code"]
categories: ["blog"]
summary: "A coworker handed me a half-finished USB stick that installed Windows on one kind of Lenovo. About six weeks later it images HP, Lenovo, and Dell PCs, refuses to wipe protected or freshly imaged PCs, logs every PC back to itself, and can prepare a PC for Autopilot. Most of that time went to Windows Setup's own limits."
description: "Building an unattended Windows 11 deployment USB for HP, Lenovo, and Dell: protected-PC and re-image guards, Wi-Fi driver gaps, a never-sleep power policy, and an Autopilot mode that captures the hardware hash during setup."
keywords: "autounattend.xml, unattended windows 11 install, deployment usb, winpe, autopilot hardware hash, oobe, powershell, claude code"
url: "/blog/2026/deploy-usb-toolkit"
showHero: false
thumbnailCard:
  kicker: "Blog"
  title: ["One Stick,", "a Fleet of Installs"]
  subtitle: "An unattended Windows 11 USB for HP, Lenovo, and Dell"
  image: update-progress.webp
  focus: top
---

## The stick I inherited

Weeks before the [PC Reinstall Kit](/blog/2026/pc-reinstall-kit) turned a USB stick into a backup for my own PC, I was already deep into a different stick at work: one that installs Windows on new company PCs with nobody touching the keyboard.

It started with a stick from a coworker, configured but not finished. Everything lived in one `autounattend.xml`, the answer file Windows Setup reads so it can skip its questions, made with an open source generator. In the earliest stage of Setup, 19 `echo` lines wrote out a little batch file and a 20th ran it. That file found the install image, loaded Wi-Fi drivers, wiped disk 0, and applied Windows 11 Pro. The rest of the answer file joined the office Wi-Fi and renamed the PC to its BIOS serial.

It was written for single-disk Lenovo PCs, and Lenovo was where the focus stayed. Nothing in it said "Lenovo", but `SELECT DISK=0` and the driver set assumed it. So the first job was making it reliable on Lenovo, and HP and Dell came later.

Same arrangement as my other recent projects: I decided what it should do, Claude wrote the scripts, and I tested every build on real PCs. The code is public at [github.com/zle3/deploy-usb-toolkit](https://github.com/zle3/deploy-usb-toolkit), under the MIT license, with no site data, drivers, or vendor installers.

## The stick format fight

The stick had been using Rufus's UEFI:NTFS layout, and Lenovo's Secured-core PCs refused to boot it, because their firmware blocks the third-party certificate that layout relies on. So the stick went back to plain FAT32 with the unmodified Windows ISO, the install image split when it's 4 GB or larger, booting with Secure Boot on.

Rebuilding sticks by hand got old fast, so `New-DeployStick.ps1` replaced the per-stick scripts: one command to rebuild from an ISO or refresh the scripts without a wipe, with a SHA-256 check of every file copied. Its first real rebuild formatted the stick, copied the ISO, then died while hashing, because Windows PowerShell 5.1 picks the 32-bit version of `[math]::Max` and throws once the total passes 2 GB. A cast to `[double]` fixed it.

## Every PC leaves a note

The stick now logs each PC back to itself: the serial, every network adapter and whether WinPE loaded a driver for it, then setup and update logs in a folder per serial. It never copies the Wi-Fi profile, answer files, or anything with key material. On every refresh, the records move into dated folders and are only deleted once the copy is verified.

That network log paid off right away. A ThinkBook got no network during setup, because Lenovo ships the same model with either an Intel or a Realtek Wi-Fi card, and the stick only had some of the Realtek drivers. `Update-WifiDrivers.ps1` now compares the logged hardware IDs with the drivers on the stick, and, for Lenovo, picks the fewest vendor packages that cover the gaps, checking each download's hash and signature. That covered 16 missing IDs with 3 new driver folders, which still need confirming on the devices themselves.

Another gap was a TP-Link USB Wi-Fi dongle that showed up as a 16 MB drive with a setup program on it, because it starts in "driver CD" mode. A driver doesn't switch it, and neither does safe removal. Ejecting it as media does. So the update script ejects only small volumes with that label or model, never the stick or the system drive, and waits for the real network adapter to appear.

## The stick that wouldn't stop

The worst bug wasn't in the code at all. Sticks got left in PCs, the PC rebooted, and the stick happily imaged it again. More than once.

Two guards fixed that. If the PC was imaged today, or its first-boot marker is under 72 hours old, the stick boots the internal disk instead. And the new install gets a one-time boot entry, so the first restart goes to Windows and not back to the stick. A protected-PC list came next: a list of serials and UUIDs on the stick, checked before anything else, where any PC on it shuts down instead of being imaged. An empty or missing list stops *every* PC, and the stick builder refuses to run without one. It passed 23 of 23 checks on my test PC, but it hasn't run in real WinPE yet, so it's still marked untested.

A related cleanup: the Wi-Fi profile with its key was kept on disk until the first-boot updates finished, and a "Restart now" button in the update window could kill the first sign-in script before its cleanup ran. On Lenovo, the button showed up on every run. Separately, Lenovo's update script ended every install with exit code 3010 ("restart required") whether or not anything needed it, so a restart is now requested only when a package really needs one. The key file is now deleted right after the Wi-Fi step, old PCs clean it up on their next update run, and the button no longer restarts anything by itself. The affected PCs were cleaned up.

![A dark Windows window titled with a step, "Vendor BIOS, driver, firmware and software updates", step 3 of 4 with elapsed time, a progress bar, a monospace log of copied files and Lenovo packages installing, and a "BIOS on battery: Off" toggle](update-progress.webp "Simulated: the update window's real code, rendered on a Windows PC with made-up data (a demo PC name, serial, and log lines). Nothing was installed.")

![The same window's summary page with a green "All steps completed - Restart required" banner, a list of OK steps, and Open logs folder, Restart now, and Close buttons](update-summary.webp "Simulated, like above: the summary page. On a first boot, Restart now only closes the window and lets the first sign-in script restart the PC itself.")

## Sleeping on the job

One field PC kept losing its network, all day, for a month. The System log showed it going to sleep on idle about every 15 minutes, 81 to 88 times a day, with domain controller errors after each wake and 5 to 15 minutes before the network came back. Default power settings, in other words. The answer file now sets machine policy to never sleep and never hibernate, on AC and on battery, while leaving the screen timeout alone, so long updates don't drop the network either.

## Then the HPs showed up

Everything so far assumed a Lenovo with one disk. The first HP was an Elite Mini with two SSDs, which put a spotlight on the stick's one big assumption: `SELECT DISK=0` followed by `CLEAN`. On a PC with two drives, Windows doesn't promise which one is disk 0, and with Intel VMD turned on, Setup may not see the NVMe drives at all.

A smarter disk rule ran straight into WinPE, the cut-down Windows that Setup runs from. The first draft used `findstr`, which Setup's WinPE doesn't have, so it miscounted the stick as an internal disk and stopped with the very helpful `0x800700FF-0x40030`. No `findstr`, no `wmic`, no PowerShell. Anything that needs to know about the hardware in there, like the BIOS serial, is read with a small VBScript, because WinPE still has `cscript` and WMI. It's 2026, and I was shipping VBScript on purpose.

In the end, disk 0 stayed. The stick exists to redeploy PCs quickly, not to be clever about storage, so it wipes disk 0 every time, and the README says so up front. The protection lives in the guards from earlier instead: the protected-PC list, and the checks that stop a PC from being imaged twice.

One change got rolled back. A combined HP and Lenovo build injected whole driver packs offline, and when an HP Elite Mini imaged with it powered off at its first boot and landed in Automatic Repair, the packs looked like the obvious suspect. They weren't: the PC was broken and went back for an RMA. The packs got reverted anyway, because they made the stick far too heavy, and a rule came out of it: only network drivers go in during setup, and everything else installs online after the first sign-in.

Not every reboot was the stick's fault, either. A new HP started restarting by itself: 9 Kernel-Power 41 events in about 19 hours, all with bugcheck code 0, no crash dump, and no hardware errors logged. The obvious suspect was the vendor update tool flashing the BIOS, except the first restart happened before the tool ever ran, and it had only installed drivers anyway.

The real cause was a bad hardware batch: 5 of the 12 devices were tested, and all 5 were faulty. Along the way, a separate problem showed up after a reinstall, where the security agent's early-launch driver was corrupt and the PC went to Automatic Repair. Two audit tools came out of that stretch, one for a PC that boots and one for a PC stuck in recovery, so the next time I wouldn't be guessing.

## Two modes and a leak gate

The last big change made the stick do two different jobs. The generator now takes `--mode domain` or `--mode autopilot`, and Wi-Fi can be switched off entirely, in which case no key is written anywhere and the secrets file isn't even read.

- **Domain** is the original path: a local admin, vendor updates at the first sign-in, and a prompt to join the domain.
- **Autopilot** skips the local account entirely. Right before the first setup screen, a script from the stick saves the PC's hardware hash to the stick only, and setup stops at that first screen, untouched, for its user.

The first version of Autopilot mode went through audit mode instead: Windows signed in as the built-in Administrator, a script installed vendor drivers for up to 90 minutes, saved the hash, and reset everything with `sysprep`. An audit of that flow before publishing turned up a list of ways sysprep could fail silently and leave a PC stuck in audit mode. Since the only drivers that matter before deployment are storage and network, and everything else comes from the RMM after enrollment anyway, audit mode and sysprep went away. If the automatic capture ever fails, Shift+F10 at the first setup screen and one script on the stick does it by hand.

All site values (Wi-Fi, passwords, time zone, stick IDs) live in config files outside the repo, which is what made publishing the code possible. Before anything leaves, a denylist gate loads the real site values in memory and reports only match counts. Its first run found 6 matches in 2 files, none of them secrets: two generic Windows values, the Wi-Fi authentication type and the time zone name, also appeared in the generator and the example config. The gate now skips exactly those two keys and prints their names, so the exception stays visible.

## Where it landed

The domain path has been used on real PCs since late October. The Autopilot flow, the protected-PC guard in WinPE, and the dongle switch on a fresh image still need a real-hardware test, and HP and Dell Wi-Fi coverage hasn't been checked yet.

Very little of this was about Windows itself. It was about what Setup doesn't give you: no `findstr`, a 259-character limit per line in the generated batch file (the longest is 255), firmware that won't trust a boot loader, and a USB dongle pretending to be a CD. And about people being people: if a stick can be left in a PC, it will be.
