---
id: "lab-cue-hit-alignment"
site: "ai"
cat: "F"
title: "Cue 落点对齐实测"
title_en: "Cue Hit Alignment Test"
summary: "按帧测量音乐峰值与画面事件的差，再逐点复测剪版。"
summary_en: "Measure hit error in frames against picture events, then retest each cutdown point by point."
level: "core"
tags: ["实测", "落点", "帧率", "广告", "同步"]
tags_en: ["lab test", "cue hit", "frame rate", "advertising", "sync"]
alias: ["落点对齐实测", "Cue 对齐", "cue hit alignment"]
order: 302
example_mode: "references"
example_basis: "本页不用曲目试听当作能力证据，而以时间码提示表、逐点帧差测量、单变量调整与剪版复测记录作为核查依据。"
instances: []
links: []
sources:
  - https://www.ableton.com/en/live-manual/12/live-audio-effect-reference/
  - https://www.fmod.com/docs/2.04/studio/glossary.html
  - https://www.itu.int/rec/R-REC-BS.1116-3-201502-I/en
updated: "2026-11-29"
---

::: zh
## 前提、目标与适用边界
本页面向要给广告、短片或播客对齐音乐落点的人。目标是检验一件可测的事：音乐事件是否在约定帧落在画面事件上，以及剪版之后是否仍对齐。先读[三十秒广告工作](../work-30s-ad/)看时间线结构，再用[提示表模板](../cue-sheet-template/)记录落点。本页不写任何平台的永久规格，也不把浏览器合成节奏当模型输出证据。

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 落点误差要怎么定义
把“卡上点”改成可测条件：以画面时间码为基准，记录音乐峰值的实际时间码，误差用帧数表示。先约定帧率、时间码起点和容差，例如正负一帧或正负两帧，由项目规格决定。落点可能在前两秒钩子、口播进入、品牌出现和收尾；每处单独记录，不用一个平均值掩盖单点失败。对齐方法见[同步与落点编辑](../sync-and-cue-editing/)。一次只检验一种调整方式。

## 准备时间线与固定项
准备带时间码的画面参考、音乐母版、提示表与剪版清单。冻结清单包含帧率、时间码起点、音轨组合、监听或渲染路径、导出格式和响度目标。用[视频同步工具](../tool-ai-video-sync/)的流程时，记录工具版本与导出设置；工具会变，验收维度不变。广告的十五秒与六秒剪版切点要在开始前写进提示表，避免事后补做。相关配乐方法见[影视配乐](../ai-for-film-scoring/)。

## 单变量协议：只改一个时间因素
第一轮按提示表渲染完整版，逐点记录音乐峰值与画面事件的帧差，不改其他设置。第二轮只改一个变量，例如把某个事件整体前移一帧，或换一种渲染路径，其余条件不变。每轮都从同一母版重新开始，避免上一轮的位移被带进下一轮。检查要在最终交付格式上进行，而不是只在编辑工程里播放；播放与渲染延迟不同，步骤见[交付验收](../delivery-qc/)。

## 记录字段与通过线
每点记录提示表编号、目标时间码、实际时间码、帧差、测量方式、渲染路径与文件哈希。通过线写成条件，例如“全部指定落点在最终导出文件中误差不超过约定帧数，且十五秒与六秒剪版切点同样达标”。未通过的点要写出具体帧差与方向，不写“差不多对准”。帧率与时间码基准写在记录表头部，核验日写 2026-11-29。响度与切点要按具体投放规格验收，不照搬别的项目。

## 具体案例：品牌落点晚了两帧
一支三十秒广告的品牌出现点设在第十九秒。第一遍导出后测量发现音乐峰值比画面晚两帧，超出正负一帧的容差。第二轮只把该事件在提示表里前移两帧重新渲染，其余不动，复测后落在容差内。若当时直接整体加速音乐来“追上”，其他落点就会被带偏。结论是该事件的时间标注需要修，而不是整段素材不可用。剪版切点按同一方法逐项复测，不因母版通过就默认通过。

## 失败案例与排查
常见失败包括帧率设置与画面不符、时间码起点被当成零导致整体偏移、编辑工程播放对齐但导出引入延迟、把峰值时间当成听感起点、以及剪版切点重新计算时漏掉口播避让。逐项对照冻结清单，一次只恢复一个变量。不要用整体平移来修单点误差；那会把问题移到别处。若音乐来自生成工具，先确认生成时长与导出时长一致，再看落点，避免把长度差误判为对齐差。

