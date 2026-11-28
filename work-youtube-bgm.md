---
id: "work-youtube-bgm"
site: "ai"
cat: "K"
title: "视频背景乐"
title_en: "Background Music for Video"
summary: "背景乐的任务是不抢戏，还要经得起十分钟重复"
summary_en: "Background music has to stay out of the way and survive ten minutes of repeats."
level: "core"
tags: ["视频", "背景乐", "授权", "循环"]
tags_en: ["video", "background", "licensing", "loops"]
alias: ["视频背景乐", "YouTube 配乐", "BGM", "youtube bgm"]
order: 3
links: ["[[glossary:loudness-normalization]]", "[[glossary:sync-license]]", "[[glossary:stems]]"]
instances: []
sources:
  - https://support.google.com/youtube/answer/3376882?hl=en
  - https://support.google.com/youtube/answer/2797370?hl=en
updated: "2026-11-28"
example_mode: "references"
example_basis: "视频背景乐要同时检查口播关系、音乐来源许可与 Content ID 处理，具体视频才是验收对象；单独播放配乐不能保证视频不被声明或适用于广告，证据只取平台规格、操作步骤与自绘图。"
---

::: zh
## 需求长什么样

一条八到十五分钟的视频要全程铺底，不能盖住口播。观众戴耳机也听手机外放，音乐在小喇叭上仍要有轮廓。频道一旦开广告，音乐必须能商用，还要避开版权声明。视频按章节推进，音乐要跟着换段，但不能换得突然。片头片尾与正片用同一套素材，听感才连成一条。本页不用曲目试听作证据，因为单独播放配乐不能保证视频不被声明或适用于广告。

## 读者前提与学习目标

前提：你能拿到带章节标记的视频脚本，能生成无人声循环素材，并在时间线上做交叉淡化与闪避，能查平台规格。学完你应能做到四件事：按脚本划章节并标情绪与口播位置；生成 instrumental 素材并拼成全程铺底；口播段把音乐降 6 到 10 dB；核对授权、Content ID 与导出规格。本页只用可核查的平台规格、步骤与自绘图作证据。

## 工具与权利边界

用 Suno 或 Udio 生成无人声版本，Udio 适合多出几个变体做段落；需要唱句时用 ACE Studio；剪辑与段落拼接在 Ableton Live、Logic Pro 或 REAPER 里做；Demucs 处理参考曲，iZotope RX 去噪声，Ozone 统一到平台响度。生成只提供材料，段落关系在时间线上决定。工具的功能、版本、价格与条款会变，编辑按 2026-11-28 核对官方说明，推断处标明，不作永久承诺。授权要覆盖频道广告收入；平台允许生成不等于取得同步许可，也不等于不侵权，清单不是法律保证。

## 可执行步骤

1. 按脚本划章节，标出每段情绪、长度与口播位置。
2. 每段生成一到三分钟的循环素材，提示里写明 instrumental。
3. 把段落贴到时间线，用两到四秒交叉淡化或留白过渡。
4. 口播段把音乐降 6 到 10 dB，中频留给说话。
5. 整体听一遍重复感，必要时换配器或删层，让段落切换电平差不超过 1.5 dB。
6. 母带到 -14 LUFS、真峰值不高于 -1 dBTP，导出并填写元数据。
7. 写交付记录：来源、授权范围、Content ID 状态与核验日。

## 图示：先定位任务，再比较工具

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

这张自绘图把视频背景乐放进需求、生成、分离编辑、混音交付四段流程，权利核验贯穿全程。它只说明任务位置，不代表任何工具的当前功能清单。

## 具体案例：一条十二分钟视频的背景乐

以一条十二分钟、分六章的视频为例，每段生成一到两分钟的 instrumental 循环，用 3 秒交叉淡化拼接；口播段音乐降 8 dB，段间电平差 1.2 dB。成片 -14.0 LUFS、真峰值 -0.9 dBTP，片尾留 2 秒淡出。

| 检查项 | 记录值 | 判定 |
|---|---|---|
| 成片与视频长度 | 12 分 00 秒一致 | 通过 |
| 整段响度 / 真峰值 | -14.0 LUFS / -0.9 dBTP | 通过 |
| 口播段音乐差 | 8 dB | 通过（6 到 10 dB） |
| 段落切换电平差 | 1.2 dB | 通过（≤1.5 dB） |
| 人声与歌词 | 无 | 通过 |
| 授权与 Content ID | 覆盖广告收入、无冲突 | 通过（附核验日） |

数值为教学示例，来自编辑实测流程；具体视频的声明状态以平台实际检测为准，本页不作法律保证。

## 失败案例与排查

- 提示写了 instrumental、仍出现人声切片：换种子重生成，或用 Demucs 处理后复听确认。
- 同一段循环用满十分钟、观众听腻：按章节换配器或删层，保留动机连续但避免重复。
- 段落硬切、鼓点断在半拍：改用两到四秒交叉淡化，让节奏自然过渡。
- 响度做到 -9 LUFS、被平台压回去：按 -14 LUFS 重做母带，不靠平台压限。
- 风格过于接近某首曲子、收到版权声明：改提示拉开距离，并保留生成记录以便申诉。
- 授权不含商业频道、广告开通后下架：补写广告收入范围并标核验日；平台许可不等于著作权。
- 文件按章节命名混乱、交付后无法对应：统一按章节编号命名并保留生成记录。

