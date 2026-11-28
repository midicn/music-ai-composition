---
id: "gain-staging-ai"
site: "ai"
cat: "D"
title: "AI 分轨的增益结构"
title_en: "Gain Staging AI Stems"
summary: "区分峰值、试听增益和内部动态；保留分轨之间的参考电平关系。"
summary_en: "Separate peaks, listening gain and internal dynamics, preserving relative stem levels."
level: "core"
tags: ["增益结构", "分轨", "峰值", "响度"]
tags_en: ["gain staging", "stems", "peaks", "loudness"]
alias: ["分轨增益", "电平结构", "gain staging AI stems"]
order: 140
links: ["[[glossary:gain-staging]]", "[[glossary:headroom]]", "[[glossary:stems]]"]
instances: []
sources:
  - https://www.ableton.com/en/manual/managing-files-and-sets/
  - https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页说明实际制作流程与文件核验方法，工作表示例为虚拟教学项目；须以工具说明和自己的输出文件核对，普通 MIDI 或合成试听不能证明生成服务的效果。"
---

::: zh
拿到 AI 分轨后，第一件事往往是把每轨调到一个“标准峰值”，结果分轨之间的音量关系被破坏，合起来完全不是原来的平衡。问题不在增益本身，而在把三个概念混成了一个：静态增益、压缩与响度归一化。本页不提供曲目试听或合成音作证据，因为普通 MIDI 短句没有真实的分轨文件、处理链与输出核验；判断只依据工作方法、可复算的比较步骤与自绘决策图。所有数值示例均为虚构教学项目，须以工具说明与自己的输出文件核对。

## 问题：先区分三件事

静态增益把整段一起升高或降低，不会改变该段内部各时刻的相对动态。压缩和限制则可能改变动态或瞬态，把峰均比缩小。响度归一化通常通过播放或文件增益调整对齐目标，不能直接称为把动态压扁。峰值、真峰值与响度也不是同一个指标：峰值是样本最高点，真峰值考虑数模转换后的过冲，响度描述人耳加权后的整体能量。把三者混谈，就会出现“峰值低所以更干净”这类不成立的结论。判断工具效果时，来源分为官方声明、编辑实测与编辑推断，价格、许可与隐私标注核验日期，不写永久承诺。

## 读者前提与学习目标

前提：你能导入分轨到 DAW，看到峰值与响度表，并能为每条轨道写入静态增益。学完后你应能做到四件事：说明静态增益与压缩的区别；在接回分轨时保留相对电平关系；按候选试听、分轨导入、插件处理、最终导出四种场景选对检查项；用同一份授权音频做一个可复核的比较。

## 按处理链检查

| 场景 | 合适的检查 | 常见错误 |
|---|---|---|
| 候选 A/B 试听 | 匹配试听响度，保存原文件 | 用峰值对齐，响的那条总赢 |
| 原始分轨接回 | 保留相对增益，避免每轨独立归一化后再求和 | 每轨拉到同一峰值，平衡被破坏 |
| 插件处理 | 按该插件的输入、输出和过载表现检查 | 把插件预设当成正确电平 |
| 最终导出 | 按接收用途检查响度、峰值与真实听感 | 只看数字不听，或只看不听规格 |

没有适用于所有工程的负六 dBFS 就正确，或必须留六到十 dB 的规则。为后续处理留余量是工作方法，具体电平应结合素材、插件与接收方要求；较低峰值也不自动意味着声音更干净。余量是给处理链用的，不是音质指标。

## 可执行步骤

1. 导入分轨后先不改增益，整体听一遍，记下原始相对平衡。
2. 用静态增益处理整体电平，不逐轨归一化；需要改单轨时先记录原值。
3. 候选 A/B 试听时匹配试听响度，原文件保留，试听增益不写回文件。
4. 插件前后用电平表检查输入与输出是否过载，按插件实际表现调整，不套固定数值。
5. 导出前按接收用途确认响度、真峰值与规格，并做一次真实听感复核。
6. 把增益值、插件参数、导出规格与核验日期写进[过程记录](../documentation-of-process/)。
7. 按用途对齐后再按[盲听测试](../blind-listening-tests/)做对照，避免偏好冒充差异。

