---
title: ProtectSystem=strict 下的 /run 在 systemd 263 改回只读，Debian sid 已收 263-1
date: 2026-12-20 23:20:00
updated: 2026-12-20 23:20:00
permalink: posts/2026/12/20/systemd-263-protectsystem-run-readonly/
categories:
  - 开发运维
tags:
  - systemd
  - Linux
  - VPS
  - 资讯
description: systemd v263 于 2026-12-17T14:49:07Z（北京时间 12 月 17 日 22:49）发布。NEWS 的不兼容变更写明 ProtectSystem=strict 下 /run/ 现在会正确地变成只读，此前从 v248 起被错误地留成可写；内核 7.0 及以上默认把 net.vsock.child_ns_mode 设为 local，AF_VSOCK 按网络命名空间隔离；发行版在 /usr/ 下预启用的单元，systemctl is-enabled 改报 enabled。Debian sid 已收 263-1，testing 仍是 262.2-1。
cover: /img/systemd-263-protectsystem-run-readonly-cover.png
---

systemd 263 是 12 月 17 日发的，[GitHub Release](https://github.com/systemd/systemd/releases/tag/v263) 上的时间 2026-12-17T14:49:07Z，北京时间 22:49。Phoronix 同一天的报道标题写的是 Initial Rust Code，我本来也以为这版主要看 Rust，结果 Release 正文开头不兼容变更那一节，第一条讲的是 /run：

> /run/ is now correctly read-only under ProtectSystem=strict.

往下看解释：从 v248 起，只要 MountAPIVFS= 生效，/run/ 就被错误地留成可写，ProtectControlGroups=、ProtectKernelTunables=、ProtectProc= 这些设置又都会隐含打开 MountAPIVFS=。挂载命名空间要是跟宿主机共用 /run/，连宿主机的 /run/ 也一起可写。这个毛病从 v248 一直带到 v262。

![systemd v263 Release 页面截图，正文开头是 CHANGES WITH 263 和未来移除计划](/img/systemd-263-protectsystem-run-readonly-cover.png)

<small>截图来源：https://github.com/systemd/systemd/releases/tag/v263 ，2026-12-20 晚用无头 Chrome 截取。</small>

我顺手翻了这台 Debian 13 上的单元文件：

```
$ dpkg -l systemd | tail -1
ii  systemd        257.13-1~deb13u1 amd64        system and service manager
$ grep -ls 'ProtectSystem=strict' /usr/lib/systemd/system/*
/usr/lib/systemd/system/dbus-org.freedesktop.hostname1.service
/usr/lib/systemd/system/dbus-org.freedesktop.locale1.service
/usr/lib/systemd/system/dbus-org.freedesktop.login1.service
/usr/lib/systemd/system/dbus-org.freedesktop.timedate1.service
/usr/lib/systemd/system/systemd-hostnamed.service
/usr/lib/systemd/system/systemd-localed.service
/usr/lib/systemd/system/systemd-logind.service
/usr/lib/systemd/system/systemd-networkd.service
/usr/lib/systemd/system/systemd-timedated.service
```

前面四个 dbus-org.freedesktop.* 是指向后面几个的别名链接，去掉重复，带 ProtectSystem=strict 的单元是五个。logind 写了 `ReadWritePaths=/etc /run`，hostnamed 写了 `ReadWritePaths=/etc /run/systemd`，另外三个没提 /run。这么看，上游自己的单元早就把要写的 /run 路径写明了。NEWS 里说要改的是那些依赖旧行为的服务，办法是 ReadWritePaths= 或 RuntimeDirectory=。用 RootDirectory= 或 RootImage= 的不受影响，那里的 /run/ 仍是私有的可写 tmpfs。

这一节里排在 /run 前面的是 vsock。内核 7.0 及以上，默认的 sysctl.d/50-default.conf 现在设 net.vsock.child_ns_mode=local，PID 1 会在开机早期加载 vsock 模块，赶在多数网络命名空间创建之前生效。之后 AF_VSOCK 按网络命名空间隔开。PrivateNetwork=yes 的服务、独立网络的容器，连不到宿主机上的 vsock 服务，也连不到别的命名空间里打开的虚拟机 vsock 设备。虚拟机里面更干脆，这种命名空间里的进程够不着宿主机，因为 guest 到 host 的传输不区分网络命名空间。本机内核是 6.12，就算换上 263 也够不到 7.0 这条线。

想保留旧行为，NEWS 给的是在排序更靠后的 sysctl.d drop-in 里加一行 `-net.vsock.child_ns_mode`。它只能写一次，通常 initrd 里就已经设好，之后再改报 EBUSY，所以改了得重建 initrd。本机 /usr/lib/sysctl.d 下面只有 coredump、bubblewrap、pid-max 三个文件，没有 vsock。

还有一条跟脚本有关。发行版在 /usr/ 下用 .wants/、.requires/ 或 .upholds/ 链接预先启用的单元，现在会被 systemctl is-enabled 和 systemctl status 报成 enabled。以前报 disabled，模板实例报 static，可开机时服务管理器照样按这些链接把它们拉起来。变的只是报告，但原先退出码是 1 的地方现在会是 0，NEWS 特意点了打包脚本可能会看到这个变化。配套地，systemctl disable 现在能关掉这类单元，办法是在 /etc/ 放一个指向 /dev/null 的同名链接盖住 /usr/ 下那个；systemctl disable 也不再顺手解除 mask。

剩下的零散一些：真实磁盘默认不再加 discard 挂载选项；StandardOutput=file: 碰到悬空符号链接不再创建目标文件，服务以 ELOOP 启动失败；sysext 和 confext 开始拿扩展里的 IMAGE_ID=、IMAGE_VERSION= 跟宿主机 os-release 比；智能卡读卡器的 ID_SMARTCARD_READER 改由 hwdb 设置，initrd 里靠读卡器解加密盘的话得带上 hwdb.bin。Rust 那条，NEWS 说的是可以用 -Drust= 选项构建 Rust 写的程序，第一个 Rust 组件 systemd-keyring-setup 目前标实验性。

再看发行版。Debian [263-1 changelog](https://metadata.ftp-master.debian.org/changelogs//main/s/systemd/systemd_263-1_changelog) 的时间是 Thu, 17 Dec 2026 10:53:41 -0500，北京时间 12 月 17 日 23:53，比上游晚一个小时出头，进 unstable。今晚 [Debian Package Tracker](https://tracker.debian.org/pkg/systemd) 上 unstable 是 263-1，testing 还是 262.2-1，迁移状态 BLOCKED；madison 里 sid 的 riscv64 还挂着 263~rc3-1。trixie 稳定版 257.13-1~deb13u1。

Arch Linux core 还是 262.2，core-testing 里是 262.3，12 月 19 日更新。[Fedora Packages](https://packages.fedoraproject.org/pkgs/systemd/systemd/) 上 Rawhide 263-1.fc46，Fedora 45 稳定版 262.2-1.fc45。Ubuntu 查的是 Launchpad，26.04 LTS 的 updates 是 259.9，26.10 是 261.3；开发中的 27.04 Tenacious，263-1ubuntu1 在 2026-12-18T20:05:49Z 进了 Proposed，Release 里还是 263~rc1-1ubuntu2。

![示意图：systemd 263 在 Debian、Ubuntu、Fedora、Arch 各版本库中的位置](/img/systemd-263-protectsystem-run-readonly-distros.png)

<small>示意图，按 2026-12-20 晚查询的 Debian Package Tracker、Launchpad、Fedora Packages 和 Arch Linux 软件包页整理，不是网页截图。</small>

19、20 号 systemd 又发了几个稳定分支的小版本：v262.3、v261.6、v260.8，20 号 14:29 UTC 还有 v259.12。这几个 Release 页面上都只有一行 Full Changelog 链接。

来源：[systemd v263 Release](https://github.com/systemd/systemd/releases/tag/v263)、[Phoronix](https://phoronix.com/news/systemd-263)、[Debian systemd changelog](https://metadata.ftp-master.debian.org/changelogs//main/s/systemd/systemd_263-1_changelog)、[Debian Package Tracker](https://tracker.debian.org/pkg/systemd)、[Fedora Packages](https://packages.fedoraproject.org/pkgs/systemd/systemd/)。
