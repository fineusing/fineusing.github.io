---
layout: ../../layouts/BlogPostLayout.astro
title: "Format a USB Drive or External SSD to NTFS on Mac"
date: "2025-02-15"
description: "Disk Utility doesn't include an NTFS format option. Why macOS leaves it out, when exFAT isn't enough, and how to format external drives to NTFS safely on Mac."
tags: ["NTFSSync", "macOS", "Format NTFS", "External Hard Drive", "USB Formatting"]
product: "NTFSSync"
---

Open **Disk Utility**, click **Erase** on a new USB drive, and look at the format dropdown: APFS, Mac OS Extended (HFS+), exFAT, and MS-DOS (FAT). **NTFS isn't there.**

macOS has shipped read-only NTFS support for years, without licensing write or formatting support for Disk Utility. If a client, TV, car head unit, or Windows-only office PC insists on NTFS, you normally end up borrowing a Windows laptop, spinning up a VM, or reaching for command-line tools.

## Why Not Just Use exFAT or FAT32?

- **FAT32** tops out at 4 GB per file—useless for video footage, `.iso` files, or disk images.
- **exFAT** handles large files and works natively on both Mac and Windows, so it's fine for casual transfers when you always eject properly. It lacks journaling, though, so an accidental yank or mid-copy sleep corrupts it more easily than NTFS.
- **Hardware compatibility**: Certain smart TVs, media players, Windows PE installers, and industrial gear specifically reject exFAT and expect NTFS.

## Your Options on macOS

1. **Homebrew (`ntfs-3g` / `ntfsprogs`)**: Free if you live in Terminal and don't mind managing `mkntfs` flags and manual device nodes (double-check `/dev/diskN` before running anything destructive).
2. **Windows VM**: Works, just heavy if you're only formatting a thumb drive once in a while.
3. **GUI userspace tool (NTFSSync)**: NTFSSync formats external drives (exFAT, FAT32, APFS, or HFS+) straight to NTFS without a kernel extension, Recovery Mode, or touching SIP.

## Formatting with NTFSSync

1. Open **NTFSSync** and plug in the external USB drive or portable SSD.
2. Select the external volume in the sidebar (internal macOS APFS system volumes are filtered out so you can't accidentally pick your boot disk).
3. Choose **Format / Erase**, pick **NTFS**, enter a volume label (e.g., `TRANSFER_DISK`), and confirm.

Formatting erases everything on that drive, so back up anything you still need first. Once done, the drive mounts back in Finder read-write, ready for copying files and plugging into Windows later.
