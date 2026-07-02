# Worked Example: clear-mind-self dogfood

> **版本标注**：本 example 记录的是 **v0.4 dogfood** 过程（2026-07-01）。它展示的 plan/review 流程基于 v0.4 形态——plan 用 A/B/E、review 独立裁决。v0.5 已将 C/D/F 移回 plan（A-F 单文件输出）、review 改为二次验证/应力测试。本 example 作为**历史快照**保留，展示 false-problem trap 等方法论洞察仍有效；但若参考其 plan/review 具体结构，请以 v0.5 的 templates 和 method 文档为准。

This is a reference, not the main trunk. The generic structures (explore/plan/review stages, askBQ engine, three-state verdict, Landing Discipline) live in the main references and templates. This file shows how those structures filled in when Clear-Mind was applied to itself — a single dogfood run that went through two rounds and directly produced v0.4's most important improvements.

The task: a user sees a project README with two TODO items and asks "are there good solutions? Should we fundamentally redesign?" A direct answer would have been "fix the path drift, run dogfood" — a 10-minute patch. Clear-Mind's first round revealed the real question was entirely different.

---

## Round 1: The false-problem trap

### What the user said (explore.md input)

> 用clear-mind这个skill去看一下当前项目的todo，分析一下修复方案和计划，调查一下可行的或者更好的改动方案，可以完全跳出修复本身，可能根本的去设计会不会更好

### explore revealed: the TODO list was stale

The explore stage did a line-level audit of the installed skill files against the v0.3 design spec. Key finding: **six of the eight items the v0.3 spec promised were already implemented** — Landing Discipline gates, honest-limitations.md, Uncertain Items Summary, Reading Budget, mode simplification, Glossary sync. The README simply hadn't been updated.

```
实际状态: v0.3 的 8+2 条局限中，6 项已落地，1 项微小未验证，1 项有意推迟
README 画面: 只有 2 条 TODO，好像项目还在早期
落差: 用户看到的 TODO ≠ 实际的设计状态
```

This is the **false-problem trap**: the user anchored on the TODO list as the signal of "how much work remains," unaware that the real state had already moved far past it. A naive response would have been a TODO-resolution plan. Clear-Mind caught the gap because explore mandates source material over user impression.

### plan identified the real primary contradiction

```
PRIMARY CONSTRAINT: 用户无法判断"继续走 v0.3 增量路径"与"推倒重新设计"哪个是正确的下一步

MINIMAL MVP: 对 clear-mind 当前路径做一次独立裁决，回答三个问题——
  a) v0.3 路径的架构假设是否成立？
  b) 剩余未修正项是"收尾"还是"裂缝"？
  c) 是否需要推倒重来？
```

The askBQ engine's A.2 (deep need extraction) surfaced the tension between "user asked about TODOs" and "user actually wants a path verdict." B.3 (reframing) asked the sharpest question: "what if clear-mind itself is over-engineered?"

### review verdict: CONDITIONAL — the path is correct, but unverified

The first review landed on CONDITIONAL with one hard condition: **run dogfood to verify that Landing Discipline gates actually work in practice**. The soft condition: fix the path drift (one-line edit).

This verdict itself became the dogfood — by running Clear-Mind, the verdict was tested for correctness. And it failed in an interesting way.

---

## What the dogfood exposed (between Round 1 and Round 2)

The first round was *technically* correct but *experientially* flawed. Two problems surfaced:

1. **废话文学 (verbosity tax)**: Clear-Mind ran explore→plan→review at full length even when the answer ("fix the one-line bug, path is fine") was already clear after reading three files. The full pipeline output cost exceeded its cognitive increment.

2. **askBQ 方向未推进 (orphan directions)**: B.3 asked "what if clear-mind was never meant to be this heavy?" — a genuinely sharp question. But plan.md produced it and moved on. No mechanism pushed from "here's a good question" to "here's the claim that question would produce."

### User's second prompt (after Round 1)

> 可以如何优化呢？有没有成熟的方案，比如superpower类的skill是如何设计的，可以用clear-mind重新调研一下

This is Clear-Mind's **self-repair loop**: the dogfood exposed a flaw, the user recognized it, and a second round was triggered.

---

## Round 2: From diagnosis to design

### plan-v2: four proposals, ranked by compatibility

