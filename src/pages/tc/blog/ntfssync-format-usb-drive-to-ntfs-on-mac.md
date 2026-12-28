---
layout: ../../../layouts/BlogPostLayout.astro
title: "如何在 Mac 上將隨身碟或外接硬碟格式化為 NTFS（免借 Windows 電腦）"
date: "2025-02-15"
description: "macOS 內建「磁碟工具程式」不提供 NTFS 格式化選項。說明原因與 ExFAT、FAT32 的實際限制，以及如何使用 NTFSSync 在 Mac 上格式化外接 NTFS 磁碟。"
tags: ["NTFSSync", "macOS", "NTFS 格式化", "外接硬碟", "隨身碟格式化", "USB 隨身碟", "Mac 讀寫 NTFS"]
product: "NTFSSync"
locale: "tc"
---

手邊只有 Mac，卻需要幫同事準備一顆 NTFS 格式的隨身碟，或是想把新買的外接 SSD 抹除成 NTFS 給 Windows 裝置讀取時，打開 macOS 內建的「磁碟工具程式（Disk Utility）」，點「抹除」會發現下拉選單裡只有 APFS、Mac OS 擴充格式（HFS+）、ExFAT 跟 MS-DOS (FAT32)，沒有 NTFS。

以前碰到這種情況，多半只能借一台 Windows 電腦，或特地開虛擬機來格式化。這裡說明一下 macOS 為什麼不內建 NTFS 格式化，以及不需要 Windows 時有哪些做法。

## 為什麼 macOS 磁碟工具程式沒有 NTFS？

NTFS 是微軟專有的日誌式（Journaling）檔案系統。Apple 在 macOS 裡只保留了讀取 NTFS 的原生驅動，並沒有內建寫入或格式化功能。

如果單純只是 Mac 和 Windows 之間傳一般檔案，很多人會直接選 ExFAT 或 FAT32，但實務上有幾個限制：

1. **FAT32 的 4GB 單檔上限**：稍微大一點的 4K 影片、虛擬機映像檔或安裝包直接無法寫入。
2. **ExFAT 沒有日誌機制**：跨平台拔插只要有一次沒正常退出、或是休眠時不小心斷開，分割區資訊比較容易損壞，插回 Windows 有時會跳出「磁碟需要格式化」。
3. **特定硬體只認 NTFS**：部分電視、車用主機、工控機台，或 Windows 安裝／PE 開機隨身碟，韌體只接受 NTFS。

## 傳統做法各自的麻煩

在 macOS 上沒有原生 GUI 選項，過去常見的繞路方式大致有三種：

- **透過終端機裝 `ntfs-3g` / `ntfsprogs`**：需要裝 Homebrew 與相關依賴，系統大版本更新後偶爾會碰到相依性問題，指令打錯分割區編號也有誤抹風險。
- **使用核心延伸功能（kext）類軟體**：像是舊架構的 Paragon 或 Tuxera，在 Apple Silicon 上通常需要進復原模式降低安全性政策，才能載入第三方核心驅動。
- **開虛擬機**：只是想格式化一顆 32GB 隨身碟，還得啟動 Windows 虛擬機並掛載 USB 穿透，流程偏重。

## 使用 NTFSSync 在 Mac 上格式化 NTFS

NTFSSync 支援直接把外接裝置（ExFAT、FAT32、APFS、HFS+）抹除並格式化成 NTFS。底層採用 **FUSE-T + NFS v4** 的使用者態架構，不需要核心延伸功能，也不用重開機進復原模式或關閉 SIP。

操作流程：

1. 開啟 NTFSSync。
2. 插上要格式化的 USB 隨身碟、外接硬碟或 SSD，確認清單中顯示的裝置名稱、容量與目前格式無誤。
3. 選取該外接磁碟，選擇「抹除 / 格式化」，檔案系統選 **NTFS**，填好宗卷名稱（例如 `WORK_DATA`）。
4. 再次核對容量與裝置編號後執行。完成後磁碟會重新掛載為可讀寫狀態，可以直接寫入超過 4GB 的單一檔案，拔去 Windows 也能正常讀取。

## 格式化前留意兩件事

- **先確認資料已備份**：抹除會清空該裝置上的所有檔案，這一點不管用什麼工具都一樣。
- **只對外接裝置操作**：NTFSSync 會排除 Mac 內建系統碟，避免誤選抹除。

順帶一提，如果你手邊本來就有慣用 Homebrew 與終端機的習慣，或者只是偶爾需要格式化空磁碟，免費方案可以先用內建的 ExFAT（記得每次都安全退出），或自行研究 `ntfsprogs` 的 `mkfs.ntfs`；只有你明確需要 NTFS 的日誌特性、特定硬體相容性，又不想動到系統安全設定或敲終端機指令時，用圖形化使用者態工具才會比較省事。
