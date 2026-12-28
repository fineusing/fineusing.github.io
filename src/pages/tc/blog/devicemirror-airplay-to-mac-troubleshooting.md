---
layout: ../../../layouts/BlogPostLayout.astro
title: "Mac AirPlay 投影不能用或找不到裝置？機型限制與替代解法"
date: "2025-02-17"
description: "macOS 系統設定裡找不到 AirPlay 接收機？或是 iPhone 搜尋不到 Mac？說明 Apple 官方 AirPlay 接收端的硬體門檻、常見網路問題，以及有線與第三方工具的處理方式。"
tags: ["DeviceMirror", "macOS", "AirPlay失敗", "iPhone投影Mac", "螢幕鏡像輸出", "Mac教學"]
product: "DeviceMirror"
locale: "tc"
---

從 macOS Monterey 開始，Apple 內建了「AirPlay 接收機（AirPlay Receiver）」，理論上可以直接把 iPhone 或 iPad 畫面無線投影到 Mac。

但實際操作時，不少人會卡在兩個地方：系統設定裡根本沒有「AirPlay 接收機」這個選項，或者就算打開了，iPhone 控制中心的「螢幕鏡像輸出」轉了半天還是找不到旁邊的 Mac。

這篇整理一下常見原因，包含 Apple 官方沒講得很顯眼的硬體門檻，以及在無線環境不穩時可以怎麼繞開。

## Apple 官方 AirPlay 接收機的硬體門檻

就算系統已經更新到較新的 macOS，能「當作 AirPlay 接收端」的 Mac 仍然有年份限制：

- MacBook Pro：2018 年或後續機型
- MacBook Air：2018 年或後續機型
- iMac：2019 年或後續機型
- Mac mini：2020 年或後續機型

也就是說，如果手上是一台 2017 年的 5K iMac，或 2015／2017 年的 MacBook Pro，就算硬體效能跑日常工作綽綽有餘，系統依然不提供原生 AirPlay 接收功能。

## 支援的機型也可能連不上：常見網路因素

就算 Mac 符合年份條件，無線投影在實際場域還是很容易遇到狀況：

1. **公司或校園 Wi-Fi 的 AP 隔離**：許多企業網路、咖啡廳與學校 Wi-Fi 會啟用 AP 隔離（Client Isolation）或限制 mDNS 廣播封包。兩台裝置雖然連同一個 Wi-Fi 名稱，但彼此無法直接互找。
2. **藍牙交握不穩定**：AirPlay 裝置探索會用到低功耗藍牙（BLE），在裝置密集的辦公室裡偶爾會掃描不到。
3. **全螢幕模式不便於多工**：原生 AirPlay 投影連上後預設會佔滿整個螢幕，如果你只是想把手機畫面放旁邊當參考、同時在 Mac 上寫程式或回信，體驗會比較打斷節奏。

## 使用 DeviceMirror 或有線直連的處理方式

如果遇到上述硬體或網路限制，DeviceMirror 提供幾個比較務實的補救方案：

- **不限較舊的 Intel Mac**：無論是較早期的 Intel 機型或 Apple Silicon Mac，都可以拿來當接收端，不用為了投影功能硬換新機。
- **支援 USB 有線直連**：在公司內網封鎖無線探索、或 Wi-Fi 干擾嚴重的場合，直接插上 USB 傳輸線就不必依賴區域網路，延遲與畫質穩定度都會比無線好很多。
- **獨立視窗化顯示**：投影畫面會以一般 macOS 視窗存在，可以自由縮放、移到副螢幕或置頂在角落，方便一邊看手機一邊操作電腦。

## 自己先排查的三件事

1. **確認 Wi-Fi 頻段**：無線連接時，儘量讓 iPhone 與 Mac 都連在同一個 5GHz Wi-Fi（避免一個在 2.4GHz、一個在訪客網路）。
2. **改插傳輸線測試**：無線一直掃不到時，先接上傳輸線確認是不是網路問題。
3. **保持手機解鎖**：初次發起連線或信任電腦時，iPhone 必須處於解鎖狀態。

順帶一提，如果你只是偶爾需要用 USB 線把 iPhone 畫面秀在 Mac 上，macOS 內建的 **QuickTime Player**（「檔案」→「新增影片錄製」，再把來源切到 iPhone）其實就能免費做到基本預覽與錄影，只是不支援無線 AirPlay 與 Android 投影，視窗功能也陽春許多。需求單純的話可以先試內建工具，需要無線多裝置、視窗置頂或舊機支援再考慮第三方軟體。
