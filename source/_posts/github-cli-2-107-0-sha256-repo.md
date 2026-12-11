---
title: 本机 gh 还是 2.103.0，侧装 2.107.0 后 repo create 才出现 --hash-algorithm sha256
date: 2026-12-11 23:20:00
updated: 2026-12-11 23:20:00
permalink: posts/2026/12/11/github-cli-2-107-0-sha256-repo/
categories:
  - 开发运维
tags:
  - GitHub
  - CLI
  - Git
  - VPS
  - 教程
description: GitHub CLI 2.107.0 于 2026-12-10 发布，给 gh repo create / extension create 加上 --hash-algorithm。这台机系统 gh 仍是 2.103.0。我按官方 linux_amd64 tar.gz 侧装到临时目录，checksum 对上，help 里能看到 sha1|sha256；未执行 repo create，未覆盖系统二进制。
cover: /img/github-cli-2-107-0-sha256-repo-cover.png
---

系统 PATH 里的 `gh` 今晚还是 **2.103.0**（2026-10-21）。[GitHub CLI 2.107.0](https://github.com/cli/cli/releases/tag/v2.107.0) 的发布页写 2026-12-10，主线就是给新建仓库加上 `--hash-algorithm`。GitHub 早在 [12 月 3 日的 Changelog](https://github.blog/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/) 把 SHA-256 仓库放进 public preview；CLI 这一刀是后补的。

我不想先动系统二进制，就按官方 linux_amd64 tar.gz 侧装到临时目录，只核对版本和 help。

![示意图：系统 2.103.0 没有 hash-algorithm，侧装 2.107.0 才出现](/img/github-cli-2-107-0-sha256-repo-cover.png)

<small>示意图，按官方 Release 与本机临时目录安装的二进制整理，不是 GitHub 后台截图。</small>

## 下载和校验

包和校验清单都在 Release Assets 里：

```
https://github.com/cli/cli/releases/download/v2.107.0/gh_2.107.0_linux_amd64.tar.gz
https://github.com/cli/cli/releases/download/v2.107.0/gh_2.107.0_checksums.txt
```

本机算出来的 SHA256 是：

```
3ff57ee1d323cf8ccb836f8fa4e59b9490aec0ebf596478e90f2ddd796bbb270  gh_2.107.0_linux_amd64.tar.gz
```

跟 checksums.txt 那一行一致，`sha256sum -c` 回 **OK**。解出来后：

```
./gh_2.107.0_linux_amd64/bin/gh --version
gh version 2.107.0 (2026-12-10)
```

系统那份 `/usr/local/bin/gh --version` 仍是 2.103.0，路径没被改掉。

## help 里对到的 flag

侧装二进制上，`gh repo create --help` 已经写明：

```
--hash-algorithm string   Git object hash algorithm for the new repository: {sha1|sha256}
```

说明文字还强调：省略时用主机默认值；**建好之后不能改算法**；只在 github.com 和 GHE.com 支持。带 `--source` 时，远端会跟本地仓库的 object format 走，若再给 `--hash-algorithm`，必须两边一致。示例就是：

```
gh repo create my-project --private --hash-algorithm sha256
```

`gh extension create --help` 同样有 `--hash-algorithm`，例子是 `gh extension create --hash-algorithm sha256 foobar`。

系统 2.103.0 的 `gh repo create --help` 里搜不到 `hash` / `algorithm` / `sha256`。不升级的话，终端里根本敲不出这条开关。

同一版还带了 `gh pr review --attach`。help 写可以重复 `--attach` 上传图片或视频，最多 50 个；图片可用 `文件#alt` 写替代文本。我只看了 help，没有对真实 PR 提交 review。

## 文档和本地 Git 的边界

[About repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories) 里 SHA-256 一节仍写着：GitHub CLI 和 GitHub Desktop 没有创建 SHA-256 仓库的选项。今晚以 **2.107.0 Release 和本机 help** 为准——CLI 已经有了。文档那句多半还没跟上 12 月 10 日这版。

Changelog 提醒：对象 ID 从 40 位变成 64 位；仓库建好后不能改算法；需要 Git 2.30+，空的 SHA-256 仓要 Git 2.41+ 才能 clone。这台机 `git --version` 是 **2.47.3**，版本够。我没有执行 `gh repo create`，也没有在 GitHub 上真正建一个 SHA-256 仓库，更没有覆盖 `/usr/local/bin/gh`。

![示意图：校验、版本、flag 与未做边界](/img/github-cli-2-107-0-sha256-repo-checks.png)

<small>示意图，命令输出以今晚临时目录里的 gh 2.107.0 为准。</small>

个人 VPS 若要把新版接到日常命令，可以把解压目录下的 `bin` 提前加进自己的 `PATH`，或者按发行版包升级。这台机器还有别的流程在用系统 gh，我就只把包留在临时目录核对。

能敲定的就这些：Release 日期 12-10；侧装二进制是 2.107.0；checksum 对得上；`--hash-algorithm` 在 repo create / extension create 的 help 里都在；系统 2.103.0 没有。真要开 SHA-256 仓，还得自己评估工具链能不能吃 64 位 object ID。
