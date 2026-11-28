---
id: "game-trailer-ai"
site: "ai"
cat: "F"
title: "游戏预告片音乐"
title_en: "Music for Game Trailers"
summary: "预告片按 hit point 写，三段式只是骨架，留白才是力气"
summary_en: "A trailer is built around hit points; the three-act shape is only the frame, and silence does the lifting."
level: "core"
tags: ["游戏预告片", "落点", "三段式", "版本裁切"]
tags_en: ["game trailer", "hit points", "three-act", "version cuts"]
alias: ["预告片配乐", "trailer cue", "游戏预告"]
order: 151
links: ["[[glossary:cue]]", "[[glossary:sync-license]]", "[[glossary:tempo]]"]
instances: []
sources:
  - https://www.ableton.com/en/manual/working-with-video/
  - https://www.wipo.int/web-publications/rights-clearance-a-guide-for-independent-filmmakers/en/3-rights-assessed-during-clearance.html
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论游戏预告片的画面落点与音乐交付，需要对真实画面版本、时间线和使用权检查；普通 MIDI 试听没有影片同步或正式授权证据。"
---

::: zh
游戏预告片的音乐不是先写一首史诗，再往上贴画面。剪辑师先给出几个必须响的点：logo 出现、角色转身、发售日弹出。音乐围着这几个点组织，其他部分都为它们让路。生成工具能给气势，给不了落点，落点要自己在 DAW 里对。本页不提供曲目试听或合成音作证据，因为普通 MIDI 没有画面时间码、同步核对或使用权记录；判断只依据真实时间线、可核查的交付步骤与自绘时间轴。

## 问题：为什么先写曲子会失败

把一首完整的史诗音乐贴到预告片上，最常见的失败是落点错位：logo 出现时主题还没到，角色转身时音乐在渐弱。原因是音乐的内部结构和画面的事件结构互不相干，靠剪辑去迁就音乐，就会牺牲叙事。第二个失败是写满：整段都是铜管和鼓，观众到 hit 时已经麻木，hit 不再 hit。第三个失败是静音不敢留，怕空，结果所有段落一样密。可行的方法反过来：先从画面拿到 hit point 时间码，再用三段式骨架组织力度，最后用留白把爆发托起来。权利与使用范围同样要先核对，平台许可不等于著作权，也不等于不侵权；本页不提供法律保证。

## 读者前提与学习目标

前提：你能拿到带时间码的预告片画面版本，能在 DAW 里按视频对齐，并能导出多个时长版本。学完后你应能做到四件事：从画面标出必须对齐的 hit point；用三段式而非三首曲子组织九十秒；按时间码裁切九十、六十、三十、十五秒版本；把版权与使用范围的核验写进交付说明。

## 三段不是三首：骨架怎么搭

九十秒的预告和长片一样按三幕走：建立、累积、爆发。区别在于每一段都很短，建立只有十几秒，累积靠加层而不是靠旋律发展，爆发往往只有一个主题完整出现一次。三段之间不是硬切，是用一次抽空或一次静音换气。把三段写成三首独立的曲子，接起来一定散，因为调性、音色与动机没有连续性。生成素材常带前奏和渐弱，剪的时候要切干净，不要让尾巴拖进下一个镜头。

## 可执行步骤

1. 拿到画面版本后先标 hit point 时间码：logo、角色转身、发售日，写进项目记录。
2. 按三段骨架分配时间：建立、累积、转折、爆发、收尾，每段写清音乐职责。
3. 生成素材只取气势与音色，按时间码在 DAW 里对齐，落点靠手动修，不指望工具给出。
4. 段落之间用抽掉低频或一次静音换气，不用硬切；静音要留够让观众反应过来。
5. 爆发段只让主题完整出现一次，之前不提前用满编制。
6. 按九十、六十、三十、十五秒分别裁切，保住 logo hit 与主题出现，再压掉建立段。
7. 每个版本单独导出，速度与调性保持一致，hit point 时间码写进文件名或交付文档。
8. 核对画面素材、生成素材与参考的声音使用范围，记录核验日期，参见[署名与披露](../attribution-and-disclosure/)。

