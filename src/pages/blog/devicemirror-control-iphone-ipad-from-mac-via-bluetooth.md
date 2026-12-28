---
layout: ../../layouts/BlogPostLayout.astro
title: "Control iPhone & iPad from Mac via Bluetooth HID"
date: "2026-11-30"
description: "Why AirPlay won't let you click inside an iPhone window like Android, and how DeviceMirror emulates a standard Bluetooth mouse and keyboard with no jailbreak."
tags: ["DeviceMirror", "Control iPhone from Mac", "Bluetooth HID iOS", "AssistiveTouch", "iPad", "macOS"]
product: "DeviceMirror"
---

Anyone who mirrors both Android and iOS on a Mac runs into the same question right away: clicking inside an Android window works immediately, so why is an AirPlay iPhone window strictly view-only?

It's Apple's sandbox. Android exposes ADB input injection over USB or Wi-Fi debugging. iOS does not allow third-party desktop apps to inject touch events over AirPlay or USB. On a stock, non-jailbroken iPhone, only physical **Bluetooth HID** peripherals—keyboards and mice—are allowed to move a cursor and type across the OS.

DeviceMirror works with that rule instead of around it: your Mac advertises itself as a standard Bluetooth keyboard and mouse, and iOS treats it the same way it treats a Magic Keyboard or third-party mouse.

```text
[Mac Keyboard & Mouse]
        │
        ▼
[macOS Bluetooth HID Emulation in DeviceMirror]
        │
        ▼  (Standard Bluetooth link — no jailbreak or profiles)
[iPhone / iPad]
  └─ Pointer + clicks + scrolling + keyboard typing
```

## First-Time Pairing (and the AssistiveTouch Gotcha)

Setup takes about a minute using the visual guide inside DeviceMirror:

1. **Pair over Bluetooth**: Start Bluetooth control setup in DeviceMirror, then open **Settings > Bluetooth** on your iPhone or iPad and pair with your Mac.
2. **Turn on AssistiveTouch for the cursor**: Keyboard input works right after pairing. For the circular pointer to actually appear and track cleanly on iOS, enable **Settings > Accessibility > Touch > AssistiveTouch**. DeviceMirror reminds you during setup so you aren't staring at the screen wondering why mouse clicks aren't showing up.
3. **Use your Mac peripherals**: Click icons, scroll feeds, or type replies into iMessage, Mail, or mobile-only apps while the phone sits on a charger stand.

## Honest Tradeoffs vs. Android & Built-In Apple Options

- **Pointer vs. true multi-touch**: Because iOS sees a mouse pointer via AssistiveTouch rather than raw touch coordinates, single-finger clicks, drags, and scrolling work well, while complex multi-touch gestures (pinch-zoom, quick two-finger swipes) feel clunkier than ADB control on Android.
- **When Apple's built-in tools are enough**: If you only want to control an iPad next to a newer Mac, **Universal Control** is built right in. If you're on macOS Sequoia + iOS 18 with a supported Apple Silicon/T2 Mac in a supported region, Apple's own **iPhone Mirroring** covers single-iPhone control natively. Bluetooth HID emulation is mainly for everyone else—older Macs, mixed Intel setups, restricted regions, or users who want iPhone and Android windows side by side in one app.
