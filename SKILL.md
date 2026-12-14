---
name: task-relay
description: 面向长工期跨会话任务的文件化任务管理技能。当用户需要在新会话中恢复上次工作现场（"继续上次的任务"）、记录待办任务、更新任务状态、追加进展日志、创建阶段快照（checkpoint）、归档已完成任务或回顾进展时使用。通过 tasks.jsonl（任务状态）、progress.jsonl（进展事件流）与 checkpoints/（阶段快照）三类文件维护任务状态与执行上下文，实现断点续接。仅用于需跨 session 存活的长期任务；单次会话内的临时步骤拆分、稳定不变的事实与偏好不属于本技能职责，应分别交由平台内置任务工具与 MEMORY 处理。
agent_created: true
allowed-tools:
  - read
  - write
  - edit
---

# task-relay — 长任务断点续接 · 文件化任务管理

**核心思路：Agent 直接用 read/write/edit 操作 JSON Lines 文件，不依赖外部脚本；exec 仅用于执行 date 取真实时间戳（见第 1 节）。**&#82;

**目标不是"记待办"，而是任何一次新 session 都能在 30 秒内恢复到上次的现场。**&#8203;

三类文件各司其职：

| 文件 | 回答的问题 | 写入方式 |
|------|-----------|---------|
| `tasks.jsonl` | 要做什么？什么状态？ | 追加为主，单行改动用 edit |
| `progress.jsonl` | 做到哪了？为什么这么做？ | **纯追加，永不修改** |
| `checkpoints/` | 这一刻的完整现场是什么？ | 每次新增一个文件 |

---

## 1. 文件位置与优先级

| 范围 | 路径 |
|------|------|
| 全局（默认） | `~/.task-relay/` |
| 项目级 | `<git-root>/.task-relay/` |

**优先级规则（必须先判断，不要两边都写）：**

1. 用户显式指定了范围 → 用用户指定的
2. 当前目录在 git 仓库内**且** `<git-root>/.task-relay/` 已存在 → 用项目级
3. 其他情况 → 用全局 `~/.task-relay/`

**首次创建规则：**

- 项目级首次创建 → 在该目录写 `.gitignore`（内容 `*`），避免任务数据被提交进业务仓库
- 全局 `~/.task-relay/` 本身不在任何仓库内 → **不需要** `.gitignore`
- 目录默认结构：

```
.task-relay/
├── tasks.jsonl
├── progress.jsonl
├── checkpoints/
│   └── 20260608T160000-cp01.json
├── archive.jsonl          # 清理时归档，不物理删除
└── .backup/               # 覆写前备份
```

**时间戳获取：** 必须用系统命令取真实时间，禁止手写/推算。

```bash
date -u +"%Y-%m-%dT%H:%M:%SZ"          # 写 created/ts 用这个
date +"%Y%m%d"                          # 文件名日期用这个
```

---

## 2. 数据结构（骨架）

### 2.1 tasks.jsonl

三类文件的职责与写入方式见开头表格。仅在组装或校验一行数据、生成 id、判断状态流转时，按需加载 references/data-schema.md（完整字段表、JSON 示例、ID 规则、状态流转图）。日常 resume / 列任务不必读。

不加载参考文件也必须遵守的硬约束：

每行一个 JSON 对象，追加写入：
- 所有行都带 schema: 1
- id 用时间戳+随机后缀，生成后 read 校验唯一
- status 取值 idea / pending / in_progress / blocked / done / cancelled；event 取值 progress / decision / blocked / unblocked / note
- progress.jsonl 每行一个事件，纯追加永不修改；summary 决策类必须写"为什么"
- checkpoints/<ts>-<seq>.json 每次新增一个文件，next_step 不可为空
- resolved 与 status 必须一致：终态必有、非终态必无

---

## 3. 核心流程

### 3.1 ▶ resume — 恢复现场（最重要）

```
触发："继续上次的任务"/"上次做到哪了"/"接着干"/新 session 开工时主动执行
```

