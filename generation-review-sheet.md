---
id: "generation-review-sheet"
site: "ai"
cat: "H"
level: "core"
order: 201
tags: ["制作流程", "工作表"]
tags_en: ["production", "worksheet"]
alias: ["候选试听记录表：从多版里选定一版", "A Listening Log for Generation Candidates"]
title: "候选试听记录表：从多版里选定一版"
title_en: "A Listening Log for Generation Candidates"
summary: "用文件标识、具体时间点和修改动作记录候选，减少只凭第一印象选曲。"
summary_en: "Log candidate files, timestamps and actionable revisions rather than selecting by first impression."
instances: []
sources:
  - https://huggingface.co/docs/diffusers/en/using-diffusers/reusing_seeds
  - https://tech.ebu.ch/publications/r128
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页说明实际制作流程与文件核验方法，工作表示例为虚拟教学项目；须以工具说明和自己的输出文件核对，普通 MIDI 或合成试听不能证明生成服务的效果。"
---

::: zh
多版候选摆在一起时，最容易发生的是凭第一印象挑走最响、最完整的一条，几天后却说不清为什么选它。记录表的目的是让每个决定都能回溯到文件、时间点和下一步动作。本页给出一张可复制的记录表与一条明确的停止线；表中数字是虚拟教学案例，不是对任何模型的测试成绩。

## 先筛硬条件，再听偏好

先检查是否缺段、时长明显不符、出现不需要的人声或无法导出。硬条件不过的候选直接排除，不进入主观比较。对仍可使用的候选，在相近的主观试听响度下比较；较响的文件不应自动得高分。保留原文件，试听增益只用于比较，不要逐轨覆盖原始电平。

## 读者前提与学习目标

前提：你能保存每次生成的原文件与参数，并有一位合作者在不看标签的情况下复核你的判断。学完后你应能做到：先把硬条件写成可判定的清单；把每条意见对应到具体时间点与一个修改动作；用单变量复测区分改进与随机差异；在四项证据线齐全后才归档候选。

## 可复制记录表

| 候选 | 工具与版本、实际参数 | 发现的问题与时间段 | 决定与下一步 |
|---|---|---|---|
| A：本地文件路径 | 完整提示、生成日期；种子仅在支持时记录 | 例如 00:12–00:15 有口播遮蔽 | 保留结构，降低该段密度 |
| B：本地文件路径 | 同一需求的另一候选 | 例如结尾在 00:28 突然截断 | 尝试补尾或换候选 |
| C：本地文件路径 | 记录生成次数和实际费用 | 例如旋律好但无可用分轨 | 先核对能否满足交付 |

评价可分为四项证据线：文件与版本记录、时间点与问题、单变量复测结果、交付与权利条件。每个不满意都补一个时间点和一个动作；不高级无法直接成为返修任务。三行都是虚拟教学案例，不是对任何模型的测试成绩。

## 可执行步骤

1. 建表：为每条候选写下本地路径、工具版本、完整提示、生成日期和实际参数；种子只在工具确实支持时记录。
2. 筛硬条件：逐项核对缺段、时长、不需要的人声、导出能力；不合格的直接排除并写明原因。
3. 盲听初筛：在相近试听响度下比较，较响的文件不自动得高分，原文件不被增益覆盖。
4. 写拒绝理由：每条不满意对应一个时间段和一个可执行动作，不写笼统评价。
5. 单变量复测：每轮只改一个主要需求，保留上一版文件，记录改动前后差异。
6. 四项证据线核对：文件与版本、时间点与问题、复测结果、交付与权利条件都齐全才归档。
7. 复核与停止：隔一段时间或请另一位听者复核；达到硬条件且剩余问题可在预算内修复时进入编辑。

## 图示：候选评审流程

