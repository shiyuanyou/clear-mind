# Task Packet: T001-path-fix

Task Packet Version: 0.2
Mode: recorded
Role: coder

## Goal

修复 clear-mind skill 的两个基础遗留问题：
1. `explore-method.md:104` 路径漂移：`.enloom/runs/` → `.enloom/<project>/runs/`
2. 同步 `README.md` 的 TODO 列表，反映 v0.3 实现后的真实状态

## Anti Goal

- 不修 enloom 自身文件
- 不新增任何功能
- 不改变 clear-mind 其他 reference 文件

## Inputs

- 已安装的 skill 文件：`/Users/bigo/.agents/skills/clear-mind/references/explore-method.md`
- 项目源 README：`/Users/bigo/Library/Mobile Documents/com~apple~CloudDocs/NewIdeas/clear-mind/README.md`
- v0.3 spec（了解哪些已实现）：`design/2026-07-01-clear-mind-v0.3-optimization-design.md`
- clear-mind explore.md（行级验证结果）：`.clear-mind/2026-07-01-clear-mind-self/explore.md`

## Existing State

- `explore-method.md:104`: `落在 .enloom/runs/（那是 enloom 的目录）`
- `explore-method.md:49`: `不在 .enloom/，那是 enloom 自己的 runs 目录`
- `explore-method.md:107`: `enloom 的 runs 留在 .enloom/`
- `README.md:19-24`: 列了 2 条 TODO，但未反映 v0.3 大部分改动已实现的状态

## Allowed Tools

Read, Edit, Grep, Glob

## Writable Files

- `/Users/bigo/.agents/skills/clear-mind/references/explore-method.md`（已安装 skill）
- `/Users/bigo/Library/Mobile Documents/com~apple~CloudDocs/NewIdeas/clear-mind/README.md`（项目源）

## Forbidden Files

- `project_state.md`（serial-integration，control 管）
- clear-mind 其他 reference 文件（非本 worker 范围）

## Output Files

- 将修改内容记录到 `runs/T001-path-fix/output.md`

## Acceptance Criteria

1. `explore-method.md` 中所有 `.enloom/runs/` 和不精确的 `.enloom/` 引用均修正为 `.enloom/<project>/runs/` 或对应精确路径
2. `README.md` 的 TODO 段更新为：标记 v0.3 已完成的改动、仅列出真正剩余的项目（路径漂移 + C2 微小澄清 + dogfood）
3. `README.md` 的 Status 段日期更新为 2026-07-01

## Required Verification

| check_item | command | pass_condition |
|-----------|---------|----------------|
| 路径漂移已修复 | `grep 'enloom/runs/' references/explore-method.md` | 零命中（旧路径不再出现） |
| 新路径正确 | `grep 'enloom/<project>/runs/' references/explore-method.md` | 至少 1 处 |
| README 已同步 | `grep 'v0.3' README.md` | 至少提到 v0.3 状态 |

## Evidence Required

- 修改前后对比（git diff 或 edit 记录）
- grep 搜索结果确认路径漂移已消除

## Review Budget

~2 min（两个文件，纯编辑）

## Done Signal

Return `done` with paths to modified files.
