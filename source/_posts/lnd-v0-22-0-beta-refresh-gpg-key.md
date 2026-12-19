---
title: tag 里那份 Laolu 公钥已过期，验 LND v0.22.0-beta 前要换成 master 分支的新公钥
date: 2026-12-19 23:16:09
updated: 2026-12-19 23:16:09
permalink: posts/2026/12/19/lnd-v0-22-0-beta-refresh-gpg-key/
categories:
  - 开发运维
tags:
  - LND
  - Lightning
  - GPG
  - 校验
  - 教程
description: "LND v0.22.0-beta 于 2026-12-18T17:55:54Z（北京时间 12-19 01:55）发布。Release 页面提示验签前先刷新 Laolu 的 GPG 公钥：v0.22.0-beta tag 里的 roasbeef.asc 子钥到期日仍是 2026-10-29，用它验清单签名和 tag 时 Good signature 后面会多出 Note: This key has expired!，退出码仍为 0；导入 master 上延期到 2028-10-20 的公钥后该提示消失。linux-amd64 与 source 包 sha256 校验 OK，simnet 加 nochainbackend 可启动，BOLT 12 收款需要原生 SQL 后端。"
cover: /img/lnd-v0-22-0-beta-refresh-gpg-key-cover.png
---

Lightning Labs 12 月 18 日发了 [LND v0.22-beta 的发布公告](https://lightning.engineering/posts/2026-12-18-lnd-0.22-launch/)。公告的说法挺重：所有节点都该升级，里面有关键修复，往后只有 v0.22 这条线继续维护，v0.21 和 v0.20 连安全修复都不给了。GitHub 上 [v0.22.0-beta 的 Release](https://github.com/lightningnetwork/lnd/releases/tag/v0.22.0-beta) 发布于 2026-12-18T17:55:54Z，北京时间 12 月 19 日 01:55。

Release 页面「Verifying the Release」下面有个 Important 提示，大意是验这个版本前先刷新 Laolu 的 GPG 公钥。原因是 `v0.22.0-beta` tag 里带的那份，过期时间还是旧的，签名明明没问题，GnuPG 也可能报 `This key has expired!`。这种提示平时不多见，我在这台 Debian 13 上照着做了一遍。

![lnd v0.22.0-beta Release 页面截图，Important 提示要求验签前刷新 Laolu 的 GPG 公钥](/img/lnd-v0-22-0-beta-refresh-gpg-key-cover.png)

<small>截图来源：https://github.com/lightningnetwork/lnd/releases/tag/v0.22.0-beta ，2026-12-19 晚用无头 Chrome 截取。</small>

## 下载

```
gh release download v0.22.0-beta -R lightningnetwork/lnd \
  -p 'manifest*' -p 'lnd-linux-amd64-v0.22.0-beta.tar.gz' -p 'lnd-source-v0.22.0-beta.tar.gz'
curl -sSfLO https://raw.githubusercontent.com/lightningnetwork/lnd/master/scripts/keys/roasbeef.asc
```

清单旁边有 5 个 .sig，签名人是 boris、roasbeef、suheb、yyforyongyu 和 ziggie1984。源码仓库用 `--filter=blob:none` 部分克隆下来，切到 `v0.22.0-beta`，提交是 `116a9f60`，tag 里的公钥就在 `scripts/keys/roasbeef.asc`。

## 两份公钥差在哪

tag 里那份，`gpg --show-keys` 看到的是：

```
pub   ed25519 2024-10-21 [SC]
sub   cv25519 2024-10-21 [E] [expired: 2026-10-29]
sub   ed25519 2024-10-21 [A] [expired: 2026-10-29]
sub   ed25519 2024-10-21 [S] [expired: 2026-10-29]
```

master 上那份：

```
pub   ed25519 2024-10-21 [SC]
      A5B6 1896 952D 9FDA 83BC  054C DC42 612E 8923 7182
sub   cv25519 2024-10-21 [E] [expires: 2028-10-20]
sub   ed25519 2024-10-21 [A] [expires: 2028-10-20]
sub   ed25519 2024-10-21 [S] [expires: 2028-10-20]
      2962 1268 1AAD F056 56A2  CDEE 9052 5F7D EEE0 AD86
```

主指纹一样，签名用的子钥 `2962 1268 ... EEE0 AD86` 也一样，区别只在三个子钥的到期日，从 2026-10-29 延到 2028-10-20。master 上做这次延期的提交是 `b3aca334`，时间 2026-12-18T18:05:15Z，比 Release 发布晚了十分钟左右。tag 打在这之前，所以里面还是旧日期。

## 先用 tag 里的公钥

公钥不往默认钥匙串里放，单独开目录：

```
export GNUPGHOME=$PWD/gnupg-tag
mkdir -p -m 700 $GNUPGHOME
gpg --import scripts/keys/*.asc
gpg --verify manifest-roasbeef-v0.22.0-beta.sig manifest-v0.22.0-beta.txt
```

```
gpg: Signature made Fri Dec 18 13:01:20 2026 CST
gpg:                using EDDSA key 296212681AADF05656A2CDEE90525F7DEEE0AD86
gpg: Good signature from "Olaoluwa Osuntokun <laolu32@gmail.com>" [unknown]
gpg: Note: This key has expired!
Primary key fingerprint: A5B6 1896 952D 9FDA 83BC  054C DC42 612E 8923 7182
     Subkey fingerprint: 2962 1268 1AAD F056 56A2  CDEE 9052 5F7D EEE0 AD86
```

`Good signature` 下面跟着 `Note: This key has expired!`，退出码却是 0。`git verify-tag v0.22.0-beta` 也是这样，签名时间 12 月 18 日 09:35（gpg 显示 CST），一样的 Good signature 加一样的 Note。另外四个人 boris、suheb、yyforyongyu、ziggie1984 的签名没有这句。

## 换 master 上的公钥

```
gpg --import roasbeef-master.asc
```

导入时提示 `3 new signatures`，就是把延期后的子钥签名合进来了。再验一次，过期那句没了，换成 `WARNING: This key is not certified with a trusted signature!`。这句只是说我没给这把钥匙设信任，签名本身没问题。另建一个只放 master 公钥的钥匙串，结果相同。

导入前按提示对了主指纹 `A5B61896952D9FDA83BC054CDC42612E89237182`，一致。不过这份公钥是从同一个仓库的 master 拿的，要更放心，最好再从别的渠道比一下指纹。

![示意图：tag 内公钥与 master 公钥验签输出对照](/img/lnd-v0-22-0-beta-refresh-gpg-key-steps.png)

<small>示意图，按本机实际命令输出整理，不是终端截图。</small>

## 哈希

`sha256sum -c --ignore-missing manifest-v0.22.0-beta.txt` 对两个包都回了 `OK`。linux-amd64 包是 `dceb30aa6275a162d7940035bb9de40a57dafacd68584d2f426550059ebe84ed`，跟 Release 附件的 digest 一样。解开后 `./lnd --version` 输出 `lnd version 0.22.0-beta commit=v0.22.0-beta`，lncli 也一样。`file` 看是静态链接。

## 时间戳证明没验成

Release 还附了 OpenTimestamps 证明，要在本地用 `ots verify` 验。我在单独的 venv 里装了 opentimestamps-client 0.8.0，清单和 roasbeef 签名两个证明都跑了。四个日历服务器都给了 attestation，然后卡住：

```
Could not connect to Bitcoin node: Cookie file unusable ([Errno 2] No such file or directory: '/home/box/.bitcoin/.cookie') ...
```

它要连本地比特币节点比对区块，这台机器没有同步主网的节点。所以这一步没有结论。

## 在 simnet 上起一下

校验完想看看二进制能不能跑。simnet 加 `bitcoin.node=nochainbackend`，不接链后端；目录放临时目录，RPC 和监听都绑 127.0.0.1，再加 `noseedbackup=true` 跳过交互建钱包。起来以后：

```
lncli --network=simnet --lnddir=... --rpcserver=127.0.0.1:20019 getinfo
```

`version` 是 `0.22.0-beta commit=v0.22.0-beta`，`commit_hash` 为 `116a9f6049b8d537ed6d0cfb04336501b7daf447`，`block_height` 1，`wallet_synced` true。日志里一直刷 `Unable to retrieve initial bootstrap peers: no addresses found`，没种子节点，这个模式下不奇怪。`addinvoice` 能开出 `lnsb` 开头的 simnet 发票。

BOLT 12 收款也试了。默认 bbolt 后端加 `--protocol.bolt12-offers`，直接退出：

```
failed to load config: ValidateConfig: protocol.bolt12-offers needs db.use-native-sql
```

改成 `--db.backend=sqlite --db.use-native-sql --db.use-native-sql-wallet --protocol.bolt12-offers` 就能起来。启动日志里有 `17/u offers` 和 `18/u bolt12_invoices` 两条迁移，跟 Release 开头说的升级会新增这两张表对得上。

`lncli createoffer` 倒是没成功：

```
build offer paths: build message paths: could not find any routes to self for blinded message path construction
```

节点一个 peer 都没有，默认要往 offer 里写盲化路径，找不到路。加 `--public_node_id` 后拿到了 `lno1` 开头的 offer，`decodeoffer` 显示 `offer_issuer_id` 就是本节点的 identity pubkey，`listoffers` 里也有它。有 peer 的节点上默认方式能不能正常生成，我这边没法验证。

最后两个 lnd 进程都用 SIGINT 停掉，日志有 `Shutdown complete`，pgrep 确认没有残留。

## 升级前留意

Release 开头写了，用了 `db.sqlite.skipmigrations` 或 `db.postgres.skipmigrations` 的原生 SQL 节点，要先自己建好 `offers` 和 `bolt12_invoices` 再启动；旧 KVDB 钱包和原生 SQL 钱包之间不支持自动迁移。公告里还提到新通道必须用 anchor，`sat_per_byte` 已移除，脚本要改用 `sat_per_vbyte`。这几条我没在真实节点上试过，照原文记下。

从源码重新构建比对二进制，Release 要求 Go 1.27.5，这台机器是 1.27.3，没做。

来源：[GitHub Release v0.22.0-beta](https://github.com/lightningnetwork/lnd/releases/tag/v0.22.0-beta)、[Lightning Labs 发布公告](https://lightning.engineering/posts/2026-12-18-lnd-0.22-launch/)、[master 上的 roasbeef.asc](https://raw.githubusercontent.com/lightningnetwork/lnd/master/scripts/keys/roasbeef.asc)。
