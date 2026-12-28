---
layout: ../../../layouts/BlogPostLayout.astro
title: "USB-Sticks und externe Festplatten unter macOS als NTFS formatieren"
date: "2025-02-15"
description: "Im Festplattendienstprogramm fehlt NTFS? Warum Apple kein NTFS-Formatieren anbietet, welche Risiken ältere Kext-Treiber auf Apple Silicon haben und wie es ohne Windows mit NTFSSync klappt."
tags: ["NTFSSync", "macOS", "NTFS formatieren", "Externe Festplatte", "USB-Stick formatieren", "Festplattendienstprogramm"]
product: "NTFSSync"
locale: "de"
---

Sie möchten eine neue SSD oder einen USB-Stick am Mac für Windows vorbereiten, öffnen das **Festplattendienstprogramm**, klicken auf **Löschen** und suchen im Format-Menü nach NTFS. Dort stehen aber nur APFS, Mac OS Extended (HFS+), ExFAT und MS-DOS (FAT32). NTFS fehlt komplett.

## Warum das Festplattendienstprogramm kein NTFS anbietet

NTFS (New Technology File System) gehört Microsoft. Apple unterstützt in macOS zwar seit Jahren das *Lesen* von NTFS-Volumes, bietet aber weder native Schreibrechte noch eine Formatierfunktion im Festplattendienstprogramm an.

Auf ExFAT oder FAT32 auszuweichen passt nicht immer:
1. **FAT32 stoppt bei 4 GB pro Datei** – unbrauchbar für 4K-Video, `.iso`-Abbilder oder große Backups.
2. **ExFAT hat kein Journaling**: Ein Wackelkontakt oder ein Ruhezustand beim Kopieren reicht manchmal aus, damit Windows beim nächsten Anstecken „Datenträger muss formatiert werden“ meldet.
3. **Geräte-Vorgaben**: Manche Fernseher, ältere Autoradios, Messgeräte oder Windows-PE-Sticks akzeptieren schlicht kein ExFAT und erwarten NTFS.

## Nachteile früherer Workarounds

Lange Zeit gab es am Mac nur unbequeme Auswege:
- **Homebrew / `ntfsprogs` im Terminal**: Braucht Xcode Command Line Tools, manuelle Installation und bricht nach größeren macOS-Updates gern wieder.
- **Ältere kommerzielle Treiber mit Kernel-Erweiterung (`.kext`)**: Auf Apple-Silicon-Macs (M1 bis M4) verlangen echte Kernel-Treiber einen Start in den Wiederherstellungsmodus und das Herabsetzen der Sicherheitsrichtlinie auf „Reduzierte Sicherheit“. Für einen USB-Stick ist das ein unnötig tiefer Eingriff.
- **Windows-VM**: Eine 20 GB große virtuelle Maschine hochzufahren, nur um einmal auf „Formatieren“ zu klicken, lohnt den Aufwand kaum.

## NTFS direkt im Userspace mit NTFSSync formatieren

[NTFSSync](https://apps.apple.com/app/id6475194342) setzt auf eine **FUSE-T + NFS v4 Architektur im Benutzerbereich (Userspace)**. Das bedeutet: keine `.kext`-Kernel-Erweiterungen, kein Recovery-Modus und keine Änderungen an der System Integrity Protection (SIP).

Der Ablauf:
1. Speichermedium anschließen und NTFSSync öffnen.
2. Das gewünschte externe Volume in der Seitenleiste auswählen.
3. **Formatieren / Löschen** wählen, als Dateisystem **NTFS** setzen und einen eindeutigen Namen vergeben (z. B. `TRANSFER`).
4. Bestätigen. Nach wenigen Sekunden ist das Laufwerk neu eingerichtet und wird direkt mit Lese- und Schreibrechten im Finder gemountet.

## Zwei Dinge, die man vor dem Formatieren prüfen sollte

- **Backup nicht vergessen**: Formatieren löscht alle Daten auf dem gewählten Volume unwiderruflich. NTFSSync sperrt zwar das interne APFS-Startlaufwerk gegen versehentliches Auswählen, auf externen Platten sollten wichtige Dateien aber vorher gesichert sein.
- **Partitionsschema beachten**: Wenn der Stick an älteren Fernsehern, Autoradios oder BIOS-Tools laufen soll, funktioniert **MBR** oft zuverlässiger als **GUID (GPT)**. Für moderne externe SSDs unter Windows 10/11 und macOS ist GUID in Ordnung.
