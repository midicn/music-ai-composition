---
id: "model-midi-ai"
site: "ai"
cat: "I"
title: "MIDI 生成模型"
title_en: "Symbolic MIDI Generation"
summary: "生成音符而不是音频，能改能移调，但结构要人来收。"
summary_en: "It writes notes rather than audio, editable and transposable, but the structure is yours to finish."
level: "core"
tags: ["模型档案", "MIDI", "符号生成", "动机", "编曲"]
tags_en: ["model profile", "MIDI", "symbolic generation", "motif", "arrangement"]
alias: ["MuseNet", "Magenta", "Music Transformer", "MIDI 生成", "符号音乐生成"]
order: 16
model_vendor: "OpenAI · Google Magenta"
model_form: "本地模型"
model_input: ["MIDI", "风格提示", "乐器组合"]
model_output: ["MIDI"]
model_licence: "各项目的代码与权重许可不同，训练 MIDI 的来源与商用范围需按仓库说明核对"
model_verified: "2026-11-28"
links: ["[[glossary:midi-protocol]]", "[[glossary:phrase]]", "[[instrument:piano]]"]
instances: []
sources:
  - https://magenta.tensorflow.org/studio/
  - https://magenta.tensorflow.org/music-transformer
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页介绍符号音乐生成，证据来自研究项目的输入、表示法与实际输出文件说明；本库现成 MIDI 未必来自这些模型，不能作为生成质量或控制能力的证据，故用表格与自绘图而非曲目试听。"
---

::: zh
符号 MIDI 生成续写四到八小节，给你一个能往下改的开头；给一条旋律配和声、低音或鼓；把一段材料翻译成另一种乐器组合；批量生成几十个动机供挑选；输出多轨 MIDI，进 DAW 后自己分配音色。本页核对研究项目的文档与输出格式，不把库里现成 MIDI 当模型生成结果。

## 读者前提与学习目标

前提：你有一段可作种子的 MIDI，能读仓库说明，并有 DAW 或记谱软件接住输出。学完你应能做到四件事：说清符号生成与音频生成的差别；准备可用的种子片段；按小节做单变量对照；把量化结果修成能听的乐句。

## 定位与能力边界

【官方声明】研究项目给出输入表示、生成长度与输出文件的说明，具体能力按各仓库当前文档核对。【编辑推断】它适合动机、低音线与鼓的草案，铺开速度比手写快；长曲要分段续写再拼，结构过渡靠人补。它输出音符不输出音频，音色、力度与演奏法要你在 DAW 或音源里补。

| 产出 | 输入 | 人工补什么 |
|---|---|---|
| 续写四到八小节 | MIDI 片段 | 段落过渡与收束 |
| 配和声或低音 | 旋律 | 声部规则与听感 |
| 乐器组合翻译 | 已有材料 | 音域与演奏法 |
| 批量动机 | 风格与乐器标签 | 筛选与修剪 |

## 输入与产出

输入是 MIDI 片段、风格与乐器标签，部分模型还接受温度一类采样参数；输出是 MIDI 文件或实时音符流，通常多轨、已量化。文件小，可进版本管理，也能直接进记谱软件；与 DAW 衔接顺。要确认的问题包括：权重是否公开、许可是什么、训练 MIDI 是否包含受版权保护的作品、生成 MIDI 的版权归属如何约定、商用是否要求署名、把生成片段再分发给客户是否受限。开源项目免费、算力自备；托管服务按订阅或按量，以官方页面为准。

## 可执行步骤

1. 准备种子：选四到八小节旋律清晰、调性明确的 MIDI，另存备份并记录来源。
2. 记录参数：写模型名、仓库版本、温度与随机种子，先跑一条基线并保存输出。
3. 单变量对照：只改温度或只改种子，再生成若干条，按小节编号保存。
4. 初筛：先看声部交叉、越界音域与平行五度，再看节奏是否被网格抹平，留下少数候选。
5. 人工修：在 DAW 或记谱软件里补力度、连奏、踏板与切分细节，把音符变成乐句。
6. 归档：保存种子、参数、候选与修剪记录，确认别人按记录能复现筛选过程。

## 图示：三条路线怎么选

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：八小节续写筛选

