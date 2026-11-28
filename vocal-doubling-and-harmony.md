---
id: "vocal-doubling-and-harmony"
site: "ai"
cat: "E"
title: "叠录与和声"
title_en: "Doubling and Harmony"
summary: "叠录让一条人声变厚，堆到第三层就开始相位打架"
summary_en: "Doubling thickens one voice, but a third copy starts fighting itself in phase."
level: "core"
tags: ["叠录", "和声", "相位", "声部"]
tags_en: ["doubling", "harmony", "phase", "voice leading"]
alias: ["叠唱", "人声和声", "vocal stacking"]
order: 4
links: ["[[glossary:doubling]]", "[[glossary:phase-check]]", "[[glossary:voicing]]"]
instances: []
sources:
  - https://www.ableton.com/en/live-manual/12/using-grooves/
  - https://www.ableton.com/en/live-manual/12/live-audio-effect-reference/
updated: "2026-11-28"
example_mode: "references"
example_basis: "叠录与和声需比较真实声部的时间、音高和声道关系，并检查单声道求和；现成音乐播放不能区分真实重唱、复制延迟与生成声部。"
---

::: zh
叠录是把同一条旋律录两遍以上再叠起来，让一条人声更厚或像几个人。它便宜、有效，也最容易做成塑料感。到第三层，问题通常不在唱得准不准，而在相位。本页以真实声部的时间、音高与声道关系为判断依据，不把现成音乐播放当作证据：听录音分不出真实重唱、复制延迟和生成声部。

## 问题：为什么叠录会变薄

两份几乎相同的波形叠在一起，时间差很小时会互相抵消，形成梳状滤波，高频先掉，声音变薄变尖。时间差拉到十五到三十毫秒，人耳才开始听成两个声源。失谐几音分也有帮助，因为共振峰错开后两份声音不再完全重合。真正的难点是让加厚后的结果仍像一条旋律，而不是四条各唱各的。

## 读者前提与学习目标

前提：你能把人声分到左右声道，做单声道求和，并能读出毫秒与音分的数值。学完后你应能做到四件事：区分叠录与和声两种操作；设置延迟与失谐的起始值；用单声道检查判断是否塌缩；为生成声音选一个相近但不同的音色做 double。

## 机制与判断标准

和声堆叠是另一回事，它改变的是音高关系：三度、六度最稳，二度容易和旋律打架，低声部优先写根音与三音。叠录改变的是密度，和声改变的是音高结构，两者不要同时加。每加一层就按单声道听一次，塌了就减一层，而不是加更多层去补。

| 参数 | 起始值 | 要听什么 |
|---|---|---|
| double 延迟 | 10 到 25 毫秒 | 是否从"一个"变成"两个" |
| double 失谐 | 5 到 10 音分 | 共振峰是否错开 |
| double 电平 | 低于主唱 3 到 6 dB | 厚度增加但不抢主唱 |
| 和声音程 | 三度、六度优先 | 有无小二度碰撞 |
| 单声道求和 | 每层都查 | 高频是否塌陷 |

## 可执行步骤

1. 主唱单独居中，不做宽度处理，作为判断的基准。
2. 把 double 分到左右，各做五到十音分失谐和十到二十五毫秒延迟，电平低三到六分贝。
3. 和声先写三度和六度，检查有没有和旋律撞小二度，低声部优先根音与三音。
4. 先决定厚度来自人数还是音色，两者不要同时加。
5. 用生成声音做 double 时，换一个相近但不同的音色，不用同模型同种子跑两遍。
6. 每加一层就按单声道听一次，若高频塌陷就减一层而不是补层。
7. 用整体响度对齐后再 A/B，避免更响的版本看起来更厚。
8. 把各层的音高关系、时延和电平写进工程说明，供返工时复算。

## 图示：先看清输入是哪条歌声路线

