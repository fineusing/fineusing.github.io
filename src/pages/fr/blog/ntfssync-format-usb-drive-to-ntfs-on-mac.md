---
layout: ../../../layouts/BlogPostLayout.astro
title: "Comment formater des clés USB et disques durs externes en NTFS sur macOS (sans PC Windows)"
date: "2025-02-15"
description: "Option NTFS absente dans Utilitaire de disque sur Mac ? Pourquoi macOS se limite à APFS, HFS+, ExFAT et FAT32, et comment formater vos clés USB et SSD externes en NTFS avec NTFSSync."
tags: ["NTFSSync", "macOS", "Formater NTFS", "Disque externe", "Clé USB", "Formatage Mac"]
product: "NTFSSync"
locale: "fr"
---

Sans PC Windows sous la main, préparer une clé USB ou un SSD externe en **NTFS** sur macOS tourne vite au casse-tête. Vous ouvrez **Utilitaire de disque**, cliquez sur **Effacer**, déroulez le menu des formats… et il n'y a qu'APFS, Mac OS étendu (HFS+), ExFAT et MS-DOS (FAT32).

Pendant longtemps, on avait deux options peu pratiques : emprunter un poste Windows ou démarrer une machine virtuelle Windows juste pour lancer un formatage. Voici comment le faire directement depuis macOS avec un outil en espace utilisateur.

## Pourquoi Utilitaire de disque ne propose pas NTFS

NTFS (New Technology File System) est le système de fichiers journalisé de Microsoft. macOS embarque depuis longtemps un pilote de **lecture** NTFS, mais Apple n'a jamais intégré l'écriture ni le formatage grand public dans Utilitaire de disque pour des raisons de licence et de support.

Et pourquoi ne pas simplement utiliser ExFAT ou FAT32 ?

1. **Limite de 4 Go en FAT32** : impossible de copier un rush vidéo 4K, un fichier `.iso` ou une image de machine virtuelle (`.vmdk`) de plus de 4 Go.
2. **Absence de journalisation en ExFAT** : un débranchement un peu rapide ou une perte d'alimentation corrompt facilement la table d'allocation. Windows affiche alors le message classique : *« Vous devez formater le disque avant de pouvoir l'utiliser. »*
3. **Matériel exigeant du NTFS** : certains téléviseurs, autoradios, équipements industriels ou consoles refusent l'ExFAT et n'acceptent que du NTFS.

## Limites des anciennes solutions sur Mac

- **CLI Homebrew (`ntfsprogs`)** : fonctionnel si l'on est à l'aise avec le Terminal et `diskutil`, mais il faut être prudent sur l'identifiant `/dev/diskX` pour ne pas effacer le mauvais volume, et maintenir l'installation après les mises à jour système.
- **Pilotes commerciaux historiques à `.kext` (anciens Paragon/Tuxera)** : sur Apple Silicon (M1 à M4), une extension noyau oblige à passer en mode Récupération et à basculer en « Sécurité réduite ». Beaucoup d'équipes IT le refusent.
- **Machine virtuelle Windows** : déployer une VM de 20 Go dans Parallels Desktop pour formater une clé de 64 Go reste disproportionné.

## Formater en NTFS avec NTFSSync

[NTFSSync](https://apps.apple.com/app/id6475194342) permet de formater des supports externes (ExFAT, FAT32, APFS ou HFS+) directement en NTFS.

Techniquement, il repose sur une **architecture en espace utilisateur (userspace) combinant FUSE-T et NFS v4** : aucune extension noyau (`.kext`), aucun redémarrage en mode Récupération et aucun affaiblissement de **SIP** (System Integrity Protection).

### Procédure

1. Ouvrez [NTFSSync](https://apps.apple.com/app/id6475194342) sur le Mac.
2. Branchez la clé USB, le disque dur ou le SSD externe : ses partitions apparaissent dans la barre latérale.
3. Sélectionnez le disque externe cible, choisissez **Formater / Effacer**, sélectionnez **NTFS** et donnez un nom au volume (par exemple `TRANSFERT_PRO`), puis confirmez.

Le volume remonte ensuite dans le Finder en lecture-écriture et reste exploitable immédiatement sur Windows.

## Précautions indispensables

- **Sauvegardez avant d'effacer** : un formatage supprime les données présentes sur le disque cible.
- **Disques internes protégés** : les actions d'effacement de NTFSSync sont limitées aux supports externes amovibles afin d'éviter toute erreur sur le volume système APFS.

En règle générale, si le disque ne quitte jamais l'univers Mac, restez sur **APFS**. Utilisez **NTFS** dès qu'un périphérique externe (TV, poste Windows, matériel audio/vidéo) l'exige ou que vous transférez de gros fichiers sans vouloir subir la fragilité de l'ExFAT.
