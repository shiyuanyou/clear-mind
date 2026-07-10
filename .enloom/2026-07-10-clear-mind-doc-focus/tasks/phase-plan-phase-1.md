# Phase Plan: phase-1-doc-focus

## Phase Goal

只规划本阶段，不执行正文改写/移动：为 Clear-Mind 文档系统建立一条可执行的清理与聚焦路线，目标是在下一阶段把“当前规则主干”与“历史/过程材料”彻底分层，并优化 `clear-mind-skill` 文本结构，防止冲突、冗余和历史漂移。

本阶段的执行计划覆盖：
1. 文档系统审计：识别主干、历史、过程产物、安装副本与外部链接。
2. 历史归档策略：将历史相关材料从主阅读路径移出，保留可追溯索引。
3. Skill 文本结构优化：重排 `SKILL.md` 与 references，减少重复叙事，明确 SSOT。
4. 验证闸门：用 grep/link/file-list 等可复查证据确认旧规则和漂移不再污染主干。

## Anti Goal

- 本阶段不执行归档移动、不改 `clear-mind-skill/` 正文、不同步 installed skill。
- 不重新设计 Clear-Mind 方法论本身；只清理文档系统和文本结构。
- 不引入跨项目框架或根目录级工具层。
- 不删除历史材料；历史必须可追溯，只是移出当前主干。
- 不把 Enloom 的 Registry/Evidence/Ownership 机制移植进 Clear-Mind 主干；只用于本次工作编排。

## Constraints

- 遵守 `AGENTS.md`：clear-mind 是独立项目；只在本项目目录内处理。
- Clear-Mind 的可运行 skill 包源目录是 `clear-mind-skill/`；installed copy `/Users/bigo/.agents/skills/clear-mind/` 只作为漂移检查对象，**本轮暂不做同步/写入**。
- 主干文档应服务“新 agent 怎么正确运行当前 clear-mind”，历史设计叙事应进入 `archive/history/`，不作为默认读取路径。
- 历史材料不能丢：`design/`、`.clear-mind/`、旧 `.enloom/` 产物需有索引或归档说明。
- 旧版本措辞只能在明确标为 archive/history 的位置出现；主干中不得把 v0.1-v0.4 旧规则当当前规则。
- Stage 2 出口只写本 plan；用户明确要求“先只规划”。

## Runtime / Compatibility Record

- independent sub-agent availability: **yes**
- Evidence: `subagent {action:"list"}` returned executable agents: `context-builder`, `delegate`, `oracle`, `planner`, `researcher`, `reviewer`, `scout`, `worker`.
- concurrent dispatch capability: unknown (soft; not required)
- actual concurrency: not applicable yet (no dispatch in Plan)
- model/session diversity: unknown (soft)

## Strategy

**hybrid, execution deferred**:

- Planning is serial and control-owned.
- If user approves Execute, use serial-first tasks with optional parallel read-only audit/review.
- Shared mutable files (`README.md`, `clear-mind-skill/SKILL.md`, references, `archive/history/` index) must be edited by one writer/integrator only; installed copy is read-only this round.
- Read-only scouting/review can run in parallel because outputs are independent reports.

Suggested execution sequence after approval:

1. T001 · inventory/audit current doc graph（read-only）
2. T002 · propose target information architecture（read-only proposal）
3. T003 · implement archive split + README focus + skill text restructuring（single writer）
4. T004 · verify drift/link/old-rule gates（read-only reviewer）
5. T005 · integrate state; record installed skill sync as deferred（control serial）

## Ownership Table

Required because execution may use parallel read-only audit plus a single writer. No parallel writing.

| Resource / path | Tier | Writer | Stage |
|-----------------|------|--------|-------|
| `.enloom/2026-07-10-clear-mind-doc-focus/runs/T001-*/` | parallel-write zone | T001 worker only | Execute |
| `.enloom/2026-07-10-clear-mind-doc-focus/runs/T002-*/` | parallel-write zone | T002 worker only | Execute |
| `.enloom/2026-07-10-clear-mind-doc-focus/runs/T004-*/` | parallel-write zone | T004 reviewer only | Verify |
| `README.md` | serial-integration zone | single writer / control-approved integrator | Execute/Integrate |
| `clear-mind-skill/SKILL.md` | serial-integration zone | single writer / control-approved integrator | Execute/Integrate |
| `clear-mind-skill/references/**` | serial-integration zone | single writer / control-approved integrator | Execute/Integrate |
| `design/**`, `.clear-mind/**`, old `.enloom/**` | serial-integration zone for moves; read-only for auditors | single writer for any move/index; auditors no write | Execute |
| `.enloom/task_board.md`, current `project_state.md`, `tasks/**`, `archive/**` | serial-integration zone | control agent only | all Enloom stages |
| `/Users/bigo/.agents/skills/clear-mind/**` | read-only comparison only; write forbidden this round | no writer | Audit/Review |
| All project docs during T001/T002/T004 | read-only zone | no one | Audit/Review |

Forbidden for any worker except the single writer/control: edit shared docs, move files, update Enloom state. Installed skill writes are forbidden for everyone this round.

## Reference Tolerance Decision Table

| Reference type in this project | Tolerates dangling? | Handling | Forces serial? |
|--------------------------------|---------------------|----------|----------------|
| Markdown links in README / references | no for main branch quality | verify with path existence/grep; fix or archive source | yes for final integration |
| Relative links from `clear-mind-skill/SKILL.md` to `references/**` | no | must remain valid because agent reads them on demand | yes |
| Historical links inside archived docs | yes with explicit archive caveat | may point to historical paths if index explains snapshot status | no, but log exceptions |
| Installed skill copy references | n/a this round | optional read-only compare; sync deferred | no write allowed |
| `.enloom` state references | no for active project | control maintains exact paths | yes |

