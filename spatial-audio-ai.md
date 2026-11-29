---
id: "spatial-audio-ai"
site: "ai"
cat: "E"
title: "AI 空间音频"
title_en: "AI Spatial Audio"
summary: "把空间定位拆成可设置与可监听的线索，按规格验收而非听感猜测。"
summary_en: "Break spatial audio into settable, monitorable cues and verify against a spec instead of a vibe."
level: "core"
tags: ["空间音频", "定位", "双耳", "验收"]
tags_en: ["spatial audio", "positioning", "binaural", "acceptance"]
alias: ["AI 空间音频", "空间定位音效", "spatial audio AI"]
order: 294
links: []
sources:
  - https://www.fmod.com/docs/2.04/studio/authoring-events.html
  - https://www.audiokinetic.com/
  - https://www.ableton.com/en/live-manual/12/live-audio-effect-reference/
updated: "2026-11-29"
example_mode: "references"
example_basis: "本页用空间音频的设置步骤与监听核对作证据，说明定位线索如何落地；示意合成与曲库试听不能证明模型具备空间渲染能力，工具能力须按版本核验。"
---

::: zh
## 读者前提与学习目标

空间音频不是给整体加一层混响就叫有空间。它要回答三个可检查的问题：声音在哪个方向、离听者多远、处在什么环境。这一页面向要把音效放进游戏、视频或沉浸式作品的人，假设你能设置声像、发送与监听设备，并能读到工程里的参数。读完应能把一句“听起来更沉浸”拆成可设置的线索，按固定步骤实现，并在耳机与扬声器上分别验收。工具是否具备某种空间功能按 2026-11-29 核验日核对，本页不承诺当前能力。

## 本页的证据边界

本页配图是混音检查流程示意，不是产品界面。浏览器里实时合成的双耳示意只用于解释左右与距离线索，不是模型输出，也不能证明某入口能做空间渲染。曲库曲目可用来练习监听，不能替代对你自己素材的定位核对。每条结论都应回到设置参数、工程版本与实际监听记录：什么声像值、什么发送量、在什么设备上由谁确认。易变功能与价格按 2026-11-29 核验日记录，过期重新核对。

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 空间线索：定位、距离、环境

定位线索主要包括左右声像、前后与高度提示，以及双耳渲染中的头部相关传输处理。距离线索包括直达声与反射声的比例、高频随距离衰减、以及早期反射的到达时间。环境线索包括房间大小、早期反射分布与尾音衰减。三者要分别设置，不能用一个混响推子全包。先写清目标：是让听者判断方位，还是只营造包围感；前者需要可测的定位，后者可以接受更宽松的处理。生成工具若只返回立体声成品，就按成品可做到的范围验收，不把未提供的能力写进结论。

## 先验规格再动手

在打开工具前写一张空间规格单：目标方向与容差、距离感、环境类型、监听设备、是否必须兼容单声道、以及落点时间。方向容差写成可判断条件，例如听者应指出声源在左前方而非正左。距离感写成直达与空间声的相对量，并约定在哪个设备上判断。环境类型写清是小房间、大厅还是户外，不用“宽阔”这类形容词。兼容单声道时写明折叠后主角是否仍可懂。规格单冻结后再比较工具；生成结果只能按规格单逐条对照，不能按宣传词打分。

## 可执行步骤

第一步，按规格单准备有权使用的素材，确认它是单声道、立体声还是已带空间信息。第二步，在工程中建立监听链，固定电平，先在耳机上确认基线，再加入一处空间处理。第三步，设置定位线索，只改声像或方位参数，记录数值并请听者指出方向。第四步，设置距离线索，只改直达与空间比例，记录 attenuation 与早期反射时间，再听一次。第五步，设置环境线索，只改房间或混响参数，确认尾音在约定时间前结束。第六步，在扬声器上复听，检查定位是否塌陷、主角是否被空间声掩蔽。第七步，折叠为单声道复听，确认关键信息仍在。第八步，按规格单逐条打勾，不通过就回到对应线索层。

