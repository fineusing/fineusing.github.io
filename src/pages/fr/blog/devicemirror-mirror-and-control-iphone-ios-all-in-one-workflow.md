---
layout: ../../../layouts/BlogPostLayout.astro
title: "Recopie + contrôle dans un seul espace de travail : le flux iPhone complet toute la journée sur Mac"
date: "2026-11-30"
description: "Voir l'écran de son iPhone sur Mac est déjà pratique ; le piloter avec le même clavier et la même souris sans toucher au téléphone change la donne. Voici comment combiner recopie d'écran, retour audio et contrôle Bluetooth HID."
tags: ["DeviceMirror", "Recopie et contrôle iPhone", "Flux macOS", "Contrôle iOS Bluetooth", "Productivité"]
product: "DeviceMirror"
locale: "fr"
---

La recopie d'écran seule règle le problème de *regarder* son téléphone sur un Mac — visionner une vidéo, afficher une présentation ou enregistrer un tutoriel. Ajoutez-y le **contrôle souris et clavier par Bluetooth** en parallèle de la **recopie d'écran et du routage audio**, et votre iPhone cesse tout simplement de casser votre posture de travail devant le bureau.

Voici le flux quotidien simple et reproductible que j'ai adopté après la mise à jour de DeviceMirror.

---

## Les trois couches qui travaillent ensemble

```text
[iPhone physique sur socle MagSafe (mains libres, en charge)]
   │
   ├── 1. Flux vidéo et audio (USB 4K ou AirPlay Wi-Fi) ──► Fenêtre DeviceMirror sur Mac
   │       └─ Affichage temps réel, son système sur les enceintes du Mac, capture MP4/GIF en 1 clic
   │
   └── 2. Flux de contrôle (Bluetooth HID macOS) ──────────► Curseur et frappe sur iPhone
           └─ Cliquer, défiler, taper des messages via clavier & souris Mac (curseur AssistiveTouch)
```

Au lieu de basculer physiquement d'un appareil à l'autre, vous voyez l'écran de l'iPhone dans toute sa netteté à l'intérieur de la fenêtre macOS de DeviceMirror tout en le pilotant à distance par Bluetooth depuis le clavier et la souris déjà posés sous vos mains.

---

## Mise en place en trois étapes rapides

1. **Lancez DeviceMirror et recopiez votre iPhone** : branchez le câble USB (pour une image 4K 60 FPS verrouillée sans latence) ou utilisez AirPlay en Wi-Fi (pour vous passer de câble). Placez la fenêtre flottante à côté de votre navigateur ou éditeur de code et cliquez sur **Épingler** si vous voulez la garder au premier plan.
2. **Connectez le contrôle Bluetooth** : suivez le guide intégré de DeviceMirror pour jumeler votre Mac à votre iPhone dans **Réglages > Bluetooth**.
3. **Activez AssistiveTouch sur iOS** : lors de la première connexion, vérifiez que **Réglages > Accessibilité > Toucher > AssistiveTouch** est activé (le guide intégré vous le rappelle clairement) afin qu'iOS affiche le pointeur circulaire réactif à l'écran.

---

## Pourquoi cela surclasse les allers-retours toute la journée

* **Zéro fatigue cervicale et posture préservée** : vous gardez les yeux droit devant sur votre moniteur ou l'écran du MacBook au lieu de baisser la tête vers un téléphone quarante fois par heure.
* **Réponses instantanées à pleine vitesse** : les messageries qui gardent l'historique enfermé sur le téléphone deviennent aussi rapides à utiliser que Slack ou Mail sur Mac, tapées sur votre vrai clavier.
* **Audio, capture et contrôle réunis au même endroit** : écouter une note vocale sur les haut-parleurs du Mac, avancer dans la lecture à la souris et prendre une capture PNG rapide depuis la barre latérale flottante se font tous dans une seule application native légère.

Une fois la recopie d'écran nette associée au contrôle Bluetooth sans effort, votre iPhone se fond naturellement dans votre espace de travail macOS — en charge silencieuse sur son socle pendant que vous restez pleinement concentré.