1. 按第 1 节优先级定位 `.task-relay/`
2. 不存在 → 说明这是首次，直接问用户要做什么
3. 存在 → 依次读取：
   - `tasks.jsonl` → 筛出 `pending` / `in_progress` / `blocked`
   - `progress.jsonl` → 取最后 20 条（跨多次 session 的近期上下文）
   - `checkpoints/` → 取**最新的一个**文件
4. 输出一段**现场摘要**（固定模板，见下方），格式如下：

```markdown
## 上次做到哪了（截至 2026-06-11 08:00 UTC）

**进行中**
- 🟡 20260608T160000-a3f1 调研 Rust 异步模型（P1，dev）
  下一步：接入 pipeline 并补集成测试

**受阻**
- 🔴 无

**待办（未开工）**&#8203;
- 🔲 ...

**关键决策**：选定 tokio（原因：团队已有经验）
**产出**：src/pool.rs、docs/adr-001.md
**遗留问题**：QPS 上限是否需要压测？

---
要接着做哪一项？（默认：继续 20260608T160000-a3f1 的下一步）
```

5. **不要在用户确认前自行开工改代码

### 3.2 添加任务

```
触发："记件事"/"添加任务"/"记录一下"/"这是个想法"
```

1. 读 `tasks.jsonl`
2. 解析意图：
   - 默认 `status = pending`
   - "想法/maybe/idea" → `idea`
   - 提到前面有父任务 → 写 `parent`
3. **先脱敏 content**（第 6 节），再构造 JSON 行
4. 生成 id（可能撞号则重试），确认唯一
5. 追加写入 `tasks.jsonl`
6. 回复确认（回显 id + 内容）

### 3.3 列出任务

```
触发："列一下任务"/"我的待办"/"看看任务"/"继续任务"
```

1. 读 `tasks.jsonl`
2. 过滤：
   - 无参数 → `status not in (done, cancelled)`
   - "只看 dev 的" → 加 `tag == "dev"`
   - "看看 blocked 的" → 按 status 过滤
   - "看全部" → 含 done/cancelled
3. 按 `priority` 升序（P0 优先）、再按 `created` 排序
4. 用 3.7 的固定模板输出

状态符号（**统一使用，不得自创**）：

| status | 符号 |
|--------|------|
| pending | 🔲 |
| in_progress | 🟡 |
| blocked | 🔴 |
| done | ✅ |
| cancelled | ⚫ |
| idea | 💡 |

### 3.4 查看单个任务

```
触发："任务 X 是什么"/"看看 task 20260608T160000-a3f1"
```

1. 读 `tasks.jsonl` 定位该行
2. 再读 `progress.jsonl` 中 `task == 该 id` 的全部事件
3. 输出：任务全字段 + 该任务的进展时间线（事件倒序）

### 3.5 更新状态 / 记录进展

```
触发："X 开工了" → in_progress
     "X 卡住了，因为 Y" → blocked（同时写一条 blocked 进展）
     "X 做完了" → done（写 resolved + 一条 progress 事件）
     "这不是任务了" → cancelled
```

1. 读 `tasks.jsonl`，按 id 精确匹配；只有 id 匹配不到时才用内容模糊匹配，且**必须回显匹配到的那一行让用户确认**
2. **改单行用 `edit`，`old_string` 必须包含该行完整内容**（含 id），确保唯一；若同一行内容出现多次，改为"读全文 → 改目标行 → 覆写"并先备份到 `.task-relay/.backup/`
3. 状态变更**必须**同步追加一条 `progress.jsonl` 事件，说明变更原因
4. `done` / `cancelled` 必须写 `resolved`；回退终态必须删除 `resolved` 并说明原因

### 3.6 写入 checkpoint

```
触发："存个档"/"记录一下现场"/"checkpoint"/一个阶段完成时主动询问
```

1. 读 `tasks.jsonl` + `progress.jsonl` 尾部
2. 按需加载 references/data-schema.md，按其中 checkpoint 字段组装，`next_step` 必填
3. **新增**一个 `checkpoints/<ts>-<seq>.json` 文件（绝不覆盖旧快照）
4. 同时在 `progress.jsonl` 追加一条 `note` 事件指向该 cp
5. 回复：本次快照摘要 + 下一次 resume 将读到什么

