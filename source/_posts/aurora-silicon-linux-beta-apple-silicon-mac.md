---
title: Aurora Silicon 开放 Apple 芯片 Mac 的 Linux 公开 beta，设备支持页上 M6 iMac 仍标着实验性
date: 2026-12-23 23:30:00
updated: 2026-12-23 23:30:00
permalink: posts/2026/12/23/aurora-silicon-linux-beta-apple-silicon-mac/
categories:
  - 开发运维
tags:
  - Apple
  - Mac
  - Linux
  - Aurora Silicon
  - 资讯
description: "Aurora Silicon 于 2026 年 12 月 22 日发布 The Aurora Beta is here，Apple 芯片 Mac 的 Linux 公开 beta 开放下载，范围是 M1 到 M6 的大多数 Mac 和 A18 Pro 的 MacBook Neo。安装器 Aurora Installer 0.2.0 Beta 3 发布于 2026-12-22T05:53:50Z（北京时间 22 日 13:53），dmg 的 sha256 与 Release 所写一致。设备支持页列出 61 款机型，Installer tested 的 29 款里 M1、M2 占 22 款；M6 iMac 标 Experimental, untested。公告写需要 macOS 27.2 或更新，下载文档写安装器需要 macOS 15 或更新。"
cover: /img/aurora-silicon-linux-beta-mac-cover.png
---