## 权利、规格与证据边界
落点达标只说明时间对齐，不说明音乐素材授权、画面同步权或投放规格已满足。目标帧率、容差和响度按客户与平台文件核验，核验日写 2026-11-29，不写永久承诺。你测得的帧差来自自己的画面参考与导出文件，是流程证据，不是某生成工具的时间精度指标，也不是对作品质量的评价。

## 练习与验收标准
用一段带时间码的参考画面和一份提示表，完成两轮落点核对，第二轮只改一个变量。提交提示表、母版、导出文件、逐点测量表与剪版复测结果。验收要求：另一人按同一帧率与时间码基准能复现帧差；每个失败点都有数值与方向；结论写成带日期、帧率和目标时间码的一句话。做到这些，音乐落点才从“听起来卡上了”变成可交付的验收证据。
:::

::: en
## Prerequisites, goal and scope
This page is for readers aligning music hits to picture in ads, shorts or podcasts. The goal is a measurable question: does a music event land on the picture event at the agreed frame, and does it still land after the cutdown? Read [thirty-second ad work](../work-30s-ad/) for timeline structure and use the [cue sheet template](../cue-sheet-template/) to log hits. No permanent platform specification is written here, and a browser-synthesized rhythm is never model-output evidence.

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Defining hit error
Rewrite "it hits the mark" as a measurable condition: with picture timecode as reference, record the actual timecode of the music peak and express the error in frames. Fix frame rate, timecode origin and tolerance first, for example plus or minus one or two frames, as the project specification decides. Hits may sit at the opening two-second hook, narration entry, brand appearance and ending; log each point separately so one average cannot hide a single failure. See [sync and cue editing](../sync-and-cue-editing/). Test one adjustment method at a time.

## Prepare timeline and frozen fields
Prepare timecoded picture reference, the music master, a cue sheet and a cutdown list. Freeze a checklist with frame rate, timecode origin, stem combination, monitoring or render path, export format and loudness target. When using the [video sync tool](../tool-ai-video-sync/) flow, record tool version and export settings; tools change while acceptance dimensions stay stable. Write fifteen- and six-second cut points into the cue sheet before work begins. For scoring approach see [AI for film scoring](../ai-for-film-scoring/).

## One-variable protocol: change one timing factor
In round one, render the full version from the cue sheet and log the frame difference at every named hit without changing other settings. In round two, change exactly one variable, such as moving one event one frame earlier or switching render path; keep everything else the same. Start each round from the same master so an offset from the previous round does not carry over. Check the final delivery format rather than only the edit session; playback and render latency differ, as covered by [delivery acceptance](../delivery-qc/).

## Record fields and pass line
For each hit, log cue number, target timecode, actual timecode, frame difference, measurement method, render path and file hash. Write the pass line as a condition, for example "every named hit in the final export stays within the agreed frame tolerance, and the fifteen- and six-second cut points pass as well". A failed point needs its numeric error and direction, not "roughly aligned". Put frame rate and timecode origin at the head of the sheet with verification date 2026-11-29. Loudness and cut points follow the specific placement specification, not another project's template.

## Worked case: the brand hit is two frames late
A thirty-second ad places its brand hit at second nineteen. The first export measures the music peak two frames after picture, outside a plus or minus one-frame tolerance. In round two, only that event is moved two frames earlier in the cue sheet and re-rendered; nothing else changes, and the retest falls inside tolerance. Speeding up the whole track to catch up would have pushed every other hit off. The fix was the event's time annotation, not unusable material. Retest cutdown points the same way; passing the master does not pass the cutdowns.

## Failure cases and troubleshooting
Common failures include a frame rate that does not match the picture, a timecode origin treated as zero causing a global offset, a session that plays in sync but introduces render latency, treating peak time as the perceived onset, and losing narration space when recalculating cutdowns. Work through the frozen checklist and restore one variable at a time. Do not correct a single point with a global shift; that moves the problem elsewhere. If music came from a generation tool, confirm generated and exported durations match before judging hits, so a length error is not read as alignment error.

## Rights, spec and evidence boundary
Hits that align prove timing only; they do not clear music licence, picture sync rights or placement specifications. Verify frame rate, tolerance and loudness against the client and platform files on 2026-11-29, with no permanent promise. Your frame differences come from your own picture reference and export: process evidence, not a generation tool's timing specification and not a judgement of artistic quality.

## Exercise and acceptance criteria
Use a timecoded picture reference and a cue sheet, run two alignment checks, changing one variable in round two. Submit the cue sheet, master, export, point-by-point measurements and cutdown retest. Acceptance requires that another person using the same frame rate and timecode origin reproduces the frame differences, that every failure has a number and direction, and that the conclusion is one dated sentence with frame rate and target timecode. Hit alignment then becomes reviewable acceptance evidence.
:::
