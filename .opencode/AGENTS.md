# AGENTS.md

## 项目概述

AI 知识库助手 — 自动从 GitHub Trending 和 Hacker News 等渠道采集 AI/LLM/Agent 领域的前沿技术动态，经 AI 分析、摘要、分类后结构化存储为 JSON，通过 Telegram / 飞书等渠道多渠道分发，帮助开发者高效追踪 AI 领域最新进展。

## 技术栈

- **运行时**：Python 3.12
- **编排引擎**：OpenCode（Agent 调度）+ LangGraph（工作流编排）
- **AI 模型**：DeepSeek通过 OpenAI 兼容 API 调用
- **多渠道分发**：OpenClaw（Telegram Bot + 飞书 Webhook 统一适配）
- **数据存储**：本地 JSON 文件（`knowledge/` 目录），后续可迁移至 SQLite / PostgreSQL + ChromaDB
- **代码质量**：ruff（lint + format）、mypy（type check）

## 编码规范

### Python 通用规范

- 严格遵循 [PEP 8](https://peps.python.org/pep-0008/) 及 PEP 257
- 命名风格：变量/函数 `snake_case`，类名 `PascalCase`，常量 `UPPER_SNAKE_CASE`
- 类型注解：所有公共函数/方法必须包含完整的参数和返回值类型注解
- 使用 `pathlib.Path` 处理文件路径，禁止字符串拼接路径

### 文档与日志

- **docstring**：Google 风格（见下方示例）
- **日志**：统一使用 `logging` 模块，`logger = logging.getLogger(__name__)`
- **禁止裸 `print()`**：任何输出必须通过 `logging` 或专用输出通道，代码中不得出现 `print()` 调用（测试和 CLI 帮助信息除外）
- 配置通过环境变量或 `.env` 文件管理，禁止硬编码密钥和 URL

### Docstring 示例

```python
def fetch_trending(language: str = "", since: str = "daily") -> list[dict]:
    """从 GitHub Trending 页面抓取仓库列表。

    Args:
        language: 编程语言过滤，空字符串表示不限。
        since: 时间范围，可选 "daily" / "weekly" / "monthly"。

    Returns:
        dict 列表，每个 dict 包含 name、url、description、stars 等字段。

    Raises:
        FetchError: 网络请求失败或页面结构变更时抛出。
    """
    ...
```

### 错误处理

- 定义项目级异常基类 `KnowledgeBaseError`，各模块继承它定义子异常
- 禁止裸 `except:`，最多使用 `except Exception:` 并同时记录日志
- 网络请求统一带重试（指数退避，最多 3 次）

## 项目结构

```
.opencode/
├── AGENTS.md              # 本文件 — 项目编码指南
├── agents/                # Agent 定义（OpenCode agent 配置）
│   ├── collector.md        #   采集 Agent
│   ├── analyzer.md         #   分析 Agent
│   └── curator.md          #   整理/分发 Agent
├── skills/                # Skill 定义（可复用能力模块）
│   ├── fetch-github.md     #   GitHub Trending 抓取
│   ├── fetch-hn.md         #   Hacker News 抓取
│   └── publish.md          #   多渠道推送
├── .gitignore
└── node_modules/           # OpenCode runtime（勿手动编辑）

knowledge/
├── raw/                    # 原始采集数据（未经 AI 处理）
│   ├── github_YYYY-MM-DD.json
│   └── hn_YYYY-MM-DD.json
└── articles/               # AI 分析后的结构化文章条目
    └── YYYY-MM-DD.json     # 每日汇总
```

## 知识条目 JSON 格式

每条知识条目遵循以下 schema：

```json
{
  "id": "2025-05-03-001",
  "title": "LangGraph v0.3 发布：支持人机协同工作流",
  "source": "github",
  "source_url": "https://github.com/langchain-ai/langgraph",
  "summary": "LangGraph v0.3 引入了 Human-in-the-Loop 机制和 Checkpoint 持久化，显著提升了 Agent 工作流的可控性与可恢复性。",
  "tags": ["agent", "framework", "python", "workflow"],
  "ai_comment": "对构建生产级 Agent 系统有重要参考价值，建议关注其 Checkpoint 机制的实现方式。",
  "status": "published",
  "fetched_at": "2025-05-03T08:00:00Z",
  "published_at": "2025-05-03T10:30:00Z",
  "channels": ["telegram", "feishu"],
  "relevance_score": 0.92
}
```

### 字段说明

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `str` | 是 | 唯一标识，格式 `YYYY-MM-DD-NNN` |
| `title` | `str` | 是 | 中文标题 |
| `source` | `str` | 是 | 来源：`"github"` / `"hackernews"` / `"rss"` |
| `source_url` | `str` | 是 | 原始链接 |
| `summary` | `str` | 是 | AI 生成的摘要（1–3 句话） |
| `tags` | `list[str]` | 是 | 标签，如 `["llm", "agent", "tooling"]` |
| `ai_comment` | `str` | 否 | AI 的评论/推荐理由 |
| `status` | `str` | 是 | `"draft"` → `"reviewed"` → `"published"` → `"archived"` |
| `fetched_at` | `str` | 是 | 采集时间，ISO 8601 |
| `published_at` | `str` | 否 | 发布时间（发布后填写） |
| `channels` | `list[str]` | 否 | 已推送渠道列表 |
| `relevance_score` | `float` | 否 | 相关性评分 0.0–1.0 |

## Agent 角色概览

| 角色 | 名称 | 职责 | 触发条件 |
|------|------|------|----------|
| 采集 | `collector` | 从 GitHub Trending / HN 抓取原始数据，清洗去重，存入 `knowledge/raw/` | 定时（每日）或手动触发 |
| 分析 | `analyzer` | 读取 raw 数据，调用 LLM 进行摘要、标签分类、相关性评分，生成结构化条目 | collector 完成后自动触发 |
| 整理/分发 | `curator` | 审核分析结果，决定发布与否，推送到 Telegram / 飞书等渠道 | analyzer 完成后自动触发，或 curator 手动 review |

### Agent 间数据流

```
[collector] → knowledge/raw/*.json
                ↓
[analyzer]  → knowledge/articles/YYYY-MM-DD.json (status: draft/reviewed)
                ↓
[curator]   → 审核 → status: published → 推送到 channels
```

## 红线（绝对禁止的操作）

1. **禁止硬编码任何密钥/Token/Webhook URL** — 所有敏感配置必须从环境变量或 `.env` 读取，`.env` 不得提交到 Git
2. **禁止向外部 API 发送原始抓取内容** — 分析前必须对内容做脱敏和截断（如单条不超过 8000 token），防止意外泄露用户上下文
3. **禁止未经 curator 审核直接推送** — 所有内容发布前必须经过 `curator` Agent 审核确认，不得从 `analyzer` 直接分发
4. **禁止修改 `knowledge/articles/` 中已发布的条目** — 已 `published` 的条目不可逆，如需更正应创建新条目并标记 `previous_version`
5. **禁止在 Agent 定义中写死具体模型名** — 模型选择应通过环境变量 `LLM_MODEL` 配置，Agent 定义中只描述能力要求
6. **禁止覆盖式写入 raw 数据** — `knowledge/raw/` 目录下所有文件为追加/新建模式，禁止覆盖已有文件，保证数据可追溯