```image
{"src":"assets/images/vocaloid-family-map.svg","alt":"语音驱动克隆、歌声库角色和通用文本到歌声三列分别比较输入、可控性、署名、风险与适用场景，底部提示混用路线也要分别记录授权。","alt_en":"Speech-driven cloning, voicebank characters and general text-to-singing are compared by input, control, credit, risk and fit, with a note to record rights for every route used.","caption":"自绘示意图：先看输入是什么，再决定用哪条歌声路线。","caption_en":"Original diagram: identify the input before choosing a voice-synthesis route.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：三层的取舍

一段副歌先做一条主唱，再加两层 double，最后加一条三度和声。团队按单声道逐层检查。

| 层 | 处理 | 单声道结果 | 决定 |
|---|---|---|---|
| 主唱 | 居中，无宽度 | 稳定 | 保留 |
| double L | 延迟 15 ms，失谐 7 分，-4 dB | 高频略薄但可接受 | 保留 |
| double R | 延迟 20 ms，失谐 9 分，-5 dB | 立体声变宽 | 保留 |
| 第三层 double | 同音色再复制 | 高频明显塌陷 | 删除 |
| 三度和声 | 低声部根音与三音 | 无小二度碰撞 | 保留 |

结论是厚度来自两条 double 加一条和声，第三层被删；生成 double 用了不同音色以避免完全重合。声部写法见[和声控制](../harmony-control/)。

## 失败案例与排查

- 三层以后变薄变尖：删掉第三层，不要加更多层去补。
- 单声道一合并就消失：把 double 的延迟拉到十五毫秒以上并增加失谐。
- 听起来像四个人各唱各的：减少层数，主唱居中并压低 double 电平。
- 和声与旋律打架：检查小二度碰撞，改用三度或六度，低声部写根音与三音。
- 生成 double 和原唱完全重合：换相近但不同的音色或模型，不用同种子重跑。
- A/B 偏向更响的版本：先对齐整体响度再判断厚度。

## 练习与验收标准

选一条八小节人声，做一条主唱、两条 double 和一条三度和声，逐层做单声道检查并写一张层次表。交付工程、单声道记录与最终 A/B 结论。验收标准是：主唱居中无宽度；double 有延迟、失谐与电平记录；和声优先三度六度且无小二度碰撞；每加一层都有单声道结果；塌陷层被删除而不是被掩盖；A/B 已做响度对齐。做到这些，你得到的是一条更厚的旋律，而不是一团互相打架的声音。
:::

::: en
Doubling records the same line two or more times and stacks the takes, making one voice thicker or making it sound like several. It is cheap, effective and very easy to turn plastic. By the third layer the problem is rarely the singing; it is phase. This page judges against the timing, pitch and channel relationship of real parts, and uses no finished-music playback as evidence: listening cannot distinguish real retakes, copied delays and generated parts.

## The problem: why doubling thins out

Two nearly identical waveforms summed with a very small offset cancel each other, producing comb filtering: the top end drops first and the sound turns thin and sharp. Once the offset reaches fifteen to thirty milliseconds, the ear begins to hear two sources. A few cents of detuning also helps, because the formants no longer coincide exactly. The harder task is keeping the thickened result sounding like one melody rather than four lines each doing its own thing.

## Prerequisites and learning goals

You need to pan voices left and right, sum to mono and read millisecond and cent values. By the end you should be able to distinguish doubling from harmony; set starting delay and detune values; judge collapse with a mono check; and pick a similar but different timbre for a generated double.

## Mechanism and acceptance criteria

Harmony stacking is a different operation: it changes pitch relationships, where thirds and sixths are stable, seconds tend to collide with the melody, and the lower part favours the root and third. Doubling changes density; harmony changes pitch structure; do not add both at once. Check in mono after every added layer. If it collapses, remove a layer instead of adding more to compensate.

| Parameter | Starting value | What to listen for |
|---|---|---|
| Double delay | 10 to 25 ms | Whether one becomes two |
| Double detune | 5 to 10 cents | Whether formants separate |
| Double level | 3 to 6 dB below lead | Thickness without stealing focus |
| Harmony interval | Thirds and sixths first | Any minor-second collision |
| Mono sum | Every layer | Whether the top end collapses |

## Executable steps

1. Keep the lead centred with no widening; it is the reference for every judgement.
2. Place doubles left and right, each detuned five to ten cents and delayed ten to twenty-five milliseconds, sitting three to six decibels lower.
3. Write harmony in thirds and sixths first, check for minor seconds against the melody, and give the lower part the root and third.
4. Decide whether thickness comes from the number of voices or from timbre, and do not add both at once.
5. For a generated double, choose a similar but different timbre rather than running the same model with the same seed twice.
6. Check in mono after every layer; if the top collapses, remove a layer instead of adding more.
7. Match integrated loudness before A/B so the louder version does not look thicker.
8. Record each layer's pitch relationship, delay and level in the session notes for reproducible rework.

## Diagram: identify the input before choosing a voice route

```image
{"src":"assets/images/vocaloid-family-map.svg","alt":"语音驱动克隆、歌声库角色和通用文本到歌声三列分别比较输入、可控性、署名、风险与适用场景，底部提示混用路线也要分别记录授权。","alt_en":"Speech-driven cloning, voicebank characters and general text-to-singing are compared by input, control, credit, risk and fit, with a note to record rights for every route used.","caption":"自绘示意图：先看输入是什么，再决定用哪条歌声路线。","caption_en":"Original diagram: identify the input before choosing a voice-synthesis route.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: choosing among three layers

A chorus began with one lead, then gained two doubles and a third-above harmony. The team checked mono after each layer.

| Layer | Treatment | Mono result | Decision |
|---|---|---|---|
| Lead | Centred, no width | Stable | Keep |
| Double L | 15 ms delay, 7 cents, -4 dB | Slightly thin top, acceptable | Keep |
| Double R | 20 ms delay, 9 cents, -5 dB | Wider stereo | Keep |
| Third double | Same timbre copied | Top end collapses | Delete |
| Third-above harmony | Lower part root and third | No minor-second collision | Keep |

Thickness came from two doubles plus one harmony; the third double was deleted, and the generated double used a different timbre to avoid complete overlap. Voice-leading practice is covered in [harmony control](../harmony-control/).

## Failure cases and troubleshooting

- Thin and sharp after three layers: delete the third layer instead of adding more.
- The doubles vanish in mono: push delay beyond fifteen milliseconds and increase detune.
- Four lines each doing its own thing: reduce layers, keep the lead centred and lower double levels.
- Harmony collides with melody: check minor seconds, switch to thirds or sixths and give the lower part root and third.
- Generated double overlaps the lead exactly: use a different timbre or model rather than the same seed.
- A/B favours the louder version: match integrated loudness before judging thickness.

## Exercise and acceptance criteria

Take an eight-bar vocal, build one lead, two doubles and a third-above harmony, run a mono check after each layer and write a layer sheet. Submit the session, mono record and final A/B conclusion. Pass when the lead is centred with no width; delays, detune and levels are recorded for doubles; harmony uses thirds and sixths with no minor-second collision; every layer has a mono result; collapsed layers were deleted rather than masked; and A/B was loudness-matched. Then you have one thicker melody, not a set of parts fighting each other.
:::
