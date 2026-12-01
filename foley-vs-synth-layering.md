---
id: "foley-vs-synth-layering"
site: "ai"
cat: "E"
title: "拟音与合成层叠"
title_en: "Foley and Synthetic Layering"
summary: "拟音负责真实细节，合成负责可控形状，按层叠顺序做取舍。"
summary_en: "Foley carries real detail and synthesis carries controllable shape; layer them in a deliberate order."
level: "core"
tags: ["拟音", "合成", "层叠", "音效"]
tags_en: ["foley", "synthesis", "layering", "sound design"]
alias: ["拟音合成层叠", "音效分层", "foley synthesis layering"]
order: 293
links: []
sources:
  - https://www.ableton.com/en/live-manual/12/live-audio-effect-reference/
  - https://github.com/facebookresearch/audiocraft
  - https://www.fmod.com/docs/2.04/studio/glossary.html
updated: "2026-11-29"
example_mode: "references"
example_basis: "本页用可执行的层叠流程与核对清单说明拟音与合成如何分工，证据来自实际工程与参数记录；曲库试听或浏览器合成音不能证明某层的来源或模型能力。"
---

::: zh
## 读者前提与学习目标

拟音给出可信的物理细节，合成给出可重复的形状。两者不是谁替代谁，而是分别回答不同问题。这一页面向要在工程里叠出一条完整音效的人，假设你能分别导入录音与生成素材、做基本的增益与静音操作。读完应能判断哪一层该用哪种来源，按固定顺序叠层，并在起音、质感和尾音上分别验收。工具能力按版本核验，本页不承诺任何入口当前具备某种功能。

## 本页的证据边界

本页配图是流程示意，不是产品界面或能力清单。每一层的来源都要能说清：拟音层来自哪次有权录制，合成层来自哪个模型版本与参数，现成层来自哪份许可素材。浏览器里实时合成的声音只解释层叠顺序，不是模型输出，也不能证明某入口能生成该质感。曲库曲目可用来练习分层，不能替代对你自己素材的判断。易变功能与价格按 2026-11-29 核验日记录，过期重新核对。

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 分工：拟音与合成各管什么

拟音擅长不可预测的细节，例如鞋底摩擦、衣料摆动、物体碰撞的微小不规则；这些细节让听者相信有个真实动作发生过。合成擅长可控的形状，例如精确时长、固定音高、可重复的起音与尾音、以及现实中不存在的设计音色。先写任务单再分工：需要可信动作时以拟音为骨架，需要可复现落点时以合成为骨架。中间地带允许两层共存，但必须写清哪层承担主角、哪层只做支撑，否则合奏会互相掩蔽。

## 层叠顺序

顺序建议固定为四步。第一步放骨架，通常是起音瞬态或最容易被识别的形状；第二步放质感层，补足材料感与环境细节；第三步放填充层，连接骨架与质感之间的空隙；第四步放尾音与空间，处理结束方式和所在环境。每加一层都先 Solo 听它在做什么，再合听判断它是否必要。顺序的意义在于可回退：若最终起音不清楚，先检查骨架层，而不是先去动尾音。涉及频段竞争时可先读[生成结果评估量表](../evaluation-rubric/)的评分口径。

## 可执行步骤

第一步，按[音效分类与任务单](../sound-design-taxonomy/)写出用途、触发、时长、参考与排除、验收线。第二步，决定骨架来源，标注拟音或合成，并记录来源与许可。第三步，录制或生成候选，至少留两个版本，记录模型版本、种子、参数或录制条件。第四步，对齐样本起点，按骨架、质感、填充、尾音的顺序叠层，每加一层存一个工程版本。第五步，对每层做单变量调整，只改电平、音区、时序或处理之一就是一次实验。第六步，合听并在固定监听系统上做随机 A/B，判断主角是否清楚。第七步，按验收线逐项打勾，不通过就回到对应层。第八步，归档分层工程、来源记录与版本说明。

## 具体案例：门关上的三层做法

虚构短片需要一扇旧木门关上的声音，任务单要求 0.9 秒内完成、门闩落点在 0.62 秒、室内小空间、无夸张低频。骨架用拟音，来自有权录制的真实合页转动与门板接触，承担可信的物理动作。质感层用合成，补出门板共振的固定频率，时长与音高可重复，避免在每次触发时漂移。尾音层用短房间混响，衰减在 0.85 秒前结束。三层分别在 0.00、0.58 与 0.62 秒对齐，门闩落点由骨架与质感层共同成立。验收时随机播放三个版本，另一名听者能指出落点且没有把共振听成金属撞击，即通过。

## 失败案例与排查

第一种失败是层数过多，每条都觉得有用，叠起来却没有主角；排查方法是逐层静音，找出删掉后反而更清楚的那层。第二种是把合成层当万能补丁，用一层生成音色掩盖拟音里的动作错误，结果每次触发都出现同样不自然的重复；排查方法是回到录制作业，修正动作本身。第三种是来源混用却不记录，交付后无法说明某层是否获准商用；排查方法是每层都带来源与许可字段，未知即暂停。第四种是拿浏览器合成音当模型能力证据，把示意当成某入口能生成该质感；排查方法是只引用真实导出与参数记录。

## 验收清单

交付前逐项核对：任务单的八项字段齐全；每层有唯一来源、许可与版本记录；骨架层在随机对照中可被听者定位；质感层不改变落点时间；尾音在约定时间前结束；合听时主角清楚且没有频段打架；工程在另一台设备打开后分层仍在；随机 A/B 中判断不依赖品牌或版本名。任一项不通过就退回对应层，保留旧工程以便回退。层叠与空间处理的关系可对照[空间音频的 AI 应用](../spatial-audio-ai/)，工具层面的核对见[模型横向对照](../ai-model-matrix/)。

