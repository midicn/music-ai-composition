---
id: "project-midi-arrangement"
site: "ai"
cat: "C"
title: "MIDI 编曲交付"
title_en: "Delivering a MIDI Arrangement"
summary: "把六十四小节编曲做成可编辑可复核的交付包"
summary_en: "Deliver a 64-bar MIDI arrangement as an editable, reproducible package."
level: "core"
tags: ["MIDI", "编曲", "结构", "交付"]
tags_en: ["MIDI", "arrangement", "structure", "delivery"]
alias: ["MIDI 交付", "编曲工程", "MIDI arrangement"]
order: 314
tool_kind: "guide"
tool_vendor: "—"
tool_form: "案例"
tool_platforms: ["通用"]
tool_price: "不适用"
tool_jobs: ["编曲", "结构控制", "文件交付"]
tool_verified: "2026-11-29"
links: ["[[glossary:midi-protocol]]", "[[glossary:velocity]]", "[[glossary:tempo]]", "[[glossary:daw]]"]
instances: []
sources:
  - https://www.midi.org/specifications/midi-1-0-detailed-specification/
  - https://www.ableton.com/en/manual/editing-midi/
  - https://www.music21.org/music21docs/
updated: "2026-11-29"
example_mode: "references"
example_basis: "本页以 MIDI 规范、DAW 编辑手册与结构控制流程为依据，交付物是可重开的工程与可核对的小节、轨道、接缝记录，不靠曲目试听证明编曲成立。"
---

::: zh
MIDI 编曲交付的失败通常不是旋律不好，而是对方打开工程后发现只剩一条合并轨道、速度对不上、接缝处挂着长音。本页把一个六十四小节的编曲做成完整项目：先冻结数值，再画段落地图，逐轨写入并查接缝，最后打包成别人能重开、能编辑、能复核的四件套。

另外两条项目型案例见[候选验收闸门](../project-evaluation-gate/)与[提示词版本管理](../project-prompt-versioning/)。

## 项目需求与交付物

客户要一段可继续编辑的编曲工程，而不是一条只能听的成品。需求冻结为六十四小节、120 BPM、4/4 拍、A 小调，段落顺序为前奏、主歌、预副歌、副歌、间奏、尾奏。交付物共四件加一份校验值：SMF 格式 1 的 MIDI 文件、目标 DAW 的工程、一张段落与轨道对照表、一份写明音色映射与版本的 readme。

## 输入清单与读者前提

输入包括一份冻结的需求单、一份段落地图、五条轨道的分工说明（鼓组、贝斯、和声键盘、铺底、主旋律）、一个目标 DAW 与 GM 音色映射表。前提是你能在 DAW 里建立多轨 MIDI 工程、设置速度与拍号，并能逐条轨道查看音符的起止。学完后你应能：把总小节数拆成互不重叠的段落；按能量曲线安排进入点；写入五条轨道而不合并；定位五处接缝的问题；交出能在第三方 DAW 里重开的工程包。

## 约束、工具与权利边界

速度、拍号与调性是全局量，写入前先冻结，改动一律另起版本。MIDI 只记录事件，不保证音色在不同 DAW 里一致，所以必须附 GM 音色映射与工程版本说明。微时序与力度的数值只作示意，最终靠听感确认，不把偏移量当成通用规则。引用的旋律动机、采样或参考曲若来自第三方，要在 readme 写明来源与授权状态；参考不是许可，来源未知就待确认，不写进交付版本。

## 可执行流程

1. 冻结需求：64 小节、120 BPM、4/4、A 小调、SMF 格式 1、目标 DAW 版本。
2. 画段落地图：按 8、16、8、16、8、8 分配小节，总和必须回到 64，并写进入点与能量 1、2、3、4、3、1。
3. 建五条轨道，逐轨指定通道与 GM 音色，轨道名用段落可读的命名，不靠编号猜测。
4. 在 4/4 网格上写鼓组，重音落在第 1 与第 3 拍，微移只作示意并最终听感确认。
5. 按段落写和声与贝斯：每八小节一个和声句，贝斯走根音与五音，句尾不跨段拖音。
6. 写主旋律与铺底，八小节一句，句尾留换气空隙，避免孤立音符。
7. 逐段检查五处接缝，即第 8/9、24/25、32/33、48/49、56/57 小节之间，核对尾音释放、能量台阶、音色连续与无挂起音符。
8. 导出 SMF 格式 1，附轨道对照表、readme 与校验值，轨道名与通道随文件保留。
9. 交给第三方在目标 DAW 里打开，核对 64 小节、六段、五轨、无长鸣，并记录打开时的报错。

## 图示：六十四小节结构控制

