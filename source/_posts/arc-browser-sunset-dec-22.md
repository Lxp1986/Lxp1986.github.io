---
title: Arc 浏览器 12 月 22 日停用：申请账号数据副本的最后一天是 12 月 15 日
date: 2026-12-14 23:20:00
updated: 2026-12-14 23:20:00
permalink: posts/2026/12/14/arc-browser-sunset-dec-22/
categories:
  - 开发运维
tags:
  - 苹果
  - macOS
  - Arc
  - 浏览器
  - 资讯
description: Arc 帮助中心写明 macOS 和 Windows 版 Arc 在 2026-12-22 停用；向官方申请 Arc 账号个人数据副本或要求删除的最后一天是 2026-12-15。本文对照帮助中心时间线、FAQ、导出说明和迁移说明，记下数据副本不含本机历史和密码、导出文件是链接清单、Easels 与 Boosts 的处理，以及两篇帮助文章对嵌套文件夹的说法不一致。本机是 Debian，未安装 Arc 或 Dia。
cover: /img/arc-browser-sunset-dec-22-cover.png
---

晚上翻 MacRumors 的十二月归档，看到今天 3:32 am PST 那条 Arc Browser for Mac Will Stop Working on December 22。22 号还有八天，不算特别急。点进 Arc 帮助中心的时间线，才注意到 15 号那行是加粗的：Last day to request a copy of personal data related to your Arc account or ask us to delete it。明天。

我这台是 Debian，没装过 Arc，导出按钮长什么样我不知道，下面记的都是帮助中心几页上的原文。

![Arc 帮助中心「Arc Sunset: Key Dates and What to Expect」页面截图，右侧列出关键日期](/img/arc-browser-sunset-dec-22-cover.png)

<small>截图来源：Arc 帮助中心 Arc Sunset: Key Dates and What to Expect，2026-12-14 晚截取，左右两段拼在一张图里。</small>

时间线从 10 月 22 日开始，那天宣布停用，也从那天起不能注册新账号。11 月 23 日轮到手机上的 Arc Search，AI 功能关掉，不能登录和同步，但还能当浏览器用；桌面版同一天开始弹提醒。FAQ 里补了一个时间线没写的：桌面版 Arc Max 那几个 AI 功能 12 月 3 日关了，命令栏的 ChatGPT 留到最后。

22 号那天，macOS 和 Windows 的 Arc 停止工作，登不进去，账号全部停用，服务关掉。停用后 30 天内删掉账号相关的个人数据，之后官方说他们也取不回来了。Android 的 Arc Search 当天下架，装了的还能开；iOS 的继续能用。

15 号那份副本，我一开始以为就是把标签页打包给你。原文不是这么说的：

> A copy includes your account details, like your name, email address and when you joined, and a record of how you've used Arc. It doesn't include browsing data stored on your device, like your history or passwords, because we don't have access to it.

姓名、邮箱、注册时间，加一份使用记录。历史和密码不在里面，官方说他们拿不到。这两样要留，得 22 号前导进 Dia。他们还说为了留出处理时间，申请最好 15 号前提交。

不想用 Dia 的，可以自己导出。[导出说明](https://resources.arc.net/hc/en-us/articles/25583851606039-How-Do-I-Export-My-Data-from-Arc)写 macOS 走菜单栏 Arc > Settings，进 Advanced，点 Export Data。Windows 按 Ctrl + , 开设置，在 Advanced 里找 Export Spaces and tabs。出来一个 Arc Data Export.md，每个 Space 一段，Favorites、固定标签、文件夹都是链接。

麻烦在后面这句：Your export is a list of links rather than a bookmarks file, so you'll add the links to your new browser yourself. 不是书签文件，换浏览器得自己一条条收。只要一个文件夹的话，侧栏右键 Copy All Links 就够了。

Easels 单独算。它们存在账号里，22 号后拿不到，也不会进 Dia。macOS 1.171.0 以后按 Command + Shift + L 开库，Easels 页有 Export All Easels，存成 ZIP。Windows 版没有 Easels。Boosts 更干脆，原文就一个 No，导不出，也不进 Dia。

![Arc 帮助中心「How Do I Export My Data from Arc?」页面截图，右侧是 macOS 和 Windows 的导出步骤](/img/arc-browser-sunset-dec-22-export.png)

<small>截图来源：Arc 帮助中心 How Do I Export My Data from Arc?，2026-12-14 晚截取，左右两段拼在一张图里。</small>

打算换 Dia 的，官方说 Spaces、Favorites、固定标签、文件夹、书签、历史、密码、扩展都能带过去，Spaces 在那边叫 Profiles。Dia 要另开账号，邮箱可以一样。导入是一次性的，之后 Arc 里再改不会同步。

翻到文件夹这里我停了一下。「Move from Arc to Dia」写的是 Folders inside other folders become their own Tab Groups, since Dia doesn't nest Tab Groups. FAQ 的对照表却写 Folders inside other folders stay nested, up to seven levels deep. 一个说拆开，一个说保留到七层。我手上没 Dia，没法替它们判，套了文件夹的人导入完自己看一眼吧。

macOS 发布记录最新一条是 12 月 10 日的 1.177.0，Chromium 升到 159.0.8154.59，只修安全问题，结尾照例提醒 Arc wraps up on December 22, 2026。

几篇帮助文章更新在 12 月 3 日到 10 日之间，跟 MacRumors 今天写的对得上。日期都没标时区，我就按日期记。
