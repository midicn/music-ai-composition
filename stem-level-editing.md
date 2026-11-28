---
id: "stem-level-editing"
site: "ai"
cat: "C"
title: "分轨级编辑"
title_en: "Stem-Level Editing"
summary: "分轨不是干净的分轨，改动一条之前先想清楚总和会怎样"
summary_en: "Separated stems are approximations, so every change to one is a change to the sum."
level: "core"
tags: ["分轨", "分离", "平衡", "串音"]
tags_en: ["stems", "separation", "balance", "bleed"]
alias: ["分轨处理", "stem 编辑", "stem editing"]
order: 4
links: ["[[glossary:stems]]", "[[glossary:stem-mastering]]", "[[glossary:midi-protocol]]"]
instances: []
sources:
  - https://github.com/facebookresearch/demucs/blob/main/README.md?plain=1
  - https://www.ableton.com/en/live-manual/12/live-audio-effect-reference/
updated: "2026-11-28"
example_mode: "references"
example_basis: "分轨级编辑需保留混音原件，对比实际分离轨及重组后的相位和音量；普通音乐播放不能展示分离残留，也不能证明编辑后能够还原原混音。"
---

::: zh
分轨工具给出的几条 stem 不是干净的分轨，而是近似。本页不提供曲目试听，判断依据是保留的混音原件、重组后的相位与音量对照，以及一套带目的的步骤；合成音只作示意，不作为分离质量或还原能力的证据。

## 症状与位置

鼓里有贝斯，人声里有镲片，钢琴轨带着混响尾巴。直接在这上面做均衡或压缩，会把串音一起放大。改完一条，几条相加的平衡也变了，原来的混音参考就失效了。更麻烦的是你无法知道漏进来的是原轨的哪一部分，只能靠听。判断要落到「这条轨上有没有这次要改的东西」，而不是「干不干净」。

## 读者前提与学习目标

前提：你能保留原始混音，能把几条 stem 相加做 A/B，并能在宿主里做门限和动态均衡。学完后你应能做到四件事：建一条总和校验轨；先写要解决的一个问题；按节奏到和声再到主奏的顺序处理；把失败归到串音、相位、平衡或替换对齐中的一类。

## 为什么会这样

分离是按频谱与统计特征猜的，频段重叠的地方必然互相漏。判断标准不是干不干净，而是这条轨上有没有这次要改的东西。改动一条轨会破坏总和的平衡，每次改完都要回到总和听一遍。分离还可能引入相位差，几条相加未必还原原始混音。分轨编辑因此该带着目的做，先写下要解决的一个问题，再动手；否则清理越多，离原混音越远。

## 可执行步骤

1. 保留混音原件，建一条总和校验轨，把几条 stem 相加，与原混音做 A/B。
2. 确认响度与相位没被改变；若总和已经不对，先回到分离设置，不要继续编辑。
3. 写下这一次要解决的一个问题，比如「鼓轨里的贝斯漏进来了」。
4. 修串音先用门限或动态均衡处理空档，再考虑频谱修复，后者容易伤到干净的部分。
5. 替换某一条时，把新素材对齐到原轨的起音时间，再匹配响度与混响。
6. 处理顺序从节奏轨到和声轨再到主奏，因为前者决定后者的掩蔽关系。
7. 改完把监听音量降下来复听，平衡问题在低音量下更明显。
8. 每次改完都回到总和校验轨听一遍，确认没有把原混音的好平衡改坏。

## 图示：先问对方要做什么

```image
{"src":"assets/images/stems-and-formats.svg","alt":"按只听、再编辑和归档三种用途，分别导出立体声成品、分轨与工程、无损文件并附来源记录，右侧列出交付前六项核对。","alt_en":"Listening, further editing and archiving lead to stereo masters, stems and sessions, or lossless files with source records; six pre-delivery checks are listed.","caption":"自绘示意图：先问对方要做什么，再决定导出什么。","caption_en":"Original diagram: ask what the recipient will do before deciding what to export.","width":1200,"height":720,"loading":"lazy","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0"}
```

分轨编辑对应图中的「再编辑」用途：先问清对方要拿分轨做什么，才决定改哪几条、导出什么，避免把编辑建立在错误用途上。

## 具体案例：一次分轨替换的对照

下面是一次替换鼓轨的记录，数值为教学示例，实际以你的总和 A/B 为准。每一步都回到总和校验轨复听，而不是只听 solo。

| 步骤 | 独奏观察 | 总和影响 | 结论 |
|---|---|---|---|
| 建校验轨 | 四条相加与原混音有相位差 | 需重做分离 | 先修相位 |
| 串音处理 | 鼓轨空档有贝斯 | 门限后干净 | 动态均衡处理 |
| 替换对齐 | 新底鼓晚 8 ms | 节奏松 | 起音对齐原轨 |
| 响度匹配 | 新轨响 2 dB | 鼓抢前景 | 降到原轨水平 |
| 低音量复听 | 平衡问题显现 | 和声被掩蔽 | 回调 1 dB |
| 最终 A/B | 与原混音一致 | 通过 | 交付 |

工具能力按三类记录：官方声明取自模型与宿主文档，编辑实测取自本机按本页步骤复现的对照，编辑推断仅作流程建议；版本、价格、许可与隐私按 2026-11-28 核对，不写永久承诺。

## 失败案例与排查

- 改完一条整体变味：没做总和 A/B，回到校验轨确认平衡。
- 串音越修越怪：直接用频谱修复伤到干净部分，改用门限先处理空档。
- 相加还原不了原混音：分离引入相位差，先核对相位，不对就重做分离。
- 替换后节奏发松：新素材没对齐起音，按原轨起音时间重对。
- 替换后鼓抢前景：响度没匹配，降到原轨水平再复听。
- 低音量下平衡乱：只在响亮监听下判断，降低监听音量再听。
- 清理越多越不像原混音：没有带着单一目的做，删掉多余改动，只留写下的那一个问题。

