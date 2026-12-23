# WPS 笔记 Skills

[![WPS 笔记首页](https://img.shields.io/badge/WPS笔记-首页-blue?style=flat-square)](https://ainote.kdocs.cn/)
[![下载 WPS 笔记](https://img.shields.io/badge/WPS笔记-下载-green?style=flat-square)](https://ainote.kdocs.cn/wps-notes-hub/)
[![WPS 社区](https://img.shields.io/badge/WPS社区-交流反馈-FF6B35?style=flat-square)](https://bbs.wps.cn/topics/node/28)

笔记，是思想落地的地方。

让 **WPS灵犀**、**WorkBuddy**、**豆包工作**、**千问办公** 等 AI 助手通过云端直接搜索、读写和整理 WPS 笔记——无需启动桌面客户端，也无需手动编辑配置文件。

---

## 快速开始

1. 打开 [连接 AI 页面](https://ainote.kdocs.cn/mcp-svc/keys/page) 并登录 WPS 账号。
2. 点击要连接的 AI（**WPS灵犀** / **WorkBuddy** / **豆包工作** / **千问办公** / **自定义**）。
3. 选择权限范围（`只读` / `读写` / `完整`），点击 **复制接入指令**，直接粘贴发给 AI 助手即可自动完成配置。

![连接 AI 页面预览](docs/assets/connect-ai.png)

<details>
<summary><b>手动配置 MCP（JSON）</b></summary>

在连接弹窗左下角点击 **手动配置**，可直接预览并复制完整 JSON 配置或单独复制凭证；也可在支持 Streamable HTTP MCP 的客户端中手动填入：

```json
{
  "mcpServers": {
    "wpsnote": {
      "url": "https://ainote.kdocs.cn/mcp-svc/mcp",
      "headers": {
        "X-API-Key": "<your-api-key>"
      }
    }
  }
}
```

</details>

<details>
<summary><b>命令行工具（wpsnote-cli，适合终端 Agent 与脚本自动化）</b></summary>

需 Node.js ≥ 20.12；可在连接页右上角 **使用说明 → 命令行工具 (CLI)** 一键复制提示词发给 AI 自动安装，或手动执行：

```bash
# 1. 全局安装（国内推荐使用 npmmirror 镜像）
npm install -g wpsnote-cli --registry=https://registry.npmmirror.com

# 2. 登录授权（无浏览器环境可加 --no-browser）
wpsnote-cli auth login

# 3. 安装对应 AI Skill 并验证连接
wpsnote-cli skills install
wpsnote-cli list --limit 10
```

- 其他鉴权方式：`wpsnote-cli auth import <mcp.json>` 或环境变量 `WPS_NOTE_API_KEY`。
- 查看状态与到期时间：`wpsnote-cli auth status --json`；脚本解析 `--json` 时建议加 `--no-update-notice`。
- 如此前装过旧桌面端 `~/.wpsnote-cli`，建议先在桌面端「AI 实验室 → 命令行工具 → 卸载」清理避免冲突。

</details>

<details>
<summary><b>插件市场与 WorkBuddy Connector</b></summary>

- 支持插件市场的客户端可直接添加仓库 `wpsnote/wpsnote-skills`（`/plugin marketplace add wpsnote/wpsnote-skills`）后按需选择分组安装，分组定义见 [marketplace.json](./.claude-plugin/marketplace.json)。
- WorkBuddy Connector 源包与接入文档见 [workbuddy/wpsnote-connector](./workbuddy/wpsnote-connector) 与 [workbuddy-integration.md](./docs/workbuddy-integration.md)。

</details>

---

## Skills

- **核心能力**：[wpsnote](./skills/wpsnote) — 通过云端 MCP / CLI 搜索、读写、整理和管理 WPS 笔记。
- **场景扩展**：涵盖 **整理排版**、**内容创作**、**阅读提炼**、**文档与网页导入**、**学习复习** 等 12 个场景 Skill，源码位于 [./skills](./skills)。

<details>
<summary>展开全部 13 个 Skill 明细</summary>

| 分类 | Skill | 说明 |
|------|-------|------|
| 核心能力 | [wpsnote](./skills/wpsnote) | 通过云端 MCP / CLI 读写、搜索、整理和管理 WPS 笔记 |
| 整理与排版 | [wpsnote-beautifier](./skills/wpsnote-beautifier) | 智能美化排版、标题层级、高亮块与分栏，严格遵循 WPS 预设色板 |
| 整理与排版 | [tag-organize](./skills/tag-organize) | 清理混乱标签、重构多级标签体系、优化分类结构 |
| 内容创作 | [content-creator](./skills/content-creator) | 风格画像 → 大纲 → 深度研究 → 成文定稿的完整创作流 |
| 内容创作 | [wechat-publisher](./skills/wechat-publisher) | 将笔记排版导出为微信公众号 HTML，内置多种模板 |
| 内容创作 | [xiaohongshu-note-creator](./skills/xiaohongshu-note-creator) | 将笔记转化为小红书图文方案，含分页文案、配图与话题 |
| 阅读提炼 | [content-digest](./skills/content-digest) | URL / 图片 / PDF / 文本提炼为结构化知识笔记 |
| 阅读提炼 | [news-to-note](./skills/news-to-note) | 结合已有笔记库解读新闻，生成个性化 insight 与简报 |
| 阅读提炼 | [paper-researcher](./skills/paper-researcher) | arXiv / OpenAlex 检索、下载 PDF、精读并沉淀为笔记 |
| 信息捕获 | [doc-importer](./skills/doc-importer) | 批量导入本地 Obsidian / 思源 / PDF / Word / HTML 文档 |
| 信息捕获 | [web-importer](./skills/web-importer) | 无损导入公众号、X 与通用网页，保留样式与插图 |
| 学习复习 | [study-assistant](./skills/study-assistant) | 课堂逐字稿整理为主笔记、闪卡、误区补缺与费曼提纲 |
| 学习复习 | [note-review-coach](./skills/note-review-coach) | 基于已有笔记出题自测，按原文证据批改并给出复习建议 |

> 跨 Skill 复用的公共脚本位于 [./comm_script](./comm_script)（[wps_cli.py](./comm_script/wps_cli.py)、[image_gen.py](./comm_script/image_gen.py)）。

</details>

---

## 能力参考

云端 MCP 与 `wpsnote-cli` 共享同一套能力，遵循 **先定位（outline / find / search）→ 再读取（read / section）→ 最后编辑（edit / batch-edit）** 的操作模式。详细说明见 [CLI_REFERENCE.md](./skills/wpsnote/references/CLI_REFERENCE.md) 与 [API_REFERENCE.md](./skills/wpsnote/references/API_REFERENCE.md)。

<details>
<summary>展开全部 CLI 命令与 MCP 工具速查</summary>

正文以语义 XML 格式交换，块定位基于顶层 `block_id`（10 位字母数字）；文件级标签与回收站使用专用命令/工具管理。

| 分类 | CLI 命令 | MCP 工具 | 说明 |
|------|----------|----------|------|
| 读取 | `wpsnote-cli outline` | `get_note_outline` | 获取结构大纲与 `block_id`，支持分页 |
| 读取 | `wpsnote-cli read` | `read_note` | 读取笔记全文 XML |
| 读取 | `wpsnote-cli section` | `read_section` | 按标题读取章节，支持 `block_offset` 续读 |
| 读取 | `wpsnote-cli read-blocks` | `read_blocks` | 按 ID 批量读取 block |
| 读取 | `wpsnote-cli search` | `search_note_content` | 笔记内搜索，编辑前精确定位 |
| 读取 | `wpsnote-cli read-image` | `read_image` | 读取已持久化图片内容（base64） |
| 读取 | `wpsnote-cli audio` | `get_audio_transcript` | 获取语音录音转写内容 |
| 读取 | `wpsnote-cli xml-ref` | `get_xml_reference` | 获取 XML 标签、预设色板与写入示例 |
| 写入 | `wpsnote-cli edit` | `edit_block` | 单个编辑操作 |
| 写入 | `wpsnote-cli batch-edit` | `batch_edit` | 多个操作原子事务（`delete → replace → update_attrs → insert`） |
| 写入 | `wpsnote-cli insert-image` | `insert_image` | 插入图片（CLI 支持 `--file` 传本地图片） |
| 写入 | `wpsnote-cli gen-image` | `generate_image` | AI 文生图 |
| 管理 | `wpsnote-cli find` | `search_notes` | 全文搜索笔记 |
| 管理 | `wpsnote-cli list` | `list_notes` | 列出笔记（支持 `order_by`、`starred`、`has_todo`、`cursor`） |
| 管理 | `wpsnote-cli create` | `create_note` | 创建空白笔记（返回 `note_id`） |
| 管理 | `wpsnote-cli info` | `get_note_info` | 获取单篇笔记元数据与标签 |
| 管理 | `wpsnote-cli update-info` | `update_note_info` | 修改笔记标题或星标状态 |
| 标签 | `wpsnote-cli tags` | `list_tags` | 分页获取全部标签 |
| 标签 | `wpsnote-cli find-tags` | `find_tags` | 搜索或列出标签（含 `tag_id` 与 `path`） |
| 标签 | `wpsnote-cli get-notes-by-tag` | `get_notes_by_tag` | 查看某个标签下的笔记 |
| 标签 | `wpsnote-cli manage-tags` | `manage_note_tags` | 单篇或批量管理笔记文件级标签 |
| 标签 | `wpsnote-cli add-note-tags` / `remove-note-tags` | `add_note_tags` / `remove_note_tags` | 向笔记增量追加/移除标签 |
| 标签 | `wpsnote-cli rename-tag` / `delete-tag` | `rename_tag` / `delete_tag` | 全局重命名或删除标签（删除需 `--yes`） |
| 导入 | `wpsnote-cli import-web` | `import_web_page` | 导入公开 HTTP/HTTPS 网页内容为新笔记 |
| 回收站 | `wpsnote-cli trash-list` | `list_trash` | 查看回收站笔记 |
| 回收站 | `wpsnote-cli trash` / `restore` | `trash_note` / `restore_note` | 移入回收站（`--yes`）/ 从回收站恢复 |
| 回收站 | `wpsnote-cli purge` | `permanently_delete_note` | 永久删除回收站中的笔记（不可恢复，需 `--yes`） |

</details>

---

## 贡献 Skill

在 `skills/<your-skill-name>/SKILL.md` 下新建场景 Skill，读写与标签操作统一复用 [wpsnote](./skills/wpsnote/SKILL.md)（完整规范见 [claude-skills-complete-guide.md](./claude-skills-complete-guide.md)），欢迎通过 [PR](https://github.com/wpsnote/wpsnote-skills/pulls) / [Issue](https://github.com/wpsnote/wpsnote-skills/issues) 或 [WPS 社区](https://bbs.wps.cn/topics/node/28) 提交与交流。

<details>
<summary>查看 Skill 模板与提交流程</summary>

```markdown
---
name: my-skill-name
description: 一句话说明 Skill 的能力范围与触发条件
---

# Skill 名称

> WPS 笔记接口、XML 与通用错误码规范见 [wpsnote](../wpsnote/SKILL.md)。

[在此编写业务场景的工作流、输入输出格式与质量要求]
```

1. **明确边界**：在 `description` 中写清触发条件，避免与现有 Skill 重叠。
2. **复用基础能力**：接口调用、XML 与错误处理直接引用 [wpsnote](./skills/wpsnote/SKILL.md)，Python 脚本统一复用 [comm_script/wps_cli.py](./comm_script/wps_cli.py)。
3. **更新索引**：同步更新 `.claude-plugin/marketplace.json` 与 `README.md` 中的 Skills 列表后提交 PR。

</details>

## 贡献者

每一个 Skill，都是有人把自己摸索出来的工作方式，提炼成了别人也能用的技巧。

<!-- 如果你贡献了 Skill，欢迎通过 PR 把自己加到这里 -->

<a href="https://github.com/itshen" title="itshen"><img src="https://github.com/itshen.png?size=64" width="48" height="48" hspace="4" alt="@itshen"/></a><a href="https://github.com/wps-x" title="wps-x"><img src="https://github.com/wps-x.png?size=64" width="48" height="48" hspace="4" alt="@wps-x"/></a><a href="https://github.com/loki2046-mao" title="loki2046-mao"><img src="https://github.com/loki2046-mao.png?size=64" width="48" height="48" hspace="4" alt="@loki2046-mao"/></a><a href="https://github.com/KevinYoung-Kw" title="KevinYoung-Kw"><img src="https://github.com/KevinYoung-Kw.png?size=64" width="48" height="48" hspace="4" alt="@KevinYoung-Kw"/></a><a href="https://github.com/chadyi" title="chadyi"><img src="https://github.com/chadyi.png?size=64" width="48" height="48" hspace="4" alt="@chadyi"/></a><a href="https://github.com/dengchunlan" title="dengchunlan"><img src="https://github.com/dengchunlan.png?size=64" width="48" height="48" hspace="4" alt="@dengchunlan"/></a><a href="https://github.com/liminwanqing" title="liminwanqing"><img src="https://github.com/liminwanqing.png?size=64" width="48" height="48" hspace="4" alt="@liminwanqing"/></a><a href="https://github.com/oaeen" title="oaeen"><img src="https://github.com/oaeen.png?size=64" width="48" height="48" hspace="4" alt="@oaeen"/></a><a href="https://github.com/Naruto-mitsubishi" title="Naruto-mitsubishi"><img src="https://github.com/Naruto-mitsubishi.png?size=64" width="48" height="48" hspace="4" alt="@Naruto-mitsubishi"/></a>

---

> 所有内容，都值得等到被用到的那天。
