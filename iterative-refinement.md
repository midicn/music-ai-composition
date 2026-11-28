---
id: "iterative-refinement"
site: "ai"
cat: "B"
title: "迭代修改"
title_en: "Iterative Refinement"
summary: "一次生成靠运气，迭代靠方法：每次只改一个变量，并保留上一版。"
summary_en: "One generation is luck; iteration is method, changing one variable at a time and keeping the last version."
level: "core"
tags: ["迭代", "修改", "版本", "工作流"]
tags_en: ["iteration", "revision", "versioning", "workflow"]
alias: ["迭代", "往复修改", "iteration"]
order: 6
links: ["[[glossary:timbre]]", "[[glossary:tempo]]", "[[glossary:daw]]"]
instances: []
sources:
  - https://help.suno.com/en/articles/6141505
  - https://huggingface.co/docs/diffusers/en/using-diffusers/reusing_seeds
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论修改决策与候选记录，需要查看真实编辑过程、模型设置与不同版本文件；重复播放同一 MIDI 不是迭代前后对照，不能说明修改造成的变化，因此用可核查的版本表、操作步骤与自绘图说明，不以曲目试听或合成音作证据。"
---

::: zh
第一次生成往往「差一点」，于是改提示再生成，结果又偏到另一个方向。本页不提供曲目试听，而是把版本表、单变量规则与验收顺序写成可复算的方法，让每一轮改动都有据可查。

## 起点：一个问题

没有方法的迭代会陷入来回摆荡：修好了高频，低频又不对；换回旧参数，问题全回来。原因是一次改了多个变量，无法判断是哪个改动起作用。判断要落到版本表的记录，而不是「这版好像好一点」。

## 读者前提与学习目标

前提：你能导出多个候选并保存提示、种子与设置，能逐项听结构、歌词、音质与可编辑性。学完后你应能做到四件事：建立含编号、改动与结论的版本表；一次只改一个变量；按结构、配器、音色的顺序分层判断；连续三次没有改善时停下来重审需求。

## 它怎么运转

生成是多参数耦合的，改一句话可能同时影响音色、结构与情绪。控制变量的办法是一次只改一项，改完立刻对比。保留每一版的提示、种子与输出，才有回退的可能；种子用法见[种子与可复现](../seed-and-reproducibility/)。判断也要分层：先定结构，再定配器，最后修音色，顺序反了会白费工夫。候选之间如何筛选见[生成变体](../generation-variants/)。

## 可执行步骤

1. 建立版本表，字段含编号、改动、种子、结论。
2. 第一版先固定需求与验收条件，不急着改。
3. 每轮只改一个变量，其他设置保持不变。
4. 改完立刻与上一版对比，先听结构是否成立。
5. 结构成立再判断配器，最后才修音色。
6. 结构问题用重新生成解决，音色问题用后期处理解决，不混在一起。
7. 记录结论并保留上一版，回退路径见[版本管理](../versioning-ai-projects/)。
8. 连续三次没有改善就停下来，重审需求而不是继续抽卡。

## 图示：提示结构与验收维度

