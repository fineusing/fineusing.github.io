---
layout: ../../../layouts/BlogPostLayout.astro
locale: "tc"
title: "Mac 打包 ZIP 傳給 Windows 時，如何避開 __MACOSX 與 .DS_Store 檔案"
date: "2026-10-19"
description: "用 macOS 內建壓縮功能打包寄給 Windows 對象，對方常會看到 __MACOSX 資料夾和 ._ 開頭的檔案。解釋成因，並比較終端機 zip -X 與 ZipGo 的打包方式。"
tags: ["ZipGo", "macOS", "Windows", "辦公效率", "Finder", "Mac解壓縮"]
product: "ZipGo"
---

用 Mac 整理好交付檔案、按右鍵「壓縮」寄給 Windows 客戶或同事，對方解開後有時會附上螢幕擷圖問你：「為什麼每個檔案都多一個 `._` 開頭的 1KB 小檔？`__MACOSX` 是什麼？」

展開後大概長這樣：

```text
📁 交付資料/
├── 📁 __MACOSX/
│   ├── ._專案終稿.pdf
│   ├── ._設計效果圖.png
│   └── ._預算評估表.xlsx
├── .DS_Store
├── 專案終稿.pdf
├── 設計效果圖.png
└── 預算評估表.xlsx
```

對方如果誤點 `._專案終稿.pdf`，Windows 還會跳出檔案損毀或無法辨識格式。其實這不是病毒，也不是檔案壞了。

## macOS 為什麼會塞進 `__MACOSX` 和 `._` 檔案？

這跟 macOS 檔案系統保存中繼資料的方式有關：

1. **擴充屬性（Extended Attributes）與資源分叉**：macOS 除了檔案本體，還會記錄 Finder 顏色標籤、檢視偏好、下載來源標記（`com.apple.quarantine`）等資訊。
2. **AppleDouble 格式**：一般 ZIP 格式沒有原生欄位存這些 macOS 屬性，所以內建壓縮程式為了「解壓回 Mac 時不掉資訊」，會把屬性拆成 `._檔名` 這個伴隨檔，統一丟進 `__MACOSX` 資料夾。Mac 自己會把它隱藏起來，但 Windows 檔案總管會全部顯示出來。
3. **`.DS_Store`**：只要用 Finder 開過某個資料夾，系統就會在裡面產生記錄圖示位置與檢視模式的 `.DS_Store`，內建壓縮功能不會自動排除它。

## 免費做法：用終端機 `dot_clean` 與 `zip -r -X`

如果習慣用終端機，直接加 `-X`（不寫入擴充屬性）並用 `-x` 排除 `.DS_Store` 就能壓出乾淨的 ZIP：

```bash
# 視需要清除該資料夾底下的 ._ 屬性檔
dot_clean /path/to/folder

# 排除擴充屬性與隱藏檔後打包
cd /path/to/folder
zip -r -X deliverables.zip . -x "*.DS_Store" -x "__MACOSX*" -x "*/.*"
```

要注意 `-x` 的寫法與引號，若資料夾裡有你**刻意要保留**的設定檔（像是 `.gitignore`、`.env`），別照抄 `-x "*/.*"`，改只排除 `"*.DS_Store"` 與 `"__MACOSX*"` 就好。另外這招對於需要給非技術同事操作，或是同時需要 AES-256 加密與分割壓縮時會比較麻煩。

## 使用 ZipGo 打包乾淨的跨平台壓縮檔

ZipGo 在 Finder 右鍵壓縮流程裡預設就會處理掉這些跨平台雜檔：

1. 在 Finder 選取要交付的檔案或資料夾。
2. 按右鍵選擇 **使用 ZipGo 壓縮**。
3. 打包時會自動排除 `.DS_Store`、不產生 `._` 伴隨檔與 `__MACOSX` 目錄。

Windows 端用檔案總管、7-Zip 或 WinRAR 解壓出來就會只剩正式檔案：

```text
📁 交付資料/
├── 專案終稿.pdf
├── 設計效果圖.png
└── 預算評估表.xlsx
```

## 三種方式比較

| 比較項目 | macOS 內建右鍵壓縮 | 終端機 `zip -r -X` | ZipGo 右鍵壓縮 |
| :--- | :--- | :--- | :--- |
| **排除 `__MACOSX`** | 否（會保留） | 可以（加 `-X` 與 `-x`） | 預設排除 |
| **排除 `.DS_Store`** | 否（會保留） | 可以（加 `-x`） | 預設排除 |
| **操作方式** | 右鍵直接壓 | 需切終端機輸入指令 | Finder 右鍵 |
| **AES-256 加密** | 不支援 | `zip -e` 僅支援舊 ZipCrypto | 支援 |
| **分割壓縮** | 不支援 | 需搭配 `split` 或改用 `7zz` | 支援 |

順帶一提，免費的 **Keka** 也在設定裡提供「排除 macOS 資源分叉檔案」的選項，如果你偶爾才寄給 Windows 對象，用 Keka 或終端機 `zip -r -X` 其實就夠了。平常要寄正式交付物前，不管用哪套工具，最好先在空白資料夾試解一次確認結構沒問題。
