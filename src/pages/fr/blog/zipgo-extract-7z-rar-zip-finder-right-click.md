---
layout: ../../../layouts/BlogPostLayout.astro
title: "Comment décompresser les archives 7Z, RAR et ZIP directement depuis le clic droit Finder sur Mac"
date: "2025-02-12"
description: "Décompresser plus de 30 formats (7Z, RAR, ZIP, TAR, ISO) directement depuis le menu contextuel du Finder sur macOS, sans fenêtre flottante encombrante, avec ZipGo."
tags: ["ZipGo", "macOS", "Archiveur", "Décompresser 7Z RAR", "Productivité", "Clic droit Finder"]
product: "ZipGo"
locale: "fr"
---

Réceptionner des dépôts compressés, des livrables graphiques ou des pièces jointes fait partie du quotidien. Sur macOS, l'expérience par défaut reste pourtant limitée :

- **L'Utilitaire d'archive** gère le `.zip` (et quelques formats Unix courants), mais échoue sur `.7z` et `.rar`.
- **Beaucoup d'utilitaires tiers** ouvrent à chaque double-clic une fenêtre dédiée qui demande un dossier de destination, coupe l'élan et finit par encombrer l'écran.

Passer directement par le **menu contextuel du Finder** avec [ZipGo](https://apps.apple.com/app/id6799313183) évite ces aller-retours.

## Les formats que l'on croise réellement hors `.zip`

- **7Z (`.7z`)** : bon taux de compression grâce à LZMA, fréquent pour les logiciels, sauvegardes et jeux de données lourds.
- **RAR (`.rar`)** : encore très répandu dans l'univers Windows, le jeu vidéo et le partage de médias.
- **TAR / GZ / BZ2 / XZ** : standards des distributions Linux, sauvegardes serveur et paquets open source.
- **ISO / CAB / VHD / ARJ** : images disque et anciens conteneurs d'archivage.

## Ce que change l'intégration au clic droit

Quand on extrait un fichier, on est déjà positionné dans le bon dossier Finder. Lancer une app séparée n'apporte pas grand-chose.

### 1. Deux modes d'extraction clairs
Le clic droit sur une archive propose :
- **Extraire dans le dossier actuel** : pratique quand l'archive contient déjà un dossier racine unique, pour éviter un niveau d'imbrication inutile.
- **Extraire dans un sous-dossier dédié** : crée automatiquement un répertoire au nom de l'archive pour éviter les fichiers éparpillés sur le bureau ou dans Téléchargements.

### 2. Plus de 30 formats pris en charge
`7Z`, `ZIP`, `RAR`, `TAR`, `GZIP`, `BZIP2`, `XZ`, `ISO`, `CAB`, `ARJ`, `LZIP`, `VHD`, etc. De quoi gérer aussi bien une archive Linux qu'une sauvegarde Windows ancienne sans empiler plusieurs apps.

### 3. Développé en Swift pour Apple Silicon
ZipGo exploite le multithreading natif sur Apple Silicon (M1 à M4) pour extraire des archives de plusieurs gigaoctets sans traîner.

---

## Configuration initiale

1. Installez **ZipGo** sur votre Mac.
2. Lancez l'app et activez l'extension Finder dans *Réglages Système > Extensions*.
3. Faites un clic droit sur un fichier `.rar`, `.7z` ou `.zip` et choisissez la destination.

À noter : tant que l'extension Finder n'est pas activée manuellement dans *Réglages Système > Extensions*, le sous-menu n'apparaît pas au clic droit. C'est une restriction de sécurité standard de macOS pour toutes les extensions Finder Sync.
