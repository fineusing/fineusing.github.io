---
layout: ../../../layouts/BlogPostLayout.astro
title: "Mac 打包发给 Windows：如何去掉 __MACOSX 和 .DS_Store 文件"
date: "2026-10-19"
description: "用 Mac 自带压缩发给 Windows 同事，对方解压总会多出 __MACOSX 文件夹和 ._ 开头的文件？本文解释原因，并对比终端 zip -r -X 与 ZipGo 右键压缩的做法。"
tags: ["ZipGo", "macOS", "Windows", "办公效率", "Finder"]
product: "ZipGo"
locale: "cn"
---

用 Mac 做设计、文档交付或外包对接，只要对方用的是 Windows，大概率碰到过这个反馈：你在 Finder 里右键“压缩”打好包发过去，对方在 Windows 上解压完截图问你：

> 为什么每个文件前面都多了一个 `._` 开头的 1KB 文件，还有个叫 `__MACOSX` 的文件夹？

原本很干净的目录，在 Windows 资源管理器里会变成这样：

```text
交付材料/
├── __MACOSX/
│   ├── ._方案终稿.pdf
│   ├── ._设计效果图.png
│   └── ._项目预算表.xlsx
├── .DS_Store
├── 方案终稿.pdf
├── 设计效果图.png
└── 项目预算表.xlsx
```

对方如果不小心双击了 `._方案终稿.pdf`，还会弹出“文件已损坏或无法打开”。这里说明一下这些文件是怎么来的，以及怎么在 Mac 上打干净的跨平台压缩包。

## 为什么 Mac 会塞进 `__MACOSX` 和 `._` 文件

这不是系统 Bug，而是苹果文件系统元数据和标准 ZIP 格式之间的历史兼容机制：

1. **扩展属性（Extended Attributes）**：macOS 上的文件除了正文数据（Data Fork），还会挂着颜色标签、Finder 视图偏好、下载隔离标记（`com.apple.quarantine`）等扩展元数据。
2. **AppleDouble 拆分**：通用 ZIP 格式没有原生槽位存放这些苹果元数据，所以 macOS 自带压缩会采用 AppleDouble 方式，额外生成一个同名的 `._` 伴随文件，统一塞进 `__MACOSX` 目录里。在 Mac 上解压时系统会自动读回来并隐藏掉；在 Windows 上解压就会原样露出来。
3. **`.DS_Store`**：Finder 打开过某个目录后，往往会留一个记录图标排列和窗口尺寸的隐藏文件 `.DS_Store`，自带压缩也会一并收进去。

## 终端里的免费做法：`dot_clean` 和 `zip -r -X`

如果你不嫌敲命令，macOS 自带的 Terminal 就能解决：

```bash
# 可选：先清理目录下的 AppleDouble 残余文件
dot_clean /path/to/folder

# 忽略扩展属性(-X)，并排除 .DS_Store 和 __MACOSX
cd /path/to/folder
zip -r -X deliverables.zip . -x "*.DS_Store" -x "__MACOSX*" -x "*/.*"
```

`-X` 用来跳过扩展属性，`-x` 用来排除指定路径模式。

不过这种方式在日常协作里有两个小问题：

- 含空格或中文路径容易敲错，而且漏写 `-X` 或者没先 `cd` 进去，目录结构和隐藏文件就会不符合预期；
- 系统自带 `zip -e` 使用的是传统的 ZipCrypto 弱加密算法，不适合传敏感材料，也不原生支持方便邮件发送的分卷切片。

## 用 ZipGo 右键直接打包

如果不方便每次开终端，**ZipGo** 把过滤规则直接做进了 Finder 右键菜单：

1. 在 Finder 里选中要发送的文件或文件夹，点右键；
2. 选择 **使用 ZipGo 压缩**；
3. 打包时默认自动排除各层级的 `.DS_Store`，不生成 `._` 伴随文件和 `__MACOSX` 目录。

Windows 端用系统自带解压、7-Zip 或 WinRAR 打开后，看到的就是干净的原始文件列表：

```text
交付材料/
├── 方案终稿.pdf
├── 设计效果图.png
└── 项目预算表.xlsx
```

## 三种方式简单对比

| 维度 | macOS 自带右键压缩 | 终端 `zip -r -X` | ZipGo 右键压缩 |
| :--- | :--- | :--- | :--- |
| 剔除 `__MACOSX` | 不剔除 | 加 `-X` 和 `-x` 可剔除 | 默认自动剔除 |
| 剔除 `.DS_Store` | 不剔除 | 加 `-x` 规则可剔除 | 默认自动过滤 |
| 操作方式 | 右键点击 | 终端命令 | Finder 右键 |
| 加密方式 | 不支持密码 | 自带 `-e` 仅弱加密 | 支持 AES-256 |
| 分卷压缩 | 不支持 | 需搭配 `split` | 内置 25MB 等分卷选项 |

## 实用备注

如果你是开发者、平时终端一直开着，而且只做普通无加密压缩，给 shell 配个 `alias` 或函数包一层 `zip -r -X` 就够用了，不需要装新工具。如果团队里有不碰命令行的同事，或者经常需要打带 AES-256 密码、分卷发送的对外交付包，用右键工具会更不容易出错。
