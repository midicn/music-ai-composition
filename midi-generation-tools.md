---
id: "midi-generation-tools"
site: "ai"
cat: "A"
title: "MIDI 生成工具"
title_en: "MIDI Generation Tools"
summary: "出 MIDI 而不是音频，意味着每个音都能改，也意味着音色要自己找。"
summary_en: "Getting MIDI rather than audio means every note is editable, and every sound is your problem."
level: "core"
tags: ["MIDI", "生成", "可控性", "编曲"]
tags_en: ["MIDI", "generation", "control", "arranging"]
alias: ["MIDI 生成", "符号生成", "MIDI generation"]
order: 4
links: ["[[glossary:midi-protocol]]", "[[glossary:velocity]]", "[[glossary:daw]]"]
instances:
  - abcmisc-000000 | 7:40 A.M. 是 175 秒的民俗单声旋律，音符密集，适合核对生成结果的节奏写法是否被拉回网格。
  - abcmisc-000001 | A Good Night 短小、句读清楚，适合做主题与伴奏骨架草稿，对照力度与微时序是否有呼吸。
  - abcmisc-000002 | Braneles Chasene 装饰音多，适合检查生成 MIDI 是否把装饰并进主音、切分是否被规整。
sources:
  - https://www.music21.org/music21docs/
  - https://www.midi.org/specifications/midi-1-0-detailed-specification/
updated: "2026-11-28"
---

::: zh
直接用文本生成音频，得到的是成品，改一个和弦要重来。生成 MIDI 则相反：得到的是音符，每个音都能拖、能换音色、能拆给不同乐器。代价是声音要自己解决，而且生成结果常常太正确，缺少演奏的呼吸。

## 问题：成品与音符的差别

音频生成交付的是一段已经决定好的声音，改一个音往往要整段重来；符号生成交付的是事件列表，音高、时值、力度都可编辑。后者把音色、演奏表情和最终混音留给人，换来的是可修改性。判断一条工具是否适合你的活，先看交付物是音频还是音符，再看控制入口是否覆盖你要改的东西。三条 C1 曲目只做流程对照，不是任何模型的输出；用它们检验你自己的检查清单是否稳定。

## 读者前提与学习目标

前提：你能把 MIDI 导入 DAW 或记谱软件，能看力度与时序视图，并能把一个声部拆到不同乐器。学完后你应能做到：说明符号生成的输入与输出边界；把工具当草稿助手而不是成品机；修力度与微时序让演奏有呼吸；换音色时重新评估音区与密度。

## 原理：符号生成能做什么

符号生成模型在音符、时值、力度这些离散事件上工作，可以用文本、和弦符号或前几小节作为条件。因为不涉及音频，模型可以把注意力放在声部进行与节奏结构上。但 MIDI 没有音色，也没有演奏的细微起伏，量化到网格后容易显得机械。模型对配器的理解也有限，常把旋律与伴奏写成同一种密度。生成后先修力度与微时序，再换音色，顺序反了会反复返工。

## 图示：工具选择决策树

```image
{"src":"assets/images/choosing-a-tool.svg","alt":"先定义交付物，再检查控制、文件、权利、成本和隐私，最后才试听音质。","alt_en":"Define the deliverable, then check control, files, rights, cost and privacy before comparing sound quality.","caption":"自绘示意图：任何硬门不满足，先换路线。","caption_en":"Original diagram: change route when any hard gate fails.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 方法对照与具体案例

用三条对照素材跑同一套检查：第一条是 175 秒的民俗单声旋律，重点看密集音符有没有被拉回网格；第二条是 96 秒的传统短曲，重点看主题与伴奏骨架是否能分开、力度是否有呼吸；第三条带大量装饰音，重点看装饰有没有被并进主音。结果是第二条的骨架最可用，第三条需要手工补回装饰，第一条则要先修时序再谈音色。

| 对照素材 | 检查重点 | 观察到的失败 | 复核动作 |
|---|---|---|---|
| 7:40 A.M.，175 秒民俗单声 | 节奏写法是否被规整 | 抢拍被拉回网格 | 打开时序视图逐小节核对 |
| A Good Night，96 秒传统短曲 | 主题与伴奏是否分层 | 两者密度相同 | 手工拆声部并修力度 |
| Braneles Chasene，装饰音多 | 装饰是否保住 | 装饰并进主音 | 对照原谱补回装饰音 |

## 失败案例与排查

- 结果太机械：全在网格上，手工加入微时序与力度起伏。
- 旋律和伴奏分不开：生成时指定声部密度，或手工拆到不同乐器。
- 换音色后织体变糊：钢琴织体直接给弦乐，重新评估音区与密度，参考[音色选择](../instrumental-timbres-ai/)。
- 多声部打架：检查同音区重叠，逐声部试听后再合。
- 想改一个和弦却要重生成：说明交付的是音频不是 MIDI，先确认工具输出类型。
- 把对照曲目当成模型输出写进交付：C1 素材只作流程对照，权利与来源按原样记录。

## 练习与验收标准

取一条自己的主题，用符号生成工具产出主题、和声骨架或鼓型，交付原始 MIDI、一份力度与时序修改记录、一张三条对照素材的检查表和一份结论。验收标准是：写明输入条件与输出类型；音符数与小节线逐项核对；力度与微时序有具体修改记录；换音色时重新评估音区与密度；多声部无同音区碰撞；对照素材只用于流程对照且不写成模型输出；结论说明哪些部分仍需人工完成。做到这些，MIDI 生成才是草稿助手而不是成品机。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","D4","E4","G4","E4","D4","C4","G3"],"label":"音色与短句练习","label_en":"Timbre and phrase exercise","hint":"浏览器合成示意；不是模型输出或处理前后对比。","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```
:::

