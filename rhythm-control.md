---
id: "rhythm-control"
site: "ai"
cat: "C"
title: "节奏控制"
title_en: "Controlling Rhythm"
summary: "律动靠重音与微差，量化网格会把它压成直尺"
summary_en: "Groove lives in accents and micro-timing; a quantised grid flattens it into a ruler."
level: "core"
tags: ["律动", "摇摆", "切分", "量化"]
tags_en: ["groove", "swing", "syncopation", "quantisation"]
alias: ["节奏控制", "律动控制", "rhythm control"]
order: 10
links: ["[[glossary:syncopation]]", "[[glossary:tempo]]", "[[glossary:midi-protocol]]"]
instances: ["groove-000000", "groove-000002", "abcmisc-000288", "abcmisc-001334"]
sources:
  - https://www.ableton.com/en/live-manual/12/using-grooves/
  - https://www.ableton.com/en/manual/editing-midi/
updated: "2026-11-28"
---

::: zh
## 节奏控制不是把音符排齐

“有律动”“稍微摇摆”只说愿望，没说哪些声部稳定、哪些位置突出。音符正确、速度接近，仍可能像节拍器配了音色。控制节奏要处理持续脉冲、重音层级、声部关系和局部时序。保留原件，逐层修改，不要先整轨量化。

模型输出、MIDI 事件和听感分属不同层面。MIDI 起点相等，不等于起音同时到达；写了 96 BPM，不等于八小节后仍是 96 BPM。网格、拍号和百分比是目标，不是精确跟随的保证。锁定能力按工具核验，最终以导出文件验收。

## 看图：从目标到验收的控制链

