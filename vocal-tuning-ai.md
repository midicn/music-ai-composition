---
id: "vocal-tuning-ai"
site: "ai"
cat: "E"
title: "人声修音"
title_en: "Tuning Vocals"
summary: "修音修的是音高与时间，修过头先丢颤音，再丢人味"
summary_en: "Tuning corrects pitch and timing; overdone, it removes vibrato first and humanity second."
level: "core"
tags: ["修音", "音高", "颤音", "时间"]
tags_en: ["tuning", "pitch", "vibrato", "timing"]
alias: ["修音", "音准修正", "pitch correction"]
order: 3
links: ["[[glossary:pitch]]", "[[glossary:vibrato]]", "[[instrument:auto-tune]]"]
instances: []
sources:
  - https://helpcenter.celemony.com/M5/doc/melodyneAssistant5/en/M5tour_QuickStart_assistant?env=live
  - https://sv1.docs.dreamtonics.com/en/synthv/advanced-usage/note-properties
updated: "2026-11-28"
example_mode: "references"
example_basis: "人声修音要比较同一录音的音高、音高过渡和时序变化，并观察编辑参数；普通歌声播放不能证明修音幅度合理或共振峰得到保留。"
---

::: zh
修音的目的不是把每个音钉在格子上，而是让音高和时间回到该在的位置。人声的音高是连续的，颤音、滑音、辅音前的上滑都是表达的一部分。修过头先失去颤音，再失去情绪，最后连字都变得一样重。本页以同一录音的音高曲线和编辑参数为判断依据，不把普通歌声播放当成证据：听感无法证明修音幅度合理，也看不出共振峰是否保留。

## 问题：难在哪

修音师的工作有一半是判断哪些音不该动。音高修正比较每个音与目标音高的偏差，再决定移动多少；时间修正对齐音节起点。颤音大约是每秒五到七次的调制，如果修正窗口比一个颤音周期还短，算法会把波峰和波谷当成两次跑调，一路压平。滑音同理，修得越快越容易变成阶梯。共振峰不随音高移动，移调过度会改变元音。

## 读者前提与学习目标

前提：你能导出音高曲线，设置修正速度与容差，并能做干声 A/B。学完后你应能做到四件事：先修时间再修音高；设置保留滑音的速度；给长音留自然漂移；对生成人声按曲线逐音处理而不是整段套用。

## 机制与判断标准

生成人声的音高曲线通常更规整，反而更容易被修成一条直线。同一条唱段应分三段处理：主歌轻、副歌中等、尾句最轻。每次改完都要和干声 A/B，注意齿音、换气和辅音有没有被一起拉平。

| 观察对象 | 判断依据 | 合格条件 |
|---|---|---|
| 颤音 | 每秒五到七次调制 | 波峰波谷仍在 |
| 滑音 | 音高过渡曲线 | 没有被切成阶梯 |
| 长音漂移 | 十到二十音分容差 | 未被归零 |
| 元音 | 共振峰位置 | 移调后未改变 |
| 时序 | 音节起点对齐 | 无重复劳动 |

## 可执行步骤

1. 先修时间再修音高，顺序反了会重复劳动。
2. 把修正速度放慢到三十到五十毫秒，让滑音得以保留。
3. 长音允许十到二十音分的自然漂移，不要归零。
4. 同一唱段分三段：主歌轻、副歌中等、尾句最轻，并记录每段参数。
5. 对生成人声先把音高曲线导成 MIDI 看一眼，再决定修哪几个音，别整段套用。
6. 把处理前后的音高曲线截图留档，便于回头比较。
7. 每次改完和干声 A/B，注意齿音、换气与辅音是否被拉平。
8. 导出前把参数、曲线截图和 A/B 结论一起归档，方法见[可复现](../reproducibility/)。

## 图示：先看清输入是哪条歌声路线

