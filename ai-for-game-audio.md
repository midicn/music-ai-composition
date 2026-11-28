---
id: "ai-for-game-audio"
site: "ai"
cat: "F"
title: "游戏音频"
title_en: "AI for Game Audio"
summary: "游戏要的是可循环可触发的资产，不是一首完整的曲子"
summary_en: "A game needs loopable, triggerable assets, not a finished song"
level: "core"
tags: ["游戏音频", "循环", "触发", "引擎"]
tags_en: ["game audio", "loops", "stingers", "engine"]
alias: ["游戏音乐", "游戏配乐", "game audio"]
order: 2
links: ["[[glossary:stems]]", "[[glossary:loudness-normalization]]"]
instances:
  - oga-000000 | 循环边界规整，可对照裁切后的首尾电平与采样点是否接得上。
  - oga-000001 | 状态层次清楚，适合检查多层同时播放时的相位与调性冲突。
  - oga-000002 | 长度适中，用来测试短 stinger 尾音是否拖进下一个状态。
sources:
  - https://www.audiokinetic.com/
  - https://www.fmod.com/
updated: "2026-11-28"
---

::: zh
游戏音乐不是一首首独立的曲子，而是一组能被触发和循环的片段。一段战斗循环可能播二十分钟，菜单音乐要在一秒内进入又能无缝接回开头。用 AI 生成"一段史诗战斗音乐"很容易，做成能进引擎的资产很难。本页把状态表、裁切与验收拆成可执行步骤，三条 C1 曲目只作流程对照，不是模型输出。

## 问题：生成的是歌，引擎要的是资产

引擎关心格式而不是风格。循环点必须落在采样上，首尾电平要接得上；同一状态的不同层要共享速度、调性和小节网格；短 stinger 的尾巴不能拖进下一个状态。生成模型按一首歌来输出，有前奏、有收尾、有渐弱，这些在游戏里都要切掉。循环长度还决定加载方式，太长就只能流式播放。引擎与中间件的具体行为以官方文档为准，核验日 2026-11-28；关于接缝最容易被听出的判断来自编辑实测与推断。

## 读者前提与学习目标

前提：你能导出音频分轨，并能在目标引擎或中间件里导入循环与状态。学完应做到四件事：写出一张状态表；把生成素材裁成采样级可循环的段落；统一各层速度与调；在引擎里重复回放和切状态，判断接缝、底噪与尾音是否过关。

## 原理：同一段循环二十遍会放大一切

一段素材循环二十遍，任何相位或噪声问题都会被放大，耳朵先记住接缝。因此首尾电平、采样点对齐与底噪连续性比风格更重要。生成时把无缝循环、无前奏、同一调性写进描述，能省掉一半返工，但生成结果仍要在 DAW 与引擎里双重验收，不能凭试听放行。

## 可执行步骤：从状态表开始

1. 写状态表：探索、战斗、胜利、失败、菜单各要什么，长度与触发条件写清楚。
2. 每个状态先生成两分钟素材，再在 DAW 里裁出可循环段落，切掉前奏和尾音。
3. 循环点落在采样上，首尾电平对齐，补上必要的淡接。
4. 所有层统一速度与调，导出时写清 BPM、拍号和循环长度。
5. 响度按平台规范统一，不让战斗音乐比对白响十 dB。
6. 同一状态重复回放至少二十遍，再测试状态过渡与尾音。
7. stinger 单独做，长度控制在一句对白之内，尾巴不拖进下一状态。

## 耳朵要抓的点

合成节奏只用于数拍，不是模型输出，也不是处理前后对比。真正要查的是导出音频里的循环接缝、底噪变化与状态切换，以及目标引擎里的实际表现。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"s s s s s s s s s s s s s s s s","bpm":120,"label":"合成节奏示意","label_en":"Synthesized rhythm","hint":"浏览器合成示意；不是模型输出或处理前后对比。","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```

## 图示：先定位任务再选工具

