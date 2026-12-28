---
layout: ../../../layouts/BlogPostLayout.astro
title: "7Z, RAR und ZIP direkt per Rechtsklick im macOS Finder entpacken"
date: "2025-02-12"
description: "Das macOS Archivierungsprogramm scheitert an 7Z und RAR, klassische Entpacker öffnen dauernd Zusatzfenster. Wie man über 30 Archivformate direkt über das Finder-Kontextmenü mit ZipGo entpackt."
tags: ["ZipGo", "macOS", "Archivierer", "7z entpacken", "RAR Mac", "Rechtsklick macOS", "Produktivität"]
product: "ZipGo"
locale: "de"
---

Im Arbeitsalltag landen ständig Archive auf dem Mac: Quellcode, Designpakete, Lieferanten-Unterlagen, Log-Dumps. Das eingebaute **Archivierungsprogramm** von macOS reicht dafür oft nicht weit: Bei `.7z` oder `.rar` meldet es schlicht, dass das Format nicht unterstützt wird. Und viele Drittanbieter-Entpacker öffnen bei jedem Doppelklick erst ein eigenes Fenster, fragen nach Zielpfaden oder entpacken den Inhalt ungeordnet auf den Schreibtisch.

## Formate, an denen das Bordmittel scheitert

Neben `.zip` begegnen einem unter macOS regelmäßig:
- **7Z (`.7z`)**: Gute LZMA-Kompression, häufig bei großen Builds und Backups.
- **RAR (`.rar` / RAR5)**: Weiterhin verbreitet bei Windows-Downloads und im Kundenaustausch.
- **TAR / GZ / BZ2 / XZ**: Standard in der Linux-, Docker- und Server-Welt.
- **ISO / CAB / VHD**: Datenträgerabbilder und Windows-Container.

## Entpacken direkt im Kontextmenü mit ZipGo

Mit [ZipGo](https://apps.apple.com/app/id6799313183) bleibt der Ablauf komplett im Finder, ohne Programmwechsel:

- **In aktuellen Ordner vs. in eigenen Unterordner**: Wer schon einmal eine „Archivbombe“ mit 80 losen Dateien auf den Schreibtisch entpackt hat, weiß die Option „In separaten Unterordner“ zu schätzen. Hat das Archiv selbst schon einen Top-Level-Ordner, spart man sich mit „In aktuellen Ordner“ eine unnötige Verschachtelung.
- **Breite Formatunterstützung**: Über 30 Formate darunter `7Z`, `ZIP`, `RAR` (inkl. RAR5), `TAR`, `GZIP`, `BZIP2`, `XZ`, `ISO`, `CAB`, `ARJ`, `LZIP` und `VHD`.
- **Natives Swift / Multithreading**: Auf Apple Silicon (M1–M4) laufen auch mehrstellige Gigabyte-Archive zügig durch, ohne das ganze System auszubremsen.

## Kurze Einrichtung

1. ZipGo installieren und einmal starten.
2. Unter *Systemeinstellungen > Datenschutz & Sicherheit > Erweiterungen* die Finder-Erweiterung aktivieren.
3. Im Finder per Rechtsklick auf eine `.rar`-, `.7z`- oder `.zip`-Datei das passende Ziel wählen.

Praxishinweis für geteilte `.rar`- oder `.7z`-Archive (`.part1.rar`, `.001`): Alle Teildateien müssen im selben Ordner liegen – erst dann auf den ersten Teil rechtsklicken und entpacken. Fehlt ein Part, bricht jedes Entpacktool zwangsläufig ab.