## 练习与验收标准

选一段带分离杆的混音，交付总和校验记录、一条轨的问题说明与一次替换对照表。验收标准是：保留混音原件；做了四条相加与原混音的 A/B；相位与响度已确认；每次只解决写下的一个问题；串音先用门限或动态均衡；替换对齐起音并匹配响度与混响；处理顺序为节奏、和声、主奏；改完在低音量下复听且总和 A/B 通过；失败能归到串音、相位、平衡或替换对齐中的一类。做到这些，你的每次改动都是带着目的的编辑，而不是把近似分轨越清越远。
:::

::: en
The stems a separator hands back are approximations, not clean tracks. This page offers no track audition; the evidence is a kept original mix, a phase and level comparison of the recombined stems, and a purpose-driven workflow. Synthesis is illustrative only, never proof of separation quality or reconstructability.

## Symptom and location

The drums carry bass, the vocal carries cymbals, the piano keeps a reverb tail. Equalising or compressing them directly amplifies whatever bled in. Change one stem and the balance of the sum moves too, so the original mix stops being a valid reference. You also cannot see which part of the original leaked in, only hear it. Judge by whether the stem contains what you need to change this time, not by whether it is clean.

## Prerequisites and learning goals

You need to keep the original mix, add the stems together for A/B comparison, and use a gate and dynamic EQ in your host. By the end you should be able to build a sum-check track; write one problem to solve; work from rhythm to harmony to lead; and classify a failure as bleed, phase, balance or replacement alignment.

## Why it happens

Separation guesses from spectrum and statistics, so overlapping bands leak into each other. The test is not cleanliness but whether the stem holds what this edit needs. Editing one stem breaks the balance of the sum, so return to the sum after every change. Separation can also shift phase, and the stems added back may not reproduce the original mix. Work with one stated problem at a time; otherwise the more you clean, the further you move from the original.

## Executable steps

1. Keep the original mix and build a sum-check track by adding the stems, then compare it with the original A/B.
2. Confirm level and phase are unchanged; if the sum is already wrong, go back to separation settings instead of editing.
3. Write the single problem to solve, for example bass bleeding into the drum stem.
4. Attack bleed with a gate or dynamic EQ in the gaps first; try spectral repair second, since it damages clean parts.
5. When replacing a stem, align the new material to the original onsets, then match level and reverb.
6. Work from drums to harmony to lead, since masking runs in that direction.
7. After editing, listen at a lower monitoring level, where balance problems show up first.
8. Return to the sum-check track after every change and confirm the good balance of the original was not broken.

## Diagram: ask what the recipient will do

```image
{"src":"assets/images/stems-and-formats.svg","alt":"按只听、再编辑和归档三种用途，分别导出立体声成品、分轨与工程、无损文件并附来源记录，右侧列出交付前六项核对。","alt_en":"Listening, further editing and archiving lead to stereo masters, stems and sessions, or lossless files with source records; six pre-delivery checks are listed.","caption":"自绘示意图：先问对方要做什么，再决定导出什么。","caption_en":"Original diagram: ask what the recipient will do before deciding what to export.","width":1200,"height":720,"loading":"lazy","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0"}
```

Stem editing maps to the further-editing route in that diagram: ask what the recipient will do with the stems before deciding which to change and what to export, so edits are not built on a wrong use.

## Worked case: a stem replacement comparison

Below is a record for replacing a drum stem. Values are teaching examples; your sum A/B is the authority. Return to the sum-check track after every step rather than listening only in solo.

| Step | Solo observation | Effect on the sum | Verdict |
|---|---|---|---|
| Build check track | Four stems summed show phase offset | Redo separation | Fix phase first |
| Bleed treatment | Bass in drum gaps | Gate cleans gaps | Dynamic EQ applied |
| Replacement alignment | New kick 8 ms late | Groove loosens | Align to original onset |
| Level match | New stem 2 dB louder | Drums take the front | Drop to original level |
| Low-level listen | Balance fault appears | Harmony masked | Pull back 1 dB |
| Final A/B | Matches original mix | Pass | Deliver |

Record tool capability in three categories: official statements come from model and host documentation, editorial tests come from comparisons reproduced on this machine, and editorial inferences are workflow suggestions only. Versions, prices, licences and privacy terms were checked on 2026-11-28; no permanent claim is made.

## Failure cases and troubleshooting

- The whole mix changes after one edit: no sum A/B; return to the check track.
- Bleed repair sounds stranger: spectral repair damaged clean parts; use a gate in the gaps first.
- The sum cannot reproduce the original: separation introduced phase shift; check phase and redo separation if needed.
- Groove loosens after replacement: new material was not aligned to onsets; realign to the original.
- Drums take the front after replacement: level was not matched; drop to the original level and listen again.
- Balance falls apart at low volume: judgement was made only at loud monitoring; listen quietly.
- The more you clean, the less it resembles the original: no single purpose was written; undo extra changes and keep only the stated problem.

## Exercise and acceptance criteria

Take a mix with separated stems and submit a sum-check record, a one-problem note for one stem and a replacement comparison table. Pass when the original mix is kept; a sum A/B against the original was made; phase and level were confirmed; only the written problem was addressed; bleed was treated with a gate or dynamic EQ; the replacement was aligned to onsets and matched in level and reverb; work ran from rhythm to harmony to lead; the low-level listen and sum A/B both pass; and each failure is classified as bleed, phase, balance or replacement alignment. Then every edit is purposeful rather than cleaning an approximation further and further away.
:::
