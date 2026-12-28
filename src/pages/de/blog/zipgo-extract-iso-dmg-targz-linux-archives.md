---
layout: ../../../layouts/BlogPostLayout.astro
title: "ISO, DMG, TAR.GZ und Linux-Archive auf dem Mac direkt entpacken"
date: "2026-10-19"
description: "ISO- und DMG-Abbilder ohne Mounten öffnen, .tar.gz/.tar.xz in einem Schritt entpacken und .deb- oder .rpm-Pakete inspizieren – ein pragmatischer Vergleich zwischen Bordmitteln, Terminal und ZipGo."
tags: ["ZipGo", "macOS", "Entwickler-Tools", "SysAdmin", "Linux auf Mac", "Finder"]
product: "ZipGo"
locale: "de"
---

Wer auf dem Mac entwickelt, Server betreut oder oft mit Linux-Artefakten hantiert, kommt mit dem eingebauten Archivierungsprogramm schnell an Grenzen:
- Ein Ubuntu- oder Windows-`.iso` will man nur kurz inspizieren, ohne es als Laufwerk einzuhängen.
- Downloads kommen als `.tar.gz`, `.tar.bz2` oder `.tar.xz`.
- Aus einem Debian- (`.deb`) oder RPM-Paket (`.rpm`) braucht man eine einzelne Konfigurationsdatei oder ein Binary.
- Ein `.dmg` soll entpackt werden, ohne später beim Auswerfen bei „Medium wird verwendet“ zu landen.

## Warum Mounten oft unnötig stört

Bei einem Doppelklick auf `.iso` oder `.dmg` ruft macOS `hdiutil` auf und hängt das Abbild unter `/Volumes/` ein:
- Schreibtisch und Seitenleiste füllen sich mit temporären Volumes.
- Hängt noch ein Spotlight-Prozess oder ein Terminal-Tab im Volume fest, hilft nur `hdiutil detach -force`.
- Gemountete Images sind schreibgeschützt; direktes Umsortieren klappt nicht.
- Bei Linux-Dateisystemen wie `ext4` in einem ISO gibt macOS schlicht auf.

## Die Terminal-Seite: `tar`, `ar` und `cpio`

Im Terminal ist `tar` der Klassiker:

```bash
tar -xzvf archiv.tar.gz
tar -xJvf archiv.tar.xz
tar -xjvf archiv.tar.bz2
```

(Wobei moderne BSD-/GNU-`tar`-Versionen die Kompression beim Entpacken meist sogar selbst erkennen und `tar -xf archiv.tar.xz` oft reicht.) Für `.iso`, `.deb`, `.rpm` oder `.cab` muss man trotzdem zu weiteren Werkzeugen wie `ar`, `cpio` oder Zusatzpaketen greifen. Und wenn Linux-Archive absolute oder kaputte Symlinks mitbringen, lohnt sich ohnehin vorher ein Blick ins Inhaltsverzeichnis.

## Direkte Extraktion per Rechtsklick mit ZipGo

[ZipGo](https://apps.apple.com/app/id6799313183) behandelt Disk-Images, Pakete und Tarballs wie normale Archive direkt im Finder:

- **Datenträger-Abbilder**: `.iso`, `.img`, `.dmg` (direkt in einen Ordner, ohne Mounten).
- **Tarballs**: `.tar`, `.tar.gz`, `.tgz`, `.tar.bz2`, `.tbz2`, `.tar.xz`, `.txz`, `.tar.lzma`.
- **Linux-Pakete**: `.deb`, `.rpm`.
- **Windows-Container**: `.cab`, `.wim`, `.vhd`, `.chm`.
- **Weitere Archive**: `.rar` (inkl. RAR5), `.7z`, `.arj`, `.lzh`, `.z`.

Über **Archivvorschau** im Kontextmenü lässt sich ein großes ISO oder Tarball erst einmal durchsuchen, um genau das eine Skript oder die eine Konfigurationsdatei herauszuziehen, statt mehrere Gigabyte auf die SSD zu schreiben.

## Vergleich im Überblick

| Format | macOS-Bordmittel | Terminal (`tar` / `hdiutil`) | ZipGo |
| :--- | :--- | :--- | :--- |
| `.iso`-Abbilder | Mountet als Volume | `hdiutil attach` | Direktes Entpacken in Ordner |
| `.tar.xz` | Oft zweistufig (erst xz, dann tar) | `tar -xJvf` | Ein Klick im Kontextmenü |
| `.deb` / `.rpm` | Nicht unterstützt | Braucht `ar` & `cpio` | Direkte Extraktion |
| `.dmg` | Mountet als Volume | `hdiutil attach` | Entpacken ohne Einhängen |
| Inhaltsvorschau | Keine | Textliste (`tar -tf`) | Grafischer Dateibaum |

Ein wichtiger Hinweis bei Linux-Builds und `.tar`-Archiven aus fremden Quellen: Wenn Sie das Archiv nicht selbst erstellt haben, werfen Sie vor dem Entpacken kurz einen Blick in die Archivvorschau – so fallen ungewöhnliche Pfade, riesige unkomprimierte Dateien oder unerwartete Symlinks auf, bevor sie auf der Platte landen.
