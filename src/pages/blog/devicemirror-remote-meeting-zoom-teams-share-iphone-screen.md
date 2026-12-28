---
layout: ../../layouts/BlogPostLayout.astro
title: "Share an iPhone Screen in Zoom or Teams via Mac"
date: "2026-10-28"
description: "Avoid audio feedback loops and awkward desktop leaks during mobile app demos by mirroring your iPhone into a Mac window and sharing only that window."
tags: ["DeviceMirror", "Remote Work", "Zoom", "Microsoft Teams", "Screen Sharing", "App Demo", "Product Management"]
product: "DeviceMirror"
---

Demoing a mobile app on Zoom, Teams, or Google Meet goes sideways in two predictable ways: either you join the call on your phone too and trigger an ear-splitting audio feedback loop, or you share your whole Mac screen and accidentally flash Slack messages and browser tabs to the whole room.

The cleaner pattern is to keep your Mac as the only meeting participant, mirror the iPhone into its own window, and share *only* that window.

```text
[iPhone] ──(USB / 5 GHz Wi-Fi)──> [DeviceMirror Window]
                                           │
                                           ▼  (Share Window only)
                                 [Zoom / Teams / Meet]
```

## Setup Steps

1. **Mirror the phone to a window**: Connect your iPhone over USB-C (or the same Wi-Fi network) and open DeviceMirror. Resize the window so text stays readable for attendees on smaller laptops.
2. **Share the window, not Desktop 1**: In Zoom, Teams, or Meet, click **Share Screen**, switch to the **Window** tab, and pick **DeviceMirror**. Check **Share System Audio** / **Include Computer Sound** if the demo includes app sounds or video.
3. **Keep Focus mode on**: Sharing only the DeviceMirror window hides your *macOS* notifications and notes—it does **not** hide banners arriving on the iPhone itself. Turn on Do Not Disturb / Focus on the phone before the call starts.
4. **Grab follow-up stills easily**: If someone asks for a copy of a specific screen, use the window's screenshot button to drop a PNG straight onto your Desktop instead of breaking flow to AirDrop.

## On Hotel or Crowded Office Wi-Fi

Video calls already compete for Wi-Fi airtime. Running wireless AirPlay at the same time often drops frames or makes audio stutter. Plugging the iPhone into your Mac with a USB cable moves the mirroring feed onto the wire so your Wi-Fi card only handles the video call.

Zoom does include its own built-in iPhone AirPlay sharing option if you only need an occasional quick demo over home Wi-Fi. Mirroring to a standalone Mac window is mainly better when you need USB reliability, want to demo across Teams/Meet consistently, or want to keep your speaker notes beside the phone feed.
