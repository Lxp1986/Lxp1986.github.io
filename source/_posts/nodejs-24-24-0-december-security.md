---
title: Node.js 12-09 安全包侧装记录：24.24.0 校验过了，PATH 里还是 24.22.3
date: 2026-12-13 23:20:00
updated: 2026-12-13 23:20:00
permalink: posts/2026/12/13/nodejs-24-24-0-december-security/
categories:
  - 开发运维
tags:
  - Node.js
  - 安全
  - Linux
  - VPS
  - 教程
description: Node.js 项目于 2026-12-09 发布安全更新，24.x 对应版本是 24.24.0。这台 Debian 系统 Node 仍是 24.22.3。我从官网下载 linux-x64 tar.gz，按 SHASUMS256.txt 校验后解到 ~/opt，未覆盖 /usr/local/bin/node。下文按官方 Impact 转述，没有复现漏洞。
cover: /img/nodejs-24-24-0-december-security-cover.png
---

这台 Debian 上 `/usr/local/bin/node -v` 打出来仍是 **v24.22.3**。官网 [12 月 9 日那篇安全公告](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)我今晚重新打开，HTTP 200，下载区列的补丁是 **v22.24.0 / v24.24.0 / v26.15.0**，最高严重级别写 HIGH。

[24.24.0 发布页](https://nodejs.org/en/blog/release/v24.24.0)写着 2026-12-09, Version 24.24.0 'Krypton' (LTS)，开篇就一句 This is a security release。Notable Changes 第一条是 CVE-2026-143941，标 High。

漏洞我没有复现。系统那份 node 也没替换。只是把官方 linux-x64 包解到 `~/opt`，看版本和内嵌 OpenSSL 对不对得上。

![示意图：系统 24.22.3，侧装安全版 24.24.0](/img/nodejs-24-24-0-december-security-cover.png)

<small>示意图，按官方安全公告与本机侧装核对整理，不是安装向导截图。</small>

## 公告里几条 High，按官方原意记

完整条目在安全公告页。下面不写复现，只记标题和 Impact 的意思。

**CVE-2026-143941**：HTTP/2 的 `respondWithFD()`，文件读还在飞、流被复位时可能 use-after-free，未认证客户端能把服务器打崩。**CVE-2026-143942**：TLS 客户端重协商换成不受信证书后，`authorized` 仍可能是 true。**CVE-2026-143943**：`[::1]` 这种带方括号的 IPv6 字面量会跳过 IP SAN，DNS 名证书可能冒充 IPv6 端点；公告写这是 CVE-2026-106072 修漏了。**CVE-2026-143948**：PEM 公钥带着 `Proc-Type` / `DEK-Info`，OpenSSL 会去要口令，事件循环卡住。

Medium 还有一长串，发布页都点过名；另有一条 Permission Model 相关的 Low。官方写 22.x、24.x、26.x 都在影响面里。我这台只跑 24。

## 解包：先撞上没装 xz

官网同时提供 `.tar.xz` 和 `.tar.gz`。我先下了 xz，结果本机没有 `xz` 命令，`tar` 直接 `Cannot exec`。改下 gz 就好了：

```
https://nodejs.org/dist/v24.24.0/node-v24.24.0-linux-x64.tar.gz
https://nodejs.org/dist/v24.24.0/SHASUMS256.txt
```

清单里对应行：

```
dde10a3a9dc4b3a942ecd0aef322dd9ed3ad869eebe7988cfba8101efd6ea937  node-v24.24.0-linux-x64.tar.gz
```

`sha256sum -c` 回 OK。解到 `~/opt/node-v24.24.0`：

```
/usr/local/bin/node -v
v24.22.3

~/opt/node-v24.24.0/bin/node -v
v24.24.0
```

OpenSSL 号也不一样：

```
/usr/local/bin/node -p 'process.versions.openssl'
3.5.9

~/opt/node-v24.24.0/bin/node -p 'process.versions.openssl'
3.5.10
```

侧装的 `npm -v` 是 11.21.3，PATH 里那份还是 11.21.1。`type -a node` 只有 `/usr/local/bin/node`，系统二进制还在原处。

![示意图：校验 OK、版本与 OpenSSL 对照](/img/nodejs-24-24-0-december-security-checks.png)

<small>示意图，命令输出以今晚侧装目录里的 node 24.24.0 为准。</small>

## 做了 / 没做

做了：读安全公告和 24.24.0 发布页；下载 tar.gz 与 SHASUMS256；校验；解到家目录；对 `node -v`、`process.versions.openssl`、侧装 npm。

没做：复现 CVE；覆盖 `/usr/local/bin/node`；改全局 PATH；把线上进程切过去；专门测 HTTP/2 或 TLS。日常要用的话，把 `~/opt/node-v24.24.0/bin` 提前加进自己的 PATH，或者等包管理器跟上。

对得上的事实就这些：公告日期 12-09；24.x 补丁是 24.24.0；侧装 SHA256 过了；系统仍是 24.22.3（OpenSSL 3.5.9），侧装是 24.24.0（OpenSSL 3.5.10）。
