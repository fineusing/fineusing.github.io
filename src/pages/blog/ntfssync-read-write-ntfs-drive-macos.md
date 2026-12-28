---
layout: ../../layouts/BlogPostLayout.astro
title: "How to Read and Write to External NTFS Drives on macOS"
date: "2025-02-11"
description: "Why external Windows NTFS drives mount read-only on Mac, the downsides of Terminal hacks and reformatting, and how NTFSSync enables userspace read-write access."
tags: ["NTFSSync", "macOS", "NTFS", "External Hard Drive"]
product: "NTFSSync"
---

Plug an external hard drive formatted on Windows into a Mac and you can browse it, preview photos, and copy files *off* it. Try dragging a new folder *onto* it, though, and Finder refuses. Press `⌘I` (Get Info) and the permissions panel confirms it: **"You can only read"**.

Nothing is broken on the drive. macOS simply mounts **NTFS (New Technology File System)** volumes read-only out of the box.

## Why macOS Blocks NTFS Writes

NTFS is Microsoft's proprietary journaling filesystem, and it's still the default format for most off-the-shelf external drives sold for Windows PCs. Apple ships a built-in read driver so Mac users can pull files off Windows disks, but leaves write support disabled. Without a third-party writer, you can't create folders, delete files, rename items, or save edits straight back to the drive.

## Common Workarounds (and Their Catches)

Old forum threads still circulate three workarounds, each with an obvious downside:

1. **The hidden Terminal mount flag.** Older macOS versions had an undocumented read-write flag for Apple's NTFS driver. Apple disabled it in recent releases, and even when it existed it wasn't safe enough for important data.
2. **Reformatting to ExFAT.** Fine if the drive is blank—not an option when it belongs to a client or already holds hundreds of gigabytes of files, since formatting wipes everything.
3. **Homebrew + macFUSE + `ntfs-3g`.** Works if you enjoy maintaining command-line installs, though traditional macFUSE still needs a kernel extension and Recovery Mode security changes (unless you swap to FUSE-T).

## Mounting NTFS Read-Write in Userspace

[NTFSSync](https://apps.apple.com/app/id6475194342) avoids both formatting and kernel extensions. It runs in userspace via FUSE-T and local loopback NFS v4, so macOS keeps Full Security enabled.

Once installed and configured:

1. Open **NTFSSync** and finish the one-time helper setup.
2. Plug in your external NTFS drive, SSD, or USB stick.
3. The drive mounts automatically with read-write access—you can drag, rename, edit, and delete files directly in Finder.

Alongside mounting, the app also handles a few tasks macOS's built-in Disk Utility skips on NTFS: inspecting disk status, running first-aid repair when a drive gets stuck read-only from a Windows dirty bit, formatting drives to NTFS, and batch-ejecting connected disks from the menu bar before unplugging.

## When You Don't Need an NTFS Tool

If you only ever need to **read** files off a Windows drive once in a while, macOS already handles that natively—copy the files to your Mac and you're done. And if you control both machines and can wipe the drive first, **ExFAT** works natively on both macOS and Windows with no extra apps. Reach for an NTFS driver like NTFSSync when you regularly write back to drives that have to stay NTFS.
