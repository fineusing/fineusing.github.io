---
layout: ../../../layouts/BlogPostLayout.astro
title: "Comment créer un nouveau fichier depuis le clic droit dans le Finder sur macOS"
date: "2025-02-10"
description: "L'option « Nouveau document » vous manque sur Mac ? Ajouter un menu natif de création de fichiers au clic droit du Finder (TXT, Word, Excel, JSON, modèles) via l'extension Finder Sync."
tags: ["Rightly", "macOS", "Finder", "Productivité", "Créer un fichier", "Clic droit macOS"]
product: "Rightly"
locale: "fr"
---

Passer de Windows à macOS surprend presque tout le monde sur un détail basique : **le menu contextuel du Finder ne propose pas d'entrée « Nouveau document »**.

Pour créer un simple `.txt`, un `.docx`, un `.xlsx` ou un `.json` dans le dossier ouvert, macOS oblige à lancer l'application cible, passer par *Fichier > Nouveau*, puis refaire le chemin dans la boîte d'enregistrement. À la longue, ce détour casse le rythme.

Il existe une manière propre d'ajouter cette fonction au clic droit sans toucher à la sécurité du système.

## Pourquoi macOS ne propose pas « Nouveau fichier »

Apple a historiquement conçu macOS autour des applications et de la liste des documents récents (puis d'iCloud Drive), plutôt que d'une navigation centrée sur l'arborescence.

Dans la pratique, beaucoup de développeurs, rédacteurs ou chefs de projet travaillent d'abord **par dossier** : on est déjà dans le bon répertoire client ou dépôt local, et on veut créer le fichier exactement à cet endroit.

## Les contournements courants et leurs limites

1. **Terminal (`touch fichier.txt`)** : rapide pour un fichier texte ou de config, mais inutilisable pour des formats bureautiques (`.docx`, `.xlsx`, `.pptx`) qui sont en réalité des conteneurs XML zippés.
2. **Automator et Raccourcis (Actions rapides)** : lents à se déclencher, parfois fragiles entre deux versions majeures de macOS, et peu pratiques pour gérer une bibliothèque de modèles.
3. **Anciens outils à injection de code** : ils injectaient du code dans le processus du Finder, obligeaient parfois à désactiver **SIP** et finissaient par provoquer des plantages après mise à jour.

## Passer par l'API officielle Finder Sync avec Rightly

[Rightly](https://apps.apple.com/app/id6806805796) utilise uniquement l'extension **Finder Sync** documentée par Apple, sans injection de code ni désactivation de SIP.

### Formats intégrés
Une fois l'extension active, un clic droit dans l'espace vide d'un dossier affiche un sous-menu « Nouveau fichier » :
- **Microsoft Office** : Word (`.docx`), Excel (`.xlsx`), PowerPoint (`.pptx`)
- **Apple iWork** : Pages (`.pages`), Numbers (`.numbers`), Keynote (`.key`)
- **Développement** : texte brut (`.txt`), JSON (`.json`), XML (`.xml`), Property List (`.plist`)
- **Rédaction** : texte enrichi (`.rtf`), Markdown (`.md`)

Le fichier créé est structurellement valide et immédiatement prêt à être ouvert.

### Modèles personnalisés
Au-delà des fichiers vierges, vous pouvez enregistrer vos propres squelettes :
- devis ou contrats avec en-tête et mentions déjà en place ;
- fichiers de démarrage de projet (`README.md`, `.gitignore`, config type) ;
- trames de comptes-rendus.

Il suffit d'ajouter le fichier modèle dans les réglages de Rightly pour qu'il apparaisse dans le menu contextuel.

---

## Activation en une minute

1. Installez **Rightly** et lancez l'application une première fois.
2. Activez l'extension Finder dans *Réglages Système > Extensions*.
3. Dans un dossier du Finder, faites un clic droit > **Nouveau fichier**.

Détail bon à connaître sur macOS : si vous utilisez déjà plusieurs utilitaires basés sur Finder Sync (Dropbox, OneDrive, iCloud, client Git), ils peuvent se disputer la visibilité dans le menu contextuel. Si l'entrée n'apparaît pas sur un volume précis, vérifiez dans *Réglages Système > Extensions* que l'extension est cochée et active sur ce répertoire.
