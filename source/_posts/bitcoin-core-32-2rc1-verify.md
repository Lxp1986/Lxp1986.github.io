---
title: Bitcoin Core 32.2rc1 校验记录：SHA256SUMS 上有 10 个签名，regtest 起得来
date: 2026-12-15 23:20:00
updated: 2026-12-15 23:20:00
permalink: posts/2026/12/15/bitcoin-core-32-2rc1-verify/
categories:
  - 开发运维
tags:
  - Bitcoin Core
  - GPG
  - 校验
  - Linux
  - 教程
description: Bitcoin Core 维护者 fanquake 在 2026-12-14 的 bitcoindev 邮件里放出 32.2rc1 候选版。本文在 Debian 13 上下载 x86_64-linux-gnu 包，先用 SHA256SUMS 校验，再从 bitcoin-core/guix.sigs 的 builder-keys 导入公钥，gpg --verify 得到 10 个 Good signature；随后解包，用独立数据目录跑 regtest，挖 101 个测试块后停止。候选版是测试版本，本文只记录校验和启动过程，不涉及任何投资判断。
cover: /img/bitcoin-core-32-2rc1-verify-cover.png
---

bitcoindev 邮件列表 12 月 14 日有一封 fanquake 发的 [Bitcoin Core 32.2rc1 release candidate is available](https://www.mail-archive.com/bitcoindev@googlegroups.com/msg02098.html)，落款 Mon, 14 Dec 2026 02:26:23 -0800，也就是新加坡时间当天下午 18:26。我本来只是想看看 32.2 出了没有，结果看到的是候选版。邮件最后一句写着 Release candidates are test versions for releases. 没有严重问题才会打成 v32.2。

今晚 bitcoincore.org 下载页上 Latest version 还写着 32.1，`/bin/bitcoin-core-32.2/` 里也只有 `test.rc1/` 一个目录。那就不当升级来做，下载、验签，再用 regtest 把它跑起来看看。

![bitcoincore.org 上 bitcoin-core-32.2/test.rc1 目录列表截图](/img/bitcoin-core-32-2rc1-verify-cover.png)

<small>截图来源：https://bitcoincore.org/bin/bitcoin-core-32.2/test.rc1/ ，2026-12-15 晚用无头 Chrome 截取。</small>

## 先把文件拿下来

我注意到这个目录里没有 SHA256SUMS.ots，32.1 的目录里是有的。下载三个文件：

```
B=https://bitcoincore.org/bin/bitcoin-core-32.2/test.rc1
curl -sSfLO $B/SHA256SUMS
curl -sSfLO $B/SHA256SUMS.asc
curl -sSfLO $B/bitcoin-32.2rc1-x86_64-linux-gnu.tar.gz
```

Linux 包 93,889,222 字节。`sha256sum -c --ignore-missing SHA256SUMS` 回了一行 `bitcoin-32.2rc1-x86_64-linux-gnu.tar.gz: OK`。要加 `--ignore-missing`，不然清单里其他平台的文件都会报找不到。不过哈希对上，只说明包和清单一致；清单是不是构建者签的，得靠 .asc。

## 空钥匙串验签

公钥我不想混进默认钥匙串，就单独指了一个目录：

```
export GNUPGHOME=$PWD/gnupg
mkdir -p -m 700 $GNUPGHOME
gpg --verify SHA256SUMS.asc SHA256SUMS
```

gpg 列出 10 个签名，每个后面都是 `Can't check signature: No public key`。签名日期在 12 月 11 日到 13 日之间（按 gpg 显示的 +08），服务器上文件时间是 14-Dec-2026，签名比上传早一点，应该是先签好再放上去。

## 导入 builder-keys 再验

源码里的 [contrib/verify-binaries/README.md](https://github.com/bitcoin/bitcoin/blob/v32.2rc1/contrib/verify-binaries/README.md) 说，v22.0 以后的发布由多个公钥签名，公钥在 [bitcoin-core/guix.sigs](https://github.com/bitcoin-core/guix.sigs/) 的 builder-keys 里，信哪几把由下载的人自己挑。我没挑，整个克隆下来全导进去了：

```
git clone --depth 1 https://github.com/bitcoin-core/guix.sigs.git
for k in guix.sigs/builder-keys/*.gpg; do gpg --import "$k"; done
gpg --verify SHA256SUMS.asc SHA256SUMS
```

这回 10 个都是 `Good signature`，退出码 0。签的人是 Ava Chow、Ben Carman、Emzy、fanquake、guggero、hebasto、m3dwards、pinheadmz、sedited 和 sipsorcery。

每条 Good signature 底下都跟一句 WARNING，说 User ID 没有被可信签名认证。第一次看到会以为哪里没过，其实是 GnuPG 在提醒我没给这些钥匙设信任，签名本身是好的。

数公钥的时候卡了一下。builder-keys 里 41 个 .gpg，`gpg --list-keys` 数出来 40 个主公钥。逐个看指纹，`TheCharlatan.gpg` 和 `sedited.gpg` 是同一把，都是 `A8FC 55F3 ... 3052 24CB`。另外，签名不一定用主钥匙。Emzy 那条用的是子钥匙 `637D B1E2 ... 07DA 627C`，主指纹却是 `9EDA FF80 ... D847 F8A7`，fanquake、sedited 也是子钥匙签的。只拿 gpg 输出里的签名钥匙 ID 去对主指纹，会对不上。

![示意图：校验与 regtest 启动的各步输出](/img/bitcoin-core-32-2rc1-verify-steps.png)

<small>示意图，按本机实际命令输出整理，不是终端截图。</small>

## 解开，拿 regtest 跑

```
tar -xzf bitcoin-32.2rc1-x86_64-linux-gnu.tar.gz
bitcoin-32.2rc1/bin/bitcoind --version
```

版本行是 `Bitcoin Core daemon version v32.2.0rc1 bitcoind`。文件名写 32.2rc1，版本号写成 32.2.0rc1，多了个 0。`ldd` 看了一下，没有缺库。

regtest 是本地测试链，不连主网。我给它单独一个数据目录，监听和 DNS 种子都关掉：

```
bin/bitcoind -regtest -datadir=./regtest-data -daemon -listen=0 -dnsseed=0
bin/bitcoin-cli -regtest -datadir=./regtest-data getnetworkinfo
bin/bitcoin-cli -regtest -datadir=./regtest-data getblockchaininfo
```

getnetworkinfo 返回 `"version": 320200`、`"subversion": "/Satoshi:32.2.0/"`，这里反而看不到 rc1，connections 为 0。链是 regtest，起始 0 块。

然后 `createwallet test` 建了个测试钱包，取一个 bcrt1 开头的地址，`generatetoaddress 101` 挖了 101 块。区块数变成 101，`getbalance` 是 `50.00000000`。这 50 个是测试币，第一个块的奖励要等 100 块以后才算成熟。最后 `stop`，再用 pgrep 看了一眼，bitcoind 已经不在了。数据目录一共 18M。

## 发布说明里的一句

[32.2rc1 发布说明](https://github.com/bitcoin/bitcoin/blob/v32.2rc1/doc/release-notes.md)里跟钱包有关的只有一条：32.1 加了 PSBTv2 支持以后，不支持 PSBTv2 的外部签名软件就不能再用了。通过 `-signer=<cmd>` 接外部签名的要注意，HWI 至少要 2.1.0。其他条目多半是网络、测试和构建上的修补。

我没有碰主网，也没有动机器上别的东西，这台 Debian 本来就没装 Bitcoin Core。官方的 verify.py 也没用，签名是手动拿 gpg 验的。候选版是测试版本，正式版出来之前要不要试，各人自己判断。
