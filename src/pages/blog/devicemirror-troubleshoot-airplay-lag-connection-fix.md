---
layout: ../../layouts/BlogPostLayout.astro
title: "Fix AirPlay on Mac: Missing Devices, Lag & Black Screens"
date: "2026-10-28"
description: "iPhone not finding your Mac in AirPlay? Choppy frames or a black screen with audio? A 5-step checklist covering AP isolation, firewall rules, mDNS, and DRM."
tags: ["DeviceMirror", "AirPlay Troubleshooting", "Screen Mirroring", "Network Fix", "macOS Firewall", "Black Screen Fix"]
product: "DeviceMirror"
---

AirPlay issues on macOS usually fall into three buckets: your Mac disappears from the Control Center list, the stream stutters every couple of seconds, or audio plays fine while the video window stays black.

Before reinstalling apps or resetting network settings, check the usual local networking culprits—hardware failure is almost never the cause.

```text
Mirroring problem?
   ├─ 1. Router AP / Client Isolation or Guest Wi-Fi
   ├─ 2. macOS Firewall & Local Network permission
   ├─ 3. Multicast / mDNS (port 5353) filtering
   ├─ 4. Black screen + audio -> FairPlay DRM
   └─ 5. Still flaky? Switch to a USB cable
```

## 1. AP Isolation and Guest Wi-Fi

**Symptom**: Both devices are online on the same Wi-Fi name, yet the Mac never appears in Screen Mirroring.

Office networks, hotels, and router "Guest" SSIDs commonly enable **AP Isolation (Client Isolation)** so devices can reach the internet without seeing each other locally.

- On a home router, log into the admin page, look under wireless settings, and turn off **AP Isolation / Client Isolation**.
- Confirm both devices are on the same non-guest SSID (prefer **5 GHz** over crowded 2.4 GHz).
- On corporate or hotel Wi-Fi you don't control, skip wireless debugging and use a USB cable.

## 2. macOS Firewall and Local Network Permissions

**Symptom**: DeviceMirror is open, yet AirPlay times out or rejects incoming connections.

- Go to **System Settings > Network > Firewall > Options…** and make sure **DeviceMirror** is set to **Allow incoming connections**, with **Block all incoming connections** turned off.
- On macOS Sequoia and later, also check **System Settings > Privacy & Security > Local Network**—if the toggle got denied on first launch, local discovery silently fails.

## 3. mDNS / Bonjour Multicast Filtering

**Symptom**: You can ping your Mac's local IP, yet AirPlay discovery stays blank.

AirPlay discovery uses **mDNS / Bonjour** on UDP port `5353`. Some ISP routers drop or throttle multicast packets aggressively. Check your router's **Multicast / IGMP Snooping** setting and reboot the access point if discovery suddenly stopped working. (Also try pausing any active VPN briefly to rule out subnet hijacking.)

## 4. Black Screen with Working Audio (DRM)

**Symptom**: The home screen mirrors normally, then opening a streaming video app turns the window black while sound keeps playing.

That's **FairPlay DRM**. During full Screen Mirroring, iOS blanks protected video frames so apps can't be captured trivially.

Try using the app's own **Cast / AirPlay** button inside the video player instead of full-screen mirroring. Note that some subscription streaming apps still block third-party AirPlay receivers entirely depending on their licensing rules—that's enforced by iOS/the app, not a bug in your Mac.

## 5. Use USB as Your Fallback

In conference halls, trade shows, or crowded apartment buildings where 5 GHz airtime is saturated, chasing Wi-Fi stutters rarely pays off. Plug in a reliable Apple or MFi-certified cable, tap **Trust This Computer**, and let DeviceMirror run over the USB bus instead. It skips RF interference completely and keeps the phone charged during long sessions.
