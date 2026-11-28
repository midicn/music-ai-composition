---
id: "tool-ai-lyric-video"
site: "ai"
cat: "J"
title: "歌词视频工具"
title_en: "Lyric Video Tools"
summary: "歌词视频先赢在对齐，再谈模板；词曲与录音授权要分开清。"
summary_en: "Lyric videos are won on sync before templates, and words and recordings clear separately."
level: "core"
tags: ["歌词视频", "字幕", "同步", "授权"]
tags_en: ["lyric video", "subtitles", "sync", "licensing"]
alias: ["歌词字幕", "动态歌词", "卡拉 OK 视频"]
order: 253
links: ["[[glossary:sync-license]]", "[[glossary:music-copyright]]", "[[glossary:master-rights]]", "[[glossary:phrase]]"]
tool_kind: "service"
tool_vendor: "剪映、Rotor Videos"
tool_form: "视频编辑器"
tool_platforms: ["macOS", "Windows", "iOS", "Android"]
tool_price: "免费 + 订阅"
tool_jobs: ["字幕", "视频", "发布"]
tool_verified: "2026-10-31"
instances: []
sources:
  - https://www.w3.org/TR/webvtt1/
  - https://support.google.com/youtube/answer/2797370?hl=en
  - https://www.copyright.gov/register/pa-sr.html
  - https://support.distrokid.com/hc/en-us/articles/360013648953-Uploading-Cover-Songs-to-DistroKid
updated: "2026-11-28"
example_mode: "references"
example_basis: "歌词视频需要逐句核对时间码、字幕布局及音乐使用权；单独播放音乐没有字幕轨和画幅信息，不能证明词级对齐或视频授权已经完成。"
---

::: zh
歌词视频的成败在时间轴，不在特效。本页把判断依据限定在字幕标准、逐句核对步骤与自绘流程图上：单独播放音乐看不到字幕轨，也读不到授权状态，不能证明词级对齐或视频许可已经完成。

## 问题与适用边界
对齐常见三档：按句手动打点、导入 LRC 或 SRT、词级强制对齐。手动最稳也最慢；字幕文件快，遇到前奏、间奏与反复段落仍要手改；词级对齐能逐字高亮，但中文分词、拖腔与合唱最容易错位。先把精度目标定下来，再选工具。

| 做法 | 精度 | 花的力气 | 适合 |
|---|---|---|---|
| 手动打点 | 到句，可到字 | 高，逐句听 | 单曲、改稿多 |
| LRC / SRT 导入 | 到句 | 低，需清理时间码 | 已有歌词、批量交付 |
| 词级强制对齐 | 到字 | 中，需逐句校对 | 卡拉 OK 式高亮 |
| 节拍网格吸附 | 到拍 | 中，先定速度 | 说唱、密集歌词 |

## 读者前提与学习目标
前提：你有一段已混好的音频、逐行歌词文本，以及能导出 SRT 或 WebVTT 的编辑器。学完后你应能写出一份逐句时间码表；按发布平台确定画幅与安全区；区分词曲同步许可与录音使用许可；在改词后重跑对齐并交付可编辑工程。时间码格式参考 WebVTT 标准，字幕上传规则以平台当前文档为准。

## 可执行步骤
1. 定画幅：先确认横屏、竖屏或方形，再选模板。
2. 清文本：歌词存成纯文本加行号，按语义分行，不按字数。
3. 打点：先对齐副歌，再补主歌，最后前奏与尾奏；每句记录入点与出点。
4. 校对：拖腔句按字拆点，合唱句单独标记，逐句回放核对。
5. 加样式：字体、动画与内置素材逐项确认商用许可；副歌可换色，不要整首不停变换。
6. 导出：固定帧率并核对时间码，避免可变帧率导致整体偏移。
7. 留档：保留纯文本歌词与时间码表，换模板时不用重做。

## 图示：按任务找工具

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例
一首三分半中文歌，先用 LRC 导入得到逐句时间码三十六行；逐句听后发现副歌反复处有四行贴到前一遍，手工改正入点；一段拖六拍的长音把逐字高亮改成按字延迟。导出 1080×1920 竖版，字幕底部留白 180 像素避开平台按钮，副歌放大 1.1 倍，其余段落保持统一样式。

