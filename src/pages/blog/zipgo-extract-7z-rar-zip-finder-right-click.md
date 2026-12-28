---
layout: ../../layouts/BlogPostLayout.astro
title: "Extract 7Z, RAR, and ZIP Files via Finder Right-Click on Mac"
date: "2025-02-12"
description: "Why macOS Archive Utility skips 7Z and RAR files, and how to unpack 30+ archive formats straight from Finder's right-click menu without extra drop windows."
tags: ["ZipGo", "macOS", "Archiver", "Unzip 7z RAR", "Productivity"]
product: "ZipGo"
---

macOS handles plain `.zip` files well enough when you double-click them. Once a download arrives as `.7z`, `.rar`, or `.tar.xz`, though, **Archive Utility** hits a wall—it either refuses to open the file or unpacks only the outer compression layer and leaves you staring at a `.tar` you have to double-click a second time.

## Why You Keep Running Into Non-ZIP Formats

Even though `.zip` is everywhere, different ecosystems stick with their own defaults:

- **`.7z`** uses LZMA/LZMA2 for noticeably smaller files when distributing software builds or large asset bundles.
- **`.rar`** (including RAR5) is still common in shared media, game mods, and Windows offices.
- **`.tar`, `.gz`, `.bz2`, `.xz`** dominate Linux packages, server backups, and open-source releases.
- **`.iso`, `.cab`, `.vhd`, `.arj`** turn up regularly as disk images, Windows installers, or older backups.

## Extracting in Place from Finder

When you already have a folder open in Finder, switching to a separate utility window or dragging a file onto a Dock icon adds unnecessary friction. [ZipGo](https://apps.apple.com/app/id6799313183) puts extraction directly into Finder's right-click menu using a sandboxed Finder Sync extension:

- **Extract to Current Folder** when the archive already wraps everything inside a single top-level folder.
- **Extract to Dedicated Folder** when you aren't sure what's inside—ZipGo creates a subfolder matching the archive name so loose files don't scatter across `Downloads/` or your Desktop.
- **Broad format coverage.** Handles 30+ common formats including `7Z`, `ZIP`, `RAR`, `TAR`, `GZIP`, `BZIP2`, `XZ`, `ISO`, `CAB`, `ARJ`, `LZIP`, and `VHD`, compiled natively in Swift for Apple Silicon (M1–M4) and Intel Macs.

### Setup
1. Install **ZipGo** from the Mac App Store.
2. Open ZipGo once and enable its Finder extension in *System Settings > Extensions* (or *General > Login Items & Extensions* on newer macOS releases).
3. Right-click any `.rar`, `.7z`, or `.zip` file in Finder and pick where to unpack it.

## Free Alternatives Worth Mentioning

If you only hit a `.rar` or `.7z` file twice a year, **The Unarchiver** (free) or Homebrew's `unar` / `7zz` CLI tools cover basic extraction with no cost. Right-click integration in ZipGo starts paying off when you deal with mixed formats daily and also want previewing, clean Windows ZIP exports, or subfolder enforcement without leaving Finder.
