---
id: "learn/evaluation"
site: "ai"
cat: "H"
title: "评测与验收路径"
title_en: "Evaluation and Acceptance Path"
summary: "用硬门、盲听和四维量表做验收，任何一项低分都不能被平均分抵消。"
summary_en: "Use hard gates, blind listening and a four-dimension rubric so no low score is hidden by an average."
level: "core"
tags: ["学习路径", "评测", "验收", "盲听", "量表"]
tags_en: ["learning path", "evaluation", "acceptance", "blind listening", "rubric"]
alias: ["评测路径", "验收学习路径", "evaluation path"]
order: 306
links: []
instances: []
sources:
  - https://www.itu.int/rec/R-REC-BS.1116-3-201502-I/en
  - https://tech.ebu.ch/publications/r128
  - https://www.copyright.gov/ai/
  - https://elevenlabs.io/use-policy
example_mode: "references"
example_basis: "本页用可核查的评分表、盲听记录与量化检查作证据，不以曲目试听代替验收结论；页内示例均为流程演示，不冒充模型输出。"
updated: "2026-11-29"
---

::: zh
很多人把评测做成听感打分：几个候选播一遍，取平均分最高的交差。问题在于一票否决项不会被平均分救回来，权利不清的文件即使音质第一也不能出。这条路径把硬门、盲听、四维量表和客观检查排成顺序，让每次验收都有可复核的记录。

