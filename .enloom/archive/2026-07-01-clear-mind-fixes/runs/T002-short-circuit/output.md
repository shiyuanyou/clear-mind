# T002-short-circuit · Output

## 修改内容

### trigger-contract.md（新增 "自适应短路" 节）

在 "与 First Move 的关系" 和 "与执行编排的边界" 之间，新增 **clear-mind 分支内的自适应短路** 节（~15 行）:

- `clear-mind` 进入后、跑阶段前，先做轻量信息充分度判断
- 信息充分 → condensed verdict（3-8 行，落 `verdict.md`），跳过全流程
- 信息部分/不足 → 正常进阶段流
- 判断标准：「全量输出的认知增量 > 输出自身的成本」

### SKILL.md（2 处编辑）

1. **First Move step 4**: 将原来的无条件"enter the stage flow"改为先做 information sufficiency 判断 → 充分时降级 condensed verdict → 否则正常进阶段流（3 行→5 行）
2. **Can chain or stop**: 新增 "Condensed verdict" 条（1 行）
3. **References**: 新增 `templates/verdict.md` 链接（1 行）

### templates/verdict.md（新建）

Condensed 裁决模板（~28 行，<1 KB），含：
- 裁决（三态）+ 核心理由（3-5 行）+ Handoff
- 明确标注 `reason: information-sufficient`