## 图示：增益结构的位置

```image
{"src":"assets/images/mix-decision-map.svg","alt":"混音决策依次经过增益结构、动态与空间、参考对齐与母带，下方列出响度未对齐、相位冲突和参考不同响度三类错误。","alt_en":"A mixing decision map moves through gain staging, dynamics and space, reference matching and mastering, with three common errors listed.","caption":"自绘示意图：先定位问题，再决定处理。","caption_en":"Original diagram: locate the problem before choosing a processor.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 一个可复核的小比较

用同一份有权使用的音频做两份副本，命名为 G 与 C。G 仅改变固定增益，写入 +3 dB 的静态增益；C 按明确参数压缩，比例 4:1、阈值 -18 dB、起音 10 ms、释放 100 ms。两份都对齐到相近的试听响度，比较瞬态和段落对比。G 的瞬态与段落落差保持不变，C 的瞬态被收拢、峰均比下降。把处理参数与输出一起保存，结论写作“静态增益不改变内部动态，压缩改变峰均比”，而不是“响度归一化压扁了动态”。这个比较用真实文件完成，普通 MIDI 短句没有这两个实际处理结果，不能被当作 AI 母带前后的证据。

| 副本 | 处理 | 预期变化 |
|---|---|---|
| 原文件 | 不动 | 基准 |
| G | 静态 +3 dB | 整体升高，内部落差不变 |
| C | 压缩 4:1 等 | 瞬态收拢，峰均比下降 |

## 失败案例与排查

- 每轨拉到同一峰值：相对平衡被破坏，回到导入前的增益记录重做。
- 用峰值对齐 A/B：响的那条总赢，改用整体响度对齐，并保留原文件。
- 把试听增益写回原文件：源文件被污染，试听增益只用于比较。
- 套用负六 dBFS 规则：不同插件与接收方要求不同，按实际处理链检查。
- 认为峰值低就更干净：低峰值不等于低噪声或低失真，听感与规格都要查。
- 只报“工具更有效”：区分官方声明、编辑实测与编辑推断，并给出核验日期。

## 练习与验收标准

选一份有权使用的音频，做 G 与 C 两份处理并完成一次对齐比较。交付两份输出、参数表、听感结论与核验日期。验收标准是：G 只含静态增益；C 写明压缩参数；两份在相近试听响度下比较；结论明确区分增益、压缩与响度归一化；使用真实文件而非 MIDI 合成；所有工具说法标注来源类别与核验日期；导出前按接收用途检查响度与真峰值。做到这些，你保留的是分轨之间真实的参考电平关系，而不是被默认值重排过的假平衡。响度目标见[动态范围取舍](../dynamic-range-decisions/)。
:::

::: en
After importing AI stems, the first instinct is to pull every track to a standard peak, which destroys the level relationship between them so the sum no longer resembles the original balance. The problem is not gain itself but conflating three ideas: static gain, compression and loudness normalisation. This page offers no track audition or synthesised sound as evidence, because an ordinary MIDI phrase has no real stem files, processing chain or output verification; the evidence is limited to working methods, reproducible comparison steps and an original decision map. All numeric examples are a fictional teaching project and must be checked against tool notes and your own output files.

## The problem: separate three ideas

Static gain raises or lowers a segment together, preserving its internal level differences. Compression and limiting can change dynamics or transients, reducing crest factor. Loudness normalisation commonly applies playback or file gain to reach a target and should not simply be described as flattening dynamics. Peak, true peak and loudness are also different measurements: peak is the highest sample, true peak accounts for overs after digital-to-analogue conversion, and loudness describes weighted overall energy. Mixing them produces claims such as “lower peak means cleaner”, which does not follow. When judging a tool, separate official statements, editorial measurement and editorial inference, mark the verification date for price, licence and privacy, and make no permanent promise.

## Prerequisites and learning goals

You need to import stems into a DAW, read peak and loudness meters, and write static gain on each track. By the end you should be able to explain static gain versus compression; preserve relative levels when joining stems; choose the right checks for candidate A/B, stem import, plug-in processing and final export; and run a reproducible comparison on one authorised audio file.

## Check the actual chain

| Situation | Appropriate check | Common error |
|---|---|---|
| Candidate A/B | Match listening loudness and retain originals | Align by peak so the louder one always wins |
| Stem import | Preserve relative gain; do not normalise every stem then sum | Pulling every stem to the same peak destroys balance |
| Plug-in processing | Inspect the processor's input, output and overload behaviour | Treating a preset as correct level |
| Final export | Check agreed loudness and peaks alongside listening | Numbers without listening, or listening without spec |

There is no universal correct minus-six-dBFS peak or mandatory six-to-ten-decibel margin for every project. Headroom is a working method, and the actual level depends on material, processing and delivery requirements. A lower peak does not automatically mean cleaner sound. Headroom serves the processing chain; it is not a quality metric.

## Executable steps

1. Import the stems and change nothing; listen once through and note the original relative balance.
2. Use static gain for overall level rather than normalising each track; record the original value before changing a single stem.
3. For candidate A/B, match listening loudness, keep originals, and never write listening gain back to the files.
4. Check plug-in input and output for overload with meters, adjusting to the plug-in's actual behaviour rather than a fixed number.
5. Before export, confirm loudness, true peak and spec for the receiving use, then do a final listening check.
6. Log gain values, plug-in settings, export spec and verification date in the [process log](../documentation-of-process/).
7. After alignment, run a [blind listening test](../blind-listening-tests/) comparison so preference does not masquerade as difference.

## Diagram: where gain staging sits

```image
{"src":"assets/images/mix-decision-map.svg","alt":"混音决策依次经过增益结构、动态与空间、参考对齐与母带，下方列出响度未对齐、相位冲突和参考不同响度三类错误。","alt_en":"A mixing decision map moves through gain staging, dynamics and space, reference matching and mastering, with three common errors listed.","caption":"自绘示意图：先定位问题，再决定处理。","caption_en":"Original diagram: locate the problem before choosing a processor.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## A documented comparison

Make two copies of the same authorised audio, named G and C. Apply only static gain to G, writing +3 dB. Apply explicit compression to C at 4:1, threshold -18 dB, 10 ms attack and 100 ms release. Align both to similar listening loudness and compare transients and section contrast. G keeps its transients and section gaps; C gathers transients and lowers crest factor. Save settings and outputs together, and write the conclusion as “static gain does not change internal dynamics, compression changes crest factor”, not “loudness normalisation flattened the dynamics”. This comparison uses real files; an ordinary MIDI phrase has neither processing result and cannot document a before-and-after AI mastering test.

| Copy | Processing | Expected change |
|---|---|---|
| Original | Untouched | Reference |
| G | Static +3 dB | Overall raised, internal gaps unchanged |
| C | Compression 4:1 etc. | Transients gathered, crest factor down |

## Failure cases and troubleshooting

- Every stem pulled to one peak: relative balance is gone; restore from the import-time gain record.
- A/B aligned by peak: the louder one always wins; align by integrated loudness and keep originals.
- Listening gain written to the file: the source is contaminated; use listening gain for comparison only.
- Applying the minus-six-dBFS rule: plug-ins and receiving uses differ; check the actual chain.
- Assuming lower peak means cleaner: low peak is not low noise or low distortion; check both sound and spec.
- Claiming a tool is “more effective”: separate official statements, editorial measurement and editorial inference, with verification dates.

## Exercise and acceptance criteria

Take one authorised audio file, make G and C versions, and complete an aligned comparison. Submit both outputs, a settings table, a listening conclusion and a verification date. Pass when G contains only static gain; C records compression settings; both are compared at similar listening loudness; the conclusion distinguishes gain, compression and loudness normalisation; real files are used instead of MIDI synthesis; every tool claim states source category and verification date; and export checks loudness and true peak for the receiving use. Then you have preserved the real reference level relationship between stems instead of a balance rearranged by defaults. For loudness targets see [choosing a dynamic range](../dynamic-range-decisions/).
:::
