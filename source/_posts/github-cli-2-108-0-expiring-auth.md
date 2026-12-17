---
title: GitHub CLI 2.108.0：默认改用可过期凭据，codespace cp 会拒收以 - 开头的本地文件
date: 2026-12-17 23:20:00
updated: 2026-12-17 23:20:00
permalink: posts/2026/12/17/github-cli-2-108-0-expiring-auth/
categories:
  - 开发运维
tags:
  - GitHub
  - CLI
  - 安全
  - Linux
  - 教程
description: GitHub CLI 2.108.0 于 2026-12-16T21:45:37Z（北京时间 12-17 05:45）发布，修了 codespace cp 参数注入与 extension upgrade 清单劫持两条 Low 级漏洞，并把 auth login 默认改成请求可过期凭据。本机系统 gh 仍是 2.103.0；侧装 linux_amd64 包校验通过后，用 -evil.txt 验证了 2.108.0 的拒收行为，未覆盖系统二进制，也未执行登录。
cover: /img/github-cli-2-108-0-expiring-auth-cover.png
---
GitHub 官方 CLI 的 [v2.108.0](https://github.com/cli/cli/releases/tag/v2.108.0) 发布页写着 16 Dec 21:45，换算成北京时间是 12 月 17 日凌晨 05:45。这台 Debian 上 PATH 里的 `gh` 还是 **2.103.0**（2026-10-21）。发布说明开头就是 Security：两条漏洞已修，建议尽快升到 2.108.0。后面才写到 `auth login` 默认改成请求可过期凭据。

我不想先动系统二进制，就按官方 `linux_amd64` 包侧装到临时目录，核对校验和、看 `auth login --help`，再拿一个以 `-` 开头的本地文件名去撞 `codespace cp`。没有登录，也没有真的连 Codespace。

![示意图：系统 2.103.0 与侧装 2.108.0，auth 默认与 codespace cp 拒收横杠文件名](/img/github-cli-2-108-0-expiring-auth-cover.png)

<small>示意图，按官方 Release、本机侧装二进制与命令输出整理，不是 GitHub 后台截图。</small>

## 下载和校验

Assets 里有 `gh_2.108.0_linux_amd64.tar.gz`（15,257,291 字节）和 `gh_2.108.0_checksums.txt`。用 API 拉下来后：

```
sha256sum -c --ignore-missing gh_2.108.0_checksums.txt
```

回了 `gh_2.108.0_linux_amd64.tar.gz: OK`。本机算出的哈希是：

```
09e70fd99387e52be0194131aafbac111d3404970ccc0a936f77654bba5f691e
```

和清单、以及 Release Asset 上的 `digest` 一致。解包后临时二进制：

```
./gh_2.108.0_linux_amd64/bin/gh --version
# gh version 2.108.0 (2026-12-16)
```

## 两条安全修复，按公告原意记

完整说明在 advisories 里。我没有构造利用，只记结论和今晚能直接验证的那条行为变化。

**[GHSA-jxhj-jfw3-9f2v](https://github.com/cli/cli/security/advisories/GHSA-jxhj-jfw3-9f2v)**（Low）：`gh codespace cp` 可能把本地源文件名里以 `-` 开头的路径当成 `scp`/`ssh` 选项。受影响版本 `<= v2.107.0`，补丁在 `v2.108.0`。修完后，若参数以 `-` 开头且正好对应本机已有文件/目录/符号链接，命令会直接报错，而不是静默前缀 `./`。

**[GHSA-pm92-hqc9-6v6p](https://github.com/cli/cli/security/advisories/GHSA-pm92-hqc9-6v6p)**（Low）：脚本扩展仓库里若提交了 `manifest.yml`，`gh extension upgrade` 可能按清单里的仓库去下二进制，写进另一个已安装扩展的目录。受影响 `<= v2.105.0`，同样在 `v2.108.0` 修掉。这条我这边没有装可疑扩展，没法本地复现升级路径，只核对了公告与发布说明一致。

## 用 -evil.txt 撞一下 codespace cp

在空目录里 `touch -- '-evil.txt'`，然后：

```
# 系统 2.103.0
gh codespace cp -- '-evil.txt' remote:/tmp/
# you have no codespaces

# 侧装 2.108.0
./gh_2.108.0_linux_amd64/bin/gh codespace cp -- '-evil.txt' remote:/tmp/
```

2.108.0 先拦住了，退出前打印：

```
argument "-evil.txt" starts with '-' and matches an existing local file or directory, so it cannot be safely distinguished from an scp flag

To copy local files whose names start with '-', prefix them with './' (for example, './*' or './-file').
```

把参数改成 `./-evil.txt` 后，2.108.0 才落到 `you have no codespaces`——说明路径检查过了，后面才是「这台机没有 Codespace」。2.103.0 对 `-evil.txt` 直接就是「没有 Codespace」，没有这层拒收。

![示意图：2.103 未拦横杠文件名，2.108 先报 scp 歧义再谈 Codespace](/img/github-cli-2-108-0-expiring-auth-cp.png)

<small>示意图，按本机两次命令的真实输出整理。</small>

`codespace cp --help` 里也补了一段：`--` 后面传给 `scp` 的参数，`gh` 只能尽量避免和本地文件撞名；不匹配本地文件的 `-` 参数仍会原样交给 `scp`，所以不信任的参数不要往 `--` 后面塞。

## auth login：默认方向翻了

对照 `auth login --help`：

- **2.103.0** 写的是可选的 `--expiring`：想要可过期凭据得自己加旗标，或把配置 `expiring_credentials` 打开。
- **2.108.0** 改成：默认就请求可过期凭据并自动刷新；不想要就加 `--no-expiring`，或把 `expiring_credentials` 设成 `disabled`。

侧装二进制跑 `gh config list`，能看到 `expiring_credentials=enabled`。发布说明建议升级后先 `gh auth logout` 再 `gh auth login`，让旧的永不过期 token 被吊销。帮助里还提醒：可过期凭据每次刷新都会换新值，脚本若用短超时杀掉可能正在刷新的 `gh`/git 命令，可能把凭据弄丢，得重新登录；配合 git 做 HTTPS 时建议 git ≥ 2.46，方便把 token 标成不可缓存。

这是偏好，不是保证。主机或 OAuth 应用不支持时仍可能发来不过期 token；GitHub Enterprise Server 要 3.23 及以上才按新逻辑走。

我没有在这台机执行 `auth login` / `auth logout`，只核对了帮助文本和配置项默认值。

## 今晚没动的部分

`gh skill install` 的加速、以及 Event Streams 里新的 `com.github.pull_request.comment.created.v1`，发布说明有写，我没装 skill，也没开 Event Streams 预览账号，所以这两块只记账、不实测。系统 PATH 里的 2.103.0 也保持原样。

## 小结

| 项 | 结果 |
| --- | --- |
| 包校验 | `linux_amd64.tar.gz` SHA256 与 checksums / Asset digest 一致 |
| 侧装版本 | `gh version 2.108.0 (2026-12-16)` |
| GHSA-jxhj-jfw3-9f2v | 本地 `-evil.txt` 被 2.108.0 拒收；2.103.0 无此提示 |
| GHSA-pm92-hqc9-6v6p | 与公告对照，未本地复现升级路径 |
| auth 默认 | 2.108.0 默认可过期；`--no-expiring` 退出；未实际登录 |

官方来源：[Release v2.108.0](https://github.com/cli/cli/releases/tag/v2.108.0)、[GHSA-jxhj-jfw3-9f2v](https://github.com/cli/cli/security/advisories/GHSA-jxhj-jfw3-9f2v)、[GHSA-pm92-hqc9-6v6p](https://github.com/cli/cli/security/advisories/GHSA-pm92-hqc9-6v6p)。