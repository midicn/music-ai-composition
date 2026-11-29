---
id: "lab-loop-seam-20"
site: "ai"
cat: "E"
title: "循环接缝二十遍验"
title_en: "Twenty-pass Loop Seam Test"
summary: "连续播放二十遍，用遍数与时间点记录接缝是否稳定可听。"
summary_en: "Play twenty consecutive passes and log seam failures by pass number and time."
level: "core"
tags: ["实测", "循环", "接缝", "游戏音频", "验收"]
tags_en: ["lab test", "loop", "seam", "game audio", "acceptance"]
alias: ["循环接缝实测", "二十遍验", "loop seam test"]
order: 300
example_mode: "references"
example_basis: "本页不用曲目试听当作能力证据，而以固定片段、单变量循环处理、逐遍异常记录与按遍数写出的通过线作为核查依据。"
instances: []
links: []
sources:
  - https://www.fmod.com/docs/2.04/studio/authoring-events.html
  - https://www.fmod.com/docs/2.04/studio/glossary.html
  - https://www.audiokinetic.com/
updated: "2026-11-29"
---

::: zh
## 前提、目标与适用边界
本页面向要把 AI 生成的循环片段交给游戏或互动场景的人。目标是检验一个具体问题：同一段循环连续播放二十遍时，接缝是否始终听不出来，而不是只听一次觉得“还行”。先读[游戏循环工作](../work-game-loop/)了解素材如何进入中间件，再读[游戏音频](../ai-for-game-audio/)看运行时约束。本页不提供任何引擎的当前参数清单，也不把浏览器合成节奏当作模型输出证据。