MacRumors 22 号早上 7:15（太平洋时间）发了条 [New Linux Beta Supports MacBook Neo and M6 Macs](https://www.macrumors.com/2026/12/22/linux-beta-supports-macbook-neo-and-m6/)。MacBook Neo 用的是 A18 Pro，之前没怎么听说能装 Linux，我就顺着去翻了 Aurora Silicon 自己的公告 [The Aurora Beta is here](https://aurorasilicon.org/blog/aurora-beta/)，日期也是 12 月 22 日。

在 Apple 芯片 Mac 上跑 Linux，以前主要是 Asahi Linux 在做，M1、M2 支持得比较好，往后几代一直慢。Aurora 页面底下写着 Built on Asahi Linux，公告最后也谢了 Asahi。它这次说的范围是 M1 到 M6 的大多数 Mac，加上 MacBook Neo，Linux 装在 macOS 旁边，开机按住电源键挑系统。

先交代一句：我这边没有 Apple 芯片的 Mac，这台是 Debian，那个 dmg 装不了。下面全是对着官方页面读出来的。

![Aurora Silicon 博客《The Aurora Beta is here》页面截图](/img/aurora-silicon-linux-beta-mac-cover.png)

<small>截图来源：aurorasilicon.org/blog/aurora-beta/，2026-12-23 晚截取。</small>

公告里的下载指向 GitHub 的 [Aurora Installer 0.2.0 Beta 3](https://github.com/aurora-silicon/aurora-installer/releases/tag/v0.2.0-beta.3)，发布时间 2026-12-22T05:53:50Z，北京时间 22 日 13:53。往前翻，12 月 19 日的 Beta 1、21 日的 Beta 2 和 Beta 2.1 都挂着 Pre-release，Beta 3 没挂。

![GitHub 上 Aurora Installer 0.2.0 Beta 3 的 Release 页面截图](/img/aurora-silicon-linux-beta-mac-installer-beta3.png)

<small>截图来源：github.com/aurora-silicon/aurora-installer/releases/tag/v0.2.0-beta.3，2026-12-23 晚截取。</small>

我把 `Aurora-Installer-0.2.0.dmg` 下了下来，sha256 算出来是 `0890c1cd5e80b1e05346dba119e0ecf5ce81442c2f29788285e6225ea7b195d3`，跟 Release 上写的一致。也就能核到这儿。

Beta 3 说明里讲，各发行版统一到同一个 7.3 内核和 speakerguardd v2 扬声器保护，Ubuntu 26.04 版进了 Beta 通道。能选 Omarchy（Hyprland）；Fedora、Arch Linux ARM、Debian、NixOS 各有 GNOME、KDE Plasma、minimal；Ubuntu 版有 GNOME 和 minimal。

有一处两页对不上。公告「Your Mac」写 You need macOS 27.2 or later，[下载文档](https://aurorasilicon.org/docs/download/)写的是 The installer needs macOS 15 or later，后面补了一句，固件比这个版本需要的旧时，安装器会先让你更新 macOS。看着像一个说装 Linux 要的固件，一个说安装器本身能在哪个 macOS 上打开，官方没把两句放一起讲。

## 设备支持页比公告标题冷静

公告让大家先查 hardware validation board，就是 [Device support](https://aurorasilicon.org/devices/)。今晚看，MacBook Neo 标 Installer tested，31 working、3 partial。partial 里有外接显示器，还有光线追踪，那条注明 mesh shaders 能用，Vulkan ray tracing 不能用。

![Aurora 设备支持页上 MacBook Neo 的状态截图](/img/aurora-silicon-linux-beta-mac-neo-devices.png)

<small>截图来源：aurorasilicon.org/devices/?device=j700，2026-12-23 晚截取。</small>

M6 的三款差得挺多。M6 Mac mini 测过安装器，27 项正常。14 英寸 M6 MacBook Pro 是 Installer untested，27 working、4 partial、7 not recorded。24 英寸 M6 iMac 更直接，Experimental, untested，5 项正常，24 项 not recorded。

页面上一共列了 61 款机型，我数了数，Installer tested 的 29 款，M1 和 M2 就占了 22 款。M3 那 12 款全是 Installer untested；M5 的 10 款里，只有 13 英寸 M5 MacBook Air 测过安装器。「M1 到 M6」说的是能跑的范围，至于装完顺不顺手，得看具体哪一款。

## 睡眠和耳机孔

Beta 3 发布说明的已知问题很长，[Troubleshooting](https://aurorasilicon.org/docs/troubleshooting/) 只挑了几条写绕法。

公告说大多数 Mac 已经能真正深度睡眠，Neo 合盖大约 0.05 W。已知问题里又写着 M4 Mac mini 深度睡眠可能重启，浅睡眠醒不过来，建议先关掉自动休眠；14 和 16 英寸 M1 Pro MacBook Pro 合盖深度睡眠可能重启，办法是换成浅睡眠：`echo s2idle | sudo tee /sys/power/mem_sleep`。

耳机孔那条有点烦。插过耳机以后，自带扬声器可能一直不出声，重启也一样；GNOME 里一边放声音一边手动切到耳机，还可能崩回登录界面。说明说各发行版现在的更新已经修了，新装完也要先更新再重启一次。

装机时还有个吓人的情况：有人装完，Mac 没关机反而重启，跳出「macOS needs to be reinstalled」。官方说没坏东西，是新系统还没设置好，别重装别抹掉，长按电源键关掉，再长按进启动选项，选 Aurora。

已经装了 Asahi 或 Gravity Linux 的不用重装，下载文档给的迁移命令是 `curl -fsSL https://aurorasilicon.org/upgrade.sh | sh`，想先看看会改什么就加 `--dry-run`。同一页写着 Aurora 对 Fedora 44 的支持 12 月 22 日结束，还在用 Fedora 44 的要升到 45。

公告里自己说这是 beta，会有 bug、偶发回退，少数情况下 Mac 可能启动不了 Linux。对着设备页和已知问题看下来，想尝鲜的最好先找到自己那款机型那一行。

来源：[Aurora Silicon 博客 The Aurora Beta is here](https://aurorasilicon.org/blog/aurora-beta/)、[Aurora Installer 0.2.0 Beta 3 Release](https://github.com/aurora-silicon/aurora-installer/releases/tag/v0.2.0-beta.3)、[Aurora 设备支持页](https://aurorasilicon.org/devices/)、[Aurora 下载文档](https://aurorasilicon.org/docs/download/)、[Aurora 故障排查文档](https://aurorasilicon.org/docs/troubleshooting/)、[MacRumors 报道](https://www.macrumors.com/2026/12/22/linux-beta-supports-macbook-neo-and-m6/)。