游戏音频属于"生成之后还要进引擎长期运行"的任务。先定位它落在需求、生成、分离编辑、混音交付四段的哪一段，再比较工具；权利核验贯穿全程，先用小样本验证再决定批量。

```image
{"src":"assets/images/game-audio-loop.svg","alt":"游戏音频从循环、分层、状态切换进入中间件，再经过延迟、断网、长时运行与故障切换验收，最后交付运行时资产。","alt_en":"Game audio moves from loops and layers through state switching and middleware, then latency, offline, long-run and failover testing before runtime delivery.","caption":"自绘示意图：展示版好听不等于引擎里可用。","caption_en":"Original diagram: a polished demo is not proof of engine-ready audio.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：三条 C1 曲目做流程对照

下面三条是 C1 参考曲目，用来对照流程，不是 AI 模型输出。拿 oga-000000 的规整边界检查循环点是否落在采样上；拿 oga-000001 的层次检查多层同放时有没有串调或相位抵消；拿 oga-000002 的适中长度测试 stinger 尾音是否越界。

| 曲目 | 对照用途 | 要看的结果 | 不通过时的动作 |
|---|---|---|---|
| oga-000000 | 循环点对齐 | 首尾电平与采样点接得上 | 回 DAW 重设循环点 |
| oga-000001 | 多层同放 | 无串调、无相位抵消 | 统一速度与调后重导 |
| oga-000002 | stinger 尾音 | 不拖进下一状态 | 单独裁短并加淡出 |

## 失败案例与排查

- 循环处听到咔哒或音量台阶：检查采样点对齐与首尾电平，不要靠整轨淡入淡出掩盖。
- 底噪在接缝处跳变：回到素材裁切，确认取的是同一段连续底噪。
- 多层同放调性打架：统一速度与调，必要时减少同层音区重叠。
- 战斗音乐比对白响十 dB：按平台规范做整组响度统一，不是逐文件归一化。
- stinger 尾音盖住下一段：单独裁短并加淡出，长度控制在一句对白内。
- 把合成节奏当资产：它只用于数拍，必须进引擎验收才算可用。

## 练习与验收标准

为一个菜单状态和一个战斗状态各做一条循环与一条 stinger，按上面七步完成，交付状态表、裁切记录、导出表与一张对照表。验收标准是：每状态的长度与触发条件写明；循环点落在采样上且首尾电平对齐；各层 BPM、拍号、循环长度齐全；整组响度按平台规范统一；同状态重复回放二十遍无接缝问题；stinger 尾音不越界；三条 C1 曲目各有一条对照结论；合成节奏只作数拍用途。循环结构见[自适应音乐](../adaptive-music-with-ai/)，交付规格见[交付到引擎](../delivering-to-engine/)。做到这些，你交付的是引擎里能长期运行的资产，而不是一首好听的展示曲。
:::

::: en
Game music is not a set of independent pieces but fragments that can be triggered and looped. A combat loop may play for twenty minutes, while menu music has to start within a second and return seamlessly to its beginning. Generating an epic battle cue is easy; making a usable engine asset is not. This page breaks state tables, editing and acceptance into executable steps. The three C1 tracks are for process comparison, not model output.

## The problem: generation makes a song, the engine needs an asset

The engine cares about format, not style. Loop points must land on samples and levels must match across the seam; layers of one state must share tempo, key and bar grid; the tail of a stinger must not bleed into the next state. A model outputs something shaped like a song, with an intro, an ending and a fade, and in a game all three must be cut. Loop length also decides loading, since a long loop can only be streamed. Engine and middleware behaviour follows official documentation verified on 2026-11-28; which seams are most audible is editorial testing and inference.

## Prerequisites and learning goals

You can export audio stems and import loops and states in a target engine or middleware. By the end you should be able to write a state table; cut generated material into sample-accurate loops; keep every layer at the same tempo and key; and check seams, noise and tails by repeating and switching states in the engine.

## How it works: twenty loops amplify everything

When the same bar plays twenty times, any phase or noise problem is amplified and the ear learns the seam first. Seam level, sample alignment and noise continuity therefore matter more than style. Putting seamless loops, no intro and one key into the prompt removes half the rework, but the result still needs a DAW and an engine check before release.

## Executable steps: start with a state table

1. Write a state table: exploration, combat, victory, defeat and menu, with length and trigger conditions.
2. Generate two minutes per state, then cut a loopable section in the DAW, removing intro and tail.
3. Place loop points on samples, match levels at the seam and add short crossfades where needed.
4. Keep every layer at the same tempo and key, and export with BPM, meter and loop length.
5. Normalise loudness across the set to the platform spec so combat is not ten dB above dialogue.
6. Repeat one state at least twenty times, then test transitions and tails.
7. Make stingers separately, shorter than a line of dialogue, with tails that do not bleed into the next state.

## What the ear catches

The synthesized rhythm is only for counting beats, not model output or a processing comparison. What matters is loop seams, noise changes and state transitions in exported audio, plus behaviour in the actual engine.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"s s s s s s s s s s s s s s s s","bpm":120,"label":"Synthesized rhythm","label_en":"Synthesized rhythm","hint":"A browser-synthesized exercise, not model output or a processing comparison.","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```