## 失败案例与排查
- 中文分行按字数切断词义：改按语义分行。
- 拖腔句高亮提前跑完：按字设置延迟点。
- 副歌时间码贴到错误一遍：逐句回放并手动改正。
- 导出后字幕整体偏移几帧：固定帧率导出，重新核对时间码。
- 改词后忘记重跑对齐：把时间码表列为交付检查项。
- 以为拿到音频翻唱许可就能发视频：词曲与录音是两层权利，视频同步许可需单独核对，Content ID 声明或分成安排不能代替授权；模板、字体与背景素材也要分别确认。

## 练习与验收标准
选一首你有词曲与录音书面许可的歌，做一版竖屏歌词视频，交付歌词文本、逐句时间码表、样式清单与授权记录。验收标准是：时间码逐句可复算；中文按语义分行；副歌反复处无错贴；字幕避开平台按钮；字体与素材有许可记录；改词后已重跑对齐。相关方法见 [同步与 cue 剪辑](../sync-and-cue-editing/) 与 [署名与披露](../attribution-and-disclosure/)。
:::

::: en
A lyric video is won on the timeline, not the effects. This page limits its evidence to subtitle standards, line-by-line checking steps and an original diagram: playing a piece of music alone shows no caption track and no rights status, so it cannot prove word-level alignment or video permission.

## Problem and fit
There are three common levels of alignment: manual cueing per line, importing LRC or SRT, and word-level forced alignment. Manual is steady but slow; subtitle files are quick yet need fixes at intros, interludes and repeated sections; word-level alignment highlights each syllable but stumbles on Chinese segmentation, melisma and stacked vocals. Set the precision target before choosing a tool.

| Method | Precision | Effort | Fits |
|---|---|---|---|
| Manual cueing | Line, optionally word | High, listen line by line | Single songs, many revisions |
| LRC / SRT import | Line | Low, clean the timecodes | Existing lyrics, batch delivery |
| Word-level alignment | Word | Medium, proof every line | Karaoke-style highlighting |
| Beat-grid snapping | Beat | Medium, set tempo first | Rap, dense lyrics |

## Prerequisites and learning goals
You need a finished audio track, line-by-line lyric text and an editor that can export SRT or WebVTT. By the end you should be able to write a line-by-line timecode sheet; set frame and safe area by platform; separate composition synchronisation permission from recording permission; and re-run alignment after a lyric change. Timecode format follows the WebVTT standard, while upload rules follow the platform's current documentation.

## Executable steps
1. Set the frame: decide horizontal, vertical or square before choosing a template.
2. Clean the text: store lyrics as plain text with line numbers, breaking by meaning rather than character count.
3. Cue: align the chorus first, then verses, then intro and outro; record in and out points per line.
4. Proof: split held syllables into per-character points, mark stacked vocals, and replay every line.
5. Style: clear fonts, animations and built-in footage for commercial use; the chorus may change colour but avoid constant motion.
6. Export: fix the frame rate and verify timecodes so variable frame rate cannot shift every caption.
7. Archive: keep plain-text lyrics and the timecode sheet so a template swap does not restart the work.

## Diagram: locate the task before comparing tools

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case
For a three-and-a-half-minute Chinese song, an LRC import yields thirty-six line timecodes. Listening line by line reveals four chorus lines pasted onto the wrong pass, so their in points are corrected. A note held for six beats is changed from word-level to delayed per-character highlighting. A 1080×1920 vertical export leaves 180 pixels at the bottom to clear platform buttons, and the chorus is scaled 1.1 times while other sections stay uniform.

## Failure cases and troubleshooting
- Lines broken by character count cut the meaning: break by semantics instead.
- Highlighting finishes early on a held syllable: set per-character delay points.
- Chorus timecodes pasted onto the wrong pass: replay and correct by hand.
- Captions shift a few frames after export: export at a fixed frame rate and recheck timecodes.
- Lyrics changed without re-running alignment: make the timecode sheet a delivery check item.
- Assuming an audio cover licence permits a video: composition and recording are separate rights, and video synchronisation needs its own check. A Content ID claim or revenue share is not permission; templates, fonts and backgrounds need separate clearance.

## Exercise and acceptance criteria
Choose a song for which you hold written composition and recording permission and make a vertical lyric video. Submit the lyric text, line-by-line timecode sheet, style list and rights record. Pass when timecodes are reproducible per line, Chinese lines break by meaning, repeated choruses have no wrong pastes, captions clear platform buttons, fonts and footage have licence records, and alignment was re-run after any lyric change. See [sync and cue editing](../sync-and-cue-editing/) and [attribution and disclosure](../attribution-and-disclosure/).
:::
