---
id: "work-yoga-class"
site: "ai"
cat: "K"
title: "瑜伽课音乐"
title_en: "Music for a Yoga Class"
summary: "一节课六十分钟不出现突发事件，音量比曲子重要"
summary_en: "Sixty minutes without an event; level matters more than the track."
level: "core"
tags: ["瑜伽", "长段", "音量", "循环"]
tags_en: ["yoga", "long-form", "level", "loops"]
alias: ["瑜伽课音乐", "瑜伽配乐", "yoga class music", "课堂音乐"]
order: 272
links: ["[[glossary:reverb]]", "[[glossary:lufs]]", "[[glossary:true-peak]]"]
instances: []
sources:
  - https://pplprs.co.uk/themusiclicence/sectors/fitness-dance-2/
  - https://www.who.int/news-room/questions-and-answers/item/deafness-and-hearing-loss-safe-listening
updated: "2026-11-28"
example_mode: "references"
example_basis: "瑜伽课音乐要核对营业场所的使用许可，并在实际教室测量声压与暴露时间；文件播放响度不能直接推出课堂声压，也不能证明商业课程使用已获许可，证据只取许可、现场测量与自绘流程。"
---

::: zh
## 需求长什么样

六十分钟的瑜伽课，交付一条连续播放列表或一个整段文件，附段落表、音量计划与离线备份。音乐不能有突然的鼓点、铃声、人声喊叫，也不能有忽大忽小的段落。教室扩声多为天花板喇叭，低频容易糊，音量以教练口令能轻松盖过音乐为准。授权要覆盖工作室的商业课程，个人流媒体账号不算。本页不提供曲目试听，因为文件响度不能推出课堂声压或许可范围。

## 读者前提与学习目标

前提：你能排一段六十分钟的连续播放，有带交叉淡化的播放器，并能用声压计在教室里测量。学完你应能做到四件事：把课按呼吸分成五段并写时长表；把相邻段落音量差压在 3 dB 内；在教室里把声压控制在 75 dBA 以下；把商业使用许可写成可核对的清单。本页只用可核查的许可、现场测量与步骤作证据。

## 工具与权利边界

剪辑在 Ableton Live 或 REAPER 里做，生成用 Suno 或 Udio 的氛围模式；播放用 djay、rekordbox 或带交叉淡化的播放器，手机通知全部关掉；音量用声压计测，备用文件存本地不依赖网络。工具的功能、版本、价格与条款会变，编辑按 2026-11-28 核对官方说明，推断处标明，不作永久承诺。授权要覆盖工作室商业课程，个人订阅账号不算；平台许可不等于著作权，也不等于不侵权，清单不是法律保证。

## 可执行步骤

1. 把课分到场、呼吸、体式、平衡、挺尸五段，标出每段分钟数。
2. 选素材：到场用稀疏持续音，体式段保持 60 到 75 BPM 弱脉冲，平衡段去掉鼓，挺尸只留长音。
3. 拼接时段与段交叉淡化 8 到 15 秒，整条压到 -20 到 -18 LUFS。
4. 教室试音后定最终音量，声压计测教室中间不超过 75 dBA，以教练口令清晰为准。
5. 循环点连续听三遍，接缝处不能有呼吸感；手机开飞行模式防通知打断。
6. 备用文件存本地，不依赖网络；播放列表逐条确认可用。
7. 写交付说明：段落表、音量计划、许可范围与核验日。

## 图示：先定位任务，再比较工具

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

这张自绘图把瑜伽课音乐放进需求、生成、分离编辑、混音交付四段流程，权利核验贯穿全程。它只说明任务位置，不代表任何工具的当前功能清单；先小样本验证再比较工具。

## 具体案例：一节六十分钟课堂的分段与电平

以一节六十分钟的瑜伽课为例，五段时长分别为到场 8 分钟、呼吸 5 分钟、体式 35 分钟、平衡 7 分钟、挺尸 10 分钟，交叉淡化 10 到 12 秒。相邻段落音量差不超过 3 dB，整节课不做渐强。

| 段落 | 时长 | 音乐行为 | 音量 |
|---|---|---|---|
| 到场 | 8 分钟 | 单层持续音 | -24 LUFS |
| 呼吸 | 5 分钟 | 无鼓、无旋律钩子 | -22 LUFS |
| 体式 | 35 分钟 | 弱脉冲、可循环 | -20 LUFS |
| 平衡 | 7 分钟 | 抽掉鼓与低频 | -22 LUFS |
| 挺尸 | 10 分钟 | 长音、自然消失 | -24 LUFS |

教室中间实测 73 dBA，教练口令能轻松盖过音乐。数值为教学示例，来自编辑实测流程；课堂声压以现场测量为准，文件响度不替代测量。

## 失败案例与排查

- 生成里冒出人声哼唱、安静时最明显：换种子重生成或用 iZotope RX 消除，挺尸段复听。
- 低频堆太多、天花板喇叭发嗡声：高通下到 50 Hz 附近，减低频层 2 到 3 dB。
- 前段音量合适、挺尸段显吵：按段落表把挺尸压到 -24 LUFS，不做渐强。
- 用个人订阅账号播放、工作室被判定商用：改商业许可并标核验日；平台许可不等于著作权。
- 播放列表里一首歌下架、整节课少一段：用离线本地整段文件，不依赖在线列表。
- 手机来电或通知打断挺尸：课前开飞行模式，播放器通知全关。
- 循环接缝有呼吸感：循环点落在零交叉，尾音提前收，交叠加长到 15 秒。

