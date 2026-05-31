# Guyu Feishu LLM Wiki

基于 [astro-han/karpathy-llm-wiki](https://github.com/astro-han/karpathy-llm-wiki)（Karpathy LLM Wiki 模式的社区实现），增加了**飞书云端同步**和**本地 Git 追踪**。

## 和原版的区别

| | astro-han/karpathy-llm-wiki | guyu-feishu-llm-wiki |
|---|---|---|
| 本地 wiki 编译 | ✅ Ingest / Query / Lint | ✅ 完全相同，未改动 |
| Git 追踪变化 | ❌ | ✅ 每次 ingest 后 git commit，精准 diff |
| 飞书云端同步 | ❌ | ✅ 按 Git diff 同步到飞书云文档，链接可点击跳转 |
| 飞书文件夹管理 | ❌ | ✅ 自动创建 "My Wiki" 文件夹，文档统一存放 |
| 可视化 | 无（纯本地 Markdown） | 飞书 INDEX 文档作为入口目录，所有页面可浏览 |

## 核心流程

```
raw/（源文件）→ ingest → wiki/（本地知识库）→ git commit → sync → 飞书云文档
```

1. 你把素材放入 `raw/`（或让定时任务从飞书拉取到 `raw/inbox/`）
2. 对 Agent 说「帮我消化 raw/inbox/ 里的文件」
3. Agent 自动完成：编译 → 级联更新 → Git 提交 → 同步飞书
4. 打开飞书上的 INDEX 文档，浏览整理后的全部知识

## 前置条件

- **lark-cli**：已安装并登录飞书，有 doc/drive 读写权限
  ```bash
  npm install -g @larksuite/cli
  lark-cli auth login
  ```
- **git**：系统自带即可，仅本地使用，不推远程

## 安装

### Hanako / Claude Code / Codex / 任何支持 Agent Skills 的工具

```bash
# 克隆到 skills 目录
git clone https://github.com/GGGuYu/guyu-feishu-llm-wiki.git ~/.agents/skills/guyu-feishu-llm-wiki
```

或用 `npx skills add`（如果仓库已发布到 skills.sh）：

```bash
npx skills add GGGuYu/guyu-feishu-llm-wiki@guyu-feishu-llm-wiki -g -y
```

### 手动安装

把 `SKILL.md` 和 `references/` 目录放到你的 agent skills 目录下即可。各平台路径：

| 平台 | skills 目录 |
|---|---|
| Hanako | `~/.agents/skills/` |
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.codex/skills/` |

## 使用

### 初始化

首次使用时，在当前工作目录下对 Agent 说：

```
初始化 wiki
```

Agent 会自动创建 `raw/`、`wiki/`、初始化 Git、创建飞书文件夹和 INDEX 文档。

### 日常使用

把源文件放入 `raw/` 后，对 Agent 说：

```
帮我把 raw/ 里的新文件整理进 wiki
```

Agent 会执行完整的 Ingest → Git Commit → 飞书同步。

之后直接打开飞书上的 INDEX 文档，即可浏览整理后的知识库，所有链接可点击跳转。

### 查询

```
查一下 wiki，XX 竞品的核心优势是什么？
```

### 手动全量同步

```
同步 wiki
```

## 目录结构

```
<工作目录>/
├── raw/                     ← 源文件（不可变）
│   └── inbox/               ← 从飞书拉取的文档放这里
├── wiki/                    ← 编译后的知识库
│   ├── index.md             ← 全局索引
│   ├── log.md               ← 操作日志
│   ├── .feishu-mapping.json ← 本地↔飞书映射表
│   └── <topic>/
│       └── <article>.md
├── .git/                    ← 本地 Git（仅 diff 追踪）
└── .gitignore
```

## 搭配定时任务

在 Hanako 中设置 cron，实现自动拉取飞书文档 → 整理 → 同步：

```
cron 定时任务：
  1. lark-cli docs +fetch --doc <飞书文档token> --as user → 存到 raw/inbox/
  2. 触发 Agent：「raw/inbox/ 有新文件，帮我 ingest」
```

Agent 执行完 ingest 后飞书自动更新，你随时在飞书上看到最新的整理结果。

## 致谢

- [Andrej Karpathy](https://karpathy.ai/) — [LLM Wiki 方法论](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [astro-han/karpathy-llm-wiki](https://github.com/astro-han/karpathy-llm-wiki) — 本项目的上游，提供核心 ingest/query/lint 工作流

## License

MIT（同上游）
