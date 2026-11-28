---
id: "delivering-to-engine"
site: "ai"
cat: "F"
title: "交付到引擎"
title_en: "Delivering to the Engine"
summary: "采样率、循环点、响度、命名，四项错一项就返工"
summary_en: "Sample rate, loop points, loudness and naming, one mistake means a redo"
level: "core"
tags: ["交付", "采样率", "响度", "命名"]
tags_en: ["delivery", "sample rate", "loudness", "naming"]
alias: ["引擎交付", "中间件导入", "engine delivery"]
order: 9
links: ["[[glossary:sample-rate]]", "[[glossary:loudness-normalization]]", "[[glossary:stem-mastering]]"]
instances: []
sources:
  - https://www.fmod.com/docs/2.04/studio/authoring-events.html
  - https://www.fmod.com/docs/2.04/studio/glossary.html
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论音频资产进入引擎后的事件、循环和构建，需要按中间件文档与实际运行测试检查；普通 MIDI 回放不能证明编码、状态切换或引擎交付成功。"
---

::: zh
音乐在 DAW 里听着没问题，进引擎就变样：采样率不对导致音高偏，循环点差几个采样每圈咔一声，响度没统一导致切场景时音量跳，命名混乱导致团队找不到文件。本页把这几项写成可逐条核验的交付步骤。中间件文档属于官方声明，本页的运行测试属于编辑实测，具体项目取舍属于编辑推断；核验日 2026-11-28，不写永久承诺。

## 问题：DAW 里好听不等于引擎里可用

引擎按采样播放，而不是按小节播放。一个循环若长度不是整数采样，接缝就会漏出咔声；一次重采样会改变高频；一组素材若逐条归一化，层与层之间的平衡就被抹掉。返工往往发生在最后一天，因为这些问题在 DAW 的线性播放里听不出来。

## 读者前提与学习目标

前提：你能导出音频文件，并能把一组素材导入中间件或引擎试听。学完后你应能做到四件事：锁定采样率、位深与声道数；把循环点放在整数采样上；按整组素材统一响度；在目标设备上复听并写出退回条件。

## 四条技术线

| 线 | 要核对什么 | 常见问题 |
|---|---|---|
| 采样率与位深 | 导出与目标工程一致 | 44.1 kHz 进 48 kHz 工程被转换一次 |
| 循环点 | 整数采样、BPM 与拍号写在文件里 | 差几个采样，每圈咔一声 |
| 响度 | 按整组素材统一 | 逐条归一化破坏层间关系 |
| 命名 | 项目、类别、名称、变体、版本 | 字段顺序不一，团队找不到文件 |

文件头里的速度、拍号、循环点决定引擎如何解释这段音频；同一段音频在两个平台上的时长可能差一两个采样，循环就会慢慢漂。重采样先损伤镲和齿音，因此转换次数要写进交付说明，具体规格按所用引擎与平台要求核对。

## 可执行步骤：交付到引擎的检查顺序

1. 交付前锁定采样率、位深、声道数，写进文档，并与引擎工程一致。
2. 循环点放在整数采样上，在文件里标注 BPM 与拍号。
3. 响度按整组素材统一目标，不要逐条归一化；层与层的相对关系保留。
4. 命名用固定字段顺序：项目、类别、名称、变体、版本。
5. 导入中间件后逐条试听，检查循环、淡入淡出和随机容器的行为。
6. 做状态切换测试：进入、退出、中断后重启，确认没有残留尾音。
7. 在目标设备上听一遍；手机扬声器与耳机差得很远。
8. 留一天做检查，把退回条件写清，参照[交付清单：文件、规格与版本记录](../delivery-manifest-template/)。

## 图示：交付与验收流程

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一组循环素材的交付表

以下为虚拟教学项目，数值为示例值，不代表任何引擎的实际规格。

| 文件 | 采样率 | 循环点 | 响度 | 结论 |
|---|---|---|---|---|
| loop_amb_01_v03 | 48 kHz / 24 bit | 整数采样，BPM 90 | 整组 -18 LUFS | 通过 |
| loop_amb_02_v03 | 48 kHz / 24 bit | 差 3 采样 | 整组 -18 LUFS | 退回：修循环 |
| loop_perc_01_v03 | 44.1 kHz | 整数采样，BPM 90 | 逐条 -18 LUFS | 退回：重采样并统一 |
| loop_perc_02_v03 | 48 kHz / 24 bit | 整数采样，BPM 90 | 整组 -18 LUFS | 通过 |

四条里两条通过、两条退回。第二条要修的是接缝，第三条同时踩了采样率与响度两条线；问题都在上线前被拦住，而不是留给构建当天。交付规格与版本记录见[交付清单：文件、规格与版本记录](../delivery-manifest-template/)。

## 失败案例与排查

- 音高偏高或偏低：核对导出与目标工程的采样率，避免多次重采样。
- 每圈咔一声：把循环点移到整数采样，并检查淡入淡出。
- 切场景时音量跳：按整组统一响度，不要逐条归一化。
- 镲和齿音发闷：统计转换次数，尽量一次性按目标采样率导出。
- 随机容器听起来重复：检查变体数量与切换规则，再复听。
- 状态切换后尾音残留：测试中断后重启，清理长尾与循环尾巴。
- 团队找不到文件：按固定字段顺序重命名，并附清单。

