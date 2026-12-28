---
layout: ../../../layouts/BlogPostLayout.astro
title: "Zeichensatzfehler und kaputte Umlaute in Windows-ZIPs auf dem Mac beheben"
date: "2026-10-19"
description: "Unlesbarer Zeichensalat wie „PrÃ¼fbericht“ oder zerstörte asiatische Dateinamen beim Entpacken von Windows-Archiven? Warum UTF-8 und alte Codepages kollidieren und wie man das am Mac sauber löst."
tags: ["ZipGo", "macOS", "Zeichenkodierung", "Zeichensatzfehler", "Umlaute Mac", "Fehlerbehebung"]
product: "ZipGo"
locale: "de"
---

Wer Dateien mit Partnern oder Kunden auf Windows austauscht – egal ob im deutschsprachigen Raum oder in China, Japan und Taiwan –, kennt das Bild nach dem Doppelklick im Finder:

```text
Î´ÃûÎÄµµ.docx
2026Äê¶È²ÆÎñ±¨±í.xlsx
PrÃ¼fbericht_MaÃŸnahmen_v2.pdf
```

Das Archiv wurde ohne Fehlermeldung entpackt, die Dateien selbst sind völlig in Ordnung – nur die Dateinamen sind unbrauchbar. Spätestens wenn ein Build-Skript oder ein Import auf den Pfad zugreifen will, knallt es.

## Warum das passiert: UTF-8 trifft auf alte Windows-Codepages

1. **macOS und Linux nutzen konsequent UTF-8** – APFS und HFS+ speichern Dateinamen ausschließlich in Unicode.
2. **Ältere oder lokal konfigurierte Windows-Packprogramme schreiben lokale Codepages**: Fehlt das UTF-8-Flag im ZIP-Header, landen die Bytes in der jeweiligen ANSI/OEM-Codepage des Quellrechners:
   - **Westeuropa & Deutschland**: `Windows-1252` / `CP850` (Umlaute ä, ö, ü, ß)
   - **China**: `CP936` / `GBK` / `GB18030`
   - **Japan**: `CP932` / `Shift-JIS`
   - **Taiwan & Hongkong**: `CP950` / `Big5`
   - **Südkorea**: `CP949` / `EUC-KR`

Das vorinstallierte macOS-Archivierungsprogramm interpretiert diese Bytes dann als UTF-8 (oder wirft bei verschlüsselten ZIPs mit Sonderzeichen gleich **Fehler 79**). Heraus kommt Zeichensalat.

## Warum der oft zitierte `unzip -O`-Tipp am Mac scheitert

Im Netz liest man häufig:

```bash
unzip -O CP936 projekt_dateien.zip -d ./zielordner
unzip -O Windows-1252 archiv.zip -d ./zielordner
```

Das klappt auf vielen Linux-Systemen, auf macOS aber erst einmal nicht: Das mitgelieferte BSD-`unzip` kennt den Schalter `-O` nicht und bricht mit `unzip: invalid option -- O` ab. Man müsste also erst über Homebrew Alternativen wie `unar` nachinstallieren – und dann trotzdem noch raten, ob das Archiv aus Shenzhen (`CP936`), Tokio (`Shift-JIS`), Taipeh (`Big5`) oder Berlin (`Windows-1252`) stammt. Bei passwortgeschützten AES-Archiven oder Split-Dateien wird es auf der Kommandozeile noch unhandlicher.

## Automatische Codepage-Erkennung mit ZipGo

[ZipGo](https://apps.apple.com/app/id6799313183) prüft beim Entpacken per Rechtsklick die Byte-Muster im **Central Directory** des Archivs. Wenn das UTF-8-Flag fehlt oder ungültige UTF-8-Sequenzen auftauchen, erkennt es die wahrscheinliche Codepage (`GB18030`, `Shift-JIS`, `Big5`, `Windows-1252` usw.) und wandelt die Dateinamen beim Entpacken direkt nach UTF-8 um.

```text
macOS Archivierungsprogramm:  PrÃ¼fbericht_MaÃŸnahmen.pdf
ZipGo:                        Prüfbericht_Maßnahmen.pdf

macOS Archivierungsprogramm:  Î´ÃûÎÄµµ.docx
ZipGo:                        2026年度业务合同草案.docx
```

Praktisch vor dem Entpacken: Über **Archivvorschau** lässt sich kontrollieren, ob alle Umlaute und Schriftzeichen stimmen, bevor überhaupt etwas auf die SSD geschrieben wird.

## Vergleich

| Szenario | macOS Archivierungsprogramm | Terminal (`unzip`) | ZipGo |
| :--- | :--- | :--- | :--- |
| Deutsche Umlaute (`CP1252`) | Oft falsch (`Ã¼`, `Ã¤`) | BSD-`unzip` ohne `-O` | Automatische Erkennung |
| Chinesisch / Japanisch (`GBK` / `Shift-JIS`) | Unlesbar | Codepage muss erraten werden | Automatische Erkennung |
| Verschlüsseltes ZIP mit Umlauten | Bricht teils mit Fehler 79 ab | Unhandliche CLI-Syntax | Passwort-Abfrage & korrekte Namen |

Ein kurzer Vorbehalt bei der automatischen Erkennung: Bei sehr kurzen Dateinamen mit nur ein oder zwei Sonderzeichen kann selbst die beste Heuristik einmal zwischen ähnlichen Codepages (`CP1252` vs. `CP850` oder `GBK` vs. `Big5`) danebenliegen. Wenn das passiert, hilft ein kurzer Blick in die Archivvorschau – und auf Absenderseite lohnt sich langfristig der Wechsel auf ein modernes Packprogramm, das standardmäßig mit UTF-8-Header speichert (z. B. aktuelles 7-Zip).
