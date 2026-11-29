---
title: 1Password 昨天通报安全事件：员工企业 GitHub 账号被盗，官方称密码库没被动到
date: 2026-11-26 23:30:00
updated: 2026-11-26 23:30:00
permalink: posts/2026/11/26/1password-nov-2026-security-incident/
categories:
  - 开发运维
tags:
  - 1Password
  - 安全
  - 软件
  - GitHub
description: 1Password 官方博客日期写成 2026-11-25，通报一名员工的企业 GitHub 账号被盗，攻击者借此向后台推送恶意代码，并拷走一部分用户的姓名、邮箱等账户管理数据。官方称密码库、保护密钥、账户密码和 Secret Key 均未受影响，应用和服务正常，用户不必在账户里更新任何东西，但需小心钓鱼。BleepingComputer 与 TechCrunch 同日转述了这篇公告。我没有登录或操作任何 1Password 账户，下面只是把公开写出来的东西理一遍。
cover: /img/1password-nov2026-cover.png
---

昨天刷到 1Password 的安全通报，标题长得离谱，就是一整句：[Update on a security incident involving 1Password’s backend systems. Customer vaults were not affected and all vault contents remain secure.](https://1password.com/blog/update-on-nov-2026-security-incident) 页面日期 November 25, 2026，元数据里的 `article:published_time` 是 2026-11-25T00:00:00.000Z，折成新加坡时间 08:00。整整齐齐的零点，明显是占位，我就只认日期。

别家当天就跟了，我顺手都翻了。[TechCrunch](https://techcrunch.com/2026/11/25/1password-said-hackers-broke-into-its-internal-systems-but-customer-passwords-are-safe/) 标 10:49 AM PST · November 25, 2026，折成新加坡时间是 11 月 26 日 02:49。[BleepingComputer](https://www.bleepingcomputer.com/news/security/1password-customer-data-stolen-after-employee-github-account-breach/) 写 November 25, 2026，04:33 PM，没标时区，我就不折了。1Password 社区里员工发的那份是 2026-11-25T17:33:26.000Z，也就是新加坡时间 11 月 26 日 01:33。

说清楚，我没登录也没碰任何 1Password 账户，纯粹是翻公开资料。人数、入侵途径官方没说，我也不瞎补。

![示意图：1Password 通报事件](/img/1password-nov2026-cover.png)

<small>示意图，根据官方通报画的，不是截图。</small>

## 怎么出的事

11 月 19 日他们开始查，发现有人可能拿到了一名员工的企业 GitHub 账号。按官方的意思，攻击者拿这个号看了源码，往后台服务里塞了恶意代码，顺手下了一批客户的管理数据，也就是登录用的姓名邮箱，外加官方叫 non-secret 的内部账户元数据。密码库那边他们就一句话：没碰过，也没对攻击者开放。

BleepingComputer 和 TechCrunch 讲的差不多。TechCrunch 多写了一句，员工那个号怎么丢的目前不清楚，1Password 发言人当时没回。这块就是空白，别脑补。

## 拷走了什么，没动什么

被下载的是「一部分用户」（a subset of our users）的账户记录：姓名邮箱，账户和用户标识符，账户创建时间和上次登录时间，公钥（官方说本来就公开），Secure Remote Password 协议参数（官方说拿去也登录不了），某些邀请、开通、账户恢复邮件链接里的 token，还有版本号、文件数字标识符这类内部元数据。「一部分」到底几个人？没说。TechCrunch 问了也没答，通没通知也没讲。

邮件链接里那个 token 我挺在意的。官方为它单独写了一段，大意是：它出现在开通邀请或账户恢复的邮件里，开通邀请点名是 SCIM Bridge 或 Hosted Provisioning 用的。光有 token 进不去，还得走 SSO，或者输发到注册邮箱的六位验证码。卡在这个状态的人很少，已经单独通知了。验证码也顺手从六位数字改成十位字母数字，按原话，这样暴力猜 practically impossible。

私有仓库的源码也被拷了，CI/CD 系统也进去过，里面有产品运行要用的基础设施密钥。官方的口径是源码不算客户数据，里面没有用户密钥，凭证已经开始全面轮换，服务、可用性、产品安全都不受影响。

没动的部分官方点了名：密码库和里面的条目，保护密码库的密钥，账户恢复密钥，应用和浏览器扩展。账户密码和 Secret Key 他们本来就不存。应用和服务照常运行，用户不用去账户里改东西。

另外两家的说法能对上一大半。BleepingComputer 列的被拷资料和官方一致，也写了密码库、保护密钥没破。TechCrunch 确认了姓名、登录邮箱、账户创建和上次登录时间被拿，密码库 at no point 对攻击者开放。SRP 参数、邀请 token、CI/CD 这几条 TechCrunch 没逐条写，我只照官方原文记，不算三家都核对过。

![示意图：被拷资料与未受影响范围](/img/1password-nov2026-scope.png)

<small>示意图，同样根据官方通报整理，不是后台截图。</small>

## 官方干了啥，让你注意啥

被盗的 GitHub 账号禁了，被盗 token 吊销了，攻击者建的访问清掉了，所有可能暴露的内部凭证轮换或吊销，内部 GitHub、CI/CD、终端的控制收紧，还加了针对这类攻击的检测。官方说没发现有人拿开通 token 去接管账户，也请了独立的网络安全专家来核验。结尾留了句话，之后要更正就改这篇。

给用户的提醒挺朴素。自称 1Password、讲邀请或账户恢复的陌生邮件、短信、电话，先别信。1Password 不会找你要账户密码或 Secret Key，这俩只该输在官方应用或官网里，而且得自己打开应用、自己敲网址。Secret Key 只有新设备、新浏览器第一次登录才要。觉得可疑就发 support@1password.com。

BleepingComputer 还提了一嘴，姓名和邮箱落到别人手里，可能被拿去精准钓鱼。这是他们的判断，官方没说已经有后续攻击，不过官方自己也把钓鱼放在了提醒第一条。

这篇就是记一下公开写出来的范围和建议，不是叫你继续用，也不是叫你换主密码。要看最新的去看[官方通报](https://1password.com/blog/update-on-nov-2026-security-incident)，他们后面改了就以那边为准。
