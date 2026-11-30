# media-crawl-skill

「社交媒体研究助手」官方 Skill：让 Claude Code、Codex、Cursor、OpenClaw 等 AI 工具调用本机的研究助手，搜集 B站、抖音、小红书、YouTube、知乎的视频信息、评论、弹幕、字幕，并读取数据做分析。

使用前请先安装并打开「社交媒体研究助手」桌面应用（应用会在本机 `http://127.0.0.1:39002` 提供服务），并安装浏览器插件同步登录态。下载地址：https://social.mh33.top

## 安装

通用安装（自动识别本机的 Claude Code、Codex、Cursor、OpenClaw 等）：

```bash
npx skills add sansan-mei/media-crawl-skill -g
```

更新：

```bash
npx skills update
```

OpenClaw：

```bash
openclaw skills install git:sansan-mei/media-crawl-skill --global
```

手动安装：把本仓库整个目录复制到对应工具的 skills 目录，例如 Claude Code 为 `~/.claude/skills/media-crawler-local/`，OpenClaw 为 `~/.openclaw/skills/media-crawler-local/`。

## 也可以直接用 MCP

支持 MCP 的工具可以直接添加 MCP 服务地址 `http://127.0.0.1:39002/mcp`，无需安装本 Skill。Skill 额外提供了任务跟踪、错误处理的说明，以及不依赖 MCP 客户端的调用脚本。