## 具体案例：游戏里从背后接近的脚步

虚构游戏需要一名角色从玩家背后接近的脚步，规格单要求：初始在正后方远处、两秒内推进到左后方近处、落点时间由事件触发、小石路环境、折叠单声道后仍能听出接近。素材是一段有权使用的单声道脚步循环。定位层从正后方开始，随时间把方位参数移向左后，只改这一项并记录每半秒的取值。距离层用直达与空间声比例推进，高频衰减随距离减小，不改方位。环境层用短房间早期反射，尾音在前一脚步结束前收干净。耳机上听者能说出从后到左后的移动；扬声器上定位变宽但仍可判断接近；单声道里靠响度与音色变化仍成立。三项都通过，结论才写入交付记录。

## 失败案例与排查

第一种失败是空间效果越加越多，主角反而被掩蔽；排查方法是 Solo 检查每层空间声，删掉不服务于定位的那层。第二种是左右声像与双耳渲染同时设置，导致方位互相抵消，耳机里出现头中或跳位；排查方法是每次只保留一种定位机制，再逐步叠加。第三种是耳机通过而扬声器完全塌陷，原因是把空间感全押在双耳线索上；排查方法是在两种设备上都定通过线。第四种是把浏览器合成示意当成某模型具备空间渲染能力的证据；排查方法是只引用真实导出、参数记录与监听者署名。

## 验收清单

交付前逐项核对：规格单六项齐全且无 unknown；每条空间线索只改一类参数并有记录；目标方向在耳机上由第二名听者指出且在容差内；距离变化在约定时间点成立；尾音在规格时间内结束；扬声器上主角未被掩蔽；单声道折叠后关键信息仍可懂；监听设备与确认人写进记录。任一项不通过就退回对应线索层，保留旧工程。信号层面的核对可对照[生成结果评估量表](../evaluation-rubric/)与[模型横向对照](../ai-model-matrix/)。

## 练习与交付

选一段有权使用的单声道脚步或环境素材，写一张空间规格单，然后分三轮实现：第一轮只改定位，第二轮只改距离，第三轮只改环境。每轮保留参数记录，并请一名不知道版本名的听者在耳机与扬声器上各指出一次方向。交付规格单、三轮记录、最终工程与一页验收结论。通过标准是：听者描述与规格单的容差一致，两种设备上主角都未被掩蔽，单声道折叠后仍能听出变化。若需要先把动作本身做扎实，可回到[拟音与合成层叠](../foley-vs-synth-layering/)。
:::

::: en
## Prerequisites and learning goals

Spatial audio is not a reverb thrown over the whole mix. It answers three checkable questions: where the sound is, how far away it is and what environment it sits in. This page is for people placing effects in games, video or immersive work, and assumes you can set pan, sends and monitoring devices and read parameters in a session. By the end you should be able to turn “more immersive” into settable cues, implement them in a fixed order and accept or reject on headphones and speakers separately. Whether a tool offers a spatial feature is verified against the date of 2026-11-29; no current capability is promised here.

## Evidence boundary of this page

The diagram here is a mixing check flow, not a product interface. A binaural example synthesised in the browser only illustrates left-right and distance cues; it is not model output and cannot prove an entry point performs spatial rendering. Library tracks can practise listening but cannot replace positioning checks on your own material. Every conclusion should trace back to settings, session versions and listening records: which pan value, which send amount, which device and who confirmed. Volatile features and prices are recorded with a verification date of 2026-11-29 and must be rechecked when that date passes.

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Spatial cues: position, distance, environment

Position cues include left-right pan, front-back and height hints, and the head-related transfer processing used in binaural rendering. Distance cues include the direct-to-reflected ratio, high-frequency loss with distance and early-reflection arrival time. Environment cues include room size, early-reflection spread and tail decay. Set the three separately; a single reverb fader cannot cover them. Write the goal first: is the listener meant to judge direction, or only feel envelopment? The first needs measurable positioning; the second tolerates looser treatment. If a generation tool returns only a stereo master, accept against what a stereo master can do and do not claim capabilities it did not provide.

