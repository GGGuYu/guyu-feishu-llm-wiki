---
name: guyu-feishu-llm-wiki
description: |
  个人知识库系统——本地 Markdown Wiki + 飞书云端同步。
  基于 Karpathy LLM Wiki 模式：素材放入 raw/，自动编译为 wiki/ 页面，通过本地 Git 追踪变化，同步到飞书云文档。
  触发词：wiki、知识库、消化、ingest、查wiki、add to wiki、同步wiki、sync wiki、/wiki-sync。
  Forked from astro-han/karpathy-llm-wiki.
---

# Guyu Feishu LLM Wiki

个人知识库，本地 Markdown Wiki + 飞书云端同步。核心流程：

```
raw/（源文件）→ ingest → wiki/（本地知识库）→ git commit → sync → 飞书云文档
```

每次 ingest 完成后，Git 记录变化，再根据 Git diff 精准同步变化的文件到飞书。飞书上所有文档放在一个统一文件夹中，INDEX.md 作为入口目录，所有链接可点击跳转。

## 依赖

- `lark-cli` — 飞书 CLI 工具（需已登录，有 doc/drive 读写权限）
- `git` — 纯本地使用（见下方重要声明）

> ⚠️ **Git 使用约束（重要）**
>
> Git 在本 skill 中**仅作为本地 diff 追踪工具**，用于记录 wiki/ 的文件变更历史，供同步步骤精确识别变化文件。
>
> 明确禁止的行为：
> - ❌ 不要执行 `git push`
> - ❌ 不要添加 remote（`git remote add`）
> - ❌ 不要关联任何远程仓库（GitHub/GitLab 等）
> - ❌ 不要在未征得用户同意的情况下操作 `.git/config`
>
> 唯一允许的 Git 操作：
> - ✅ `git init`（初始化时，仅一次）
> - ✅ `git add -A wiki/ raw/`（每次 ingest 后）
> - ✅ `git commit -m "..."`（每次 ingest 后）
> - ✅ `git diff --name-only HEAD~1 -- wiki/`（同步前获取变化清单）
> - ✅ `git log --oneline -5`（查看历史，按需）

## Architecture

所有文件在用户当前工作目录下：

```
<workspace>/
├── raw/                     ← 不可变源文件
│   ├── inbox/               ← 飞书定时拉取的文档放这里
│   └── <topic>/             ← 按主题分类
├── wiki/                    ← 编译后的知识库
│   ├── index.md             ← 全局索引
│   ├── log.md               ← 操作日志
│   ├── .feishu-mapping.json ← 本地↔飞书映射表
│   └── <topic>/
│       └── <article>.md
├── .git/                    ← 本地 Git（仅用于 diff 追踪，不 push）
└── .gitignore               ← 忽略 .feishu-mapping.json
```

