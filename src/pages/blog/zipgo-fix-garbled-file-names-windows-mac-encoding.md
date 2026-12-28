---
layout: ../../layouts/BlogPostLayout.astro
title: "Fix Garbled Filenames When Unzipping Windows Archives on Mac (CP936, Shift-JIS, Big5)"
date: "2026-10-19"
description: "Why Windows ZIP files from China, Japan, Korea, or Taiwan turn into mojibake filenames on macOS, why BSD unzip -O fails, and how to extract them cleanly."
tags: ["ZipGo", "macOS", "Encoding", "Troubleshooting", "Productivity"]
product: "ZipGo"
---

If you exchange `.zip` files with Windows users in China, Japan, Taiwan, or South Korea, you've probably unpacked an archive in Finder and ended up with filenames like this:

```text
Î´ÃûÎÄµµ.docx
2026Äê¶È²ÆÎñ±¨±í.xlsx
â€¢â„¢â€_v2_final.pdf
```

The files themselves still open fine—the contents aren't corrupted—only the filenames turned into mojibake.

## Why This Happens: UTF-8 vs Legacy Windows Code Pages

It's a classic default-encoding mismatch:

- **macOS expects UTF-8.** APFS and HFS+ store filenames as UTF-8, and Archive Utility assumes raw bytes inside older ZIP headers are UTF-8 too.
- **Older Windows ZIP tools write local OEM code pages.** Without the ZIP UTF-8 flag set, filenames are stored as raw bytes using the sender's Windows locale:
  - Mainland China: `CP936` / `GBK` / `GB18030`
  - Japan: `CP932` / `Shift-JIS`
  - Taiwan & Hong Kong: `CP950` / `Big5`
  - South Korea: `CP949` / `EUC-KR`
  - Western Europe: `Windows-1252`

When Archive Utility decodes multi-byte GBK or Shift-JIS sequences as UTF-8, you get accented Latin junk or replacement glyphs (``).

## Why `unzip -O CP936` Fails on macOS

Many online guides tell you to run:

```bash
unzip -O CP936 project_files.zip -d ./extracted_folder
```

On stock macOS, that fails immediately with `unzip: invalid option -- O`—Apple's bundled BSD/Info-ZIP `unzip` doesn't include the `-O` encoding-override patch that some Linux distros ship.

If you want a free command-line fix, install `unar` via Homebrew (`brew install unar`). It detects encodings automatically and also accepts `-e` to specify one explicitly:

```bash
unar project_files.zip
# Or force a specific code page if auto-detection misses:
unar -e CP936 project_files.zip
```

Even with `unar`, guessing between `CP936`, `CP932`, and `CP950` gets tedious when you get archives from multiple regions, and password-protected or split archives are easier to deal with visually.

## Automatic Encoding Detection in Finder with ZipGo

[ZipGo](https://apps.apple.com/app/id6799313183) checks the raw byte patterns in the archive's central directory before writing filenames to disk:

1. Right-click the `.zip`, `.7z`, or `.rar` file in Finder.
2. Pick **Preview Archive** first if you want to verify the decoded Chinese, Japanese, or Korean filenames before extracting.
3. Choose **Extract with ZipGo** (or **Extract to Subfolder**). Non-UTF-8 headers are decoded from `GB18030`/`CP936`, `Shift-JIS`, `Big5`, `EUC-KR`, or `Windows-1252` and converted cleanly to UTF-8 on APFS.

```text
Archive Utility:   Î´ÃûÎÄµµ.docx
ZipGo / unar:      2026年度业务合同草案.docx
```

## Quick Comparison

| Scenario | Archive Utility | Stock macOS `unzip` | `unar` (Homebrew) | ZipGo |
| :--- | :--- | :--- | :--- | :--- |
| **GBK / CP936 (China)** | Garbled | No `-O` flag | Yes (auto / `-e`) | Yes (auto) |
| **Shift-JIS / CP932 (Japan)** | Garbled | No `-O` flag | Yes (auto / `-e`) | Yes (auto) |
| **Big5 / CP950 (Taiwan/HK)** | Garbled | No `-O` flag | Yes (auto / `-e`) | Yes (auto) |
| **Preview decoded names first** | No | No | `lsar` CLI text | Interactive tree UI |

## Prevention Tip for Senders

If the person sending the ZIP has any control over their tools, ask them to compress with **7-Zip** (or enable the UTF-8 filename option) instead of older Windows shell zippers—once the UTF-8 flag is properly set in the archive header, macOS Archive Utility, Terminal, and every third-party tool display the filenames cleanly.
