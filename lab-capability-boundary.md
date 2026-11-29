---
id: "lab-capability-boundary"
site: "ai"
cat: "A"
title: "能力边界判别实验"
title_en: "Capability Boundary Lab"
summary: "固定交付物，一次只改一条边界条件，用导出证据判断该不该走生成路线。"
summary_en: "Fix the brief, change one boundary condition at a time, and use export evidence to decide whether generation is the right route."
level: "core"
tags: ["能力边界", "单变量", "对照", "实测", "选型"]
tags_en: ["capability boundary", "one variable", "controlled test", "measurement", "selection"]
alias: ["能力边界实测", "边界判别实验", "capability boundary lab"]
order: 316
links: []
instances: []
sources:
  - https://github.com/facebookresearch/audiocraft
  - https://help.suno.com/en/
  - https://stability.ai/guides/stable-audio-3-prompt-guide
updated: "2026-11-29"
tool_verified: "2026-11-29"
example_mode: "references"
example_basis: "本页以固定交付物、一次只改一条边界条件的对照流程为证据，逐轮记录真实导出与条款核验；浏览器合成音与示意图只解释流程，不作为模型能力证据。"
---

::: zh
## 读者前提与学习目标

前提是你已能写清交付物、时长、格式和验收口径，能固定一个生成入口并保存每次输入与真实导出。目标是读完后针对同一份交付物逐条测试硬边界，每条只改一处条件，用当前文档与真实导出判断路线，而不是凭试听印象说某个模型不行。本页是实测条目，不是能力排行榜，也不替任何产品宣布它能做什么。

## 本页的证据边界

结论来自你自己的对照记录、真实导出与当前条款，不来自宣传页、示例截图或浏览器里实时合成的声音。浏览器合成只解释流程，不是模型输出，也不能证明某入口具备或不具备某项能力。文档写的功能要按当前版本核对，示例里的方括号变量标记不是跨模型通用语法。权利与商用范围按使用条款单独核验；易变事实按核验日 2026-11-29 记录，过期重新核对。

## 图示：五道闸的判别位置