## Write the spec before touching tools

Before opening a tool, write a spatial spec sheet: target direction and tolerance, distance feel, environment type, monitoring device, whether mono fold-down is mandatory, and the hit time. Express direction tolerance as a checkable condition, such as the listener should report front-left rather than hard left. Express distance as a relative amount of direct and room sound and name the device on which it is judged. State the environment as a small room, hall or outdoors, not with adjectives such as wide. If mono compatibility is required, state whether the lead survives the fold-down. Freeze the spec before comparing tools; generated results are scored line by line against the spec, not against marketing language.

## Executable steps

Step one, prepare authorised material according to the spec and confirm whether it is mono, stereo or already spatial. Step two, build the monitoring chain, fix the level, confirm the baseline on headphones and then add one spatial treatment. Step three, set position cues by changing only pan or azimuth, record the value and ask a listener to point to the direction. Step four, set distance cues by changing only the direct-to-room ratio, record attenuation and early-reflection time and listen again. Step five, set environment cues by changing only room or reverb parameters, confirming the tail ends before the agreed time. Step six, replay on speakers and check whether positioning collapses or the lead is masked by room sound. Step seven, fold down to mono and confirm that key information survives. Step eight, tick the spec sheet line by line and return to the responsible cue layer on any failure.

## Concrete case: footsteps approaching from behind in a game

A fictional game needs footsteps of a character approaching from behind. The spec requires: initially far and directly behind, moving to near and left-behind within two seconds, hits driven by events, a small gravel environment, and approach still audible after mono fold-down. The source is an authorised mono footstep loop. The position layer starts directly behind and moves azimuth to left-behind over time, changing only that parameter and logging values every half second. The distance layer advances the direct-to-room ratio and reduces high-frequency loss with proximity without touching azimuth. The environment layer uses short early reflections whose tail clears before the next footfall. On headphones a listener reports the move from behind to left-behind; on speakers the image widens but approach remains clear; in mono, level and timbre changes still carry the approach. All three pass and the result is written into the delivery record.

## Failure cases and troubleshooting

First, piling on spatial treatments until the lead is masked; fix it by soloing each room layer and removing the one that serves no positioning purpose. Second, setting pan and binaural rendering at the same time so the directions cancel and the image jumps or sits in the head; fix it by keeping one positioning mechanism at a time before combining. Third, passing on headphones but collapsing on speakers because all space was carried by binaural cues; fix it by setting a pass line on both systems. Fourth, treating a browser-synthesised example as evidence that a model can render space; fix it by citing only real exports, parameter records and named listening confirmations.

## Acceptance checklist

Before delivery, check each item: all six spec fields are complete with no unknown; each cue layer changed only one parameter class and has a record; a second listener on headphones points to the target direction within tolerance; distance change holds at the agreed time; the tail ends within the spec; the lead is not masked on speakers; key information survives mono fold-down; and the monitoring device and confirmer are recorded. Any failure returns to the responsible cue layer, keeping the old session. For signal-level checks see the [generation evaluation rubric](../evaluation-rubric/) and [a model comparison matrix](../ai-model-matrix/).

## Exercise and deliverable

Take an authorised mono footstep or environment recording, write a spatial spec sheet and implement it in three rounds: position only, distance only, environment only. Keep parameter records for each round and ask a listener who does not know version names to point to the direction once on headphones and once on speakers. Deliver the spec sheet, three rounds of records, the final session and a one-page acceptance conclusion. Pass when the listener’s description matches the spec tolerance, the lead is unmasked on both systems and the approach survives mono fold-down. If the action itself needs work first, return to [foley and synthetic layering](../foley-vs-synth-layering/).
:::