```image
{"src":"assets/images/structure-control.svg","alt":"六十四小节示例用段落和小节安排前奏、主歌、预副歌、副歌、间奏和尾奏，标出各段进入点与能量曲线，并检查接缝处的尾音、情绪和音色。","alt_en":"A sixty-four-bar example maps intro, verse, pre-chorus, chorus, bridge and outro, marking section entrances and an energy curve while checking tails, mood and timbre at each seam.","caption":"自绘示意图：结构控制不仅写段落，还要写清段落之间如何进入与过渡。","caption_en":"Original diagram: structure control defines not only sections but also how each section enters and transitions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 贯穿案例：六十四小节的数字账

需求写 64 小节、120 BPM、4/4，每小节 4 拍共 256 拍；120 BPM 下每拍 0.5 秒，总时长 128 秒，也就是 2 分 08 秒。段落分配为前奏 8 小节（1 至 8）、主歌 16 小节（9 至 24）、预副歌 8 小节（25 至 32）、副歌 16 小节（33 至 48）、间奏 8 小节（49 至 56）、尾奏 8 小节（57 至 64），相加 8+16+8+16+8+8=64，没有重叠也没有空档。能量按 1、2、3、4、3、1 排，副歌在第 33 小节全轨进入，是全曲最高点。五条轨道分别是鼓组、贝斯、和声键盘、铺底、主旋律，五处接缝都要单独听。交付包里有四个文件加一份校验值，第三方重开后如果小节数不是 64、轨道数不是 5，就直接退回，不进入听感讨论。

## 段落与轨道对照表

| 段落 | 小节 | 能量 | 进入方式 |
|---|---|---|---|
| 前奏 | 1 至 8 | 1 | 单音色淡入 |
| 主歌 | 9 至 24 | 2 | 第 9 小节鼓组进入 |
| 预副歌 | 25 至 32 | 3 | 第 25 小节贝斯加密 |
| 副歌 | 33 至 48 | 4 | 第 33 小节全轨进入 |
| 间奏 | 49 至 56 | 3 | 第 49 小节减鼓 |
| 尾奏 | 57 至 64 | 1 | 第 57 小节收束 |

五条轨道一一列出通道、GM 音色与命名：鼓组通道 10，贝斯、和声键盘、铺底、主旋律依次占通道 1 至 4。对照表与 readme 里的映射必须逐字一致。

## 失败案例与排查

- 需求未冻结，客户中途把速度从 120 改到 128：速度是全局量，改动另起版本并重算 256 拍与 128 秒，不在旧文件上直接改。
- 导出成格式 0，五条轨道被合并：改导出 SMF 格式 1，保留轨道名与通道分配后重新交付。
- 出现挂起音符，DAW 里长鸣不停：逐轨查每个音符的结束事件，用独奏定位后再导出。
- 接缝尾音拖进下一小节：量化释放并留一个十六分音符空隙，重听第 8/9、24/25、32/33、48/49、56/57 小节。
- 借用了未记录的旋律动机：在 readme 写明来源与授权，或替换为自写动机，不把参考当许可。
- 只发一个 MIDI 文件，没有对照表与 readme：补齐四件套与校验值，写清 GM 音色映射和工程版本，对方才不用猜。

## 练习与第三方复核验收

做一段 64 小节、120 BPM、4/4 的编曲，按六段分配小节、五轨写入、五处接缝检查后打包。交给一位使用目标 DAW 且没参与制作的人，对方只凭交付包要能完成四件事：重开工程、数出 64 小节与六段、说出五条轨道与 GM 音色映射、指出五处接缝各查了什么。验收标准是段落小节相加为 64 且无重叠；速度与拍号写入正确；轨道数为 5 且命名可读；无挂起音符；格式 1 可重开；对照表与 readme 逐字一致；校验值可复核；readme 写明来源与授权状态。对方若需要问你才能完成，交付包就还没通过。
:::

::: en
A MIDI arrangement usually fails not because the melody is weak, but because the recipient opens the session and finds one merged track, a mismatched tempo, or a note hanging across a seam. This page turns a sixty-four-bar arrangement into a complete project: freeze the numbers, draw the section map, write and inspect every track, then package a four-file set that opens, edits and checks on the other side.

Two other project cases are the [candidate acceptance gate](../project-evaluation-gate/) and [prompt versioning](../project-prompt-versioning/).

## Project need and deliverables

The client needs an editable arrangement session, not a rendered track to listen to. The brief is frozen at sixty-four bars, 120 BPM, 4/4, in A minor, with the sections intro, verse, pre-chorus, chorus, bridge and outro. Deliverables are four files plus one checksum: a Standard MIDI File format 1, the target DAW session, a section and track map, and a readme stating the timbre mapping and version.

## Input checklist and prerequisites

Inputs are a frozen brief, a section map, the division of five tracks (drums, bass, harmony keys, pad and lead), a target DAW and a GM timbre map. You need to build a multitrack MIDI session, set tempo and time signature, and inspect note starts and ends track by track. By the end you should split the total bar count into non-overlapping sections, place entrances along an energy curve, write five tracks without merging them, locate the five seams, and ship a session a third party can reopen.

## Constraints, tools and rights boundary

Tempo, time signature and key are global values; freeze them before writing and start a new version for any change. MIDI records events but does not guarantee identical timbres across DAWs, so a GM timbre map and session version must accompany the file. Microtiming and velocity numbers are illustrative only and must be confirmed by listening, never treated as universal rules. If a melodic motif, sample or reference comes from a third party, state its source and rights status in the readme; a reference is not a licence, and an unknown source waits rather than entering the delivery.

## Executable workflow

1. Freeze the brief: 64 bars, 120 BPM, 4/4, A minor, SMF format 1 and target DAW version.
2. Draw the section map: allocate 8, 16, 8, 16, 8 and 8 bars, sum back to 64, and note entrances and energy of 1, 2, 3, 4, 3 and 1.
3. Build five tracks, assign a channel and GM timbre to each, and name tracks in readable terms instead of relying on numbers.
4. Write drums on the 4/4 grid with accents on beats one and three; microtiming is illustrative and confirmed by ear.
5. Write harmony and bass by section: one eight-bar harmonic phrase, bass on roots and fifths, with no tail crossing a section.
6. Write lead and pad in eight-bar phrases, leaving breathing space at phrase ends and no orphan notes.
7. Inspect the five seams between bars 8/9, 24/25, 32/33, 48/49 and 56/57 for tail release, energy step, timbre continuity and no hanging notes.
8. Export SMF format 1 with the track map, readme and checksum, preserving track names and channels.
9. Hand the package to a third party opening it in the target DAW and ask them to verify 64 bars, six sections, five tracks and no sustained notes, recording any open error.

## Diagram: sixty-four-bar structure control

```image
{"src":"assets/images/structure-control.svg","alt":"六十四小节示例用段落和小节安排前奏、主歌、预副歌、副歌、间奏和尾奏，标出各段进入点与能量曲线，并检查接缝处的尾音、情绪和音色。","alt_en":"A sixty-four-bar example maps intro, verse, pre-chorus, chorus, bridge and outro, marking section entrances and an energy curve while checking tails, mood and timbre at each seam.","caption":"自绘示意图：结构控制不仅写段落，还要写清段落之间如何进入与过渡。","caption_en":"Original diagram: structure control defines not only sections but also how each section enters and transitions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: the numbers behind sixty-four bars

The brief states 64 bars, 120 BPM and 4/4. Four beats per bar make 256 beats, and at 120 BPM each beat lasts 0.5 seconds, so the total is 128 seconds, or 2 minutes 8 seconds. Sections are intro bars 1 to 8, verse 9 to 24, pre-chorus 25 to 32, chorus 33 to 48, bridge 49 to 56, and outro 57 to 64; the sum 8+16+8+16+8+8 equals 64 with no overlap or gap. Energy runs 1, 2, 3, 4, 3 and 1, with all tracks entering at bar 33 as the peak. The five tracks are drums, bass, harmony keys, pad and lead, and all five seams get their own listen. The package holds four files plus one checksum; if the third party reopening it finds anything other than 64 bars and five tracks, it goes back without a listening discussion.

## Section and track map

| Section | Bars | Energy | Entrance |
|---|---|---|---|
| Intro | 1 to 8 | 1 | Single timbre fades in |
| Verse | 9 to 24 | 2 | Drums enter at bar 9 |
| Pre-chorus | 25 to 32 | 3 | Bass densifies at bar 25 |
| Chorus | 33 to 48 | 4 | All tracks enter at bar 33 |
| Bridge | 49 to 56 | 3 | Drums thin out at bar 49 |
| Outro | 57 to 64 | 1 | Resolution begins at bar 57 |

The five tracks list channel, GM timbre and name: drums on channel 10, then bass, harmony keys, pad and lead on channels 1 through 4. The map and the readme must match word for word.

## Failure cases and troubleshooting

- The brief was not frozen and the client changes tempo from 120 to 128 midway: tempo is global, so start a new version and recompute 256 beats and 128 seconds instead of editing the old file.
- Format 0 export merges the five tracks: export SMF format 1 and keep track names and channel assignments before delivering again.
- A hanging note sustains in the DAW: check each note's end event track by track and use solo to locate it before export.
- A seam tail runs into the next bar: quantize the release, leave a sixteenth-note gap, and relisten to bars 8/9, 24/25, 32/33, 48/49 and 56/57.
- A borrowed motif has no source record: state source and rights in the readme or replace it with an original motif; a reference is not a licence.
- Only a MIDI file is sent without a map or readme: complete the four-file set and checksum, state the GM timbre map and session version, so the recipient does not have to guess.

## Exercise and third-party acceptance

Write a 64-bar, 120 BPM, 4/4 arrangement, allocate sections, write five tracks, check five seams and package the result. Hand it to someone using the target DAW who did not make it. Using only the package, that person should reopen the session, count 64 bars and six sections, name the five tracks and GM timbres, and say what was checked at each of the five seams. Pass when the section bars sum to 64 without overlap; tempo and time signature are correct; there are five readable track names; no note hangs; format 1 reopens; the map matches the readme word for word; the checksum verifies; and the readme states source and rights status. If that person needs to ask you before completing these steps, the package has not passed.
:::
