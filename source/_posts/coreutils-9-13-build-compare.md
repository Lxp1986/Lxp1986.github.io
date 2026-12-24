---
title: GNU coreutils 9.13 编译对照：cp -i 拒绝覆盖不再算失败，seq 和 factor 的死循环也修了
date: 2026-12-24 23:30:00
updated: 2026-12-24 23:30:00
permalink: posts/2026/12/24/coreutils-9-13-build-compare/
categories:
  - 开发运维
tags:
  - coreutils
  - Linux
  - 命令行
  - 教程
description: "GNU coreutils 9.13 于 2026-12-23T21:39:04Z（北京时间 12 月 24 日 05:39）发布。在 Debian 13 上从源码编译 9.12 和 9.13 放在各自目录里对照：cp -i、mv -i 拒绝覆盖时退出码从 1 变成 0；printf '%d\\c' 遇到非数字从退出 0 变成退出 1；seq 1 1e-40 1 不再无限重复；factor 分解一个 39 位数不再卡住。timeout 新增 -q。wc -m 统计 ASCII 文件从约 280 到 340 毫秒降到约 50 毫秒。"
cover: /img/coreutils-9-13-announce-cover.png
---

Pádraig Brady 在 info-gnu 邮件列表发了 [coreutils-9.13 released [stable]](https://lists.gnu.org/archive/html/info-gnu/2026-12/msg00009.html)，时间是 2026-12-23T21:39:04Z，北京时间 12 月 24 日早上 5:39。公告数了 450 个提交、25 个人，距 9.12 隔了 14 周。Phoronix 和 LWN 随后都报道了。

这台 Debian 13 上的 coreutils 是 9.7-3。我把 9.12 和 9.13 的源码各自编译到单独的目录，不去动系统里的命令，然后挑 NEWS 里几条行为变化逐个对着跑。

![info-gnu 列表上 coreutils-9.13 发布公告页面截图](/img/coreutils-9-13-announce-cover.png)

<small>截图来源：lists.gnu.org/archive/html/info-gnu/2026-12/msg00009.html，2026-12-24 晚用无头 Chrome 截取。</small>

## 下载、验签、编译

```
mkdir coreutils-build && cd coreutils-build
curl -sSLO https://ftp.gnu.org/gnu/coreutils/coreutils-9.13.tar.xz
curl -sSLO https://ftp.gnu.org/gnu/coreutils/coreutils-9.13.tar.xz.sig
curl -sSLO https://ftp.gnu.org/gnu/coreutils/coreutils-9.12.tar.xz
```

公告列出的签名指纹是 `6C37 DC12 121A 5006 BC1D B804 DF6F D971 3060 37D9`。这台机器原来没有这把公钥，我先把 GNU keyring 下下来，导进一个单独的 keyring 再验：

```
curl -sSLo gnu-keyring.gpg https://ftp.gnu.org/gnu/gnu-keyring.gpg
gpg --no-default-keyring --keyring ./gnu.kbx --import gnu-keyring.gpg
gpg --no-default-keyring --keyring ./gnu.kbx --verify coreutils-9.13.tar.xz.sig coreutils-9.13.tar.xz
```

结果是 `Good signature from "Pádraig Brady <P@draigBrady.com>"`，指纹和公告一致。后面跟着一句这把钥匙没有被可信签名认证的警告，意思是 keyring 里有这把钥匙，但本机没有给它设信任，指纹对得上就行。

公告里的 SHA256 是 base64 写的。直接拿 `sha256sum -c` 去核，会报 `no properly formatted checksum lines found`；换成 `cksum -a sha256 --check` 才显示 `coreutils-9.13.tar.xz: OK`，公告里也是推荐这个命令。

编译前有两个坑。这台机器没装 `make`，`tar` 解 xz 时也报 `xz: Cannot exec`，要先装：

```
sudo apt-get install -y make xz-utils
```

然后在源码目录外面建编译目录，这样源码树不会被生成的文件弄乱：

```
tar -xJf coreutils-9.13.tar.xz
mkdir build-9.13 && cd build-9.13
../coreutils-9.13/configure
make -j8
src/cut --version | head -1
```

`configure` 给了几条 WARNING，说找不到 libacl、libselinux、libattr、libcap，会不带 ACL、SELinux、xattr、capability 支持。只是拿来对照命令行为，不影响。最后一行输出 `cut (GNU coreutils) 9.13`。9.12 用同样的办法编到 `b-9.12`，下文的 `../b-9.12/src` 就是它，`../build/src` 是 9.13。

为什么不直接和系统的 9.7 比：中间隔着好几个版本。比如 `cut -c1-10` 处理中文，9.7 到 9.10 会从多字节字符中间切开，输出末尾是乱码，9.11 起才按字符切。拿 9.7 比出来的差别，不一定是 9.13 改的。

## cp -i 拒绝覆盖，退出码变了

```
echo a > src.txt; echo b > dst.txt
printf 'n\n' | ../b-9.12/src/cp -i src.txt dst.txt; echo "exit=$?"
printf 'n\n' | ../build/src/cp -i src.txt dst.txt; echo "exit=$?"
```

两边都问 `overwrite 'dst.txt'?`，`dst.txt` 也都还是原来的 `b`。区别在退出码：9.12 是 1，9.13 是 0。`mv -i` 同样，回答 n 后 9.12 退出 1，9.13 退出 0，源文件都留着。系统的 9.7 也是 1。

NEWS 说这是恢复 9.2 之前的行为，并且符合 POSIX.1-2024。

对脚本有影响。我写了个小脚本：

```
#!/bin/sh
printf 'n\n' | "$CP" -i src.txt dst.txt
if [ $? -ne 0 ]; then echo "copy reported failure"; else echo "copy reported success"; fi
```

`CP` 指向 9.12 时打印 `copy reported failure`，指向 9.13 时打印 `copy reported success`。文件其实都没被覆盖，只是脚本把「用户说不覆盖」当成了出错。反过来，原来靠退出码非 0 判断用户拒绝了覆盖的脚本，升到 9.13 以后会走进另一条分支。

## printf、seq、factor

`printf '%d\c' x` 里 `x` 不是数字，两个版本都报 `expected a numeric value`，也都输出一个 `0`。退出码不同：9.12 是 0，9.13 是 1。NEWS 的说法是以前 `\c` 会把前面的错误吞掉，让命令总是退出 0。脚本里用 `printf` 转数字、又靠退出码判断成败的，会碰到这个差别。

```
timeout 2 ../b-9.12/src/seq 1 1e-40 1 | wc -l
timeout 2 ../build/src/seq 1 1e-40 1 | wc -l
```

步长 `1e-40` 小到加在 1 上不会改变数值。9.12 在 2 秒里一直重复输出 1，管道另一头 `wc -l` 数到七百多万行才被 `timeout` 截断；9.13 只输出一行 `1` 就结束。

```
timeout 3 ../b-9.12/src/factor 146077762747232966952776282887314548659
timeout 3 ../build/src/factor 146077762747232966952776282887314548659
```

这个 39 位数，9.12 跑满 3 秒没有任何输出，退出码 124。9.13 马上给出 `37853 3859080198325970648370704643946703`，退出码 0。NEWS 把这个数作为例子，写的是 infinite loops。

![coreutils 9.12 与 9.13 在 cp -i、printf、seq、factor 上的输出对照](/img/coreutils-9-13-compare.png)

<small>示意图，按 2026-12-24 晚在 Debian 13 上实际运行的输出整理，不是终端截图。</small>

## timeout 多了 -q

```
../b-9.12/src/timeout -q 1 true
../build/src/timeout -q 1 true
```

9.12 报 `invalid option -- 'q'`，退出 125。9.13 正常执行，退出 0。

`-q` 和 `--verbose` 一起用时要注意顺序。`--verbose` 会在超时时打印 `sending signal TERM to command 'sleep'`。我试了 `timeout --verbose -q 0.2 sleep 5`，这行没出现；换成 `timeout -q --verbose 0.2 sleep 5`，又出现了。手册里写的是两者都给时，以后出现的那个为准。另外 `timeout -q` 遇到不存在的命令，仍然会打印 `Try '... --help'` 那一行，退出 125。

## 速度

公告说 `wc -m` 统计 ASCII 最多快 14 倍，UTF-8 最多快 7 倍，`cut -c` 在 UTF-8 下最多快 10 倍。我生成了一个 82 MB 的 ASCII 文件（200 万行）和一个约 67 MB 的中英混合 UTF-8 文件（100 万行），`LC_ALL=C.UTF-8`，各跑两遍，用 `date +%s%N` 计时：

- `wc -m` ASCII：9.12 为 336 ms、278 ms，9.13 为 50 ms、45 ms
- `wc -m` UTF-8：9.12 为 525 ms、463 ms，9.13 为 287 ms、282 ms
- `cut -c1-10` UTF-8：9.12 为 349 ms、340 ms，9.13 为 189 ms、177 ms

`wc -m` 的计数两边一致。ASCII 那项接近公告说的倍数，UTF-8 的两项在这台机器上大约快一倍，没到 7 倍和 10 倍。

## 没装进系统

编出来的程序都留在编译目录里，`/usr/bin` 下的还是 9.7-3。Debian 13 的软件源里 coreutils 候选版本仍是 9.7-3，要不要等发行版更新，是另一回事。眼下想试 9.13 的新行为，按上面的办法编一份，用完整路径调用就够了。

来源：[info-gnu 上的 coreutils-9.13 发布公告](https://lists.gnu.org/archive/html/info-gnu/2026-12/msg00009.html)、[GNU coreutils 下载目录](https://ftp.gnu.org/gnu/coreutils/)、源码包内的 NEWS 文件、[LWN：GNU coreutils 9.13 released](https://lwn.net/Articles/1116407/)、[Phoronix：GNU Coreutils 9.13](https://www.phoronix.com/news/GNU-Coreutils-9.13)。
