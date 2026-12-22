---
Title: "Why we chose Limine"
tags: [limine, boot, btrfs, snapshots, vasakos, opinion]
date: "2026-11-14"
# TODO: replace with an image of its own for this article (an existing one is reused for now)
img: "https://i.postimg.cc/4yNLXL7Y/image.png"
description: "Why VasakOS boots with Limine and not GRUB or systemd-boot: btrfs snapshots from the boot menu, BIOS and UEFI support, and a readable configuration."
---

The bootloader is the first piece that runs when you turn on your computer, and almost nobody thinks about it until something goes wrong. That is exactly why we chose it carefully. VasakOS boots with [Limine](https://limine-bootloader.org), and this article explains why, what we gain and what it costs us.

## The deciding reason: btrfs snapshots in the menu

We wanted it so that, if an update breaks something, you would not have to reinstall or hunt for a rescue USB drive. The idea is simple: before important changes, the system saves a btrfs snapshot, that is, a picture of the system's state at that moment. If something fails afterwards, you pick an earlier state in the boot menu and boot into it, with the system exactly as it was.

Limine can boot those snapshots directly. That tipped the balance, because it is the foundation of the recovery arriving with [Beta 2](/en/changelogs/20261221/). A bootloader that cannot read those snapshots forces you to build workarounds around it; with Limine, recovery is a natural part of booting.

## Other reasons

- **It is actively maintained.** It is a modern, living project with frequent fixes and improvements. For a piece that touches the boot process, that matters.
- **It works on BIOS and UEFI.** Some older machines only boot in BIOS (legacy) mode, and newer ones use UEFI. With Limine, the same ISO works on both, so we do not leave behind anyone reusing an old computer.
- **Its configuration is simple and readable.** A plain text file with clear entries that you can understand by reading it. In GRUB, the final configuration comes out of a chain of scripts that generates another file; it is tangled and fragile, and a small change can break booting without warning.

## What about the alternatives?

**GRUB** is the long-standing standard, it is everywhere and has years of documentation. But its configuration is the one described above, and building a menu with snapshots is possible, though more laborious.

**systemd-boot** is simple and fast, but it only works with UEFI, so it would leave out machines with BIOS. It also does not build snapshot entries as easily.

## The price of the choice

It would be dishonest to say Limine has no downsides. It is younger and less ubiquitous than GRUB: there are fewer tutorials, fewer forums with the exact answer to your problem and fewer people who already know it. If something fails in a strange way, you are more likely to need to ask us than to find the fix in a quick search.

Even so, for what VasakOS needs from booting, the advantages outweigh that. And if another option ever solves the same thing better, we will evaluate it again.

## Where do I report bugs?

In [the Telegram group](https://t.me/VasakOS) or directly in the [GitHub](https://github.com/Vasak-OS) repositories. If booting behaves oddly on your machine, tell us the model and whether it uses BIOS or UEFI: that is the detail that helps most.