## 图示：从落点到版本裁切

```image
{"src":"assets/images/game-audio-loop.svg","alt":"游戏音频从循环、分层、状态切换进入中间件，再经过延迟、断网、长时运行与故障切换验收，最后交付运行时资产。","alt_en":"Game audio moves from loops and layers through state switching and middleware, then latency, offline, long-run and failover testing before runtime delivery.","caption":"自绘示意图：展示版好听不等于引擎里可用。","caption_en":"Original diagram: a polished demo is not proof of engine-ready audio.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：九十秒时间轴

以九十秒为例，时间点按版本微调，职责不变。

| 时间 | 段落 | 音乐要做的 | 常见错误 |
|---|---|---|---|
| 0:00–0:15 | 建立 | 一个动机、一点环境声 | 一上来就满编制 |
| 0:15–0:45 | 累积 | 加层、加节奏、留半拍空 | 每四小节加一层，变成楼梯 |
| 0:45–1:00 | 转折 | 抽掉低频，或全部静音 | 静音太短，观众没反应过来 |
| 1:00–1:15 | 爆发 | 主题完整出现，落点对齐 logo | hit 落在画面之后 |
| 1:15–1:30 | 收尾 | 短尾、留混响、准备循环 | 尾巴拖进下一支片子 |

裁切版本时先保住 1:00 的 logo hit 和主题出现，再压掉建立段。三十秒版通常只剩一个累积加一个爆发，十五秒版只留爆发和收尾。每个版本单独导出，速度与调性一致。

## 失败案例与排查

- hit 落在画面之后：音乐先写好再贴画面，改为先拿时间码再对点。
- 爆发到 logo 时已经麻木：前面用满了编制，把主题完整出现留到爆发段一次。
- riser 每次四小节上行：听两遍就能预测，改为一次两小节、一次六小节。
- 不敢留静音：所有段落一样密，转折处抽掉低频或全部静音，留够反应时间。
- 尾巴拖进下一镜头：生成素材自带渐弱，导出前切干净并核对每个版本的尾长。
- 竖版与横版直接等比缩小：镜头节奏不同，按版本重新对 hit point，不套用同一时间码。

## 练习与验收标准

取一段带时间码的预告片画面，完成一个九十秒 cue 和三个裁切版本。交付时间码表、工程、四个导出文件与权利核验记录。验收标准是：每个 hit point 都有时间码且音乐落点在其上；三段用加层与留白连接而非硬切；主题只在爆发段完整出现一次；四个版本都保住 logo hit 与主题出现；速度与调性一致；尾巴未拖进下一镜头；场景与素材的使用范围有核验日期。做到这些，预告片音乐才是按画面组织的交付，而不是贴上去的一首曲子。落点相邻的短版做法见[短视频音乐](../music-for-short-form/)。
:::

::: en
A game trailer is not scored by writing an epic and laying it against the edit. The editor marks the moments that must land: the logo, the turn of a character, the release date. The music is organised around those points and everything else gets out of their way. A generation tool can supply scale but not placement; placement is done in the DAW against timecode. This page offers no track audition or synthesised sound as evidence, because ordinary MIDI has no picture timecode, sync check or rights record; the evidence is limited to a real timeline, checkable delivery steps and an original timeline diagram.

## The problem: why writing the cue first fails

Writing a complete epic and pasting it onto a trailer most often lands wrong: the theme has not arrived when the logo appears, and the music is fading when the character turns. The cue's internal structure has nothing to do with the picture's event structure, so editing bends to the music and sacrifices the story. A second failure is fullness: brass and drums run throughout, the audience is numb by the hit, and the hit stops hitting. A third is fear of silence, leaving every section equally dense. The workable order is reversed: take hit-point timecodes from the picture, organise intensity with a three-act frame, then use space to lift the release. Rights and scope must also be checked first; platform terms are not copyright ownership and not a guarantee of non-infringement, and this page gives no legal advice.

## Prerequisites and learning goals

You need a picture version with timecode, the ability to align to video in a DAW, and the ability to export several durations. By the end you should be able to mark the hit points that must land; organise ninety seconds with a three-act frame rather than three songs; cut ninety, sixty, thirty and fifteen-second versions by timecode; and record the rights and scope check in the delivery notes.

## Three acts, not three songs

A ninety-second trailer follows the same three acts as a full trailer: establish, accumulate, release. The difference is compression. The setup lasts fifteen seconds or so, accumulation works by adding layers rather than developing melody, and the release usually states the theme in full exactly once. The acts are joined by a drop-out or a held silence, not by a hard cut. Write them as three separate pieces and the joins will show, because key, timbre and motif have no continuity. Generated material arrives with intros and fades, so cut them cleanly and keep tails out of the next shot.

## Executable steps

1. From the picture version, mark hit-point timecodes: logo, character turn, release date, and write them into the project record.
2. Allocate time to the three-act frame: establish, accumulate, turn, release, close, with one musical job per section.
3. Use generated material for scale and timbre only; align in the DAW to timecode and fix placement by hand rather than expecting the tool to do it.
4. Join sections with a low-end drop or a held silence, not a hard cut; leave enough silence for the audience to register it.
5. Let the theme state in full exactly once in the release, without using the full ensemble earlier.
6. Cut ninety, sixty, thirty and fifteen-second versions, protecting the logo hit and theme statement before removing the setup.
7. Export each version separately with the same tempo and key, and put hit-point timecodes in the file name or delivery notes.
8. Check the usage scope of picture, generated material and references, record the verification date, see [attribution and disclosure](../attribution-and-disclosure/).

## Diagram: from hit points to version cuts

```image
{"src":"assets/images/game-audio-loop.svg","alt":"游戏音频从循环、分层、状态切换进入中间件，再经过延迟、断网、长时运行与故障切换验收，最后交付运行时资产。","alt_en":"Game audio moves from loops and layers through state switching and middleware, then latency, offline, long-run and failover testing before runtime delivery.","caption":"自绘示意图：展示版好听不等于引擎里可用。","caption_en":"Original diagram: a polished demo is not proof of engine-ready audio.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a ninety-second timeline

Ninety seconds is the example; timings shift with the cut, the jobs do not.

| Time | Section | What the music does | Common mistake |
|---|---|---|---|
| 0:00–0:15 | Establish | One motif, a little ambience | Full orchestra on the first frame |
| 0:15–0:45 | Accumulate | Add layers and pulse, leave half a beat open | One new layer every four bars, like stairs |
| 0:45–1:00 | Turn | Pull the low end, or go silent | Silence too brief to register |
| 1:00–1:15 | Release | State the theme, land on the logo | Hit arrives after the picture |
| 1:15–1:30 | Close | Short tail, leave reverb, prepare the loop | Tail bleeds into the next spot |

When cutting versions, protect the logo hit at 1:00 and the theme statement first, then remove the setup. A thirty-second cut usually keeps one accumulation and one release; fifteen seconds keeps the release and the close. Export each version separately with the same tempo and key.

## Failure cases and troubleshooting

- Hit arrives after the picture: the cue was written before the picture; take timecodes first and then align.
- The audience is numb by the logo: the release was already full; save the full theme statement for the release once.
- A riser that always climbs four bars: predictable after one viewing; alternate two and six bars.
- No silence: every section is equally dense; pull the low end or go silent at the turn long enough to register.
- Tail bleeds into the next shot: generated material carries a fade; cut it cleanly and check each version's tail length.
- Vertical and horizontal cuts scaled down together: shot rhythm differs; re-align hit points per version rather than reusing timecodes.

## Exercise and acceptance criteria

Take a picture sequence with timecode and produce one ninety-second cue plus three cut versions. Submit a timecode table, a session, four exports and a rights check. Pass when every hit point has a timecode and the music lands on it; sections join by layering and space rather than hard cuts; the theme states in full once in the release; all four versions keep the logo hit and theme statement; tempo and key are consistent; no tail bleeds into the next shot; and the usage scope of scenes and material has a verification date. Then the music is a picture-organised delivery rather than a pasted song. For adjacent short-form cuts see [music for short form](../music-for-short-form/).
:::
