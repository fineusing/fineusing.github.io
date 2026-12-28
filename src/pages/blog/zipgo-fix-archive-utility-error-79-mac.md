---
layout: ../../layouts/BlogPostLayout.astro
title: "How to Fix Archive Utility Error 79 (Inappropriate file type or format) on Mac"
date: "2026-10-19"
description: "What macOS Archive Utility Error 79 actually means (POSIX EINVAL / format mismatch), common triggers like ZIP64, Deflate64, split archives, and encrypted headers, and how to extract the file."
tags: ["ZipGo", "macOS", "Error 79", "Troubleshooting", "File Recovery"]
product: "ZipGo"
---

If you've used a Mac for more than a few months, you've probably hit this dialog:

```text
Unable to expand "archive.zip" into "Downloads".
(Error 79 - Inappropriate file type or format)
```

The message is famously unhelpful. It doesn't tell you whether the download was truncated, the password is wrong, or macOS just doesn't understand a perfectly valid archive format. Most of the time, the file isn't broken—**Archive Utility** simply bailed out with a generic format error.

## What Actually Triggers Error 79

Error 79 corresponds to an invalid/unsupported file type or format error returned when macOS's built-in extraction layer hits an archive structure it can't parse. Four triggers account for most cases:

### 1. ZIP64 Large-Archive Quirks
The original ZIP format topped out at 4GB and 65,535 entries. Modern compressors use **ZIP64** extensions to lift those limits. While tools like 7-Zip and WinRAR handle ZIP64 consistently, Archive Utility occasionally trips over non-standard extra-field layouts in large archives created on Windows or Linux.

### 2. Multi-Part Split Archives
If you downloaded `backup.z01`, `backup.z02`, and `backup.zip` (or `.7z.001` / `.part1.rar`) and double-clicked a segment, Archive Utility has no multi-volume chaining. It tries to read a single chunk as a standalone archive, can't locate the central directory, and throws Error 79.

### 3. Unsupported Compression Methods Inside `.zip`
A `.zip` wrapper can hold streams compressed with different algorithms:

- **Deflate (Method 8):** supported natively on macOS.
- **Deflate64 (Method 9):** sometimes produced by Windows tools and 7-Zip; often rejected by macOS's older `unzip` and Archive Utility.
- **Bzip2 (Method 12) / LZMA (Method 14):** used for tighter compression, also outside standard old ZIP expectations.

When Archive Utility hits a method ID it doesn't implement, it stops with Error 79.

### 4. Encrypted Central Headers in `.7z` or `.rar`
If the sender turned on **Encrypt file names** (header encryption), the directory table itself is encrypted. macOS's built-in extractor can't inspect the archive structure, so it reports an inappropriate file type instead of asking for a password.

## Checking the File First in Terminal

Before blaming the file, run a quick sanity check in Terminal:

```bash
file archive.zip
unzip -t archive.zip
```

Sometimes a failed web download leaves you with an HTML error page saved with a `.zip` extension—`file` catches that instantly (`HTML document text`).

If it *is* a real archive, macOS's bundled `unzip` (based on older Info-ZIP code) often prints a more honest hint:

```text
warning [archive.zip]:  extra bytes at beginning or within zipfile
error [archive.zip]:  cannot find zipfile directory...
```

or:

```text
unsupported compression method 9
```

For a free command-line fix on macOS, installing `7zip` (`brew install sevenzip`) or `unar` (`brew install unar`) handles ZIP64, Deflate64, LZMA, and header-encrypted `.7z` archives far more reliably than Apple's built-in tools.

## Opening Error 79 Files in Finder with ZipGo

If you prefer staying in Finder, [ZipGo](https://apps.apple.com/app/id6799313183) supports the codecs and header layouts that trip up Archive Utility:

- **Offset scanning.** Handles archives with unexpected leading bytes added by servers or download managers.
- **Broader codecs.** Supports Deflate, Deflate64, Bzip2, LZMA, LZMA2, PPMd, Zstandard, and Brotli.
- **ZIP64 and split volumes.** Properly reads 64-bit offsets and chains `.z01`/`.7z.001`/`.part1.rar` sets sitting in the same folder.
- **Header-encrypted archives.** Prompts for the password instead of throwing a format error.

Right-click the archive in Finder and choose **Preview Archive** first—if ZipGo renders the file tree, the archive is intact and you can extract all of it or pull out specific files.

## Quick Triage Table

| Symptom | Likely cause | What to do |
| :--- | :--- | :--- |
| `file` says HTML / ASCII text | Broken download saved an error page | Re-download the file |
| Fails over 4GB | ZIP64 header quirk | Try `7zz`, `unar`, or ZipGo |
| Fails on `.z01` / `.001` | Split archive volume | Put all parts in one folder; open with a multi-volume tool |
| `unsupported compression method 9` | Deflate64 / LZMA inside ZIP | Use `7zz` or ZipGo |
| Instant Error 79 on `.7z` | Encrypted file names | Extract with a tool that prompts for the header password |
| Truncated / interrupted download | Incomplete bytes | Re-download if possible; otherwise salvage readable entries |

Don't trash an important download purely because Archive Utility threw Error 79—check it with `file` or a modern extractor first. If the download really *is* truncated, no tool can resurrect missing bytes, though tools like `7zz` or ZipGo can sometimes pull out intact entries before the break.