```image
{"src":"assets/images/rhythm-control.svg","alt":"节奏控制从四拍网格、重音层级、事件微时序和力度人性化四方面展开，按照先对齐、再重音、再微调、最后轻度人性化的顺序处理。","alt_en":"Rhythm control uses a four-beat grid, accent hierarchy, event microtiming and humanized velocity, in that order from alignment and accents to fine adjustment and light humanization.","caption":"自绘示意图：先建立稳定的网格与律动，微偏移数值只作示意，最终必须靠听感确认。","caption_en":"Original diagram: establish a stable grid and groove first; illustrative timing offsets must be confirmed by listening.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

先建立脉冲锚点，再安排重音与切分，最后处理毫秒级偏移。速度持续变化时先修速度，局部编辑无法修复漂移。

## 网格、重音、切分与摇摆

**网格**把时间分成位置。4/4 每小节四拍，每拍再分四个十六分；96 BPM 时一拍 625 毫秒，一个十六分约 39 毫秒。网格是坐标，不是乐谱全部。同格音符可因力度、音色、音长和偏移形成不同层次。贴格不证明正确，没贴格也不等于错。

**重音**是听觉层级，不只是提高 velocity。低鼓、长贝斯音、亮踩镲都能成为锚点。先让主脉冲清楚，再突出次要位置；十六分全都一样响，就没有重音模式。分组可跨拍，例如把连续十六分听成“强—弱—次强—弱”。

**切分**把重要音放在预期重音之间或之前，再由稳定声部带回脉冲。它可以是提前的八分和弦、落在“与”上的贝斯，或短音与休止。底鼓、贝斯或和声必须提供参照；所有声部一起抢拍只会混乱。

**摇摆**改变一对八分音符的长短比例。50% 均分，58:42 轻度摇摆，约 67:33 接近三连音。DAW 控件可能作用于八分或十六分，也可能只影响所选音符，须查文档。练习可从 56%–62% 开始，它不是通用默认值。摇摆不能替代重音，也不保证各声部自动统一。

## 微时序、速度漂移与人性化取舍

**微时序**是几毫秒到几十毫秒的局部偏移。军鼓晚几毫秒可能更松弛，踩镲早几毫秒可能更利落；同样偏移放到低鼓上可能破坏脉冲。先移动少数关键事件再决定去留。指令要写明相对哪个网格、移动哪个声部：“整体晚 10 毫秒”不等于“二、四拍军鼓晚 8 毫秒”。样本起音、零点与路由延迟也会改变听感。

**速度漂移**与固定偏移要分开。每次晚 8 毫秒是微时序；第一与第九小节首拍间距不断增大，才是速度或 tempo map 问题。铺目标速度参考脉冲，在开头及第四、第八、第十六小节标记首拍，比较间距。整曲略快略慢，先统一速度；拼接跳变，修接缝；音乐上成立的渐快渐慢则保留。路线见[速度漂移修复](../tempo-drift-fix/)。

**人性化**不是给每个音符加随机数。随机偏移会破坏脉冲，也无法判断哪些错误值得留。应先修明显错位，建立力度分组，再对少数装饰音、贝斯连接或旋律尾音做小幅变化。力度与时值一起变化，常比挪动全部音符自然。每次只改一个变量并保留原版。

**量化**的取舍取决于范围。MIDI 按声部、按选区量化，设容差，只纠正远离设计位置的音；骨干可不动。音频缺少独立音符事件，切片和拉伸代价更高，还可能损伤瞬态。精确循环需要较紧网格；现场感与复杂摇摆则怕过度量化。先决定留什么，再量化。

## 声部互动：律动发生在关系里

每轨单独听都准，合起来仍拖沓，问题常在相互遮盖。低鼓与贝斯同时强调太多重音，脉冲重却没有层次；踩镲占满十六分，会遮住主奏；旋律总与军鼓同进，整齐却缺少对话。可按“一个锚点、一个回应、一个色彩”检查：底鼓或贝斯稳定脉冲，军鼓与和弦回应，踩镲和旋律细分。角色可交换，但同一时刻要有主次。

调整时先独听单轨，再逐步加入，检查强拍堆叠、弱位可听性和主奏遮蔽。不要用统一偏移掩盖冲突，只移动造成拖累的声部。所有声部各自“自由”时，先恢复共同参照。方法见[MIDI 后期编辑](../midi-post-editing/)。

## 一条可测试的节奏提示

这是原创教学提示，不是模型专用命令，也不承诺逐音符执行：

```
四小节克制放克器乐节奏，目标 96 BPM、4/4。底鼓保持稳定脉冲，贝斯用根音和五度支撑，军鼓在二、四拍清晰回应并略向后放松。闭合踩镲较轻，八分音符对采用约 58:42 摇摆比例，避免每个十六分等响。加入一个弱位短和弦切分；前两小节不加花，第三小节略增变化，第四小节干净收束。保留主脉冲，不要整段渐快，不要让所有声部一起抢拍。
```

生成后测速度、标记首拍，确认拍号并分别评价声部。若工具只接受风格词，可把角色改成短句，保留稳定锚点与弱位切分。有专用控件时优先使用，文字只作补充，最终仍以实测验收。

## DAW 修正流程：先诊断，再动手

1. **保全与对齐。** 原件另存，记录来源、日期和速度。确认工程 tempo、拍号、片段起点与导出速度不冲突。
2. **建立参照。** 用稳定底鼓或贝斯判断脉冲，铺目标速度节拍轨；每四小节标记首拍。
3. **分离问题。** 记录整体偏移、局部抢拍、持续漂移和接缝跳变。先修持续误差，风格偏移留到微时序。
4. **选择性量化。** MIDI 按声部、按选区处理，拉回远离设计位置的音，再听是否误伤摇摆。骨干优先于装饰，已成立的声部跳过。
5. **重建重音。** 先设计层级，再统一力度。减少多余踩镲，突出主脉冲与段落变化。
6. **局部微调。** 对军鼓、踩镲或和弦分别试几个毫秒偏移，每次只动一类事件。先补偿可确认的延迟，不靠全局 humanise。
7. **修漂移。** 用 tempo map 或分段拉伸修正，检查接缝瞬态与尾音；渐快渐慢先判断是否保留。
8. **对照归档。** 匹配响度，随机比较，记录脉冲、重音、切分、清晰度和自然度。保存数值与版本名，失败就回退。

## 前后对照案例：四小节 96 BPM

这是教学设定，不是模型实测。**修正前**：底鼓、贝斯、军鼓和踩镲都贴网格，十六分力度相同，八分踩镲均分。脉冲机械，军鼓没有层次，弱位和弦被连续踩镲淹没；齐却没有推进。

**修正后**：保留底鼓与贝斯骨干；军鼓仍在二、四拍，只把听感起点后移约 8 毫秒；部分踩镲前移约 6 毫秒。八分对改为约 58:42 摇摆，主音与经过音分开力度，增加低力度弱位和弦，删去第三小节两枚多余踩镲。没有移动整条鼓轨或随机偏移所有音符。

比较主脉冲是否更稳、军鼓是否像回应、切分能否听见、休止是否带来呼吸。若更摇摆却失去脉冲，应减少摇摆和偏移。修正是局部决定，不是随机噪声。

## 验收：用证据判断节奏是否可用

先记录目标与实际速度、拍号、每四小节首拍间距、关键起点与音长、接缝叠音或空隙、循环边界。数值用于定位，不用单一阈值替代审美。

盲听时匹配响度、隐藏标签，至少听两个循环。检查主脉冲是否清楚、重音是否有变化、切分是否混乱、鼓贝斯是否推进、微时序是否自然、后两小节是否发展、循环是否顺畅。记录具体小节与声部。

硬门是用途所需的速度与段落、无明显错拍断接、循环可交付；风格项是律动、层次与自然度。编辑无法修复结构时，应重生成或换候选。保存测量、盲听结论和版本以便复测，方法见[评估生成结果](../evaluating-generations/)。

## 练习：做一版有理由的节奏

取四小节、4/4、96 BPM 的节奏，保留三个锚点声部，标出底鼓脉冲、军鼓回应和弱位切分。A 保持直八分与等力度；B 只改踩镲摇摆和重音层级，军鼓微时序不动。匹配响度后盲听，记录切分是否更清楚。

再做 C：只把二、四拍军鼓听感起点后移 8 毫秒。再做 D：只轻微人性化装饰踩镲，保留骨干网格。比较四版的脉冲、松弛感与机械感，写明改动解决了什么、破坏了什么。通过标准是四份播放导出、一张逐小节时序图和一份单变量记录；能解释某版为何不过度摇摆，比说“加了人性化”更重要。最后按[生成结果的量化](../quantization-of-generated-parts/)选择修正范围。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"s s s s s s s s s s s s s s s s","bpm":96,"label":"合成节奏示意","label_en":"Synthesized rhythm","hint":"浏览器合成示意；不是模型输出或处理前后对比。","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```

