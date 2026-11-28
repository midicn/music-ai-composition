---
id: "seed-and-reproducibility"
site: "ai"
cat: "C"
title: "种子与可复现"
title_en: "Seeds and Reproducibility"
summary: "记下种子与全部参数，但别指望两次生成完全一样"
summary_en: "Log the seed and every parameter, but do not expect two runs to match exactly."
level: "core"
tags: ["种子", "复现", "参数记录", "版本"]
tags_en: ["seed", "reproducibility", "parameter log", "versions"]
alias: ["可复现性", "随机种子", "reproducibility"]
order: 11
links: ["[[glossary:daw]]", "[[glossary:midi-protocol]]", "[[glossary:stems]]"]
instances: []
sources:
  - https://huggingface.co/docs/diffusers/en/using-diffusers/reusing_seeds
  - https://facebookresearch.github.io/audiocraft/api_docs/audiocraft/models/musicgen.html
updated: "2026-11-28"
example_mode: "references"
example_basis: "种子与可复现性要连同模型版本、随机状态、设备及生成参数记录并重复运行；只播放一次结果无法证明相同输入能复现相同波形。"
---

::: zh
调出一个满意的结果，第二天参数照抄却得到别的东西，这是种子被当成唯一开关导致的复盘落空。本页不提供曲目试听，判断依据是完整的生成日志、单变量对照与导出成可编辑资产的流程；播放一次结果不能证明相同输入能复现相同波形。

## 症状与位置

种子只是众多变量之一。更麻烦的是有些服务根本不提供种子，只给一个重新生成的按钮。问题不在「种子填错了」，而在没有把模型版本、采样设置、提示文本、参考音频与处理顺序一起记录。判断要落到日志里缺了哪个字段，以及重生成时动了几个变量。

## 读者前提与学习目标

前提：你能导出音频、MIDI 或分轨，能对同一任务跑两次并保存输出，并能写一份纯文本日志。学完后你应能做到四件事：列出影响复现的变量；写全一份生成日志；用单变量对照定位变化；把满意结果转成可编辑资产而不是押在服务上。

## 为什么会这样

结果由模型版本、权重、采样设置、提示文本、参考音频与处理顺序共同决定。服务在后台更新后，旧种子指向的是新的分布。即使这些全部冻结，浮点运算在不同显卡上也可能给出微小差异，再经过多轮迭代放大成可听的不同。真正稳定的只有符号类输出，音符写下来就是写下来了。同一段提示放在不同长度的批次里，切分位置不同，结果也会不同。因此可复现不是「记一个种子」，而是记录一组状态并接受波形可能不完全一致。

## 可执行步骤

1. 每次生成都记一份日志，写清日期、工具与版本、模型名、种子、步数、引导强度、时长、提示原文、参考文件与输出文件名。
2. 日志和被采纳的那一版音频放在一起，隔几个月还能对上；用纯文本写，和工程文件放在同一目录。
3. 重生成时一次只动一个变量，并保留对照版本，说清是哪一步改变了结果。
4. 记录设备与随机状态，跨显卡或跨平台时把差异标出来，不把小差异当成模型变化。
5. 同一提示在不同批次长度下要记录切分位置，避免长度变化造成的隐性差异。
6. 服务不提供种子时，记录重新生成的次数与每次输出，用筛选记录代替种子。
7. 长期复现靠导出：把满意的结果转成分轨或 MIDI，把生成物变成可编辑资产。
8. 版本、价格、许可与隐私按核验日记录，不写永久承诺；后台更新后重新跑对照。

## 图示：评审记录要留下理由和版本

```image
{"src":"assets/images/generation-review-flow.svg","alt":"候选从候选池进入盲听初筛，再写明拒绝理由并做单变量复测，通过四项证据线后归档。","alt_en":"Candidates move from a pool to blind screening, written rejection reasons and single-variable retests, then pass a four-part evidence gate before archiving.","caption":"自绘示意图：评审记录要留下理由和版本，而不只留下最终文件。","caption_en":"Original diagram: keep reasons and versions in review records, not only the final file.","width":1200,"height":720,"loading":"lazy","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0"}
```

可复现属于图中的评审记录这一段：留下理由、版本和单变量复测结果，比留下最终文件更能让下一次工作对上号。

## 具体案例：一次复现日志

下面是一份日志示例，数值为教学示例，不代表任何服务当前参数。把两次运行放在同一张表里，才能看清到底是哪一个字段变了。

| 字段 | 第一次运行 | 第二次运行 | 结论 |
|---|---|---|---|
| 日期与版本 | 2026-11-28，v1 | 次日，v1 | 版本相同 |
| 种子 | 12345 | 12345 | 相同 |
| 步数与引导 | 30 步，7.5 | 30 步，9.0 | 引导强度变了 |
| 提示原文 | 逐字存档 | 抄写时改一词 | 提示不一致 |
| 设备 | 本机显卡 A | 显卡 B | 浮点差异需标注 |
| 输出 | 采纳版 wav | 对照版 wav | 差异可归因 |

工具能力按三类记录：官方声明取自服务文档，编辑实测取自本机按本页步骤复现的对照，编辑推断仅作流程建议；版本、价格、许可与隐私按 2026-11-28 核对，不写永久承诺。

## 失败案例与排查

- 种子相同结果不同：模型版本或引导强度变了，逐字段比对日志。
- 提示抄写不一致：用逐字存档而不是凭记忆重打，粘贴时核对。
- 跨设备有细微差异：浮点运算不同，标注设备，不把它当成模型变化。
- 批次长度不同导致切分变化：记录长度与切分位置，固定批次再对照。
- 服务后台更新：旧种子指向新分布，重跑对照并更新日志版本字段。
- 没有种子可用：记录每次重新生成的输出与筛选理由，用筛选记录代替种子。
- 几个月后对不上：日志和音频没放一起，把日志纯文本与采纳版放在同一目录。

