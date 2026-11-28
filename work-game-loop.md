---
id: "work-game-loop"
site: "ai"
cat: "K"
title: "游戏循环"
title_en: "A Game Loop"
summary: "循环点、分层与状态切换，比音乐本身更容易出问题"
summary_en: "Loop points, layers and state changes break more often than the music itself."
level: "core"
tags: ["游戏", "循环", "分层", "中间件"]
tags_en: ["game", "loops", "layers", "middleware"]
alias: ["游戏循环", "游戏配乐", "game loop", "无缝循环"]
order: 4
tool_kind: "guide"
tool_vendor: "—"
tool_form: "案例"
tool_platforms: ["通用"]
tool_price: "不适用"
tool_jobs: ["游戏音频", "循环制作", "交互分层"]
tool_verified: "2026-10-30"
links: ["[[glossary:stems]]", "[[glossary:tempo]]", "[[glossary:reverb]]"]
instances: []
sources:
  - https://www.fmod.com/docs/2.04/studio/authoring-events.html
  - https://www.fmod.com/docs/2.04/studio/glossary.html
updated: "2026-11-28"
example_mode: "references"
example_basis: "游戏循环必须在运行时验证循环区域、过渡和尾音行为；线性播放一段音乐无法证明首尾无缝、状态切换正确或引擎事件配置有效，因此本页以可核查的工程步骤为证据。"
---

::: zh
一段三十到九十秒的战斗或探索音乐要能无缝循环，还要分成几层供状态切换。展示版好听不等于引擎里可用：同一段素材会被程序重复调用几百次，任何接缝都会被玩家听出来。本页按循环、分层、状态、运行时验收四步组织，所有结论都能在工程中复现。

## 需求长什么样

策划会给 BPM、段落长度与进入时机。交付物通常是三到五条分层素材、一条完整混音、一份状态表与一份授权说明。游戏在不同机器上运行，文件格式、采样率与循环点由引擎决定。循环长度必须落在整小节，状态切换要按事件触发，而不是靠人工在混音里剪一个漂亮版本。

## 读者前提与学习目标

前提：你能导出整小节音频，知道项目的目标 BPM，并能访问目标引擎或中间件。学完后你应能做到四件事：把循环点放在零交叉且长度为整小节；把素材拆成可独立播放的层；在中间件里设状态切换与淡入淡出；连续听二十遍仍能找出咔哒、错拍与尾音叠加。

## 工具与权利边界

先生成整段素材，再在编辑软件里裁切分层与处理接缝；分离工具只适合处理参考曲，不该拿来拆自己的成品。中间件负责循环、状态与实时参数。授权要覆盖游戏全球发行与后续更新，宣传片许可不能自动延伸到游戏本体。平台条款不等于著作权转让书，本文的检查清单也不构成法律保证。

## 可执行步骤

1. 确认 BPM、循环长度与层数，文件名里带上 BPM 与小节数。
2. 逐层生成：底鼓与贝斯、和声垫、旋律、打击；每层导出同一长度。
3. 每层裁到整小节，循环点落在零交叉，清掉尾部混响残留。
4. 连续试听二十遍，修掉咔哒与多余尾音，再单独听每一层。
5. 标注 loop start 与 loop end，导入中间件建立事件与状态。
6. 设置状态切换的淡入淡出，按触发条件测试进入与退出。
7. 导出运行时资产，记录采样率、格式与校验值。

## 图示：展示版不等于引擎版

