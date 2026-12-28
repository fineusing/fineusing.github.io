---
layout: ../../../layouts/BlogPostLayout.astro
locale: "tc"
title: "解決 Windows 壓縮檔在 Mac 上解出亂碼（Big5 / CP936 / Shift-JIS / UTF-8）"
date: "2026-10-19"
description: "在 Mac 解壓 Windows 傳來的 ZIP 檔，檔名變成「Î´ÃûÎÄµµ」這類亂碼？解釋字碼頁與 UTF-8 編碼衝突的原因，以及 unar 與 ZipGo 的處理方式。"
tags: ["ZipGo", "macOS", "編碼亂碼", "解壓工具", "辦公效率", "Mac解壓縮"]
product: "ZipGo"
---

跟台灣、香港、日本、韓國或使用 Windows 的團隊交換 ZIP 檔時，偶爾會遇到這種狀況：在 Mac 連按兩下解壓，沒有跳任何錯誤，但打開資料夾後檔名全變成亂碼：

```text
Î´ÃûÎÄµµ.docx
2026Äê¶È²ÆÎñ±¨±í.xlsx
â€¢â„¢â€_v2_final.pdf
```

檔案本身其實能打開，但幾十個檔案全變亂碼的話，光找檔案就很頭痛；如果是程式碼或網頁專案，引用路徑直接會找不到。

## 為什麼會變亂碼？

原因很單純，是兩邊預設字元編碼不同：

1. **macOS 統一使用 UTF-8**：APFS 與 HFS+ 的檔名與內建工具一律以 UTF-8 解讀。
2. **Windows 舊式 ZIP 壓縮常沿用本機字碼頁（Code Page）**：部分 Windows 工具建立 ZIP 時沒寫入 UTF-8 旗標，而是直接把目前系統字碼頁的位元組寫進去：
   - **台灣／香港 Windows**：`CP950`（Big5）
   - **簡體中文 Windows**：`CP936`（GBK / GB2312 / GB18030）
   - **日本 Windows**：`CP932`（Shift-JIS）
   - **韓國 Windows**：`CP949`（EUC-KR）
   - **西歐語系**：`Windows-1252`

macOS 內建「封存工具程式」看到沒有標記編碼的位元組時，會硬用 UTF-8 去解，對不上就會變成一堆拉丁重音符號或奇怪字元。

## 為什麼 `unzip -O` 在 Mac 終端機不能直接用？

網路上常會教人跑：

```bash
unzip -O CP950 filename.zip -d ./output_folder
# 或日文壓縮檔
unzip -O Shift-JIS filename.zip -d ./output_folder
```

但在 macOS 上直接執行會出現 `unzip: invalid option -- O`，因為內建的 BSD `unzip` 沒有這個參數。

如果你習慣用命令列，免費的解決方式是用 Homebrew 安裝 **`unar`**：

```bash
brew install unar
unar filename.zip
# 若自動偵測偶爾判斷錯，可手動指定編碼
unar -e CP950 filename.zip
```

圖形化免費軟體如 **The Unarchiver**（底層跟 `unar` 同一套引擎）也能處理大部分編碼自動偵測，偶爾猜錯時會跳出編碼選單讓你手動改。

## 使用 ZipGo 右鍵自動偵測編碼

不想裝 Homebrew 套件或手動選編碼的話，ZipGo 在 Finder 右鍵解壓時會分析壓縮檔中央目錄（Central Directory）的位元組特徵，偵測 Big5（CP950）、GBK / GB18030（CP936）、Shift-JIS（CP932）與 EUC-KR（CP949），在解壓前先轉回 macOS 的 UTF-8：

```text
內建工具解壓： Î´ÃûÎÄµµ.docx
編碼修正後：   2026年度業務合約草案.docx
```

1. 在 Finder 右鍵點 `.zip`、`.7z` 或 `.rar`。
2. 可以先點 **預覽壓縮包**，不用寫入硬碟就能先確認中文／日文檔名是不是正常。
3. 確認沒問題再選 **使用 ZipGo 解壓** 或 **解壓到同名資料夾**。

## 幾種處理方式比較

| 比較項目 | macOS 內建封存工具 | `unar`（Homebrew） | ZipGo |
| :--- | :--- | :--- | :--- |
| **Big5 / CP950（繁中）** | 亂碼 | 支援自動偵測與 `-e` 指定 | 支援自動偵測 |
| **CP936 / GBK（簡中）** | 亂碼 | 支援自動偵測與 `-e` 指定 | 支援自動偵測 |
| **Shift-JIS（日文）** | 亂碼 | 支援自動偵測與 `-e` 指定 | 支援自動偵測 |
| **操作方式** | 連按兩下 | 終端機指令 | Finder 右鍵與預覽 |

順帶提醒：如果換了編碼偵測工具後，檔名還是有一兩個字對不上（尤其是一些短檔名、樣本位元組太少時任何自動偵測都可能猜錯），那通常是 Big5 / CP936 / Shift-JIS 互誤，手動切一次編碼指定就恢復正常了。
