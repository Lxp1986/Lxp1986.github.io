---
title: 我想确认 Cloudflare 是不是把 cf 标成 1.0 了，打开 changelog 还是 December 8 那句 generally available
date: 2026-12-09 23:20:00
updated: 2026-12-09 23:20:00
permalink: posts/2026/12/09/cloudflare-cf-cli-1-0/
categories:
  - 开发运维
tags:
  - Cloudflare
  - CLI
  - Workers
  - 软件
  - 资讯
description: Cloudflare changelog 写 December 8, 2026：cf 1.0 generally available。今晚 Debian 临时目录 npm 装到 1.0.0（npm 登记 2026-12-08 19:07 UTC），cf --version 与 cli search 跑通；未登录、未部署、未迁 Wrangler。
cover: /img/cloudflare-cf-cli-1-0-cover.png
---

今晚打开 [Cloudflare 的 cf 1.0 changelog](https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/)，想确认 generally available 那句还在不在。顶上日期 December 8, 2026，标题就是那句。它把 cf 写成所有 Cloudflare 项目的 recommended default CLI，新旧都行。我刷新过一次，日期没变。

npm 登记时间我差点按本地午夜算。`npm view cf version` 回 1.0.0，时间戳 2026-12-08 19:07 UTC，换 Asia/Singapore 是 12-09 03:07。changelog 仍按 12-08 记，不是两个版本号。

这台 Debian PATH 里没有 wrangler。临时目录 `npm install cf@1.0.0`，本地二进制 `cf --version` 也是 1.0.0。没登录，没塞账号 ID，也没对线上 Worker 动手。

![示意图：cf 1.0 GA 今晚核对到的版本与边界](/img/cloudflare-cf-cli-1-0-cover.png)

<small>示意图，按今晚抓取的官方 changelog 与本机命令输出整理，不是 Cloudflare 后台截图。</small>

正文里我只抠了自己会碰到的。命令从 API schema 生成，条数写 2,900 多；stdout 走 JSON，提示走 stderr。配置主线推 `cloudflare.config.ts`。构建默认 Vite + Rolldown；不走 Vite 的旧 Worker 仍可用原来的 bundler。已有 Wrangler 项目，官方写先 `cf migrate --dry-run`，再 `cf migrate`。CI 那边是 `cf build` 一次，后面 `cf deploy --prebuilt` 吃 `.cloudflare/output/v1/`。

本机只多跑了不需要登录的几条。`cf cli search "create a DNS record"` 顶上第一条是 `cf dns records create`；`cf schema dns records create` 回 POST `/zones/{zone_id}/dns_records`；`cf docs search "proxy a DNS record"` 也能吐文档链接。登录、部署、迁配置我都没碰。

从 RC 升上来更容易抄串。部署类命令会在 `CLOUDFLARE_ACCOUNT_ID` 和 Build Output 里的 accountId 对不上时先失败；`cf update` 改名 `cf self-update`；`cf init workers` 删了，直接 `cf init`；`cf dns records batch` 变成 `cf dns records bulk-apply`。我第一次还在找 `cf update`，对着 changelog 才改口。完整清单以那篇为准，没逐条复测。

![示意图：本机跑通的核对项与未做的边界](/img/cloudflare-cf-cli-1-0-checks.png)

<small>示意图，命令输出以今晚临时目录安装的 cf 1.0.0 为准。</small>

官方装法写 `npm install --global cf@latest`，有 RC 的可以 `cf self-update`。我这边只在临时目录核对，没改成全局默认。

写到这儿能敲定的就这些：changelog 仍写 12-08 GA；npm 与本机二进制都是 1.0.0；不登录也能跑 cli search / schema / docs search。后面他们改默认路径或再发补丁，再另写。
