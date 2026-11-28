---
id: "hybrid-human-ai-performance"
site: "ai"
cat: "E"
title: "人机混合演奏"
title_en: "Hybrid Human and AI Performance"
summary: "真人加生成声部，先定谁定拍，再用速度图对齐时间。"
summary_en: "With a human performance plus generated parts, decide who owns the beat, then align time with a tempo map."
level: "core"
tags: ["人机协作", "时间", "律动", "演奏"]
tags_en: ["human and AI", "timing", "groove", "performance"]
alias: ["混合演奏", "人机合奏", "hybrid performance"]
order: 9
links: ["[[glossary:rubato]]", "[[glossary:tempo]]", "[[glossary:dynamics]]"]
instances: []
sources:
  - https://www.ableton.com/en/manual/audio-clips-tempo-and-warping/
  - https://www.ableton.com/en/manual/editing-midi/
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论真人演奏与生成声部的时间衔接，需要核对实际速度图、音符与演奏录音；固定播放某条 MIDI 无法证明跟随演奏或同步成功，因此用可复算的操作步骤与自绘图说明，不以曲目试听或合成音作证据。"
---

::: zh
真人演奏加生成声部，最容易散架的不是音色，是时间。真人会提前、会拖、会在乐句末尾呼吸，生成部分如果锁死 BPM，两条时间线就会互相拉扯。听众说不清哪里不对，只觉得「不在一起」。本页不提供曲目试听，而是用速度图、对齐步骤与自绘流程给出可核查的依据。

## 哪里不对

问题先出现在时间，不在音色。独奏者提前十到三十毫秒进拍，生成声部按网格准点进入，听起来就像被拽住；到了乐句尾部，真人呼吸留出空隙，生成声部照常走完，合奏随即散开。这种不一致在耳机里更明显，在小喇叭上反而被掩盖。判断要落到每一拍的实际位置，而不是「感觉有点紧」。

## 读者前提与学习目标

前提：你能录一条不带节拍器的真人参考，能从录音提取速度图，并在 DAW 里把生成声部对齐到该图。学完后你应能做到四件事：明确谁定拍、谁跟随；从参考演奏提取可用的速度图；按先重音后音符的顺序对齐；把失败归到时间基准、呼吸、电平或空间中的一类。

## 为什么会这样

合奏的时间基准有两种。一种是独奏者定拍，其他人跟随，速度随乐句伸缩；另一种是节奏声部定拍，独奏在上面自由。生成部分必须明确属于哪一种。让它同时跟拍又跟表情是做不到的，只能选一个，再用速度图把另一部分补上。速度图记录每一拍的实际位置，比固定 BPM 更接近真人的时间。速度图不必精确到每一毫秒，但段与段之间的伸缩要留住；相关速度漂移处理见[速度漂移修复](../tempo-drift-fix/)。

## 可执行步骤

1. 让真人先录一版不带节拍器的参考，不用点击轨。
2. 从录音提取速度图，标出乐句起落处，不必逐毫秒校正。
3. 明确谁定拍：若独奏定拍，生成声部跟随速度图；若节奏定拍，独奏保持自由。
4. 生成声部按速度图走，不用固定 BPM。
5. 先对齐重音，再对齐音符起点，顺序反了会越调越乱。
6. 保留真人十到三十毫秒的提前与延后，不要量化到网格。
7. 生成声部音量低三到六分贝，加同样的房间声，放进同一个混响；分轨问题先回到源头，见[分轨级编辑](../stem-level-editing/)。
8. 检查乐句呼吸是否同步，尤其段尾和转句，最后由演奏者听一遍。

## 图示：从速度图到合奏复核

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一次跟随演奏的对齐

一段六十秒的器乐独奏，参考演奏在 0:18 处把速度从 92 放到 86 BPM，在 0:40 回到 96。生成声部按速度图走，而不是锁在 92。对齐结果记录如下，数值为教学示例，实际以你的工程为准。

| 时间点 | 真人参考 | 生成声部（对齐前） | 生成声部（对齐后） |
|---|---|---|---|
| 0:00–0:18 | 92 BPM，提前约 15 毫秒 | 锁 92，准点进入 | 跟随图，保留 15 毫秒提前 |
| 0:18–0:40 | 渐慢到 86，句尾留呼吸 | 仍为 92，抢进句尾 | 对齐渐慢，留出呼吸 |
| 0:40–1:00 | 回到 96，起音偏后 20 毫秒 | 准点进入 | 跟随图，保留 20 毫秒延后 |

工具能力按三类记录：官方声明取自 DAW 与生成工具文档，编辑实测取自本机按本页步骤复现的对齐结果，编辑推断仅作流程建议。版本、价格、许可与隐私条款按 2026-11-28 核对，不写永久承诺。

## 失败案例与排查

- 听起来像被拖着走：生成声部锁了固定 BPM，改按速度图走。
- 句尾总抢进：没保留呼吸空隙，重做速度图并留段尾伸缩。
- 越对越乱：先改了音符起点再改重音，回到上一版，按先重音后音符重来。
- 合奏响度忽大忽小：生成声部没降三到六分贝，或混响不同，统一房间声。
- 耳机里不对、外放听不出：这是正常现象，验收以耳机为准。
- 用压缩或延迟掩盖：问题在时间基准，应回到源头重做，不靠效果器救。

