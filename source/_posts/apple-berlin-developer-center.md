---
title: 我想确认柏林是不是真开了欧洲首个 Apple Developer Center，打开英国新闻室还是 12 月 8 日那篇
date: 2026-12-10 23:20:00
updated: 2026-12-10 23:20:00
permalink: posts/2026/12/10/apple-berlin-developer-center/
categories:
  - 开发运维
tags:
  - 苹果
  - Developer Center
  - 柏林
  - 分享
description: 今晚先打开美国 Newsroom archive，December 2026 里没有 Berlin。英国新闻室同题仍在，JSON-LD datePublished 写 2026-12-08Z；德文页也是 200。美国同路径 404。developer releases 仍是 27.3 RC。未登录、未预约 labs。
cover: /img/apple-berlin-developer-center-cover.png
---

我差一点就写「柏林那条没发」。先翻的是[美国 Newsroom archive](https://www.apple.com/newsroom/archive/)，December 2026 只剩 Arcade 的 Sneaky Sasquatch 和 App Store Awards。Berlin、Grenoble 都不在。美国站把同一串路径拼上去，直接 404。

换到[英国新闻室](https://www.apple.com/uk/newsroom/2026/12/apple-opens-first-european-developer-center-in-berlin/)才对上。抬头 08 December 2026。`datePublished` 是 `2026-12-08Z`，`dateModified` 跑到 `2026-12-09T09:01:01Z`。[德文页](https://www.apple.com/de/newsroom/2026/12/apple-opens-first-european-developer-center-in-berlin/)同样 200，发布日落在同一天，修改时间停在 `2026-12-08T15:04:26Z`。区域稿和全球 archive 不是一张表，这回又踩一次。

正文就写今天在柏林开了 Europe’s first Apple Developer Center，落点 Mitte。后面那句名录我对着原文核：Bengaluru、Cupertino、Shanghai、Singapore，土耳其写 next year。署名是 John Ternus。我没去现场，也没进门。

![示意图：柏林 Developer Center 开业核对边界](/img/apple-berlin-developer-center-cover.png)

<small>示意图，按今晚抓取的 Apple 英国/德国新闻室整理，不是门店实拍，也没有商标 Logo。</small>

后半页数字多，我只记会回头查的几条。德国员工写超过 4,700，巴伐利亚超过 2,500；2021 年慕尼黑那笔 European Silicon Design Centre 投资写 €2 billion；Seidlstrasse 新设施超过 42,000 平方米。电力写跟 EnBW 买 He Dreiht 海上风电 100 megawatts，还有 ib vogt 在 Brandenburg 的光伏。合同原文我没有，数字以新闻稿为准。Swift Student Challenge 2027 提交写 February 8，顺手看见，没报名。

![示意图：今晚核对到的页面状态与未做事项](/img/apple-berlin-developer-center-checks.png)

<small>示意图，页面状态以 2026-12-10 晚 curl 结果为准。</small>

开发者那边我又打开了 [releases](https://developer.apple.com/news/releases/)。顶上仍是 12 月 7 日那串 RC：Xcode 27.3 RC (27C47)、iOS 27.3 RC (24C65)、macOS 27.3 RC (26C60)。非 RC 的正式条今晚没有。谁说下周公测，我这边写不进正文。

这台 Debian 能做的到此为止。没登录 Apple Developer，没预约 labs。美国 archive 以后要是补上柏林链接，以当时页面为准。
