---
layout: ../../layouts/BlogPostLayout.astro
title: "Completely Uninstall Mac Apps & Clean Leftover Caches"
date: "2025-03-02"
description: "Dragging an app to Trash leaves gigabytes of caches and plists in ~/Library. How macOS app leftovers work and how to clean them out safely."
tags: ["AppPad", "Uninstall Mac Apps", "Deep Uninstall", "Clean Caches", "macOS Storage", "App Cleaner"]
product: "AppPad"
---

Most people switching to macOS hear the same advice: drag an app to the Trash and you're done. For small, self-contained utilities or sandboxed App Store apps, that's mostly true. For larger Electron apps, creative suites, local AI tools, and chat clients, dragging the `.app` bundle out of `/Applications` leaves behind gigabytes of orphaned data in `~/Library`.

Months later, Storage settings shows a bloated **System Data** bar and you're left guessing where your SSD space went.

## Where macOS Apps Actually Store Files

The icon in `/Applications` is just a bundle directory containing the executable and static resources. Runtime state lives across several hidden folders inside your home directory:

1. **`~/Library/Application Support/<AppName>`**: Databases, downloaded models, offline attachments, plugins. A 400 MB app can easily accumulate 5–25 GB here.
2. **`~/Library/Caches/<bundle-identifier>`**: Temporary buffers, web caches, updater downloads.
3. **`~/Library/Preferences/<bundle-identifier>.plist`**: Saved settings, window positions, feature flags.
4. **`~/Library/Saved Application State/`**: Window snapshots for restoring state across restarts.
5. **`~/Library/LaunchAgents/`**: Per-user background agents that can keep trying to start a deleted binary.

Dragging the `.app` bundle to the Trash only deletes the bundle itself. Everything in `~/Library` stays put.

## Two Common Ways People Clean Them Out

- **Manually in Finder / Terminal**: Hit `⇧⌘G` in Finder, open `~/Library/Application Support`, and hunt by name or bundle ID. It works fine if you know what you're looking at and check each folder first—it's just tedious when an app's vendor name doesn't match its marketing name (and risky if you delete something shared between two apps from the same vendor).
- **Heavy system cleaners**: Many commercial Mac cleaners charge annual subscriptions and run persistent menu bar daemons with constant notifications just to occasionally delete files.

## Right-Click Deep Uninstall in AppPad

AppPad builds a lightweight leftover scanner straight into the app launcher grid, so you don't need a separate daemon running in the background:

1. Open **AppPad** and find the app you want removed.
2. Right-click the icon (or two-finger tap) and pick **Deep Uninstall**.
3. AppPad checks the app's bundle identifier against `Application Support`, `Caches`, `Preferences`, and `Saved Application State`.
4. Review the itemized list—bundle size, offline data paths, plists—before confirming. Always glance over `Application Support` entries if you think you might reinstall the app later and want to keep local configs or databases.
5. Confirm to remove the bundle and the selected leftovers together.

There's also a **Show in Finder** option in the same context menu, useful when you just want to check whether an app sits in `/Applications` or `~/Applications` without digging through folders.

## When Trashing Is Already Enough

If you're removing a small single-purpose utility or a Mac App Store app you only tested for five minutes, dragging it to the Trash (or deleting it via Launchpad/Applications) is fine. Deep uninstall really pays off for heavy chat apps, browser profiles, dev tools, and creative software whose caches quietly eat up non-upgradable MacBook storage.