## 练习与验收标准

选一个生成任务，交付两次运行的日志对照表、一份单变量复测记录，以及一条导出成可编辑资产的结论。验收标准是：日志含日期、工具版本、模型名、种子、步数、引导强度、时长、提示原文、参考文件与输出名；日志与采纳版放在同一目录；重生成一次只动一个变量；设备与批次长度已标注；服务无种子时有筛选记录；满意结果已导出为分轨或 MIDI；失败能归到版本、提示、设备、长度或服务更新中的一类。做到这些，你得到的是一组可核查的状态，而不是一个被神化的种子数字。
:::

::: en
Tune a result you like, copy the settings the next day, and get something else: that is a failed review caused by treating the seed as the only switch. This page offers no track audition; the evidence is a complete generation log, single-variable controls and a workflow that exports editable assets. One playback cannot prove that the same input reproduces the same waveform.

## Symptom and location

The seed is one variable among many. Some services offer no seed at all, only a regenerate button. The fault is not a wrongly filled seed field but a missing record of model version, sampling settings, prompt text, reference audio and processing order. Judge which log field is absent and how many variables moved on regeneration.

## Prerequisites and learning goals

You need to export audio, MIDI or stems, run the same task twice and keep both outputs, and write a plain-text log. By the end you should be able to list the variables that affect reproduction; write a complete generation log; locate a change with single-variable controls; and turn a liked result into an editable asset rather than staking everything on the service.

## Why it happens

A result is decided by model version, weights, sampling settings, prompt text, reference audio and processing order together. Once a service updates in the background, an old seed points into a new distribution. Even with all of that frozen, floating-point arithmetic on different cards can yield small differences that repeated iterations turn audible. Only symbolic output stays stable, because a written note stays written. The same prompt in batches of different length is cut at different points and returns different results. Reproduction therefore means recording a set of states and accepting that waveforms may not match exactly.

## Executable steps

1. Keep a log for every run: date, tool and version, model name, seed, steps, guidance strength, duration, the prompt as written, any reference file and the output filename.
2. Store the log beside the take you accepted so the pair still matches months later, in plain text beside the project file.
3. When regenerating, move one variable at a time and keep a control version so you can say which step changed the outcome.
4. Record the device and random state, and flag differences across cards or platforms rather than treating them as model changes.
5. Record the split position when the same prompt runs at different batch lengths, so length changes do not hide differences.
6. When the service offers no seed, log the number of regenerations and each output, and use a selection record in place of a seed.
7. For long-term reproduction, export stems or MIDI and turn the generation into an editable asset.
8. Record versions, prices, licences and privacy at the verification date without permanent promises, and rerun controls after a background update.

## Diagram: keep reasons and versions in review records

```image
{"src":"assets/images/generation-review-flow.svg","alt":"候选从候选池进入盲听初筛，再写明拒绝理由并做单变量复测，通过四项证据线后归档。","alt_en":"Candidates move from a pool to blind screening, written rejection reasons and single-variable retests, then pass a four-part evidence gate before archiving.","caption":"自绘示意图：评审记录要留下理由和版本，而不只留下最终文件。","caption_en":"Original diagram: keep reasons and versions in review records, not only the final file.","width":1200,"height":720,"loading":"lazy","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0"}
```

Reproducibility belongs to the review-record stage: keeping reasons, versions and single-variable retests makes the next run line up better than keeping only the final file.

## Worked case: one reproduction log

Below is a sample log; the values are teaching examples and do not represent any service's current parameters. Put two runs in one table to see which field actually changed.

| Field | Run one | Run two | Conclusion |
|---|---|---|---|
| Date and version | 2026-11-28, v1 | Next day, v1 | Same version |
| Seed | 12345 | 12345 | Same |
| Steps and guidance | 30 steps, 7.5 | 30 steps, 9.0 | Guidance changed |
| Prompt verbatim | Archived word for word | One word changed while copying | Prompt differs |
| Device | Local card A | Card B | Flag float difference |
| Output | Accepted wav | Control wav | Difference attributable |

Record tool capability in three categories: official statements come from service documentation, editorial tests come from comparisons reproduced on this machine, and editorial inferences are workflow suggestions only. Versions, prices, licences and privacy terms were checked on 2026-11-28; no permanent claim is made.

## Failure cases and troubleshooting

- Same seed, different result: version or guidance changed; compare fields one by one.
- Prompt copied inconsistently: archive verbatim instead of retyping, and check when pasting.
- Small cross-device differences: floating-point arithmetic; flag the device rather than calling it a model change.
- Different batch length changes the split: record length and split position, and fix the batch before comparing.
- Service updated in the background: the old seed points into a new distribution; rerun controls and update the version field.
- No seed available: log each regeneration and selection reason; use the selection record instead.
- Nothing matches months later: log and audio were kept apart; store the plain-text log with the accepted take.

## Exercise and acceptance criteria

Take one generation task and submit a two-run log comparison, a single-variable retest record and a conclusion about exporting an editable asset. Pass when the log contains date, tool version, model name, seed, steps, guidance strength, duration, verbatim prompt, reference file and output name; the log sits with the accepted take; only one variable moved per regeneration; device and batch length are flagged; a selection record exists when no seed is offered; the liked result was exported as stems or MIDI; and each failure is classified as version, prompt, device, length or service update. Then you hold a set of checkable states rather than a deified seed number.
:::
