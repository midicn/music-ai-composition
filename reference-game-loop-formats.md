---
id: "reference-game-loop-formats"
site: "ai"
cat: "F"
title: "游戏循环格式对照"
title_en: "Game Loop Format Reference"
summary: "对照循环、分层与状态切换等运行时音频形态的判据与适用边界。"
summary_en: "Compare runtime audio options — loops, layers and state transitions — by criteria and fit boundaries."
level: "core"
tags: ["游戏音频", "循环", "状态切换", "中间件", "运行时"]
tags_en: ["game audio", "loop", "state transition", "middleware", "runtime"]
alias: ["游戏循环格式", "循环音频对照", "game loop formats"]
order: 320
links: []
instances: []
example_mode: "references"
example_basis: "本页依据中间件文档、循环接缝检查与运行时验收流程横向对照各类格式，不用展示版试听或浏览器合成作为引擎可用性的证据；易变功能按核验日记录。"
sources:
  - https://www.fmod.com/docs/2.04/studio/authoring-events.html
  - https://www.fmod.com/docs/2.04/studio/glossary.html
  - https://www.audiokinetic.com/
updated: "2026-11-29"
tool_verified: "2026-11-29"
---

::: zh
## 需求或问题

游戏音频的展示版听起来完整，进引擎后却常出现接缝、对不上状态或在目标机器上跑不稳。原因往往不是素材不好，而是交付形态与实际触发方式不匹配：需要随场景变化的情绪层被拼成一条长循环，需要精确对齐的镜头点被交给随机播放。本页把常见运行时音频形态放进同一张对照表，先讲判据再讲适用边界。交付时的字段做法可接[游戏音频交付表](../game-audio-handoff-sheet/)。

## 前提与学习目标

本页面向要把循环与状态音频交给引擎侧的人。前提是你已有可导出的音频素材、能读一份事件命名规则、并能在目标平台做一次实机测试。读完应能按触发方式选形态，写出接缝、资源与验收的判据，并说清展示版试听为什么不能替代运行时验收。

## 约束与证据边界

本页只讲可核查的流程与规格，不宣称任何中间件当前具备某种功能，也不给永久价格。事件、循环与状态切换的定义以所用中间件的公开文档为准；本机演示只解释概念，不是引擎证据。运行时资源占用按目标平台当次预算确定，不引用他项目的数字。浏览器实时合成的节奏只用于说明事件网格，不是模型输出。易变事实按核验日记录，过期重新核对。

## 对照维度与判据

先固定维度，再填判据。每一行都应落到事件文档、实机记录或一次可重复的试听，不能填的写 unknown 并指定补证据的人。

| 维度 | 判据 | 可核查的证据 |
|---|---|---|
| 触发 | 谁决定何时开始、循环与结束 | 事件文档与引擎侧触发记录 |
| 接缝 | 循环点与切换点是否听不出断点 | 接缝逐帧试听记录 |
| 运行时资源 | 内存、声道与并发占用 | 目标平台的预算表 |
| 可改性 | 能否单独换一层或一段 | 在中间件里改动一次 |
| 验收 | 延迟、断网、长时运行与故障切换 | 实机测试记录 |

再按形态对照适用与不适用场景：

| 运行时形态 | 适用 | 不适用 |
|---|---|---|
| 单次循环片段 | 环境底噪、短促重复动作 | 需要随状态变化的情绪层 |
| 分层循环 | 强度渐变、战斗与探索切换 | 每次进入都要精确对齐的镜头点 |
| 状态切换片段 | 剧情节点、明确段落转换 | 高频随机触发的碎片音效 |
| 中间件事件 | 参数控制、随机与可观测 | 只需一条静态文件的平台 |

## 图示：运行时验收