The second plan applied research from five external sources (Superpowers brainstorming, Superpowers #1642, Clarify skill, Anthropic best practices, aolun's methodology) and generated four options:

| 方案 | What | Compatibility | Fixes which pain |
|------|------|--------------|-----------------|
| A · 自适应短路 | If info is sufficient → condensed verdict (skip full pipeline) | ✅ Compatible | 废话文学 |
| B · 方向推演 | Force one B.3 direction to be pushed into a falsifiable claim | ✅ Compatible | Orphan directions |
| C · 假设确认门 | Upgrade Summary Confirmation Gate to hypothesis options | ⚠️ Boundary risk | Passive confirmation |
| D · 逐段验证 | Superpowers-style chunked confirmation | ❌ Breaks decision #7 | Incremental alignment |

The key judgment: A and B are **zero-risk additions to existing structure** (all changes inside trigger-contract + plan.md template). C risks blurring decision #7 (one-shot output). D directly violates it.

### review-v2: CONDITIONAL for A+B

The second review's verdict:

```
☑ CONDITIONAL — 方案 A + B 本质正确且低成本

硬条件 H1: SKILL.md 仍在 500 行以内（验证通过: 151 行）
软条件 S1: 方案 C 等待狗粮验证
```

The Handoff section produced a concrete 6-file edit list + 1 new template. Enloom executed it: 3 workers, 3/3 PASS.

---

## Three lessons from this dogfood

### Lesson 1: The false-problem trap is the single highest-leverage thing Clear-Mind catches

The entire first round's value was in one discovery: the user's stated problem ≠ the actual problem. Without explore's mandatory source-material audit, plan would have taken the TODO list at face value and produced a TODO-resolution plan — answering the wrong question correctly.

This generalizes: **the highest-value question Clear-Mind asks is "is the problem you described actually the problem?"** Everything downstream (askBQ, feasibility, analogy) is subordinate to that.

### Lesson 2: Self-application catches what external review misses

v0.3's design spec went through a rigorous external review (dev-wiki 160-page cross-assessment +评审裁决). It caught structural defects (missing Landing Discipline, honest blind spots). It did not catch 废话文学 or orphan directions — because those aren't structural defects; they're experiential ones that only appear when the skill runs on a real case.

The generalization: **a methodology's worst blind spots are the ones that are invisible in static analysis and only surface in dynamic execution.** Dogfood isn't a nice-to-have verification step — it's the only way to discover experiential flaws.

### Lesson 3: The right fix for over-production is self-awareness, not self-restriction

方案 A (adaptive short-circuit) is interesting because it's not a restriction — it's an added capability. It says: "when the answer is already clear, don't run yourself." This is the opposite of adding a complexity cap or a word limit. It makes the skill *more* intelligent about when to activate, not less capable when it does.

The trigger-contract already had three states (`direct` / `light` / `clear-mind`). 方案 A adds a fourth inside `clear-mind`: `condensed verdict`. The judgment is: **全量输出的认知增量 > 输出自身的成本**. If false → skip.

This relates to the askBQ B.3 question from Round 1 ("what if clear-mind was never meant to be this heavy?") — the answer turned out to be not "make it lighter" but "make it smarter about when to be heavy."

---

## How the generic structures filled in

### explore.md: line-level audit as the scout

The explore stage did what plan cannot do — it read source files and compared them against claims. Specific technique:
- Read v0.3 spec's priority table → got the list of what was *promised*
- Read each installed skill file → got the list of what was *implemented*
- Diff the two → found the gap (README was the gap, not the skill files)

This is the **source-priority discipline** in action: local primary sources > user's verbal description. The user said "there are TODOs." The files said "those TODOs are mostly done." The files won.

### askBQ B.3: the question that mattered most

B.3 asked: "what if clear-mind was never meant to be a three-stage document-generation skill?" This was the single most important question of the entire dogfood because it forced the review to justify *why* the current complexity exists — not just whether the current path is correct.

The review's answer: the complexity serves a real function (Landing Discipline prevents disk-less phantom runs; explore prevents judgment from training impressions; three-state verdict prevents pure negation). The fix wasn't to remove complexity but to add a bypass for when it's unnecessary (方案 A).

### Three-state verdict: CONDITIONAL as the load-bearing middle

Both rounds landed on CONDITIONAL, not WORTH-IT. This is significant: the verdict system's middle state is not a compromise — it's the correct answer when the path is right but unverified. A WORTH-IT would have been premature (no dogfood evidence). A KILL-OR-REFRAME would have been panic (the path wasn't broken, just unverified).

The CONDITIONAL format forced the review to name *exactly what must be true* for the path to be confirmed. Round 1's condition was "dogfood verifies Landing Discipline gates work." Round 2's condition was "A+B remain under 500 lines and don't conflict with light branch."

### Two-round iteration: the self-repair loop

The dogfood was not one run — it was two. The first round surfaced problems; the second round designed solutions. This is Clear-Mind's version of aolun's 实践→认识→再实践 cycle, compressed into a single session. The "再实践" would be the next time someone runs Clear-Mind with 方案 A+B active — to see if the condensed verdict actually triggers when appropriate.

---

## What this example is not

- It is not an example of a "perfect" run. The first round had 废话文学 — that was the bug that became 方案 A.
- It is not a demonstration of every feature. The explore gather phase didn't need Web sources (all material was local). The review didn't need the full feasibility/analogy/expansion frameworks (the answer was straightforward enough).
- It is not a template. The specific commands and findings are clear-mind-domain specific. A code-review task would produce different evidence, different contradictions, different verdicts.

It is a demonstration that Clear-Mind's real value is not in producing documents — it's in **catching the gap between what the user says and what the files say**, and in **surfacing experiential flaws that static analysis misses**.
