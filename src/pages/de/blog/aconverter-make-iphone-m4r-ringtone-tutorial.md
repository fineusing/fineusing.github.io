---
layout: ../../../layouts/BlogPostLayout.astro
title: "Eigene iPhone-Klingeltöne (.m4r) am Mac erstellen und per Finder übertragen"
date: "2026-10-29"
description: "Statt in GarageBand auf dem kleinen iPhone-Display zu fummeln: So schneiden Sie Song-Ausschnitte am Mac mit Wellenform und Fade-In/Out zu und kopieren die fertige .m4r-Datei über den Finder aufs iPhone."
tags: ["AConverter", "iPhone Klingelton", "M4R Klingelton erstellen", "Audio zuschneiden", "Wellenform", "Finder Synchronisierung", "macOS"]
product: "AConverter"
locale: "de"
---

Einen eigenen Klingelton auf dem iPhone einzurichten ist immer noch unnötig umständlich. Die meisten Anleitungen laufen auf GarageBand hinaus: rund 1,8 GB installieren, die Audiodatei über die Dateien-App importieren, mit zwei Fingern auf dem kleinen Bildschirm ungefähr 30 Sekunden erwischen und hoffen, dass beim Export alles klappt.

Am Mac geht das deutlich ruhiger – vor allem, weil sich Schnittmarken in einer großen Wellenform sauber setzen lassen und der Finder die fertige `.m4r`-Datei direkt aufs iPhone übernimmt.

## Drei iOS-Vorgaben, die man kennen sollte

- **Echtes `.m4r`-Format**: `.m4r` ist ein umbenannter AAC-Container mit korrekter Kodierung. Eine `.mp3`-Datei im Finder einfach umzubenennen funktioniert nicht; iOS ignoriert sie.
- **Unter 30 Sekunden bleiben**: Längere Klingeltöne werden von iOS bei der Übertragung abgelehnt oder abgeschnitten. Mit 28 bis 29 Sekunden ist man auf der sicheren Seite.
- **Kurzes Ein- und Ausblenden**: Ein hart abgeschnittener Song-Anfang erschreckt in ruhigen Räumen sofort. Ein kurzes Fade-In (0,5–0,8 s) und Fade-Out (1–1,5 s) klingt deutlich angenehmer.

## Vorgehen am Mac mit AConverter

### 1. Ausgangsdatei öffnen
Ziehen Sie den gewünschten Song (MP3, FLAC, M4A, WAV) oder auch ein Video (MP4, MOV) in AConverter. Über das Schneiden-Symbol neben dem Eintrag öffnet sich der Wellenform-Editor.

### 2. Ausschnitt und Blenden festlegen
Suchen Sie per Wiedergabe den passenden Einsatzpunkt und setzen Sie Start- und Endmarken – entweder mit der Maus oder direkt per Zeitstempel (etwa `01:14.500` bis `01:43.500` für genau 29 Sekunden).

Empfohlene Standardwerte für Blenden:
- **Fade-In**: `0,8 Sekunden`, damit der Einstieg nicht abrupt knallt.
- **Fade-Out**: `1,5 Sekunden`, damit das Ende sauber ausläuft.

```text
Lautstärke
  ▲       ┌──────────────────────┐
  │      /                        \   <── 1,5 s Fade-Out
  │     /                          \
  │    / (0,8 s Fade-In)             \
  └───┴──────────────────────────────┴────► Zeit
     0 s                            29 s
```

### 3. Als M4R exportieren
Wählen Sie als Zielformat **M4R** und exportieren Sie die Datei (z. B. auf den Schreibtisch). Das dauert in der Regel unter einer Sekunde.

## Übertragung per Finder aufs iPhone

Zusatzsoftware oder Cloud-Dienste sind danach nicht nötig:

1. iPhone per USB-C- oder Lightning-Kabel mit dem Mac verbinden, entsperren und bei Bedarf „Diesem Computer vertrauen“ bestätigen.
2. Im Finder links unter **Orte** das iPhone auswählen.
3. Die `.m4r`-Datei direkt in den Hauptbereich des Finder-Fensters ziehen. Sie erscheint dort ohne weitere Rückmeldung in der Klingelton-Liste des Geräts.
4. Auf dem iPhone unter **Einstellungen > Töne & Haptik > Klingelton** den neuen Ton auswählen.

Falls der Klingelton trotz Drag-and-Drop nicht auftaucht, liegt es fast immer an einer Dauer knapp über 30 Sekunden oder einem fehlenden Sync-Abschluss. Im Zweifel den Clip auf 28 Sekunden kürzen, die Datei leicht umbenennen und noch einmal ins Finder-Fenster ziehen.