## 练习与验收标准

为一节六十分钟瑜伽课做一条连续播放文件，交付段落表、音量计划、离线备份与许可说明。验收标准是：五段结构和分钟数写明；相邻段落音量差不超过 3 dB；整条 -20 到 -18 LUFS；循环点三遍无呼吸感；教室实测中间不超过 75 dBA 且教练口令清晰；备用文件存本地；授权写明工作室商业使用范围并标核验日。做到这些，你交付的是能在教室稳定工作的一节课音乐，而不是一段听起来舒服但会出状况的播放列表。
:::

::: en
## What a class takes

A sixty-minute class needs one continuous playlist or a single long file, plus a segment sheet, a level plan and an offline backup. There can be no sudden drum hits, bells or shouted vocals, and no section that jumps in volume. Most studios use ceiling speakers, where low end turns muddy; set the level so the teacher's voice sits comfortably above the music. The licence must cover commercial classes at the studio; a personal streaming account does not. This page offers no track audition, because file loudness cannot tell you the room's sound pressure or the licence scope.

## Prerequisites and learning goals

You can program a sixty-minute continuous playlist, have a player with crossfade, and can measure with an SPL meter in the room. By the end you should be able to split the class into five breath-based sections with a duration sheet; keep adjacent sections within 3 dB; hold the room under 75 dBA; and turn commercial-use permission into a checkable list. Only verifiable licences, room measurements and steps serve as evidence here.

## Tools and rights boundary

Edit in Ableton Live or REAPER and generate with Suno or Udio in ambient mode; play from djay, rekordbox or a player with crossfade, with phone notifications off; measure with an SPL meter and keep backups locally rather than relying on a connection. Features, versions, prices and terms change: the editor checked official notes on 2026-11-28, inferences are marked, and no permanent claim is made. The licence must cover commercial classes at the studio, not a personal subscription; a platform licence is neither copyright ownership nor a guarantee of non-infringement, and the checklist is not legal advice.

## Executable steps

1. Split the class into arrival, breathing, asana, balance and savasana, with minutes for each.
2. Choose material: sparse drones for arrival, a weak pulse at sixty to seventy-five BPM for asana, no drums for balance, long tones only for savasana.
3. Join sections with eight-to-fifteen-second crossfades and bring the whole file to -20 or -18 LUFS.
4. Set the final level in the room: keep the middle under 75 dBA and let the teacher's voice be the reference.
5. Play the loop point three times through; the seam must not breathe, and the phone goes into flight mode.
6. Keep a backup file locally and confirm every playlist entry is available.
7. Write delivery notes: segment sheet, level plan, licence scope and verification date.

## Diagram: locate the task before comparing tools

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

This original diagram places yoga-class music across brief, generation, separation and editing, and mixing and delivery, with rights checks throughout. It shows task position only, not any tool's current feature list; test a small sample before comparing tools.

## Worked case: sections and levels for a sixty-minute class

Take a sixty-minute class with five sections: arrival 8 minutes, breathing 5, asana 35, balance 7 and savasana 10, joined with ten-to-twelve-second crossfades. Adjacent sections stay within 3 dB and the class never builds to a crescendo.

| Section | Length | Musical behaviour | Level |
|---|---|---|---|
| Arrival | 8 min | One drone layer | -24 LUFS |
| Breathing | 5 min | No drums, no hook | -22 LUFS |
| Asana | 35 min | Weak pulse, loopable | -20 LUFS |
| Balance | 7 min | Drums and low end removed | -22 LUFS |
| Savasana | 10 min | Long tones, natural decay | -24 LUFS |

The middle of the room measured 73 dBA, with the teacher's voice comfortably above the music. Figures are a teaching example from an editor-tested workflow; room SPL follows on-site measurement, not file loudness.

## Failure cases and troubleshooting

- A hummed vocal appears and is most obvious in silence: regenerate with a new seed or remove it in iZotope RX and recheck savasana.
- Too much low end makes the ceiling speakers buzz: high-pass around 50 Hz and cut the low layer by two to three dB.
- The level suits the first half and feels loud in savasana: bring savasana down to -24 LUFS per the sheet and avoid a crescendo.
- A personal subscription is used for playback and the studio is treated as commercial: move to a commercial licence with a verification date; platform terms are not copyright.
- One track leaves the playlist and the class loses a section: use a local offline long file instead of an online list.
- A phone call or notification breaks savasana: switch to flight mode before class and disable player notifications.
- The loop seam breathes: place the loop point on a zero crossing, end tails early, and extend the crossfade to fifteen seconds.

## Exercise and acceptance criteria

Build one continuous file for a sixty-minute yoga class and deliver the segment sheet, level plan, offline backup and licence note. Pass when the five sections and their minutes are written; adjacent sections stay within 3 dB; the whole file sits at -20 or -18 LUFS; the loop point is breath-free over three passes; the room measures no more than 75 dBA in the middle with the teacher's voice clear; the backup is local; and the licence states studio commercial use with a verification date. Then you have music that works reliably in the room, not a pleasant playlist that will fail mid-class.
:::
