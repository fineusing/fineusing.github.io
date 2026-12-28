---
layout: ../../../layouts/BlogPostLayout.astro
locale: "tc"
title: "如何在 macOS Finder 右鍵選單直接新增檔案"
date: "2025-02-10"
description: "習慣 Windows 在資料夾空白處按右鍵新增檔案？說明 macOS 原生沒有此功能的原因，以及如何透過終端機、捷徑或 Rightly 在 Finder 右鍵建立 TXT、DOCX、Markdown 等檔案。"
tags: ["Rightly", "macOS", "Finder", "效率工具", "右鍵新增檔案"]
product: "Rightly"
---

從 Windows 換到 Mac 的人，前幾天幾乎都會卡在同一個地方：在 Finder 資料夾空白處按右鍵，選單裡竟然沒有「新增文字文件」或「新增 Word／Excel 檔」。

照 macOS 的原生做法，想在某個資料夾裡建一個新檔案，得先開對應的 App（像是文字編輯或 Pages），建立文件，再按儲存、一路點回那個資料夾。偶爾一次沒差，但整理專案目錄或寫筆記時，這種來回切視窗的操作會很拖節奏。

## 為什麼 macOS 原本沒提供這個選項？

Apple 的介面邏輯偏「以 App 為中心」：先開軟體，再決定檔案要存去哪裡（或靠「最近使用」與 Spotlight 找檔案）。但很多人的工作習慣是「以資料夾為中心」：先在 Finder 進到某個客戶或專案目錄，接著就想直接在原地建檔案。

## 幾種常見做法

在裝第三方工具前，其實有幾種免費方式可以先試：

1. **終端機 `touch`**：開發者直接開終端機打 `touch notes.txt` 或 `touch README.md` 最快，缺點是對 `.docx`、`.xlsx` 這類二進位 Office 格式不適用。
2. **「捷徑」或 Automator 快速動作**：可以自己做一個「在目前資料夾新增空白 `.txt`」的右鍵快速動作，免費且原生，但要維護多種格式與範本就比較麻煩。
3. **老舊注入式外掛**：早期有些工具靠修改 Finder 行程或關閉 SIP 來塞選單，穩定性與安全性都不好，現在不建議這樣做。

## 使用 Rightly 擴充 Finder 右鍵選單

Rightly 走的是 Apple 官方提供的 **Finder Sync 擴充套件（Finder Extension）** 機制，不需要關閉 SIP，也不用改動系統檔案。

### 內建常見格式
啟用後，在 Finder 任意資料夾右鍵的「新增檔案」子選單中，可以直接建立：
- **辦公文件**：Word (`.docx`)、Excel (`.xlsx`)、PowerPoint (`.pptx`)、WPS 格式 (`.wps`/`.et`/`.dps`)
- **Apple 原生文件**：Pages (`.pages`)、Numbers (`.numbers`)、Keynote (`.key`)
- **純文字與開發設定檔**：TXT (`.txt`)、JSON (`.json`)、XML (`.xml`)、Plist (`.plist`)
- **筆記與排版**：RTF (`.rtf`)、Markdown (`.md`)

檔案建立在目前目錄後，直接按 Enter 就能改檔名。

### 自訂範本
如果有固定的報價單、會議紀錄、合約，或是開發專案常用的 `README.md`、`.gitignore`，可以把範本加進 Rightly 的設定中，之後右鍵點一下就會複製出同樣結構的新檔案，不用每次手動找舊檔再複製改名。

## 啟用步驟

1. 開啟 Rightly，照提示前往 **「系統設定」→「延伸功能」→「Finder 擴充功能」**（視 macOS 版本路徑略有差異，也可能位於「一般 → 登入項目與延伸功能」）。
2. 勾選 **Rightly**。
3. 回到 Finder，在資料夾空白處按右鍵就能看到「新增檔案」選單。

實際取捨也很簡單：如果你平常只缺「新增空白 `.txt` 或 `.md`」，用終端機或自己花五分鐘建一個 macOS「捷徑」快速動作就免費夠用了；如果你經常需要在 Finder 裡直接建 Office 檔、Pages 檔或自訂範本，才需要裝 Rightly 這類 Finder 擴充工具。