给一段八小节流行旋律做续写。固定种子与模型版本，先以温度低值生成一条，旋律稳但缺少变化；只把温度升高生成十条，其中七条出现平行五度或越界音域，两条节奏被网格抹平、听起来发硬，一条可用。对可用那条补力度与切分，把鼓轨从量化网格上轻微前移，再做一次对照听感。十条原始 MIDI、参数、筛选理由与修剪记录都归档；相关工具可对照 [Magenta](../model-magenta/) 的复现流程。

| 候选 | 改动变量 | 结果 | 判定 |
|---|---|---|---|
| 低温度基线 | 无 | 稳但缺变化 | 参照 |
| 高温度十条 | 只改温度 | 七条有和声错误 | 丢弃 |
| 高温度十条 | 只改温度 | 两条节奏发硬 | 丢弃 |
| 高温度十条 | 只改温度 | 一条可用 | 修后进工程 |

## 失败案例与排查

- 超过几十秒开始重复或跑题：接受长结构靠人补，按小节分段续写再拼，不留到最后一刻。
- 平行五度、声部交叉、越界音域：初筛逐项看声部关系，四声部写作尤其要人工核对。
- 切分与摇摆的细微前后被抹平、鼓发硬：在 DAW 里做微时序与力度人性化，数值只作示意，最终靠听感确认。
- 力度、连奏与踏板缺失，同一段像打字：把它们列为必补项，不把生成 MIDI 当演奏成品。
- 学到统计相似而非写作规则，模仿到细节露馅：把输出当草案，不直接用于署名风格的作品。
- 可直接用的段落比例低、返工被低估：按上表筛选并记录理由，批量只保留少数候选进人工修。
- 权利不清：训练 MIDI 来源、权重许可、署名与再分发按仓库说明核对；平台许可不等于著作权，也不等于不侵权。

## 练习与验收标准

选一段八小节旋律，按上面六步生成十一条候选并完成一次人工修。交付十一条 MIDI、一份参数记录、一张筛选表和一段结论。验收标准是：种子、模型版本与参数写全；十一条只改一个变量；筛选逐条写明理由；力度与切分已人工补；种子、候选与修剪记录可复现；权重许可与署名按仓库说明写明核验日 2026-11-29，不作永久承诺。做到这些，你得到的是可筛可修的草案，而不是把音符数量当成成果。

## 版本、许可与替代

证据口径：官方声明只取研究项目文档与仓库当前文字，编辑推断只给使用建议，本页不声称已对当前版本做实测；价格、许可与隐私状态核验日 2026-11-29。各项目代码与权重许可不同，训练 MIDI 的来源与商用范围按仓库说明核对，生成 MIDI 的版权归属与署名要求另行确认；平台许可不等于著作权，也不等于不侵权。替代：要成品音频与配器换 AIVA；要可控和弦进行用 Scaler 一类工具；只想试听风格走向用 MuseNet 一类演示；要复现实验对照 [Magenta](../model-magenta/)。
:::

::: en
Symbolic MIDI generation continues four to eight bars and hands you an opening worth editing; it adds harmony, a bass line or drums under a melody; translates a passage into another instrument group; generates dozens of motifs to choose from; and exports multi-track MIDI for sound assignment in a DAW. This page checks research documentation and output formats, and never treats library MIDI as model output.

## Prerequisites and learning goals

You need a MIDI fragment to serve as a seed, the ability to read repository notes, and a DAW or notation tool to receive output. By the end you should be able to tell symbolic from audio generation; prepare a usable seed; compare by bar with one variable changed; and turn quantised output into a phrase you can hear.

## Position and capability boundary

[Official statement] Research projects document input representation, generation length and output files; capabilities follow each repository's current notes. [Editorial inference] It suits motifs, bass lines and drum drafts, faster to spread out than writing by hand; longer pieces are continued in sections and joined, with transitions supplied by you. It writes notes, not audio, so sounds, velocities and articulation are added in a DAW or sample library.

| Output | Input | Added by hand |
|---|---|---|
| Four to eight bar continuation | MIDI fragment | Section transitions and cadence |
| Harmony or bass | Melody | Voice-leading rules and listening |
| Instrument-group translation | Existing material | Range and articulation |
| Batch motifs | Style and instrument tags | Selection and trimming |

