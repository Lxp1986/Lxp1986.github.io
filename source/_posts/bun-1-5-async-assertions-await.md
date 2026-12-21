---
title: Bun 1.5 的 .resolves 不再等 Promise 落地，没写 await 的测试在 1.5.0 上会先往下跑
date: 2026-12-21 23:20:00
updated: 2026-12-21 23:20:00
permalink: posts/2026/12/21/bun-1-5-async-assertions-await/
categories:
  - 开发运维
tags:
  - Bun
  - JavaScript
  - 测试
  - 教程
description: "Bun 1.5 于 2026-12-18T22:02:22Z（北京时间 12 月 19 日 06:02）发布。breaking changes 写明 bun test 的 .resolves、.rejects 和异步函数上的 toThrow() 现在返回 Promise，不 await 时后面的代码先执行。本机把 linux-x64 包解到临时目录，与 1.4.4 对照：同一份没写 await 的测试在 1.4.4 通过、在 1.5.0 失败，补上 await 后两边都通过；等不到结果的顶层 await 在 1.5.0 退出码 13；Bun.serve 和 bun build 默认改为生产模式。"
cover: /img/bun-1-5-async-assertions-await-cover.png
---

Bun 1.5 在 12 月 18 日发布，[GitHub Release](https://github.com/oven-sh/bun/releases/tag/bun-v1.5.0) 的发布时间是 2026-12-18T22:02:22Z，换算成北京时间是 12 月 19 日早上 6:02。官方博客 [Bun 1.5](https://bun.com/blog/bun-v1.5) 开头讲的是新的 `bun compile`，可以把 TypeScript 和 JavaScript 提前编译成机器码。往下翻到 breaking changes，第一条以外还有一句：`bun test` 里的 `.resolves`、`.rejects` 和异步函数上的 `toThrow()`，以前会一直等到 Promise 落地，现在直接返回一个 Promise，不 `await` 的话，后面的代码会先执行。

这台机器上的 bun 是 1.4.4，我把 1.5.0 的 linux-x64 包解到临时目录，两个版本对着跑了一遍。

![Bun 1.5 官方博客页面截图](/img/bun-1-5-async-assertions-await-cover.png)

<small>截图来源：https://bun.com/blog/bun-v1.5 ，2026-12-21 晚用无头 Chrome 截取。</small>

## 下载和校验

```
curl -sSLO https://github.com/oven-sh/bun/releases/download/bun-v1.5.0/bun-linux-x64.zip
curl -sSLO https://github.com/oven-sh/bun/releases/download/bun-v1.5.0/SHASUMS256.txt
curl -sSLO https://github.com/oven-sh/bun/releases/download/bun-v1.5.0/SHASUMS256.txt.asc
sha256sum -c --ignore-missing SHASUMS256.txt
```

```
bun-linux-x64.zip: OK
```

签名文件是 clearsigned 的，要用 `gpg --verify SHASUMS256.txt.asc`，当成 detached 签名去验会报 `Packet type 63 not allowed`。我这边的结果是：

```
gpg: Signature made Sat Dec 19 06:06:01 2026 HKT
gpg:                using EDDSA key F3DCC08A8572C0749B3E18888EAB4D40A7B22B59
gpg: Can't check signature: No public key
```

本机钥匙串里没有这把公钥，签名没验成，只核对了哈希。解开以后 `./bun-linux-x64/bun --revision` 输出 `1.5.0+9749a871a`，PATH 里的 `bun --version` 还是 `1.4.4`。

## .resolves 后面的代码

测试文件 `order.test.ts`：

```ts
import { expect, test } from "bun:test";

const saved: string[] = [];
const save = async (u: string) => {
  await Bun.sleep(20);
  saved.push(u);
  return true;
};

test("saves", () => {
  expect(save("levi")).resolves.toBe(true);
  console.log("after assertion, saved =", saved.length);
  expect(saved).toHaveLength(1);
});
```

1.4.4 跑，通过：

```
after assertion, saved = 1
(pass) saves [20.36ms]
```

换成 1.5.0：

```
after assertion, saved = 0
...
error: expect(received).toHaveLength(expected)

Expected length: 1
Received length: 0
...
(fail) saves [0.40ms]
```

`after assertion` 打印时 `saved` 还是 0，说明那行 `.resolves` 没有等 20 毫秒的 `Bun.sleep`。整个文件 3 毫秒就跑完了，1.4.4 要 20 多毫秒。

按官方说的补上 `await`，回调也改成 `async`：

```ts
test("saves", async () => {
  await expect(save("levi")).resolves.toBe(true);
  console.log("after assertion, saved =", saved.length);
  expect(saved).toHaveLength(1);
});
```

1.5.0 和 1.4.4 都打印 `after assertion, saved = 1`，都通过。所以旧测试加 `await` 不会影响还在用 1.4 的环境。

还有一种情况：断言本身会失败，而且没 `await`。我写了个 `expect(Promise.resolve(1)).resolves.toBe(2)`，1.5.0 照样报失败，退出码 1，后面的 `console.log("after")` 没打出来。会出问题的是断言能通过、后面的检查依赖它结果的那种写法，失败不一定会被悄悄吞掉，至少这个例子里没有。

## 顶层 await 等不到结果

另一个文件 `tla.ts`：

```ts
console.log("before");
await new Promise(() => {});
console.log("unreachable");
```

1.4.4 一直挂着，我用 `timeout 5` 截断，退出码 124。1.5.0 打印 `before` 之后就退出了：

```
Warning: Detected unsettled top-level await at file:///workspace/blog-20261221/lab/demo/t/tla.ts:2
await new Promise(() => {});
^
```

退出码 13，和博客里写的一样。博客提到，如果以前是靠这种写法让进程一直活着，要改成定时器。

## Bun.serve 和 bun build 默认生产模式

写了个 `fetch()` 里直接 `throw new Error("boom-from-handler")` 的服务，请求后看响应体：

| 版本 | 启动方式 | 状态码 | 响应体 |
| --- | --- | --- | --- |
| 1.4.4 | 默认 | 500 | 50284 字节，含 boom-from-handler |
| 1.5.0 | 默认 | 500 | 21 字节，`Something went wrong!` |
| 1.5.0 | `--hot` | 500 | 50284 字节，含 boom-from-handler |
| 1.5.0 | `NODE_ENV=development` | 500 | 21 字节，`Something went wrong!` |

1.5.0 默认不再给错误页，加 `--hot` 才回来。设 `NODE_ENV=development` 没用，博客也说了这个变量不会打开开发模式。

`bun build` 这边用 React 19.3.1 打包一个 jsx 文件，看产物里是 development 还是 production 版本的 react-dom。1.4.4 默认出来的是 development，1.07 MB；1.5.0 默认是 production，0.61 MB，加 `--development` 才回到 development 的 1.07 MB。

![示意图：Bun 1.4.4 与 1.5.0 在四处行为上的对照](/img/bun-1-5-async-assertions-await-compare.png)

<small>示意图，按本机实际命令输出整理，不是终端截图。</small>

## bun compile 出来多大

`bun compile` 的帮助里写着它是 experimental，相当于 `bun build --compile --aot`。拿一个 8 行的 `Bun.serve` 小服务试：

```
$ bun compile ./server.ts --outfile server-aot
   [60ms]   check  8 lines
   [90ms] compile  server-aot  70.7 MB
$ bun build --compile ./server.ts --outfile server-bundle
 [230ms] compile  server-bundle
```

`ls -l` 看字节数，AOT 的 `server-aot` 是 70651472，旧方式打包的 `server-bundle` 是 161147408，bun 本体 159201928。两个都能起来，`curl` 拿到 `hello from 1.5.0 /x`。

加 `--trim` 以后，AOT 变成 27727952 字节，旧方式 88788432 字节，输出里分别写着 trimmed 42.9 MB 和 70.4 MB。博客在 Other breaking changes 里提到 `bun build --compile` 的可执行文件变大了，可以加 `--trim` 缩小，这里确实能看出来。启动速度我没有测，博客里的 3.5 倍是官方自己的数据。

跑编译产物时有个小坑：对 `./server-aot` 执行 `--version`，它不会打印版本，而是直接把服务启动起来，占着 3210 端口。我是后来看进程列表才发现的，已经停掉。

来源：[GitHub Release bun-v1.5.0](https://github.com/oven-sh/bun/releases/tag/bun-v1.5.0)、[Bun 1.5 官方博客](https://bun.com/blog/bun-v1.5)。
