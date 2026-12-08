---
title: 我想确认 Gnosis Pay 是不是真按正式通知停卡，打开页面还是 12 月 20 日 23:59 UTC 那句
date: 2026-12-08 23:09:12
updated: 2026-12-08 23:09:12
permalink: posts/2026/12/08/gnosis-pay-dec-20-prepare/
categories:
  - 开发运维
tags:
  - U卡
  - Gnosis Pay
  - 加密
  - 教程
description: 2026-12-08 晚核对 Gnosis Pay 正式通知：消费卡与 web app（提现除外）仍写 2026-12-20 23:59 UTC 停用；对照 How to prepare 公开清单。本机无登录态，只做官方页核对。旁线提及 1inch Card FAQ 建议最晚 12-18。只写事实与风险，不是投资建议。
cover: /img/gnosis-pay-dec-20-prepare-cover.png
---

今晚打开 [Gnosis Pay 正式通知](https://help.gnosispay.com/articles/1452055581-formal-notice-closure-of-the-gnosis-pay-web-app-and-card-21-september-2026)，想确认停卡那句还在不在。HTTP 200，开头仍写卡和 web app 停在 2026-12-20 23:59 UTC。换到 Asia/Shanghai 是 12 月 21 日 07:59，离今晚大约 12 天。通知日期写 2026-09-21。

[How to prepare](https://help.gnosispay.com/articles/9540714906-how-to-prepare) 角上 Last updated 8 days ago。[What stops and what continues](https://help.gnosispay.com/articles/3101071374-what-stops-and-what-continues) 也对得上。这台 Debian 没有登录态，web app 按钮一个点不了——下面只对照公开页，没迁卡，没提现。

![示意图：Gnosis Pay 停卡窗口与今晚核对到的边界](/img/gnosis-pay-dec-20-prepare-cover.png)

<small>示意图，按 2026-12-08 晚抓取的官方帮助中心整理，不是官方后台截图。</small>

日期表我差点看岔。先扫到 2027-06-18，当成停卡日，再读才发现那是普通持卡支持结束。真正停卡、web app（提现除外）关，都是 12-20 同一个 23:59 UTC。退款、争议、chargeback 支持写到 2028-06-12 23:59 UTC。发卡方是 Monavate——英国 Monavate Ltd，欧洲 UAB Monavate。Gnosis Pay 以技术服务和项目方身份发通知。

钱这块官方写得直。Safe 自托管，资产还是你的。提现页在卡停之后仍留着；通知也劝你在 12 月 20 日前先确认，离开他们的页面还能摸到 Safe。订阅和连续扣款到期后会失败，他们说没法帮你迁到新卡。交易历史只能在 web app 关掉前自己看；通知还要求导出，并记下卡号后四位和到期日。

想继续刷卡，How to prepare 把迁到 partner app 写成最省事的一条。不迁也行，卡照样停。控制 Safe 的钱包能不能打开、助记词还在不在，这一项写得很绝：事后没人救得了。加第二个 owner 是可选项，路径 Account → Account details → Edit → Add address，确认大概三分钟，期间卡短暂受限；任意 owner 都有完整控制权，这是取舍。

有 EUR IBAN 的话，看工资或代付是不是还打进来。IBAN 本身不停，钱进闲置钱包才容易忘。导出按钮在主页，叫 Download Card Transactions。未结争议、退款、对不上的 cashback，趁页面还活着提更省事。

![示意图：How to prepare 官方六步摘抄](/img/gnosis-pay-dec-20-prepare-checklist.png)

<small>示意图，顺序以今晚打开的 How to prepare 为准；本机无法代点按钮。</small>

同月收摊的还有 [1inch Card FAQ](https://help.1inch.com/en/articles/17662416-1inch-card-faq)：页面写 October 20, 2026，建议最晚 18 December 2026 提出或花掉余额，并写明具体停用日由发卡方和提供方定，1inch 不能保证。那是旁线。

写到这儿能敲定的就这些：正式通知今晚还在；硬截止仍是 12-20 23:59 UTC；How to prepare 的公开清单能对上。这不是投资建议。后面官方改字，再另写。
