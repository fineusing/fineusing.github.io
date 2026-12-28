---
layout: ../../layouts/BlogPostLayout.astro
title: "Mirror an iPhone or iPad Screen to Mac (Wi-Fi & USB)"
date: "2025-02-13"
description: "Practical ways to mirror an iPhone or iPad screen to macOS over Wi-Fi AirPlay or USB cable, including audio routing and older Mac compatibility."
tags: ["DeviceMirror", "macOS", "AirPlay", "Screen Mirroring", "iOS"]
product: "DeviceMirror"
---

If you just want to throw a photo or quick slide deck from an iPhone onto a newer Mac on home Wi-Fi, macOS already includes **AirPlay Receiver** (or **QuickTime Player → New Movie Recording** over a USB cable for simple screen capture).

Where the built-in options run thin is older pre-2018 Intel Macs, crowded office Wi-Fi networks, multi-window setups, or low-latency USB mirroring with audio routed properly.

## Choosing Between Wireless and USB

### Wireless AirPlay
- **Good for**: Living-room viewing, casual walkthroughs, standing presentations where a cable gets in the way.
- **Tradeoff**: Shares the Wi-Fi spectrum with everything else in the room, so latency fluctuates and firewalls or VPNs can block discovery.

### USB Wired Mirroring
- **Good for**: App demos on hotel/conference Wi-Fi, OBS captures, fast-paced games, long recording sessions.
- **How it behaves**: The iPhone sends a compressed H.264 video stream over the USB cable (`usbmuxd` / CoreMediaIO rather than raw uncompressed video), which skips Wi-Fi congestion entirely and charges the phone while you mirror. Latency is noticeably lower and steadier than AirPlay.

## What DeviceMirror Adds on Top of Built-In Tools

- **Resizable desktop window**: Keeps your mirrored phone alongside notes, code, or chat instead of hijacking the entire screen.
- **Audio routing**: Passes device audio to your Mac speakers or headphones alongside the video feed.
- **Up to 60 fps output**: Clean scaling for text-heavy app UIs and demos.
- **Older Mac support**: Works on Intel Macs that Apple excluded from native AirPlay Receiver (pre-2018 MacBooks, 2017 iMacs, etc.) as well as Apple Silicon.

## Basic Setup

1. Launch **DeviceMirror** on your Mac.
2. Either join the same Wi-Fi network or plug in a Lightning / USB-C cable (and tap **Trust This Computer** on iOS if prompted).
3. For wireless mirroring, open iOS **Control Center > Screen Mirroring** and select your Mac.

Your phone appears in a regular macOS window. For casual one-off viewing on a supported modern Mac, native AirPlay Receiver is already free and built in—DeviceMirror mostly pays off once you need USB stability, older Mac support, screenshots/recording, or multiple devices at once.
