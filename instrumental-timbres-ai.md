---
id: "instrumental-timbres-ai"
site: "ai"
cat: "E"
title: "音色选择"
title_en: "Choosing Instrumental Timbres"
summary: "采样、合成与生成音色各有所长，选错是角色错位而非音质问题。"
summary_en: "Sampled, synthesized and generated timbres each have a job; the wrong choice is a casting error, not a quality one."
level: "core"
tags: ["音色", "采样", "合成器", "配器"]
tags_en: ["timbre", "sampling", "synthesis", "orchestration"]
alias: ["音色挑选", "声音来源", "timbre choice"]
order: 6
links: ["[[glossary:timbre]]", "[[instrument:samplers]]", "[[instrument:piano]]"]
instances:
  - atepp-000001 | 同一短句在不同音区重复，适合对照采样与合成音色的动态层和起音差异。
  - atepp-000002 | 和声垫与持续音较多，可用来试听合成音色长音是否发死、是否需要分层。
  - atepp-000003 | 织体层次清楚，适合把候选音色放进同一句做 A/B，判断中景与效果层位置。
sources:
  - https://www.midi.org/
  - https://www.itu.int/rec/R-REC-BS.1116-3-201502-I/en
updated: "2026-11-28"
---

::: zh
同一个 part，用采样、合成器还是生成音色，差别不只是「像不像真的」，而是「像不像这个角色」。本页保留一段浏览器合成的短句练习作对照，但判断依据仍是可复算的步骤与真实的库内曲目，不把合成音当作模型输出或处理前后证据。

## 症状与位置

采样像录音，合成像设计，生成像拼贴。音色不是越贵越好，是越合适越好。最常见的错误是音色很漂亮，但和乐句对不上，整段听着像贴上去的。判断要落到这个 part 的功能，而不是「这个音色好听」。

## 读者前提与学习目标

前提：你能把一个 part 单独导出，能把候选音色放进同一句做 A/B，并能在编曲里听出它在织体中的位置。学完后你应能做到四件事：给每个 part 写功能标签；区分采样、合成、生成三类音色的适用角色；用同一句对齐响度后比较；把失败归到起音、持续、音区或织体位置中的一类。

## 为什么会这样

采样保留真实乐器的噪声、共鸣和演奏动作，但动态层有限，同一个音重复多了会露出「同一份录音」的痕迹。合成器可以连续控制亮度、包络和失谐，却没有身体，长音容易死。同一个音色在不同音区也会变，低音区松、高音区紧是常态。生成音色介于两者之间，新颖、有细节，但通常不可分层编辑。判断标准不是新旧，而是这个 part 需要什么，持续、颗粒、噪声，还是一个清楚的起音。相关决策可对照[按任务找工具](../tool-ai-browser/)的思路。

## 可执行步骤

1. 给每个 part 写功能：低音支撑、节奏骨架、色彩、旋律。
2. 独奏旋律优先采样或真人，持续音床可以用合成器。
3. 生成音色放在中景和效果层，不让它承担独奏。
4. 把候选音色放进同一句，音量对齐后再 A/B，别在独奏时比。
5. 检查起音和释放是否跟乐句一致，弦乐长音要有渐强，铜管要有起吹延迟。
6. 给每个候选音色录同一句，隔一天再听，避免当天疲劳造成偏好。
7. 最后听它在整个织体里是否还站得住，站不住就换，不要靠加混响救。
8. 把候选、参数与结论写成记录，下次复用。

## 图示：先定位任务再比较音色

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

先用小样本验证再比较工具：音色选择属于流程中的一步，不能替代需求、权利与交付的核对。

## 具体案例：同一句的三种音色

下面三条 C1 曲目只用于流程对照，是真实库内曲目，不是 AI 模型输出。用同一句分别试采样、合成与生成音色，响度对齐后记录如下，数值为教学示例，实际以你的听感为准。

