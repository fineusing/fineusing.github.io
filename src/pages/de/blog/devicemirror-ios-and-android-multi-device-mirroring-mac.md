---
layout: ../../../layouts/BlogPostLayout.astro
title: "iPhone und Android gleichzeitig auf einem Mac-Bildschirm spiegeln"
date: "2026-11-30"
description: "Privat ein iPhone, beruflich oder fürs QA ein Android-Gerät? So lassen sich beide Plattformen gleichzeitig in eigenen macOS-Fenstern nebeneinander spiegeln."
tags: ["DeviceMirror", "Multi-Device-Spiegelung", "iPhone und Android", "Cross-Platform-Testing", "macOS"]
product: "DeviceMirror"
locale: "de"
---

Wer mobil entwickelt, QA macht oder neben dem privaten iPhone ein Android-Dienstgerät nutzt, kennt das Setup: zwei Handys auf Ständern neben der Tastatur, dauernd beide entsperren, hin und her blicken, unterschiedliche Helligkeiten und Seitenverhältnisse vergleichen.

Mit der Multi-Device-Spiegelung von DeviceMirror laufen iOS und Android gleichzeitig in eigenen Fenstern auf dem Mac nebeneinander.

## So sieht der Dual-OS-Schreibtisch aus

```text
+-----------------------------------------------------------------------+
|  macOS-Schreibtisch (DeviceMirror)                                    |
|                                                                       |
|   +-----------------------+       +-----------------------+           |
|   | ● ● ●   iPhone        | [Bar] | ● ● ●   Galaxy / Pixel| [Bar]     |
|   |                       |       |                       |           |
|   |  iOS-App-Layout /     |       |  Android-Material-    |           |
|   |  WeChat / Bank-TANs   |       |  Layout / Work-Chat   |           |
|   |                       |       |                       |           |
|   +-----------------------+       +-----------------------+           |
+-----------------------------------------------------------------------+
```

Statt QuickTime für das iPhone und ein separates Terminal-Tool für Android offen zu halten, liegen beide Streams im selben Mac-Arbeitsbereich:
- **iPhone / iPad** verbindet sich per AirPlay oder USB, ohne dass eine zusätzliche App auf dem Gerät nötig ist.
- **Android** läuft über USB-Debugging oder kabelloses Debugging und erscheint direkt daneben.
- Jedes Fenster hat eine eigene Seitenleiste für Always-on-Top, Screenshots, Stummschaltung und getrennte Aufnahmen.

## Drei Fälle, in denen das im Alltag wirklich hilft

### Cross-Platform-UI- und Lokalisierungs-QA
Ob ein Dark-Mode-Kontrast, lange deutsche Beschriftungen, Umlaute oder CJK-Texte auf iOS und Android gleich sauber umbrechen, sieht man nebeneinander auf einem großen Display sofort. Ein Klick auf das Kamera-Symbol speichert passende PNG-Vergleiche direkt ab, ohne erst zwei Geräte zu fotografieren oder Screenshots per AirDrop einzusammeln.

### Beide Plattformen im selben Meeting zeigen
Statt in Zoom oder Teams zwischen Geräten umzuschalten, teilst du einfach einen Bildschirmbereich mit beiden DeviceMirror-Fenstern. Alle Teilnehmenden sehen iOS und Android gleichzeitig.

### Zwei-Handy-Alltag am Schreibtisch
Private Nachrichten oder Banking-TANs auf dem iPhone, Arbeits-Chats und 2FA-Codes auf dem Android-Gerät: Wenn beide Geräte im Dock stecken und auf dem Monitor stehen, musst du nicht ständig zwischen Telefon und Tastatur wechseln.

Ein ehrlicher Hinweis zur Bandbreite: Bei zwei parallelen Streams über WLAN wird es in vollen Büronetzen manchmal unruhig. Für flüssige Aufnahmen oder Demos am besten mindestens eines der Geräte per USB-Kabel anhängen – das entlastet das WLAN spürbar und hält auch den Akku voll.