## 练习与验收标准

录一条三十到六十秒、不带节拍器的独奏，提取速度图，让生成声部跟随，交付参考录音、速度图、对齐前后对照与演奏者试听结论。验收标准是：明确写出谁定拍；速度图保留段落伸缩；先重音后音符对齐；真人十到三十毫秒的提前与延后被保留；生成声部低三到六分贝且共用同一混响；演奏者没有「被拖着走」的感觉；没有用压缩或延迟掩盖时间错误。做到这些，合奏才真的在一起。
:::

::: en
When a human performance meets generated parts, the first thing to fall apart is rarely tone. It is time. Players push, drag and breathe at the end of phrases. If the generated part is locked to a fixed BPM, two timelines pull against each other. Listeners cannot name the fault; they just say it does not sit together. This page offers no track audition. It uses a tempo map, alignment steps and an original diagram as checkable evidence.

## What is off

The problem is temporal, not tonal. A soloist enters ten to thirty milliseconds early while the generated part arrives on the grid, and the whole thing feels restrained. At the end of a phrase the player breathes and leaves a gap, but the generated part plays through, and the ensemble comes apart. The mismatch is easier to hear on headphones than on a small speaker. Judge it by where each beat actually falls, not by a vague sense of tightness.

## Prerequisites and learning goals

You need a click-free human reference take, a way to extract a tempo map from it, and a DAW to align the generated part to that map. By the end you should be able to state who sets the pace and who follows; extract a usable tempo map from the reference; align accents before note onsets; and classify a failure as a time-base, breath, level or space problem.

## Why it happens

Ensemble timing follows one of two models. Either the soloist sets the pace and everyone follows, with tempo flexing by phrase, or the rhythm section holds the beat and the soloist floats above it. A generated part must belong clearly to one model. It cannot track the beat and the expression at the same time; choose one and supply the other through a tempo map. A tempo map records where each beat actually falls, which is closer to human time than a single BPM value. It need not be millisecond-accurate, but the stretch between sections must survive; see also [tempo drift fix](../tempo-drift-fix/).

## Executable steps

1. Record the player first without a click track.
2. Extract a tempo map from the take, marking phrase starts and ends; do not correct every millisecond.
3. Decide who sets the pace: if the soloist does, the generated part follows the map; if the rhythm section does, the soloist stays free.
4. Drive the generated part from the map, not from a fixed tempo.
5. Align accents first and note onsets second; reversing the order creates chaos.
6. Keep the player's ten to thirty milliseconds of push and drag instead of quantising to the grid.
7. Set the generated part three to six decibels lower, give it the same room sound and place both in one reverb; take stem problems back to the source, see [stem-level editing](../stem-level-editing/).
8. Check that breaths line up, especially at section ends and turns, then have the player listen once through.

## Diagram: from tempo map to ensemble check

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: aligning a following part

A sixty-second instrumental solo slows from 92 to 86 BPM at 0:18 and returns to 96 at 0:40. The generated part follows the map rather than staying locked at 92. The results below are teaching examples; your own session is the authority.

| Time | Human reference | Generated part, before | Generated part, after |
|---|---|---|---|
| 0:00–0:18 | 92 BPM, about 15 ms early | Locked at 92, on the grid | Follows the map, keeps 15 ms push |
| 0:18–0:40 | Easing to 86, breath at the phrase end | Still 92, rushing the tail | Follows the easing, leaves the breath |
| 0:40–1:00 | Back to 96, onset about 20 ms late | On the grid | Follows the map, keeps 20 ms drag |

Record tool capability in three categories: official statements come from DAW and tool documentation, editorial tests come from reproducing the steps on this machine, and editorial inferences are workflow suggestions only. Versions, prices, licences and privacy terms were checked on 2026-11-28; no permanent claim is made.

## Failure cases and troubleshooting

- It feels dragged: the generated part is locked to a fixed BPM; drive it from the tempo map.
- The phrase end is always rushed: the breath was not preserved; redo the map and keep the section-end stretch.
- Each fix makes it worse: note onsets were moved before accents; return to the last version and align accents first.
- The ensemble level surges: the generated part was not lowered three to six decibels, or the rooms differ; use one reverb.
- Wrong on headphones, fine on a speaker: expected; check on headphones.
- Compression or delay used to hide it: the fault is in the time base; go back to the source instead of rescuing with effects.

## Exercise and acceptance criteria

Record a thirty-to-sixty-second click-free solo, extract a tempo map, and make the generated part follow it. Submit the reference take, the map, a before-and-after alignment and the player's listening verdict. Pass when you state who sets the pace; the map preserves section-level stretch; accents precede note onsets; ten to thirty milliseconds of push and drag survive; the generated part sits three to six decibels lower in one shared reverb; the player never feels dragged; and no compression or delay hides a timing error. Then the ensemble really sits together.
:::
