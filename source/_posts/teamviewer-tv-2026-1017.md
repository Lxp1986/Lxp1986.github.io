---
title: TeamViewer 今天挂了 CVSS 10.0 的 TV-2026-1017，我对照官方表抄了一遍，桌面端是 15.84.7，这台机没装客户端
date: 2026-12-07 23:20:00
updated: 2026-12-07 23:20:00
permalink: posts/2026/12/07/teamviewer-tv-2026-1017/
categories:
  - 开发运维
tags:
  - TeamViewer
  - 安全
  - 远程桌面
  - 软件
  - 资讯
description: TeamViewer 官方公告 TV-2026-1017（CVE-2026-125690）今晚复核：Issue/Last Update 均为 Dec 7, 2026，CVSS 10.0。桌面端修复版 15.84.7；移动与旧分支按平台分列。服务端临时只允许旧伙伴连接，官方写明不能替代更新。本机未装客户端，只做官方页对照，未复现。
cover: /img/teamviewer-tv-2026-1017-cover.png
---

今晚打开 [TeamViewer 的 TV-2026-1017](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/)，想确认它是不是还挂着。Issue Date、Last Update 都写 Dec 7, 2026，CVE 是 CVE-2026-125690，CVSS 3.1 给到 10.0。[公告列表](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/) 顶上也是这一条。我刷新过一次，日期没变。BleepingComputer 和 The Hacker News 同日有稿，版本号我不跟媒体抄。

官方自己说的就几句：赏金项目报上来；利用成功可经网络在受影响设备上执行代码；发布时没有被利用的迹象；技术细节先扣着，等用户有机会升级再补。产品范围写 Remote、Tensor、ONE。第 5 节单独点了不受影响的：DEX、Frontline、Engage。

边界说死：我没有复现，没有猜被扣下的技术细节。这台 Debian 13 上也没装 TeamViewer——`which`、`dpkg`、`/opt/teamviewer` 都是空的——所以连本机版本号都核不了。

![示意图：TV-2026-1017 今晚仍在线，桌面端修到 15.84.7，服务端临时挡新连接](/img/teamviewer-tv-2026-1017-cover.png)

<small>示意图，按今晚抓取的官方公告整理，不是官方后台截图。</small>

桌面那一栏最好记：Full Client、Host、Quick Support 在 Windows / Linux / macOS 上都是 15.84.7。Portable 和 Windows ARM Client 也是这个号，但平台只写 Windows。手机别套——Quick Support Android 15.84.325、iOS 15.84.419，Host Android 15.84.326。Assist AR 那些我放进下面示意图了。

旧分支更容易抄串。Windows 7 / 8 走 15.64.12。14.7 三端 14.7.48883。13.2 三个平台三个号：Windows 13.2.36233，Linux 13.2.154025，macOS 13.2.154024。我第一次把 Linux 那行当成 macOS，又对了一遍才改过来。

临时措施官方写得很直：未升级设备只接受曾经成功连通过的伙伴，新连接要等升完；同时又写明这不能替代安全更新。升不了就先停应用和服务。熟悉的支持伙伴可能还能连上，别误以为已经打过补丁。

有装的人打开 About，对照官方表那一行就行。

![示意图：今晚对照的修复版本摘抄](/img/teamviewer-tv-2026-1017-versions.png)

<small>示意图，数字以今晚抓取的 Fixed versions 表为准。</small>

写到这儿能敲定的就这些：公告今晚还在；桌面主流线 15.84.7；旧分支别抄错行；服务端临时挡板不能当补丁。后面他们补技术细节或改表，再另写。
