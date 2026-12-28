---
layout: ../../layouts/BlogPostLayout.astro
title: "How to Create New Files from the Right-Click Menu in macOS Finder"
date: "2025-02-10"
description: "macOS Finder omits a 'New File' right-click option. Here are the usual workarounds, where they fall short, and how to add TXT, DOCX, XLSX, JSON, and custom templates with Rightly."
tags: ["Rightly", "macOS", "Finder", "Productivity"]
product: "Rightly"
---

One of the first surprises when moving from Windows to a Mac is right-clicking inside an empty Finder folder and realizing there is no **New > Text Document** option. Whether you want a blank `.txt` note, a `.docx` draft, an `.xlsx` sheet, or a `.json` config file, Finder expects you to open the app first, pick *File > New*, and then navigate back to that folder in the Save dialog.

## Why macOS Leaves It Out

macOS has historically favored app-centric workflows: launch Pages or TextEdit, start writing, then decide where to store the file (often iCloud Drive or Recents). That feels natural for single documents, less so when you organize work by directory tree—code repos, client folders, research projects—and already have the destination folder open.

## Usual Workarounds (and Their Limits)

- **Terminal (`touch filename.ext`).** Great for empty text, Markdown, or config files if you already have a shell open. Doesn't help with valid binary Office/iWork files like `.docx`, `.xlsx`, or `.key`, which aren't just zero-byte files.
- **Automator / Shortcuts Quick Actions.** Free and built into macOS, though wiring up prompts for filenames and multiple formats gets clunky, and binary templates still need extra scripting.
- **Legacy Finder injection tools.** Older utilities that inject code into Finder can add right-click items, but often ask you to disable SIP and tend to break after major OS updates.

## Adding a Native "New File" Menu with Rightly

[Rightly](https://apps.apple.com/app/id6806805796) uses Apple's sandboxed Finder Sync extension API, so it adds file creation directly to Finder's context menu without modifying Finder itself.

### Pre-configured Formats
Right out of the box, the **New File** submenu covers common office and developer types:

- **Microsoft Office:** `.docx`, `.xlsx`, `.pptx`
- **Apple iWork:** `.pages`, `.numbers`, `.key`
- **Plain & structured text:** `.txt`, `.rtf`, `.md`, `.json`, `.xml`, `.plist`

Because it copies real starter files rather than just creating empty stubs, Office and iWork apps open them without complaining about invalid headers.

### Custom Templates
Blank files only solve half the problem. If you repeatedly copy the same `README.md`, `.gitignore`, contract header, design brief, or meeting-notes skeleton, you can drop those starter files into Rightly's preferences and trigger them from the same right-click menu.

### Setup
1. Install **Rightly** from the Mac App Store.
2. Open the app and enable its Finder extension in *System Settings > Extensions* (or *General > Login Items & Extensions* on newer macOS versions).
3. Right-click inside any Finder folder and pick **New File**.

## Practical Note

If you only ever need an empty `.txt` or `.md` file inside a coding project, `touch` in Terminal or creating the file inside your editor is faster than reaching for Finder. A right-click menu pays off once you're regularly dropping `.docx`/`.xlsx` files and reusable starter templates straight into client or project folders.
