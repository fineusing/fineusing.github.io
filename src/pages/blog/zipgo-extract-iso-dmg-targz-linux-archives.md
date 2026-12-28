---
layout: ../../layouts/BlogPostLayout.astro
title: "Extracting ISO, DMG, TAR.GZ, TAR.XZ, and Linux Packages on macOS"
date: "2026-10-19"
description: "How to extract files from ISO and DMG images without mounting them to /Volumes, unpack .tar.xz tarballs in one step, and inspect .deb or .rpm packages on Mac."
tags: ["ZipGo", "macOS", "Developer Tools", "SysAdmin", "Linux on Mac"]
product: "ZipGo"
---

If you do development, DevOps, or sysadmin work on a Mac, you run into container formats that macOS's consumer tools treat awkwardly:

- Pulling a config file or installer script out of an Ubuntu or Windows **`.iso`** without mounting it.
- Unpacking **`.tar.gz`**, **`.tar.bz2`**, or **`.tar.xz`** tarballs in one step.
- Checking what binaries or scripts live inside a **`.deb`** (Debian/Ubuntu) or **`.rpm`** (Fedora/RHEL) package.
- Extracting files from a **`.dmg`** without leaving another virtual disk sitting on your desktop.

## Why Double-Clicking `.iso` and `.dmg` Gets Annoying

Double-clicking a disk image on macOS invokes `hdiutil` and mounts it as a read-only volume under `/Volumes/`:

```text
/Volumes/Ubuntu 24.04 LTS amd64
```

That's fine when you want to drag an app into `/Applications`. It's less convenient when you just wanted to inspect the contents:

- Every image leaves another virtual drive icon on your desktop and sidebar.
- If Spotlight, a Finder window, or a shell tab still references a path inside it, ejecting fails with *"disk in use"* until you track down the process or run `hdiutil detach -force`.
- Mounted images are read-only, so you have to copy files elsewhere to edit them anyway.
- Non-macOS filesystems inside an image trigger *"The disk you attached was not readable by this computer."*

## Command-Line Options

In Terminal, `tar` covers Unix tarballs well once you remember the compression flags:

```bash
tar -xzvf archive.tar.gz   # gzip
tar -xJvf archive.tar.xz   # xz
tar -xjvf archive.tar.bz2  # bzip2
```

(Modern BSD `tar` on macOS often auto-detects compression with just `tar -xvf archive.tar.xz`, which saves memorizing `-z`/`-j`/`-J`.)

For `.iso`, `.deb`, `.rpm`, and `.cab` files, `tar` alone falls short unless you install extra tools (`7zz`, `ar`, `cpio`, or `rpm2cpio` via Homebrew). On Linux packages, remember that `.deb` is an `ar` archive containing `data.tar.*`, and `.rpm` wraps a `cpio` payload—both are quick to inspect in a shell once you have those utilities installed.

## Extracting Containers Directly from Finder with ZipGo

If you'd rather treat disk images, tarballs, and Linux packages like normal folders in Finder, [ZipGo](https://apps.apple.com/app/id6799313183) extracts over 30 formats directly without mounting virtual drives:

- **Disc images:** `.iso`, `.img`, `.dmg`
- **Unix/Linux tarballs:** `.tar`, `.tar.gz`, `.tgz`, `.tar.bz2`, `.tbz2`, `.tar.xz`, `.txz`, `.tar.lzma`
- **Linux packages:** `.deb`, `.rpm`
- **Windows containers:** `.cab`, `.wim`, `.vhd`, `.chm`
- **General/legacy archives:** `.rar` (including RAR5), `.7z`, `.arj`, `.lzh`, `.z`

Right-click the file in Finder and choose **Extract with ZipGo** (or **Extract to Subfolder**), or choose **Preview Archive** to browse the directory tree and pull out a single `.sh` script or `manifest.json` without unpacking the whole image.

## Format Comparison

| Format | Built-in macOS behavior | Terminal | ZipGo |
| :--- | :--- | :--- | :--- |
| **`.iso`** | Mounts to `/Volumes/` | `hdiutil attach` or `7zz x` | Direct folder extraction |
| **`.tar.xz`** | Often two steps (xz, then tar) | `tar -xJvf` | One-step extraction |
| **`.deb` / `.rpm`** | Not supported | `ar` / `cpio` / `rpm2cpio` | Extracts payload directly |
| **`.dmg`** | Mounts to `/Volumes/` | `hdiutil attach` | Extracts without mounting |
| **Browse contents** | None | `tar -tf` / `7zz l` | Interactive tree preview |

## When to Stick with `hdiutil` or `tar`

If you're installing a normal signed Mac app from a `.dmg`, double-clicking to mount and verifying the Gatekeeper prompt is still the right flow. For scripts and CI pipelines, `tar` and `7zz` belong in Terminal. ZipGo is mainly convenient for ad-hoc inspection in Finder—grabbing one payload from an `.iso` or unpacking `.tar.xz`/`.deb` files without cluttering `/Volumes/`.
