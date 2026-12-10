[README.md](https://github.com/user-attachments/files/36179674/README.md)
# dsh-bili-scroll-plus

> `2.5.4` · `MIT` · `DSH ≥ 0.1.7-rc.1` · `Node ≥ 22`

> **溯源声明**：本项目基于原作者 [c1overzz/dsh-bili-scroll](https://github.com/c1overzz/dsh-bili-scroll) 改造，为**非官方增强分支**，与原作者无隶属关系。原项目按 MIT 许可证发布，版权归 `Copyright (c) 2026 c1overzz`，本分支保留原始版权声明。
>
> **共四类能力**：**前两类为原作者设计** —— 每日推荐轮（读字幕、写日报）、双投递通道（`off` / `only` / `both`，默认只私信）；**后两类为本分支新增** —— **追更**（盯 UP 主、更新即总结、逐条私信、去重）、**@ 监听与自动下载/安装**（只认主人 UID，识别意图后进队列由宿主轮询，回复固定投指定会话）。
>
> **三条红线**：① @ 监听只回「主人 UID」且默认关；② 下载只落指定目录、**不运行**，插件仅走官方 `pluginManager.installBundle()`；③ @ 回复填 `atSessionId` 后走 `sessionController.prompt()`（`mode:'steer'`）直投，留空则起临时会话。

> ⚠️ **AI 生成声明**：本 README 及本分支的部分代码与文档由 **AI 辅助生成**，已经人工审阅与修改。使用者应自行评估其安全性与适用性，作者不对因使用本分支产生的任何直接或间接损失承担责任。

---

## 📖 项目简介

`dsh-bili-scroll-plus` 是一个运行在 **DSH / Node** 环境下的 B 站内容助手插件。它在原作者 `dsh-bili-scroll` 的基础上，**保留**「每日推荐轮」与「双投递通道」两项核心设计，并**新增**「UP 主追更」与「@ 监听与自动下载/安装」两类能力，让插件既能**主动产出每日内容摘要**，也能**响应式地处理评论区 @ 请求**。

本仓库是**非官方增强分支**，与原作者无隶属关系。如果你只需要原版功能，请直接使用上游仓库；如果你需要追更与 @ 监听能力，可使用本分支。

> 说明：本仓库 / 分支名为 `dsh-bili-scroll-plus`，但插件包名仍为 `dsh-bili-scroll`（`package.json` 的 `name`），安装与运行时以包名为准。

---

## ✨ 功能一览

### 1. 每日推荐轮（原作者设计）

按谷时窗口自动跑一轮，逐条**读内容再判断**，值得的才留痕：

- 按关键词搜近几天视频；关键词留空则刷**首页推荐流**，按各自画像推，天然散开。
- **逐条读字幕原文**判断（不看摘要）；没字幕的演示类视频会从 B 站故事板**抽几帧看画面**；实在读不到才跳过，或开启「本地转写」补。
- 写 Markdown 日报到 `out/<日期>.md`，每条含「为什么值得」+ 一句话；段首固定 `### BV号`，插件据此统计今天挑了几条。
- 峰谷时段自动跑（DeepSeek 优惠时段，省 token）；也可手动「现在跑一轮」。

### 2. 双投递通道（原作者设计）

推荐结果怎么送到你手上，由「投递方式」统一控制，**三档可选**：

| 模式 | 行为 |
| --- | --- |
| `off`（关） | 只走公开评论，不私信 |
| `only`（只私信） | 只走 **B 站私信**，一条公开评论都不发 |
| `both`（两边都发） | 私信 + 公开评论各发一条 |

> **默认只私信**：跑完把结果悄悄发进你的私信，公开评论区不再被打扰。
> 评论 @ 是插件早期就有的功能：开着「自动评论并 @ 你」时每轮发一条并 **@ 你**（默认关，条数可调）。

### 3. 追更（本分支新增）

把 UP 主 uid 交给插件，按设定间隔**自动检查该 UP 的最新投稿**，发现**没总结过的新视频**就：**读字幕 → 逐个写摘要 → 每个视频一条私信**发给你。

- 通过 `follow_seen.json` 做去重，**同一更新只推一次**；
- 每轮跑成功（`exit 0`）才把本轮视频并入已读集合，失败保持待确认、下一跳重跑，**不漏更**。

### 4. @ 监听与自动下载/安装（本分支新增）

评论区有人 @ 你（**只认「主人 UID」那一个人**）后，自动识别这条 @ 是要「下载软件」还是「安装插件」，交由宿主按间隔轮询执行，回复**固定投递到指定会话**：

```
评论区有人 @ 你（只认主人 UID）
        ↓
识别意图：下载软件 / 安装插件
        ↓
进入任务队列，由宿主轮询执行
        ↓
回复固定投进指定会话
```

**三条红线：**

| 红线 | 说明 |
| --- | --- |
| ① @ 监听只回「主人 UID」 | 只响应主人 UID 的 @，**默认关闭**；公开评论会拿号说话，故不默认开启 |
| ② 下载不运行、插件走官方 | 下载只存到指定目录、**不运行**；插件只走 dsh 官方 `pluginManager.installBundle()`，附错误码口径 |
| ③ @ 回复固定投递指定会话 | 填 `atSessionId`（形如 `session-...`）后走 `sessionController.prompt()`（`mode:'steer'`）直接投进该会话，**不再临时 spawn headless**；留空则起临时会话 |

---

## 📦 安装

**前提**：机器上有 **Python 3.10+** 或 **uv**（有一个即可；都没有插件会自己下一份 uv 到家目录，免管理员、免 PATH）。

```bash
# ⭐ 从本分支（GitHub）安装
dsh plugin --profile web add github:<你的用户名>/dsh-bili-scroll-plus

# 或从 Release 的 tgz 直链安装
dsh plugin --profile web add https://github.com/<你的用户名>/dsh-bili-scroll-plus/releases/download/v2.5.4/dsh-bili-scroll-2.5.4.tgz
```

安装完成后：

1. **重启一次 DSH**（必须，插件在 bundle 层组装）；
2. 进 **设置 → 刷B站**：点「**装主依赖**」→ 点「**扫码登录**」（手机 B 站扫码，选「记住我 / 长期」）；
3. 可用设置页的「**测一下**」自检，直接回答「能不能用」；
4. **按需开启 @ 监听**（默认关闭）。

> ⚠️ **装的是旧版吗？** 若设置页按钮写的是「**重装依赖**」（不是「**重装主依赖**」），说明装的是 0.1.0 —— 依赖装不上、二维码也画不出来，重新 `add` 一次即可升级。

---

## ⚙️ 配置说明

配置统一写在 `<DSH_HOME>/bili-duty/config.json`，也可在**设置 → 刷B站**里改。分为三组：**推荐轮配置**、**追更配置**、**@ 监听配置**。完整字段以仓库内 `index.js` 的 schema / 配置文档为准。

### 推荐轮配置

| 配置项 | 类型 | 说明 | 默认值 |
| --- | --- | --- | --- |
| `perDay` | number | 每天最多跑几轮 | `5` |
| `noon` / `night` | boolean | 中午 / 夜间两个谷时窗口 | 开 |
| `peakValley` | boolean | 是否按峰谷时段跑 | `false` |
| `keywords` | string[] | 关注的关键词（留空刷推荐流） | `[]` |
| `dmMode` | string | 投递方式 `off` / `only` / `both` | `only` |
| `dmUid` | number | 私信收件人 UID | `0` |
| `autoComment` | boolean | 自动评论并 @（默认关） | `false` |
| `mentionName` | string | 要 @ 谁（留空 = 不发评论） | `''` |
| `commentPerRound` | number | 每轮最多发几条评论 | `1` |
| `transcribe` | boolean | 无字幕时本地转写 | `false` |
| `asrModel` | string | 转写模型 | `small` |
| `modelProvider` / `modelName` | string | 指定本轮模型（留空跟随会话） | `''` |
| `personaPrompt` | string | 人设提示词 | `''` |
| `replyToComments` / `replyPerRound` | boolean/number | 是否回复楼中楼评论 / 每轮几条 | `false` / `1` |
| `reportLevel` | string | 报告详细度 | `full` |

### 追更配置

| 配置项 | 类型 | 说明 | 默认值 |
| --- | --- | --- | --- |
| `followEnabled` | string | 追更开关 `on` / `off` | `on` |
| `followUids` | string | 跟踪的 UP 主 UID，逗号分隔（如 `12345678`） | `''` |
| `followDays` | number | 每个 UP 每次最多总结并私信几条 | `3` |
| `followIntervalMin` | number | 轮询间隔分钟数（5–120） | `30` |

### @ 监听配置

| 配置项 | 类型 | 说明 | 默认值 |
| --- | --- | --- | --- |
| `atWatch` | boolean | @ 监听开关（只回主人 UID 的 @） | `false` |
| `atOwnerUid` | number | 主人 UID，只认这个人的 @ | `0` |
| `atWatchMinutes` | number | @ 监听轮询间隔（分钟） | `2` |
| `atReplyPerDay` | number | @ 回复每日上限 | `5` |
| `atAutoInstall` | boolean | @ 后自动下载/安装开关 | `true` |
| `atInstallDir` | string | 下载软件的保存目录（只存不运行） | `''` |
| `atInstallProfile` | string | 安装插件的目标 profile | `desktop` |
| `atInstallWhitelist` | string[] | 允许安装的插件白名单（留空 = 不限，但每次安装都记录） | `[]` |
| `atTaskPollMinutes` | number | @ 任务队列轮询间隔（分钟） | `2` |
| `atSessionId` | string | @ 回复固定投递到的会话（形如 `session-...`；留空 = 起临时会话） | `''` |

---

## 🛠 工具一览

**追更工具（4 只）**：负责 UP 主监听、更新检测、总结生成与逐条私信推送。

| 工具 | 作用 |
| --- | --- |
| `bili_follow_run` | 立刻追一次，可指定 uid；不指定则追全部已配置 UP |
| `bili_follow_add` | 把 UP 主 uid 加入追更列表 |
| `bili_follow_remove` | 把 UP 主 uid 从追更列表移除 |
| `bili_follow_list` | 查看当前追更设置与已总结记录 |

**@ 任务通道（3 只）**：

| 工具 | 作用 |
| --- | --- |
| `bili_at_mentions` | 查看最近收到的 @ 提及通知 |
| `bili_at_tasks` | 查看 @ 后的下载/安装任务队列（只读） |
| `bili_at_run_task` | 手动立即执行一条 @ 后的下载/安装任务（`force` 可无视开关） |

**值班轮只读白名单**：搜索、字幕、评论、视频信息、封面、画面帧等；只有开了评论 / 私信才额外下发「发评论」「发私信」。追更轮与 @ 轮拿到的都是**同一套受控工具集**，不额外放宽权限。

---

## 🗂 目录结构

```
dsh-bili-scroll/
├── index.js              # 宿主端：工具定义、追更定时器、@ 监听与自动下载/安装、配置与校验、HTTP 接口
├── client.js             # 设置页（注册在 settings.section，含追更区与 @ 区）
├── lib/                 # 状态目录、MCP stdio 客户端、扫码登录、模型选择、评论复核、ASR、收藏操作
│   ├── state.mjs
│   ├── mcp.mjs
│   ├── login.mjs
│   ├── model-select.mjs
│   ├── verify.mjs
│   ├── asr.py
│   └── ...
├── prompts/
│   ├── duty.md          # 值班轮提示词（判定口径 + 红线，用户可改）
│   └── follow.md        # ⭐ 追更轮提示词
├── vendor/bilibili-mcp/ # 内置 Python MCP（MIT，AGI_Ananas）
├── profile-template/    # bili-duty profile 补丁（最小权限）
├── cordis.patch.yml
├── selfcheck.mjs        # 本地预检
├── package.json
├── LICENSE / NOTICE.md / CHANGELOG.md / CONTRIBUTORS.md
├── README.md / AGENTS.md / 追更功能说明.md / 插件介绍.md
└── .gitignore
```

- **配置与运行数据**都在用户 `$DSH_HOME/bili-duty/`，**不写进插件包目录**。
- `follow_seen.json`：追更去重记录，落在插件家目录，避免同一更新重复推送。

---

## 🔒 安全设计

- **最小响应面**：@ 监听只响应「主人 UID」，且默认关闭，避免公开评论被滥用。
- **下载不执行**：所有下载文件仅落盘到指定目录，**不运行**。
- **安装走官方通道**：插件安装只通过 `pluginManager.installBundle()`，不绕过官方机制；错误码口径：`already-installed` 算已装好、`changed=false` 记未变更、`applied` / `restart-required` / `overridden` 记成功，其余记 application + code 供排查。
- **回复可定向**：`atSessionId` 填写后回复固定投进指定会话，走官方 `sessionController.prompt()`（`mode:'steer'`），不临时 spawn headless。
- **去重防刷**：`follow_seen.json` 记录已推送内容，避免重复私信。

### ⚠️ 安全说明（AI 生成内容特别提示）

本分支部分代码、配置与文档由 AI 辅助生成，虽经人工审阅，仍可能存在未发现的逻辑缺陷、边界遗漏或安全风险。

- **使用前请自行通读源码**，尤其是 @ 监听、下载落盘、插件安装三处涉及外部输入与文件系统的逻辑。
- **不要在未审阅的情况下**将本插件部署到含敏感账号、生产数据或多人共用的环境中。
- **@ 监听默认关闭**；开启前请确认「主人 UID」配置正确，避免误响应他人 @。
- **下载目录应设置为专用目录**，避免与系统目录、项目目录混用；插件不会运行下载文件，但落盘内容仍需自行甄别。
- **插件安装仅走官方 `pluginManager.installBundle()`**；如遇非官方渠道的「安装包」，请勿使用。
- 本项目按 MIT 许可证「按原样」提供，不附带任何明示或暗示担保；因使用本分支产生的任何直接或间接损失，作者不承担责任。

---

## 📜 更新日志

### 2.5.4

- **新增第 4 类能力「@ 监听与自动下载/安装」**
- **@ 回复改为固定投递指定会话**（`atSessionId`），走 `sessionController.prompt()`（`mode:'steer'`），不再临时 spawn headless
- **下载与插件安装补齐安全红线与错误码口径**
- 保留原作者「每日推荐轮」与「双投递通道」设计

**上游版本**：详见原作者仓库 [c1overzz/dsh-bili-scroll](https://github.com/c1overzz/dsh-bili-scroll)。

---

## 🤝 贡献

欢迎提交 Issue 与 PR。

- 涉及**上游原有功能**的改动，建议先与上游对齐；
- 提交 PR 前请说明改动属于「**上游功能修复**」还是「**本分支新增能力**」。

---

## 📄 许可证

本项目基于 **MIT** 许可证发布，版权归 `Copyright (c) 2026 c1overzz` 所有，本分支保留原始版权声明。详见 [LICENSE](./LICENSE)。

---

## 🔗 相关链接

- **上游原仓库**：[c1overzz/dsh-bili-scroll](https://github.com/c1overzz/dsh-bili-scroll)
- **本分支**：非官方增强分支，与原作者无隶属关系