## 练习与验收标准

取一组四条虚拟循环素材，写一份交付表并在中间件里试听。验收标准是：采样率、位深与声道数写明且与工程一致；循环点落在整数采样并标注 BPM 与拍号；响度按整组统一而非逐条归一化；命名字段顺序固定；状态切换与中断重启都测过；目标设备上复听过；每条不通过都有具体退回原因；结论区分官方声明、编辑实测与编辑推断并写明核验日期。做到这些，交付才算完成，而不是把文件发出去等对方发现。
:::

::: en
Music can sound fine in the DAW and change once it reaches the engine: a wrong sample rate shifts pitch, a loop point a few samples off clicks on every pass, loudness never unified jumps at a scene change, and chaotic naming means nobody can find the file. This page turns those items into a checklist. Middleware documents are official statements, the running tests here are editorial tests, and project-specific trade-offs are editorial inference; verification date 2026-11-28, with no permanent promise.

## The problem: sounding good is not engine-ready

An engine plays by sample, not by bar. A loop whose length is not a whole number of samples leaves a click at the seam; one resampling pass changes the top end; normalising every loop individually erases the balance between layers. Rework usually lands on the last day because these faults are inaudible in linear DAW playback.

## Prerequisites and learning goals

You need audio exports and a way to audition a set of files in middleware or an engine. By the end you should be able to lock sample rate, bit depth and channels; place loop points on whole samples; normalise loudness across a whole set; and review on the target device with written return conditions.

## Four technical lines

| Line | What to check | Common problem |
|---|---|---|
| Sample rate and bit depth | Export matches the target project | 44.1 kHz into 48 kHz converted once |
| Loop points | Whole samples, BPM and meter in the file | A few samples off clicks every pass |
| Loudness | One target across the whole set | Per-file normalisation destroys layer balance |
| Naming | Project, category, name, variant, version | Inconsistent fields make files hard to find |

Tempo, meter and loop points in the file header decide how the engine reads the audio. The same file may differ by a sample or two between platforms, so the loop drifts. Resampling damages cymbals and sibilance first, so count the conversions and write them into delivery notes; check exact specifications against your engine and platform requirements.

## Executable steps: the delivery order

1. Lock sample rate, bit depth and channel count before delivery and write them down, matching the engine project.
2. Place loop points on whole samples and state BPM and meter in the file.
3. Normalise loudness against one target for the whole set rather than file by file, preserving layer relationships.
4. Name files with a fixed field order: project, category, name, variant, version.
5. After importing into middleware, audition every file and check loops, fades and random container behaviour.
6. Test state changes: enter, exit, interrupt and restart, with no leftover tails.
7. Listen on the target device; a phone speaker and headphones are far apart.
8. Leave a day for checks and write return conditions, following the [Delivery Manifest Template](../delivery-manifest-template/).

## Diagram: delivery and acceptance flow

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a delivery table for a loop set

The following is a fictional teaching project; the values are examples and describe no engine's actual specification.

| File | Sample rate | Loop point | Loudness | Verdict |
|---|---|---|---|---|
| loop_amb_01_v03 | 48 kHz / 24 bit | Whole samples, BPM 90 | Set -18 LUFS | Pass |
| loop_amb_02_v03 | 48 kHz / 24 bit | 3 samples off | Set -18 LUFS | Return: fix loop |
| loop_perc_01_v03 | 44.1 kHz | Whole samples, BPM 90 | Per-file -18 LUFS | Return: resample and unify |
| loop_perc_02_v03 | 48 kHz / 24 bit | Whole samples, BPM 90 | Set -18 LUFS | Pass |

Two of four pass and two return. The second needs a seam repair; the third breaks both the sample-rate and loudness lines. Both were caught before the build instead of on release day. See the [Delivery Manifest Template](../delivery-manifest-template/) for specifications and version records.

## Failure cases and troubleshooting

- Pitch shifted up or down: check export versus target sample rate and avoid repeated resampling.
- A click every pass: move the loop point to a whole sample and review fades.
- Level jumps at a scene change: normalise across the set, not file by file.
- Muffled cymbals and sibilance: count conversions and export once at the target rate.
- Random container sounds repetitive: check variant count and switching rules, then audition again.
- Tails remain after a state change: test interrupt and restart, and clean long fades and loop tails.
- Nobody can find a file: rename with fixed field order and attach a manifest.

## Exercise and acceptance criteria

Take a fictional set of four loops, write a delivery table and audition them in middleware. Pass when sample rate, bit depth and channels are stated and match the project; loop points sit on whole samples with BPM and meter; loudness is unified across the set rather than per file; naming fields follow one order; state changes and interrupt-restart were tested; the target device was checked; every failure has a concrete return reason; and the conclusion distinguishes official statement, editorial test and editorial inference with a verification date. Then the delivery is finished, not merely sent.
:::
