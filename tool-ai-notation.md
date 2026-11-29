---
id: "tool-ai-notation"
site: "ai"
cat: "J"
title: "记谱与音频转谱"
title_en: "Notation and Audio-to-Score"
summary: "把演奏或录音变成可编辑的谱面，省下打谱时间，校订仍要逐小节过。"
summary_en: "Turning a performance into an editable score saves engraving time, but proofreading still happens bar by bar."
level: "core"
tags: ["记谱", "转谱", "制谱", "校订"]
tags_en: ["notation", "transcription", "engraving", "proofreading"]
alias: ["音频转谱", "AI 记谱"]
order: 3
links: ["[[glossary:score]]", "[[glossary:ornaments]]", "[[glossary:midi-protocol]]"]
tool_kind: "notation"
tool_vendor: "记谱软件厂商"
tool_form: "桌面应用"
tool_platforms: ["macOS", "Windows"]
tool_price: "买断"
tool_jobs: ["记谱", "编曲", "交付"]
tool_verified: "2026-11-29"
instances: []
sources:
  - https://basicpitch.spotify.com/about?wptouch_preview_theme=enabled
  - https://www.engineering.atspotify.com/2022/6/meet-basic-pitch
updated: "2026-11-28"
example_mode: "references"
example_basis: "音频转谱应检查检测出的音高、起音与音符，再与原录音逐段校订；播放原曲不能证明自动声部分配、节奏记谱或导出结果准确。"
---

::: zh
记谱与转谱工具能把演奏或录音变成可编辑的谱面，省下打谱时间，校订仍要逐小节过。本页不把播放原曲当作转谱准确的证据，而是用音高检测步骤、校订清单与自绘流程图来判断结果是否可用。

## 问题与适用边界
它能把独奏录音转成可编辑音符，让改动发生在谱面而不是再弹一遍；能把 MIDI 整理成有调号、连音线、可打印的谱子；能把总谱拆成分谱并检查音域与换页；也能给即兴或民歌记谱，留住旋律骨架。转出来的谱子很少能直接打印，逐小节对照录音的时间常被低估。

| 场景 | 转谱适合度 | 主要风险 |
|---|---|---|
| 单声部旋律 | 高 | 装饰音时值偏离 |
| 钢琴双手 | 中 | 左右手混在一起 |
| 四重奏 | 低 | 声部被记成两条 |
| 自由速度演奏 | 低 | 需先做 tempo map |
| 出版级谱面 | 低 | 仍需人工排版 |

## 读者前提与学习目标
前提：你有原始录音、一个能显示音高与时间的编辑器，以及记谱软件。学完后你应能为录音建立 tempo map；检查声部拆分是否正确；逐小节对照原音校订；判断哪些段落值得自动转、哪些直接手打。Basic Pitch 等开源方案的说明以官方页面为准，不写永久承诺。

## 可执行步骤
1. 准备音频：质量差时先降噪与分离，再转谱。
2. 建 tempo map：自由速度、渐慢先标出速度变化。
3. 转谱：导出 MusicXML 或 MIDI，保留置信度标记。
4. 查声部：低置信处回听，修正声部分配。
5. 补记谱习惯：弓法、指法、换气、移调乐器与反复记号人工补。
6. 校订：逐小节对照录音，修正时值、连音线与临时记号。
7. 排版：进入 Dorico、Sibelius 或 MuseScore 做出版级排版。

## 图示：按任务找工具

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例
一段两分钟钢琴独奏转谱后，系统把左手伴奏与右手旋律混成一个声部；建立 tempo map 并手工拆分后，逐小节校订出七处装饰音时值偏差，最后在记谱软件中补上踏板线与指法，才达到排练可用。

## 失败案例与排查
- 四重奏被记成两个声部：手工拆分，或改用原始分轨分别转。
- 自由速度与渐慢导致时值偏离：先做 tempo map 再转。
- 装饰音被写成十六分音符：按听觉与风格手动改写为倚音。
- 转出的谱子不能直接打印：预留逐小节校订时间。
- 移调乐器与反复记号缺失：这些不属于音高检测，人工补写。
- 原录音噪音大：先降噪与分离，能显著减少错音。

## 练习与验收标准
选一段六十秒单声部旋律做自动转谱并校订，交付 tempo map、转换后的 MusicXML、校订记录与最终谱面。验收标准是：速度变化已标注；声部分配正确；逐小节对照有记录；装饰音与记谱习惯已人工补；谱面在记谱软件中可打印。相关条目见 [调用成本与配额](../ai-api-cost-map/)。
:::

::: en
Notation and transcription tools turn a performance or recording into an editable score and save engraving time, but proofreading still happens bar by bar. This page does not treat playback of the source as proof of transcription accuracy; it relies on pitch-detection steps, a proofreading checklist and an original diagram to judge whether the result is usable.

## Problem and fit
It can turn a solo recording into editable notes, so revisions happen on the page rather than in another take; tidy played-in MIDI into a score with key signature, slurs and printable layout; extract parts from a full score and check ranges and page turns; and notate an improvisation or folk melody to keep the melodic outline. Outputs are rarely print-ready, and the hours spent checking bar by bar are routinely underestimated.

| Scenario | Transcription fit | Main risk |
|---|---|---|
| Monophonic melody | High | Ornament durations deviate |
| Piano, two hands | Medium | Hands merge into one voice |
| String quartet | Low | Voices reduced to two |
| Rubato performance | Low | Needs a tempo map first |
| Publication-grade score | Low | Still needs human engraving |

## Prerequisites and learning goals
You need the original recording, an editor that shows pitch against time, and notation software. By the end you should be able to build a tempo map for the recording, check whether voices were split correctly, proofread bar by bar against the audio, and decide which passages to automate and which to type. Open-source schemes such as Basic Pitch are described from their official pages, with no permanent promise.

## Executable steps
1. Prepare audio: denoise and separate first if the source is poor.
2. Build a tempo map: mark tempo changes for rubato and ritardando.
3. Transcribe: export MusicXML or MIDI and keep confidence flags.
4. Check voices: replay low-confidence spots and correct the voice assignment.
5. Add notation practice: bowing, fingering, breaths, transposing instruments and repeat signs are added by hand.
6. Proofread: compare bar by bar with the recording and fix durations, slurs and accidentals.
7. Engrave: do publication-grade layout in Dorico, Sibelius or MuseScore.

## Diagram: locate the task before comparing tools

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case
In a two-minute piano solo, the system merges the left-hand accompaniment with the right-hand melody. After building a tempo map and splitting voices by hand, seven ornament-duration errors are found in bar-by-bar proofreading. Pedal lines and fingering are added in the notation software before the score is usable at rehearsal.

## Failure cases and troubleshooting
- A quartet arrives as two voices: split by hand, or transcribe from the original stems separately.
- Rubato and ritardando distort durations: build a tempo map before transcribing.
- An ornament is written as a semiquaver: rewrite it as a grace note by ear and style.
- The score is not print-ready: budget hours for bar-by-bar proofreading.
- Transposing instruments and repeat signs are missing: these are outside pitch detection and must be added.
- A noisy recording causes wrong notes: denoise and separate first for a clear reduction in errors.

## Exercise and acceptance criteria
Transcribe a sixty-second monophonic melody and proofread it. Submit the tempo map, the converted MusicXML, a proofreading record and the final score. Pass when tempo changes are marked, voice assignment is correct, a bar-by-bar comparison exists, ornaments and notation practice were added by hand, and the score prints from notation software. See [API cost and quotas](../ai-api-cost-map/).
:::
