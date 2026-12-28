---
layout: ../../../layouts/BlogPostLayout.astro
title: "Décompression par lots sur Mac : extraire des dizaines de ZIP dans des sous-dossiers organisés"
date: "2026-10-19"
description: "Évitez le bureau envahi de fichiers en vrac lors de l'extraction de multiples archives. Méthode propre pour extraire par lots dans des sous-dossiers dédiés sur macOS avec ZipGo."
tags: ["ZipGo", "macOS", "Traitement par lots", "Productivité", "Organisation Finder", "Décompresser ZIP"]
product: "ZipGo"
locale: "fr"
---

Si vous récupérez régulièrement des lots d'archives — photos de client, packs d'icônes, effets sonores, dossiers de factures ou rendus étudiants — vous connaissez le piège classique du double-clic multiple dans le Finder.

Lorsque l'**Utilitaire d'archive** de macOS traite 20 fichiers `.zip` qui ne contiennent pas déjà un dossier racine, il extrait le contenu brut directement dans le répertoire courant. Vingt archives de quinze fichiers déversent **300 fichiers en vrac** d'un coup, avec collisions de noms (`index.html`, `README.md`, `Cover.jpg`) et vingt minutes perdues à tout retrier.

## Pourquoi l'Utilitaire d'archive gère mal les lots

1. **Pas de sous-dossier forcé** : si l'archive a été créée à partir de fichiers sélectionnés à plat, macOS extrait tout à côté du `.zip`. Sur 30 archives, tout se mélange.
2. **Parallélisme non régulé** : double-cliquer sur 30 archives lance des dizaines d'extractions concurrentes sur le disque et le CPU, ce qui fige parfois brièvement le Finder.
3. **Aucun ménage optionnel** : les 30 archives source restent mêlées aux dossiers extraits.

## Le contournement au Terminal : la boucle shell

Dans un shell zsh/bash, une boucle simple fonctionne très bien pour du `.zip` pur :

```bash
# Extrait chaque archive .zip dans un dossier à son nom
for file in *.zip; do
    folder="${file%.zip}"
    mkdir -p "$folder"
    unzip -q "$file" -d "$folder"
done
```

Avec les guillemets, les espaces dans les noms de fichiers sont bien gérés. En revanche, cette boucle montre vite ses limites au quotidien :
- elle ne traite que le `.zip` (pas de `.rar` ni de `.7z` dans le même lot sans appeler d'autres binaires CLI) ;
- aucune barre de progression ni file d'attente unifiée ;
- les encodages d'archives créées sous Windows ou d'anciennes locales demandent des drapeaux supplémentaires.

## Extraction par lots dans des sous-dossiers avec ZipGo

[ZipGo](https://apps.apple.com/app/id6799313183) intègre directement le traitement par lots dans le menu contextuel du Finder.

1. Sélectionnez les archives à extraire (`.zip`, `.rar`, `.7z`, `.tar.gz` peuvent être mélangés).
2. Faites un **clic droit** et choisissez **Extraire chaque archive dans un sous-dossier séparé** (option aussi configurable comme action par défaut au double-clic).
3. ZipGo enfile les tâches en arrière-plan et crée un sous-dossier portant le nom de chaque archive.

```text
Avant (fichiers extraits à plat) :
📁 Téléchargements/
├── Photos_01.zip
├── Photos_02.zip
├── DSC_0001.JPG  <-- en vrac
├── DSC_0002.JPG  <-- en vrac
├── metadata.xml  <-- écrasé
└── DSC_0003.JPG  <-- en vrac

Après (un sous-dossier par archive avec ZipGo) :
📁 Téléchargements/
├── 📁 Photos_01/
│   ├── DSC_0001.JPG
│   └── metadata.xml
└── 📁 Photos_02/
    ├── DSC_0002.JPG
    ├── DSC_0003.JPG
    └── metadata.xml
```

La file d'attente s'appuie sur **Grand Central Dispatch (GCD)** pour répartir le travail entre cœurs haute performance et cœurs haute efficacité, sans bloquer l'interface.

---

## Comparatif rapide

| Fonctionnalité | Utilitaire d'archive macOS | Boucle shell Terminal | ZipGo |
| :--- | :--- | :--- | :--- |
| **Sous-dossier isolé par archive** | ❌ Extrait à plat si pas de racine | ⚠️ Script manuel | ✅ Option directe au clic droit |
| **Mélange de formats (.zip, .rar, .7z)** | ❌ ZIP uniquement | ❌ Plusieurs outils CLI requis | ✅ Plus de 30 formats |
| **File d'attente et progression** | Risque de saturation I/O | Aucune barre de progression | File d'attente avec barre d'état |
| **Dates et métadonnées** | Variable | Dépend de l'outil utilisé | Conservation des métadonnées APFS |

Règle simple pour garder un dossier Téléchargements lisible : laissez « extraire dans un sous-dossier » comme comportement par défaut pour les lots, et réservez l'extraction directe au dossier courant aux archives dont vous savez déjà qu'elles contiennent un unique répertoire racine propre.
