---
layout: ../../../layouts/BlogPostLayout.astro
title: "iPhone-Bildschirm sauber in Zoom und Teams teilen"
date: "2026-10-28"
description: "Keine Audio-Rückkopplung, keine privaten Benachrichtigungen im Call: So spiegeln Sie das iPhone in ein eigenes Mac-Fenster und teilen in Zoom, Teams oder Google Meet gezielt nur dieses Fenster."
tags: ["DeviceMirror", "Remote Work", "Zoom", "Microsoft Teams", "Bildschirmfreigabe", "App-Demo", "Bildschirmspiegelung"]
product: "DeviceMirror"
locale: "de"
---

Wer iOS-Apps in Remote-Meetings über Zoom, Microsoft Teams oder Google Meet vorführt, kommt oft auf die vermeintlich einfachste Idee: sich mit dem iPhone als zweiter Teilnehmer einwählen und dort den Bildschirm teilen. In der Praxis geht das regelmäßig schief.

- **Rückkopplung**: Zwei aktive Geräte im selben Raum bedeuten fast sicher Pfeifen oder Echo, sobald jemand vergisst, das Smartphone-Mikrofon stummzuschalten.
- **Ungewollte Benachrichtigungen**: Bei einer Vollbild-Freigabe landen private Nachrichten, Banking-Hinweise oder Kalendereinträge direkt auf der Leinwand der anderen.
- **Wenig Überblick**: Wer am Telefon präsentiert, verliert auf dem Mac schnell Chat, Wortmeldungen und eigene Notizen aus dem Blick.

Die sauberere Variante: Das iPhone läuft als isoliertes Fenster auf dem Mac, und die Konferenzsoftware teilt ausschließlich dieses eine Fenster.

## Aufbau des Demo-Setups

```text
[iPhone in der Hand] ──(USB / 5-GHz-WLAN)──> [macOS: DeviceMirror-Fenster]
                                                          │
                                                          ▼ ("Fenster teilen")
[Zoom / Teams / Meet] ──> überträgt nur dieses eine Fenster
                          (Schreibtisch, Notizen, Slack bleiben privat)
```

- Das iPhone selbst tritt dem Meeting gar nicht bei; Audio läuft ganz normal über Ihr Mac-Headset oder Mikrofon.
- Weil nur das DeviceMirror-Fenster geteilt wird, bleiben E-Mails, Terminal-Fenster, Slack und macOS-Mitteilungen außen vor.
- Daneben ist genug Platz für Notizen, Tickets oder Code.

## Einrichtung in Zoom, Teams und Google Meet

### 1. Fenster öffnen und vernünftig skalieren
Schließen Sie das iPhone per USB-C-Kabel an den Mac an (oder nutzen Sie dasselbe WLAN) und starten Sie DeviceMirror. Skalieren Sie das Fenster so, dass Schrift und Buttons auch auf kleineren Laptop-Displays der Gegenseite gut lesbar bleiben – meist reicht eine Größe nahe 1080p-Höhe.

### 2. Gezielt nur das Fenster freigeben
In Zoom, Teams oder Google Meet auf **Bildschirm freigeben** klicken, aber **nicht** „Gesamter Bildschirm“ wählen. Stattdessen auf **Fenster** wechseln und **DeviceMirror** auswählen. Wenn die App Ton abspielt (Videos, Soundeffekte), zusätzlich den Haken bei **Computerton freigeben** setzen.

### 3. Während der Demo
Sie bedienen das echte Gerät in der Hand, ohne den Blick ständig zwischen Telefon und Webcam zu verlieren. Wenn jemand im Call einen bestimmten Screen als Datei braucht, legt ein Klick auf das Kamera-Symbol in der Seitenleiste ein PNG auf dem Schreibtisch ab, das direkt in den Chat wandert.

## Bei schwachem Hotel- oder Messe-WLAN

In überlasteten Konferenznetzen reicht die Bandbreite oft gerade so für den Videocall. Kommt AirPlay über dasselbe WLAN dazu, ruckelt das Bild oder der Ton setzt aus. In solchen Fällen hilft ein simples USB-Kabel: Der Video-Stream läuft dann lokal über USB, und das WLAN bleibt komplett für das Meeting reserviert.

Vergessen Sie vor dem Call trotzdem nicht, auf dem iPhone „Nicht stören“ zu aktivieren – das schützt zwar nicht vor dem Teilen des falschen Fensters, aber vor peinlichen Bannern mitten *im* geteilten App-Fenster.
