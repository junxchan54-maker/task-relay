---
name: task-relay
description: 面向长工期跨会话任务的文件化任务管理技能。当用户需要在新会话中恢复上次工作现场（"继续上次的任务"）、记录待办任务、更新任务状态、追加进展日志、创建阶段快照（checkpoint）、归档已完成任务或回顾进展时使用。通过 tasks.jsonl（任务状态）、progress.jsonl（进展事件流）与 checkpoints/（阶段快照）三类文件维护任务状态与执行上下文，实现断点续接。
agent_created: true
---

# task-relay

面向**长工期任务**的文件化任务管理 Skill：让 Agent 在任何一次新会话里都能在 30 秒内恢复到上次的现场，不出现断点、不丢失上下文。

## 解决什么问题

长任务跨多个 session 时，常见失效模式：

- 只记录了"要做什么"，没记录"做到哪、为什么这么做"
- 新会话不知道从哪继续，用户被迫反复复述背景
- 并发写入撞 id、日志漏写、隐私信息被原样落盘

task-relay 用三个纯文本文件解决它：**任务状态** + **进展事件流** + **阶段快照**。

## 三类文件

| 文件 | 回答的问题 | 写入方式 |
|------|-----------|---------|
| `tasks.jsonl` | 要做什么？什么状态？ | 追加为主，单行改动用 edit |
| `progress.jsonl` | 做到哪了？为什么这么做？ | 纯追加，永不修改 |
| `checkpoints/` | 这一刻的完整现场是什么？ | 每次新增一个文件 |

任务数据目录（**不是 Skill 安装目录**，见下方「数据存在哪」）：

```
.task-relay/
├── tasks.jsonl
├── progress.jsonl
├── checkpoints/
│   └── 20260608T160000-cp01.json
├── archive.jsonl
└── .backup/
```

## 核心流程

| 流程 | 触发 | 作用 |
|------|------|------|
| **resume** | "继续上次的任务" / 新会话开工 | 读三个文件 → 输出现场摘要 + 下一步 |
| 添加任务 | "记件事：X" | 脱敏后追加到 tasks.jsonl |
| 更新状态 | "X 做完了" | 改任务行 + 追加 progress 事件 |
| checkpoint | "存个档" | 生成阶段现场快照，含 next_step |
| 归档 | "清一下已完成" | 移入 archive.jsonl，不物理删除 |
| 回顾 | "回顾一下今天" | 按时间线输出 progress |

## 相比 v1 的改进

**P0（原设计目标无法达成的部分）**

- 新增 `progress.jsonl` 进展事件流与 `checkpoints/` 阶段快照——原来的文件只存"任务存在"，不存"执行上下文"
- 新增 **resume 恢复流程**，明确"会话开始时怎么把状态读回来"，补齐断点续接最后一公里
- 修正写入模型：原文档的 "write 追加写入（append 模式）" 不存在（write 覆写全文），会直接清空历史；改为"追加用 read 全文+覆写"或"单行改动用 edit 并保证 old_string 唯一"

**P1（结构性缺陷）**

- 新增 `parent` / `depends_on` / `priority`，支持任务拆解与依赖
- id 由 `max+1` 改为 `时间戳+随机后缀`，消除并发撞号，并加入唯一性校验
- 补全状态机（`idea/pending/in_progress/blocked/done/cancelled`）与转换规则，明确 `resolved` 与 `status` 的一致性约束
- "agentTurn 结束时自动写日志"改为"显式 checkpoint 时写"——Agent 没有 turn_end 钩子，且无法取得 tokens 字段
- 新增 `schema` 版本号字段，为后续结构迁移留路

**P2（隐私）**

- 脱敏范围从"仅日志"扩展到**全部文件**，重点覆盖 `tasks.jsonl` 的 `content`
- 补齐中国大陆高频 PII：手机号、身份证、银行卡、邮箱、统一社会信用代码
- 删除不合理规则"缩减超 50% 整条替换为 `[PRIVACY_FILTERED]`"（字符缩减比例与隐私强度无关，会误杀正常内容）
- 清理改为**归档而非物理删除**，且覆写前自动备份

**P3（工程与可用性）**

- 明确全局 / 项目级路径的优先级判定规则（原文档只列表未定规则）
- 明确时间戳必须用系统命令获取，禁止手写推算
- `allowed-tools` 收敛为 `read` / `write` / `edit` / `exec`，其中 `exec` 仅用于执行 `date` 取真实时间戳
- 声明与平台内置任务工具、MEMORY 的**边界与不重复记账原则**
- 补负例（"什么情况下不要读写文件"）与统一输出模板
- 长参考文档拆到 `references/` 按需加载，主文件只保留骨架和硬约束
- 新增异常处理与容错约定（第 9 节）：坏行跳过、缺参确认、未知 schema 停止写入、覆写后自检