```image
{"src":"assets/images/prompt-anatomy.svg","alt":"用途、曲风、配器、速度、结构、人声、制作和排除项组成提示词，生成后按结构、歌词、音质和可编辑性验收。","alt_en":"Purpose, genre, instrumentation, tempo, structure, vocals, production and exclusions form a prompt, followed by structural, lyric, audio and editability checks.","caption":"自绘示意图：方括号是变量标记，不是跨模型通用语法。","caption_en":"Original diagram: brackets mark variables and are not universal model syntax.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

图中方括号只是变量标记，不是跨模型通用语法。真正要固定的是每轮改动的字段与验收维度：结构、歌词、音质、可编辑性，四项都要在版本表里留痕。

## 具体案例：四轮版本表

一段三十秒人声 Demo，目标是主歌加副歌、中性女声、可导出分轨。四轮记录如下，数值为教学示例，实际以你的输出文件为准。

| 版本 | 改动（一个变量） | 结构 | 配器 | 音色 | 结论 |
|---|---|---|---|---|---|
| v1 | 基线提示 | 副歌缺失 | 合格 | 偏亮 | 保留，继续 |
| v2 | 只加入副歌标记 | 副歌出现 | 合格 | 偏亮 | 保留，继续 |
| v3 | 只改音色描述 | 副歌出现 | 合格 | 仍偏亮 | 回退到 v2 |
| v4 | 只加后期 EQ 削减高频 | 副歌出现 | 合格 | 合格 | 通过 |

v2 保留了正确的结构，v3 同时动了不该动的判断层级，回退后改用后期处理解决音色。工具能力按三类记录：官方声明取自工具文档，编辑实测取自本机按本页步骤复现的结果，编辑推断仅作流程建议；版本、价格、许可与隐私条款按 2026-11-28 核对，不写永久承诺。

## 失败案例与排查

- 修好一处另一处崩：一次改了多个变量，回到上一版只改一个。
- 越改越偏：没有记录种子与设置，无法复现上一版，补齐版本表。
- 音色改了三轮仍不对：音色属于后期问题，不要在生成阶段反复抽卡。
- 结构没定就修音色：顺序反了，回到结构层重新确认。
- 连续抽卡十几轮：停下来重审需求，而不是继续生成。
- 版本太多找不到哪版好：按编号、改动、结论归档，删掉无记录候选。

## 练习与验收标准

选一个三十秒片段做四轮迭代，交付版本表、每轮对比记录与最终回退说明。验收标准是：版本表含编号、改动、种子与结论；每轮只改一个变量；判断按结构、配器、音色的顺序；结构问题用重生成、音色问题用后期；保留上一版且有明确回退路径；连续三次无改善会停止；没有用曲目试听或合成音充当迭代前后证据。做到这些，迭代才是方法，而不是抽卡。
:::

::: en
The first generation is usually "almost right", so you edit the prompt and generate again, and it swings somewhere else. This page offers no track audition. It turns the version table, the single-variable rule and the order of acceptance into a reproducible method, so every change has something to check against.

## Starting point: a problem

Iteration without method oscillates: fix the top end and the low end goes wrong; restore the old settings and every problem returns. The cause is changing several variables at once, so you cannot tell which one helped. Judge by the version table, not by "this one seems better".

## Prerequisites and learning goals

You need to export several candidates and save prompts, seeds and settings, and to listen for structure, lyrics, audio quality and editability item by item. By the end you should be able to keep a version table with number, change and verdict; change one variable per pass; judge in the order structure, instrumentation, timbre; and stop after three passes with no improvement to re-examine the brief.

## How it runs

Generation couples many parameters, so one changed sentence can alter timbre, structure and mood at once. Control variables by changing one thing per pass and comparing immediately. Keep prompt, seed and output for every version so you can go back; see [seed and reproducibility](../seed-and-reproducibility/). Judge in layers: structure first, instrumentation next, timbre last, since the reverse order wastes effort. For screening between candidates see [generation variants](../generation-variants/).

## Executable steps

1. Keep a version table with fields for number, change, seed and verdict.
2. Freeze requirements and acceptance for the first version; do not edit yet.
3. Change one variable per pass and hold all other settings fixed.
4. Compare immediately with the last version, starting with structure.
5. Once structure holds, judge instrumentation, then timbre.
6. Solve structural problems by regenerating and timbral problems in post, never mixed together.
7. Record the verdict, keep the last version and maintain a rollback path; see [versioning](../versioning-ai-projects/).
8. After three passes without improvement, stop and re-examine the brief instead of drawing more samples.

## Diagram: prompt structure and acceptance dimensions

```image
{"src":"assets/images/prompt-anatomy.svg","alt":"用途、曲风、配器、速度、结构、人声、制作和排除项组成提示词，生成后按结构、歌词、音质和可编辑性验收。","alt_en":"Purpose, genre, instrumentation, tempo, structure, vocals, production and exclusions form a prompt, followed by structural, lyric, audio and editability checks.","caption":"自绘示意图：方括号是变量标记，不是跨模型通用语法。","caption_en":"Original diagram: brackets mark variables and are not universal model syntax.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

The brackets in the diagram are variable markers, not universal model syntax. What must stay fixed is the field changed each pass and the acceptance dimensions: structure, lyrics, audio quality and editability, all recorded in the version table.

## Worked case: a four-pass version table

A thirty-second vocal demo targets verse plus chorus, a neutral female voice and exportable stems. The four passes below are teaching examples; your own output files are the authority.

| Version | Change (one variable) | Structure | Instrumentation | Timbre | Verdict |
|---|---|---|---|---|---|
| v1 | Baseline prompt | Chorus missing | Pass | Too bright | Keep, continue |
| v2 | Only add a chorus marker | Chorus appears | Pass | Too bright | Keep, continue |
| v3 | Only change the timbre wording | Chorus appears | Pass | Still too bright | Revert to v2 |
| v4 | Only add a post EQ high cut | Chorus appears | Pass | Pass | Accepted |

v2 kept the right structure. v3 changed a judgement layer it should not have, so it was reverted and the timbre fixed in post. Record tool capability in three categories: official statements come from tool documentation, editorial tests come from reproducing the steps on this machine, and editorial inferences are workflow suggestions only. Versions, prices, licences and privacy terms were checked on 2026-11-28; no permanent claim is made.

## Failure cases and troubleshooting

- One fix breaks another: several variables changed at once; return to the last version and change one.
- Each pass drifts further: seeds and settings were not recorded, so the last version cannot be reproduced; complete the table.
- Timbre still wrong after three passes: that is a post-production issue; stop drawing samples at generation.
- Timbre fixed before structure: the order is reversed; return to the structure layer.
- A dozen draws in a row: stop and re-examine the brief instead of generating more.
- Too many versions to compare: archive by number, change and verdict, and delete candidates without records.

## Exercise and acceptance criteria

Run four passes of iteration on a thirty-second passage and submit the version table, a comparison record for each pass and a note on the final rollback. Pass when the table carries number, change, seed and verdict; one variable was changed per pass; judgement followed structure, instrumentation, timbre; structural problems used regeneration and timbral problems used post; the last version was kept with a clear rollback path; three passes without improvement would trigger a stop; and no track audition or synthesised sound served as before-and-after evidence. Then iteration is a method, not drawing samples.
:::
