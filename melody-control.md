---
id: "melody-control"
site: "ai"
cat: "C"
title: "旋律控制"
title_en: "Controlling Melody"
summary: "哼唱给轮廓，MIDI 给音符，参考音频会把风格一起借来"
summary_en: "Humming gives contour, MIDI gives notes, and an audio reference lends its style along with the tune."
level: "core"
tags: ["旋律", "哼唱", "MIDI 条件", "轮廓"]
tags_en: ["melody", "humming", "MIDI conditioning", "contour"]
alias: ["旋律控制", "旋律参考", "melody control"]
order: 130
links: ["[[glossary:melody]]", "[[glossary:phrase]]", "[[glossary:counter-melody]]"]
instances:
  - abcmisc-000000 | 7:40 A.M. 是 175 秒的民俗单声旋律，速度快、装饰多，适合逐音程核对哼唱轮廓与 MIDI 是否一致。
  - abcmisc-000001 | A Good Night 是 96 秒的传统短曲，句读清楚、落点明确，适合对照文字走向描述与起音、最高音、落点的指定。
  - abcmisc-000002 | Braneles Chasene 出自 Dave Tarras，带滑音与装饰，适合检查参考片段是否借走整段旋律以及主动改三处的复核。
sources:
  - https://www.music21.org/music21docs/
  - https://www.midi.org/specifications/midi-1-0-detailed-specification/
updated: "2026-11-28"
---

::: zh
哼一段给模型，回来的旋律常常像但不对：音程差半个，句尾拐错方向。问题不在唱得准不准，而在哼唱传过去的是轮廓，不是音符。文字描述传过去的是情绪，连轮廓都没有。MIDI 传过去的是音高、时值与力度，可控性最高，也最容易被模型顺手改顺。

## 三种输入，三种后果

哼唱把轮廓交给模型，起音含糊或音准漂移都会被当成旋律意图。文字只给情绪与走向，落点几乎随机。MIDI 给的是离散事件，音高与时值都有明确值，可控性最高；代价是模型会把不规则的东西规整掉：切分的抢拍被拉回网格，装饰音被并进主音，长音的渐弱被写成固定力度。三条 C1 曲目只作流程对照，不是任何模型的输出，逐音程核对时用它们检验你自己的方法是否稳定。

## 读者前提与学习目标

前提：你能把一段旋律写成单声 MIDI，并在钢琴或音高编辑器里逐音核对。学完后你应能做到：区分轮廓、音符与风格三类输入；用 MIDI 锁住音高与时值；指出模型把哪些不规则写法规整掉了；在借用参考片段时守住自己的旋律与权利边界。

## MIDI 条件为什么更稳

符号输入把旋律拆成离散事件，模型不必从频谱里猜音高。给 MIDI 时，保留原谱的节奏写法比保留音色更重要；先确认音符数与小节线对得上，再听表现力。核对顺序是：数每小节音符、标出被改的音程、检查装饰音是否还在、最后才判断好不好听。音区也要写明，否则模型会把旋律挪到更舒适的音域，主题识别点就变了。

## 图示：结构控制图

