---
id: "project-prompt-versioning"
site: "ai"
cat: "B"
title: "提示词版本管理"
title_en: "Prompt Versioning Project"
summary: "让每条候选都能回溯到确切的提示词版本"
summary_en: "Trace every candidate back to the exact prompt version and seed."
level: "core"
tags: ["提示词", "版本", "可复现", "单变量"]
tags_en: ["prompt", "versioning", "reproducibility", "single variable"]
alias: ["提示词版本", "版本管理", "prompt versioning"]
order: 315
tool_kind: "guide"
tool_vendor: "—"
tool_form: "案例"
tool_platforms: ["通用"]
tool_price: "不适用"
tool_jobs: ["提示词编写", "版本记录", "盲听对照"]
tool_verified: "2026-11-29"
links: ["[[glossary:tempo]]", "[[glossary:timbre]]"]
instances: []
sources:
  - https://huggingface.co/docs/diffusers/en/using-diffusers/reusing_seeds
  - https://replicate.com/docs/topics/predictions/data-retention
  - https://stability.ai/guides/stable-audio-3-prompt-guide
updated: "2026-11-29"
example_mode: "references"
example_basis: "本页依据固定随机种子、单变量对照与预测数据保留说明建立版本链；可核查的是记录与候选文件本身，不靠曲目试听充当模型能力证据。"
---

::: zh
提示词改到第五版还想不起第二版写了什么，是做音乐项目最常见的失控。本页把提示词版本管理做成一个有编号、有变量、有对照、有归档的项目：三首歌、每首两版、每版三条候选，共六版十八候选，任何一条候选都能凭记录复现。

候选取舍接[候选验收闸门](../project-evaluation-gate/)，版本落地见[MIDI 编曲交付](../project-midi-arrangement/)。

## 项目需求与交付物

客户交付三首短曲，要求每首保留初版与改版，并能说明改版只改了什么。需求冻结为：每首歌两版，每版固定三条候选，随机种子固定为 11、22、33，两个变量之外的任何改动都要另起版本。交付物共四件加一份校验值：六份版本记录、十八条候选文件、一份单变量变更日志、一份写明模型快照与参数设置的说明。

## 输入清单与读者前提

输入包括一份冻结的交付范围、一个由固定骨架、变量槽、排除项、版本记录四部分组成的模板、八个变量槽的定义与取值范围、模型名称与快照版本、固定参数与三组种子。前提是你能在同一模型快照下重复生成，能保存候选文件并计算校验值，能组织两名复核人做盲听。学完后你应能：把模糊需求落到一个具体变量上；写四部分模板；用固定种子生成可复现候选；一次只改一个变量做对照；填出可第三方复核的版本记录。

## 约束、权利与可复现边界

随机种子只在模型快照、参数与提示词都相同时才有复现意义，所以这三项必须同时写进版本记录。模型快照更换要另起版本号，不沿用旧编号。参考音频先确认来源与授权再决定是否作为条件，未知来源进入待确认，不写进交付版本。平台的数据保留政策影响候选能留多久，生成后要立即归档本地副本；记录与候选文件本身是可核查证据，不把合成器示意或一段试听当作模型能力证明。

## 可执行流程

1. 冻结范围：三首歌、每首两版、每版三候选，共六版十八候选。
2. 写模板四部分：固定骨架、变量槽、排除项、版本记录，骨架不随版本变化。
3. 定义八个变量槽及取值，固定模型快照、参数与种子 11、22、33。
4. 生成 P001 至 P003，即三首歌的初版，每版归档三条候选与校验值。
5. 对每首歌的三条候选盲听，写清拒绝理由，记下进入改版的候选。
6. 改版只改一个变量：把第二首歌的速度从 92 BPM 改到 104 BPM，其余七项与种子保持不变，生成 P004。
7. 把初版与改版按种子配成三对，两名复核人盲听比较，只判断这一个变量带来的差异。
8. 填版本记录：编号、日期、模型快照、种子、八项取值、相对上一版的改动、候选哈希、复核签名与结论。
9. 打包六份记录、十八条候选、一份变更日志与校验值，交付后按记录可复现种子 22 那条候选。

## 图示：模板的四个部分