```image
{"src":"assets/images/generation-review-flow.svg","alt":"候选从候选池进入盲听初筛，再写明拒绝理由并做单变量复测，通过四项证据线后归档。","alt_en":"Candidates move from a pool to blind screening, written rejection reasons and single-variable retests, then pass a four-part evidence gate before archiving.","caption":"自绘示意图：评审记录要留下理由和版本，而不只留下最终文件。","caption_en":"Original diagram: keep reasons and versions in review records, not only the final file.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：三条候选的取舍

假设同一需求生成三条候选。A 在 00:12 至 00:15 被口播遮蔽，但结构完整，保留结构并把该段密度降低后复测。B 在 00:28 突然截断，先尝试补尾；若补尾仍不自然就换候选。C 旋律好但无可用分轨，先核对交付是否真的要求分轨，再决定能否保留。三条都先过硬条件，再谈偏好。

| 候选 | 硬条件 | 时间点与问题 | 单变量复测 | 结论 |
|---|---|---|---|---|
| A | 通过 | 00:12–00:15 口播遮蔽 | 只降该段密度 | 保留并复测 |
| B | 通过 | 00:28 突然截断 | 只改结尾长度 | 补尾或淘汰 |
| C | 分轨待核 | 无可用分轨 | 先确认交付要求 | 待定 |

核心结构失败且无法局部改动时，再换候选；轮数由项目预算和期限决定，不靠无限重抽。单次成功也可能来自随机差异，不能据此宣称某个提示词必然有效。

## 失败案例与排查

- 凭第一印象选最响的一条：在相近试听响度下重听，并检查是否被增益误导。
- 意见写成不高级：补一个时间段和一个可执行动作，否则不是返修任务。
- 每轮同时改多个变量：改为单变量复测，保留上一版用于对照。
- 原文件被覆盖：只读比较，试听增益不写回，保留完整版本链。
- 四条证据线缺一：补齐文件版本、时间点、复测结果或交付与权利条件后再归档。
- 无限重抽：按项目预算和期限设候选上限，到点就进入编辑或缩小范围。

## 练习与验收标准

取同一需求的三条候选，按上面七个步骤建表并完成一轮评审，交付一张记录表、一份单变量复测记录和一段停止结论。验收标准是：每条候选都有路径、版本、日期和参数；硬条件逐项可判定；每条不满意都带时间点与动作；每轮只改一个变量且保留旧版；四项证据线齐全后才归档；结论写明进入编辑、换候选或缩小范围；表内数字标明为虚拟教学案例。做到这些，评审留下的就不只是最终文件，还有理由和版本。
:::

::: en
With several candidates side by side, the easiest mistake is to pick the loudest or most complete one on first impression and then be unable to explain the choice days later. A review log makes every decision traceable to a file, a timestamp and a next action. This page provides a reusable log and an explicit stop line; the numbers in the table are fictional teaching cases, not test results for any model.

## Screen requirements before preferences

First reject missing sections, incompatible duration, unwanted vocals or unusable exports. Candidates that fail a hard requirement are excluded before subjective comparison. Compare the remaining files at similar perceived playback loudness. Louder should not automatically score better. Preserve the originals and use listening gain for comparison rather than overwriting source levels.

## Prerequisites and learning goals

You need to keep the original file and settings for every generation, plus a collaborator who can check your judgement without seeing labels. By the end you should be able to write hard requirements as decidable checks; attach every criticism to a timestamp and one actionable revision; distinguish improvement from random variation with single-variable retests; and archive a candidate only after four evidence lines are complete.

## Reusable candidate log

| Candidate | Tool, version and actual settings | Problem and time range | Decision and next action |
|---|---|---|---|
| A: local file | Prompt, date; seed only if supported | Narration is masked at 00:12–00:15 | Keep the structure, reduce density |
| B: local file | Another candidate for the same brief | Abrupt ending at 00:28 | Extend, edit the tail or replace |
| C: local file | Attempts and actual cost | Good melody, but missing required stems | Resolve the delivery constraint |

Assess four evidence lines: file and version records, timestamps and problems, single-variable retest results, and delivery and rights conditions. Pair each criticism with a timestamp and a feasible action. Not professional enough does not define an edit. The three rows are fictional teaching cases, not measurements of a model.

## Executable steps

1. Build the log: for each candidate record the local path, tool version, full prompt, generation date and actual settings; note a seed only if the tool supports one.
2. Screen requirements: check missing sections, duration, unwanted vocals and exportability; reject failures with a written reason.
3. Blind-screen: compare at similar playback loudness; louder does not automatically score better, and gain never touches the originals.
4. Write rejection reasons: attach each criticism to a time range and one executable action, with no vague judgements.
5. Retest one variable: change one main requirement per round, keep the previous file and record what changed.
6. Check four evidence lines: file and version, timestamp and problem, retest result, and delivery and rights conditions must all be present before archiving.
7. Review and stop: revisit after a break or involve another listener; move to editing when requirements are met and remaining repairs fit the budget.

## Diagram: candidate review flow

```image
{"src":"assets/images/generation-review-flow.svg","alt":"候选从候选池进入盲听初筛，再写明拒绝理由并做单变量复测，通过四项证据线后归档。","alt_en":"Candidates move from a pool to blind screening, written rejection reasons and single-variable retests, then pass a four-part evidence gate before archiving.","caption":"自绘示意图：评审记录要留下理由和版本，而不只留下最终文件。","caption_en":"Original diagram: keep reasons and versions in review records, not only the final file.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: choosing among three candidates

Suppose one brief produces three candidates. A has narration masking at 00:12 to 00:15 but a complete structure: keep the structure and reduce density in that section, then retest. B cuts off abruptly at 00:28: try extending the tail, and replace the candidate if the fix still sounds unnatural. C has a good melody but no usable stems: first check whether stems are actually required for delivery, then decide whether it can stay. All three clear hard requirements before preference is discussed.

| Candidate | Hard requirements | Timestamp and problem | Single-variable retest | Verdict |
|---|---|---|---|---|
| A | Pass | 00:12–00:15 narration masking | Reduce density only | Keep and retest |
| B | Pass | 00:28 abrupt cutoff | Change tail length only | Extend or reject |
| C | Stems unverified | No usable stems | Confirm delivery requirement first | Pending |

When essential structure fails and local revision is impossible, replace the candidate. Candidate limits come from the project budget and deadline, not endless resampling. A single success may still be random variation, so it is not proof that a phrase always works.

## Failure cases and troubleshooting

- Choosing the loudest take on first impression: relisten at similar loudness and check whether gain misled you.
- A criticism written as not professional enough: add a timestamp and an executable action, otherwise it is not a repair task.
- Changing several variables in one round: switch to single-variable retests and keep the previous version for comparison.
- Originals overwritten: compare read-only, never write listening gain back, and keep a complete version chain.
- One evidence line missing: add the file version, timestamp, retest result or delivery and rights condition before archiving.
- Endless resampling: set a candidate ceiling from budget and deadline, then move to editing or reduce scope.

## Exercise and acceptance criteria

Take three candidates for one brief, build the log through the seven steps and run one review round. Submit one log, one single-variable retest record and one stop decision. Pass when every candidate has a path, version, date and settings; hard requirements are decidable item by item; every criticism carries a timestamp and an action; each round changes one variable and keeps the old version; all four evidence lines are present before archiving; the decision states editing, replacement or reduced scope; and table numbers are labelled as fictional teaching values. Then the review keeps reasons and versions, not only the final file.
:::