**Decision**: main deliverable reference layer does **not** tolerate dangling references. Final doc integration must be serial and followed by link/path verification.

## Promise Registry Draft

No cross-worker forward declarations are planned. If execution creates a new archive index that other edits reference before it exists, force serial order: create index first, then update references.

| declarer | identifier | consumers | verify_at | status |
|----------|-----------|-----------|-----------|--------|
| n/a | n/a | n/a | Verify | n/a |

## Tasks

### T001 · Document-system inventory and drift audit（read-only, recorded）

Goal: produce a concise map of current files and drift signals.

Inputs:
- `README.md`
- `clear-mind-skill/SKILL.md`
- `clear-mind-skill/references/**`
- `design/**`
- `.clear-mind/**`
- `.enloom/**`
- `/Users/bigo/.agents/skills/clear-mind/**` for optional source-vs-installed comparison only; no write/sync

Output:
- `runs/T001-doc-audit/output.md`: table classifying each file/dir as `current-mainline | reference-current | historical-design | process-artifact | enloom-state | installed-copy | archive-candidate`.
- Include grep evidence for old/current rule conflicts, especially `A/B/E`, `review 独立`, `C/D/F`, version status blocks, TODO/剩余待办, installed-source diff.

Acceptance:
- Finds all files under `clear-mind-skill/` and top-level project docs.
- Names concrete conflict/drift candidates with file paths and line/evidence snippets.

### T002 · Target information architecture proposal（read-only, recorded）

Goal: propose the focused documentation structure.

Expected proposal:
- Define canonical current-read path for an agent: likely `clear-mind-skill/SKILL.md` → selected references only.
- Define human overview path: `README.md` slim status + links.
- Define archive/history location as `archive/history/` plus index.
- Define what to do with `.clear-mind/` dogfood/process artifacts and old `.enloom/` closed project.
- Define `clear-mind-skill` text hierarchy: trigger → first move → stages → current invariants → file protocol → references; move migration narrative out.

Acceptance:
- Proposal distinguishes “current SSOT” from “historical provenance”.
- Does not delete history.
- Includes minimal final file tree.

### T003 · Single-writer implementation（audited; only after user approves Execute）

Goal: implement the chosen structure.

Likely edits/moves:
- Rewrite/focus `README.md`: current status, how it works, project layout, history pointer; remove long v0.5 implementation diary from main path.
- Restructure `clear-mind-skill/SKILL.md` for current operation, reducing version narrative and duplicated explanation.
- Fix current-rule drift in references (known candidate: `references/whole-picture-first.md` A/B/E old wording).
- Add `archive/history/` index and move or clearly mark historical specs/process artifacts if approved.
- Add an `archive/history/README.md` that explains provenance and snapshot caveats.

Forbidden:
- Do not edit installed skill this round; sync is explicitly deferred.
- Do not remove history without an index.
- Do not edit Enloom state except control-owned updates.

Acceptance:
- Mainline docs contain current rules only: A-F in plan, review as second-pass stress test, explore optional, condensed verdict current behavior.
- Historical rules only appear in archived/history contexts with explicit caveat.
- Relative links still work.

### T004 · Verification / regression audit（read-only reviewer）

Goal: prove the cleanup did not create broken links or rule drift.

Required checks:
- `find` file tree before/after summary.
- grep gates:
  - Old-rule phrases (`plan 只用 A/B/E`, `review 独立编写`, unqualified `A/B/E`) must be zero in current-mainline files.
  - Version diary/status/TODO language must be absent from current-mainline except a short history pointer.
  - Current-rule phrases (`A-F`, `二次验证/应力测试`, `explore optional`, `condensed verdict`) present where expected.
- Markdown relative link existence check for `README.md` and `clear-mind-skill/**.md`.
- Source-vs-installed comparison is optional/read-only context only; no sync gate this round.

Acceptance:
- PASS requires commands/evidence, not assertion.
- Any remaining historical phrase must be listed as `Known Exception` with archive path rationale.

### T005 · Integrate and close（control serial）

Goal: compress accepted results into `.enloom/2026-07-10-clear-mind-doc-focus/project_state.md`, update Registry, archive phase entry, and report remaining risks.

Acceptance:
- No archive before project_state/Registry update.
- `archive/phase-1-entry.md` exists after Close.

## Review Plan

- Every dispatched task must land `output.md` + `report.md`.
- T001/T002 can be accepted on evidence if reports are concise and include file paths.
- T003 requires stricter audit because it modifies shared docs.
- T004 must be a separate read-only verification pass.
- Stage 4 verdict must apply Enloom Evidence Contract: no PASS without commands/evidence; missing grep/link checks = FAIL/needs rework.

## Human Decisions Needed

- **Execute approval**: 已批准先跑 T001 recon/audit；不代表批准 T003 实际清理与改写。
- **Archive shape**: 已决，使用 `archive/history/`。
- **Installed skill sync**: 已决，本轮暂不做；installed copy 只读/可比较，不写。
- **Recon decision**: 已决，可以跑 recon。
  - [x] yes — 派 T001 作为 recon/audit task，先不写
  - [x] recommended — 文档系统边界含 installed copy + process artifacts + historical specs，规模/边界不完全明
  - [ ] no — 直接进入 T003 单写者实现

## Gate Check

- Phase goal is clear: yes
- Acceptance criteria are clear: yes
- Parallel ownership is defined if needed: yes
- Promise Registry drafted if forward declarations exist: not-needed
- recon considered: yes, recommended
- Landing gate confirmed: this phase-plan is written to `tasks/phase-plan-phase-1.md`: yes
