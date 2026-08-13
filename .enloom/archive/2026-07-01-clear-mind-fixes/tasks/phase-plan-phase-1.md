# Phase Plan: phase-1-fixes-and-optimizations

## Phase Goal

修复 clear-mind skill 的两个遗留 TODO + 落地 v0.4 的 A（自适应短路）和 B（askBQ 方向推演）优化。共 3 个 worker，串行执行。

## Anti Goal

- 不实现方案 C（假设确认门）—— 推迟到狗粮后
- 不修改 enloom 相关文件（只修 clear-mind skill 文件）
- 不改变 clear-mind 的核心哲学（决策 #7 不动）

## Constraints

- 所有改动落在 `/Users/bigo/.agents/skills/clear-mind/` 下
- SKILL.md 保持在 500 行以内
- 每个 worker 产出的文件由下一个 worker 可见（串行）

## Strategy

serial — 三个 worker 按序执行。W1 修最基础的路径漂移 + README 同步，W2 加自适应短路，W3 加方向推演。

## Ownership Table

| Resource / path | Tier | Writer | Stage |
|-----------------|------|--------|-------|
| `explore-method.md` | serial-integration | W1 | Execute |
| `README.md`（项目源目录） | serial-integration | W1 | Execute |
| `trigger-contract.md` | serial-integration | W2 | Execute |
| `SKILL.md` | serial-integration | W2 | Execute |
| `templates/verdict.md`（新建） | serial-integration | W2 | Execute |
| `templates/plan.md` | serial-integration | W3 | Execute |
| `plan-method.md` | serial-integration | W3 | Execute |
| `askbq-framework.md` | serial-integration | W3 | Execute |
| `project_state.md` | serial-integration | control | Integrate |
| `task_board.md` | serial-integration | control | Integrate |

All files in serial-integration zone — serial is default, no parallel ownership needed.

## Reference Tolerance Decision Table

| Reference type | Tolerates dangling? | Handling | Forces serial? |
|----------------|---------------------|----------|----------------|
| clear-mind internal file references (e.g. `[../plan-method.md]`) | yes | managed by filename, not content | no |

**Decision**: markdown references tolerate dangling — serial already chosen for other reasons, so this doesn't change strategy.

## Tasks

- **T001-path-fix**: 修复 explore-method.md 路径漂移 + 同步 README TODO 状态
- **T002-short-circuit**: 实现自适应短路（方案 A）
- **T003-direction-push**: 实现 askBQ 方向推演（方案 B）

## Review Plan

每个 worker 完成后立即 review（Stage 4），确认文件已写入且内容正确，然后进入下一个 worker。

## Human Decisions Needed

（无——所有设计决策已在 clear-mind review-v2.md 中裁定）

## Gate Check

- Phase goal is clear: yes
- Acceptance criteria are clear: yes
- Parallel ownership is defined if needed: not-needed
- Promise Registry drafted if forward declarations exist: not-needed
- **Landing gate confirmed**: this phase-plan is written to `tasks/phase-plan-phase-1.md`: yes
