---
id: "documentary-scoring"
site: "ai"
cat: "F"
title: "纪录片配乐"
title_en: "Scoring Documentary"
summary: "纪录片音乐要能铺十分钟，也要在采访开口时立刻消失"
summary_en: "Documentary music must sustain ten minutes and vanish the moment an interview begins."
level: "core"
tags: ["纪录片", "铺底", "采访", "历史质感"]
tags_en: ["documentary", "underscore", "interview", "period texture"]
alias: ["纪录片音乐", "纪实配乐", "documentary score"]
order: 166
links: ["[[glossary:cue]]", "[[glossary:dynamics]]", "[[glossary:incidental-music]]"]
instances: []
sources:
  - https://www.ableton.com/en/manual/working-with-video/
  - https://www.ableton.com/en/manual/mixing/
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论对白与画面下的音乐编辑，需要在真实画面、对白和混音轨中确认进出点；普通 MIDI 没有采访录音和视频，不能证明纪录片对白被正确让位。"
---

::: zh
纪录片里最重要的是信息：采访、旁白、现场声。音乐的工作是让这些信息更容易被听进去，而不是替它们说话。本页把长段铺底、让位与历史质感写成可核查的步骤和段落表。工具手册属于官方声明，本页的编辑顺序属于编辑实测，对某段该用多少音乐属于编辑推断；核验日 2026-11-28，不写永久承诺。

## 问题：音乐托着信息，不抢戏

判断一段配乐合不合格，把画面关掉只听声音：如果音乐抢走了注意力，它就太满了。好的纪录片配乐常常让人记不住旋律，只记得某个时刻的感觉。生成工具擅长给八小节，不擅长给十分钟，因此长段要自己拼，并逐段确认它有没有盖过信息。

## 读者前提与学习目标

前提：你有带采访与画面标记的片段，能做音乐与对白的同轨试听。学完后你应能做到四件事：用一个小材料维持长段而不换主题；在采访前后做可复位的让位；按段落表控制密度与进出；清理生成素材的长渐弱与循环尾巴。时间码写法见[配乐时间表](../cue-sheet-template/)。

## 长段靠什么维持

纪录片的一个段落可能长达十分钟，音乐要在里面持续存在又不重复到烦。做法是用一个很小的材料：几个音、一个音色、一个低频脉动，靠配器和音区变化维持，而不是靠旋律不断展开。每两到三分钟换一次织体，让耳朵有新的东西抓，但不要换主题。历史段落的年代感来自录音质感、乐器编制和演奏习惯：更窄的频响、更少的低频、轻微噪声底、不平均律动；模仿时要克制，噪声太多会像收音机故障。

## 可执行步骤：从看片到让位

1. 通看全片，标出采访、旁白、现场声与情绪高潮的时间范围。
2. 为每段写一句音乐职责，参照下面的段落表，不写「感人」「宏大」这类结论。
3. 设计一个小材料，列出可调维度：音区、音色、密度、低频脉动。
4. 按段落生成素材，长段用多段拼接，接缝处检查尾音与情绪是否连续。
5. 采访开口前一至两秒把音乐收到很低或直接停，句尾后再回来。
6. 回来时不做原音量的突然跳变，设置复位时间并试听。
7. 有多个受访者时保持一条音乐线，不每换一个人就换一首。
8. 清理长渐弱与循环尾巴，最后在真实对白轨上复听，见[交付到引擎](../delivering-to-engine/)。

## 图示：时间线切点与响度

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：十分钟段落的段落表

以下为虚拟教学项目，密度为相对等级，不代表任何作品的实际配乐方案。

| 段落 | 时长 | 音乐职责 | 密度 | 进出方式 |
|---|---:|---|---|---|
| 开场 | 0:00–1:30 | 建立时间与地点 | 中，一个有特征的音色 | 从环境声淡入 |
| 采访一 | 1:30–4:00 | 让位 | 低或无 | 句首前 1 秒收，句尾后复位 |
| 叙述蒙太奇 | 4:00–6:00 | 维持推进 | 中，节奏稳定 | 画面切换处切 |
| 历史资料 | 6:00–8:00 | 提供年代感 | 低，偏原声 | 与档案声音错开 |
| 情绪高潮 | 8:00–8:40 | 托住观点 | 高，但短 | 全片只出现一次 |
| 结尾 | 8:40–10:00 | 留白 | 低或只留环境 | 不做总结 |

十分钟里只有四十秒是高密度，其余段落靠音色与织体变化维持。若情绪高潮出现两次，观众会分不清哪一处是真正的高点；密度值须在真实混音里试听后调整。

## 失败案例与排查

- 音乐从头铺到尾：按段落表设留白，让高潮有地方可去。
- 采访开口音乐还在：提前一至两秒收，句尾后再复位，别突然回到原音量。
- 每换一个受访者就换一首：保持一条音乐线，只改织体。
- 情绪替观众下结论：画面还在陈述时不要先把音乐哭出来。
- 长渐弱盖到采访开头：清理生成素材的尾巴，再复听接缝。
- 复古质感太满：减少噪声与失真量，避免整部片子泡在同一种复古里。
- 十分钟逐段生成不一致：固定一个小材料，每两到三分钟只换织体不换主题。

