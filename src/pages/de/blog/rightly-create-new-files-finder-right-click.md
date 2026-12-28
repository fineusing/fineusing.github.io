---
layout: ../../../layouts/BlogPostLayout.astro
title: "Neue Dateien direkt per Rechtsklick im macOS Finder erstellen"
date: "2025-02-10"
description: "Im Finder fehlt „Neue Datei erstellen“? Warum macOS das anders denkt, wo Workarounds wie touch oder Automator an Grenzen stoßen und wie Rightly Word, Excel, TXT, JSON und eigene Vorlagen ins Kontextmenü bringt."
tags: ["Rightly", "macOS", "Finder", "Rechtsklick macOS", "Produktivität", "Dateiverwaltung"]
product: "Rightly"
locale: "de"
---

Wer von Windows auf macOS wechselt, sucht im Finder-Kontextmenü ziemlich schnell vergeblich nach „Neue Datei“. Ob kurze `.txt`-Notiz, neues Word-Dokument (`.docx`), Excel-Tabelle (`.xlsx`) oder eine `.json`-Datei für ein Projekt – im Standard muss man erst die jeweilige App öffnen, dort eine Datei anlegen und sie über den Speichern-Dialog wieder in den passenden Ordner navigieren.

## Warum macOS das nicht mitbringt

Apple denkt traditionell App- und Dokument-zentriert: Erst Programm starten, dann Dokument erstellen, speichern irgendwo in iCloud Drive oder in „Zuletzt benutzt“. In der Praxis – in Repositories, Kundenordnern oder beim Sortieren von Unterlagen – arbeitet man aber oft ordnerzentriert: Man steht schon genau im richtigen Verzeichnis und will dort sofort eine Datei anlegen.

## Gängige Workarounds und ihre Grenzen

1. **`touch dateiname.txt` im Terminal**: Für reinen Text oder Code völlig okay. Für `.docx`, `.xlsx` oder `.key` unbrauchbar, weil eine leere 0-Byte-Datei von Office oder iWork als beschädigt abgewiesen wird.
2. **Automator / Kurzbefehle-Schnellaktionen**: Funktionieren für einfache Fälle, sind aber oft träge und umständlich, sobald man mehrere Formate oder eigene Vorlagen pflegen will.
3. **Ältere Tools mit Systemeingriff**: Manche alten Rechtsklick-Helfer verlangen das Abschalten von SIP oder patchen den Finder direkt – für ein einfaches Datei-Menü ein schlechtes Risiko-Nutzen-Verhältnis.

## Saubere Lösung über die Finder Sync API: Rightly

[Rightly](https://apps.apple.com/app/id6806805796) nutzt Apples offizielle **Finder Sync Extension API** und fügt dem Kontextmenü im Finder ein Untermenü **Neue Datei** hinzu – ohne SIP anzufassen.

### Mitgelieferte Formate
- **Office**: Word (`.docx`), Excel (`.xlsx`), PowerPoint (`.pptx`)
- **Apple iWork**: Pages (`.pages`), Numbers (`.numbers`), Keynote (`.key`)
- **Text & Code**: `.txt`, `.rtf`, `.md`, `.json`, `.xml`, `.plist`

Die Dateien sind echte, gültige Container im jeweiligen Format – kein 0-Byte-Dummy.

### Eigene Dateivorlagen
Für wiederkehrende Aufgaben lassen sich eigene Musterdateien in den Einstellungen von Rightly ablegen, etwa Briefbögen, Vertragsgerüste, `README.md`-Templates, `.gitignore`-Dateien oder vorbereitete Kalkulationstabellen. Sie erscheinen danach direkt im selben Untermenü.

## Einrichtung in drei kurzen Schritten

1. Rightly installieren und einmal öffnen.
2. Unter *Systemeinstellungen > Datenschutz & Sicherheit > Erweiterungen > Finder-Erweiterungen* den Haken bei Rightly setzen.
3. In einem Finder-Fenster auf eine freie Fläche rechtsklicken und **Neue Datei** wählen.

Ein kleines Detail aus dem Alltag: In der Listenansicht eines sehr vollen Ordners erwischt man mit dem Rechtsklick leicht eine bestehende Datei statt der freien Fläche. Kurz unten in der Leiste neben die Liste klicken – oder auf die Spaltenansicht wechseln –, dann zeigt macOS das Ordner-Kontextmenü zuverlässig an.
