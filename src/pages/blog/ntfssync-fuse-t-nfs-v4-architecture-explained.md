---
layout: ../../layouts/BlogPostLayout.astro
title: "How FUSE-T and Loopback NFS v4 Power NTFSSync"
date: "2025-02-18"
description: "Why macFUSE hit a wall on Apple Silicon, and how FUSE-T uses macOS's built-in NFS v4 client over localhost to run NTFS safely in userspace."
tags: ["NTFSSync", "FUSE-T", "NFS v4", "macOS Architecture", "Engineering", "Filesystems"]
product: "NTFSSync"
---

For over a decade, mounting non-native filesystems on macOS (NTFS, ext4, SSHFS) meant installing `osxfuse` / **macFUSE**. That model worked fine on Intel Macs until Apple started tightening kernel policy and moved to Apple Silicon. Today, shipping a custom `.kext` means asking users to boot into Recovery Mode and switch to Reduced Security.

**FUSE-T** sidesteps that problem with a pragmatic trick: instead of compiling a custom kernel extension to plug into VFS, talk to one Apple already ships inside macOS.

## What Was Wrong with Classic macFUSE

Traditional macFUSE splits into two pieces:

1. **Userspace library (`libfuse`)**: Parses directory trees and metadata for the target filesystem.
2. **Kernel extension (`fuse.kext`)**: Sits inside VFS to forward syscalls between the kernel and the userspace daemon.

Every `open()` or `write()` crosses the kernel/user boundary multiple times: `Finder → VFS → fuse.kext → IPC → userspace NTFS daemon → raw block I/O`. More importantly, Apple explicitly deprecated third-party kexts, so installing `fuse.kext` triggers boot-security prompts and risks breakage on major macOS releases.

## How FUSE-T Reuses macOS's Built-In NFS v4 Client

macOS already includes a native **NFS v4** client in the kernel. FUSE-T spins up a lightweight, local-only NFS v4 server in userspace bound to `127.0.0.1` on a random port, then mounts it via standard `/sbin/mount_nfs`.

```text
[ Finder / Terminal / Editors ]
               │
               ▼
[ macOS Kernel VFS (Apple NFS v4 Client) ]
               │
               ▼  (loopback 127.0.0.1 — not exposed to LAN)
[ FUSE-T Userspace Daemon (NTFSSync) ]
               │
               ▼
[ libntfs-3g & Raw Block Device ]
               │
               ▼
[ External USB / NVMe SSD ]
```

From Finder's perspective, it's just another mounted volume—no `.kext` loaded, no Recovery Mode required, and nothing exposed to external network interfaces.

## Performance and Honest Tradeoffs

Routing local disk I/O over `127.0.0.1` sounds suspicious until you remember how loopback works in XNU: packets never touch a NIC or physical wire; they stay in memory buffers. NFS v4 also batches metadata ops (`LOOKUP`, `GETATTR`, `OPEN`) using compound RPCs, and Apple's NFS client still benefits from kernel page caching and read-ahead.

For large sequential copies (video assets, backups, disk images), throughput typically stays close to what the USB/SSD enclosure itself can deliver. Where you *can* feel slight differences compared to a dedicated in-kernel driver is:

- **Thousands of tiny files**: Per-file RPC overhead is higher when copying e.g. a giant `node_modules` folder.
- **macOS metadata quirks**: Finder writes `.DS_Store` and AppleDouble (`._*`) sidecar files unless suppressed, and certain Unix-specific extended attributes or symlinks behave slightly differently than on APFS.

## Why Users Still Prefer It on Modern Macs

For everyday NTFS read, write, and formatting on Apple Silicon, trading a tiny bit of small-file latency for userspace isolation is usually an easy call:

- **No kernel panics** from a corrupt sector or yanked USB cable—only the userspace process sees the error.
- **Full Security and SIP stay enabled** across macOS upgrades.
- **Works on MDM-managed laptops** that forbid third-party kernel extensions.

It's a clean example of building on what macOS already supports instead of fighting Apple's kernel deprecation roadmap.
