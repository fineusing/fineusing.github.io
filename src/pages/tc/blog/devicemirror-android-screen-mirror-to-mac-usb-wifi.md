---
layout: ../../../layouts/BlogPostLayout.astro
title: "免打終端機指令將 Android 投影到 Mac：透過 USB 與 Wi-Fi 實測 DeviceMirror"
date: "2026-11-30"
description: "macOS 原生完全不支援 Android 螢幕鏡像。在受夠了 scrcpy 終端機指令與充滿廣告的網頁版接收端後，來看看 DeviceMirror 如何用真正的 Mac 原生視窗搞定 Android USB 與 Wi-Fi 投影。"
tags: ["DeviceMirror", "Android 投影到 Mac", "螢幕鏡像", "USB 投影", "Wi-Fi 投影", "macOS"]
product: "DeviceMirror"
locale: "tc"
---

如果你同時使用 Android 手機和 MacBook，一定對兩大生態系互不理睬的尷尬感同身受。AirPlay 能原生支援 iPhone，QuickTime 插上 Lightning 或 USB-C 傳輸線就能直接讀取 iOS 畫面，接續互通（Continuity）功能也只留在 Apple 自家圍牆內。但只要把 Galaxy 或 Pixel 插進 macOS，沒有第三方工具連 Finder 都無法順暢掛載儲存空間，更別提螢幕鏡像投影了。

直到最近，我在 Mac 上的選擇始終只有兩個極端：要嘛安裝 Homebrew，每次想開個手機視窗就得在終端機跟 `scrcpy` 參數搏鬥；要嘛下載臃腫的「免費增值」投影軟體，忍受浮水印、解析度限制，還有一堆常駐背景程式。

隨著 DeviceMirror 推出 Android 支援更新，我終於能把日常跨系統工作流收斂進單一一款原生 Mac App。以下分享這套流程在實際日常使用上的真實體驗。

---

## 為什麼現有的 Android 投影 Mac 替代方案總是差強人意？

多數 macOS 上的 Android 使用者在放棄之前，大概都會試過這三條老路：

| 方案 | 設定門檻 | 解析度與 FPS | 主要痛點 |
| :--- | :--- | :--- | :--- |
| **開源 CLI 工具（`scrcpy`）** | 需裝 Homebrew、設定 `adb` 環境變數、手動輸入指令參數 | 高畫質 | 沒有錄影、螢幕擷圖、靜音或視窗置頂按鈕；終端機視窗必須一直開著 |
| **瀏覽器 / 網頁版接收端** | 需掃描 QR Code、透過雲端中繼 | 畫質上限為 720p–1080p | 壓縮色塊明顯、Wi-Fi 延遲高，且通常需要按月訂閱付費 |
| **Android 模擬器** | 需安裝超過 10 GB 的龐大 Android Studio | 模擬環境 | 狂吃 MacBook 電量、風扇狂轉，且無法反映真實手機狀態 |

我真正想要的其實很單純：插上手機（或直接連公司 Wi-Fi），就能獲得一個帶有紅黃綠交通燈按鈕的俐落 macOS 原生視窗，並且在需要錄製片段或螢幕擷圖時，旁邊就有一個乾淨的側邊工具列能隨手點擊。

---

## 不到兩分鐘完成 Android 鏡像設定

由於 macOS 無法繞過 Android 的安全防護機制，任何 Mac 要讀取手機顯示緩衝區前，都必須先在手機端開啟一次設定開關：

```text
[Android 手機]
  └─ 設定 > 關於手機 > 連續點擊「版本號碼」7 次
        │
        ▼
[已解鎖開發者選項]
  ├─ 有線模式：開啟「USB 偵錯」
  └─ 無線模式：開啟「無線偵錯」（需連線至相同 Wi-Fi 網路）
        │
        ▼
[Mac 上的 DeviceMirror] ──► 跳出 RSA 信任授權視窗 ──► 立即開啟鏡像視窗
```

1. **解鎖開發者選項**：打開手機的**設定 > 關於手機 > 軟體資訊**（以 Samsung 為例），連續點擊**版本號碼**七次，直到系統提示已成為開發人員。
2. **開啟偵錯模式**：進入**開發者選項**，依照需求開啟**USB 偵錯**（用於有線 4K/60FPS 投影）及／或**無線偵錯**（用於免接線的 Wi-Fi 投影）。
3. **一次性信任授權**：透過 USB-C 連接，或在 DeviceMirror 內選擇 Wi-Fi 配對後，在手機跳出的提示框點選**一律允許來自這部電腦的連線**，Android 主畫面就會立刻出現在你的 Mac 桌面上。

---

## 使用原生 Mac 視窗帶來的實際改變

在 DeviceMirror 裡操作 Android，和單純開一個陽春的偵錯串流視窗有著截然不同的手感：

* **可收合的浮動側邊工具列**：手機視窗右側貼齊了一條極簡白色工具列。不用死背快捷鍵，就能單鍵操作**釘選最上層（Always-on-Top）**、Android **返回（`<`）**、Android **主畫面（Home）**、**錄影**（附帶即時 `00:00:00` 計時器）、**相機螢幕擷圖**、**靜音**，還有一個箭頭按鈕可以隨時把工具列收合起來。
* **Android 端免裝額外輔助 App**：不需要去 Play 商店以外的地方安裝來路不明的 APK，也不用讓耗電的背景服務常駐手機。一切都透過標準 Android 偵錯協定乾淨運作。
* **真正的並排多工工作區**：由於每台裝置都會建立獨立的 macOS 原生視窗，我可以同時把 Galaxy 手機放在 Xcode、VS Code 或另一個 iPhone 視窗旁邊對照工作。

如果你以前總是因為懶得維護 Homebrew 套件、也不想花錢買帶浮水印的接收器，而遲遲沒把 Android 投影到 MacBook 上，DeviceMirror 會讓整個操作體驗真正像原本就屬於 macOS 一樣自然。