```image
{"src":"assets/images/structure-control.svg","alt":"六十四小节示例用段落和小节安排前奏、主歌、预副歌、副歌、间奏和尾奏，标出各段进入点与能量曲线，并检查接缝处的尾音、情绪和音色。","alt_en":"A sixty-four-bar example maps intro, verse, pre-chorus, chorus, bridge and outro, marking section entrances and an energy curve while checking tails, mood and timbre at each seam.","caption":"自绘示意图：结构控制不仅写段落，还要写清段落之间如何进入与过渡。","caption_en":"Original diagram: structure control defines not only sections but also how each section enters and transitions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 方法对照与具体案例

以一条八小节主题为例：先哼唱给模型，得到的第一句上行三个音被抹成两个；再给单声 MIDI，音高全对但切分被拉直；最后用两小节成品做参考，回来的是一首气质相近、句尾却换了方向的新旋律。正确做法是取两小节参考、主动改掉句尾与节奏型，再用文字指定起音、最高音与落点，并把 MIDI 作为硬约束。

| 输入 | 能锁住什么 | 常见失败 | 复核动作 |
|---|---|---|---|
| 哼唱，单声无伴奏 | 轮廓、句长、重音位置 | 半音被抹平，起音含糊 | 用钢琴逐个音程核对 |
| MIDI 单旋律 | 音高、时值、音区 | 切分被拉直，装饰音消失 | 数每小节音符，标出被改处 |
| 成品片段做参考 | 音色、气质、编配密度 | 旋律被整段借走，权利不清 | 只取两小节，主动改三处 |
| 文字描述走向 | 情绪、上行或下行 | 落点随机，音域失控 | 指定起音、最高音与落点 |

## 失败案例与排查

- 每个音都对但听起来不像：力度与微时序被规整，手工恢复重音与呼吸。
- 主题第二次出现就变了：把两次的 MIDI 并排核对，检查是否被顺手改顺。
- 参考片段把整段副歌借走：只取两小节，改句尾与节奏型，并查权利边界。
- 哼唱结果总差半音：先录成单声干唱，再用钢琴逐个音程校正。
- 音域漂移：写明起音、最高音与最低音，别让模型选舒适音区。
- 接缝处情绪断掉：检查段尾音是否延续到下一小节，参考[分段生成](../section-by-section-generation/)。

## 练习与验收标准

选一条自己的八小节主题，分别用哼唱、单声 MIDI、两小节参考和文字走向做四组输入，交付一张核对表与一段结论。验收标准是：四组输入的条件分别记录；MIDI 组的音符数与小节线逐项核对；被规整的切分与装饰音有标记；参考组只取两小节并主动改三处；起音、最高音与落点写进文字；三条 C1 曲目只用于流程对照且不写成模型输出；结论说明哪一种输入锁住了哪一类信息。做到这些，旋律控制才有可复核的证据。

```audiolab
{"type":"instrument","gm":"Flute","synth":"blown","phrase":["E4","G4","A4","G4","E4","D4","C4","D4"],"label":"音色与短句练习","label_en":"Timbre and phrase exercise","hint":"浏览器合成示意；不是模型输出或处理前后对比。","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```
:::

::: en
Hum a phrase and the returned melody is often close but wrong: an interval off by a semitone, the ending turning the wrong way. The trouble is not pitch accuracy. Humming passes a contour, not notes. A text description passes a mood and not even a contour. MIDI passes pitch, duration and velocity, which gives the most control and also invites the model to smooth everything out.

## Three inputs, three outcomes

Humming passes a contour, so vague attacks and pitch drift are read as melodic intent. Text gives only mood and direction, leaving the landing point nearly random. MIDI supplies discrete events with explicit pitch and length, giving the most control; the cost is regularisation, where pushed syncopations return to the grid, ornaments merge into the main note and a decaying long note becomes a fixed velocity. The three C1 tracks serve only as workflow comparisons and are not outputs of any model; use them to check whether your own contour-to-note verification is stable.

## Prerequisites and learning goals

You need to be able to write a melody as a single-line MIDI and check it interval by interval on a piano or in a pitch editor. By the end you should be able to distinguish contour, notes and style as three input types; lock pitch and duration with MIDI; identify which irregular spellings the model regularised; and protect your own tune and rights when borrowing a reference excerpt.

## Why MIDI conditioning holds better

Symbolic input breaks the melody into discrete events, so the model does not have to guess pitch from a spectrum. With MIDI, keeping the rhythmic spelling matters more than keeping the timbre; confirm the note count and bar lines first, then listen for expression. Verify in order: count notes per bar, mark changed intervals, check that ornaments survived, and only then judge whether it sounds good. State the register too, or the model will move the tune into a more comfortable range and change its identity.

## Diagram: the structure-control map

```image
{"src":"assets/images/structure-control.svg","alt":"六十四小节示例用段落和小节安排前奏、主歌、预副歌、副歌、间奏和尾奏，标出各段进入点与能量曲线，并检查接缝处的尾音、情绪和音色。","alt_en":"A sixty-four-bar example maps intro, verse, pre-chorus, chorus, bridge and outro, marking section entrances and an energy curve while checking tails, mood and timbre at each seam.","caption":"自绘示意图：结构控制不仅写段落，还要写清段落之间如何进入与过渡。","caption_en":"Original diagram: structure control defines not only sections but also how each section enters and transitions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Comparing methods: a worked case

Take an eight-bar theme. Humming to the model turns the first three ascending notes into two. A single-line MIDI preserves every pitch but straightens the syncopation. A two-bar finished excerpt as reference returns a new tune with a similar character and a changed ending. The correct workflow is to take two bars, change the ending and the rhythm, describe the direction in words, and keep the MIDI as a hard constraint.

| Input | What it locks | Usual failure | Check |
|---|---|---|---|
| Hummed, single line, no accompaniment | Contour, phrase length, accent placement | Semitones flattened, attacks vague | Play each interval on a piano |
| A single MIDI line | Pitch, duration, register | Syncopation straightened, ornaments lost | Count notes per bar, mark changes |
| A finished excerpt as reference | Timbre, character, arrangement density | The tune itself is borrowed, rights unclear | Take two bars, change three things |
| Described direction | Mood, rising or falling | Random landing, runaway range | Name the first note, the top note, the cadence |

## Failure cases and troubleshooting

- Every note is right but it does not sound like the theme: velocity and microtiming were regularised; restore accents and breathing by hand.
- The theme changes on its second appearance: compare the two MIDI versions side by side and check whether it was smoothed out.
- The reference borrowed the whole chorus: take two bars, change the ending and rhythm, and check rights.
- Hummed results are always a semitone off: record a clean single-line vocal and correct each interval on a piano.
- The register drifts: state the first note, the highest note and the lowest note rather than letting the model choose.
- The mood breaks at a seam: check whether the tail note carries into the next bar; see [section-by-section generation](../section-by-section-generation/).

## Exercise and acceptance criteria

Choose your own eight-bar theme and run four inputs: humming, single-line MIDI, two-bar reference and described direction. Submit a comparison table and a conclusion. Pass when each input's conditions are recorded; the MIDI version's note count and bar lines are checked item by item; regularised syncopations and ornaments are marked; the reference takes only two bars with three deliberate changes; the first note, top note and cadence appear in words; the three C1 tracks are used only for workflow comparison and never described as model output; and the conclusion states which input locked which kind of information. Then melody control rests on evidence you can recheck.

```audiolab
{"type":"instrument","gm":"Flute","synth":"blown","phrase":["E4","G4","A4","G4","E4","D4","C4","D4"],"label":"Timbre and phrase exercise","label_en":"Timbre and phrase exercise","hint":"A browser-synthesized exercise, not model output or a processing comparison.","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```
:::