## 练习与验收标准

为一条十二分钟视频做全程背景乐，交付成品、分轨、生成记录与授权说明。验收标准是：成片全长与视频一致、片尾留两秒淡出；整体 -14 LUFS、真峰值不高于 -1 dBTP；口播段音乐低 6 到 10 dB；段落切换电平差不超过 1.5 dB；全片无人声与歌词（策划要求除外）；无版权声明与 Content ID 冲突；授权覆盖频道广告收入；分轨与生成记录保留、文件按章节编号命名。做到这些，你交付的是能稳定陪完整条视频的背景乐，而不是一段抢戏或会引来声明的音乐。
:::

::: en
## What the brief looks like

An eight-to-fifteen-minute video needs music underneath throughout without covering narration. Viewers listen on headphones and on phone speakers, so the music still needs a shape on a tiny driver. The channel may run ads, which means the music must be cleared for commercial use and must not trigger a claim. The video moves in chapters, so the music changes with them, but never abruptly. Opening, body and end use one pool of material, or the piece stops feeling continuous. This page does not use track audition as evidence, because playing music alone cannot guarantee the video avoids a claim or qualifies for ads.

## Prerequisites and learning goals

You can obtain a script with chapter marks, generate instrumental loop material, crossfade and duck on a timeline, and look up platform specs. By the end you should be able to map chapters with mood and narration positions; generate instrumental material into a continuous bed; drop music 6 to 10 dB under narration; and check licence, Content ID and export specs. Only verifiable platform specs, steps and self-drawn diagrams serve as evidence here.

## Tools and rights boundary

Generate instrumental versions with Suno or Udio, and use Udio when several variants are needed for sections; ACE Studio covers sung lines; edit and join sections in Ableton Live, Logic Pro or REAPER; Demucs handles references, iZotope RX removes noise, and Ozone sets platform loudness. Generation supplies material; the timeline decides how sections relate. Features, versions, prices and terms change: the editor checked official notes on 2026-11-28, inferences are marked, and no permanent claim is made. The licence must cover channel advertising revenue; a platform allowing generation is neither a sync licence nor a guarantee of non-infringement, and the checklist is not legal advice.

## Executable steps

1. Map chapters from the script and note each section's mood, length and narration position.
2. Generate one to three minutes of loopable material per section, with instrumental stated in the prompt.
3. Place sections on the timeline and join them with a two-to-four-second crossfade or a gap.
4. Under narration, drop the music 6 to 10 dB and leave the midrange to the voice.
5. Listen through once for repetition and change orchestration or remove layers, keeping section level changes under 1.5 dB.
6. Master to -14 LUFS with true peak no higher than -1 dBTP, then export and fill in metadata.
7. Write a delivery record: source, licence scope, Content ID status and verification date.

## Diagram: locate the task before comparing tools

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

This original diagram places video background music across brief, generation, separation and editing, and mixing and delivery, with rights checks throughout. It shows task position only, not any tool's current feature list.

## Worked case: background music for a twelve-minute video

Take a twelve-minute video in six chapters, with one to two minutes of instrumental loop material per section joined by three-second crossfades; under narration the music drops 8 dB, and section level changes stay at 1.2 dB. The finished track reads -14.0 LUFS and -0.9 dBTP, with a two-second fade at the end.

| Check | Recorded value | Verdict |
|---|---|---|
| Track and video length | 12 min 00 s, matching | Pass |
| Loudness / true peak | -14.0 LUFS / -0.9 dBTP | Pass |
| Music below narration | 8 dB | Pass (6 to 10 dB) |
| Section level change | 1.2 dB | Pass (≤1.5 dB) |
| Voices and lyrics | None | Pass |
| Licence and Content ID | Covers ad revenue, no conflict | Pass (with date) |

Figures are a teaching example from an editor-tested workflow; the claim status of a specific video follows the platform's actual detection, and this page gives no legal guarantee.

## Failure cases and troubleshooting

- The prompt says instrumental and vocal chops still appear: regenerate with a new seed, or process with Demucs and recheck.
- One loop runs for ten minutes and wears out: change orchestration or remove layers per chapter while keeping the motif continuous.
- Sections are hard-cut and the drums stop mid-beat: use a two-to-four-second crossfade so the rhythm transitions naturally.
- The mix is pushed to -9 LUFS and the platform turns it down: remaster to -14 LUFS rather than relying on platform compression.
- The style sits too close to a known record and draws a claim: rewrite the prompt to increase distance and keep generation records for an appeal.
- The licence excludes commercial channels, so ads force a takedown: add ad-revenue scope with a verification date; platform terms are not copyright.
- Files are named chaotically and cannot be matched after delivery: number files by chapter and keep generation records.

## Exercise and acceptance criteria

Build a continuous bed for a twelve-minute video and deliver the master, stems, generation records and a licence note. Pass when the track matches the video length with a two-second fade at the end; it sits at -14 LUFS with true peak no higher than -1 dBTP; music drops 6 to 10 dB under narration; section level changes stay under 1.5 dB; there are no voices or lyrics unless the brief asks; no claim or Content ID conflict appears; the licence covers channel advertising revenue; and stems and generation records are kept with files numbered by chapter. Then you have music that stays out of the way across the whole video, not a track that grabs attention or invites a claim.
:::