| 对照素材 | 用途 | 采样音色 | 合成音色 | 结论 |
|---|---|---|---|---|
| atepp-000001 | 音区重复，看动态层 | 重复痕迹明显 | 亮度连续可控 | 旋律用采样，床用合成 |
| atepp-000002 | 持续音，看长音是否发死 | 尾音自然 | 长音偏死 | 持续层加轻度失谐 |
| atepp-000003 | 织体层次，看角色位置 | 中景合适 | 效果层合适 | 两路并存，不抢独奏 |

工具能力按三类记录：官方声明取自 GM 与工具文档，编辑实测取自本机按本页步骤复现的对照，编辑推断仅作流程建议；版本、价格、许可与隐私条款按 2026-11-28 核对，不写永久承诺。

## 耳朵要抓的点

下方可比较同一组音名的 GM 采样音色与浏览器合成近似。它们是当前音源的回放，不代表原演奏或原乐器录音。真实拨弦噪声、琴体共鸣和录音空间，需要另用获准的原始音频判断。

```audiolab
{"type":"instrument","gm":"Church Organ","synth":"blown","phrase":["C3","G3","C4","E4","G4","E4","C4","G3"],"label":"音色与短句练习","label_en":"Timbre and phrase exercise","hint":"浏览器合成示意；不是模型输出或处理前后对比。","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```

## 失败案例与排查

- 音色漂亮但贴上去：没写 part 功能，回到功能标签重新选。
- 重复音露出同一份录音：采样动态层有限，换分层或用合成器控制微差。
- 长音发死：合成音色缺身体，加轻微失谐或换采样，不要靠混响救。
- 低音区松、高音区紧：同一音色跨音区表现不同，按音区分开选。
- 听起来越来越偏：候选没对齐响度就 A/B，或当天听疲劳，隔天复听。
- 在织体里站不住：角色错位，换音色而不是加效果；浏览器合成音不能证明模型输出。

## 深读：从音色到可用音源

音色选定后，决定它能否交付的是音源的许可、覆盖范围与加载参数。本站另有 [SoundFont 音色选择](../tool-soundfont-timbre/)把 MIDI 数据接到可核查的音色目录，曲库则提供同类编制的真实录音作对照。本页只论选择方法，不复制另一站的资源清单。

## 练习与验收标准

选一个八小节片段，给每个 part 写功能，用三条 C1 曲目做同一句对照，交付候选表、响度对齐记录与一次隔天复听结论。验收标准是：每个 part 都有功能标签；采样、合成、生成三类各有明确角色；候选在同一句、同响度下 A/B；记录起音、持续、音区与织体位置的判断；隔天复听仍成立；浏览器合成练习只当示意，不作模型输出证据；失败能归到起音、持续、音区或织体位置中的一类。做到这些，你选的才是角色对的音色，而不是好听却错位的音色。
:::

::: en
The same part played by a sample library, a synthesiser or a generated timbre differs in more than realism. It differs in casting. This page keeps a browser-synthesized phrase exercise for comparison, but the evidence remains reproducible steps and real library tracks, not synthesis passed off as model output or before-and-after processing.

## Symptom and location

Samples sound recorded, synths sound designed, generated tones sound collaged. The usual mistake is a beautiful timbre that does not fit the phrase, so the part sits on top of the arrangement instead of inside it. Judge by the part's function, not by "this timbre sounds good".

## Prerequisites and learning goals

You need to export a part on its own, put candidate timbres on the same phrase for A/B comparison, and hear where it sits in the texture. By the end you should be able to give every part a function label; distinguish the roles of sampled, synthesized and generated timbres; compare candidates at matched loudness on one phrase; and classify a failure as an attack, sustain, register or texture-position problem.

## Why it happens

Samples preserve the noise, resonance and playing action of a real instrument, but they have a limited number of dynamic layers; repeat one note often enough and the same recording shows through. A synth can sweep brightness, envelope and detune continuously, but it has no body, and long notes tend to die. A timbre also changes by register, loose in the lows and tight in the highs. Generated timbres sit between the two: novel and detailed, usually not editable in layers. The test is not old against new. It is whether the part needs sustain, grain, noise or a clear attack; see also the approach in [find an AI tool by task](../tool-ai-browser/).

