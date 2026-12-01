---
id: "tool-soundfont-timbre"
site: "ai"
cat: "A"
level: "core"
order: 214
tags: ["音色", "SoundFont", "MIDI", "工具"]
tags_en: ["timbre", "SoundFont", "MIDI", "tool"]
alias: ["用 SoundFont 选音色", "SF2 音色", "SoundFont for AI MIDI"]
title: "用 SoundFont 给 AI/MIDI 结果选音色"
title_en: "Choosing Timbre with SoundFonts"
summary: "MIDI 只写指令，音色由音源决定；用可核查的音色目录把数据变成能听的结果。"
summary_en: "MIDI carries instructions, not timbre; use a checkable SoundFont catalogue to turn data into sound."
instances: []
sources:
  - https://www.midi.org/specifications/midi-1-0-detailed-specification/
  - https://www.ableton.com/en/manual/editing-midi/
  - https://www.music21.org/music21docs/
updated: "2026-12-01"
example_mode: "references"
example_basis: "本页讲音色选择的工作流程，判据来自 MIDI 规范与可核查的 SoundFont 目录字段，不以曲目试听或合成器示意充当音色适配的证据。"
---

::: zh
AI 生成的一段 MIDI 或分轨，常常听起来"平"，原因不在音符写错，而在音色没选对。MIDI 文件里只有音高、时值、力度和控制信息，真正发出什么声音，由加载它的音源决定。把音色选择当成一道独立的工序，生成结果才有机会从"数据正确"变成"能听"。

## 读者前提与学习目标

```image
{"src":"assets/images/ai-music-tool-map.svg","alt":"从需求、提示、生成、筛选到分轨、编辑、混音和交付的八节点 AI 音乐制作流程。","alt_en":"An eight-stage AI music workflow from brief and prompting through generation, selection, stems, editing, mixing and delivery.","caption":"音色选择是制作链中的一段：先定位任务，再选音源。","caption_en":"Timbre choice is one segment of the chain: locate the task before picking a source.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

前提：手边有一段 MIDI 数据或 AI 生成的符号结果，知道它的用途（Demo、游戏占位、练习曲均可），能在 DAW 或播放器里加载音源。学完能按场景从可核查的音色库里选出合适音色，并说明选择理由，而不是随手加载第一个预设。

## 机制：为什么音色不在 MIDI 里

MIDI 的 Program Change 只是编号，不携带声音本身；同一个编号在不同音源上可以完全不同。所以"这段旋律听起来像钢琴"不是文件属性，而是你选择了钢琴音源的结果。理解这一点，就不会再把音色问题误当成生成质量问题。

## 可执行步骤

1. 写出这段数据的用途与编制需求：几件乐器、是否需要真实感、是否有风格限定。
2. 在音色库里按类别筛选，优先看可再分发、许可清晰的条目，别只看名字好听。
3. 用同一段 MIDI 试三款候选音色，只换音源、不改数据，让差异可归因。
4. 听三件事：音域覆盖是否够、动态层是否自然、与相邻声部是否打架。
5. 记下最终音色、来源、许可、加载参数，随工程一起交付。

## 具体案例

一段 AI 生成的钢琴伴奏 MIDI，在默认合成器上听像练习曲机器：力度被压平、尾音很短。换用一款 Resonance 较宽的钢琴 SoundFont 后，同样的力度数据有了更自然的衰减；再微调力度曲线的映射，才接近可交付的 Demo。整个过程中音符数据没有改，改的是音源与映射。

## 与曲库和音色库的配合

本站的音色库按类别整理可核查的 SoundFont 条目，曲库则提供真实曲目用于对照听感：先用音色库找到候选，再到曲库找同类编制的真实录音作参照。跨站入口见文末链接，不要在正文里复制另一站的清单。

## 失败排查

| 症状 | 先查什么 | 常见根因 |
|---|---|---|
| 换音色后音高不对 | 转调与调号 | 数据本身移调但音源映射不同 |
| 声音薄、没动态 | 力度映射与音源层数 | 只用单层预设 |
| 高低音区音色突变 | 采样分区 | 音源覆盖不足 |
| 交付后对方听着不同 | 加载参数未记录 | 没写音色版本与设置 |
| 许可被质疑 | 音色来源与再分发条款 | 用了不明来源预设 |

## 练习与验收标准

取一段自己的 MIDI，按类别从音色库选三款候选，各导出一段试听并写一句差异说明；最终选定一款，附来源、许可与加载参数。能说清"为什么是这款而不是另外两款"，才算通过。
:::

::: en
A generated MIDI passage often sounds flat not because the notes are wrong but because the timbre is. A MIDI file carries pitch, duration, velocity and controller data; the sound comes from the instrument loaded into it. Treating timbre choice as its own step is what turns a correct data file into something listenable.

## Who this is for and what you will learn

```image
{"src":"assets/images/ai-music-tool-map.svg","alt":"从需求、提示、生成、筛选到分轨、编辑、混音和交付的八节点 AI 音乐制作流程。","alt_en":"An eight-stage AI music workflow from brief and prompting through generation, selection, stems, editing, mixing and delivery.","caption":"音色选择是制作链中的一段：先定位任务，再选音源。","caption_en":"Timbre choice is one segment of the chain: locate the task before picking a source.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

You have a MIDI passage or symbolic result, know its purpose (demo, game placeholder, exercise) and can load an instrument in a DAW or player. By the end you can choose a timbre from a checkable catalogue for a stated scenario and explain why, instead of loading the first preset.

## Why timbre is not in the MIDI

Program Change is a number, not a sound; the same number can mean different instruments on different sources. So "this sounds like piano" is not a property of the file but a result of your choice. Understanding that stops you from blaming generation quality for a timbre problem.

## Steps

1. Write the intended use and instrumentation: how many parts, whether realism matters, any style constraint.
2. Filter a timbre catalogue by category, preferring clearly licensed, redistributable entries over nice-sounding names.
3. Run the same MIDI through three candidates, changing only the instrument so differences are attributable.
4. Listen for range coverage, natural dynamics and whether parts clash.
5. Record the final instrument, source, licence and load settings with the project.

## Worked example

A generated piano accompaniment sounds like a practice-box in the default synth: flat velocity, very short tail. A piano SoundFont with a wider resonance gives the same velocity data a natural decay; a small adjustment to the velocity map brings it close to a deliverable demo. The note data never changed — only the instrument and mapping did.

## Working with the library and soundfont sites

This network's soundfont catalogue organises checkable SoundFont entries by category, and the MIDI library provides real tracks for comparison: find candidates in the catalogue, then compare with a real recording of similar instrumentation. Cross-site entry points are below; do not duplicate either site's list here.

## Failure triage

| Symptom | Check first | Typical cause |
|---|---|---|
| Pitch feels wrong after swap | Transpose and key signature | Data transposed but source mapping differs |
| Thin, no dynamics | Velocity map and source layers | Only a single-layer preset used |
| Timbre jumps across ranges | Sample zones | Source does not cover the range |
| Recipient hears something different | Load settings not recorded | Instrument version and settings missing |
| Licence questioned | Sound source and redistribution terms | Preset from an unknown source |

## Exercise and acceptance

Take one of your MIDI passages, pick three catalogue candidates by category, render each with a one-line difference note, then choose one and attach source, licence and load settings. You pass when you can explain why that instrument and not the other two.
:::
