---
layout: ../../layouts/BlogPostLayout.astro
title: "AES-256 Encrypted ZIP and 7Z Files on Mac: Why ZipCrypto Isn't Enough"
date: "2026-10-19"
description: "Why legacy ZipCrypto (including macOS Terminal's zip -e) fails modern security reviews, how AES-256 and 7Z header encryption differ, and how to create encrypted archives on Mac."
tags: ["ZipGo", "macOS", "Encryption", "Security", "Enterprise Compliance"]
product: "ZipGo"
---

When you email payroll sheets, signed contracts, patient exports, or source archives, adding a password to a `.zip` file feels like the responsible move. The catch is that not all password-protected ZIPs use real modern encryption—and macOS's built-in command-line `zip -e` still defaults to a cipher from 1989.

If your work falls under GDPR, HIPAA, or SOC 2 security policies, knowing the difference between **ZipCrypto** and **AES-256** matters.

## Why Legacy ZipCrypto Fails

The original ZIP specification shipped with **ZipCrypto** (traditional PKZIP encryption). It has been broken for decades:

- **Known-plaintext attacks.** Following cryptanalyst Eli Biham's work in the 1990s, tools like `bkcrack` can recover internal ZipCrypto keys if an attacker knows even a small stretch of plaintext—such as predictable header bytes inside a PDF, PNG, or Office XML file—without guessing your actual passphrase.
- **Fast offline cracking.** Tools like `hashcat` can also test massive password lists quickly on modern GPUs against ZipCrypto headers.
- **Audit flags.** Penetration tests and corporate DLP scanners routinely flag ZipCrypto archives as weak encryption.

## AES-256 and 7Z Header Encryption

Modern compliance standards expect **AES-256 (Advanced Encryption Standard with a 256-bit key)**, approved by NIST:

- Brute-forcing a 256-bit key directly is computationally infeasible with current and foreseeable hardware.
- Apple Silicon (M1–M4) includes hardware AES instructions, so encrypting large archives barely registers on CPU load or battery compared to software-only ciphers.

One detail people often overlook with **AES-256 in `.zip`**: it encrypts file *contents*, not the central directory table. Anyone who gets hold of the `.zip` can still read the file names, folder layout, and file sizes without knowing the password.

If file names themselves are sensitive (for example, `Patient_John_Doe_Scan.dcm` or `Acquisition_Model.xlsx`), use **`.7z` with Header Encryption** enabled. That scrambles the directory table, file names, sizes, and timestamps alongside the payload.

## What macOS Gives You Out of the Box

Finder's built-in **Compress** command has no password option at all.

In Terminal, macOS ships Info-ZIP's `zip -e archive.zip file.txt`, which *only* writes weak ZipCrypto—there is no AES-256 flag in Apple's bundled `zip` binary. If you want free command-line AES-256 on macOS without a GUI, you can install `7zip` via Homebrew (`brew install sevenzip`) and run `7zz a -t7z -mhe=on -p archive.7z folder/` (or use encrypted `.dmg` disk images via Disk Utility for Mac-to-Mac transfers).

## Creating AES-256 Archives from Finder with ZipGo

If you don't want to live in Terminal or ask non-technical teammates to run `7zz`, [ZipGo](https://apps.apple.com/app/id6799313183) puts AES-256 ZIP and 7Z encryption into Finder's right-click menu:

1. Select the files or folder in Finder.
2. Right-click and choose **Compress with ZipGo**.
3. Pick `.zip` (broadest built-in compatibility with Windows/macOS/mobile clients) or `.7z` (stronger compression and optional header encryption).
4. Enable **Password Protection**, enter your passphrase, and compress.

Recipients on Windows can unpack AES-256 ZIPs with 7-Zip, WinRAR, or modern Windows 11 Explorer (7Z requires 7-Zip/WinRAR or similar); Mac recipients can use ZipGo, Keka, or `7zz`.

## Practical Security Habits

- **Send the passphrase separately.** Never drop the password in the same email thread as the archive. Use Signal, an internal chat DM, or SMS.
- **Use a real passphrase.** Four or five random words (or a password-manager-generated string of 14+ characters) beats a short dictionary word with a `1!` bolted onto the end.
- **Remember compatibility.** Older built-in extractors (including some older macOS Archive Utility versions and legacy mail gateways) choke on AES-256 ZIPs—give recipients a heads-up if they're opening it on a locked-down machine, and use an encrypted `.dmg` if you know everyone on the thread is on macOS.