::: en
Text to audio hands you a finished track, and changing one chord means starting over. MIDI generation is the opposite: you get notes that can be dragged, re-voiced and split across instruments. The price is that the sound is your job, and results often feel too correct, missing a performer's breath.

## The problem: finished audio versus notes

Audio generation delivers a decided sound; changing one note often means regenerating the whole passage. Symbolic generation delivers a list of events whose pitch, duration and velocity are editable. The latter leaves timbre, expression and final mix to you in exchange for modifiability. To judge whether a tool fits your job, check first whether the deliverable is audio or notes, then whether the control surface covers what you need to change. The three C1 tracks serve only as workflow comparisons and are not outputs of any model; use them to test whether your own checklist is stable.

## Prerequisites and learning goals

You need to import MIDI into a DAW or notation program, read velocity and timing views, and split a part across instruments. By the end you should be able to explain the input and output boundaries of symbolic generation; treat a tool as a sketching assistant rather than a finished-goods machine; repair velocity and microtiming so a part breathes; and reassess register and density when changing instruments.

## How symbolic generation works

Symbolic models work on discrete events such as pitch, duration and velocity, conditioned on text, chord symbols or previous bars. Because audio is not involved, the model can concentrate on voice leading and rhythmic structure. But MIDI carries no timbre and no performance nuance, and quantised to a grid it easily sounds mechanical. Models also understand orchestration poorly, often writing melody and accompaniment at the same density. Fix velocity and microtiming before changing instruments; reversing that order causes repeated rework.

## Diagram: the tool-choice tree

```image
{"src":"assets/images/choosing-a-tool.svg","alt":"先定义交付物，再检查控制、文件、权利、成本和隐私，最后才试听音质。","alt_en":"Define the deliverable, then check control, files, rights, cost and privacy before comparing sound quality.","caption":"自绘示意图：任何硬门不满足，先换路线。","caption_en":"Original diagram: change route when any hard gate fails.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: three tracks, three checks

Run the same checks on three comparison tracks. The first is a 175-second folk melody with dense notes; look for syncopations pulled back to the grid. The second is a 96-second traditional tune; look for a separable theme and accompaniment skeleton with breathing velocity. The third is ornament-heavy; look for ornaments merged into the main note. The second yields the most usable skeleton, the third needs ornaments restored by hand, and the first needs timing repaired before timbre even matters.

| Comparison track | Check focus | Observed failure | Verification |
|---|---|---|---|
| 7:40 A.M., 175-second folk melody | Is rhythm regularised | Anticipations pulled to grid | Open timing view, check bar by bar |
| A Good Night, 96-second traditional tune | Are theme and accompaniment separated | Both at the same density | Split parts manually and edit velocity |
| Braneles Chasene, ornament-heavy | Did ornaments survive | Ornaments merged into main notes | Restore ornaments against the source |

## Failure cases and troubleshooting

- The result sounds mechanical: everything sits on the grid; add microtiming and velocity variation by hand.
- Theme and accompaniment do not separate: specify part density at generation time or split parts across instruments manually.
- The texture turns to mud after a sound change: piano figuration was handed to strings; reassess register and density, see [instrumental timbres](../instrumental-timbres-ai/).
- Parts collide: check overlapping registers and audition each part before combining.
- Changing one chord requires regeneration: the deliverable is audio, not MIDI; confirm the tool's output type first.
- Comparison tracks written up as model output: C1 material is for workflow comparison only; record its rights and sources as-is.

## Exercise and acceptance criteria

Take one of your themes, generate a theme, harmonic skeleton or drum pattern symbolically, and submit the raw MIDI, a velocity-and-timing edit record, a check table for the three comparison tracks and a conclusion. Pass when input conditions and output type are stated; note count and bar lines are checked item by item; velocity and microtiming edits are recorded specifically; register and density were reassessed when sounds changed; no parts overlap in the same register; comparison tracks are used only for workflow checks and never described as model output; and the conclusion states which parts still require human work. Then symbolic generation is a sketching assistant rather than a finished-goods machine.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","D4","E4","G4","E4","D4","C4","G3"],"label":"Timbre and phrase exercise","label_en":"Timbre and phrase exercise","hint":"A browser-synthesized exercise, not model output or a processing comparison.","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```
:::
