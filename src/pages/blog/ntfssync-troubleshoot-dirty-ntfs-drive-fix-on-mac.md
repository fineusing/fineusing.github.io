---
layout: ../../layouts/BlogPostLayout.astro
title: "Fix a Read-Only NTFS Drive on Mac (Dirty Bit & Windows Fast Startup)"
date: "2025-02-27"
description: "External NTFS drive stuck read-only on macOS after touching a Windows PC? Learn how the NTFS Dirty Bit and Windows Fast Startup cause the lock, and how to clear it."
tags: ["NTFSSync", "NTFS Repair", "Read Only Mac", "Dirty Bit", "First Aid", "Windows Fast Startup"]
product: "NTFSSync"
---

Here's a frustratingly common scenario: an external NTFS drive mounts read-write on your Mac one day, you lend it to a coworker with a Windows laptop, and when it comes back, your Mac refuses to write to it. Replugging and rebooting don't help.

If you check the mount logs in Terminal, you'll usually see something like:

```bash
Volume is dirty. Run chkdsk on Windows to fix.
Refusing to mount read-write: Windows is hibernated or uncleanly unmounted.
```

All your files are still readable. The lock is intentional—it comes from how Windows leaves the NTFS volume before it reaches your Mac.

## What Causes the Lock: Dirty Bit and Windows Fast Startup

Two default Windows habits trigger this state:

1. **Unplugging without Safely Remove Hardware.** Windows caches writes in memory. Pulling the cable too early leaves the NTFS transaction journal (`$LogFile`) uncommitted, so Windows sets the **Dirty Bit (`0x0001`)** in the volume header.
2. **Windows Fast Startup.** Windows 10 and 11 enable Fast Startup by default. Clicking "Shut down" actually saves the kernel session and active volume state into `hiberfil.sys` rather than cleanly dismounting every drive. From the drive's perspective, Windows still owns it.

Any careful NTFS driver on macOS stops when it sees either flag. Writing new data to a dirty or hibernated volume risks clobbering changes Windows expects to flush on its next wake, which is how people end up losing files.

## The Traditional Fix: `chkdsk` on Windows

If you have a Windows PC nearby, the cleanest official fix takes a minute:

1. Plug the drive into the Windows machine.
2. Open Command Prompt as Administrator.
3. Run `chkdsk /f E:` (replace `E:` with the actual drive letter).
4. Wait for it to replay the journal and clear the Dirty Bit.
5. Use **Safely Remove Hardware** before unplugging.

## Clearing It on macOS Without a Windows PC

When there isn't a Windows box around—on a trip, in an all-Mac office, or working remotely—you can clear the flag directly on macOS with [NTFSSync](https://apps.apple.com/app/id6475194342):

1. Connect the locked drive and open **NTFSSync**. It flags volumes that are dirty or improperly unmounted.
2. Select the drive and click **First Aid / Repair**. The repair engine checks the Master File Table (MFT) and journal, resolves minor inconsistencies, and clears the Dirty Bit and hibernation lock in userspace.
3. Once the scan finishes (usually within a few seconds), NTFSSync remounts the drive read-write in Finder. Press `⌘I` on the volume to confirm permissions are back to read-write.

## Preventing Repeat Lockouts

Two small habits prevent most of these:

- **Turn off Fast Startup on Windows PCs you own.** Open *Control Panel > Power Options > Choose what the power buttons do*, click *Change settings that are currently unavailable*, and uncheck **Turn on fast startup**.
- **Actually eject drives before unplugging.** Use Finder's eject button (or NTFSSync's **Eject All Drives** menu item) and wait for the icon to disappear before pulling the USB cable.

One caveat: if you intentionally share a drive between a Mac and a Windows machine that *is* hibernated with unsaved work inside Windows, boot Windows back up properly rather than clearing the hibernation flag from macOS. Otherwise, once the data is flushed, clearing the dirty bit on Mac gets you moving again without borrowing a laptop.