```image
{"src":"assets/images/prompt-template-anatomy.svg","alt":"提示模板由固定骨架、变量槽、排除项和版本记录组成，生成结果经过盲听和单变量修改后归档。","alt_en":"A prompt template combines a fixed skeleton, variable slots, exclusions and version records, followed by blind listening, single-variable revision and archiving.","caption":"自绘示意图：模板提高复用效率，但每次只改一个变量才能判断效果。","caption_en":"Original diagram: templates improve reuse, but changing one variable at a time makes results interpretable.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 贯穿案例：三首歌六版十八候选

八项变量槽依次是用途、曲风、配器、速度、结构、人声、制作、排除项。版本按 P001 至 P006 连续编号：第一首歌占 P001 与 P002，第二首占 P003 与 P004，第三首占 P005 与 P006。第二首歌初版 P003 的速度取 92 BPM，客户要求更有推进感，这句话先被翻译成一个变量，也就是速度改到 104 BPM；其余七项、模型快照、参数与种子 11、22、33 全部不变，由此得到 P004。三对候选按相同种子配对，两名复核人盲听后从 P004 里选了种子 22 那条。数字关系为：3 首歌 × 2 版 = 6 份记录，6 版 × 3 条候选 = 18 条候选，8 个变量槽，每次改版只改 1 项，2 名复核人，3 首歌各留 1 条通过版本。P004 相对 P003 的改动栏只有一行：速度 92 改 104 BPM。

## 版本记录字段表

| 字段 | 内容 |
|---|---|
| 版本号 | P001 至 P006 连续编号 |
| 日期 | 每版写明生成与归档日期 |
| 模型快照 | 写具体模型名与快照版本，换快照即换编号 |
| 种子 | 每版固定 11、22、33 |
| 变量槽 | 八项取值逐项列明 |
| 改动栏 | 相对上一版只写一项，初版写无 |
| 候选哈希 | 三条候选文件各一条校验值 |
| 复核 | 两名盲听人签名与拒绝理由 |
| 结论 | 通过、退回或待确认 |

六份记录用同一张表填写，缺任何一栏都不算完整版本。

## 失败案例与排查

- 需求里的更有推进感没有落到变量上：先把它翻译成速度一项，别同时改配器与结构，否则无法判断哪一项生效。
- 换了模型快照却沿用旧版本号：快照是版本记录的一部分，快照变更必须新起编号并重新生成三对候选。
- 种子没有固定，候选无法复现：每版固定 11、22、33 并写入记录，复现时按同一组种子重跑。
- 一次改了三项，无法归因：回退到上一版，每次只改一项，再按相同种子配对比听。
- 参考音频来源未记录：在排除项与版本记录里写明来源与授权，未知则待确认，不用于生成交付候选。
- 只发最终音频，没有版本链：把六份记录、十八条候选与变更日志一起归档，第三方才能按 P004 复现种子 22。

## 练习与第三方复核验收

用三首短曲做六版十八条候选的练习，每版固定种子 11、22、33，改版只改一个变量，填齐六份版本记录后交给一位没参与的人。对方只凭归档要能复述四件事：六份记录的编号对应关系、P003 与 P004 的唯一差别、种子 22 那条候选如何复现、复核人为何是两名且各写了什么拒绝理由。验收标准是版本数为 6 且编号连续；候选数为 18 且每条有校验值；变量槽为 8 项且逐项填齐；每次改动栏只有一项；两个种子配对组各有盲听记录；权利未知项未进入交付；模型快照与参数可核对；第三方复现出同一条候选。对方若需要问你才能复述，版本链就还没通过。
:::

::: en
Reaching prompt version five without remembering version two is the most common way a music project loses control. This page treats prompt versioning as a project with numbers, variables, comparisons and an archive: three songs, two versions each, three candidates per version, six versions and eighteen candidates in total, with every candidate traceable through its record.

Candidate selection goes to the [candidate acceptance gate](../project-evaluation-gate/); landing a version is covered by [MIDI arrangement delivery](../project-midi-arrangement/).

## Project need and deliverables

The client receives three short pieces and asks that an initial and a revised version be kept for each, with a clear statement of what the revision changed. The scope is frozen at two versions per song, three candidates per version, seeds fixed at 11, 22 and 33, and a new version for any change beyond a single paired variable. Deliverables are four items plus one checksum: six version records, eighteen candidate files, a single-variable change log, and a note stating the model snapshot and parameter settings.

## Input checklist and prerequisites

Inputs are a frozen scope, a template with four parts (fixed skeleton, variable slots, exclusions and version record), definitions and value ranges for eight variable slots, a model name and snapshot, fixed parameters and three seeds. You need to generate repeatedly under one snapshot, save candidate files with checksums, and organise two blind reviewers. By the end you should turn a vague request into one concrete variable, write the four-part template, generate reproducible candidates with fixed seeds, compare one variable at a time, and fill a version record a third party can check.

## Constraints, rights and reproducibility boundary

A seed reproduces only when the model snapshot, parameters and prompt are all identical, so all three belong in the version record. A snapshot change starts a new version rather than reusing the old number. Reference audio is checked for source and rights before use as a condition; an unknown source waits and never enters a delivery. Provider data-retention policy limits how long candidates survive, so a local archive is written immediately after generation. The records and candidate files are the verifiable evidence; a synthesiser sketch or a single audition is not proof of model capability.

## Executable workflow

1. Freeze scope: three songs, two versions each, three candidates each, six versions and eighteen candidates.
2. Write the four template parts: fixed skeleton, variable slots, exclusions and version record; the skeleton does not change between versions.
3. Define eight variable slots and their values, and fix the model snapshot, parameters and seeds 11, 22 and 33.
4. Generate P001 through P003, the initial versions, archiving three candidates and checksums each.
5. Blind-listen to the three candidates of each song, write rejection reasons, and note which candidate enters the revision.
6. Change one variable only: move the second song's tempo from 92 BPM to 104 BPM, keep the other seven variables and the seeds unchanged, and generate P004.
7. Pair initial and revised candidates by seed into three pairs and have two reviewers compare blindly, judging only the difference caused by that one variable.
8. Fill the version record: number, date, model snapshot, seeds, eight values, the change from the previous version, candidate hashes, reviewer signatures and verdict.
9. Package six records, eighteen candidates, one change log and a checksum, so the seed-22 candidate can be reproduced from the record.

## Diagram: four parts of a template

```image
{"src":"assets/images/prompt-template-anatomy.svg","alt":"提示模板由固定骨架、变量槽、排除项和版本记录组成，生成结果经过盲听和单变量修改后归档。","alt_en":"A prompt template combines a fixed skeleton, variable slots, exclusions and version records, followed by blind listening, single-variable revision and archiving.","caption":"自绘示意图：模板提高复用效率，但每次只改一个变量才能判断效果。","caption_en":"Original diagram: templates improve reuse, but changing one variable at a time makes results interpretable.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: three songs, six versions, eighteen candidates

The eight variable slots are purpose, genre, instrumentation, tempo, structure, vocals, production and exclusions. Versions are numbered P001 through P006: the first song uses P001 and P002, the second P003 and P004, the third P005 and P006. The second song's initial version P003 sets tempo at 92 BPM. When the client asks for more drive, the request is translated into one variable, so tempo becomes 104 BPM while the other seven variables, the model snapshot, the parameters and the seeds 11, 22 and 33 stay unchanged, producing P004. The candidates are paired by matching seeds, and two reviewers choose the seed-22 take from P004 after blind comparison. The numbers agree: 3 songs × 2 versions equals 6 records, 6 versions × 3 candidates equals 18 candidates, 8 variable slots, 1 variable changed per revision, 2 reviewers, and 1 passing version kept per song. The change column of P004 against P003 contains a single line: tempo 92 to 104 BPM.

## Version record fields

| Field | Content |
|---|---|
| Version number | P001 through P006 in sequence |
| Date | Generation and archive date for each version |
| Model snapshot | Exact model name and snapshot; a new snapshot gets a new number |
| Seeds | 11, 22 and 33 for every version |
| Variable slots | All eight values listed one by one |
| Change column | One item relative to the previous version; none for an initial version |
| Candidate hashes | One checksum per candidate, three in total |
| Review | Two blind reviewers' signatures and rejection reasons |
| Verdict | Pass, reject or pending |

All six records use the same table; a missing field means the version is incomplete.

## Failure cases and troubleshooting

- A vague request such as more drive is never mapped to a variable: translate it into tempo alone, and do not change instrumentation and structure at once, or no single variable can be judged.
- The model snapshot changes but the old version number is kept: the snapshot is part of the record, so a new number and three new pairs are required.
- Seeds were not fixed and candidates cannot be reproduced: fix 11, 22 and 33 for every version and record them, then rerun the same seeds.
- Three variables changed at once and no cause can be isolated: return to the previous version, change one item, and compare with the same seeds.
- Reference audio has no source record: state source and rights in the exclusions and version record, and keep an unknown source out of delivery candidates.
- Only the final audio is sent without a version chain: archive six records, eighteen candidates and the change log together so a third party can reproduce seed 22 from P004.

## Exercise and third-party acceptance

Take three short pieces through six versions and eighteen candidates, keep seeds 11, 22 and 33 per version, change one variable per revision, fill six version records and hand the archive to someone who did not take part. Using only the archive, that person should restate four things: how the six records map to the songs, the single difference between P003 and P004, how the seed-22 candidate is reproduced, and why two reviewers were used and what rejection reasons each wrote. Pass when there are six consecutively numbered versions; eighteen candidates each with a checksum; all eight variable slots filled; one item only in every change column; blind records for both seed-paired groups; no unknown rights item in delivery; a checkable model snapshot and parameters; and a third party reproducing the same candidate. If that person needs to ask you before restating the result, the version chain has not passed.
:::
