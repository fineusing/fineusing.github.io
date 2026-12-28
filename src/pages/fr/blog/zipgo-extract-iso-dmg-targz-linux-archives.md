---
layout: ../../../layouts/BlogPostLayout.astro
title: "Au-delà de l'Utilitaire d'archive : extraire des fichiers ISO, DMG, TAR.GZ et paquets Linux sur macOS"
date: "2026-10-19"
description: "Explorer une image ISO sans la monter, extraire un .tar.gz ou .tar.xz, ou inspecter un paquet Debian/RPM directement dans le Finder sur macOS avec ZipGo."
tags: ["ZipGo", "macOS", "Outils développeur", "SysAdmin", "Linux sur Mac", "Extraction ISO DMG"]
product: "ZipGo"
locale: "fr"
---

En développement, en administration système ou en DevOps sur Mac, on manipule souvent des archives qui n'ont rien à voir avec le `.zip` classique :

- inspecter une **image ISO Ubuntu ou Windows** sans encombrer le bureau avec DiskImageMounter ;
- extraire un tarball **`.tar.gz`**, **`.tar.bz2`** ou **`.tar.xz`** ;
- ouvrir un paquet **`.deb`** ou **`.rpm`** pour vérifier un binaire ou un script de post-installation ;
- récupérer un fichier précis dans un **`.dmg`** sans monter un volume virtuel ni se battre avec les messages « Ressource occupée » au démontage.

L'**Utilitaire d'archive** de macOS montre vite ses limites sur ces formats : montage système non voulu pour les images disque, double étape d'extraction pour certains tarballs, ou erreur nette sur `.cab` et `.deb`.

## Pourquoi monter une image disque devient pénible

Un double-clic sur un `.iso` ou un `.dmg` déclenche `hdiutil` et monte un volume dans `/Volumes/` :

```text
/Volumes/Ubuntu 24.04 LTS amd64
```

Pour un simple besoin de lecture ou d'extraction de deux fichiers, cela entraîne plusieurs frictions :
1. **Volumes empilés** sur le bureau et dans la barre latérale du Finder.
2. **Démontage bloqué** si Spotlight ou un onglet de Terminal pointe encore dans `/Volumes/...`, ce qui oblige à passer par `hdiutil detach -force`.
3. **Lecture seule** : impossible d'éditer ou de réorganiser sans copier ailleurs d'abord.
4. **Systèmes de fichiers non reconnus** : une ISO formatée en ext4 ou UDF non prise en charge peut déclencher *« Le disque que vous avez inséré n'est pas lisible par cet ordinateur. »*

## L'option Terminal : `tar`, `ar`, `cpio`

En ligne de commande, `tar` reste très efficace une fois qu'on a les bons drapeaux en tête :

```bash
# Archive tar compressée en gzip
tar -xzvf archive.tar.gz

# Archive tar compressée en xz
tar -xJvf archive.tar.xz

# Archive tar compressée en bzip2
tar -xjvf archive.tar.bz2
```

En revanche, `tar` ne gère ni les `.iso`, ni les `.cab`, ni les `.rpm`/`.deb` seul : il faut chaîner `ar`, `cpio` ou installer `7z` via Homebrew.

## Extraire directement au clic droit avec ZipGo

[ZipGo](https://apps.apple.com/app/id6799313183) traite ces conteneurs comme des archives classiques depuis le menu contextuel du Finder.

### Formats pris en charge
- **Images disque** : `.iso`, `.img`, `.dmg` (extraction directe, sans montage dans `/Volumes/`).
- **Tarballs Unix & Linux** : `.tar`, `.tar.gz`, `.tgz`, `.tar.bz2`, `.tbz2`, `.tar.xz`, `.txz`, `.tar.lzma`.
- **Paquets Linux** : `.deb` (Debian, Ubuntu), `.rpm` (Red Hat, Fedora, CentOS).
- **Conteneurs Windows** : `.cab`, `.wim`, `.vhd`, `.chm`.
- **Archives compressées** : `.rar` (RAR4 et RAR5), `.7z`, `.arj`, `.lzh`, `.z`.

### Utilisation
1. Faites un clic droit sur le fichier (`ubuntu-server.iso`, `outils.tar.xz`, etc.).
2. Choisissez **Extraire avec ZipGo** ou **Extraire dans un sous-dossier**.
3. Pour n'en récupérer qu'un sous-ensemble, choisissez **Aperçu d'archive** afin d'inspecter l'arborescence avant d'extraire.

---

## Comparatif

| Fonctionnalité | Utilitaire d'archive macOS | CLI (`tar`, `hdiutil`) | ZipGo |
| :--- | :--- | :--- | :--- |
| **Extraction d'ISO sans montage** | ❌ Monte un volume | ⚠️ Via `7z` / Homebrew | ✅ Extraction directe au clic droit |
| **Extraction `.tar.xz`** | ❌ Inconstant | ✅ `tar -xJvf` | ✅ Directe au clic droit |
| **Inspection `.deb` / `.rpm`** | ❌ Non pris en charge | ⚠️ `ar` + `cpio` | ✅ Aperçu et extraction |
| **Volumes résiduels `/Volumes/`** | ❌ Oui | Risque de verrous `hdiutil` | ✅ Aucun volume monté |

Réserve utile côté dev/sysadmin : pour créer un support bootable, vérifier une signature d'installeur macOS dans un `.dmg` ou préserver strictement certains attributs POSIX/liens de système de fichiers, monter l'image ou passer par `dd`/`hdiutil` reste la bonne approche. L'extraction directe convient surtout pour inspecter un contenu et récupérer des binaires sans laisser traîner de disques virtuels.
