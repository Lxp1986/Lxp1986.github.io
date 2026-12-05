---
title: 这台机器没有 Docker，我用 Alpine 3.25.0 的 minirootfs 在 bubblewrap 里核对了包版本，又把 3.24 升到了 3.25
date: 2026-12-05 23:20:00
updated: 2026-12-05 23:20:00
permalink: posts/2026/12/05/alpine-3-25-0-minirootfs-upgrade/
categories:
  - 开发运维
tags:
  - Alpine
  - Linux
  - VPS
  - 容器
  - 教程
description: Alpine Linux 3.25.0 于 2026-12-03 发布，为 v3.25 稳定系列首发。这台 Debian 13 没有 Docker，我下载官方 minirootfs（SHA256 与官方一致），用 bubblewrap 核对 linux-lts 7.3.7、PostgreSQL 19.0、Node.js 26.13.1、Go 1.27.4 等；并把 3.24.0 minirootfs 经 sed 改仓库后 apk upgrade --available 升到 3.25.0。升级后 postgresql16-client 变成 orphaned。没跑 grub-install 和真机 reboot。
cover: /img/alpine-3-25-0-minirootfs-upgrade-cover.png
---

Alpine 官方在 12 月 3 日发了 [3.25.0](https://www.alpinelinux.org/posts/alpine-3.25.0-released/)，是 v3.25 稳定系列的首发。[下载页](https://alpinelinux.org/downloads/) 现在也写着 Current Alpine Version 3.25.0 (Released Dec 03, 2026)。这台 Debian 13 上没有 Docker，也没有 podman。我想核对公告里那几条版本号，就下了官方 minirootfs，用 bubblewrap 挂进去跑。

![示意图：Alpine 3.25.0 的 linux-lts、PostgreSQL 默认版本，以及大版本升级要用 apk upgrade --available](/img/alpine-3-25-0-minirootfs-upgrade-cover.png)

<small>示意图，按官方发布页、下载页 SHA256 和本机 bubblewrap 输出整理，不是发行版安装界面截图。</small>

## 先对一下下载包

我下的是：

```
https://dl-cdn.alpinelinux.org/alpine/v3.25/releases/x86_64/alpine-minirootfs-3.25.0-x86_64.tar.gz
```

文件 3.6M。官方同目录的 `.sha256` 写的是：

```
2ca566adec81d9e0002c2a50366c3a139236bfc9b5763165fd02809613bab568  alpine-minirootfs-3.25.0-x86_64.tar.gz
```

本机 `sha256sum` 对得上。解到临时目录后，`/etc/alpine-release` 就是 `3.25.0`。`apk --version` 回 `apk-tools 3.0.11-r0`。仓库文件里已经是：

```
https://cdn.alpinelinux.org/v3.25/main
https://cdn.alpinelinux.org/v3.25/community
```

注意少了以前那种 `/alpine` 路径。3.24 的 minirootfs 默认还是 `dl-cdn.alpinelinux.org/alpine/v3.24/...`。两边都能拉索引，我两种都试过。

PATH 里如果没 `/sbin`，直接敲 `apk` 会找不到。我后来都写成 `/sbin/apk`，或者先 `export PATH=/sbin:/usr/sbin:/bin:/usr/bin`。

## 索引里对到的版本

`apk update` 之后，我查了公告里点名的几样：

| 包 | 3.25.0 索引 | 我本机额外核对 |
| --- | --- | --- |
| linux-lts | 7.3.7-r1 | 只查了索引；容器里 `uname` 仍是宿主机内核，这正常 |
| postgresql19 | 19.0-r1 | `apk add postgresql19-client` 后 `/usr/libexec/postgresql19/psql --version` → `psql (PostgreSQL) 19.0` |
| postgresql16 | 没有 | `apk search -e postgresql16` 空 |
| nodejs | 26.13.1-r1 | `node --version` → `v26.13.1` |
| go | 1.27.4-r0 | `go version go1.27.4 linux/amd64` |
| docker | 29.10.1-r0 | 只查索引，本机没装 |
| grub | 2.16-r4 | 只查索引，没往磁盘写 |
| ruby | 4.0.10-r0 | 只查索引 |
| rust | 1.100.1-r0 | 只查索引 |
| valkey | 9.2.1-r0 | 只查索引 |

公告写 linux-lts 从 6.18 升到 7.3，树莓派内核仍留 6.18。我对照 3.24 的索引，那边 `linux-lts` 还是 `6.18.66-r0`；Pi 包今晚没下。

还有个小坑：装完 `postgresql19-client`，`psql` 不在 `/usr/bin`，在 `/usr/libexec/postgresql19/psql`。触发器提示 `pg_versions: must be run as root`，我这个 bubblewrap 环境里没再折腾链接。

![示意图：3.25.0 索引里对到的几个版本，以及 3.24 升到 3.25 的命令](/img/alpine-3-25-0-minirootfs-upgrade-versions.png)

<small>示意图，对照官方公告与本机 apk search / apk policy 输出。</small>

## 把 3.24 的 minirootfs 升到 3.25

我也下了 `alpine-minirootfs-3.24.0-x86_64.tar.gz`，解出来 `alpine-release` 是 `3.24.0`，`apk-tools` 是 `3.0.6-r0`。先装了 `postgresql16-client`，确认：

```
/usr/libexec/postgresql16/psql --version
psql (PostgreSQL) 16.16
```

然后按 wiki 那种改法，把仓库里的 `v3.24` 换成 `v3.25`：

```
sed -i -e 's/v3\.24/v3.25/g' /etc/apk/repositories
apk update
apk upgrade --available
```

升完后 `cat /etc/alpine-release` 变成 `3.25.0`，`apk-tools` 变成 `3.0.11-r0`。公告强调大版本切换要用 `--available`，这次我也是带这个开关跑的。

关键的是 PostgreSQL 16。升级结束后，`apk list --orphaned` 里还挂着：

```
postgresql16-client-16.16-r0 ... [installed]
```

索引里已经搜不到 `postgresql16`，但这包还留在系统里，触发器甚至还把默认版本设回 16。我接着 `apk add postgresql19-client`，两边客户端能并存：`psql` 19.0 和 16.16 各在自己的 `/usr/libexec/postgresqlNN/` 下面。真机上如果还有数据目录，得先迁库再卸 16；这篇只在临时 rootfs 里装了 client，没跑 `pg_dump` / `pg_upgrade`，也没碰真实数据。

## 我没跑的几步

公告还写了：用 GRUB 的，升级后要再跑 `grub-install`；内核升了要 reboot。我这个实验根目录没有磁盘设备，也没装 `linux-lts` 和 `grub` 包，所以这两步只按原文记下，没有本机命令输出。宿主机是 Debian，我也不会拿它做破坏性升级。

如果你的 VPS 或容器基线是 Alpine，想跟到 3.25，按官方发布页和 wiki 的升级说明改仓库，再 `apk upgrade --available`。装了 PostgreSQL 16 的，先迁走再升。GRUB 用户别忘了 `grub-install`。我这边能复现的，就是上面这些 minirootfs + bubblewrap 命令和版本号。