## Executable steps

1. Give every part a function: bass support, rhythmic frame, colour, melody.
2. Give solo lines to samples or a player, and use synths for sustained beds.
3. Put generated timbres in the middle ground and effects layer, never in the solo.
4. Put candidates on the same phrase, match loudness, then compare; never compare during a solo.
5. Check that attack and release match the phrase; string lines need a swell, brass needs the delay before the note speaks.
6. Record each candidate on the same phrase and listen again the next day to avoid fatigue-driven preference.
7. Hear whether the timbre still holds inside the full texture; if it does not, replace it rather than adding reverb.
8. Log candidates, settings and conclusions for reuse.

## Diagram: locate the task before comparing timbres

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Test with a small sample before comparing tools: choosing a timbre is one step in the workflow and cannot replace checks on the brief, rights and delivery.

## Worked case: one phrase, three timbres

The three C1 tracks below are real library tracks used only for workflow comparison, never AI model output. Try a sampled, a synthesized and a generated timbre on the same phrase, match loudness, then record the result. The values are teaching examples; your own listening is the authority.

| Comparison track | Use | Sampled | Synthesized | Verdict |
|---|---|---|---|---|
| atepp-000001 | Repeated registers, dynamic layers | Repetition audible | Continuous brightness control | Sample for melody, synth for bed |
| atepp-000002 | Sustained tones, long-note life | Natural tail | Long notes die | Add light detune to the sustained layer |
| atepp-000003 | Texture, role placement | Fits the middle ground | Fits the effects layer | Both coexist, neither takes the solo |

Record tool capability in three categories: official statements come from GM and tool documentation, editorial tests come from comparisons reproduced on this machine, and editorial inferences are workflow suggestions only. Versions, prices, licences and privacy terms were checked on 2026-11-28; no permanent claim is made.

## What the ear catches

Below, compare GM sampled timbre with a browser-synthesized approximation using the same pitches. These are renderings by the current sound generators, not the original performance or instrument recording. Assess actual string noise, body resonance and recording space with authorized source audio.

```audiolab
{"type":"instrument","gm":"Church Organ","synth":"blown","phrase":["C3","G3","C4","E4","G4","E4","C4","G3"],"label":"Timbre and phrase exercise","label_en":"Timbre and phrase exercise","hint":"A browser-synthesized exercise, not model output or a processing comparison.","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```

## Failure cases and troubleshooting

- A beautiful timbre sits on top: no function label was written; go back and label the part.
- Repeated notes expose the same recording: sample dynamic layers are limited; add layering or use a synth for micro-variation.
- Long notes die: the synth has no body; add light detune or switch to a sample instead of adding reverb.
- Loose lows and tight highs: one timbre behaves differently by register; choose separately per register.
- Each comparison sounds further off: candidates were not loudness-matched, or the ear was tired; listen again the next day.
- It does not hold in the texture: the role is wrong; change the timbre rather than adding effects, and never treat browser synthesis as model output.

## Deeper: from timbre to a usable instrument

Once a timbre is chosen, what decides whether it can be delivered is the source's licence, coverage and load settings. See [choosing timbre with SoundFonts](../tool-soundfont-timbre/) for connecting MIDI data to a checkable catalogue, and the MIDI library for real recordings of comparable instrumentation. This page covers selection only and does not duplicate either site's resource list.

## Exercise and acceptance criteria

Take an eight-bar passage, give every part a function, run the same-phrase comparison against the three C1 tracks, and submit a candidate table, a loudness-matching record and a next-day listening verdict. Pass when every part has a function label; sampled, synthesized and generated timbres each have a clear role; candidates were compared on the same phrase at matched loudness; attack, sustain, register and texture position are recorded; the next-day listen still holds; the browser exercise is treated only as an illustration, not model-output evidence; and each failure is classified as attack, sustain, register or texture position. Then you have chosen a timbre that fits the role, not one that merely sounds nice in the wrong place.
:::