```image
{"src":"assets/images/game-audio-loop.svg","alt":"游戏音频从循环、分层、状态切换进入中间件，再经过延迟、断网、长时运行与故障切换验收，最后交付运行时资产。","alt_en":"Game audio moves from loops and layers through state switching and middleware, then latency, offline, long-run and failover testing before runtime delivery.","caption":"自绘示意图：展示版好听不等于引擎里可用。","caption_en":"Original diagram: a polished demo is not proof of engine-ready audio.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 二十遍验要回答什么
单遍试听只能发现最明显的爆音，二十遍连续播放才会暴露尾音堆积、速度漂移和状态切换残留。把问题写成可判定句：固定片段、音量、播放系统与接缝处理方式，连续播放二十遍，记录第几遍首次出现可听接缝，以及接缝属于点击、空隙、尾音叠加还是音高漂移。一次只检验一种接缝处理；要比较两种方案，就分两轮，不中途混用。相关循环设计见[延伸与续写](../extending-and-continuing/)。

## 准备循环素材与固定项
准备一段时长明确、首尾标注好循环点的片段，记录采样率、声道、时长、起点与终点位置。冻结清单包含播放增益、引擎或中间件的循环设置、尾音处理、是否带随机变化、以及监听系统。若片段带混响尾音，先把尾音处理方式固定，步骤见[混响与空间](../reverb-and-space-ai/)。素材权利按核验日 2026-11-29 单独核对，不能因为要循环就默认获准。

## 单变量协议：连续播放二十遍
第一轮用固定方案从头到尾连续播放二十遍，中间不暂停、不改增益、不手动对齐。每遍用计数器标记，听到异常就记下遍数与时间点。第二轮只改一个变量，例如把交叉淡化长度改长，或把尾音在循环点前截断，其余字段完全不变。两轮都从同一原始文件开始，避免前一轮的尾音残留带进下一轮。播放系统的设置方法可对照[交付到引擎](../delivering-to-engine/)；速度类问题另见[速度漂移修复](../tempo-drift-fix/)。

## 记录字段与通过线
每轮记录片段标识与哈希、循环点位置、播放设置、处理方案、总遍数、首次异常遍数、异常类型与时间点。通过线写成条件，例如“二十遍中零次可听接缝，且首尾样本能量差低于约定阈值”。阈值由项目规格决定，不在本页固定。若在第几遍才出现，要把遍数写进结论；不要写“基本无缝”这种模糊表述。中间件层面的术语与行为见官方文档，核验日按 2026-11-29 标注。

## 具体案例：第六遍出现尾音堆积
一段八小节片段在第一遍到第五遍听不出接缝，第六遍开始循环点处出现轻微浑浊。排查发现尾音没有被纳入循环边界，而是被下一段叠加。第二轮只把尾音在循环点前自然淡出，其余设置不变，二十遍内不再出现堆积。结论是该片段的尾音处理需要随循环点重做，而不是素材本身不能用。若当时直接更换整段素材，就会把一个可修复问题误判为生成质量问题。

## 失败案例与排查
常见失败包括循环点落在非零交叉处造成点击、把已含尾音的成品当干净循环、播放时系统自动增益变化、中间件的随机偏移造成接缝位置漂移、以及长时间播放后缓存或状态未复位。逐项对照冻结清单，一次只恢复一个变量。不要用加大淡化长度来掩盖节拍错位；那会让律动变糊，问题仍在。若需要多状态交叉切换，另做独立测试，不把它和单循环接缝混为一谈。

## 运行时与证据边界
二十遍验通过只说明在该片段、该设置与该系统下接缝可接受，不说明引擎里其他状态、随机化或长时运行都稳定。交付时保留原始片段、循环点、处理参数、播放设置和记录表，并在目标环境复测。中间件文档按核验日 2026-11-29 核对，不在这里复述具体参数。本页的听感结论来自你自己的测试，不是模型能力证明，也不是引擎兼容保证。

## 练习与验收标准
选一段你有权使用的循环素材，完成两轮二十遍验，第二轮只改一个变量。提交片段与哈希、循环点标注、两轮记录、异常时间点与结论。验收要求：另一人按同一清单播放能听到同类现象；通过线是按遍数写出的具体条件，而不是“听着还行”；结论写成带日期、片段标识与设置的一句话。做到这些，循环素材才从展示件变成可交付的运行时资产。
:::

::: en
## Prerequisites, goal and scope
This page is for readers handing AI-generated loops to games or interactive scenes. The goal is one concrete question: across twenty consecutive passes, does the seam stay inaudible, rather than sounding acceptable on a single listen? Read [game loop work](../work-game-loop/) for how material enters middleware and [AI for game audio](../ai-for-game-audio/) for runtime constraints. No current engine parameter list is offered here, and a browser-synthesized rhythm is never model-output evidence.

```image
{"src":"assets/images/game-audio-loop.svg","alt":"游戏音频从循环、分层、状态切换进入中间件，再经过延迟、断网、长时运行与故障切换验收，最后交付运行时资产。","alt_en":"Game audio moves from loops and layers through state switching and middleware, then latency, offline, long-run and failover testing before runtime delivery.","caption":"自绘示意图：展示版好听不等于引擎里可用。","caption_en":"Original diagram: a polished demo is not proof of engine-ready audio.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What twenty passes answer
One listen only reveals the loudest click; twenty continuous passes expose tail build-up, tempo drift and state-switch residue. Write the question as a decidable statement: fix clip, level, playback system and seam treatment; play twenty passes; record the first pass with an audible seam and its type, whether click, gap, tail overlap or pitch drift. Test one seam treatment at a time. To compare two treatments, run two rounds and never mix them mid-test. See [extending and continuing](../extending-and-continuing/) for loop design.

## Prepare loop material and frozen fields
Prepare a clip of known length with marked loop points, logging sample rate, channels, duration and start and end positions. Freeze a checklist with playback gain, engine or middleware loop settings, tail treatment, whether randomisation is active, and the monitoring system. If the clip carries reverb tails, fix the tail treatment first, following [reverb and space](../reverb-and-space-ai/). Clear material rights separately on verification date 2026-11-29; looping does not imply permission.

## One-variable protocol: twenty consecutive passes
In round one, play the fixed setup for twenty passes without pausing, changing gain or manually realigning. Mark each pass with a counter and note the pass number and time whenever something is heard. In round two, change exactly one variable, such as a longer crossfade or truncating the tail before the loop point; leave everything else unchanged. Both rounds start from the same original file so a tail from one round cannot leak into the next. For playback setup see [delivering to engine](../delivering-to-engine/); for tempo issues see [tempo drift fix](../tempo-drift-fix/).

## Record fields and pass line
Log per round: clip identifier and hash, loop point positions, playback settings, treatment, total passes, first failing pass, failure type and time. Write the pass line as a condition, for example "zero audible seams across twenty passes, with energy difference at the boundary below the agreed threshold". The threshold comes from the project specification, not from this page. If a failure first appears on a later pass, record that pass number; never write "basically seamless". Check middleware documentation for terms and behaviour, dated 2026-11-29.

## Worked case: tail build-up at pass six
An eight-bar clip shows no seam from pass one to pass five, then a mild muddiness at the loop point on pass six. Investigation finds the tail was not included in the loop boundary and is being layered under the next pass. In round two, only the tail is faded out before the loop point; no other setting changes, and no build-up appears across twenty passes. The fault was tail handling that had to be redone around the loop point, not unusable material. Replacing the whole clip would have mistaken a fixable workflow issue for a generation-quality problem.

## Failure cases and troubleshooting
Common failures include loop points on a non-zero crossing causing clicks, treating a finished master with tails as a clean loop, automatic system gain changes during playback, middleware random offsets shifting the seam, and caches or states not resetting after long playback. Work through the frozen checklist and restore one variable at a time. Do not hide beat misalignment with longer fades; that blurs the groove and leaves the fault in place. Test multi-state crossfades separately rather than mixing them into this single-loop check.

## Runtime and evidence boundary
Passing twenty passes only means the seam is acceptable for that clip, those settings and that system; it does not prove stability across other states, randomisation or long runs in the engine. Deliver with the original clip, loop points, treatment parameters, playback settings and record sheet, then retest in the target environment. Verify middleware documents on 2026-11-29 rather than repeating parameters here. The listening conclusion comes from your own test, not from model capability or engine compatibility claims.

## Exercise and acceptance criteria
Pick a loop you are cleared to use and run two twenty-pass checks, changing one variable in round two. Submit the clip and hash, loop point markings, both record sheets, failure times and conclusion. Acceptance requires that another person following the same checklist hears the same class of event, that the pass line is numeric and expressed by pass rather than "sounds fine", and that the conclusion is one dated sentence with clip ID and settings. Only then is a loop a deliverable runtime asset.
:::
