---
Title: "VasakOS Beta 2"
tags: [release, beta, vasakos, limine, snapshots, productivity, news]
date: "2026-12-21"
# TODO: replace with the Beta 2 cover image (Beta 1's image is reused for now, since it exists)
img: "https://i.postimg.cc/4yNLXL7Y/image.png"
description: "VasakOS Beta 2: bootable snapshots with Limine so you can roll back from the boot menu, and a real productivity suite with Calendar, Mail and Contacts."
---

Beta 2 is here, and it brings what people asked for most before trusting VasakOS every day: **if an update breaks something, you roll back from the boot menu**. On top of that, several apps that were under "what's next" in Beta 1 —Calendar, Mail, Contacts, Prism, Store, Shot and Monitor— now exist, install and work.

> It is still Beta: it installs, you use it every day, and you will find incomplete things. Reports are welcome and they are, literally, where a good part of this list came from.

## The first thing you will notice

**The installer no longer uses GRUB.** It now installs **Limine with bootable btrfs snapshots**. The boot menu shows a list of earlier system states: if an update went wrong, you pick one and boot into it as if nothing had happened. If you install on ext4 or xfs, the installer warns you before formatting that those options are left without recovery.

The installer also stops **before wiping the disk** if no mirror is available or the live medium ran out of space. And the keyboard you picked reaches the live session right away.

**The desktop adapts to you.** The panel chooses its type, density and what it shows, can hide itself and reappears when you touch the edge; the start menu has four variants and a fuzzy search ranked by relevance; the control center gained night light, airplane mode, per-monitor brightness, power profiles and microphone. Windows can have macOS-style borders and buttons, and text size changes for the whole desktop at once.

## A real productivity suite

- **Calendar.** Day, week, year and agenda views with an hourly grid; you create and edit events, drag them to move them, see who is coming and reply to invitations, and join the video call with a button. There are also tasks and **recurring goals** that place themselves in the gaps of your agenda.
- **Mail.** Sign and encrypt with S/MIME and OpenPGP, see at a glance whether a message is signed or encrypted, get warnings when the sender looks forged or a link lies, snooze messages and build rules for incoming mail.
- **Contacts.** Create, edit, merge duplicates (reversibly), import and export vCard and CSV, and share your card with a QR code.
- **Online accounts.** Microsoft, iCloud, Yahoo, Fastmail, any CalDAV/CardDAV server and LDAP / Active Directory accounts are added. Each permission is consented to separately and passwords stay in the keyring.

Calendar, Mail and Contacts read from the same encrypted local store, so what you change in one shows up in the others.

## The ones that stopped being "what's next"

- **Prism**, the launcher, with configurable prefixes for searching each source.
- **Store**, with a daemon that no longer reports an operation as successful if a system hook failed.
- **Shot** reads QR codes from any region of your screen and, if it is Wi-Fi, offers to connect.
- **Monitor** shows which process holds each port and how much GPU and VRAM each thing uses.

## Settings grew (from 0.40 to 0.74)

New sections for the start menu, the lock screen, the weather, the per-app firewall and the assistant. A full visual fastfetch editor, a single place to choose the cursor, the ability to **add system languages that were not installed yet**, and in Screen time, CSV/JSON export and per-app goals. Health adds break, hydration and posture reminders.

## Files and Gallery

The file manager learned a lot: mounting disks from the sidebar, browsable trash, quick view with Space, batch rename, redo, time remaining on copies and a disk-usage treemap. Asking for the password to copy to a privileged destination now happens **only once**, and a wallpapers folder went from using about 700 MiB of memory to about 200 MiB.

Gallery adds search, duplicate photo detection, a map view from GPS location, HEIF/AVIF and RAW support, and a panel with EXIF data.

## Privacy and security

- **Per-app firewall**: block an app's network, watch live where it connects and block by domain. An optional log keeps what was blocked.
- Finer **permissions**: calendar and contacts become "view and change", and an app can ask again for its permission.
- A **keyring** that recovers if the machine identifier changes, re-encrypts when you change your password and requires its dialog to be unlocked over D-Bus.
- Several security fixes in the file manager, online accounts and the permissions agent.

## Lince, your assistant (if you want it)

**Vasak Assistant** arrives, but **it is not in the ISO**: you install it on demand. It is configured from Settings (service, model, per-domain consent), can read your mail, calendar, contacts and files if you grant permission, and create events, contacts or tasks **always with your confirmation**. It never deletes. Its memory is a separate encrypted database, **off by default**, and you can view and erase it memory by memory.

## Your phone, connected

**Vasak Connect** now pairs your phone with the desktop over an encrypted channel: it syncs battery and clipboard, **receives and sends files**, and lets you control music or lock and suspend the PC from your phone. And **Vasak Connect Mobile** is born, the companion app, which already discovers your desktop, pairs and syncs the clipboard.

## Lighter

All system windows use less memory, the ones that live hidden free their processes when not in use, and none flashes white on open: they remember the theme between launches. There is also a splash screen between boot and login.

## Where do I get it?

In the [downloads area](/en/downloads). The full detail, change by change and app by app, is in the [official changelog](/en/changelogs/20261221/).

## Where do I report bugs?

In [the Telegram group](https://t.me/VasakOS) or directly in the [GitHub](https://github.com/Vasak-OS) repositories. Telling us what does not work, on which machine and what you expected to happen is the most concrete way to push the project forward: almost everything we fixed in this cycle came from there.
