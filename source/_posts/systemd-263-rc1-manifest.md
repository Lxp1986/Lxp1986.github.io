---
title: 系统里的 systemd 还是 257，我拿今天的 263-rc1 在临时目录里跑了 systemd-manifest
date: 2026-11-27 23:50:00
updated: 2026-11-27 23:50:00
permalink: posts/2026/11/27/systemd-263-rc1-manifest/
categories:
  - 开发运维
tags:
  - systemd
  - Linux
  - 教程
  - 清单
  - Debian
description: systemd 官方 GitHub 发布页在 2026-11-27T10:11:24Z 挂出预发布标签 v263-rc1，换成新加坡时间是 18:11。NEWS 写明新工具 systemd-manifest 默认生成并校验 UAPI.16 文件清单。Phoronix 同日 06:42 AM EST（新加坡时间 19:42）也写了这条 rc。这台 Debian 13 上的 systemd 仍是 257.13-1~deb13u1，我没有替换 PID 1，只把官方标签源码解到临时目录编译出这个命令，并在隔离目录里跑了生成和校验。这次构建关掉了 OpenSSL，没有测 PKCS#7 签名。
cover: /img/systemd-263-rc1-manifest-cover.png
---

systemd 官方 GitHub 今天挂出了预发布标签 [v263-rc1](https://github.com/systemd/systemd/releases/tag/v263-rc1)。接口里 `published_at` 是 2026-11-27T10:11:24Z，折成新加坡时间 18:11。注解标签指向的提交是 `1802ecac737db650de07d2f8a70a186349aac49a`，打标签的是 Luca Boccassi，时间 2026-11-27T10:01:24Z，新加坡时间 18:01，发行说明末尾落款 Edinburgh, 2026/11/27。发布页没附官方打包文件，也没有现成的 SHA256SUMS，我下的是标签对应的源码归档 `v263-rc1.tar.gz`，自己算的 SHA256：

```
6aa0d33920b73e8d7cfb2171cc42380c35a3e43b7245fa53c9700044f85b7f3b  v263-rc1.tar.gz
```

[Phoronix](https://www.phoronix.com/news/systemd-263-rc1) 同一天也写了，页面标 27 November 2026 at 06:42 AM EST，新加坡时间 19:42。标题点到了初始 Rust 支持、实验性的伪终端代理，还有新的 manifest 工具。我对最后这个感兴趣，因为它能在不装新系统的前提下单独试。

先交代一下环境：这台 Debian 13 上 `systemctl --version` 还是 systemd 257 (257.13-1~deb13u1)。我没装系统包，也没拿 263 去换 PID 1，下面所有操作都只在临时目录里，编出来的只有一个 `systemd-manifest`。

![示意图：systemd 263-rc1 与本机 257、临时目录编译 systemd-manifest](/img/systemd-263-rc1-manifest-cover.png)

<small>示意图，根据发布页、本机版本和临时目录里的命令输出整理，不是桌面截图。</small>

## 这个新命令干嘛的

发行说明在 “File manifests, disk images and extensions” 那节写了：新的 `systemd-manifest` 给目录树生成和校验文件清单，默认格式是 [UAPI.16 File Manifest](https://uapi-group.org/specifications/specs/file_manifest/)，一串描述文件内容和元数据的 JSON。`make` 可以用 PKCS#7 给清单签名，`verify` 检查清单里列的文件，也能核签名。没列进清单的多余文件不管。纯文件列表和 SHA256SUMS 也支持，BSD mtree 只能输出。细节看 `systemd-manifest(1)`。

UAPI.16 规范里，媒体类型是 `application/vnd.uapi.16.manifest`，内容是 RFC 7464 的 JSON-SEQ，和数据放一起时文件名建议叫 `Uapi16Manifest`。`--help` 里能看到四个格式：`list`、`sha256sums`、`mtree`、`uapi16`，还有 `--private-key=`、`--certificate=`、`--verify-signature=`，最后这个默认是 yes。记住它，后面踩坑就在这。

## 在临时目录里编出来

系统里本来没有 meson、ninja、gperf、pkgconf，开发头文件也没有。我不想 `apt install`，更没 `dpkg -i`，所以工具都放在 `/tmp/systemd-263-rc1-check-20261127/` 下面：venv 里用 pip 装 meson 1.12.1、ninja 1.13.2、jinja2 3.1.6；头文件和 gperf 3.2.1、pkgconf 1.8.1 是从 Debian 13 对应的 `.deb` 拆到同一个临时前缀里，下载后都对过发行版 Packages 索引里的 SHA256。gcc 14.2.0 是机器上本来就有的。

为了少拉依赖，meson 把 OpenSSL、Rust 和一堆可选功能都关了。编出来的命令自报：

```
systemd 263 (263~rc1)
-PAM -AUDIT -SELINUX -APPARMOR -IMA -IPE -SMACK -SECCOMP -GNUTLS -OPENSSL -ACL +BLKID -CURL -ELFUTILS -FIDO2 -IDN2 -KMOD -LIBCRYPTSETUP -LIBCRYPTSETUP_PLUGINS -LIBFDISK -PCRE2 -PWQUALITY -P11KIT -QRENCODE -TPM2 -BZIP2 -LZ4 -XZ +ZLIB -ZSTD -BPF_FRAMEWORK -BTF -XKBCOMMON +UTMP -LIBARCHIVE +EXPERIMENTAL
```

它得跟旁边的 `libsystemd-shared-263.so` 一起跑，我用 `LD_LIBRARY_PATH` 指向构建目录，没往 `/usr` 里拷。测完再看，系统里还是 257.13。

## 给小目录树做默认的 UAPI.16 清单

临时目录里放一棵 `sample`：`hello.txt` 内容是 `hello systemd-manifest` 加换行，23 字节；`sub/notes.txt` 是 `second file` 加换行，12 字节；`sub/link-to-hello` 指向 `../hello.txt`；再加一个空目录 `empty-dir`。GNU `sha256sum` 对两个普通文件给的是：

```
6636ba675bf142fe49b281290a541561a0e9ab94102d0b1357a90729e68a59fc  ./hello.txt
f957b19529906961933c5c30f8713c500a9bb5d9d0695c40d48c97a26a3594ec  ./sub/notes.txt
```

然后：

```
systemd-manifest make /tmp/systemd-263-rc1-check-20261127/tree/sample /tmp/systemd-263-rc1-check-20261127/tree/sample.uapi16
```

退出码 0，清单 687 字节，开头是 JSON-SEQ 的记录分隔符 `0x1e`。拆开看，根对象长这样：

```
{"gid":1000,"mediaType":"application/vnd.uapi.16.manifest","mode":493,"order":"codepoint","uid":1000}
```

`hello.txt` 那条：

```
{"gid":1000,"mode":420,"name":"hello.txt","sha256":"6636ba675bf142fe49b281290a541561a0e9ab94102d0b1357a90729e68a59fc","size":23,"uid":1000}
```

哈希和 `sha256sum` 对得上。注意 `mode` 是十进制，420 就是 `0644`，493 是 `0755`，第一眼我还以为写错了。符号链接写成 `"type":"lnk"`，目标放在 `contents` 里，是 `../hello.txt` 的 Base64。最后一条是 `{"mediaType":"application/vnd.uapi.16.trailer"}`。

## 第一个坑：默认 verify 直接报错

同一份清单直接跑 `systemd-manifest verify … sample.uapi16`，退出码 1，stderr 就一句：

```
Signature verification not supported, OpenSSL support disabled.
```

原因就是前面说的，`--verify-signature=` 默认 yes，而我没签名、构建里又关了 OpenSSL，所以还没看目录就先卡在签名这步。加上 `--verify-signature=no`：

```
Directory tree matches manifest.
```

退出码 0。后面的对照我都带着这个开关。这不是发行说明里的默认用法，只是没编进 OpenSSL 时的实际跑法。PKCS#7 签名我没测，用 `--private-key=` 去 `make` 得到的是 `Signing not supported, OpenSSL support disabled.`

## 改内容、改权限、删文件会报，多出来的文件不会

先把 `hello.txt` 改成更长一行，23 字节变 32 字节，校验失败，退出码 1：

```
hello.txt: Expected size 23, but found 32.
Found 1 mismatches between manifest and directory tree.
```

大小对不上就先报 size，不再写哈希。我把内容改回 23 字节，只动一个字母（`manifest` 改成 `Manifest`），这次是：

```
hello.txt: Hash mismatch.
Found 1 mismatches between manifest and directory tree.
```

改完就恢复原文件。只把权限从 `0644` 改成 `0600`、内容不动：

```
hello.txt: Expected access mode 00644, but found 00600.
```

把清单里的 `sub/notes.txt` 临时挪走：

```
sub/notes.txt: Listed in manifest, but missing in tree.
```

最后在树里新加一个清单没有的 `extra-later.txt`，校验照样说 `Directory tree matches manifest.`，退出码 0。这和发行说明一致，检查是单向的，树里多出来的文件不会让校验失败。所以校验通过只说明清单里列的东西都在、都对，不等于目录里没别的东西。

![示意图：未签名清单要加 --verify-signature=no；改内容或权限会失败，多出来的文件不会](/img/systemd-263-rc1-manifest-checks.png)

<small>示意图，根据临时目录里同一份清单的校验输出整理，不是产品截图。</small>

## 另外三种格式，只对了能跑通的

`--format=sha256sums` 只列两个普通文件，哈希和 GNU `sha256sum` 一致。符号链接被跳过，并提示 SHA256SUMS 表示不了这类 inode。用 `sha256sum -c` 核这份清单，两个文件都是 `OK`；`systemd-manifest verify --format=sha256sums` 也对得上，退出码 0。

`--format=list` 输出带斜线的目录名，加文件和符号链接路径，没有哈希。`--format=mtree` 能生成，权限写成更眼熟的 `0755` / `0644`，符号链接是 `link=../hello.txt`。不过按手册 mtree 只用于输出，我跑 `verify --format=mtree` 得到 `Verification of mtree manifests is not supported.`，退出码 1。

以上都是临时目录里的对照，不是把 263 装进系统的升级教程。机器上的 systemd 257.13 还在原处，隔离目录测完就停，没改共享环境，也没留 `systemd-manifest` 进程。
