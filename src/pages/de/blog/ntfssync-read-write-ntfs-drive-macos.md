---
layout: ../../../layouts/BlogPostLayout.astro
title: "NTFS-Festplatten unter macOS lesen und beschreiben"
date: "2025-02-11"
description: "Warum externe Windows-Festplatten am Mac nur lesbar sind, wieso alte Terminal-Hacks und Neuformatieren schlechte Alternativen sind und wie NTFSSync Schreibzugriff ohne Kernel-Erweiterungen einrichtet."
tags: ["NTFSSync", "macOS", "NTFS Mac", "Externe Festplatte", "Schreibschutz aufheben", "USB-Stick"]
product: "NTFSSync"
locale: "de"
---

Sie stecken eine externe Festplatte oder einen USB-Stick an den Mac, können Dateien öffnen und herunterkopieren – aber nichts darauf speichern. Ein Blick in die Datei-Informationen (`⌘I`) zeigt unten unter *Teilen & Zugriffsrechte* trocken: **„Sie dürfen nur lesen“**.

## Warum das Laufwerk schreibgeschützt ist

Die Platte ist mit **NTFS** formatiert, dem Standard-Dateisystem von Windows. macOS bringt zwar einen eingebauten NTFS-Treiber mit, der ist aber absichtlich auf Lesebetrieb beschränkt. Neue Ordner anlegen, Dateien ändern, Projekte direkt auf die Platte sichern oder alte Daten löschen funktioniert im Standard nicht.

## Warum gängige Notlösungen problematisch sind

In älteren Blogartikeln findet man noch drei häufige Tipps:

1. **Versteckte Apple-Schreibflags im Terminal aktivieren**: In aktuellen macOS-Versionen ist dieser experimentelle Schreibpfad entfernt bzw. unbrauchbar, weil er früher regelmäßig Dateisysteme beschädigt hat.
2. **Auf ExFAT umformatieren**: Dabei gehen sämtliche Daten verloren. Bei einer Kundenplatte oder einem halb vollen Archiv scheidet das ohnehin aus.
3. **Selbstgebaute FUSE-Stacks mit Kernel-Erweiterungen**: Auf modernen Macs verlangen sie das Abschalten oder Abschwächen von SIP (System Integrity Protection) im Wiederherstellungsmodus und machen nach Systemupdates oft Probleme.

## Schreibzugriff mit NTFSSync

[NTFSSync](https://apps.apple.com/app/id6475194342) bindet NTFS-Volumes ohne Änderungen an SIP über den Userspace mit vollen Lese- und Schreibrechten ein.

- **Automatisches Mounten**: Nach der einmaligen Einrichtung erkennt NTFSSync eingesteckte NTFS-Platten, USB-Sticks und SD-Karten automatisch und macht sie im Finder beschreibbar.
- **Pragmatische Übertragungsraten**: Optimiert für Apple Silicon (M1 bis M4) und Intel-Macs, sodass auch große Video- oder Image-Dateien flott durchlaufen.
- **Status und Auswurf in der Menüleiste**: Integrität prüfen, alle externen Laufwerke gesammelt auswerfen und bei Bedarf Volumes direkt am Mac reparieren oder neu formatieren.

## Ein kurzer Check, falls ein NTFS-Volume trotzdem schreibgeschützt bleibt

Selbst mit installiertem NTFS-Tool verweigert fast jede saubere Software das Schreiben, wenn das Dateisystem von Windows als **„dirty“** markiert wurde – meist durch ein unsauberes Auswerfen oder durch Windows Fast Startup (Schnellstart) beim Herunterfahren. In dem Fall nicht einfach gewaltsam überschreiben, sondern zuerst die Reparaturfunktion (oder `chkdsk` unter Windows) laufen lassen und auf dem Windows-PC den Schnellstart prüfen.