### 3.7 清理 / 归档

```
触发："清一下已完成"/"归档已完成"
```

1. 读 `tasks.jsonl`，筛出 `done` / `cancelled`
2. **展示**将被动到的全部任务（id + 内容 + 完成时间），请求确认
3. 确认后：
   - 把待移除行**追加**进 `archive.jsonl`（带归档时间戳），**不物理删除**
   - 从 `tasks.jsonl` 移除这些行（此为唯一全量覆写场景，覆写前备份到 `.task-relay/.backup/`）
4. 回复：归档条数 + archive 文件位置
5. 恢复入口：`"看归档"` → 读 `archive.jsonl`

### 3.8 查询进展 / 历史

```
触发："回顾一下今天做了什么"/"看看上次的记录"/"这个任务为什么这么定"
```

- 今日 → 读 `progress.jsonl`，筛 `ts` 落在今天（本地时区）
- 指定日期段 → 按 `ts` 过滤
- 按 `ts` 排序，输出 markdown 时间线

---

## 4. 输出模板（统一，不得自创格式）

列任务固定格式：

```markdown
🔲 20260608T160000-a3f1  [P1/dev]  调研 Rust 异步模型
🟡 20260608T170000-c9d0  [P1/dev]  接入 pipeline ← 父: a3f1
🔴 20260608T180000-e1b2  [P2/ops]  staging 权限待开通（等运维）
```

规则：`符号 id [优先级/标签] 内容`，括号内只写非默认值；子任务后缀 `← 父: <短id>`。

---

## 5. 与平台能力的边界（避免双写不一致）

| 场景 | 用哪个 | 说明 |
|------|--------|------|
| 单次 session 内的临时步骤拆分 | 平台内置任务工具 | 会话结束即失效，**不要**写入 task-relay |
| 需要跨 session 存活的长期任务 | task-relay `tasks.jsonl` | 只写一次，不要两边都写 |
| 长期事实、用户偏好、项目约定 | 平台 MEMORY | 与任务状态无关的稳定信息 |
| 任务进展、决策、阶段现场 | task-relay `progress.jsonl` + `checkpoints/` | 会随任务推进变化的动态信息 |
| 每日工作总结 | 平台记忆日志 | task-relay 的 progress 是任务粒度，不是日记 |

**判定口径：会随任务推进而失效/变化的信息 → task-relay；稳定不变的信息 → MEMORY。**&#8203;

---

## 6. 隐私脱敏（强制，覆盖所有文件）

**必须在写入前执行**，且**不只针对日志——`tasks.jsonl` 的 `content` 是最高风险位置**，密钥、客户名、内部代号最常出现在任务描述里。

### 6.1 覆盖范围

