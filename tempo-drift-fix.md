---
id: "tempo-drift-fix"
site: "ai"
cat: "C"
title: "速度漂移修复"
title_en: "Fixing Tempo Drift"
summary: "先分清拼接错位与演奏伸缩，再决定拉伸还是重生成。"
summary_en: "Tell a bad splice from expressive timing before choosing between stretching and regenerating."
level: "core"
tags: ["速度", "漂移", "对齐", "拼接"]
tags_en: ["tempo", "drift", "alignment", "splicing"]
alias: ["速度漂移", "对速", "tempo drift"]
order: 132
links: ["[[glossary:tempo]]", "[[glossary:rubato]]", "[[glossary:meter]]"]
instances: []
sources:
  - https://www.ableton.com/en/live-manual/12/audio-clips-tempo-and-warping/
  - https://www.ableton.com/en/live-manual/12/live-audio-effect-reference/
updated: "2026-11-28"
example_mode: "references"
example_basis: "速度漂移修复需要测出实际节拍位置，并记录拉伸算法、标记移动与算法伪影；播放稳定节拍的其他曲目不能证明原始音频已被修复或没有产生瞬态软化。"
---

::: zh
整轨量化之后，鼓点是对上了，副歌却比主歌早半拍，接缝处像被人拽了一下。速度问题至少有三类，修法完全不同。本页不拿另一条节奏稳定的曲子当证据，而是用节拍器、逐段落点和波形瞬态间距来定位漂移，并记录每一次拉伸的参数。

## 问题：先分清三种不齐

第一类是整曲比目标略快或略慢，属于全局速度估计偏差；第二类是段落拼接时拍点没对齐，属于局部跳变；第三类是演奏本身的渐慢与抢拍，属于表达。前两类要修，第三类常常不该动。把三类混在一起整轨量化，看似把鼓点对上了，实际上把段落之间的呼吸也抹平了。判断属于哪一类，靠的是测量，不是听感印象：先看漂移是渐变还是跳变，再看偏离是否每次都一样。

## 读者前提与学习目标

前提：有一条可编辑的音频素材、一个节拍器轨和一个能显示波形与瞬态的编辑环境。学完后你应能做到四件事：用节拍器找出第一处偏离的小节；区分渐变漂移与拼接跳变；按代价从低到高选择修法；判断哪些偏离属于表达而不该被修直。

## 检测：每八小节对一次首拍

- 铺一条节拍器轨，从头到尾听，记下第一次偏离的小节
- 每八小节标一次首拍，偏差超过十毫秒就记录
- 在拼接点前后各听两拍，检查重音是否叠在一起
- 贝斯与底鼓单独听，判断是整体漂移还是个别音错位
- 看波形上的瞬态间距，确认漂移是渐变还是跳变
- 修完从头听两遍，确认段落之间的相对速度没变

渐变多半来自生成时的速度估计，跳变多半来自拼接。两者的修法不同，先分清再动手；十毫秒是便于记录的门槛，不是音质合格线。

## 可执行步骤：按代价排序的修法

1. 最省事：重生成边界两小节，让模型在同一速度下自己接上；前提是提示与种子可复现。
2. 其次：切片对齐，切在静音或鼓点上，移动整段，接缝处补极短交叉淡化。
3. 再做：用 tempo map 逐段落点修正，不改全局速度。
4. 最后：时间拉伸。拉伸超过百分之二，瞬态会变软、音色会发闷，用完必须盲听对照。
5. 不要：整轨量化。它会把渐慢、抢拍和段落之间的呼吸一起抹平。
6. 记录：写下算法、拉伸比例、标记移动的位置与试听结论，便于回退。
7. 复核：修完从顶到底听两遍，再带画面或节拍器听一遍，确认没有引入新伪影。

## 图示：节奏控制四层

