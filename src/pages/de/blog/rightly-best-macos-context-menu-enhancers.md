---
layout: ../../../layouts/BlogPostLayout.astro
title: "Kontextmenü-Erweiterungen für macOS: Finder Sync Extension vs. Code-Injection"
date: "2025-02-18"
description: "Worin sich native Finder-Sync-Erweiterungen von älteren Code-Injection-Tools unterscheiden, welche Funktionen im Finder wirklich fehlen und worauf man bei Rechtsklick-Helfern auf macOS achten sollte."
tags: ["Rightly", "macOS", "Finder", "Rechtsklick macOS", "Kontextmenü", "Mac Apps"]
product: "Rightly"
locale: "de"
---

Das Rechtsklick-Menü im macOS Finder ist im Standard ziemlich karg. Keine Option für eine neue Text- oder Office-Datei, kein direkter Sprung ins Terminal im aktuellen Ordner, kein schnelles Entpacken von `.7z` oder `.rar`. Spätestens wenn man viel in verschachtelten Projektordnern arbeitet, sucht man sich irgendwann eine Erweiterung.

Dabei lohnt sich ein Blick unter die Haube – denn Kontextmenü-Tools für macOS verfolgen zwei sehr unterschiedliche Ansätze.

## Native Finder Sync Extension vs. Code-Injection

### Code-Injection (`.dylib` in den Finder laden)
Ältere Werkzeuge hängen sich über Hooks oder Bedienungshilfen direkt in den laufenden Finder-Prozess ein. Das erlaubt zwar theoretisch mehr Freiheiten bei der Menüplatzierung, hat aber einen hohen Preis: Häufig muss der Systemintegritätsschutz (SIP – System Integrity Protection) teilweise oder komplett abgeschaltet werden. Und bei fast jedem größeren macOS-Update (Sonoma, Sequoia usw.) brechen solche Injektionen gern mit Hängern, Finder-Neustarts oder verschwundenen Menüeinträgen.

### Offizielle Finder Sync Extension API (z. B. Rightly)
Apples **Finder Sync API** läuft isoliert in einer eigenen Sandbox als Systemerweiterung.
- **Stabilität**: Ein Fehler in der Erweiterung reißt den Finder nicht mit herunter.
- **Keine Eingriffe in SIP**: Keine dubiosen Hintergrundtreiber, keine reduzierte Systemsicherheit.
- **Mac-App-Store-fähig**: Läuft nativ auf Apple Silicon (M1–M4) und Intel-Macs und übersteht Systemupdates deutlich entspannter.

Der faire Nachteil der Finder Sync API sollte nicht verschwiegen werden: Apple schränkt ein, wo und wie Einträge im Kontextmenü erscheinen – und eine frisch installierte Erweiterung muss einmalig in den Systemeinstellungen aktiviert werden (und manchmal gezielt für Verzeichnisse oder den Desktop freigegeben werden). Dafür bekommt man ein deutlich ruhigeres System.

## Vier Funktionen, die im Alltag tatsächlich Zeit sparen

1. **Neue Dateien mit Vorlagen**: Nicht nur leere `.txt`-Dateien, sondern gültige `.docx`, `.xlsx`, `.pptx`, Pages/Numbers/Keynote, `.json`, `.xml`, `.plist` oder `.md` – und idealerweise eigene Vorlagen wie Briefköpfe oder Projekt-Boilerplates.
2. **Direktes Packen und Entpacken**: Über 30 Formate (ZIP, 7Z, RAR, TAR usw.) direkt aus dem Ordner heraus verarbeiten, ohne ein separates Entpacker-Fenster zu öffnen.
3. **Ordner- und App-Schnellzugriff**: Häufig genutzte Projektverzeichnisse im Kontextmenü ablegen, statt die Finder-Seitenleiste endlos zu verlängern.
4. **Kleine Entwickler-Helfer**: POSIX-Pfad kopieren, Terminal im aktuellen Ordner öffnen, Dateinamen kopieren oder versteckte Dateien / Dateiendungen umschalten.

## Was Rightly dabei anders macht

[Rightly](https://apps.apple.com/app/id6806805796) bündelt genau diese Funktionen in einer schlanken Mac-App auf Basis der Finder Sync API. Die Oberfläche folgt macOS-Konventionen samt Hell- und Dunkelmodus, braucht im Leerlauf kaum Speicher und telefoniert nicht nach Hause.

Kleiner Tipp nach der Installation: Wenn die neuen Menüeinträge in einem bestimmten Ordner nicht sofort auftauchen, liegt das unter macOS fast immer an einer anderen aktiven Finder-Erweiterung (etwa Dropbox, OneDrive oder iCloud-Tools) oder an einem deaktivierten Haken unter *Systemeinstellungen > Datenschutz & Sicherheit > Erweiterungen > Finder-Erweiterungen*.
