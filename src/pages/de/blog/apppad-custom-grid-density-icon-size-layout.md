---
layout: ../../../layouts/BlogPostLayout.astro
title: "Zeilen, Spalten und Icon-Größen im Mac-Launchpad anpassen"
date: "2025-03-04"
description: "Auf 4K- und Ultrawide-Monitoren wirkt das klassische 5×7-Launchpad-Raster unnötig klobig. Warum Terminal-Tweaks oft Ordner zerschießen und wie sich Rasterdichte und Icon-Größe mit AppPad sauber einstellen lassen."
tags: ["AppPad", "Launchpad Raster", "macOS Bildschirmplatz", "Icon Größe Mac", "Launchpad Zeilen Spalten", "Ultrawide Monitor", "macOS"]
product: "AppPad"
locale: "de"
---

Wer einen Mac an einem 27-Zoll-4K-Monitor, einem 5K Studio Display oder einem 34-Zoll-Ultrawide betreibt, merkt beim Öffnen des klassischen macOS-Launchpads sofort, dass die Proportionen nicht für große Schreibtischmonitore gedacht sind. Große Symbole, breite Abstände, ungenutzte Ränder – auf einem Display, das problemlos 70 Programme übersichtlich unterbringen könnte, zeigt Apple im Standard nur 35.

In den Systemeinstellungen fehlt jede Option für Zeilen, Spalten oder Symbolgröße.

## Warum das feste 5×7-Raster und Terminal-Hacks nerven

Im Standard-Launchpad ist das Layout auf **5 Zeilen × 7 Spalten (35 Symbole pro Seite)** festgelegt. Auf einem 13-Zoll-Book ist das brauchbar, auf größeren Bildschirmen verteilt man seine Programme unnötig über drei oder vier Seiten und muss ständig blättern.

Lange Zeit kursierten dafür die bekannten `defaults`-Befehle im Terminal:

```bash
defaults write com.apple.dock springboard-columns 10
defaults write com.apple.dock springboard-rows 8
killall Dock
```

Das hat zwei unangenehme Nebenwirkungen: Erstens lösen größere macOS-Updates oder ein Zurücksetzen des Dock-Layouts die Einstellung regelmäßig wieder auf. Zweitens kann ein geändertes Raster bestehende Ordner auflösen und alle Apps neu durcheinanderwürfeln – ärgerlich, wenn man seine Sortierung gerade erst gepflegt hat.

## Raster und Symbolgröße mit AppPad steuern

Mit [AppPad](https://fineusing.com/installer/AppPad-Installer.dmg) läuft die Anpassung direkt über Schieberegler in der eigenen Oberfläche, ohne das Dock neu zu starten oder in Systemdateien herumzuschreiben.

- **Zeilen und Spalten frei wählbar**: Von lockeren `4×6` bis zu kompakten `7×10` oder breiter. 60 bis 70 häufig genutzte Programme passen so auf eine einzige Seite, ohne dass man Ordner erst öffnen muss.
- **Unabhängige Icon-Größe**: Symbolgröße und Abstände lassen sich getrennt von der Rasterdichte skalieren. Auf Retina-Displays bleiben Schrift und Icons auch in kleineren Stufen sauber lesbar.
- **Fenstermodus für große Monitore**: Wer das Launchpad nicht bildschirmfüllend öffnen möchte, kann ein kompaktes schwebendes Fenster nutzen, ohne laufende Arbeit im Hintergrund komplett zu verdecken.

## Drei Ausgangskonfigurationen zum Ausprobieren

| Display | Sinnvolles Raster | Symbolgröße |
| :--- | :--- | :--- |
| 13–14 Zoll MacBook | 5×7 oder 6×8 | Mittel |
| 27 Zoll 4K / 5K Studio Display | 6×9 oder 7×10 | Kompakt bis Mittel |
| 34–49 Zoll Ultrawide | 6×12 oder Fenstermodus | Kompakt |

Ein kleiner Erfahrungswert: Übertreiben Sie die Dichte nicht auf den ersten Blick. Ein `7×10`-Raster sieht auf einem 27-Zoll-Display zunächst sehr voll aus, funktioniert im Alltag aber gut, sobald man nur noch die regelmäßig genutzten Apps vorne liegen hat und seltene Helfer in Ordner schiebt. Wer ohnehin lieber tippt als klickt, bleibt für Einzelfälle bei Spotlight – ein dichteres Raster lohnt sich vor allem dann, wenn man Programme visuell wiederfinden möchte.