Templates 在 `references/` 目录下。本 skill fork 自 [astro-han/karpathy-llm-wiki](https://github.com/astro-han/karpathy-llm-wiki)，在其基础上增加了飞书同步和 Git 追踪能力。

### .feishu-mapping.json 格式

```json
{
  "folder_token": "飞书 My Wiki 文件夹 token",
  "index_doc_token": "INDEX.md 对应的飞书文档 token",
  "index_doc_url": "INDEX 文档的飞书链接",
  "pages": {
    "wiki/topic/page.md": {
      "doc_token": "xxx",
      "doc_url": "https://xxx.feishu.cn/docx/xxx",
      "synced_at": "2026-05-31T10:00:00"
    }
  }
}
```

---

## Init（初始化）

首次使用时执行。必须在当前工作目录下操作。

1. 检查当前目录：
   - 如不存在 `raw/` 和 `wiki/` → 创建（含 `.gitkeep`）。
   - 如已存在 → 跳过创建，提示用户「知识库已存在」。

2. 创建初始化文件：
   - `wiki/index.md` — 内容：`# Knowledge Base Index`。
   - `wiki/log.md` — 内容：`# Wiki Log`。
   - `.feishu-mapping.json` — 内容：
     ```json
     {
       "folder_token": "",
       "index_doc_token": "",
       "index_doc_url": "",
       "pages": {}
     }
     ```

3. 初始化 Git（仅本地）：
   ```bash
   git init
   ```
   创建 `.gitignore`：
   ```
   .feishu-mapping.json
   ```
   执行首次提交：
   ```bash
   git add -A
   git commit -m "init: wiki 知识库初始化"
   ```

4. 创建飞书文件夹：
   ```bash
   lark-cli drive +create-folder --name "My Wiki"
   ```
   从返回结果提取 `folder_token`，写入 `.feishu-mapping.json`。

5. 创建飞书 INDEX 文档：
   ```bash
   lark-cli docs +create --api-version v2 --doc-format markdown \
     --title "知识库索引" \
     --parent-token "<folder_token>" \
     --content "$(cat wiki/index.md)"
   ```
   记录 `doc_token` 和 `doc_url` 到 `.feishu-mapping.json`。

6. 输出初始化摘要。

---

## Ingest（核心工作流）

完整链路，按顺序强制执行每一步：

```
Step 1: Fetch      → 源文件存入 raw/
Step 2: Compile    → 提取概念，写入 wiki/ 页面
Step 3: Cascade    → 级联更新受影响的其他页面
Step 4: Post-Ingest → 更新 INDEX.md 和 LOG.md
Step 5: Git Commit → 本地提交，记录 diff
Step 6: Sync       → 根据 Git diff 同步变化到飞书
```

Step 1-4 沿用 Karpathy LLM Wiki 的标准 ingest 逻辑。

### Step 1: Fetch (raw/)

1. 获取源文件内容（本地文件路径 / URL / 直接粘贴文本）。
2. 选择主题目录，优先复用 `raw/` 下已有子目录。
3. 保存为 `raw/<topic>/YYYY-MM-DD-descriptive-slug.md`。
   详见 `references/raw-template.md`。

### Step 2: Compile (wiki/)

- 与已有文章核心观点相同 → 合并，更新相关章节。
- 全新概念 → 新建文章。
- 跨多主题 → 放在最相关目录，交叉引用。
- 检查事实冲突并标注。

详见 `references/article-template.md`。

### Step 3: Cascade Updates

1. 扫描同主题目录下受影响的文章。
2. 扫描 `wiki/index.md` 中相关概念的文章。
3. 更新所有受实质性影响的文章。

### Step 4: Post-Ingest

1. 更新 `wiki/index.md`。**必须使用表格格式**，每行三列：Article（链接）、Summary（一句话摘要）、Updated（日期）。参照 `references/index-template.md`。
   - 摘要必须写，不能省略。Agent 后续查询时依赖摘要判断相关性。
2. 追加 `wiki/log.md`：
   ```
   ## [YYYY-MM-DD] ingest | <主文章标题>
   - Updated: <级联更新的文章>
   ```

### Step 5: Git Commit

```bash
git add -A wiki/ raw/
git commit -m "ingest: <主文章标题>"
```

⚠️ 仅本地提交，不 push。

### Step 6: Sync to Feishu

根据 Git diff 精准同步变化的文件到飞书。

**6.1 获取变化清单：**

```bash
git diff --name-only HEAD~1 -- wiki/
```

判断每个文件的变化类型：
- 仅 HEAD 中存在 → **新增**
- 两边都存在但内容不同 → **修改**
- 仅 HEAD~1 中存在 → **删除**

**6.2 处理 INDEX.md：**

INDEX.md 最后处理（等所有页面链接映射完成后），先跳过。

**6.3 同步变化的页面：**

遍历 diff 清单中的每个文件（排除 index.md / log.md / .feishu-mapping.json）：

1. 读取文件内容。
2. **转换链接**：扫描 `[text](relative/path.md)` 形式的链接，在 `.feishu-mapping.json` 的 `pages` 中查找目标文件路径。找到 → 替换为飞书文档链接。未找到 → 保留原链接。
3. 查 `.feishu-mapping.json`：
   - **文件类型为新增/修改，映射表中已有** → 更新飞书文档：
     ```bash
     lark-cli docs +update --api-version v2 --doc "<token>" \
       --command overwrite --doc-format markdown \
       --content "<转换链接后的内容>"
     ```
   - **文件类型为新增，映射表中没有** → 创建飞书文档：
     ```bash
     lark-cli docs +create --api-version v2 --doc-format markdown \
       --title "<文章标题>" \
       --parent-token "<folder_token>" \
       --content "<转换链接后的内容>"
     ```
     记录返回的 `doc_token` 和 `doc_url` 到 `.feishu-mapping.json`。
   - **文件类型为删除，映射表中有** → 不自动删除飞书文档（安全考虑）。在同步摘要中提醒用户手动处理。
4. 刷新 `synced_at` 时间戳。

**6.4 最终更新 INDEX 文档：**

所有页面同步完成后，重新读取 `wiki/index.md`，利用 `.feishu-mapping.json` 将所有本地链接替换为飞书链接。更新飞书 INDEX 文档：

```bash
lark-cli docs +update --api-version v2 --doc "<index_doc_token>" \
  --command overwrite --doc-format markdown \
  --content "<所有链接已替换为飞书链接的完整 index.md>"
```

**6.5 保存映射表 + 输出：**

保存 `.feishu-mapping.json`。

```
飞书同步完成！
- 📂 文件夹：My Wiki
- 📄 INDEX 文档：https://xxx.feishu.cn/docx/xxx（打开浏览全部知识）
- 新建 X 个文档，更新 Y 个文档
```

---

## Query（查询 wiki）

沿用 Karpathy LLM Wiki 标准流程。

1. 读取 `wiki/index.md` 定位相关文章。
2. 读取文章，综合回答。
3. 优先使用 wiki 内容，引用来源。
4. 仅输出到对话，不写文件。

### Archiving（存档查询结果）

用户要求存档时：
1. 写入新 wiki 页面（`references/archive-template.md`）。
2. 更新 `wiki/index.md` + `wiki/log.md`。
3. **继续执行 Ingest 的 Step 5 (Git Commit) 和 Step 6 (Sync to Feishu)**。

---

## Lint（健康检查）

沿用 Karpathy LLM Wiki 标准流程。lint 不改变页面内容，**不触发 Git commit 和飞书同步**。

---

## +sync（手动全量同步）

用户说「同步 wiki」「/wiki-sync」时，跳过 Git diff，将 wiki/ 下所有 .md 文件全量同步到飞书。执行 Sync to Feishu 完整流程（6.2-6.5），但遍历所有文件而非仅 diff 清单。用于首次同步或修复不一致。

---

## Conventions

- 所有 Markdown 使用标准格式，链接用相对路径。
- wiki/ 只支持一级主题子目录。
- 日期格式：YYYY-MM-DD。
- lark-cli 操作文档时带 `--api-version v2`。
- 飞书同步的文档和文件夹默认创建在「云盘 / 我的文档库」下（取决于 Agent 身份：bot 在云盘，user 在文档库）。INDEX 文档作为入口，打开即可浏览全部知识。
- 删除本地文件时**不自动删除**飞书对应文档，需用户手动确认。
- `.feishu-mapping.json` 不入 Git（`.gitignore`）。
- Init 在当前工作目录执行。Ingest / Query / Lint / +sync 检查当前目录是否有 `wiki/index.md`，没有则提示先执行 Init。
