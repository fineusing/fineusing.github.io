---
layout: ../../layouts/BlogPostLayout.astro
title: "How to Open Multi-Part Split Archives (.7z.001, .part1.rar, .z01) on Mac"
date: "2026-10-19"
description: "Why macOS Archive Utility fails on .7z.001, .part1.rar, and .z01/.zip split archives, the naming rules that trip people up, and how to extract them cleanly."
tags: ["ZipGo", "macOS", "Archives", "Troubleshooting", "File Management"]
product: "ZipGo"
---

Large 3D asset packs, camera raw dumps, game mods, and VM images are frequently split into numbered chunks to dodge upload caps or FAT32's 4GB file-size limit:

```text
Game_Assets.7z.001
Game_Assets.7z.002
Game_Assets.7z.003
```

or:

```text
Project_Backup.part1.rar
Project_Backup.part2.rar
Project_Backup.part3.rar
```

or:

```text
Raw_Footage.z01
Raw_Footage.z02
Raw_Footage.zip
```

Double-clicking the first chunk in macOS Finder doesn't work—**Archive Utility** has no multi-volume chaining, so it either throws `Error 79 - Inappropriate file type or format` or stops partway through.

## How Split Archives Actually Work

These files aren't independent archives; they're slices of one continuous compressed stream. That means three rules always apply:

1. **Every part must live in the same folder.** If `.002` is still sitting in another subfolder or didn't finish downloading, extraction fails—no tool can rebuild missing bytes.
2. **Exact base names must match.** Browsers love turning duplicate downloads into `Game_Assets (1).7z.002`. Strip the ` (1)` so every part shares the identical prefix:
   - **7-Zip:** `name.7z.001`, `name.7z.002`, `name.7z.003`...
   - **RAR:** `name.part1.rar`, `name.part2.rar`, ... (or legacy `name.rar`, `name.r00`, `name.r01`...)
   - **ZIP:** `name.z01`, `name.z02`, ... plus the final index file `name.zip`
3. **Start from the right volume.** Open `.001` for 7Z sets, `.part1.rar` (or `.rar`) for RAR sets, and `.zip` (the master index) or `.z01` depending on the extractor for ZIP sets.

## Extracting in Terminal (Free)

If you have Homebrew, `7zz` (`brew install sevenzip`) handles `.7z.001` and many split sets cleanly:

```bash
7zz x Game_Assets.7z.001
```

For split `.zip` sets (`.z01` + `.zip`), macOS's built-in `zip -s 0` can sometimes stitch them into a single archive first (`zip -s 0 Raw_Footage.zip --out combined.zip`), though `7zz` or a GUI extractor is usually simpler when mixed formats or passwords are involved.

*(Watch out for a common trick online: never run `cat` blindly on `.part1.rar` or `.z01` sets—that only works on raw byte-split `.001` files created by `split` or 7-Zip's "store" split, not structured RAR/ZIP multi-volume headers.)*

## Extracting Multi-Part Sets from Finder with ZipGo

If you prefer not to manage CLI tools, [ZipGo](https://apps.apple.com/app/id6799313183) chains split sets straight from Finder's right-click menu:

1. Put all parts in the same folder with intact filenames.
2. Right-click the starting volume (`.7z.001`, `.part1.rar`, or `.zip` / `.z01`).
3. Choose **Preview Archive** first if you want to verify the file table before committing dozens of gigabytes of disk space—or pick **Extract with ZipGo** / **Extract to Subfolder**.
4. If the archive is encrypted, enter the password once; ZipGo decrypts across all chained volumes.

## Quick Checklist When Extraction Fails

- **Check byte sizes.** Every volume *except the last one* should have the exact same byte count. If part 1 and part 2 are identical and part 3 (not the last part) is smaller, part 3 was truncated—re-download it.
- **Fix browser suffixes.** Remove ` (1)` or `-copy` additions so the sequence matches verbatim.
- **Check free disk space.** Make sure the destination disk has enough space for the full *uncompressed* result (plus a bit of headroom), not just the size of one part.