```image
{"src":"assets/images/evaluation-rubric-heatmap.svg","alt":"可用性、可改性、一致性和权利四个维度分别按一分、三分、五分评估；任何一项为一分时暂停交付，并进行双人盲听。","alt_en":"Four dimensions—usability, editability, consistency and rights—are scored from one to five; any one-point score blocks delivery and triggers independent blind review.","caption":"自绘示意图：分数是筛子，不是法律意见或作品排名。","caption_en":"Original diagram: scores are a screening tool, not legal advice or a ranking of artworks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 这条路径教你什么

你会学会先设硬门再打分，准备可盲听的候选样本，用可用性、可改性、一致性、权利四维量表独立评分，再做响度、分轨、格式与循环接缝的客观检查，最后把权利、成本和归档合并为一份验收记录。读完你应该能判断一个候选是合格、证据不足还是阻断，并让第二个人按记录复核。

本路径面向要筛选生成结果、向客户交付或做内部质量把关的制作人与团队负责人。不需要统计背景，但要能对齐响度、按随机顺序听完整片段并如实记录不确定项。建议每次 60 到 90 分钟，结课前完成一次三候选的完整验收。方法基础见[生成结果评估量表](../../evaluation-rubric/)与[评估生成结果](../../evaluating-generations/)。

## 开始前：量表与听辨环境

准备一个安静环境、固定回放电平的耳机或音箱、一个能随机播放并匿名命名的播放器，以及一张四维评分表。把候选复制到统一目录，命名为 A、B、C，隐藏模型、提示和来源信息。对齐响度后再听，避免响度差被误听成音质差。

先写验收规则：四维各按一分、三分、五分打分；任何一项为一分即暂停交付并触发双人盲听；硬门任一不通过直接阻断，不进入打分。规则写完后才打开候选，防止结论倒推规则。参见[盲听测试](../../blind-listening-tests/)。

## 第一步：定义硬门与维度

硬门只写通过、不通过或未知：文件能打开、格式与规格符合交付、用途与权利清楚、没有不可接受的伪影、可按要求修改。四维含义写清：可用性是能否直接用，可改性是分轨与工程能否接管，一致性是段落、歌词或主题是否前后统一，权利是输入、声音、输出商用与披露是否可查。

硬门未知时标待确认并指定补证据的人，不默认通过。维度的评分锚点写成行为描述，比如一致性五分是整段无明显断裂、三分是转段可听但不突兀、一分是结构断裂。细则见[质量检查清单](../../quality-checklists/)。

## 第二步：准备盲听样本

把候选对齐到同一响度目标，统一起止点，必要时裁掉前后静音。随机化播放顺序，按 A、B、C 匿名编号，评分人不知道哪个来自哪个工具。只有一位评分人时如实标注，不把单人判断写成多人共识。

先做文件检查再做听辨：确认采样率、位深、声道、时长和命名，缺项退回。把每段样本的关键位置标记出来，例如转段、人声进入、尾音，避免评分时漏听。参考[生成复核表](../../generation-review-sheet/)的记录格式。

## 第三步：逐维打分

每位评分人独立填表，四维分数分别写，再写一句理由和证据位置。先填分再讨论，避免被他人意见带偏。四维不合并成一个总分来掩盖低分项；汇总时保留每维的原始分与评分人。

任何一维出现一分就暂停交付，安排第二位评分人独立盲听，并回到候选阶段找出可修与不可修的部分。深一层的实测见[响度对齐实测](../../lab-loudness-match/)与[人声清晰度实测](../../lab-vocal-intelligibility/)。

## 第四步：响度、分轨与格式检查

客观检查与听辨并行：响度对照目标范围，峰值与真峰值不留隐患；分轨核对数量、共同起点、串音与相位，必要时做相加核对；格式检查文件后缀与实际内容是否一致，并在另一台设备打开。

任何客观检查失败都独立记录，不被高分抵消。需要跨入口或跨模型比较时，用同一小样本做对照，确认差异来自模型而不是导出设置。方法见[本地与 API 输出对照](../../local-api-output-parity/)与[分轨相加核对](../../lab-stem-sum-check/)。

## 第五步：具体案例，一次一票否决

三个候选盲听：A 的可用性五分、可改性五分、一致性四分、权利五分，平均很高；B 的四维都在三分上下；C 的可用性三分但权利为 unknown。按平均分排序 A 第一，但检查发现 A 的一段参考素材来源不清，权利维度改判为 unknown，属于硬门未过，直接阻断。B 无阻断项，进入双人盲听后定稿；C 因权利未知保持待确认，补证后再评。结论是平均分只用于存活候选之间排序，不参与硬门判定。

## 第六步：失败案例与排查

常见失败有四种。一是先听后定规则，看到喜欢的候选就把门槛调低，应冻结规则后再听。二是把响度大的样本听成音质更好，应先对齐响度。三是把平台允许商用当成权利通过，应按七项记录逐项取证。四是把浏览器合成示意当成模型输出证据，必须明确标注为练习。

排查顺序为规则、样本、记录、结论：先确认规则在听之前已冻结，再确认样本匿名且响度对齐，然后确认每维有分数、理由和证据，最后才复核结论。权利条目可对照[单项目权利核验](../../lab-rights-check-one-project/)，成本条目对照[成本与返工估算](../../lab-cost-rework/)。

## 第七步：权利、成本与归档

评测记录必须把权利与成本单列：权利七项分别是用途、地区、媒介、来源、声音、商用与披露，未知即待确认；成本按统一周期与单位核算，金额与积分分列，返工单列。两者都不参与音质加权。

归档保存候选文件哈希、匿名映射表、评分表、盲听顺序、客观检查数据、条款快照、成本快照、复核人和核验日 2026-11-29。争议时冻结版本，不静默改分；纠正要留旧分、新分、理由和复核人。循环类素材接[循环接缝二十遍验](../../lab-loop-seam-20/)，制作端可回看[声音设计与音效路径](../sound-design/)。

## 结课项目：一份可复核的评测包

用三个候选完成一次完整验收：冻结规则、对齐响度、匿名盲听、四维独立打分、客观检查、双人复核、权利与成本单列、归档。至少人为制造一次低分一票否决和一次权利未知，验证你会暂停并补证，而不是取平均分放行。

通过标准是规则早于样本冻结、样本匿名且响度对齐、每维有分数理由与证据、任一低分触发暂停、硬门未知不默认通过、权利与成本独立成表、第二个人能按记录复现同一结论。做到这些，评测才从凭感觉挑版本变成可交付的验收系统。
:::

::: en
Many people treat evaluation as a listening score: play a few candidates, take the highest average and ship. The problem is that a veto item is not rescued by an average, and a file with unclear rights cannot leave the building even if it sounds best. This path puts hard gates, blind listening, a four-dimension rubric and objective checks in order so every acceptance has a reproducible record.

```image
{"src":"assets/images/evaluation-rubric-heatmap.svg","alt":"可用性、可改性、一致性和权利四个维度分别按一分、三分、五分评估；任何一项为一分时暂停交付，并进行双人盲听。","alt_en":"Four dimensions—usability, editability, consistency and rights—are scored from one to five; any one-point score blocks delivery and triggers independent blind review.","caption":"自绘示意图：分数是筛子，不是法律意见或作品排名。","caption_en":"Original diagram: scores are a screening tool, not legal advice or a ranking of artworks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What this path teaches

You will learn to set hard gates before scoring, prepare blind candidates, score usability, editability, consistency and rights independently, run objective checks on loudness, stems, format and loop seams, and merge rights, cost and archiving into one acceptance record. By the end you should label a candidate as pass, pending evidence or blocked, and let a second person reproduce the decision from the record.

This path suits producers and team leads who screen generations, deliver to clients or own internal quality gates. No statistics background is required, but you must align loudness, hear whole clips in random order and record uncertainty honestly. Plan 60 to 90 minutes per session and finish with a full acceptance of three candidates. Fundamentals are in the [evaluation rubric](../../evaluation-rubric/) and [evaluating generations](../../evaluating-generations/).

## Before you start: rubric and listening setup

Prepare a quiet space, headphones or monitors at a fixed playback level, a player that randomises and renames candidates anonymously, and a four-dimension score sheet. Copy candidates into one folder and name them A, B and C with model, prompt and source hidden. Align loudness before listening so a louder sample is not heard as a better one.

Write the rules first: score each dimension at one, three or five; a one in any dimension pauses delivery and triggers independent blind review by a second person; any hard-gate failure blocks outright and skips scoring. Freeze the rules before opening candidates so conclusions cannot rewrite them. See [blind listening tests](../../blind-listening-tests/).

## Step 1: define gates and dimensions

Hard gates take only pass, fail or unknown: the file opens, the format and specifications match delivery, use and rights are clear, there are no unacceptable artifacts, and changes can be made as requested. Define the dimensions: usability is whether it works as-is, editability is whether stems and session can be taken over, consistency is whether sections, lyrics or theme hold together, and rights is whether inputs, voices, commercial use and disclosure are traceable.

An unknown gate is pending confirmation with a named owner, never a default pass. Write score anchors as behaviour: consistency five means no audible break across the piece, three means a transition is audible but not jarring, one means the structure breaks. Details are in [quality checklists](../../quality-checklists/).

## Step 2: prepare blind samples

Align candidates to one loudness target, fix start and end points and trim leading or trailing silence where needed. Randomise order and label A, B and C so scorers do not know the source. When only one person scores, state it plainly rather than presenting the judgement as group consensus.

Run file checks before listening: confirm sample rate, bit depth, channels, duration and naming, and return incomplete items. Mark key positions such as transitions, vocal entries and tails so nothing is missed during scoring. Follow the record format in the [generation review sheet](../../generation-review-sheet/).

## Step 3: score dimension by dimension

Each scorer fills the sheet independently, writing a separate score for all four dimensions plus one reason and evidence location. Score before discussion so no opinion anchors the room. Never merge four dimensions into one average that hides a low score; retain raw per-dimension scores and scorer names in the summary.

A one in any dimension pauses delivery, brings in a second independent blind review and sends the candidate back to separate repairable from structural problems. Deeper tests are in [loudness matching test](../../lab-loudness-match/) and [vocal intelligibility test](../../lab-vocal-intelligibility/).

## Step 4: check loudness, stems and format

Run objective checks alongside listening: compare loudness to the target range with no hidden peak or true-peak risk; check stem count, shared start, bleed and phase and verify the sum where needed; confirm that a file extension matches actual content and open it on a second device.

Record every objective failure on its own line, never offset by a high score. For cross-entry or cross-model comparison, use the same small sample so differences come from the model rather than export settings. Methods are in [local and API output parity](../../local-api-output-parity/) and [stem sum check](../../lab-stem-sum-check/).

## Step 5: worked case, a single veto

Three candidates go to blind listening. A scores five, five, four and five, a high average; B sits around three on all four; C has usability three but rights unknown. Sorted by average, A wins, but file checks reveal an unclear source for one reference and rights becomes unknown, failing a hard gate and blocking A outright. B has no blocker and becomes the final choice after independent review. C stays pending until evidence arrives. The conclusion is that an average only orders surviving candidates and never decides a gate.

## Step 6: failure cases and troubleshooting

Four failures are common. First, setting rules after listening and lowering the bar for a favourite; freeze rules before listening. Second, hearing a louder sample as a better one; align loudness first. Third, treating platform commercial permission as a rights pass; record the seven items with evidence. Fourth, presenting a browser-synthesized demo as model-output evidence; label it clearly as an exercise.

Troubleshoot in the order rules, samples, record, conclusion: confirm rules were frozen before listening, samples anonymous and loudness aligned, each dimension has a score, reason and evidence, and only then review the conclusion. For rights detail see the [rights check for one project](../../lab-rights-check-one-project/), and for cost see [cost and rework estimation](../../lab-cost-rework/).

## Step 7: rights, cost and archiving

Keep rights and cost as separate sections of the record. The seven rights items are purpose, region, media, source, voice, commercial and disclosure, with any unknown pending confirmation. Cost uses one period and one unit set, with cash and credits in separate columns and rework listed apart. Neither joins the quality average.

Archive candidate hashes, the anonymous mapping, score sheets, blind order, objective data, terms snapshot, cost snapshot, reviewer and the check date 2026-11-29. For a dispute, freeze versions instead of silently changing scores; a correction keeps the old score, new score, reason and reviewer. For loop material continue with the [twenty-pass loop seam test](../../lab-loop-seam-20/), and for production context revisit the [sound design and SFX path](../sound-design/).

## Capstone: a reproducible evaluation package

Run one full acceptance on three candidates: freeze rules, align loudness, listen blind, score four dimensions independently, run objective checks, review with a second person, list rights and cost separately and archive. Deliberately cause one low-score veto and one unknown rights item, then verify that you pause and gather evidence instead of shipping on an average.

Pass when rules are frozen before samples, samples are anonymous and loudness-aligned, every dimension has a score, reason and evidence, any low score triggers a pause, unknown gates are not default passes, rights and cost stand as separate tables, and a second person reaches the same conclusion from the record. Then evaluation becomes an acceptance system rather than a matter of taste.
:::