## Input and output

You input a MIDI fragment plus style and instrument tags, and some models accept sampling parameters such as temperature; the output is a MIDI file or a live note stream, usually multi-track and quantised. Files are small, fit version control and open in notation software, and integrate cleanly with a DAW. Questions to check include whether weights are public and under what licence, whether training MIDI includes copyrighted works, how copyright in generated MIDI is assigned, whether credit is required for commercial use and whether generated fragments may be passed to clients. Open projects are free with your own compute; hosted services bill by subscription or use, as stated on the official pages.

## Executable steps

1. Prepare the seed: pick four to eight bars with a clear melody and key, save a backup and record its source.
2. Record parameters: write model name, repository version, temperature and random seed, then run one baseline and save it.
3. Compare one variable: change only temperature or only seed, generate several takes and number them by bar.
4. Screen: first look for voice crossing, out-of-range notes and parallel fifths, then check whether the grid flattened rhythm, and keep a few candidates.
5. Repair by hand: add velocity, legato, pedalling and syncopation in a DAW or notation tool so notes become a phrase.
6. Archive: save the seed, parameters, candidates and trimming record so another person can reproduce the screening.

## Diagram: choosing a route

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: screening an eight-bar continuation

Continue an eight-bar pop melody. With seed and model version fixed, run once at low temperature: stable but short of variation. Change only temperature and generate ten more: seven show parallel fifths or out-of-range notes, two have rhythm flattened by the grid and sound stiff, and one is usable. Add velocity and syncopation to that one, nudge the drum track slightly ahead of the grid, and compare by ear. Archive all ten original MIDI files, parameters, screening reasons and trimming records; the reproduction flow can be compared with [Magenta](../model-magenta/).

| Candidate | Variable changed | Result | Verdict |
|---|---|---|---|
| Low-temperature baseline | None | Stable, little variation | Reference |
| Ten high-temperature takes | Temperature only | Seven with harmony errors | Discard |
| Ten high-temperature takes | Temperature only | Two with stiff rhythm | Discard |
| Ten high-temperature takes | Temperature only | One usable | Repair into session |

## Failure cases and troubleshooting

- After a few dozen seconds it repeats or wanders: accept that long form is yours, continue in sections and join them instead of leaving it to the last moment.
- Parallel fifths, voice crossing and out-of-range notes: check voice relations during screening, especially in four-part writing.
- Syncopation and swing are flattened and drums sound stiff: add microtiming and velocity humanisation in a DAW; values are illustrative and must be confirmed by ear.
- Velocity, legato and pedalling are missing and the notes read like typing: list them as required repairs rather than treating generated MIDI as a performance.
- It learns statistical resemblance rather than writing rules and imitation shows at the details: keep output as a draft, not a signed style piece.
- The usable share is low and rework is underestimated: screen with the table above, record reasons and carry only a few candidates into manual repair.
- Rights are unclear: check training MIDI sources, weight licences, credit and redistribution against repository notes; a platform licence is not copyright ownership and not a guarantee of non-infringement.

## Exercise and acceptance criteria

Take an eight-bar melody and generate eleven candidates through the six steps plus one manual repair. Submit eleven MIDI files, a parameter record, a screening table and a conclusion. Pass when seed, model version and parameters are written in full; all eleven differ only in one variable; each screening decision has a reason; velocity and syncopation were repaired; seed, candidates and trimming record are reproducible; and weight licence and credit carry the verification date 2026-11-28 with no permanent promise. Then you have screenable, repairable drafts rather than note count mistaken for achievement.

## Version, licence and alternatives

Evidence key: official statements here are limited to research documentation and current repository text, editorial inferences are advice only, and no fresh hands-on test of the current version is claimed; price, licence and privacy states were verified on 2026-11-28. Code and weight licences differ across projects, training MIDI sources and commercial scope follow repository notes, and copyright assignment and credit for generated MIDI are confirmed separately; a platform licence is not copyright ownership and not a guarantee of non-infringement. Alternatives: AIVA for finished audio and orchestration; a harmony tool such as Scaler for a controlled chord progression; a demo such as MuseNet to hear where a style goes; and [Magenta](../model-magenta/) for reproducible comparison.
:::
