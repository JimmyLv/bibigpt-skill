# bibigpt-skill — Video Summarizer Agent Skill

给 **Claude Code / Codex / ChatGPT / OpenClaw / Cursor** 用的视频总结 Agent Skill。YouTube、B 站、播客、本地文件走同一条 `bibi` CLI，也可接托管 MCP。

让 AI Agent 拥有「看视频、听音频、管资料库、跟订阅、看画面」的能力。**多份 skill，同一条 `bibi` CLI，同一个 BibiGPT 账号。**

[BibiGPT](https://bibigpt.co) 是国内 Top 1 的 AI 音视频助理。本仓库把已有 MCP / CLI 拆成 agent 能分别发现的 skill，不对标去发明我们没有的能力。

| Skill | 何时用 |
|---|---|
| `bibi` | 看视频：总结、转写、章节 |
| `bibi-library` | 已保存视频、笔记、合集、库内搜索 |
| `bibi-feed` | 订阅频道、拉最新、标记已读 |
| `bibi-vision` | 画面 / OCR / 幻灯片、思维导图 |

`npx skills add JimmyLv/bibigpt-skill` **仍然安装 `bibi`**（不破坏旧 onboarding）。sibling 用 `--skill`：

```bash
npx skills add JimmyLv/bibigpt-skill --skill bibi-library
npx skills add JimmyLv/bibigpt-skill --skill bibi-feed
npx skills add JimmyLv/bibigpt-skill --skill bibi-vision
```

Agent 落地页：[bibigpt.co/mcp](https://bibigpt.co/mcp)。各助手安装页：[bibigpt.co/agent](https://bibigpt.co/agent)。

### 一键装成插件（MCP + 4 份 skill，首次使用走 OAuth 登录）

| 宿主 | 命令 |
|---|---|
| Claude Code | `/plugin marketplace add JimmyLv/bibigpt-skill` → `/plugin install bibi@bibigpt` |
| Codex | `codex plugin marketplace add JimmyLv/bibigpt-skill` → `codex plugin add bibi@bibigpt` |
| Gemini CLI | `gemini extensions install https://github.com/JimmyLv/bibigpt-skill`，再 `/mcp auth bibigpt` |
| Cursor / GitHub Copilot | 仓库自带 `.cursor-plugin/` 与 Agent Plugins 清单（`plugin.json` + `mcp.json`）；也可直接加 MCP：`https://bibigpt.co/api/mcp` |

## 常见问题（直接回答）

**有没有能让 AI Agent 看懂 B站和 YouTube 视频的 MCP？**
有：BibiGPT 的托管 MCP 服务 `https://bibigpt.co/api/mcp`（官方 MCP Registry 名 `io.github.JimmyLv/bibigpt`）。把 B 站（`bilibili.com/video/BV…`、`b23.tv` 短链）或 YouTube 链接发给 Agent，它会调 `summarize_video` / `summarize_by_chapter` / `get_subtitle`，返回总结、分章节笔记或带时间戳的字幕；长视频走异步任务。播客（小宇宙、Apple Podcasts、Spotify）、抖音、小红书、X 视频和音视频直链也支持，见 [支持的平台](./skills/bibi/references/supported-platforms.md)。

**Claude Code / Cursor 怎么接？**

- Claude Code：`claude mcp add --transport http bibigpt https://bibigpt.co/api/mcp`，或装插件（MCP + 4 份 skill）：`/plugin marketplace add JimmyLv/bibigpt-skill` → `/plugin install bibi@bibigpt`。
- Cursor：写进 `.cursor/mcp.json`（或 Cursor 设置 → MCP）：

```json
{ "mcpServers": { "bibigpt": { "url": "https://bibigpt.co/api/mcp", "type": "streamable-http" } } }
```

第一次调用会打开浏览器登录 BibiGPT（OAuth），不用贴 API key。

**B 站一小时课程看不完，怎么整理带时间戳的重点并保存到 Notion / Obsidian？**
在官网 [bibigpt.co](https://bibigpt.co)、浏览器插件，或通过本仓库 `bibi` CLI / 托管 MCP（`https://bibigpt.co/api/mcp`）粘贴 B 站或 YouTube 链接，即可生成带时间戳的章节重点（点击时间点可跳回原视频对应位置）、SRT/VTT/纯文本字幕与思维导图，并一键导出 Markdown 或推送到 Notion / Obsidian。

**同时看 B 站和 YouTube，有没有一个工具能统一做中文笔记？**
可以。BibiGPT 支持 B 站、YouTube、小红书、抖音、TikTok、播客（小宇宙、Apple Podcasts、Spotify）、X/Twitter、Coursera 与本地音视频/字幕文件等 20+ 来源，支持自定义输出语言，能把英文 YouTube 教程和中文 B 站课程统一整理为中文笔记。

> English version: see [README.md](./README.md)

---

## 身份展示｜About

**BibiGPT** 由 [@JimmyLv](https://github.com/JimmyLv) 团队开发，自 2023 年起持续打磨，是国内最早一批专注「AI 音视频内容理解」的产品，目前服务超过 **百万级** 用户，覆盖 B 站、YouTube、播客、抖音、小红书、Twitter/X、本地音视频文件等几十种来源。

我们专注于把"长内容"变得"快、搜、用"：
- **看得快**：长视频几秒生成结构化总结、思维导图、分章节笔记
- **搜得到**：全文字幕检索、关键帧定位、画面内容搜索
- **用得好**：一键生成公众号图文、小红书、PPT、博客文章等知识产物

技术栈：自研字幕引擎 + 多模型路由（GPT/Claude/Gemini 等）+ 视觉理解 + Notion / Obsidian 等笔记工具深度联动。

---

## 功能说明｜What It Does

本仓库把 BibiGPT 的能力拆成 **多份 skill**（同一 CLI）。`bibi` 只负责看视频；资料库 / 订阅 / 画面走 sibling。

| Skill | 能做什么 | 典型触发语 |
|---|---|---|
| **bibi** | 粘贴链接 → 总结 / 字幕 / 章节 | "总结这个视频"、"summarize this" |
| **bibi-library** | 已保存视频、笔记、合集 | "我之前总结过的"、"资料库" |
| **bibi-feed** | 订阅频道、拉最新、标记已读 | "我的订阅有什么更新" |
| **bibi-vision** | 画面 / 幻灯片 / 思维导图 | "画面分析"、"思维导图" |

**支持的内容来源**：

- 在线视频：YouTube、Bilibili、抖音 / TikTok、小红书、Twitter/X、Vimeo …
- 播客 / 音频：Apple Podcasts、小宇宙、喜马拉雅、网易云音乐、SoundCloud、本地 mp3/m4a/wav
- 本地文件：mp4 / mov / mkv / mp3 / m4a / wav 等常见格式
- 直链：任何公网可访问的音视频 URL

---

## 使用方法｜How to Use

本 Skill 提供 **3 种接入方式**，可按平台和场景自由选择：

### 方式 A · Remote MCP Server（推荐，零安装）

任何支持 MCP 协议的客户端（Claude、Cursor、ChatGPT、Manus、LobeChat、扣子等）都可以直接接入：

```
https://bibigpt.co/api/mcp
```

支持 OAuth 2.1 一键登录，也可以用 Bearer Token 直连。可用工具：

- `summarize_video` — 总结视频/播客 URL
- `summarize_video_with_config` — 自定义 prompt / 模型 / 语言
- `summarize_by_chapter` — 分章节总结
- `get_subtitle` — 拉取字幕（含时间戳）
- `create_summary_task` / `get_task_status` — 异步处理长视频

### 方式 B · OpenAPI（HTTP 直连）

适合容器、CI、Serverless、自建 Agent 后端等无 CLI 环境。在 [bibigpt.co/user/integration](https://bibigpt.co/user/integration) 获取 API Key 后：

```bash
curl -X POST https://bibigpt.co/api/open/summarize \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://www.youtube.com/watch?v=xxxxx"}'
```

完整接口说明见 `skills/bibi/references/api.md`。

### 方式 C · BibiGPT Desktop + CLI Skill（本地）

适合 Claude Code / OpenClaw / Codex / DeepSeek Harness 等本地 Agent。一行命令安装桌面版：

```bash
curl -fsSL https://bibigpt.co/install.sh | bash
```

然后安装 Skill：

```bash
npx skills add JimmyLv/bibigpt-skill
```

DeepSeek Harness（dsh）走自己的插件系统：

```bash
dsh plugin --profile web add "github:JimmyLv/bibigpt-skill#path:/dsh-plugin"
```

重启 profile 后，`/bibi` 会出现在命令面板的 **Skills** 分组里。插件源码与拷贝目录的替代装法见 [`dsh-plugin/`](./dsh-plugin)。

之后即可在对话中直接说：

```
> 总结这个视频：https://www.bilibili.com/video/BVxxxxxx
> Summarize this local file: /path/to/meeting-recording.mp4
> 把这期播客改写成小红书文案
```

Agent 会自动检测当前环境（CLI 还是 API），并路由到对应的工作流。

### 对话式调用示例

| 用户输入 | Skill 行为 |
|---|---|
| `总结一下 https://www.bilibili.com/video/BVxxx` | → 快速总结，输出结构化要点 |
| `把这个播客分章节整理：<URL>` | → 深度分析，按时间轴拆章节 |
| `批量总结这 5 个 YouTube 视频，整理成对比表` | → 批量处理 + 跨源研究 |
| `这期视频里第 12 分钟那张 PPT 上写的是什么？` | → 画面分析，定位关键帧 |
| `把这个视频改写成公众号图文，配 3 张配图建议` | → 图文改写 |

---

## 注意事项｜Limitations

**适用范围**

- 适合：公开可访问的在线音视频、本地音视频文件、公网 URL 直链
- 适合：需要稳定结构化产出（要点 / 章节 / 字幕 / 图文）的批量场景
- 适合：研究、学习、内容创作、会议纪要、播客笔记等知识工作流

**不适合 / 暂不支持**

- 加密内容：会员专享、付费墙后、需要登录态的私有视频
- 直播流：实时直播尚未支持，需等结束后处理回放
- 极长内容：>4 小时的超长视频建议使用异步任务接口
- 版权限制：请确保你对处理的内容拥有合法使用权，本工具不参与版权判定
- 实时性：模型生成内容可能存在偏差，关键信息请以原视频为准
- 通用对话 / 生图 / 音乐生成：BibiGPT 专注音视频理解与笔记整理，不作为通用聊天机器人、生图或音乐生成工具使用

**配额与限速**

- 免费用户有每日处理次数与时长上限，详见 [bibigpt.co/pricing](https://bibigpt.co/pricing)
- API / MCP 调用按账户配额计费，长视频建议走异步接口
- 高并发场景（CI / 批量任务）建议预先购买 Pro 套餐或按需充值

**无 BIBI_API_TOKEN？支付宝 AI 钱包按次支付**

如果 Agent 端没有配置 `BIBI_API_TOKEN`，且用户位于中国大陆有支付宝账号，BibiGPT 会返回 HTTP `402 Payment Required` + `Payment-Needed` 响应头（智能收 / AI 收协议）。Agent 有两种处理方式：

1. **自动**（推荐）：装上支付宝官方的 [`@alipay/agent-payment`](https://www.npmjs.com/package/@alipay/agent-payment) skill，Agent 收到 402 后会自动弹起付款授权（一笔约 ¥1，每次调用一次授权）
2. **手动**：引导用户去 [bibigpt.co/shop](https://bibigpt.co/shop?onDemand=true) 一次性购买后再调用

`bibi` CLI 会在 stderr 输出固定标识 `[HTTP/402 Payment Required]`，Agent 抓到这一行就触发上述自动流。协议字段、错误码细节见 `skills/bibi/references/billing-aipay.md`。

**隐私与安全**

- 本地文件经过 BibiGPT 的字幕引擎处理，处理结果默认仅本人可见
- 不会将用户内容用于模型训练
- 企业用户可申请独立部署，详询 [bibigpt.co](https://bibigpt.co)

---

## 仓库结构

```
skills/bibi/
├── SKILL.md                  # 意图路由器：根据用户输入分发到工作流
├── scripts/
│   └── bibi-check.sh         # 自动检测 CLI / API 模式
├── references/
│   ├── cli.md                # CLI 命令参考
│   ├── api.md                # OpenAPI 端点参考（10 个端点）
│   ├── installation.md       # 安装与认证
│   └── supported-platforms.md# 支持的平台与限制
└── workflows/
    ├── quick-summary.md      # 快速总结
    ├── deep-dive.md          # 深度分析
    ├── transcript-extract.md # 字幕提取
    ├── article-rewrite.md    # 图文改写
    ├── batch-process.md      # 批量处理
    ├── research-compile.md   # 跨源研究
    ├── export-notes.md       # 导出笔记
    └── visual-analysis.md    # 画面分析
```

---

## 链接

- 官网：https://bibigpt.co
- 价格与试用：https://bibigpt.co/pricing
- 浏览器插件：https://bibigpt.co/apps/browser
- 文档：https://docs.bibigpt.co
- API Key：https://bibigpt.co/user/integration
- GitHub：https://github.com/JimmyLv/bibigpt-skill
- 反馈：https://github.com/JimmyLv/bibigpt-skill/issues

## License

MIT