```image
{"src":"assets/images/rhythm-control.svg","alt":"节奏控制从四拍网格、重音层级、事件微时序和力度人性化四方面展开，按照先对齐、再重音、再微调、最后轻度人性化的顺序处理。","alt_en":"Rhythm control uses a four-beat grid, accent hierarchy, event microtiming and humanized velocity, in that order from alignment and accents to fine adjustment and light humanization.","caption":"自绘示意图：先建立稳定的网格与律动，微偏移数值只作示意，最终必须靠听感确认。","caption_en":"Original diagram: establish a stable grid and groove first; illustrative timing offsets must be confirmed by listening.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一次拼接跳变的定位

一段两分钟的生成素材在四十秒处听起来被拽了一下。先铺节拍器，第一次偏离出现在第 21 小节；每八小节标一次首拍，前 20 小节偏差都在十毫秒内，第 21 小节突然偏了十八毫秒，说明是跳变而不是渐变。在 39.8 到 40.2 秒之间看波形，两处军鼓瞬态叠在一起，确认是拼接点没对齐。修法按代价排序：先用同一提示与种子重生成第 20 到 22 小节，接缝消失，无需拉伸。若无法重生成，就在静音处切片对齐并补二十毫秒交叉淡化；时间拉伸列在最后，因为百分之三的拉伸让镲片明显发闷。修完从头听两遍，副歌与主歌的相对速度保持不变。

| 环节 | 观测 | 结论 |
|---|---|---|
| 节拍器 | 首次偏离在第 21 小节 | 局部问题 |
| 每八小节首拍 | 第 21 小节偏 18 毫秒 | 跳变非渐变 |
| 波形 | 两处军鼓瞬态重叠 | 拼接点 |
| 修法 | 重生成边界两小节 | 接缝消失 |
| 复核 | 全曲两遍 | 相对速度未变 |

## 失败案例与排查

- 整轨量化后鼓点对了但音乐死了：回到分段 tempo map，恢复渐慢与抢拍。
- 越到后面越偏：渐变来自速度估计，逐段落点修正而不是移动整段。
- 接缝像被拽：查拼接点前后两拍的重音，先重生成边界再考虑切片。
- 拉伸后镲片发闷、瞬态变软：拉伸比例过大，回退并改用重生成或切片对齐。
- 三连音被修直：复合拍不该按四拍网格对齐，参见[速度、调性与曲式](../tempo-key-and-form-in-prompts/)。
- 真正的渐慢被抹平：判断标准是偏离是否每次都一样，不一样就是表达。
- 修完没有复听全曲：段落之间的相对速度可能被改动，必须从顶到底听两遍。

## 练习与验收标准

选一段有两处可疑接缝的九十秒素材，交付一份八小节首拍偏差表、一张波形瞬态截图说明、一份按代价排序的修法记录和一段修后全曲复听结论。验收标准是：写清第一次偏离的小节与偏差毫秒数；明确判定渐变还是跳变；先尝试重生成边界，再考虑切片与拉伸；所有拉伸比例、算法与标记移动都有记录；三连音与真实渐慢未被修直；修后从头听两遍且段落相对速度不变。做到这些，你修的就是对接错误，而不是把演奏的呼吸一起抹掉。
:::

::: en
Quantise a whole track and the drums line up, yet the chorus arrives half a beat before the verse and the seam feels yanked. Tempo trouble comes in at least three forms, and their fixes differ completely. This page never uses another rhythmically stable track as evidence; it locates drift with a click, per-section downbeat marks and waveform transient spacing, and records the parameters of every stretch.

## The problem: three kinds of misalignment

First, the whole piece runs slightly fast or slow: a global tempo-estimation error. Second, a splice lands off the beat: a local jump. Third, the performance itself pushes and pulls: expression. The first two need repair; the third usually does not. Treating all three with a blanket quantise makes the drums align but erases the breathing between sections. Classifying them relies on measurement, not impression: decide whether drift is gradual or a jump, then whether the deviation repeats identically each time.

## Prerequisites and learning goals

You need an editable audio clip, a click track and an editor that shows waveforms and transients. By the end you should be able to find the first drifting bar with a click; distinguish gradual drift from a splice jump; choose fixes from cheapest to most expensive; and recognise which deviations are expression and should be left alone.

## Detect it by checking the downbeat every eight bars

- Lay a click under the whole track and note the first bar that drifts
- Mark the downbeat every eight bars and log any offset beyond ten milliseconds
- Listen two beats either side of every splice for stacked accents
- Solo bass and kick to separate overall drift from a single misplaced hit
- Read transient spacing in the waveform to see whether drift is gradual or a jump
- After the repair, listen twice from the top and confirm the relative tempo between sections is unchanged

Gradual drift usually comes from tempo estimation during generation; a jump usually comes from splicing. The fixes differ, so identify the kind first. Ten milliseconds is a convenient logging threshold, not a quality pass mark.

## Executable steps: fixes ordered by cost

1. Cheapest: regenerate the two bars around the boundary so the model joins at one tempo, provided the prompt and seed are reproducible.
2. Next: slice alignment, cutting on silence or a drum hit, moving the whole section and adding a very short crossfade at the seam.
3. Then: correct section by section with a tempo map instead of changing the global tempo.
4. Last: time-stretching. Beyond about two percent transients soften and the tone dulls, so always compare blind afterwards.
5. Avoid: blanket quantisation, which erases ritardando, pushing and the breathing between sections.
6. Record: write down the algorithm, stretch ratio, marker moves and listening verdict so the change can be undone.
7. Verify: listen twice from the top, then once with picture or a click, and confirm no new artefact appeared.

## Diagram: four layers of rhythm control

```image
{"src":"assets/images/rhythm-control.svg","alt":"节奏控制从四拍网格、重音层级、事件微时序和力度人性化四方面展开，按照先对齐、再重音、再微调、最后轻度人性化的顺序处理。","alt_en":"Rhythm control uses a four-beat grid, accent hierarchy, event microtiming and humanized velocity, in that order from alignment and accents to fine adjustment and light humanization.","caption":"自绘示意图：先建立稳定的网格与律动，微偏移数值只作示意，最终必须靠听感确认。","caption_en":"Original diagram: establish a stable grid and groove first; illustrative timing offsets must be confirmed by listening.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: locating a splice jump

A two-minute generated clip sounds yanked at forty seconds. Lay a click and the first deviation appears at bar 21; marking downbeats every eight bars, the first twenty bars stay within ten milliseconds while bar 21 jumps eighteen, so this is a jump rather than gradual drift. Looking at the waveform between 39.8 and 40.2 seconds, two snare transients stack, confirming a misaligned splice. Apply fixes in cost order: regenerate bars 20 to 22 with the same prompt and seed, and the seam disappears with no stretching. If regeneration is unavailable, slice on silence and add a twenty-millisecond crossfade; time-stretching stays last because a three-percent stretch makes cymbals audibly dull. Listen twice from the top afterwards, with the relative tempo of chorus and verse unchanged.

| Stage | Observation | Conclusion |
|---|---|---|
| Click | First deviation at bar 21 | Local problem |
| Downbeats every 8 bars | Bar 21 off by 18 ms | Jump, not gradual |
| Waveform | Two snare transients stack | Splice point |
| Fix | Regenerate boundary bars | Seam gone |
| Verification | Two full listens | Relative tempo unchanged |

## Failure cases and troubleshooting

- Quantise makes the drums right but the music dead: return to a per-section tempo map and restore push and pull.
- Drift grows towards the end: gradual error from tempo estimation, so map sections rather than moving whole chunks.
- A seam feels yanked: check accents either side and regenerate the boundary before slicing.
- Cymbals get dull and transients soften after stretching: the ratio is too large; undo and use regeneration or slice alignment.
- Triplets get straightened: compound metre should not be forced onto a four-beat grid; see [tempo, key and form](../tempo-key-and-form-in-prompts/).
- A genuine ritardando is erased: if the deviation does not repeat identically, it is expression.
- No full listen after repair: relative tempo between sections may have changed, so listen twice from the top.

## Exercise and acceptance criteria

Take a ninety-second clip with two suspicious seams and submit a table of downbeat offsets every eight bars, a description of the waveform transients, a cost-ordered repair record and a post-repair full listen. Pass when the first drifting bar and its offset in milliseconds are written down; the drift is classified as gradual or a jump; boundary regeneration was tried before slicing and stretching; every stretch ratio, algorithm and marker move is recorded; triplets and a real ritardando remain untouched; and two full listens confirm unchanged relative tempo. Then you have repaired a join instead of erasing the performance's breathing.
:::
