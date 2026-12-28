---
layout: ../../../layouts/BlogPostLayout.astro
title: "128 kbps vs. 320 kbps vs. Lossless: Audio-Bitraten im Hörtest"
date: "2026-10-29"
description: "Welche Bitrate reicht beim Konvertieren von Musik tatsächlich aus? Ein Vergleich von 128k, 192k, 320k und FLAC mit AirPods, Autoradio und Studiokopfhörern – mit konkreten Richtwerten für Speicherplatz und Klang."
tags: ["AConverter", "Audio Bitrate", "MP3 Bitrate", "Lossless", "FLAC", "Audio-Konverter", "macOS"]
product: "AConverter"
locale: "de"
---

Beim Konvertieren von Audiodateien landet man früher oder später bei derselben Frage: 128 kbps, 192 kbps, 256 kbps, 320 kbps oder direkt Lossless? Wer zu hoch ansetzt, bläht ein einzelnes Album schnell auf mehrere hundert Megabyte auf – auf einem USB-Stick fürs Auto oder dem iPhone macht sich das sofort bemerkbar. Wer zu niedrig kodiert, riskiert hörbare Artefakte bei Becken, Hallfahnen und dichten Passagen.

Um das nicht nur theoretisch zu diskutieren, haben wir eine Reihe von Referenztiteln – darunter Orchesteraufnahmen und sparsam instrumentierte Vokalstücke – mit AConverter in vier Stufen exportiert und blind in drei typischen Hörumgebungen gegengehört.

## Der Doppelblind-Vergleich in drei Szenarien

```text
[Referenz-Master: 24-Bit / 96 kHz Lossless]
         │
         ▼ (Export mit AConverter)
 ├─ Version A: 128 kbps MP3 (3,8 MB)
 ├─ Version B: 192 kbps MP3 (5,7 MB)
 ├─ Version C: 320 kbps MP3 (9,6 MB)
 └─ Version D: 16-Bit / 44,1 kHz FLAC (34,2 MB)
```

### Unterwegs mit iPhone und AirPods Pro 2
Bei 128 kbps fällt mit aktiviertem ANC vor allem die engere Räumlichkeit auf; schnelle Hi-Hats und Becken bekommen einen leichten metallischen Beigeschmack. Zwischen 192 kbps und 320 kbps lagen die Unterschiede bei Pop- und Rockproduktionen kaum noch über der Wahrnehmungsschwelle. Im Vergleich von 320 kbps MP3 zu FLAC lag die Trefferquote im Blindtest unter 50 % – was bei Bluetooth-AAC (gedeckelt bei rund 256 kbps) auch physikalisch wenig überrascht.

### Im Auto (Serienanlage mit 8 Lautsprechern)
Sprach- und Gesangsanteile bleiben bei 128 kbps verständlich, aber im Bassbereich fehlt spürbar Kontur. Mit 320 kbps stimmt die Durchzeichnung, und neben Roll- und Windgeräuschen gab es während der Fahrt keinen feststellbaren Unterschied mehr zu FLAC. Im stehenden Fahrzeug ohne Motor ließen sich vereinzelt längere Hallfahnen erahnen, mehr aber nicht.

### Am Schreibtisch (MacBook Pro + Sennheiser HD600)
Erst an kabelgebundenen, offenen Studiokopfhörern und einem ordentlichen Ausgang zeigten sich bei dichten Orchesterpassagen oberhalb von 16 kHz leichte Vorteile für Lossless – etwas sauberere Trennung und mehr Ruhe in den Höhen. Für die tägliche Wiedergabe blieb 320 kbps MP3 trotzdem schwer zuverlässig von der FLAC-Datei zu trennen.

## Welche Bitrate wofür sinnvoll ist

| Einsatzzweck | Format | Bitrate | Abtastrate | Typische Größe | Anmerkung |
| :--- | :---: | :---: | :---: | :---: | :--- |
| USB-Stick / SD-Karte fürs Auto | MP3 | 320 kbps | 44.100 Hz | ca. 8–10 MB | Läuft auf praktisch jedem Infotainment-System; auf 32 GB passen gut 3.500 Titel. |
| Podcasts und Sprachaufnahmen | MP3 / M4A | 128 kbps | 44.100 Hz | ca. 3–4 MB | Reicht für Sprache vollkommen aus und bleibt gut per Mail oder Messenger teilbar. |
| iPhone-Klingeltöne (.m4r) | M4R | 256 kbps | 44.100 Hz | ca. 800 KB | AAC bleibt über den kleinen Lautsprecher klar und darf nicht länger als 30 Sekunden sein. |
| Videoschnitt, Musikbett, SFX | WAV / FLAC | Lossless | 48.000 Hz | ca. 35–40 MB | Keine wiederholte verlustbehaftete Kompression in Final Cut Pro oder DaVinci Resolve. |
| Archiv auf dem NAS | FLAC / AIFF | Lossless | Original | ca. 30–60 MB | Bitgenaue Speicherung ohne erneute Kodierverluste bei späterem Umwandeln. |

## Praktische Einstellungen in AConverter

Wer keine Lust hat, sich jedes Mal die passenden FFmpeg-Flags zusammenzusuchen, kann die Zielparameter in AConverter direkt per Dropdown setzen:

- Beim Export nach MP3 oder M4A lässt sich die Bitrate für den gesamten Stapel festlegen.
- Für FLAC und WAV gibt es den Passthrough-Modus: Eine Quelldatei in 24-Bit / 96 kHz bleibt 24-Bit / 96 kHz, ohne dass ein unnötiges Resampling stattfindet.
- Bei einer 20 GB großen WAV-Sammlung spart die Umwandlung in 320 kbps MP3 rund 14 GB Speicherplatz, ohne dass man das auf mobilen Geräten heraushört.

Ehrlicher Vorbehalt zum Schluss: Transkodieren von 128 kbps hoch auf 320 kbps oder FLAC bringt verlorene Details natürlich nicht zurück – es vergrößert nur die Datei. Verlustfreie Archive daher immer separat behalten und komprimierte Kopien nur für konkrete Abspielgeräte erzeugen.
