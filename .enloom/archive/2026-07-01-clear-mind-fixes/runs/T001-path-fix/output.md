# T001-path-fix · Output

## 修改内容

### explore-method.md（3 处修正）

1. **Line 49**: `不在 .enloom/，那是 enloom 自己的 runs 目录` → `不在 .enloom/，那是 enloom 自己的项目目录，enloom v0.4+ 实际 runs 在 .enloom/<project>/runs/`
2. **Line 104**: `.enloom/runs/（那是 enloom 的目录）` → `.enloom/<project>/runs/（那是 enloom 的项目 runs 目录）`
3. **Line 107**: `enloom 的 runs 留在 .enloom/` → `enloom 的 runs 留在 .enloom/<project>/runs/`

### README.md（1 处重大重写）

- **"下一步待办"段** → 重写为 "v0.3 优化" + "v0.3→v0.4 进行中" + "真正剩余待办" 三段式
- v0.3 6 项已完成改动标记为 ✅
- 路径漂移 TODO 移除（已修复）
- 新增方案 A+B 进行中说明
- 新增方案 C 推迟说明
- dogfood 标记为 ⏸️ 推迟（对齐 v0.3 spec C7）

- **Status 段** → 更新为 v0.3 优化阶段完成，补充 changelog 链接和下一步路线
