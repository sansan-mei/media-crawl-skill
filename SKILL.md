---
name: media-crawler-local
description: 通过本机 media-agent-crawler HTTP 服务搜集 B站/抖音/小红书/YouTube/知乎内容（不依赖 MCP 客户端安装）。当用户要搜集这些平台内容、并已在本机启动应用（默认 http://127.0.0.1:39002）时使用。
---

# media-crawler-local

已配置 MCP 的 Agent 优先直接调用工具；没有 MCP 客户端时，使用下方 HTTP 或脚本方式连接服务。

## 前置确认

先从用户消息或上下文中提取以下信息，缺少时再询问：

- 操作类型：搜集内容 / 查询归档 / 读取任务数据
- 目标链接或关键词
- 平台（可从链接自动推断）

---

## 工具清单

### B 站系列

| 工具名                    | 必填参数                                             | 说明                                                                 |
| ------------------------- | ---------------------------------------------------- | -------------------------------------------------------------------- |
| `crawl_bilibili`          | `url`                                                | 视频 URL 或 BV 号                                                    |
| `crawl_bilibili_search`   | `keyword`                                            | 按关键词触发搜索结果搜集                                             |
| `crawl_bilibili_uploader` | `mid`                                                | UP 主纯数字 ID，触发视频列表搜集                                     |
| `crawl_bilibili_popular`  | 无                                                   | 热门视频搜集                                                         |
| `crawl_bilibili_weekly`   | 无（可选 `number`）                                  | 每周必看，不传 `number` 则自动取最新一期                             |
| `crawl_bilibili_history`  | 无（可选 `max/view_at/business/ps/type/page_count`） | 历史记录聚合搜集，不传 `page_count` 时跟随 `dailyRecommendPageCount` |

所有 B 站工具均支持可选 `cookies` 参数（字符串，从浏览器插件获取）。

### 其他平台

| 工具名                | 必填参数  | 说明                                                                            |
| --------------------- | --------- | ------------------------------------------------------------------------------- |
| `crawl_xhs_search`    | `keyword` | 小红书笔记搜索列表、封面及汇总，页数跟随设置，不含评论                          |
| `crawl_xhs`           | `url`     | 小红书笔记完整 URL（保留 `xsec_token`）、分享短链接或搜索页 URL，可选 `cookies` |
| `crawl_douyin`        | `url`     | 抖音视频 URL                                                                    |
| `crawl_douyin_search` | `keyword` | 按关键词触发抖音综合搜索结果搜集（页数为 `dailyRecommendPageCount` 的 2 倍）    |
| `crawl_youtube`       | `url`     | YouTube 视频 URL 或视频 ID                                                      |
| `crawl_zhihu`         | `url`     | 知乎问题或回答 URL                                                              |

小红书需先通过浏览器插件同步有效 cookies 和 User-Agent；不传 `cookies` 时使用已同步的登录态。小红书搜索、详情、评论和子评论 API 共用串行队列，每次请求结束后间隔 10–15 秒（失败重试也适用），不影响其他平台。媒体下载与短链接解析仍走现有流程。多笔记按顺序提交，确认前一任务结束后再提交下一条，不要并发或因等待而重复提交。

### 归档与数据读取

| 工具名            | 必填参数  | 可选参数                                                               | 说明                                                     |
| ----------------- | --------- | ---------------------------------------------------------------------- | -------------------------------------------------------- |
| `list_archives`   | 无        | `platform` / `url` / `keyword` / `limit` / `sort_by` / `created_after` | 列出归档任务，默认返回最多 50 条，按时间倒序             |
| `get_task_status` | `task_id` | 无                                                                     | 通过提交 task_id 或旧归档 id 查询状态和失败原因          |
| `get_task_data`   | `task_id` | `type`                                                                 | 读取任务关联归档的数据文件，多个归档时返回 archives 列表 |

