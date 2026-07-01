# T003-direction-push · Report

## Result: done

## Evidence

### check_item 1: plan 模板含方向推演段
- Command: `grep '方向推演\|B\.3.*推到\|push.*direction' references/templates/plan.md`
- Result: **2 hits** (section header + instruction line) ✅

### check_item 2: plan-method 含推演说明
- Command: `grep '方向推演\|推演.*方向\|B\.3' references/plan-method.md`
- Result: **2 hits** (§3 新增段 + §4 输出契约) ✅

### check_item 3: askbq-framework 含调用说明
- Command: `grep '推演\|方向.*plan\|收口' references/askbq-framework.md`
- Result: **3+ hits** (B 的收口段 + multiple references) ✅

## Blind Spots

- 方向推演的深度完全依赖 agent 的判断——选哪个方向、推到什么程度。格式声明了"一条推到底"的纪律，但没有质量闸门。这是 askBQ 引擎自身的限制（plan 阶段本质是推演，不是验证），方向推演只把推演从"悬空的问题"前移了一步到"可被 review 验证的 claim"。

## Review Result

Verdict: PASS
Conclusion: askBQ 方向推演落地完成。三份文件（templates/plan.md / plan-method.md / askbq-framework.md）通过所有验证项。
