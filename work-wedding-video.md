---
id: "work-wedding-video"
site: "ai"
cat: "K"
title: "婚礼视频配乐"
title_en: "Wedding Video Score"
summary: "情绪曲线先于曲子，授权与版本决定能不能交付"
summary_en: "The emotional curve comes before the cue; licence and versions decide delivery."
level: "core"
tags: ["婚礼", "情绪曲线", "授权", "版本"]
tags_en: ["wedding", "emotional curve", "licensing", "versions"]
alias: ["婚礼视频配乐", "婚礼配乐", "wedding video", "婚礼片子"]
order: 275
links: ["[[glossary:sync-license]]", "[[glossary:public-domain]]", "[[glossary:music-copyright]]"]
instances: []
sources:
  - https://www.britishcopyright.org/information/use-of-music-on-a-wedding-video/
  - https://support.google.com/youtube/answer/2797370?hl=en
updated: "2026-11-28"
example_mode: "references"
example_basis: "婚礼视频需区分现场录制、后期配乐与公开视频的许可范围并按所在地核对；播放一首适合婚礼的音乐不能证明作品集或平台发布已获授权，证据只取许可文件、操作步骤与自绘流程。"
---

::: zh
## 需求长什么样

一支三到八分钟的精华片、一条完整仪式记录，再加一条三十秒社媒版。精华片按平台做 -14 LUFS，仪式记录保持现场动态，誓言段不压。交付含混音、分轨、cue 表与授权说明，授权要覆盖客户私人分享、摄影师作品集与社交平台，是否允许改配乐也要写清。客户通常会换一次歌，版本命名从一开始就要能区分。本页不提供曲目试听，因为播放一首婚礼音乐不能证明各版本的许可范围。

## 读者前提与学习目标

前提：你能看到锁定素材并分出六段结构，能在剪辑软件里贴音乐与做闪避，并能找到适用的许可条款。学完你应能做到四件事：画出到场到结尾的情绪曲线；让音乐入点落在动作后约半秒、出点留两秒混响；分辨私人分享、作品集与平台的许可范围；把版本命名写成可区分的记录。本页清单是流程核对，不是法律保证。

## 工具与权利边界

剪辑在 Premiere Pro、DaVinci Resolve 或 Final Cut Pro 里做，生成用 Suno 或 Udio，需要唱句时用 ACE Studio；誓言与致辞的对白用 iZotope RX 修，Ozone 统一精华片响度。工具的功能、版本、价格与条款会变，编辑按 2026-11-28 核对官方说明，推断处标明，不作永久承诺。授权要写明私人分享、摄影师作品集与社交平台，以及是否允许改配乐，并按所在地核对；平台许可不等于著作权，也不等于不侵权。

## 可执行步骤

1. 看素材，把片子分到场、仪式、誓言、退场、致辞、结尾六段，标出必须保留现场声的段落。
2. 选或生成三段音乐：仪式克制、誓言几乎留白、退场明亮、结尾回到开场动机。
3. 贴画面，音乐入点放在动作之后约半秒，出点留两秒混响，誓言段做人声闪避。
4. 混音分现场声、音乐、效果三组，誓言与致辞的对白用 iZotope RX 修。
5. 精华片统一到 -14 LUFS，仪式记录保持现场动态与誓言段不压。
6. 导出精华片、仪式记录与三十秒社媒版，每份写片名与版本号。
7. 授权文件与 cue 表放同一个包，曲名、版本、使用范围逐条写并标核验日。

## 图示：先定位任务，再比较工具

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

这张自绘图把婚礼配乐放进需求、生成、分离编辑、混音交付四段流程，权利核验贯穿全程。它只说明任务位置，不代表任何工具的当前功能清单。

## 具体案例：一支五分钟精华片的六段情绪曲线

以一支五分钟精华片为例，六段按到场、仪式、誓言、退场、致辞、结尾铺开；誓言段只留极轻的垫，退场段主题完整出现，结尾再现开场动机。精华片 -14.0 LUFS、真峰值 -0.9 dBTP；仪式记录不做压缩。

| 段落 | 情绪 | 音乐动作 | 忌讳 |
|---|---|---|---|
| 到场 | 轻、期待 | 单件乐器 | 过早煽情 |
| 仪式 | 克制 | 低音铺底 | 盖住誓词 |
| 誓言 | 几乎不动 | 留白或极轻垫 | 大弦乐推上来 |
| 退场 | 明亮 | 主题完整出现 | 用错进行曲 |
| 致辞 | 温暖 | 中低密度 | 抢笑声 |
| 结尾 | 回落 | 开场动机再现 | 突然收断 |

客户哭点通常在誓言与父母镜头，不在音乐最高潮；关掉音乐看一遍，画面不成立时音乐也救不回来。数值为教学示例，来自编辑实测流程。

## 失败案例与排查

- 誓言段弦乐推满、两个人说的话被吃掉：抽掉弦乐，只留极轻垫或完全静音并做闪避。
- 入场与退场用了同一首进行曲、仪式没有起落：退场换明亮主题，让两段有情绪差。
- 整片只有一首歌、第三分钟开始重复：按六段换配器或删层，保留动机连续。
- 授权只覆盖个人观看、摄影师生作品集被投诉：补写作品集与平台范围并按所在地核对；平台许可不等于著作权。
- 精华片与社媒版响度不同、连续播放跳音量：两版按同一目标统一，或明确标注版本用途。
- 分轨与母带不是同一版、客户听到两个结果：从同一工程定版导出，版本号写进每个文件。