B 站输入支持 BV 号、bilibili.com 视频链接、b23.tv 短链接及包含标题和链接的完整分享文本（含末尾中文标点）。b23.tv 属于哔哩哔哩，直接交给 `crawl_bilibili`，无需先用 curl 展开；服务端自动解析，短链接保留分 P 参数并移除分享追踪参数。

`list_archives` 参数说明：

- `sort_by`：`date`（默认，创建时间倒序）或 `status`（running → failed → unknown → finished）
- `created_after`：ISO 日期，如 `2026-03-18` 或 `2026-03-18T10:00:00Z`

`get_task_data` 的 `type` 支持以下值（含别名）：

| type 值                                           | 读取的数据               |
| ------------------------------------------------- | ------------------------ |
| `comments` / `comment`                            | 评论数据                 |
| `danmaku`                                         | 弹幕数据                 |
| `subtitles` / `subtitle` / `caption` / `captions` | 字幕数据                 |
| `detail` / `info`                                 | 视频/帖子详情            |
| `all` / `full`                                    | 全量聚合数据             |
| `summary` / `ai_summary`                          | AI 摘要                  |
| 不传                                              | 返回目录下所有可识别文件 |

---

## HTTP 端点

服务地址默认 `http://127.0.0.1:39002`，可通过环境变量 `BIL_CRAWL_URL` 覆盖。

### 搜集端点（REST）

```
POST /start-crawl/{platform}/{encodedUrl}
Content-Type: application/json

{ "source": "ai" }
```

`encodedUrl` 需要 `encodeURIComponent` 编码；`platform` 取值：`bilibili` / `douyin` / `xhs` / `youtube` / `zhihu`。

### MCP 端点（JSON-RPC 2.0）

```
POST /mcp
Accept: application/json, text/event-stream
Content-Type: application/json
```