## 练习与交付

选一个有权使用的动作录音，配一条自己生成的质感层，做一个短音效。写出任务单，按骨架、质感、填充、尾音的顺序叠层，每层存一个工程版本，并记录所有来源与参数。做一次随机 A/B，请另一名听者指出主角与落点。交付分层工程、来源清单、版本记录与一页验收结论。通过标准是：删掉任一层都能说清损失了什么，主角在固定监听系统上可定位，且每层许可可追溯。若要对起音和尾音做更严格的量化，可接着做[瞬态与尾音验收](../transient-tail-acceptance/)。
:::

::: en
## Prerequisites and learning goals

Foley supplies credible physical detail; synthesis supplies repeatable shape. Neither replaces the other; they answer different questions. This page is for someone assembling a complete effect in a session, and assumes you can import recordings and generated material separately and perform basic gain and mute operations. By the end you should be able to decide which source suits which layer, stack in a fixed order and accept or reject on attack, texture and tail separately. Tool capability is verified by version and no entry point is promised a current feature.

## Evidence boundary of this page

The diagram here is a process illustration, not a product interface or feature list. Every layer’s origin must be stated: which authorised recording the foley layer came from, which model version and settings produced the synthetic layer, and which licence covers a stock layer. Sound synthesised in the browser only explains stacking order; it is not model output and cannot prove an entry point generates that texture. Library tracks can practise layering but cannot replace judgement of your own material. Volatile features and prices are recorded with a verification date of 2026-11-29 and must be rechecked when that date passes.

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Division of labour: what foley and synthesis each own

Foley excels at unpredictable detail such as shoe friction, cloth movement and the tiny irregularities of a collision; these make a listener believe a real action happened. Synthesis excels at controllable shape such as exact duration, fixed pitch, repeatable attacks and tails, and designed timbres that do not exist physically. Write the brief before assigning roles: when a credible action matters, foley is the skeleton; when a reproducible hit point matters, synthesis is the skeleton. A middle ground allows both, but the brief must state which layer leads and which only supports, or the combination will mask itself.

## Stacking order

Keep a fixed order of four steps. First place the skeleton, usually the attack transient or the most recognisable shape. Second place the texture layer, adding material sense and environmental detail. Third place the filler layer, bridging gaps between skeleton and texture. Fourth place the tail and space, handling how the sound ends and where it sits. For every added layer, solo it first to hear what it does, then audition it in context. The order makes rollback possible: if the final attack is unclear, inspect the skeleton before touching the tail. For band competition, see the scoring basis in [generation evaluation rubric](../evaluation-rubric/).

## Executable steps

Step one, write use, trigger, duration, references, exclusions and pass line using [sound design taxonomy and brief](../sound-design-taxonomy/). Step two, choose the skeleton source, label it foley or synthesis, and record origin and licence. Step three, record or generate candidates, keeping at least two versions with model version, seed, settings or recording conditions logged. Step four, align sample start points and stack in the order skeleton, texture, filler, tail, saving a session version after each layer. Step five, make one-variable adjustments to each layer: changing only level, register, timing or processing counts as one experiment. Step six, audition in context on a fixed monitoring system with a randomised A/B and judge whether the lead is clear. Step seven, tick the acceptance line item by item and return to the responsible layer on any failure. Step eight, archive the layered session, source records and version notes.

## Concrete case: three layers for a closing door

A fictional short film needs an old wooden door closing within 0.9 seconds, with the latch landing at 0.62 seconds in a small room and no exaggerated low end. The skeleton is foley from an authorised recording of hinge rotation and door contact, carrying the credible physical action. The texture layer is synthetic, adding a fixed resonance of the door panel with repeatable duration and pitch so it never drifts between triggers. The tail layer is a short room reverb decaying before 0.85 seconds. The layers align at 0.00, 0.58 and 0.62 seconds, with the latch point carried jointly by skeleton and texture. In a randomised playback, a second listener identifies the latch and does not hear the resonance as a metal impact; this passes.

## Failure cases and troubleshooting

First, too many layers where each seems useful but the combination has no lead; fix it by muting layers one by one and finding the one whose removal improves clarity. Second, using a synthetic layer as a universal patch to hide an action error in the foley, producing the same unnatural repetition on every trigger; fix it by returning to the recording and correcting the action. Third, mixing sources without records so no one can say afterwards whether a layer is cleared for commercial use; fix it by giving every layer source and licence fields and pausing on unknown. Fourth, treating browser-synthesised sound as capability evidence and assuming an entry point generates that texture; fix it by citing only real exports and parameter records.

## Acceptance checklist

Before delivery, check each item: all eight brief fields are complete; every layer has a unique origin, licence and version record; the skeleton layer can be located by a listener in a randomised comparison; the texture layer does not shift the hit time; the tail ends before the agreed time; in context the lead is clear with no band collision; the session opens on another machine with layers intact; and A/B judgement does not depend on brand or version names. Any failure returns to the responsible layer, keeping the old session for rollback. For layer and space interaction see [AI spatial audio](../spatial-audio-ai/); for tool-level checks see [a model comparison matrix](../ai-model-matrix/).

## Exercise and deliverable

Take an authorised action recording and pair it with a synthetic texture layer of your own to make a short effect. Write a brief, stack in the order skeleton, texture, filler and tail, saving a session version per layer with all sources and settings recorded. Run a randomised A/B and ask another listener to identify the lead and the hit point. Deliver the layered session, source list, version record and a one-page acceptance conclusion. Pass when removing any layer has a stated cost, the lead is locatable on a fixed monitoring system, and every layer’s licence is traceable. For tighter attack and tail measurement, continue with [transient and tail acceptance](../transient-tail-acceptance/).
:::