```image
{"src":"assets/images/vocaloid-family-map.svg","alt":"语音驱动克隆、歌声库角色和通用文本到歌声三列分别比较输入、可控性、署名、风险与适用场景，底部提示混用路线也要分别记录授权。","alt_en":"Speech-driven cloning, voicebank characters and general text-to-singing are compared by input, control, credit, risk and fit, with a note to record rights for every route used.","caption":"自绘示意图：先看输入是什么，再决定用哪条歌声路线。","caption_en":"Original diagram: identify the input before choosing a voice-synthesis route.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一段生成人声的三段修法

一段四十八秒生成人声被分为主歌、副歌和尾句三段处理，每段用不同的修正速度与容差。

| 段落 | 修正速度 | 容差 | 结果 |
|---|---|---|---|
| 主歌 | 50 ms | 20 音分 | 颤音保留 |
| 副歌 | 40 ms | 15 音分 | 音高稳定，滑音未断 |
| 尾句 | 50 ms | 20 音分 | 语气自然 |
| 全段套用测试 | 10 ms | 0 音分 | 颤音被压平，弃用 |
| 元音检查 | 不移调 | 不适用 | 共振峰未改变 |

结论是逐段参数优于全段统一设置；快速零容差虽然"准"，却把人味一起修掉。相关做法见[保留人味](../preserving-human-expression/)。

## 失败案例与排查

- 颤音被压平：把修正速度放慢到一个颤音周期以上，保留波峰波谷。
- 滑音变阶梯：增大修正窗口，降低修正速度。
- 元音变了：检查是否移调过度，共振峰不随音高移动。
- 齿音和换气被拉平：改完与干声 A/B，局部恢复而不是整段重修。
- 生成人声修成直线：先导出曲线逐音判断，不整段套用默认参数。
- 先修音高再修时间：重做顺序，避免同一音节被修两次。

## 练习与验收标准

选一条三十到六十秒的人声，先修时间再修音高，分三段设置参数，并把一条生成人声按曲线逐音处理。交付处理前后曲线截图、参数记录和干声 A/B 结论。验收标准是：时间先于音高；修正速度在三十到五十毫秒；长音保留十到二十音分漂移；颤音与滑音在曲线上可见；元音未改变；每段参数有记录；A/B 已做。做到这些，修音才是把音高放回该在的位置，而不是把人声变成一条直线。
:::

::: en
Tuning is not meant to nail every note to a grid. It puts pitch and timing back where they belong. A voice moves continuously; vibrato, portamento and the slide into a consonant are part of the expression. Correct too hard and vibrato goes first, then emotion, and finally every syllable weighs the same. This page judges against the pitch curve and editing parameters of the same recording, and uses no ordinary playback as evidence: listening cannot prove the correction amount is reasonable or that formants survived.

## The problem: where it gets hard

Half of a tuning engineer's job is deciding which notes not to touch. Pitch correction compares each note with a target and decides how far to move it; timing correction aligns syllable onsets. Vibrato is a modulation of roughly five to seven cycles per second. If the correction window is shorter than one vibrato cycle, the algorithm reads each peak and trough as a separate error and flattens the whole thing. Portamento behaves the same way: the faster the correction, the more it turns into steps. Formants do not move with pitch, so excessive transposition changes vowels.

## Prerequisites and learning goals

You need to export a pitch curve, set correction speed and tolerance, and run a dry A/B. By the end you should be able to fix timing before pitch; set a speed that preserves slides; leave natural drift on long notes; and treat a generated vocal note by note from its curve instead of applying one setting to the whole take.

## Mechanism and acceptance criteria

Generated vocals often arrive with a tidier pitch curve, which makes them easier to iron into a straight line. Process a take in three passes: light on the verse, medium on the chorus, lightest on the last line. Compare with the dry signal after every change, watching sibilance, breath and consonants.

| Object | Basis | Pass condition |
|---|---|---|
| Vibrato | Five to seven cycles per second | Peaks and troughs still present |
| Portamento | Pitch-transition curve | Not cut into steps |
| Long-note drift | 10 to 20 cent tolerance | Not forced to zero |
| Vowels | Formant position | Unchanged after transposition |
| Timing | Syllable onsets aligned | No duplicated work |

## Executable steps

1. Fix timing before pitch; the reverse order means doing the work twice.
2. Slow the correction to thirty or fifty milliseconds so slides survive.
3. Allow ten to twenty cents of natural drift on long notes instead of forcing zero.
4. Process a take in three passes: light on the verse, medium on the chorus, lightest on the last line, recording each pass's settings.
5. For a generated vocal, export its pitch curve as MIDI first and choose the notes to fix rather than treating the whole take.
6. Screenshot the pitch curve before and after for later comparison.
7. Compare with the dry signal after every change, watching sibilance, breath and consonants.
8. Archive settings, curve screenshots and A/B conclusions before export; see [reproducibility](../reproducibility/).

## Diagram: identify the input before choosing a voice route

```image
{"src":"assets/images/vocaloid-family-map.svg","alt":"语音驱动克隆、歌声库角色和通用文本到歌声三列分别比较输入、可控性、署名、风险与适用场景，底部提示混用路线也要分别记录授权。","alt_en":"Speech-driven cloning, voicebank characters and general text-to-singing are compared by input, control, credit, risk and fit, with a note to record rights for every route used.","caption":"自绘示意图：先看输入是什么，再决定用哪条歌声路线。","caption_en":"Original diagram: identify the input before choosing a voice-synthesis route.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: three-pass tuning of a generated vocal

A forty-eight-second generated vocal was processed in verse, chorus and final-line passes, each with its own speed and tolerance.

| Section | Speed | Tolerance | Result |
|---|---|---|---|
| Verse | 50 ms | 20 cents | Vibrato preserved |
| Chorus | 40 ms | 15 cents | Stable pitch, slides intact |
| Last line | 50 ms | 20 cents | Natural delivery |
| Whole-take test | 10 ms | 0 cents | Vibrato flattened, discarded |
| Vowel check | No transpose | N/A | Formants unchanged |

Per-section settings beat one global setting; fast zero-tolerance correction is accurate but removes the humanity. Related practice is covered in [preserving human expression](../preserving-human-expression/).

## Failure cases and troubleshooting

- Vibrato flattened: slow the correction beyond one vibrato cycle and keep peaks and troughs.
- Portamento turns into steps: widen the window and reduce correction speed.
- Vowels changed: check for excessive transposition; formants do not follow pitch.
- Sibilance and breath flattened: compare with the dry signal and restore locally instead of redoing the whole take.
- Generated vocal ironed straight: export the curve and judge note by note instead of applying defaults.
- Pitch fixed before timing: redo in the correct order so a syllable is not corrected twice.

## Exercise and acceptance criteria

Take a thirty-to-sixty-second vocal, fix timing before pitch, set parameters in three passes and treat one generated vocal note by note from its curve. Submit before and after curve screenshots, the parameter record and a dry A/B conclusion. Pass when timing precedes pitch; correction speed is thirty to fifty milliseconds; long notes keep ten to twenty cents of drift; vibrato and slides are visible in the curve; vowels are unchanged; each pass has a record; and A/B was performed. Then tuning puts pitch back where it belongs instead of turning a voice into a straight line.
:::
