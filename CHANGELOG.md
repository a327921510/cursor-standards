# Changelog

本文件记录 cursor-standards 的版本变更。遵循 [Semantic Versioning](https://semver.org/)。

## [Unreleased]

## [0.3.10] - 2026-12-22

> tag `v0.3.10`。其他项目：`cursor-std install <目标> --version 0.3.10`

### Added
- `std-api-int64`：接口文档中的 `integer`/`int64`（及 `Long`）前后端按 **string** 对接；禁止当成 JS `number`，并要求 JSON 以字符串传输，避免长整型精度截断。

## [0.3.9] - 2026-12-22

> tag `v0.3.9`。其他项目：`cursor-std install <目标> --version 0.3.9`

### Changed
- `commit-helper`：按口令分流。出文案仍只读暂存区；用户说「提交 / 拆分提交」时，仅对已暂存改动合理分组并 commit。
- `std-git-workflow` / `req-workflow`：与上述提交口令对齐。

## [0.3.8] - 2026-12-15

> tag `v0.3.8`。其他项目：`cursor-std install <目标> --version 0.3.8`

### Added
- `std-mobile-stack`：移动端页面栈交互原则（列表进详情如 App 新开一页罩住列表，返回后列表原样；优先 KeepAlive / 等价缓存；仅移动端，不含管理后台 / PC）。

### Changed
- `std-req-workflow` / `req-register` / `req-workflow`：仅用户明确要求「登记/建 REQ」时才写台账；口头需求或直接改码时禁止擅自新建 REQ。

## [0.3.7] - 2026-12-03

> tag `v0.3.7`。其他项目：`cursor-std install <目标> --version 0.3.7`

### Changed
- `gen-manual-test`：新增深度档（`骨架`/`细`）、细档覆盖门禁、写用例前信号表、大范围强制分批；细档禁止对范围内弹窗「另开专项」逃避。

## [0.3.6] - 2026-12-03

> tag `v0.3.6`。其他项目：`cursor-std install <目标> --version 0.3.6`

### Changed
- `gen-manual-test` / `req-workflow` / `std-req-workflow` / `sync-req-docs`：明确人工详测**非工作流必经**；仅用户点名时使用，多用于大型模块功能；禁止归档/实现后擅自生成。

## [0.3.5] - 2026-12-03

> tag `v0.3.5`。其他项目：`cursor-std install <目标> --version 0.3.5`

### Added
- `gen-manual-test` skill：按代码生成模块级人工详测 Markdown（P0/P1/P2）；禅道等导入 CSV 为可选附录。
- `req-workflow`：步骤 ⑤ 拆 F1（`gen-manual-test`）/ F2（短用例写回 REQ）；阶段对照与口令速查同步。

### Changed
- `std-req-workflow.mdc` / `add-e2e-test`：交叉引用 `gen-manual-test`。

## [0.3.4] - 2026-11-13

> tag `v0.3.4`。其他项目：`cursor-std install <目标> --version 0.3.4`

### Changed
- `std-req-workflow` / `req-register`：当前 git 分支名含 `REQ-ID` 时，调整/补充/细化默认归入该 REQ，禁止默认另开序号；与主题可能不搭时生成前先请用户确认。
- `req-workflow` / `WORKFLOW.md` / `implement-req`：与上述分支闸门对齐（Step 1、口令模板、常见坑）。

## [0.3.3] - 2026-11-06

> tag `v0.3.3`。其他项目：`cursor-std install <目标> --version 0.3.3`

### Changed
- `std-admin-ux.mdc`：「加载与空态」改为「数据展示区状态」——明确未加载 / 加载中 / 成功有数据 / 成功无数据四态；区分默认加载与不默认加载；失败与无权限不得冒充空数据。

## [0.3.2] - 2026-11-05

> tag `v0.3.2`。其他项目：`cursor-std install <目标> --version 0.3.2`

### Changed
- `catalogs/admin-ux-options.md`：文首标明表单写法/语义控件/数值单位已升基线；C7 收窄为「日期可选范围限制」；C4/C5 补充与基线关系说明。

## [0.3.1] - 2026-11-05

> tag `v0.3.1`。其他项目：`cursor-std install <目标> --version 0.3.1`

### Changed
- `std-admin-ux.mdc`：数值单位展示升为基线（必做，不可勾选取消）；编辑在控件旁、详情在 label、列表与详情一致、无量纲可免；控件库写法仍由项目 `local.mdc` 补充。
- `std-admin-ux.mdc`：新增「表单写法」——① 统一完整绑定禁止简写；② 结构具备校验/重置能力（查询可不挂 rules，禁止空规则凑结构）；③ 按字段语义选控件。
- `catalogs/admin-ux-options.md`：数值单位不再作为可选勾选（已升基线）。

## [0.3.0] - 2026-10-28

> tag `v0.3.0`。其他项目：`cursor-std install <目标> --version 0.3.0`

### Added
- `std-admin-ux.mdc`：管理后台交互基线——防重复提交与确认按钮 loading、危险操作二次确认、提交校验、弹窗重置/禁遮罩关闭、批量选中校验、写后分页策略、筛选 Enter/`trim`、loading/空态分型、操作列固定与长文本省略。
- `catalogs/admin-ux-options.md`：可选 Admin UX 目录（B 剩余 / C / D）；始终从中央源读取。
- `cursor-std configure-admin-ux`：`--seed` 写项目勾选清单；默认按勾选生成 `.cursor/rules/admin-ux.local.mdc`（`install`/`update`/`remove` 不删除）。

## [0.2.0-test.6] - 2026-10-14

> **测试版本**（`main` 已合并 `test1`，tag `v0.2.0-test.6`）。  
> 其他项目：`cursor-std install <目标> --version 0.2.0-test.6`

### Changed
- `std-comments.mdc`：新增「语言（注释 + 日志）」专节——给人读的中文、机器键可英文；覆盖 `console` / `logger` / `print` message；补红线与正反例。
- `std-general.mdc`：总则增加注释/日志 message 默认中文，交叉引用 `std-comments`。

## [0.2.0-test.5] - 2026-08-28

> **测试版本**（分支 `test1`，tag `v0.2.0-test.5`）。  
> 其他项目：`cursor-std install <目标> --version 0.2.0-test.5`

### Added
- `std-readability.mdc`：新增「先早退，再计算」——Guard 优先、声明靠近使用点，禁止早退前多余计算。

## [0.2.0-test.4] - 2026-08-27

> **测试版本**（分支 `test1`，tag `v0.2.0-test.4`）。  
> 其他项目：`cursor-std install <目标> --version 0.2.0-test.4`

### Added
- `std-typescript.mdc`：数据转换 export 命名收敛为 `map*` / `format*` / `parse*`（含子场景与排除项）。

### Changed
- `std-comments.mdc`：重构为表格化结构；数据转换注释要求（`例：入参 → 出参`）与命名规范分离，交叉引用 `std-typescript`。

## [0.2.0-test.3] - 2026-08-26

> **测试版本**（分支 `test1`，tag `v0.2.0-test.3`）。  
> 其他项目：`cursor-std install <目标> --version 0.2.0-test.3`

### Added
- Skill `add-e2e-test`：主路径定稿后按 stage 补页面 E2E / `data-testid`；含**小程序自动化占位**（不生成驱动）。
- `std-typescript.mdc`：单测与 E2E / testid / 小程序占位约定。
- REQ 模板「自动化」表；`使用指南` §5.2.1；smoke 校验 `add-e2e-test`。

### Changed
- `implement-req`：自动化两档（未定禁铺 / 定稿可补）；简报含 E2E、小程序、单测状态。
- `req-workflow` / `WORKFLOW.md`：步骤 ②′ 与口令「主路径已定，补 E2E」；区分 E2E vs 人工详测。
- `std-req-workflow` / `std-comments` / `sync-req-docs`：与上述对齐。

## [0.2.0-test.2] - 2026-08-24

> **测试版本**（分支 `test1`，tag `v0.2.0-test.2`）。  
> 其他项目：`cursor-std install <目标> --version 0.2.0-test.2`

### Changed
- 流程地图相关文案去业务化：去掉支付/弹层/登录等项目向举例，改为语言无关表述；示例改为通用「提交导出任务」流水线。

## [0.2.0-test.1] - 2026-08-24

> **测试版本**（分支 `test1`，tag `v0.2.0-test.1`）。首个公开发布的 git tag；正式版号可能仍调整。  
> 其他项目安装：`cursor-std install <目标> --version 0.2.0-test.1`（需本地 standards 源已 `git fetch --tags`）。

### Changed
- `std-readability.mdc`：新增「主流程可扫读」——唯一编排入口、流程地图（stage 1→N）、stage 命名约定；弹层/overlay 同样要薄入口；禁止为测试硬拆函数。
- `std-comments.mdc`：编排入口须写流程地图；主流程用 `// --- stageName ---` 分段（与地图/日志同名）；补支付示例。
- `implement-req`：实现主路径时补流程地图；结束简报强制含入口路径、stage 表、新增文件数、调用深度。
- `std-req-workflow.mdc`、`req-workflow` 口令模板 B：与上述简报字段对齐。

### Added（随本 tag 一并首次发布，此前未打 tag）
- **REQ 文档驱动工作流**（从业务项目工作流抽离的通用包）：
  - 规则 `std-req-workflow.mdc`（摘要，`alwaysApply`）。
  - Skills：`req-workflow`（总览 + `WORKFLOW.md` + backlog/changelog assets）、`req-register`、`implement-req`、`sync-req-docs`。
  - 新命令 `cursor-std configure-req`：由用户提供 `--doc-root` / `--repo label=path`，写入不受 clean sync 覆盖的 `.cursor/rules/req-workflow.local.mdc`；可选 `--seed-docs` 初始化台账 stub、`--force` 覆盖已有配置。
- 新增两条常驻规则（`alwaysApply: true`，语言无关）：
  - `std-readability.mdc`：可读性优先——避免过度封装、控制调用深度（≤3 层）、拆分门槛，以及「可读优先、性能其次」并保留性能例外条款。
  - `std-comments.mdc`：面向 AI 生成代码的注释规范——必须注释项、详细程度门槛、无废话红线与反例/正例；正文中文、术语英文。
- `cursor-std remove [目标]`：卸载受管子目录与 lock，保留 `local.mdc` 与 hooks（Q6）。
- CI：`.github/workflows/ci.yml`（ubuntu/macos 跑 smoke 测试）与 `release-check.yml`（发版时断言 `VERSION == tag`，Q8）。

### Changed
- `install --version`：pin 前自动 `fetch --tags`，并兼容带/不带 `v` 前缀的版本号（便于消费测试 tag，如 `0.2.0-test.1`）。
- 下发规则文件统一加 `std-` 前缀（`std-general.mdc` / `std-git-workflow.mdc` / `std-python.mdc` / `std-typescript.mdc`），避免与项目本地规则重名、`@` 引用歧义（Q7）。
- `commit-helper` skill 升级为**通用版**：不再绑定特定项目结构，type/scope/语言风格从当前仓库自适应推断（探测 commitlint / `.gitmessage` / `git log` 历史）。
  - 覆盖完整 Conventional Commits type 集合（含 `perf` / `build` / `ci` / `revert`）；澄清 `style` 仅指代码格式、UI 视觉改动归 `feat`/`fix`；补充 Breaking Change 与 `Closes #123` footer。
  - 默认**只读暂存区**、不自动 `git add`/`commit`；暂存区为空即停止并提示。
  - 增加遗漏/风险检查（构建产物、`.env`/密钥、调试代码），多主题时主动建议拆分为多条 commit。
  - 输出固定为两段：可直接复制的 message + 跨平台提交命令（bash HEREDOC / PowerShell / `-F` 文件）；subject 固定中文。
- `std-git-workflow.mdc`：补齐完整 type 列表、`style` 语义澄清、`build`/`ci` 归类、Breaking Change 与工单 footer，并指向 `commit-helper` skill。

## [0.1.0] - 2026-07-03

### Added
- `cursor-std` CLI（Bash，零运行时依赖）：`install` / `check` / `update` / `verify` / `init` / `version`。
- 分发机制：**copy + `.standards-lock.json` + clean sync + 完整性 manifest**。
  - clean sync：原子替换 `.cursor/rules/standards` 与 `.cursor/skills/standards`，传播上游删除，不触碰 `local.mdc` 等同级文件。
  - manifest：记录受管文件 sha256，`verify` 可检测手改 / 缺失 / 多余文件。
- 版本 pin：`install --version <tag>` / `--commit <sha>`（通过 `git archive`，不改动源工作树）。
- 全局安装：`install --global`（装到 `~/.cursor/`）。
- 首版规则：`general.mdc`、`git-workflow.mdc`（alwaysApply），`python.mdc`、`typescript.mdc`（glob 作用域）。
- 首版 skills：`commit-helper`、`pr-workflow`。
- sessionStart hook 模板 `check-standards.sh`：升级提醒三层降级（agent 注入 / stderr / marker 文件）+ 结果缓存。
- 引导脚本 `install.sh`（把 `cursor-std` 链接到 PATH）。
