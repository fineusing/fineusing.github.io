---
layout: ../../../layouts/BlogPostLayout.astro
title: "免越獄在 Mac 上用藍牙滑鼠與鍵盤反向控制 iPhone 與 iPad"
date: "2026-11-30"
description: "為什麼 iPhone 投影後不能像 Android 一樣直接在視窗裡點擊？說明 iOS 的輸入限制，以及如何透過 macOS 模擬藍牙 HID 鍵鼠來無線控制 iPhone 與 iPad。"
tags: ["DeviceMirror", "Mac 控制 iPhone", "藍牙 HID iOS", "輔助觸控", "iPad", "macOS"]
product: "DeviceMirror"
locale: "tc"
---

同時試過 Android 和 iPhone 投影的人，通常很快會發現一件事：Android 投影到 Mac 後，直接拿滑鼠在視窗裡點、拖、打字都行；換成 AirPlay 投影 iPhone，視窗裡卻怎麼點都沒反應。

差別在於系統的安全模型。Android 可以透過 USB 或無線偵錯通道用 ADB 注入輸入事件；但 **iOS 不允許桌面軟體透過 AirPlay 或 USB 傳輸線直接模擬觸控**。在沒有越獄的裝置上，只有符合標準協定的硬體周邊（例如**藍牙 HID 滑鼠與鍵盤**），才能在 iOS 裡移動游標和輸入文字。

DeviceMirror 採取的做法是直接讓 macOS 模擬成標準藍牙鍵盤與滑鼠，走 Apple 原本就允許的周邊協定，不需要越獄也不用裝描述檔。

## 運作架構

```text
[Mac 鍵盤與滑鼠]
        │
        ▼  （由 DeviceMirror 擷取輸入）
[macOS 藍牙 HID 裝置模擬]
        │
        ▼  （標準無線藍牙連線，免越獄）
[iPhone / iPad iOS 系統]
  └─ 游標移動 + 點擊 + 滾輪捲動 + 實體鍵盤輸入
```

對 iPhone 或 iPad 來說，你的 Mac 就相當於一組外接的藍牙鍵鼠，系統層面不需要做任何修改。

## 初次配對步驟（別忘了輔助觸控）

首次配對大概一分鐘內可以完成，DeviceMirror 裡也有逐步的畫面提示：

1. **藍牙配對**：開啟 Mac 上 DeviceMirror 的藍牙控制設定，再到 iPhone 或 iPad 的「設定」>「藍牙」找到你的 Mac 進行配對。
2. **開啟「輔助觸控」**：配對完後鍵盤打字會馬上能用，但如果你想用滑鼠移動圓形指標、點開 App，iOS 必須先開啟輔助觸控（`設定 > 輔助使用 > 觸控 > 輔助觸控`）。沒開的話，連上後常常會以為滑鼠沒反應。
3. **開始操作**：透過滑鼠點擊、滾輪捲動或 Mac 鍵盤回覆手機上的訊息。

## 適合用到的場景

- **用 Mac 鍵盤回覆只在手機登入的帳號**：例如某些沒有電腦版或只能單機登入的 iMessage、LINE、驗證碼確認或 App 內客服對話。
- **手機架在充電座上的輕量操作**：不用一直把手機拿起來，手邊直接點掉兩步驟驗證確認或切歌。
- **舊款 iPad 或不支援通用控制的組合**：如果手上的 Mac 或 iPad 型號較舊、沒辦法用 Apple 原生的「通用控制（Universal Control）」，標準藍牙 HID 還是可以正常運作。

有個客觀的前提要先講清楚：如果你的裝置支援且所在地區可用 macOS Sequoia 之後的官方「iPhone 鏡像輸出（iPhone Mirroring）」，單純在 Mac 上控 iPhone，內建功能已經整合得很不錯了。藍牙 HID 這種做法的優勢主要在於能搭配 iPad、較舊的機型，以及官方功能不支援的區域或帳號環境；缺點則是滑鼠操作受限於 iOS 的輔助觸控指標行為，手感不會像 Android ADB 直控或原生桌面視窗那麼跟手。
