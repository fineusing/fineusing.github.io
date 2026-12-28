---
layout: ../../../layouts/BlogPostLayout.astro
title: "Comment créer des archives compressées avec mot de passe et multi-volumes sur Mac"
date: "2025-02-20"
description: "Protéger des fichiers confidentiels par chiffrement AES-256 ou découper une archive trop lourde pour l'e-mail ou une clé FAT32 sur macOS avec ZipGo."
tags: ["ZipGo", "macOS", "Sécurité", "Chiffrement", "Productivité", "Découpage d'archives"]
product: "ZipGo"
locale: "fr"
---

Deux besoins simples mettent vite à plat la fonction « Compresser » intégrée au Finder : **protéger une archive par mot de passe** et **la découper en plusieurs volumes**.

Les plafonds de transfert restent en effet bien réels :
- Gmail, Outlook et Apple Mail bloquent les pièces jointes au-delà de **25 Mo** ;
- de nombreux portails intranet limitent un envoi unique à **100 Mo** ou **500 Mo** ;
- une clé USB formatée en **FAT32** refuse tout fichier individuel de plus de **4 Go**.

Voici comment gérer ces deux contraintes directement depuis le clic droit sur macOS avec [ZipGo](https://apps.apple.com/app/id6799313183).

## 1. Chiffrement AES-256

L'ancien chiffrement ZIP (**ZipCrypto**) est cassable rapidement sur du matériel moderne. Pour protéger un contrat, des pièces comptables ou des livrables clients, il faut passer à **AES-256** avec un mot de passe long et unique.

### Créer une archive chiffrée dans ZipGo
1. Sélectionnez les fichiers ou dossiers dans le Finder.
2. Faites un clic droit > **Compresser avec ZipGo**.
3. Choisissez le format (`.zip` ou `.7z`) et activez **Protection par mot de passe**.
4. Saisissez le mot de passe et lancez la compression (accélérée sur Apple Silicon).

Détail pratique à connaître sur la compatibilité : sur `.zip`, AES-256 protège le contenu des fichiers mais **laisse la liste des noms de fichiers lisible** dans l'en-tête. Si même les noms de fichiers sont sensibles, préférez le format `.7z` avec chiffrement des en-têtes.

## 2. Découpage en multi-volumes

Fractionner une archive en segments numérotés (`.z01`, `.z02`, `.zip` ou `.7z.001`, `.7z.002`) répond à trois cas concrets :
- **Pièces jointes e-mail** : couper une présentation de 70 Mo en trois morceaux de 24 Mo.
- **Clé USB en FAT32** : stocker une image disque de 15 Go en tranches de 2 Go sans reformater la clé.
- **Connexions instables** : en cas de coupure réseau, il suffit de renvoyer le seul segment manquant.

### Découper dans ZipGo
1. Faites un clic droit sur vos fichiers et ouvrez les options de compression ZipGo.
2. Dans **Découpage en volumes (Split)**, choisissez une taille (`25 Mo`, `100 Mo`, `1 Go` ou valeur personnalisée).
3. Lancez la compression pour générer les segments consécutifs.

À la réception, il suffit d'ouvrir le premier fichier (`.zip` pour une série `.z01`, ou `.7z.001`) avec un utilitaire compatible pour tout reconstituer.

---

## ZIP vs 7Z : lequel choisir

- **ZIP** : meilleure compatibilité native sur Windows, Linux et macOS (note : sur un ZIP chiffré en AES-256, l'Utilitaire d'archive natif de macOS ne suffit pas toujours côté destinataire — mieux vaut prévenir si le destinataire est sur Mac sans utilitaire tiers).
- **7Z** : taux de compression environ 20 à 40 % meilleur sur du code source, du texte ou des maquettes, et chiffrement possible des noms de fichiers.

Règle simple avant d'envoyer un fichier sensible : transmettez toujours le mot de passe par un canal séparé de l'e-mail ou du lien de téléchargement (SMS, Signal, téléphone), sinon le chiffrement ne sert qu'à moitié.
