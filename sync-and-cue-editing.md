---
id: "sync-and-cue-editing"
site: "ai"
cat: "F"
title: "同步与 cue 剪辑"
title_en: "Sync and Cue Editing"
summary: "切点要落在乐句收尾，不要切在重音和混响里。"
summary_en: "Cut at the end of a phrase, never on an accent or inside a reverb tail."
level: "core"
tags: ["同步", "剪辑", "乐句", "速度映射"]
tags_en: ["sync", "cue editing", "phrasing", "tempo map"]
alias: ["对画面", "cue 剪辑", "sync editing"]
order: 5
links: ["[[glossary:tempo]]", "[[glossary:cue]]"]
instances: []
sources:
  - https://support.apple.com/en-ie/guide/logicpro/lgcpfff75e20/mac
  - https://helpx.adobe.com/premiere/desktop/add-audio-effects/apply-audio-effects/remix-in-premiere.html
updated: "2026-11-28"
example_mode: "references"
example_basis: "同步与 cue 剪辑依赖画面帧率、时间码、标记和实际切点，需要对同一段画面与音乐做受控对齐；离开视频只播放音乐，不能验证命中点、时长或改版后的同步关系。"
---

::: zh
把生成音乐贴到画面上，最常见的错是按镜头的秒数硬切，切在乐句中间、重音上或者混响尾巴里。观众说不清哪里不对，只觉得廉价。本页不把某段音乐的播放当证据，而是用画面帧率、时间码、标记和实际切点来判断同步是否成立。改一版再切一次，问题往往挪到别处，因为素材本身没有给切点留位置。

## 问题：按画面长度硬切，切在乐句中间

看到镜头长三秒四帧，就把音乐截成三秒四帧，这是把音乐当填充物。切点落在句中，听感是被打断；落在句尾最后一拍之后，听感是“说完”。更麻烦的是生成素材常常没有明确终止，段落之间是渐变的，越想找干净落点越找不到。结果每改一版都重新硬切一次，问题从副歌挪到间奏。同步关系只有在画面与音乐同时播放、并按帧核对时才能验证，单独播放音乐说明不了任何命中点。

## 读者前提与学习目标

前提：有一段带时间码的画面、一份可编辑的音乐素材，以及一个能显示帧与时间码的编辑或 DAW 环境。学完后你应能做到四件事：数清乐句并标出可用落点；为 rubato 素材建立 tempo map；按“先伸缩音乐、后裁画面”的顺序处理；在改版后重新核对命中点与时长，并把切点理由写进 brief。

## 机制：乐句句法、tempo map 与终止

音乐有句法，四小节、八小节为一个单位，重音落在强拍，收尾落在终止。速度稳定的素材可以直接对网格，带 rubato 的演奏必须先做 tempo map，否则越到后面偏得越多。切点避开镲、定音鼓和混响长的音符，宁可早半拍收在干声上。需要缩短时，删掉一个完整乐句好过截掉两秒；需要延长时，复制一段并做配器变化，不要拉长最后一个音。对白盖住的段落可以粗切，音乐露出来的地方才值得精切。把落点写进[音乐 Brief 模板](../music-brief-template/)的验收栏，下一版才知道该保住什么。

## 可执行步骤

1. 锁画面：先定版画面，记下帧率、时间码起点和所有候选切点。
2. 数乐句：从头数清四小节／八小节单位，标出每个可能的落点。
3. 建 tempo map：给每条素材标出强拍；有 rubato 就逐段落点，不用整轨单一速度。
4. 对齐重音：把音乐重音对齐到画面事件（转场、动作落点），先粗后细。
5. 选落点：优先在句尾之后收；避开镲、长混响与渐入渐出的段落。
6. 改长度：先伸缩音乐，再裁画面；缩短删整句，延长复制段并改配器。
7. 复听：带画面从头到尾放一遍，重点听音乐露出来的几处。
8. 记理由：把每个切点的帧号、乐句位置和选择理由写进 brief 与版本记录。

## 图示：Brief 里的切点约定