```image
{"src":"assets/images/game-audio-loop.svg","alt":"游戏音频从循环、分层、状态切换进入中间件，再经过延迟、断网、长时运行与故障切换验收，最后交付运行时资产。","alt_en":"Game audio moves from loops and layers through state switching and middleware, then latency, offline, long-run and failover testing before runtime delivery.","caption":"自绘示意图：展示版好听不等于引擎里可用。","caption_en":"Original diagram: a polished demo is not proof of engine-ready audio.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：战斗与探索两段

一个探索场景用四层：底鼓贝斯、和声垫、拨弦、环境打击；进入战斗时保留前两层，加入战斗鼓与铜管层。探索循环八小节，战斗循环也是八小节，二者共享同一 BPM 与调性。切换淡入淡出设为 1 秒，触发点落在小节线。连续播放探索层二十遍无咔哒；从探索切到战斗三次，鼓点没有跳拍。各状态响度差控制在 2 LU 内。导出 48 kHz、24 bit 文件，中间件里保留事件名与版本记录。授权写明覆盖游戏本体、后续更新与全球发行；若只写了预告片，就要重新确认。

## 失败案例与排查

- 尾音被硬切，循环点有咔哒：缩短混响尾，把循环点移到零交叉，必要时用短交叉淡化。
- 速度有漂移，十遍后开始错拍：回到单一 BPM 网格重新量化，不要靠手工拉伸拼接。
- 层与层没对齐，切换时鼓点跳一下：统一起始小节，检查每层是否有静音头。
- 混响尾太长，接缝处越叠越厚：把长尾放进单独的事件，不在循环层内累积。
- 状态切换听不出层次：先只改一层，确认触发条件与淡入淡出，再逐层加回。
- 采样率不匹配导致变调：导出与导入统一为引擎要求的采样率，记录校验值。

## 练习与验收标准

做一段八小节循环，拆成三层，并在中间件里设置两个状态。验收标准是循环长度为整小节、BPM 与策划一致；连续二十遍无咔哒、接缝无可闻断层；每层单独播放成立且相位对齐；层数不超过四层；切换淡入淡出在 0.5 到 2 秒；状态间响度差不超过 2 LU；导出格式与采样率符合引擎要求；授权覆盖游戏本体与后续更新。再用十分钟的试玩记录检查是否有延迟、断音或状态卡住；任何一项不满足就回到对应步骤，而不是在成品上继续叠加效果。
:::

::: en
A thirty-to-ninety-second combat or exploration cue has to loop seamlessly and split into layers for state changes. A polished demo is not proof of engine-ready audio: the same asset is called hundreds of times, and any seam will be heard. This page organises the work into loop, layers, states and runtime acceptance, with checks that can be reproduced in the session.

## What the brief looks like

The designer sets tempo, bar length and entry timing. Deliverables are usually three to five layers, one full mix, a state sheet and a rights note. The game runs on many machines, and the engine dictates format, sample rate and loop points. Loop length must fall on a whole bar, and state changes must follow events rather than a beautifully edited linear render.

## Prerequisites and learning goals

You can export whole-bar audio, you know the target tempo, and you have access to the target engine or middleware. By the end you should be able to place loop points on zero crossings at whole-bar length; split material into layers that stand alone; define state transitions and fades in middleware; and still find clicks, drift and tail build-up after twenty consecutive passes.

## Tools and rights boundaries

Generate the source material first, then edit layers and seams in a production session. Separation tools belong on references, not on your own finished mix. Middleware handles loops, states and runtime parameters. The licence must cover worldwide release and later updates; a trailer licence does not automatically extend to the game. Platform terms are not a copyright assignment, and this checklist is not legal advice.

## Executable steps

1. Confirm tempo, loop length and layer count, and carry tempo and bar count in the file name.
2. Generate layer by layer: kick and bass, pad, melody, percussion; export all at one length.
3. Trim each to whole bars, place loop points on zero crossings, and clear reverb residue at the tail.
4. Listen through twenty times, remove clicks and stray tails, then audition each layer alone.
5. Mark loop start and loop end, then build events and states in middleware.
6. Set transition fades and test entry and exit against their trigger conditions.
7. Export runtime assets and record format, sample rate and checksums.

## Diagram: a demo is not the engine

```image
{"src":"assets/images/game-audio-loop.svg","alt":"游戏音频从循环、分层、状态切换进入中间件，再经过延迟、断网、长时运行与故障切换验收，最后交付运行时资产。","alt_en":"Game audio moves from loops and layers through state switching and middleware, then latency, offline, long-run and failover testing before runtime delivery.","caption":"自绘示意图：展示版好听不等于引擎里可用。","caption_en":"Original diagram: a polished demo is not proof of engine-ready audio.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: exploration and combat

An exploration scene uses four layers: kick and bass, pad, plucks and light percussion. Combat keeps the first two and adds drums and brass. Both loops are eight bars at the same tempo and key. Transitions fade over one second on the bar line. The exploration layer survives twenty passes without a click; three transitions into combat show no drum jump. States stay within 2 LU of each other. Files are exported at 48 kHz and 24 bit, with event names and versions recorded in middleware. The licence names the game, later updates and worldwide release; if it names only a trailer, confirm again before shipping.

## Failure cases and troubleshooting

- A tail is hard-cut and the loop clicks: shorten the reverb tail, move the loop point to a zero crossing, or add a short crossfade.
- Tempo drifts and the tenth pass is off the beat: return to one tempo grid and quantise; do not stretch and splice by hand.
- Layers are not aligned and drums jump on a switch: use one start bar for every layer and check for silent leaders.
- Reverb tails stack at the seam: place long tails in a separate event rather than accumulating them in the loop layer.
- State changes have no audible depth: change one layer first, verify triggers and fades, then add the rest.
- Sample-rate mismatch shifts pitch: export and import at the engine's required rate and record checksums.

## Exercise and acceptance criteria

Build an eight-bar loop, split it into three layers and define two states in middleware. Pass when the loop is a whole number of bars at the agreed tempo; twenty passes produce no click; every layer stands alone and stays phase-aligned; there are no more than four layers; transitions fade over 0.5 to 2 seconds; states differ by no more than 2 LU; exported format and rate match the engine; and the licence covers the game and later updates. Then run a ten-minute play session and check for latency, dropouts or stuck states. If any item fails, return to the corresponding step instead of stacking more effects on the finished mix.
:::