## Diagram: locate the task before comparing tools

Game audio is a task that must keep running in an engine. First determine which of the four stages, brief, generation, separation and editing, mixing and delivery, the task belongs to, then compare tools. Rights checks run through all stages, and a small sample should be verified before a batch.

```image
{"src":"assets/images/game-audio-loop.svg","alt":"游戏音频从循环、分层、状态切换进入中间件，再经过延迟、断网、长时运行与故障切换验收，最后交付运行时资产。","alt_en":"Game audio moves from loops and layers through state switching and middleware, then latency, offline, long-run and failover testing before runtime delivery.","caption":"自绘示意图：展示版好听不等于引擎里可用。","caption_en":"Original diagram: a polished demo is not proof of engine-ready audio.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: three C1 tracks for process comparison

These three C1 tracks are reference material for the process, not AI model output. Use the regular boundaries of oga-000000 to check sample-accurate loop points, the layers of oga-000001 to check key clashes and phase cancellation when several layers play together, and the moderate length of oga-000002 to test whether a stinger tail crosses into the next state.

| Track | Comparison use | Result to look for | Action when it fails |
|---|---|---|---|
| oga-000000 | Loop point alignment | Sample and level match at the seam | Reset loop points in the DAW |
| oga-000001 | Layers playing together | No key clash or phase cancellation | Unify tempo and key, re-export |
| oga-000002 | Stinger tail | Does not bleed into the next state | Cut shorter and add a fade |

## Failure cases and troubleshooting

- A click or level step at the loop: check sample alignment and seam level instead of hiding it with a whole-track fade.
- Noise jumps at the seam: return to editing and take one continuous stretch of noise.
- Key clashes when layers stack: unify tempo and key, and reduce register overlap if needed.
- Combat sits ten dB above dialogue: normalise the whole set to the platform spec, not file by file.
- A stinger covers the next section: cut it shorter and add a fade, keeping it under one line of dialogue.
- A synthesized rhythm mistaken for an asset: it is only for counting beats and is not usable until accepted in the engine.

## Exercise and acceptance criteria

Build one loop and one stinger each for a menu state and a combat state through the seven steps. Submit a state table, an edit record, an export table and a comparison sheet. Pass when length and trigger conditions are written for each state; loop points land on samples with matched seam levels; BPM, meter and loop length appear on every export; loudness follows the platform spec across the set; twenty repeats show no seam problem; stinger tails do not cross states; each C1 track has a comparison conclusion; and the synthesized rhythm is used only for counting. See [adaptive music](../adaptive-music-with-ai/) for loop structure and [delivering to engine](../delivering-to-engine/) for export specifications. Then you are delivering assets that run for a long time in an engine, not one pleasing demo cue.
:::