这个合成组件只提供固定音符与等强度回放，用来辨认基本脉冲。它不能演示音源差异，也不包含前后版本；请把自己的 A–D 练习作为实际对照材料。
:::

::: en
## Rhythm control is not lining up every note

“Groove” and “a little swing” name an intention without saying which parts stay steady or which positions stand out. Correct notes and a plausible tempo can still sound like a metronome with better sounds. Control four layers: continuous pulse, accent hierarchy, relationships between parts, and local timing. Preserve the original and revise layer by layer; do not quantise everything first.

Model output, MIDI events and listening are different things. Equal MIDI start times do not guarantee simultaneous perceived attacks. A written 96 BPM does not guarantee bar nine stays there. Grid, metre and percentages are targets, not promises of exact compliance. Verify lock controls in the specific tool and accept exported MIDI or audio by measurement and listening.

## Read the diagram as a control chain

```image
{"src":"assets/images/rhythm-control.svg","alt":"节奏控制从四拍网格、重音层级、事件微时序和力度人性化四方面展开，按照先对齐、再重音、再微调、最后轻度人性化的顺序处理。","alt_en":"Rhythm control uses a four-beat grid, accent hierarchy, event microtiming and humanized velocity, in that order from alignment and accents to fine adjustment and light humanization.","caption":"自绘示意图：先建立稳定的网格与律动，微偏移数值只作示意，最终必须靠听感确认。","caption_en":"Original diagram: establish a stable grid and groove first; illustrative timing offsets must be confirmed by listening.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Follow the order rather than maximising every control: establish the pulse anchor, place accents and syncopation, then adjust millisecond offsets. If tempo keeps changing, repair it first; local edits cannot fix drift.

## Grid, accent, syncopation and swing

A **grid** divides time into nameable positions. In 4/4, each bar has four beats, each divisible into four sixteenths. At 96 BPM, a quarter note lasts 625 ms and a sixteenth about 39 ms. The grid is a coordinate system, not the whole score. Notes in one cell can form different hierarchies through velocity, timbre, duration and offsets. Aligned waveforms do not prove correctness; off-grid events are not automatically wrong.

An **accent** is an auditory level, not merely higher velocity. A kick, longer bass note or brighter hat may become an anchor. Establish the pulse before secondary positions; equal prominence on every sixteenth creates no pattern. Grouping may cross beats: hear strong–weak–secondary strong–weak rather than stressing every quarter note.

**Syncopation** places an important sound between expected accents or early, then lets a stable part restore the pulse. It may be an anticipated chord, a bass note on the “and”, or short notes plus rests. Kick, bass or harmony must provide a reference; simultaneous anticipation by every part creates disorder.

**Swing** changes the long–short proportion of an eighth-note pair. 50% is even, 58:42 is light swing, and about 67:33 approaches triplets. A DAW control may affect eighths or sixteenths and only selected notes, so check its documentation. Begin practice around 56%–62%, not as a universal style setting. Swing neither designs accents nor guarantees a shared feel.

## Microtiming, tempo drift and the humanising trade-off

**Microtiming** uses offsets of a few to a few tens of milliseconds. A slightly late snare may relax; an early closed hat may crisp up. The same offset on the kick can damage the pulse. Move a few decisive events and retain only useful changes. Name the grid reference and part: “whole part 10 ms late” differs from “snare on beats two and four 8 ms late”. Attack, sample zero point and routing latency affect perception; equal MIDI numbers do not ensure equal audible onsets.

**Tempo drift** differs from a fixed offset. An instrument repeating an 8 ms delay shows relative microtiming. A growing gap between bar-one and bar-nine downbeats suggests tempo or tempo-map trouble. Mark kick or bass downbeats at the opening and bars four, eight and sixteen against a target pulse. Unify a merely fast or slow whole piece; repair a splice jump; preserve coherent acceleration or deceleration. See [fixing tempo drift](../tempo-drift-fix/).

**Humanising** is not randomising every note. Random offsets damage pulse and cannot distinguish character from error. Repair obvious mistakes, establish velocity groups, then vary a few ornaments, bass connections or melodic releases. Combining velocity and duration often sounds more natural than shifting every onset. Change one variable and keep the original.

The **quantisation trade-off** depends on scope. With MIDI, work by part or selection, use tolerance, and correct only notes far from intended positions. Leave convincing anchors alone. Audio lacks independent note events, so slicing and stretching cost more and may harm transients. Tight grids help precise loops and layering; live, rubato or sophisticated swing writing needs room. Decide what survives before quantising.

## Part interaction: groove lives in relationships

Accurate solo parts can still drag together. Stacked kick-and-bass accents make pulse heavy without hierarchy; continuous hats mask lead syncopation; melody entering with every snare offers no dialogue. Check three roles: an anchor from kick or bass, an answer from snare or chords, and colour from hats or melody. Roles may exchange, but one must lead.

Solo each edited part, then add the others two and three at a time. Check stacked accents, inaudible weak positions and masking. Do not hide relationship problems with a global offset; move only the culprit. When every part is independently “free”, restore a shared reference. Relationships matter more than single-part grid neatness. See [MIDI post-editing](../midi-post-editing/).

## A testable rhythm prompt

This original teaching prompt is not model-specific or a promise of note-by-note execution:

```
Create a restrained four-bar funk instrumental rhythm targeting 96 BPM in 4/4. Keep the kick on a stable pulse and support it with bass roots and fifths. Let the snare answer on beats two and four, slightly behind for relaxation. Use light closed hats with eighth-note pairs around a 58:42 long-to-short ratio, avoiding equal prominence on every sixteenth. Add one short syncopated chord on a weak position, keep fills sparse for two bars, vary bar three slightly, and finish bar four cleanly. Preserve the pulse, do not accelerate across the section, and do not make every part anticipate together.
```

Measure tempo, mark every downbeat, confirm metre, then judge each part. If the tool accepts only style words, turn the roles into short phrases while retaining the anchor and syncopation. Prefer dedicated controls; text supplements them and never replaces measurement.

## DAW correction: diagnose before editing

1. **Preserve and align.** Save a copy and record source, date and actual tempo. Check that project tempo, metre, clip start and exported tempo do not conflict.
2. **Establish a reference.** Identify the pulse from stable kick or bass, place a target-tempo click, and mark a downbeat every four bars across at least four sections.
3. **Separate problems.** Log constant offset, local anticipation, continuing drift and splice jumps. Repair continuing errors first; reserve style offsets for microtiming.
4. **Quantise selectively.** For MIDI, work by part and selection, returning distant notes before listening for damaged swing. Prioritise anchors over ornaments and skip parts that work.
5. **Rebuild accents.** Design hierarchy before normalising velocity. Reduce excess hats, emphasise pulse and section changes, and make ghost notes support main hits.
6. **Adjust locally.** Try millisecond offsets separately on snare, hats or chords, one event class at a time. Compensate confirmed latency before expressive offsets; avoid global humanisation as a universal fix.
7. **Repair drift.** For changing downbeat spacing, use a tempo map or section stretching and inspect transients and tails at seams. Decide whether genuine acceleration should survive.
8. **Compare and archive.** Match loudness and randomise versions from the same opening. Record pulse, accents, syncopation, clarity and naturalness. Save values and version names; revert failures without overwriting the original.

## Before-and-after case: four bars at 96 BPM

This teaching setup is not a measured model result. **Before:** kick, bass, snare and hats sit on the grid; sixteenths share equal velocity and eighth hats are straight. The pulse is mechanical, the snare lacks hierarchy, and a weak-position chord disappears under continuous hats. Aligned does not mean propulsive.

**After:** retain the kick and bass skeleton. Keep the snare on beats two and four but move its perceived onset about 8 ms later; move selected closed hats about 6 ms earlier. Swing hat pairs around 58:42, separate main and passing velocities, add a quiet weak-position chord, and remove two excess hats in bar three. Do not shift the whole drum track or randomise every onset.

Ask whether pulse is clearer, snare feels more like an answer, syncopation is audible, and rests create breathing room. If extra swing weakens pulse, reduce it and shorten offsets. These are justified local decisions, not random noise.

## Acceptance: judge rhythm with evidence

Record target and actual tempo, metre, downbeat spacing every four bars, key onsets and lengths, stacked hits or gaps at seams, and loop-boundary movement. Numbers locate problems; no single threshold replaces musical judgement.

For blind listening, match loudness, hide labels and audition at least two loops. Ask whether the pulse is easy to find, accents repeat with variation, syncopation stays clear, drums and bass move together, microtiming sounds natural, later bars develop, and the return to bar one is smooth. Record specific bars and parts rather than “something feels off”.

Hard gates are appropriate tempo and form, no obvious wrong beats or broken joins, and a deliverable loop. Style gates cover groove, hierarchy and naturalness. Regenerate or change candidate when editing cannot repair the structure. Save measurements, listening conclusions and versions for retesting; see [evaluating generations](../evaluating-generations/).

## Exercise: create a rhythm with reasons

Take a four-bar rhythm in 4/4 at 96 BPM with three anchor parts. Mark kick pulse, snare response and weak-position syncopation. A keeps straight eighths and equal velocities; B changes only hat swing and accent hierarchy, leaving snare microtiming alone. Match loudness, randomise order, blind-listen, and note whether syncopation becomes clearer.

Make C by moving only the perceived snare onset on beats two and four about 8 ms later. Make D with slight humanising on ornament hats while preserving the anchor grid. Compare pulse, relaxation and mechanical feel; record what each change solved and damaged. Pass criteria are four playable exports, a bar-by-bar timing map and a single-variable record. Explaining why one version avoids excessive swing matters more than claiming “added human feel”. Choose the repair scope with [quantisation of generated parts](../quantization-of-generated-parts/).

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"s s s s s s s s s s s s s s s s","bpm":96,"label":"合成节奏示意","label_en":"Synthesized rhythm","hint":"浏览器合成示意；不是模型输出或处理前后对比。","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```

This component supplies only fixed notes and equal-strength playback for identifying the basic pulse. It does not demonstrate library differences or include before-and-after versions; use your own A–D exercise as the actual comparison material.
:::