## 目录结构（Skill 包）

**本仓库根目录即 Skill 目录**，安装时整目录使用：

```
task-relay/
├── SKILL.md                          # 主文件：元数据 + 核心流程 + 硬约束 + 异常处理
├── README.md                         # 本文件
└── references/                       # 按需加载的参考文件，必须一起安装
    ├── data-schema.md                # 完整字段表、JSON 示例、ID 规则、状态流转、checkpoint 字段
    └── privacy-redaction.md          # 脱敏正则、PII 清单、禁止的旧逻辑、兜底原则
```

`SKILL.md` 中有 3 处按需加载 `references/` 下文件的指令（第 2 节、3.6 节、第 6 节）。**这两个文件是 Skill 的一部分，不是可选附件。**

## 安装

关键：**整目录安装，不要只下载 `SKILL.md`**。安装和触发阶段都不会自动创建 `references/` 下的文件，缺失时只能靠正文硬约束降级运行，详细字段表和脱敏规则会静默丢失。

本 Skill 遵循通用的 Agent Skills 目录约定：把**包含 `SKILL.md` 和 `references/` 的整个 skill 目录**放进目标 Agent 的 skills 目录即可，与具体平台无关。

方式一，Git 用户级安装（推荐）：

```bash
git clone https://github.com/junxchan54-maker/task-relay.git ~/.workbuddy/skills/task-relay
```

方式二，下载本仓库的 zip，解压后把整个 `task-relay/` 目录放进 `~/.workbuddy/skills/`：

```
~/.workbuddy/skills/
└── task-relay/
    ├── SKILL.md
    ├── README.md
    └── references/
        ├── data-schema.md
        └── privacy-redaction.md
```

项目级安装：把同一目录放到项目根目录下的 skills 目录，如 `.workbuddy/skills/task-relay/` 或 `<项目>/.claude/skills/task-relay/`。

安装后目录名保持 `task-relay`，与 `SKILL.md` frontmatter 里的 `name` 一致。

> 不同 Agent 的 skills 目录位置不同（例如用户级全局目录、项目级 `.workbuddy/skills/`、`.claude/skills/` 等）。上面命令中的路径仅作示例，请替换为目标 Agent 实际使用的 skills 目录。判断标准只有一个：该目录下的 `SKILL.md` 能被 Agent 在会话中自动发现，且 `references/` 与其同级。

## 快速上手

```
你：记件事：把 XX 模块的迁移方案定下来
你：（干一段活之后）存个档
你：（下次新会话）继续上次的任务
```

| 你说 | Skill 做什么 |
|------|-------------|
| 继续上次的任务 / 接着干 | resume 恢复现场并给出下一步 |
| 记件事：X / 这是个想法：X | 添加任务（脱敏后写入，后者 status 为 idea） |
| 列一下任务 / 我的待办 | 列出未完成任务 |
| X 开工了 / X 卡住了因为 Y / X 做完了 | 更新状态并同步追加进展事件 |
| 存个档 / checkpoint | 写入阶段快照 |
| 回顾一下今天 | 查询 progress 时间线 |
| 清一下已完成 / 看归档 | 归档（先展示确认，不物理删除）/ 读归档 |

日常闲聊里提到"任务""待办"但没有明确操作意图时，Skill 不会读写任何文件。

## 数据存在哪

任务数据**不放在 Skill 目录里**，而是按以下优先级单独存放（见 `SKILL.md` 第 1 节）：

1. 用户显式指定的范围
2. 当前目录在 git 仓库内且 `<git-root>/.task-relay/` 已存在 → 用项目级
3. 其他情况 → 全局 `~/.task-relay/`

项目级首次创建会自动写 `.gitignore`（内容 `*`），避免任务数据被提交进业务仓库。因此卸载或升级 Skill 不会丢任务数据。

## 前置要求

- `allowed-tools` 为 `read` / `write` / `edit` / `exec`。其中 `exec` **仅用于执行 `date` 获取真实时间戳**，Skill 明确禁止手写或推算时间戳。若目标环境不提供 `exec`，需自行替换为等价的时间获取方式。
- 时间戳命令使用 `date -u +"%Y-%m-%dT%H:%M:%SZ"` 与 `date +"%Y%m%d"`，在 Windows 上需有 Git Bash 或 WSL 等提供 `date` 的环境。

## 设计说明

完整字段表与脱敏规则被拆到 `references/`，由主文件按需加载。若加载不到，主文件的硬约束清单（第 2 节末尾）和两条脱敏底线（第 6 节）仍能保证基本行为不崩，但精度会下降。这样做的目的是让日常 resume、列任务等操作不必把长参考文档读进上下文。

异常处理、归档与备份、状态流转、输出模板等完整约定见 `SKILL.md` 第 3、4、8、9 节。

## License

MIT
