---
layout: ../../../layouts/BlogPostLayout.astro
title: "脱獄不要でMacからiPhone・iPadをBluetooth HID操作する仕組み"
date: "2026-11-30"
description: "Androidと違い、なぜiPhoneはミラーリングウィンドウ内を直接クリックできないのか。macOSをBluetooth HIDのマウス・キーボードとして認識させて操作する仕組みと、AssistiveTouch設定のポイントを解説します。"
tags: ["DeviceMirror", "Mac から iPhone 操作", "Bluetooth HID iOS", "AssistiveTouch", "iPad", "macOS"]
product: "DeviceMirror"
locale: "ja"
---

MacでAndroidとiPhoneの両方をミラーリングすると、最初に気になるのが「なぜAndroidはウィンドウ内をクリックして操作できるのに、iPhoneはできないのか」という点です。

理由はOS側のセキュリティ制約にあります。AndroidはUSBデバッグやワイヤレスデバッグ（ADB）経由の入力インジェクションを許可していますが、**iOSはAirPlayやUSB経由で外部アプリからタッチイベントを送り込むことを禁止しています。** 脱獄していない通常のiPhoneで外部からポインタ移動や文字入力を受け付けられるのは、標準の **Bluetooth HID デバイス（マウス・キーボード）** だけです。

DeviceMirrorではこの制約に対し、脱獄や外付け切替器を使わず、**Mac自体を標準のBluetoothキーボード・マウスとしてエミュレートする**アプローチをとっています。

## 仕組み

```text
[Mac のキーボード & マウス]
        │
        ▼ (DeviceMirror が入力を転送)
[macOS Bluetooth HID エミュレーション]
        │
        ▼ (標準 Bluetooth 接続 — 脱獄不要)
[iPhone / iPad の iOS]
  └─ ポインタ移動 / クリック / スクロール / キーボード入力
```

iOS側から見ると、MacはApple Magic Keyboardや市販のBluetoothマウスと同じ周辺機器として認識されます。そのため、ジェイルブレイクや怪しい構成プロファイルは不要で、標準のBluetoothプロファイルの範囲内で動作します。

## 初回ペアリング手順と AssistiveTouch の注意点

アプリ内のガイドに沿えば、初回設定は1分程度で終わります。

1. **Bluetoothペアリング**：Mac側でDeviceMirrorのBluetoothコントロール設定を開き、iPhone / iPadの **設定 > Bluetooth** から自分のMacを選んでペアリングします。
2. **AssistiveTouch をオンにする**：キーボード入力はペアリング直後から使えますが、Bluetoothマウス接続時に画面上の丸いポインタを滑らかに表示・追従させるには、iOS側で **`設定 > アクセシビリティ > タッチ > AssistiveTouch`** をオンにしておく必要があります。ここを忘れると「繋がっているのにカーソルが出ない」状態になりがちです。
3. **操作開始**：マウスでタップ・スクロールし、Macのキーボードから文字を入力できます。

## 実際に便利な場面

- Mac側にログインしていないiMessageやWeChat、各種認証メッセージにMacのキーボードで返信したいとき
- MagSafeスタンドに置いたiPhoneを手に取らずに、2FA承認やプレイリスト操作を済ませたいとき
- Appleのユニバーサルコントロール対象外の古いiPad / Macの組み合わせで簡易的にキーボードを共有したいとき

## 正直な制約・使い分け

新しいMacとiPadだけで、マウスカーソルを画面端から行き来させたいなら、Apple標準の「ユニバーサルコントロール」のほうが遅延も少なく設定も簡単です。また、macOS Sequoia以降の「iPhoneミラーリング」が使える地域・環境であれば、Apple純正機能で操作できる範囲はそちらで足ります。

一方、iPhoneミラーリング非対応環境や旧型Mac、iOS実機を別ウィンドウで映しながら同じキーボードで入力したい場合は、Bluetooth HID経由の操作が現実的な代替手段になります。