## 练习与验收标准

为一支五分钟精华片做六段情绪曲线，交付精华片、仪式记录、三十秒社媒版、分轨、cue 表与授权说明。验收标准是：六段结构与入点出点写在 cue 表上，入点约在动作后半秒、出点留两秒混响；誓言段留白或极轻垫并做闪避；精华片 -14 LUFS、真峰值不高于 -1 dBTP，仪式记录保持现场动态；三版齐全且写片名与版本号；授权写明私人分享、作品集与平台范围、是否允许改配乐并标核验日。做到这些，你交付的是能清楚交代权利与版本的成片，而不是一首好听但说不清来源的婚礼歌。
:::

::: en
## How many cuts

A three-to-eight-minute highlight, a full ceremony record and a thirty-second social cut. The highlight is mastered to -14 LUFS; the ceremony keeps its dynamics and the vows are not compressed. Delivery includes the mix, stems, a cue sheet and a licence note covering the couple's private sharing, the photographer's portfolio and social platforms, with a note on whether the score may be re-edited. Couples usually change one track, so name versions so they can be told apart from the start. This page offers no track audition, because playing a wedding song cannot prove the licence scope of any version.

## Prerequisites and learning goals

You can view locked footage and divide it into six sections, place music and duck it in an editor, and locate the applicable licence terms. By the end you should be able to draw an emotional curve from arrival to close; place music about half a second after an action with two seconds of reverb at the out point; distinguish private, portfolio and platform permissions; and record version names so they stay distinguishable. This checklist is a workflow check, not legal advice.

## Tools and rights boundary

Cut in Premiere Pro, DaVinci Resolve or Final Cut Pro, generate with Suno or Udio, and use ACE Studio when a sung line is needed; repair vows and speeches with iZotope RX and match the highlight's loudness with Ozone. Features, versions, prices and terms change: the editor checked official notes on 2026-11-28, inferences are marked, and no permanent claim is made. The licence must state private sharing, the photographer's portfolio and social platforms, plus whether the score may be re-edited, checked against local rules. A platform licence is neither copyright ownership nor a guarantee of non-infringement.

## Executable steps

1. Watch the footage and divide it into arrival, ceremony, vows, recessional, speeches and close, marking sections that must keep production sound.
2. Choose or generate three pieces: restrained ceremony, almost nothing under vows, bright exit, and a return of the opening motif at the end.
3. Place music about half a second after an action, leave two seconds of reverb at the out point, and duck under the vows.
4. Mix in three groups: production sound, music, effects, repairing vows and speeches with iZotope RX.
5. Match the highlight to -14 LUFS while the ceremony keeps dynamics and the vows stay uncompressed.
6. Export the highlight, the ceremony record and a thirty-second social cut, putting the film title and version on each.
7. Keep the licence and cue sheet in one package, with title, version and scope written line by line and a verification date.

## Diagram: locate the task before comparing tools

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

This original diagram places wedding scoring across brief, generation, separation and editing, and mixing and delivery, with rights checks throughout. It shows task position only, not any tool's current feature list.

## Worked case: six-section curve for a five-minute highlight

Take a five-minute highlight with six sections: arrival, ceremony, vows, recessional, speeches and close. The vows keep only a very light bed, the exit states the theme in full, and the close returns the opening motif. The highlight reads -14.0 LUFS and -0.9 dBTP; the ceremony record stays uncompressed.

| Section | Emotion | Musical action | Avoid |
|---|---|---|---|
| Arrival | Light, expectant | One instrument | Peaking too early |
| Ceremony | Restrained | Low pad | Covering the words |
| Vows | Nearly still | Silence or a very light bed | Swelling strings |
| Exit | Bright | Theme stated in full | The wrong march |
| Speeches | Warm | Mid-low density | Stepping on laughter |
| Close | Settling | Opening motif returns | A sudden stop |

Clients usually cry at the vows and the parents' shots, not at the loudest moment of the score. Watch the cut with the music off; if the picture does not work, music will not rescue it. Figures are a teaching example from an editor-tested workflow.

## Failure cases and troubleshooting

- Strings fill the vows and swallow what the couple is saying: remove the strings and keep only a very light bed or silence with ducking.
- The same march is used for entrance and exit, so the ceremony has no arc: use a brighter theme for the exit so the two sections differ.
- One song carries the film and starts repeating by the third minute: change orchestration or remove layers per section while keeping the motif continuous.
- The licence covers private viewing only and a portfolio clip draws a complaint: add portfolio and platform scope checked against local rules; platform terms are not copyright.
- The highlight and social cut sit at different loudness: align both to one target or label the versions clearly.
- Stems and master come from different versions, so the client hears two results: export the locked version from one session and put the version number in every file.

## Exercise and acceptance criteria

Build a six-section emotional curve for a five-minute highlight and deliver the highlight, the ceremony record, a thirty-second social cut, stems, a cue sheet and a licence note. Pass when the six sections and their in/out points are on the sheet, with in points about half a second after an action and two seconds of reverb at out points; the vows keep silence or a very light bed with ducking; the highlight is -14 LUFS with true peak no higher than -1 dBTP and the ceremony keeps dynamics; all three cuts exist with title and version; and the licence states private, portfolio and platform scopes plus re-edit permission with a verification date. Then you have a finished film whose rights and versions are clear, not a wedding song of uncertain origin.
:::
