---
layout: ../../layouts/BlogPostLayout.astro
title: "How to Create Clean ZIP Files on Mac Without __MACOSX or .DS_Store"
date: "2026-10-19"
description: "Why macOS injects __MACOSX folders, ._ AppleDouble files, and .DS_Store into ZIPs—how to strip them in Terminal with zip -r -X, and how to do it automatically from Finder."
tags: ["ZipGo", "macOS", "Windows", "Productivity", "Finder"]
product: "ZipGo"
---

Compress a folder with Finder's built-in **Compress** command and send it to a colleague on Windows, and they won't see the clean 3-file folder you started with. They'll see this:

```text
Deliverables/
├── __MACOSX/
│   ├── ._Project_Proposal.pdf
│   ├── ._Final_Mockup.png
│   └── ._Budget_Sheet.xlsx
├── .DS_Store
├── Project_Proposal.pdf
├── Final_Mockup.png
└── Budget_Sheet.xlsx
```

Every time, someone replies asking why there are duplicate `._` files that fail to open or what the `__MACOSX` folder is doing there.

## Why macOS Adds `__MACOSX`, `._*`, and `.DS_Store`

It comes down to how macOS stores metadata that the classic ZIP format doesn't natively represent:

- **AppleDouble (`._`) sidecar files.** APFS and HFS+ attach extended attributes (`xattr`), Finder tags, color labels, comments, and quarantine flags to files. When Finder creates a ZIP, it splits each file's metadata into a sidecar prefixed with `._`.
- **The `__MACOSX` directory.** Finder groups those `._` sidecars inside `__MACOSX`. Another Mac recognizes and hides that folder automatically during extraction; Windows Explorer does not, so users see every `._` file sitting in plain sight as an unreadable 1KB–4KB stub.
- **`.DS_Store`.** Finder drops a hidden `.DS_Store` file into folders to remember icon positions, sort order, and view options. It's invisible on macOS by default, visible on Windows.

None of these files are harmful—they're just noise on Windows and Linux, and they occasionally break automated ingestion scripts or submission portals that choke on unexpected files.

## Stripping Them in Terminal

If you're comfortable in Terminal, macOS already ships everything you need to make a clean ZIP:

```bash
# Optional: remove AppleDouble files already sitting in the folder
dot_clean /path/to/folder

# Zip without extended attributes (-X) and exclude .DS_Store / __MACOSX
cd /path/to/folder
zip -r -X ../deliverables.zip . -x "*.DS_Store" -x "__MACOSX*" -x "*/.*"
```

The `-X` flag stops `zip` from writing extended attributes, and the `-x` exclusions skip `.DS_Store` and hidden artifacts. Be careful with `-x "*/.*"` if your project *intentionally* includes dotfiles like `.env.example` or `.gitignore`—in that case, drop that last flag and only exclude `"*.DS_Store"` and `"__MACOSX*"`.

## Doing It Automatically from Finder with ZipGo

If you don't want to open Terminal every time—or you're helping designers, PMs, or account managers send clean client ZIPs—[ZipGo](https://apps.apple.com/app/id6799313183) handles this automatically inside Finder's right-click menu:

1. Select the folder or files in Finder.
2. Right-click and choose **Compress with ZipGo**.
3. ZipGo omits `.DS_Store` across subdirectories, skips AppleDouble `._` sidecars, and never generates a `__MACOSX` folder.

Windows and Linux recipients extract only the actual deliverables:

```text
Deliverables/
├── Project_Proposal.pdf
├── Final_Mockup.png
└── Budget_Sheet.xlsx
```

## Quick Comparison

| Feature | Finder Compress | Terminal `zip -r -X` | ZipGo |
| :--- | :--- | :--- | :--- |
| **Omits `__MACOSX` / `._*`** | No (always included) | Yes (with `-X`) | Yes (default) |
| **Excludes `.DS_Store`** | No | Yes (with `-x`) | Yes (default) |
| **Usable by non-CLI teammates** | Yes | No | Yes (right-click) |
| **AES-256 password option** | No | No (`-e` uses ZipCrypto) | Yes |
| **Split volumes** | No | Requires piping through `split` | Yes (built-in presets) |

## Caveat

If you are archiving macOS-specific files where **Finder tags, custom icons, or extended attributes matter** when restoring onto another Mac, keep Finder's built-in Compress (or omit `-X`). For anything heading to Windows, Linux, web upload forms, or clients, clean archives without `__MACOSX` and `.DS_Store` are the way to go.