```image
{"src":"assets/images/game-audio-loop.svg","alt":"游戏音频从循环、分层、状态切换进入中间件，再经过延迟、断网、长时运行与故障切换验收，最后交付运行时资产。","alt_en":"Game audio moves from loops and layers through state switching and middleware, then latency, offline, long-run and failover testing before runtime delivery.","caption":"自绘示意图：展示版好听不等于引擎里可用。","caption_en":"Original diagram: a polished demo is not proof of engine-ready audio.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

配图把素材到运行时资产的链条画清，并把验收放在交付之前；它不证明任何具体入口的能力。

## 可执行步骤

第一步，写清触发方式、循环边界、状态列表与验收线，并与引擎侧确认。第二步，按触发方式选形态：静态底噪用单次循环，渐变用分层，明确节点用状态片段，参数与随机需求用事件。第三步，做接缝处理，记录循环点与过渡方式，导出后在独立播放器先听一遍。第四步，按命名规则接入中间件，把循环点、状态与参数写成事件，不在引擎侧靠猜。第五步，在目标平台做延迟、断网、长时运行与故障切换测试，逐项记录。第六步，把事件文档、测试结果与权利记录写进交付表，对方按表复核。接缝的具体做法见[循环接缝审查](../game-loop-seam-audit/)。

## 具体案例

一个探索场景的环境声用双层循环，进入战斗时切到战斗层。第一次把两段素材直接拼成一条长循环，切换处出现断点；改为在中间件里用状态事件触发并预留交叉过渡后，切换由状态驱动而不是靠长度硬拼。验收在目标平台做长时运行与断网测试，记录延迟和故障切换表现，不引用展示版的听感作为证据。资源占用按当次平台预算核对，不写死数值。

## 失败案例与排查

循环接缝有咔哒，先检查零交叉与起点对齐，再核对是否把尾音截掉。状态切换爆音，检查是否缺少过渡，以及是否两人同时改了同一事件。长时运行后节奏漂移，检查计时源与采样率是否一致。断网后静音，确认本地资源是否已打包，不要依赖在线取流。展示版好听但引擎里对不上，回到事件文档逐项核对触发与命名。凡影响交付的空白都记为 unknown，并指定补证据的人。

## 练习与验收标准

选一个真实场景，写清触发方式、循环边界、状态列表与验收线，再为四种形态各列适用与不适用。实现两套：一套单次循环，一套分层加状态切换，只改触发方式这一个变量做对照。在目标平台记录接缝、延迟、断网与长时运行结果。验收标准是接缝可复核、状态可切换、资源在预算内、失败能回退；展示版的听感不算通过。最后写一段说明，讲清哪种形态在需求变化时只需换一层、哪种必须重做整条素材。

::: en
## The brief and the problem

A game audio demo can sound complete in a player yet show seams, miss states or run unstably on the target machine. The cause is usually a mismatch between delivery form and actual triggering: a mood layer that should follow the scene was baked into one long loop, or a precise picture hit was left to random playback. This page places the common runtime audio forms in one comparison table, criteria first and fit boundaries second. For the field-level delivery practice, continue with the [game audio handoff sheet](../game-audio-handoff-sheet/).

## Prerequisites and learning goals

This page is for anyone handing loops and state-driven audio to the engine side. You should already have exportable material, an event naming scheme and access to one real run on the target platform. Afterwards you should be able to pick a form by triggering method, write criteria for seams, resources and acceptance, and explain why a polished demo cannot replace runtime verification.

## Constraints and evidence boundary

This page covers only checkable process and specifications. It claims no current middleware capability and fixes no permanent price. Definitions of events, loops and state transitions follow the public documentation of the middleware you use; a local demo explains the concept but is not engine evidence. Runtime resource use follows the target platform budget for that job, not numbers borrowed from another project. Browser-synthesised rhythm only illustrates an event grid; it is not model output. Volatile facts are dated to the verification day and rechecked when stale.

## Comparison dimensions and criteria

Fix the dimensions first, then fill in the criteria. Every row should land on an event document, a device record or a repeatable listen; anything you cannot fill stays unknown with a named owner for evidence.

| Dimension | Criterion | Checkable evidence |
|---|---|---|
| Triggering | Who decides start, loop and stop | Event document and engine-side trigger record |
| Seam | Whether loop and transition points are inaudible | Frame-by-frame seam listening record |
| Runtime resources | Memory, voices and concurrency use | Target platform budget sheet |
| Editability | Whether one layer or one segment can be swapped alone | One change made inside the middleware |
| Acceptance | Latency, offline, long-run and failover | Device test records |

Then compare forms by fit and unfit cases:

| Runtime form | Fits | Does not fit |
|---|---|---|
| Single loop segment | Room tone, short repeating actions | Mood layers that must follow state |
| Layered loops | Intensity ramps, combat and exploration shifts | Picture hits needing exact alignment every entry |
| State-transition segments | Story nodes, clear section changes | High-frequency random one-shots |
| Middleware events | Parameter control, randomness and observability | Platforms needing one static file only |

## Diagram: runtime acceptance

```image
{"src":"assets/images/game-audio-loop.svg","alt":"游戏音频从循环、分层、状态切换进入中间件，再经过延迟、断网、长时运行与故障切换验收，最后交付运行时资产。","alt_en":"Game audio moves from loops and layers through state switching and middleware, then latency, offline, long-run and failover testing before runtime delivery.","caption":"自绘示意图：展示版好听不等于引擎里可用。","caption_en":"Original diagram: a polished demo is not proof of engine-ready audio.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

The diagram draws the chain from material to runtime assets and puts acceptance before delivery; it proves no specific product capability.

## Executable steps

Step one, write triggering method, loop boundaries, state list and acceptance lines, and confirm them with the engine side. Step two, pick a form by triggering method: a single loop for static tone, layers for ramps, segments for clear nodes, and events for parameter or random needs. Step three, treat seams and record loop points and transition methods, then listen in an independent player after export. Step four, wire into the middleware by the naming scheme and write loop points, states and parameters as events rather than letting the engine guess. Step five, run latency, offline, long-run and failover tests on the target platform and log each item. Step six, put the event document, test results and rights record into the handoff sheet for the recipient to check. See the [loop seam audit](../game-loop-seam-audit/) for seam practice.

## Concrete case

An exploration scene used two ambient layers, switching to a combat layer on entry. The first attempt joined both into one long loop and produced a break at the switch. Using a state event in the middleware with a prepared crossfade made the switch state-driven instead of length-driven. Acceptance ran long-session and offline tests on the target platform, logging latency and failover behaviour, without citing the demo's sound as evidence. Resource use was checked against the current platform budget, with no fixed number stated.

## Failure cases and troubleshooting

A click at the loop seam calls for a check of zero crossings and start alignment, then a check that the tail was not cut. A burst at a state change calls for a check of missing transitions and of two people editing the same event. Timing drift after a long run calls for a check of the clock source against the sample rate. Silence after going offline means local packaging must be confirmed instead of relying on streaming. A good demo that does not match in-engine sends you back to the event document to check triggers and names one by one. Any blank that affects delivery stays unknown with an owner assigned.

## Exercise and acceptance criteria

Choose a real scene, write triggering method, loop boundaries, state list and acceptance lines, then list fit and unfit cases for each of the four forms. Build two versions: one single loop and one layered with state switching, changing only the triggering method as the controlled variable. On the target platform, record seams, latency, offline and long-run results. Acceptance means seams can be reviewed, states can be switched, resources stay within budget and failures can fall back; the demo's sound does not count as a pass. Finish with a short note stating which form needs only one layer swapped when the brief changes and which requires redoing the whole segment.

:::
