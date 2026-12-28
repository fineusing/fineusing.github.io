---
layout: ../../../layouts/BlogPostLayout.astro
title: "Comment lire et écrire sur des disques externes NTFS sous macOS (gratuit et sécurisé)"
date: "2025-02-11"
description: "Pourquoi les disques durs externes Windows sont en lecture seule sur Mac ? Explication de la restriction NTFS de macOS et montage lecture-écriture sans kext ni modification SIP avec NTFSSync."
tags: ["NTFSSync", "macOS", "NTFS", "Disque externe", "Clé USB", "Lecture-écriture Mac"]
product: "NTFSSync"
locale: "fr"
---

Vous branchez un disque dur externe ou une clé USB sur votre Mac, vous essayez d'y copier un dossier… et le Finder bloque tout glisser-déposer.

Un coup d'œil à *Lire les informations (`⌘I`)* confirme le diagnostic : **« Vous avez le droit de lire seulement »**.

C'est l'un des frottements les plus courants quand on alterne entre macOS et Windows. Voici ce qui bloque et comment activer l'écriture proprement, sans désactiver les protections du système.

## Pourquoi macOS bloque l'écriture sur les disques NTFS

La majorité des disques externes et clés USB formatés sous Windows utilisent **NTFS (New Technology File System)**, le système de fichiers journalisé de Microsoft.

macOS intègre la **lecture** NTFS depuis des années : vous pouvez ouvrir, prévisualiser et copier vos fichiers *depuis* le disque vers le Mac. En revanche, **l'écriture reste désactivée par défaut** pour des questions de licences et de fiabilité logicielle.

Concrètement, sur un volume NTFS natif sous macOS :
- impossible de créer un dossier ;
- impossible de coller, modifier ou supprimer un fichier ;
- les logiciels de sauvegarde ou de montage refusent d'y écrire.

## Pourquoi éviter les vieux contournements

On croise encore sur d'anciens forums des astuces risquées ou datées :

1. **Activer l'écriture NTFS expérimentale d'Apple via le Terminal** : cette option cachée a été retirée des versions récentes de macOS parce qu'elle provoquait des corruptions de fichiers.
2. **Reformater le disque en ExFAT** : radical, mais cela efface **tout le contenu**. Inenvisageable sur un disque client ou une archive de plusieurs centaines de gigaoctets.
3. **Bricolages Homebrew / FUSE basés sur des kext** : ils imposent de désactiver **SIP** en mode Récupération, de passer en Sécurité réduite et de surveiller la compatibilité à chaque mise à jour de macOS.

## Montage lecture-écriture en espace utilisateur avec NTFSSync

[NTFSSync](https://apps.apple.com/app/id6475194342) évite ces compromis en montant vos volumes NTFS en lecture-écriture depuis l'espace utilisateur (sans kext ni modification SIP).

### 1. Montage automatique au branchement
Une fois installé et configuré, chaque disque NTFS, clé USB ou carte SD branché est détecté et monté en lecture-écriture dans le Finder. Copier, renommer ou supprimer se fait comme sur un volume Mac classique.

### 2. Compatible Apple Silicon et Intel
Conçu pour les Mac Apple Silicon (M1 à M4) comme Intel, il gère les gros transferts (rushs 4K, archives) sans passer par un émulateur ou une couche obsolète.

### 3. Diagnostic et éjection propre
- **État du volume** : vérification rapide de l'intégrité depuis l'application.
- **Éjection groupée** : démonte vos disques externes en vidant correctement les caches disque.
- **Réparation et formatage** : utiles si un disque refuse l'écriture à cause d'un drapeau d'incohérence ou si vous devez préparer une clé NTFS sans PC Windows.

## Mise en place

1. Installez **NTFSSync** et terminez l'assistant de configuration initiale (quelques secondes).
2. Branchez votre disque externe NTFS : il remonte dans le Finder avec les droits de lecture et d'écriture.

Un point de vigilance important : si un disque a été arrêté brutalement sous Windows (ou laissé en veille prolongée avec le « Démarrage rapide » Windows activé), NTFS marque la partition comme *dirty* et tout pilote sérieux refusera d'y écrire tant qu'elle n'aura pas été vérifiée. Pensez à toujours éjecter proprement avant de débrancher le câble USB.