```image
{"src":"assets/images/when-not-to-use-ai.svg","alt":"当精确事件控制、权利、隐私、实时稳定或真人表达优先时，应使用传统工具或人工流程。","alt_en":"Use conventional tools or human workflows when precise event control, rights, privacy, real-time stability or human expression takes priority.","caption":"自绘示意图：不用 AI 是选择更可控的生产方式。","caption_en":"Original diagram: choosing not to use AI can be the more controllable production decision.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 输入与变量

固定输入写清七件事：生成入口与账号档位、模型或检查点标识、使用地区、交付物全文、非提示参数、随机种子、导出格式。变量是五道硬边界中的一条：精确事件控制、权利、隐私、实时稳定、真人表达；每轮只把其中一条从否改为是或未知，其余四条保持不变。基线 A0 记为五条都否；B1 只改第一条；B2 从 A0 另起，只改第二条，不允许在 B1 上叠加第二条后当成新变量。

## 记录字段

每轮至少记十项：轮次编号、入口与模型标识、账号档位与地区、交付物版本、改动的边界项、证据来源（文档、实测或教学假设）、真实导出文件校验值、路线是否改变、权利与条款备注、核验日。边界项只写是、否或未知，不写“应该可以”。证据来源为教学假设时不得升级为能力结论，权利项未知即暂停，不进入交付。

## 可执行步骤

第一步，写死本次要回答的问题，例如“要求第 24 秒落点逐次一致时，路线是否必须改变”。第二步，建立 A0，按固定条件导出两到三次，确认波动范围。第三步，只改一条边界得到 B1，其余输入逐字不变。第四步，按同样条件导出 B1 两到三次，先核对交付物是否满足该边界，再看是否需要换路线。第五步，从 A0 另起 B2 测第二条边界，不叠加。第六步，把每轮结论写成有效、无效或不确定。第七步，归档交付物版本、记录表与全部导出文件。

## 具体案例：第 24 秒的品牌落点

虚构项目要一条三十秒器乐，品牌落点固定在第 24 秒，另交十五秒剪版。A0 五条边界都否，生成路线给出三种情绪方向，适合提案阶段听气氛。B1 只把精确事件控制改为是：真实导出无法保证落点逐次一致，于是在 DAW 里由人锁定落点并写出剪版切点，路线改为混合。B2 从 A0 另起，只把权利改为未知：输入来自客户未提供书面授权的素材，路线暂停并先补授权。结论限定在本入口、本次设置与核验日，不写“生成模型做不到精确落点”。

## 失败案例与排查

第一种，把宣传页写的支持当成可用能力，实际账号导不出；排查是用同一账号做小样本导出并记录版本与核验日。第二种，把浏览器合成音当成模型能否精确落点的证据；排查是只用真实导出做记录，合成音只解释流程。第三种，一轮里同时改精确控制与权利两条边界，结果无法归因；排查是回到 A0 只改一条。第四种，把未知当成通过，直接进入批量；排查是未知一律暂停，先补证据。第五种，沿用过期的功能清单或价格；排查是按核验日重查并把旧结论作废。

## 通过线与验收

判定规则在实验前写死：每条边界都有写明的证据来源；任一边界为否或未知时路线确实改变；结论能被第二人凭记录表重跑；权利字段无空缺；没有用浏览器合成音充当能力证据。五项同时满足才记有效。验收时核对入口、版本、账号档位、地区、种子、交付物版本是否逐字一致，导出校验值是否对应记录表。路线分叉见[选型方法](../choosing-a-tool/)，权利项见[AI 输出与版权](../copyright-of-ai-output/)。

## 练习与交付

选一个真实任务，写出交付物与五条边界的 A0、B1、B2 三轮，每轮重复三次，填完整记录表。交付问题说明、边界版本清单、记录表、全部导出与一页结论。通过标准是他人能凭记录表重跑并得到同样路线，未知项未被当成通过，结论限定在本入口与核验日。若要研究随机性本身，可接着做[种子复现实测](../lab-seed-repeatability/)。
:::

::: en
## Prerequisites and learning goals

The prerequisite is that you can already state the deliverable, duration, format and acceptance criteria, fix one generation entry point and save every input and real export. By the end you should be able to test the hard boundaries one at a time against the same brief, change only one condition per round, and judge the route from current documentation and real exports instead of an impression from listening. This is a measurement entry, not a capability ranking, and it does not declare what any product can do.

## Evidence boundary of this page

Every conclusion comes from your own comparison records, real exports and current terms, not from a marketing page, an example screenshot or browser-synthesised sound. Sound synthesised in the browser illustrates the procedure only; it is not model output and cannot prove an entry point has or lacks a capability. Documented features must be checked against their current version, and brackets in examples are variable markers rather than universal model syntax. Output rights and commercial scope are checked separately under the terms of use; volatile facts are recorded against verification date 2026-11-29 and rechecked when it passes.

## Diagram: where the five gates apply

```image
{"src":"assets/images/when-not-to-use-ai.svg","alt":"当精确事件控制、权利、隐私、实时稳定或真人表达优先时，应使用传统工具或人工流程。","alt_en":"Use conventional tools or human workflows when precise event control, rights, privacy, real-time stability or human expression takes priority.","caption":"自绘示意图：不用 AI 是选择更可控的生产方式。","caption_en":"Original diagram: choosing not to use AI can be the more controllable production decision.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Input and variable

The fixed input records seven things: entry point and account tier, model or checkpoint identifier, territory, full brief, non-prompt settings, random seed and export format. The variable is one of five hard boundaries: precise event control, rights, privacy, real-time stability or human expression; each round flips only one of them from no to yes or unknown while the other four stay unchanged. Label the baseline A0 with all five set to no, B1 with only the first changed, and B2 started again from A0 with only the second changed; never stack a second boundary on B1 and call it a new variable.

## Fields to record

Each round records at least ten items: run number, entry point and model identifier, account tier and territory, brief version, changed boundary, evidence source (documentation, measurement or teaching assumption), real export checksum, whether the route changed, rights and terms notes, and verification date. A boundary is written as yes, no or unknown, never as “should be fine”. A teaching assumption is never promoted into a capability conclusion, and an unknown rights item pauses the work before delivery.

## Executable steps

Step one, fix the question this test answers, such as “does requiring the hit at second 24 to land identically force a route change”. Step two, build A0 and export two or three times under fixed conditions to learn the fluctuation range. Step three, change one boundary to produce B1 with every other input identical. Step four, export B1 two or three times under the same conditions, check whether the brief satisfies that boundary first, then decide whether the route changes. Step five, start B2 from A0 for the second boundary rather than stacking. Step six, label each round effective, ineffective or uncertain. Step seven, archive the brief versions, record table and all exports.

## Concrete case: a brand hit at second 24

A fictional project wants a thirty-second instrumental with the brand hit fixed at second 24 plus a fifteen-second cutdown. A0 has all five boundaries set to no, and the generation route offers three moods suitable for pitching atmosphere. B1 changes only precise event control to yes: real exports cannot land the hit identically each time, so a person locks the hit in a DAW and writes the cutdown point, switching the route to hybrid. B2 starts again from A0 and changes only rights to unknown: the input comes from client material without written permission, so the route pauses and permission is obtained first. The conclusion is limited to this entry point, these settings and the verification date, not “generative models cannot place an exact hit”.

## Failure cases and troubleshooting

First, treating a feature on a marketing page as an available capability when the actual account cannot export it; fix it by running one small export on the same account and recording version and verification date. Second, treating browser-synthesised sound as evidence of whether the model can place an exact hit; fix it by recording only real exports and using synthesis to explain the procedure. Third, changing precise control and rights in the same round so the result cannot be attributed; fix it by returning to A0 and changing one boundary. Fourth, treating unknown as pass and entering batch work; fix it by pausing on every unknown until evidence exists. Fifth, reusing an expired feature list or price; fix it by rechecking against the verification date and voiding the old conclusion.

## Pass line and acceptance

Write the decision rule before the experiment: every boundary has a stated evidence source; a no or unknown boundary actually changes the route; a second person can reproduce the conclusion from the record table; the rights field has no blanks; and no browser-synthesised sound was used as capability evidence. Only when all five hold is a round marked effective. At acceptance, check that entry point, version, account tier, territory, seed and brief version match character by character and that export checksums map to the record table. See the [selection method](../choosing-a-tool/) for route forks and [copyright of AI output](../copyright-of-ai-output/) for rights items.

## Exercise and deliverable

Pick a real task and write A0, B1 and B2 rounds for the brief and all five boundaries, repeating each three times with a complete record table. Deliver the question, boundary version list, record table, all exports and a one-page conclusion. Pass when another person can rerun from the record table and obtain the same route, unknown items were not treated as pass, and the conclusion is limited to this entry point and the verification date. To study randomness itself as the variable, continue with the [seed reproducibility test](../lab-seed-repeatability/).
:::