## 练习与验收标准

取一段虚拟的十分钟纪录片结构，做一张至少六行的段落表，并完成一次采访让位测试。验收标准是：每段都有时长、职责、密度与进出方式；高密度段落在全片只出现一次；采访前收与句尾复位都写明时间；接缝尾音已清理；多受访者共用一条音乐线；历史质感不含过量噪声；结论区分官方声明、编辑实测与编辑推断并写明核验日期。做到这些，音乐才能托住信息而不是替信息说话。
:::

::: en
Documentary carries information first: interviews, voice-over, location sound. Music exists to make that information easier to take in, not to speak in its place. This page turns long underscore, ducking and period texture into checkable steps and a section table. Tool manuals are official statements, the editing order here is an editorial test, and how much music a passage needs is editorial inference; verification date 2026-11-28, with no permanent promise.

## The problem: music supports, it does not lead

A simple test is to close the picture and listen: if the music takes attention, it is too full. A good documentary score is often hard to hum afterwards; what stays is the feeling of a particular moment. Generation tools are good at eight bars and poor at ten minutes, so long spans have to be assembled and each section checked for whether it covers the information.

## Prerequisites and learning goals

You need a passage with interviews and picture markers and the ability to audition music against dialogue. By the end you should be able to sustain a long section with one small cell without changing theme; duck and restore music around interviews; control density and entries with a section table; and clean long fades and loop tails. Timecode conventions are covered in the [Music Spotting Sheet](../cue-sheet-template/).

## Sustaining a long stretch

A single sequence can run ten minutes, and the music has to remain present without becoming repetitive. Use a small cell, a few notes, one timbre, a low pulse, and hold it through changes of orchestration and register rather than continuous melodic development. Change texture every two or three minutes so the ear has something new, but do not change the theme. Period feel comes from recording character, instrumentation and playing habits: narrower bandwidth, less low end, a little noise floor, uneven timing. Imitation takes restraint, because too much noise sounds like a broken radio.

## Executable steps: from viewing to ducking

1. Watch the whole film and mark the ranges of interviews, narration, location sound and emotional peaks.
2. Write one musical job per section using the table below, avoiding conclusions such as moving or epic.
3. Design a small cell and list its adjustable dimensions: register, timbre, density and low pulse.
4. Generate per section, assemble long spans and check tails and mood continuity at each seam.
5. Pull the music down or stop it one to two seconds before an interview begins, and bring it back after the last word.
6. Avoid returning in one jump at the previous level; set a restore time and audition it.
7. With several subjects, keep one musical thread instead of changing tracks with each face.
8. Clean long fades and loop tails, then review against the real dialogue track; see [Delivering to the Engine](../delivering-to-engine/).

## Diagram: edit points and loudness

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a section table for ten minutes

The following is a fictional teaching project; density levels are relative and describe no real scoring plan.

| Section | Duration | Musical job | Density | Entry and exit |
|---|---:|---|---|---|
| Opening | 0:00–1:30 | Establish time and place | Medium, one distinctive timbre | Fade in from location sound |
| Interview 1 | 1:30–4:00 | Yield | Low or none | Duck 1 s before first word, restore after last |
| Narration montage | 4:00–6:00 | Maintain momentum | Medium, steady pulse | Cut on the picture edit |
| Archive material | 6:00–8:00 | Suggest period | Low, mostly acoustic | Sit clear of the archival audio |
| Emotional peak | 8:00–8:40 | Support the argument | High but brief | Once in the whole film |
| Ending | 8:40–10:00 | Leave space | Low, or ambience only | Do not summarise |

Only forty seconds of ten minutes are high density; the rest is held by timbre and texture change. A second emotional peak leaves the audience unsure which one matters, so density values must be adjusted against the real mix.

## Failure cases and troubleshooting

- Wall-to-wall music: use the section table to create space so the climax has somewhere to go.
- Music still playing as an interview starts: duck one to two seconds early and restore after the last word.
- Changing tracks with each new subject: keep one thread and change only texture.
- Music concluding the argument before the picture does: do not weep while the film is still stating facts.
- A long fade covering the first words: clean generated tails and recheck the seam.
- Too much retro wash: reduce noise and distortion so the film does not sit in one mannerism.
- Inconsistent ten-minute assembly: hold one small cell and change texture every two or three minutes, not the theme.

## Exercise and acceptance criteria

Take a fictional ten-minute structure, produce a section table of at least six rows and run one interview-ducking test. Pass when each section has duration, job, density and entry or exit; the high-density section occurs once; ducking and restore times are stated in seconds; seam tails were cleaned; several subjects share one musical thread; period texture is not overloaded with noise; and the conclusion distinguishes official statement, editorial test and editorial inference with a verification date. Then the music carries the information rather than speaking in its place.
:::