请求体格式：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": { "name": "<tool>", "arguments": {} }
}
```

---

## 调用方式选择

已配置 MCP 时直接调用工具；以下优先级仅用于没有 MCP 客户端的环境：

| 优先级 | 条件                            | 方式                        |
| ------ | ------------------------------- | --------------------------- |
| 1      | 任何系统（无需额外依赖）        | **内联命令**（见下方）      |
| 2      | 有 Node.js                      | `node scripts/*.mjs` |
| 3      | 有 bash（macOS/Linux/Git Bash） | `bash scripts/*.sh`  |

---

## 内联命令（首选，无需任何依赖）

AI 直接通过 Shell 工具执行，根据系统自动选择：

### Windows（PowerShell 内置）

先设置当前会话为 UTF-8（避免中文输出乱码）：

```powershell
[Console]::InputEncoding = [System.Text.UTF8Encoding]::new($false)
[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)
$OutputEncoding = [Console]::OutputEncoding
```

**REST 搜集：**

```powershell
$encoded = [Uri]::EscapeDataString("https://www.bilibili.com/video/BV1xx411c7mD")
Invoke-RestMethod -Uri "http://127.0.0.1:39002/start-crawl/bilibili/$encoded" -Method POST -ContentType "application/json" -Body '{"source":"ai"}' | ConvertTo-Json -Depth 10
```

**MCP 工具调用：**

```powershell
$body = '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"list_archives","arguments":{"platform":"bilibili","limit":20}}}'
Invoke-RestMethod -Uri "http://127.0.0.1:39002/mcp" -Method POST -ContentType "application/json" -Headers @{Accept="application/json, text/event-stream"} -Body $body | ConvertTo-Json -Depth 10
```

### macOS / Linux（curl 系统自带）

**REST 搜集：**

```bash
curl -fsS -X POST "http://127.0.0.1:39002/start-crawl/bilibili/$(node -e 'process.stdout.write(encodeURIComponent(process.argv[1]))' 'https://www.bilibili.com/video/BV1xx411c7mD')" \
  -H 'Content-Type: application/json' -d '{"source":"ai"}'
```

**MCP 工具调用：**

```bash
curl -fsS -X POST "http://127.0.0.1:39002/mcp" \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"list_archives","arguments":{"platform":"bilibili","limit":20}}}'
```

> URL 编码：Windows 用 `[Uri]::EscapeDataString()`，macOS/Linux 用 `python3 -c "import urllib.parse,sys; print(urllib.parse.quote(sys.argv[1]))" "<url>"` 或 `node -e`（如有）。

---

## 脚本用法（备选）

所有脚本位于本 skill 目录下的 `scripts/`（下方 `scripts/` 是项目内路径；全局安装时请使用 skill 的实际绝对路径），提供 `.mjs`（Node.js）和 `.sh`（bash）两套。

### Node.js（`node scripts/*.mjs`）

### 1. 快速搜集（REST，`crawl.mjs`）

```
node scripts/crawl.mjs <platform> <url> [base_url]
```

示例：

```
node scripts/crawl.mjs bilibili "https://www.bilibili.com/video/BV1xx411c7mD"
```

### 2. 通过 MCP 搜集（`crawl_mcp.mjs`，仅支持带 url 的工具）

```
node scripts/crawl_mcp.mjs <tool_name> <target_url> [base_url]
```

示例：

```
node scripts/crawl_mcp.mjs crawl_bilibili "https://www.bilibili.com/video/BV1xx411c7mD"
```

支持工具：`crawl_bilibili` / `crawl_douyin` / `crawl_xhs` / `crawl_youtube` / `crawl_zhihu`

> 其余工具（bilibili_search / bilibili_uploader / bilibili_popular / bilibili_weekly / bilibili_history / list_archives / get_task_data）请用 `mcp_tool.mjs`。

### 3. 归档查询（`list_archives_mcp.mjs`）

```
node scripts/list_archives_mcp.mjs [platform] [keyword] [limit] [base_url]
```

示例：

```
node scripts/list_archives_mcp.mjs bilibili "蛋神" 20
```

### 4. 通用工具调用（`mcp_tool.mjs`）

```
node scripts/mcp_tool.mjs <tool_name> [args_json] [base_url]
```

示例：

```
node scripts/mcp_tool.mjs crawl_bilibili_search '{"keyword":"蛋神"}'
node scripts/mcp_tool.mjs crawl_bilibili_uploader '{"mid":"123456"}'
node scripts/mcp_tool.mjs crawl_bilibili_popular '{}'
node scripts/mcp_tool.mjs crawl_bilibili_weekly '{}'
node scripts/mcp_tool.mjs crawl_bilibili_weekly '{"number":364}'
node scripts/mcp_tool.mjs crawl_bilibili_history '{}'
node scripts/mcp_tool.mjs crawl_bilibili_history '{"max":0,"view_at":0,"business":"","ps":20,"type":"all"}'
node scripts/mcp_tool.mjs crawl_bilibili_history '{"page_count":2}'
node scripts/mcp_tool.mjs get_task_data '{"task_id":"BV1xx411c7mD-123456","type":"comments"}'
```

---

## 执行流程

1. **判断环境**：已有 MCP 时直接调用工具；否则读取 OS 选择 HTTP 调用方式（`win32` → PowerShell 内联，其余 → curl 内联）。
2. **健康检查**：`GET /`（连不上则提醒用户先启动 Electron 应用）。
3. **发起搜集**：
   - 已配置 MCP → 调用对应搜集工具
   - 无 MCP 的简单 URL 搜集 → REST 端点（`/start-crawl/...`）
   - 需要额外参数（搜索词、UP 主 ID 等）→ MCP 端点（`/mcp`）
4. **跟踪任务**：
   - 已配置原生 MCP 的 Agent（包括 Hermes）直接调用工具；无需再用 Shell 包装调用。启动返回仅表示已提交，不代表完成。
   - 优先保存提交返回的 `task_id`，按 `next_step` 调用 `get_task_status`；`queued` 表示排队，`running` 表示执行中。只有旧服务未返回 `task_id` 时才用 `list_archives` 按 `fullUrl` 筛选并核对目标。
   - `deduplicated: true` 表示复用已有活跃任务，不要再次提交。应用重启中断时状态会变为 `failed`，根据错误说明决定是否继续队列。
   - `url` 是精确匹配。暂时无结果时按返回的 `poll_interval_seconds` 等待后再查（小红书 60 秒，其他平台 30 秒）；短链接、BV 号或 URL 规范化可能导致匹配不到，可按平台查询并核对目标，不能直接拿最新一条当本次任务。
   - 使用稳定的 `task_id`（旧服务则使用核对后的归档 `id`），按同一间隔调用 `get_task_status({task_id: id})`（小红书 60 秒，其他平台 30 秒）。`unknown` 表示状态未确认，不代表成功或失败。
   - `finished` 后用 `get_task_data` 读取用户需要的类型，检查是否为空、是否缺少数据；若返回 `archives` 数组，逐一核对对应归档，再报告结果；`failed` 时报告 `error`。
   - 跟踪最多 10 分钟，仍未完成则报告最后状态及已知任务 ID，供后续查询。不要因等待超时重复提交，也不要承诺稍后通知，除非已经配置通知机制。
5. **结果处理**：给出任务 ID、已核实状态、所需数据是否可用；内容很多时仅展示摘要。

---

## 故障处理

| 错误                                              | 处理方式                                                                     |
| ------------------------------------------------- | ---------------------------------------------------------------------------- |
| 连接失败                                          | 提醒用户先打开「社交媒体研究助手」桌面应用，再重试                           |
| 401 / 403                                         | 提示检查 cookies 是否已在 store 中，或让用户重新从插件导入                   |
| 429                                               | 按返回的 `Retry-After` 退避，不密集重试                                      |
| 5xx / 提交超时                                    | 提交结果可能不确定，先查归档核对，避免重复提交；只读查询最多重试 1 次        |
| `task_id` 不存在                                  | 先用 `list_archives` 查询正确的任务 ID                                       |
| YouTube 报「API Key 已失效或过期」/「配额已用尽」 | 不要重复提交；如实转告用户，Key 失效需更新到最新版应用，配额用尽需等次日恢复 |

### 抖音搜索

使用 MCP 工具 `crawl_douyin_search`，参数为 `{ "keyword": "关键词" }`。按设置页页数保存作品精简信息、封面及汇总，不含评论。抖音要求安全验证时任务会失败并提示：请用户在浏览器完成验证，并通过插件重新同步登录态后再提交，不要自动重复提交。搜索结果的评论可在桌面搜索卡片执行“超级采集”，目前没有独立 MCP 超级采集工具。

### YouTube

`crawl_youtube` 需要应用所在网络能访问 YouTube。视频信息请求失败时，任务直接以真实原因失败（如 API Key 失效、配额用尽）；评论请求出错时只停止当前评论分页并给出警告，任务仍可能为 `finished`，因此读取评论后要检查条数是否明显偏少，并向用户说明。

### 小红书搜索

使用 MCP 工具 `crawl_xhs_search`，参数为 `{ "keyword": "小红书" }`；也可把 `/search_result?keyword=...` 或 `/search_result_ai?keyword=...` 完整链接传给 `crawl_xhs`。结果为列表摘要和封面，不请求逐条详情或评论。结果保存在 `all_search.json`，每页保存一次；后续页失败时任务标记失败，已有结果保留。任务状态每 60 秒查询。通用脚本可调用：`node scripts/mcp_tool.mjs crawl_xhs_search '{"keyword":"小红书"}'`。

小红书搜索结果可在桌面搜索卡片执行“超级采集”，逐篇保存详情与正常数量 1/10 的评论，不下载正文图片和视频。遵循超级采集数量设置，已完成笔记跳过且不占本轮额度，失败保留并可重试；结果位于搜索任务的 `super_collect/`。此操作沿用桌面 IPC，目前没有独立 MCP 超级采集工具。