tasks.jsonl · progress.jsonl · checkpoints/*.json · archive.jsonl 全部，其中 tasks.jsonl 的 content 是最高风险位置。

写入文本前按需加载 references/privacy-redaction.md，按序应用其中的正则规则与 PII 清单。不加载时也必须遵守两条原则：
- 只替换命中的敏感片段，其余内容完整保留；命中 ≥2 类时标记 redacted: true
- 禁止"缩减超 50% 就整条替换"的错误做法；无法确定是否敏感时先问用户，不要写入

异常处理统一见第 9 节。

---

## 7. 场景触发速查

| 用户说 | 操作 |
|--------|------|
| "记件事：X" | 添加任务（脱敏后 pending） |
| "这是个想法：X" | 添加任务（status = idea） |
| "列一下任务 / 我的待办" | 列出未完成任务 |
| "X 开工了" | 状态 → in_progress + progress 事件 |
| "X 卡住了因为 Y" | 状态 → blocked + blocked 事件 |
| "X 做完了 / 搞定了" | 状态 → done + resolved + progress 事件 |
| "存个档 / checkpoint" | 写入 checkpoint |
| "继续上次的任务 / 接着干" | **resume 恢复现场** |
| "回顾一下今天" | 查询 progress 时间线 |
| "清一下已完成" | 归档（先展示确认，不物理删除） |
| "看归档" | 读 archive.jsonl |

**不应触发的情况（负例）：**

- 日常闲聊里出现"任务""待办"等词，但**没有**明确指向本系统的操作意图 → 不读写任何文件
- 用户只是询问某个概念 → 纯回答
- 单次会话内的临时步骤规划 → 用平台内置任务工具，不写 task-relay

---

## 8. 规则

1. **`progress.jsonl` 纯追加，永不修改**——这是断点续接的基石。
2. **1. tasks.jsonl 以追加为主：追加用"read 全文 → 末尾拼接 → 覆写"（write 无 append 模式），单行改动用 edit（old_string 含完整行+id 保证唯一），移除行的全量覆写仅限归档且必须先备份。
3. **任何写入前先脱敏**，覆盖全部文件，尤其 `content`。
4. **时间戳必须用系统命令获取**，禁止手写或推算。
5. **id 用时间戳+随机后缀**，不用 max+1；生成后校验唯一。
6. **`resolved` 与 `status` 必须一致**：终态必有、非终态必无。
7. **归档不删除**，写入 `archive.jsonl`。
8. **删除/归档前必须展示待操作清单并获得确认。**&#8203;
9. **每次 resume / checkpoint 必须给出 `next_step`**——没有下一步的动作不算完成一次交接。
10. **无明确意图时不读写任务文件。**&#8203;
11. **不重复记账**：会话内临时步骤用平台任务工具，跨会话长期任务才用 task-relay。
12. **无法判断是否敏感时，先问用户。**&#8203;
13. 异常按第 9 节处理：坏行跳过不修改、必填项缺失先确认、未知 schema 停止写入、覆写后自检。

---

## 9. 异常处理与容错

以下约定优先于正常流程；遇到异常时不得静默跳过、不得猜测写入。

9.1 读到非法 JSON 行 / 文件损坏

- 逐行解析；无法解析的行跳过但不修改文件，并在输出中报告"已跳过 N 行坏数据"及其行号
- progress.jsonl 是"纯追加、永不修改"的：坏行只跳过、不修复、不删除；resume 取"最后 20 条"时按可解析的行取，并在现场摘要里注明有坏行
- checkpoints/ 中某个 JSON 损坏 → 跳过该文件，取次新的一个；全部损坏则按无 checkpoint 处理并告知用户
- tasks.jsonl 出现坏行 → 报告用户，询问是否清理；清理属于全量覆写，必须先备份到 .task-relay/.backup/

9.2 缺参数 / 必填字段为空

- next_step 无法确定 → 向用户确认后再写 checkpoint，不写"待定"等占位值、不留空
- content / summary 为空或无法确定 → 向用户追问，不构造占位行
- 任务标识不明（用户只说"做完了"没说是哪个）→ 按 3.5 回显候选让用户确认，不默认匹配
- 定位不到 .task-relay/ → 按 3.1 视为首次，问用户要做什么

9.3 未知 schema 版本

- 读到 schema != 1 或出现不认识的字段 → 停止写入，报告"数据格式版本不匹配"并展示原始行，请用户确认
- 不猜测式解析、不就地升级/改写旧格式数据

9.4 写入后自检

任何 write 覆写（含追加拼接覆写、归档移除）之后，必须 read 回来确认：

1. 每行/每文件可被 JSON 解析
2. 行数符合预期（追加 +1；归档 -N；单行改动总数不变）
3. 目标新行内容完整、未被截断
自检失败 → 从 .task-relay/.backup/ 恢复并报告用户，不做第二次猜测写入。

9.5 异常时的输出

统一用以下简短格式，不套正常模板：

⚠️ 异常：<类型>
影响：<文件 / 行号 / 条数>
已采取：<跳过 / 备份 / 恢复 / 停止写入>
需要你：<确认项，或"无需操作">

## 10. 最小可用示例（首次使用）

```bash
# 1. 建目录（项目级示例）
mkdir -p .task-relay/checkpoints .task-relay/.backup
printf '*\n' > .task-relay/.gitignore

# 2. 取当前时间
date -u +"%Y-%m-%dT%H:%M:%SZ"
```
