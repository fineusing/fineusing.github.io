---
layout: ../../../layouts/BlogPostLayout.astro
title: "Mac 直接解压 ISO、DMG、TAR.GZ 与 Linux 安装包（免挂载、少敲命令）"
date: "2026-10-19"
description: "双击 ISO 或 DMG 总被挂载成虚拟磁盘，解压 .tar.xz 还要点两次？聊聊 macOS 自带工具的限制，以及终端命令和 ZipGo 右键直解这些格式的用法。"
tags: ["ZipGo", "macOS", "开发者工具", "系统运维", "效率提升"]
product: "ZipGo"
locale: "cn"
---

写代码、做运维或者折腾开源软件时，Mac 上碰到的归档格式远不止 `.zip`：

- `.iso` 镜像（比如只想从 Ubuntu 或 Windows 安装盘里翻出一个驱动或脚本）；
- `.tar.gz`、`.tar.bz2`、`.tar.xz` 源码压缩包；
- Linux 上的 `.deb` 或 `.rpm` 安装包；
- `.dmg` 镜像（只想提取里面的资源文件，不想再走一遍挂载和推出）。

只靠 macOS 自带的“归档实用工具”会比较别扭：双击 `.iso`、`.dmg` 默认是挂载成虚拟磁盘；双击 `.tar.xz` 往往先解出一层 `.tar`，还得再点一次才能得到最终目录。

## 为什么挂载镜像有时很烦

双击 `.iso` 或 `.dmg` 时，系统会调用 `hdiutil` 把它挂载到 `/Volumes/` 下，例如：

```text
/Volumes/Ubuntu 24.04 LTS amd64
```

这会带来几个常见小麻烦：

1. 桌面和侧边栏多出一堆临时磁盘图标；
2. 只要终端刚好停在那个目录里，或者后台索引还在扫，点“推出”就会反复提示“磁盘正在使用中”，最后还得敲 `hdiutil detach -force`；
3. 挂载出来的卷通常是只读的，想改里面的结构还是得先拷到本地；
4. 遇到非苹果原生文件系统时，系统可能直接弹出无法读取的提示。

## 终端命令能做，但参数容易记混

常用的 `tar` 选项：

```bash
tar -xzvf package.tar.gz
tar -xJvf package.tar.xz
tar -xjvf package.tar.bz2
```

好消息是较新版本的 `tar` 在解压时一般会自动识别压缩格式，直接 `tar -xf` 就行；但碰到 `.cab`、`.deb`、`.rpm`、`.iso` 等非 tar 容器，`tar` 就派不上用场了，还得另装 `ar`、`cpio` 或 `p7zip` / `7z` 逐层拆解。

## 用 ZipGo 把镜像和安装包当普通归档处理

**ZipGo** 把 30 多种常见与专业归档格式统一收到了 Finder 右键菜单里，不需要先挂载磁盘。

### 常见支持格式

- **镜像文件**：`.iso`、`.img`、`.dmg`（直接解出内部目录，不挂虚拟盘）
- **Unix / Linux 归档**：`.tar`、`.tar.gz`、`.tgz`、`.tar.bz2`、`.tbz2`、`.tar.xz`、`.txz`、`.tar.lzma`（一次解到底）
- **Linux 软件包**：`.deb`、`.rpm`
- **Windows 相关格式**：`.cab`、`.wim`、`.vhd`
- **高压缩格式**：`.7z`、`.rar`（含 RAR5）、`.arj`、`.lzh` 等

### 操作与预览

选中文件右键选择 **使用 ZipGo 解压**（或解压到同名文件夹），桌面不会多出磁盘图标，用完直接删文件夹即可。

如果文件很大（比如 8GB 的系统镜像），只是想确认里面有没有某个 `.conf` 文件，可以右键选 **预览压缩包**，直接浏览内部目录树，按需只把那一个文件拖出来，省空间也省时间。

## 几种做法对比

| 格式 | macOS 原生行为 | 终端命令行 | ZipGo 右键 |
| :--- | :--- | :--- | :--- |
| `.iso` | 挂载虚拟磁盘 | `hdiutil attach` | 直接解压为文件夹 |
| `.tar.xz` | 通常需双击两次 | `tar -xf` / `tar -xJvf` | 一次解压到底 |
| `.deb` / `.rpm` | 无法直接解压 | 需配合 `ar` / `cpio` | 直接提取内部载荷 |
| `.dmg` | 必须挂载，偶尔推出失败 | `hdiutil attach` | 免挂载直接解压 |
| 预览内容 | 不支持 | `tar -tf`（纯文本） | 可视化目录树预览 |

## 实用备注

如果你平时主要在终端工作，装一个 Homebrew 版的 `unar` 或 `7z` 再配 `tar -xf`，免费而且足够可靠；如果你更习惯在 Finder 里直接浏览、先预览再挑个别文件拖出来，或者不想老跟“磁盘正在使用中”较劲，ZipGo 这类图形化右键工具会顺手一些。