```image
{"src":"assets/images/music-brief-template.svg","alt":"音乐 Brief 模板包含用途、受众、时长、结构、声音、输入、交付和验收八项，随后冻结需求、对比候选并逐次只修改一个变量。","alt_en":"A music brief covers purpose, audience, duration, structure, sound, inputs, delivery and acceptance, followed by frozen requirements, candidate comparison and single-variable iteration.","caption":"自绘示意图：先把共同验收的标准写清楚，再开始生成音乐。","caption_en":"Original diagram: define shared acceptance criteria before generating music.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：30 秒广告的三次落点

一条三十秒广告需要在 5 秒、17 秒和 29 秒处落点。素材是四小节一组的稳定段落，画面初版在 5 秒处转场。按原始长度直接切，5 秒落在第三小节的重音上，听感被截断。改法是把转场画面后移到第四小节结束的 5 秒 12 帧，音乐不用改；17 秒处删除一个完整四小节乐句，把长度缩到目标；29 秒处原本有长混响尾，提前半拍收在干声上，再补一帧的余量。复听时带画面走一遍，三个落点都不再被听成“切掉”。若客户坚持画面不能动，就换一条乐句结构匹配的素材，而不是继续对同一段做微切。

| 落点 | 初版问题 | 处理 | 复核 |
|---|---|---|---|
| 5 秒 | 切在重音上 | 画面后移到 5 秒 12 帧 | 通过 |
| 17 秒 | 多出四小节 | 删一个完整乐句 | 通过 |
| 29 秒 | 长混响尾 | 提前半拍收干声 | 通过 |

## 失败案例与排查

- 切点总在重音上：先数乐句再定切点，别按镜头秒数截。
- 改版后问题挪位：说明素材没留落点，换素材或冻结画面后再精切。
- 结尾被切断：避开长混响与渐弱，早半拍收在干声上。
- 越到后面越偏：rubato 素材没建 tempo map，参见[速度漂移修复](../tempo-drift-fix/)。
- 拉长后最后一个音发虚：改为复制段落并做配器变化，不要时间拉伸尾音。
- 对白下也精修：对白盖住处可粗切，把精力放在音乐露出的几处。
- 只听音乐判断同步：必须带画面按帧核对，单独播放说明不了命中点。

## 练习与验收标准

取一段三十秒画面和一段可编辑音乐，交付一份落点表（含帧号与乐句位置）、一份 tempo map、一段带画面的复听结论和一份 brief 修订记录。验收标准是：帧率与时间码起点写明；每个切点都有乐句依据且避开重音与长混响；rubato 段落有逐段落点；长度变化采用删整句或复制段而非拉伸尾音；带画面从头复听一遍且三个落点都通过；切点理由进 brief，下一版可复现。做到这些，改版时就不用重新猜切点在哪里。
:::

::: en
Fitting generated music to picture, the commonest mistake is cutting to the shot's exact length, which puts the cut inside a phrase, on an accent, or in a reverb tail. Viewers cannot name the problem, they just find it cheap. This page uses frame rate, timecode, markers and actual cut points as evidence, never the playback of a piece of music on its own. Re-cut a new version and the fault moves somewhere else, because the material never left room for a cut.

## The problem: cutting to picture length

Seeing a shot that runs three seconds four frames and trimming the music to match treats music as filler. A cut inside a phrase feels interrupted; a cut after the last beat of a phrase feels finished. Generated cues often lack a clear cadence and change gradually between sections, so the cleaner the landing you want, the harder it is to find. Every new version then gets a fresh hard cut, and the fault moves from the chorus to the interlude. Sync can only be verified with picture and music playing together and checked frame by frame; playing the music alone establishes no hit point at all.

## Prerequisites and learning goals

You need a locked picture with timecode, editable music, and an editor or DAW that shows frames and timecode. By the end you should be able to count phrases and mark usable landings; build a tempo map for rubato material; work in the order stretch music first, trim picture second; and recheck hit points and length after a revision while writing the reasons into the brief.

## How it works: phrasing, tempo map and cadence

Music has syntax, in units of four or eight bars, with accents on strong beats and endings on cadences. Material at a steady tempo can be cut against the grid, while a performance with rubato needs a tempo map first or the drift grows with every bar. Keep cuts away from cymbals, timpani and long reverb, and prefer ending half a beat early on dry sound. To shorten, remove a whole phrase rather than chopping two seconds. To lengthen, repeat a section with a change of orchestration instead of stretching the last note. Cuts only matter where music is exposed; under dialogue they can be rough. Put the landings in the acceptance column of the [music brief template](../music-brief-template/) so the next version knows what to preserve.

## Executable steps

1. Lock the picture: fix the edit first and record frame rate, timecode start and all candidate cut points.
2. Count phrases: mark every possible landing in four- or eight-bar units.
3. Build a tempo map: mark strong beats for each cue; for rubato, place a point per section rather than one global tempo.
4. Land the accents: align musical accents to picture events such as transitions and action hits, coarse first, fine later.
5. Choose landings: end after a phrase where possible; avoid cymbals, long reverb and gradual fades.
6. Change length: stretch music before trimming picture; shorten by deleting a whole phrase, lengthen by repeating with new orchestration.
7. Review: play the whole sequence with picture, focusing on the exposed passages.
8. Record reasons: write frame number, phrase position and the reason for each cut into the brief and version log.

## Diagram: cut points in the brief

```image
{"src":"assets/images/music-brief-template.svg","alt":"音乐 Brief 模板包含用途、受众、时长、结构、声音、输入、交付和验收八项，随后冻结需求、对比候选并逐次只修改一个变量。","alt_en":"A music brief covers purpose, audience, duration, structure, sound, inputs, delivery and acceptance, followed by frozen requirements, candidate comparison and single-variable iteration.","caption":"自绘示意图：先把共同验收的标准写清楚，再开始生成音乐。","caption_en":"Original diagram: define shared acceptance criteria before generating music.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: three landings in a 30-second spot

A thirty-second ad needs landings at five, seventeen and twenty-nine seconds. The cue is built from steady four-bar units and the first cut of picture falls at five seconds. Cutting at the raw length puts five seconds on an accent in the third bar, and it feels chopped. Move the transition picture to the end of the fourth bar at five seconds twelve frames, leaving the music untouched; at seventeen seconds delete one complete four-bar phrase to reach the target length; at twenty-nine seconds the cue carries a long reverb tail, so end half a beat early on dry sound and add one frame of tolerance. Review with picture throughout and none of the three landings reads as a cut-off. If the client refuses to move the picture, swap in material whose phrase structure fits instead of micro-cutting the same cue again.

| Landing | Initial problem | Action | Review |
|---|---|---|---|
| 5 s | Cut on an accent | Move picture to 5 s 12 f | Pass |
| 17 s | One extra four-bar phrase | Delete a whole phrase | Pass |
| 29 s | Long reverb tail | End half a beat early, dry | Pass |

## Failure cases and troubleshooting

- Cuts keep landing on accents: count phrases before choosing cuts, not shot seconds.
- The fault moves after a revision: the material has no landing; change material or freeze picture before fine cuts.
- The ending is chopped: avoid long reverb and fades, and end half a beat early on dry sound.
- Drift grows towards the end: no tempo map for rubato material; see [fixing tempo drift](../tempo-drift-fix/).
- The last note sounds thin after stretching: repeat a section with new orchestration instead of time-stretching the tail.
- Fine-cutting under dialogue: rough cuts are fine there; spend effort where music is exposed.
- Judging sync from music alone: always verify with picture frame by frame; audio alone proves no hit point.

## Exercise and acceptance criteria

Take thirty seconds of picture and an editable cue, and submit a landing table with frame numbers and phrase positions, a tempo map, a review conclusion with picture and a brief revision record. Pass when frame rate and timecode start are stated; every cut has a phrase reason and avoids accents and long reverb; rubato passages have per-section points; length changes delete or repeat whole phrases rather than stretching the tail; a full picture review passes all three landings; and the reasons are in the brief so the next version can be reproduced. Then a revision no longer means guessing where the cuts go.
:::
