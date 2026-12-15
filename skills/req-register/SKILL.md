---
name: req-register
description: >-
  Registers a new REQ or amends the REQ bound to the current git branch.
  Use ONLY when the user explicitly says「按工作流登记需求」「建 REQ」「登记需求」
  「生成 REQ 台账」「另开新 REQ」, or clearly asks to create/update a backlog
  entry. Do NOT use just because the user described a feature or asked for code.
---

# 登记 REQ（步骤 ①）

按 REQ 文档驱动工作流登记或补充需求。本阶段**只改文档仓台账/详情**，不改业务代码。

**触发闸门**：用户必须明确要求登记 / 建 REQ / 生成台账（或明确「另开新 REQ」）。仅描述功能、直接改代码、讨论方案 → **不要**调用本 skill、**不要**写台账。

## 前置：路径配置

1. 读取 `.cursor/rules/req-workflow.local.mdc`。
2. 若缺失：停止并提示用户运行 `cursor-std configure-req`（带 `--doc-root` 与至少一个 `--repo`）。**禁止猜测路径。**
3. 从配置取得：文档根、`backlog/`、feature-doc、changelog、repo label 列表。

细则可对照 `.cursor/skills/standards/req-workflow/WORKFLOW.md` 的 Step 1 / 2a / 2b。

## 分支闸门（新建前必做）

在分配新序号、写入台账**之前**：

1. 在配置的各代码仓执行 `git branch --show-current`（及必要时 `git status -sb`）。
2. 从分支名用正则提取 `REQ-\d{8}-\d{2}`（如 `feat/REQ-20260716-01-export` → `REQ-20260716-01`）。多仓命中不同 ID 时，向用户确认以哪个为准。
3. **命中分支 REQ**，且用户描述是调整 / 补充 / 细化 / 改交互 / 补验收（相对该 REQ 主题可归入）→ **不要新建序号**。走「归入当前 REQ」：
   - 更新该 REQ 台账备注（标明「范围变更」或「补充细化」）与（若有）详情文件；
   - 改写/追加「确认理解」与验收句；
   - 结束简报写清：归入了哪个 REQ、改了哪些文档字段。
4. **命中分支 REQ**，但新描述与该 REQ 主题**可能不搭** → **停止生成**，先用中文请用户确认二选一：「归入 `REQ-…`」或「另开新 REQ」。未回复前禁止写台账新行。
5. **分支无名 REQ-ID**（或用户已明确「另开 / 新需求」）→ 按下方「新建步骤」执行。

## 新建步骤

1. 确认今天日期，分配下一序号：`REQ-YYYYMMDD-XX`（同日已有则递增）。
2. 归类：优化 / 小需求 / BUG / 完整功能；「端」用配置中的 label。
3. 在 `backlog/REQ-index.md` **加一行**（状态默认 `待评估`，或用户指定）。
4. 写清「确认理解」：改哪些仓、做成什么样算完、1～3 条验收句（可写在台账标题/详情中）。
5. 完整功能或跨仓复杂改动：从 `backlog/_template.md` 复制出 `REQ-YYYYMMDD-XX-短标题.md`，并起草版本功能文档骨架（若用户要求）。
6. 轻量需求可不建详情文件。

## 结束简报（中文）

- 动作：新建 / 归入已有 REQ
- REQ-ID、类型、端、台账/详情路径
- 验收句摘要（若为归入：写明新增/作废的验收句）
- 提醒：下一步说「按 REQ-xxx 实现」进入 `implement-req`；主路径定稿后可说「补 E2E」进入 `add-e2e-test`

## 禁止

- 用户未明确要求登记 / 建 REQ 时，主动新建台账行或详情文件
- 分支已绑定 REQ 时，把补充/细化直接建成新序号（除非用户确认另开）
- 疑似不搭时未经用户确认就新建或强行归入
- 改业务代码仓
- 更新 changelog / 功能真相 / ops（留给阶段 B）
- 在缺少 `req-workflow.local.mdc` 时继续执行
