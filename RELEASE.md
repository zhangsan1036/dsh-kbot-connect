# dsh-kbot-connect — 发布与收录说明

本文说明这份插件现在放在哪、怎么被别人搜到、以及商店收录要等多久。

## 仓库

- GitHub：https://github.com/zhangsan1036/dsh-kbot-connect
- 包名：`dsh-kbot-connect`，版本 `0.2.0`，许可证 MIT
- 默认分支：`main`

## 功能一句话

把浏览器里的 Kbot 接成 DSH 的 LLM provider（provider id `kbot`），同时在本机开一个 loopback 的 OpenAI 兼容端点，`curl`、IDE、任何 OpenAI SDK 都能直接调。运输层是 CDP + 页面原生桥，复用已登录的客户端，不碰上游签名。

## 怎么被插件商店收录

DSH 里的第三方插件商店（dsh-plugin-shop）不实时扫 GitHub，它每天从公共 npm registry 和带话题的 GitHub 仓库构建一次静态目录。想进目录，满足下面任一条：

1. npm 包带收获关键词：`package.json` 的 `keywords` 里有 `dsh-plugin` 或 `deepseek-harness`；
2. 不发包，GitHub 仓库加同名 topic：`dsh-plugin` 或 `deepseek-harness`，并在根目录保留带 `name` 和 `dsh.bundle` 的 `package.json`；目录会把默认分支的 commit 钉成版本。

本仓库两条都做了：

- `package.json` 已写入 `dsh-plugin`、`deepseek-harness`、`dsh`、`llm-provider`、`openai-compatible`；
- 仓库已打 topics：`dsh-plugin`、`deepseek-harness`、`dsh`、`llm-provider`、`openai-compatible`。

不需要给商店项目提 PR，也不需要提交申请，构建会自己找到。

## 为什么现在商店里搜不到

线上商店目录的 `builtAt` 还停在 `2026-12-16T15:07:18.322Z`，关键词和 topic 是 12-18 才补齐的，还没赶上最近一次每日构建。等下一次构建跑完（通常 24 小时内，构建时间以 `https://LivXue.github.io/dsh-plugin-shop/v1/index.json` 的 `builtAt` 为准），搜 `dsh-kbot-connect` 就能出来。在那之前只能从仓库装。

## 立刻安装（不等商店）

```powershell
dsh plugin --profile web add github:zhangsan1036/dsh-kbot-connect
```

装完重启 DSH。默认 `autoLaunch: false`：插件只连已经开了调试端口的浏览器窗口，不会自己拉起或重启窗口、也不弹额外窗口；需要自动拉起就在 profile 里把 `autoLaunch` 改成 `true`（会强关已有窗口，未保存状态会丢）。

## 许可与致谢

MIT。基于 [curo22/dsh-quark-connect](https://github.com/curo22/dsh-quark-connect)（Copyright (c) 2026 curo22）修改，保留原许可证与版权声明；本仓库仅调整了包名、provider 标识、默认配置与展示文案。
