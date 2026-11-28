---
id: "trailer-music-ai"
site: "ai"
cat: "F"
title: "预告片音乐"
title_en: "Trailer Music with AI"
summary: "预告片靠留白和落点，生成素材要按 hit point 重剪"
summary_en: "Trailers run on silence and hit points; generated cues must be re-cut to them"
level: "core"
tags: ["预告片", "结构", "重音落点", "剪辑"]
tags_en: ["trailers", "structure", "hit points", "editing"]
alias: ["预告片配乐", "电影预告", "trailer music"]
order: 4
links: ["[[glossary:sync-license]]", "[[glossary:cue]]"]
instances: []
sources:
  - https://helpx.adobe.com/premiere/desktop/add-audio-effects/apply-audio-effects/remix-in-premiere.html
  - https://tech.ebu.ch/docs/r/r128s1.pdf
updated: "2026-11-28"
example_mode: "references"
example_basis: "预告片音乐须按锁定画面的 hit point 表、版本时长与投放响度规格验收，三段结构并非普遍规则；脱离画面的音乐播放无法证明落点或短版交付合格。"
---

::: zh
预告片的冲击来自对比和落点，不来自一直很响。生成模型按音乐逻辑安排强弱，按段落给结尾做渐弱，结果常常气势对了、落点全错。本页以锁定画面、hit point 表和交付规格为判断依据，不使用任何曲目试听：没有画面的音频播放无法证明某个重音命中了剪辑点。

## 问题：为什么生成素材对不上画面

常见做法是输入"史诗预告片音乐"，得到一段从头高潮到尾的音频。它没有留白，也没有能和画面对上的点。预告片通常三十秒到两分半，常见三段结构只是经验而非规则，真正硬的是十几个 hit point：对白、logo、片名各有落点，重音要落在切点上，常提前一到两帧。生成模型不理解剪辑点，它按乐句安排强弱，所以即使能量曲线像预告片，落点仍然错位。

## 读者前提与学习目标

前提：你有锁定版的画面或至少一份带时间码的 hit point 表，并能导出分轨或按频段拆分素材。学完后你应能做到四件事：把 hit point 写成时间码清单；按段落重排生成素材而不是整段使用；为每次落点做画面复核；产出符合投放响度的短版。

## 机制与判断标准

预告片的力量来自安静段与爆发段的落差，安静段越长，爆发越响。hit point 不是任意重音，它必须和切点对齐。riser 的长度由镜头决定，不由小节决定。drop 前半秒留空往往比再叠一层镲更有效。片名出现时要一个干净的终止，不带长混响尾。

| 判断对象 | 依据 | 合格条件 |
|---|---|---|
| 落点 | 锁定画面的 hit point 表 | 重音落在切点前一到两帧 |
| 留白 | 段落能量曲线 | 爆发前有低能量段 |
| 结尾 | 片名镜头 | 干净终止或切黑，不渐弱 |
| 响度 | 客户与平台规格 | 按验收稿实测达标 |
| 短版 | 15/30 秒等剪版 | 切点可复述、动机完整 |

## 可执行步骤

1. 拿到锁定画面与 hit point 表，把每个点的角色和时间码写进工程，标注提前量。
2. 用 AI 生成素材，按低频、打击、铜管、氛围四类拆分，不整段使用。
3. 按段落重排这些元素：设定段铺氛围，压力段加打击，爆发段放铜管与低频。
4. riser 单独生成或合成，长度按镜头调整，落在切点前。
5. 在 drop 前留半秒空白，用 silence 制造落差，而不是继续加层。
6. 片名处做一个干净终止，检查混响尾是否收住。
7. 每个版本都对着画面看一遍，很多错位只有看画面才发现。
8. 按客户和平台规格测响度并导出短版，记录切点；验收方法见[交付前检查](../delivery-qc/)。

## 图示：30 秒广告配乐时间线

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一支三十秒预告的落点表

一支三十秒预告有六个 hit point。生成素材原本在 7.2 秒处有一次强击，但画面切点在 8.0 秒。团队按切点重排，并用半秒留白替换一个镲层。

| 时间码 | 画面事件 | 音乐处理 | 结果 |
|---|---|---|---|
| 0:00 | 黑场起 | 低频脉冲 | 与画面同起 |
| 0:02 | 首个镜头 | 动机进入 | 识别度建立 |
| 0:08 | 切点一 | 强击提前两帧 | 命中 |
| 0:15 | 对白 | 中频避让六 dB | 可懂度通过 |
| 0:24 | drop | 前半秒留空 | 落差成立 |
| 0:30 | 片名 | 干净终止 | 无长尾 |

结论是生成素材只作为元素库，最终结构由画面决定；音效承担一半冲击，音乐负责骨架与情绪线。同步剪辑细节见[同步与 cue 剪辑](../sync-and-cue-editing/)。

## 失败案例与排查

- 整段高潮没有留白：拆成四类素材重排，在爆发前删层而不是加层。
- 落点总是晚半拍：把重音提前一到两帧写入时间码，按帧复核。
- 结尾拖着混响：换干净终止，片名镜头处切黑。
- 对白听不清：在对应时间码把中频让出六 dB，不要整段降音量。
- 短版只是把成品截断：从动机重新剪，保证 15 秒版仍有完整句法。
- 只看波形不看画面：逐版对着锁定画面播放，波形看不出错位。

## 练习与验收标准

选一段三十秒带切点的画面，自制一张 hit point 表，用生成素材做一版配乐并交付 30 秒与 15 秒两个版本。交付落点表、能量曲线截图、响度记录与两版文件。验收标准是：每个重音在切点前一到两帧；爆发前有留白；片名处干净终止；对白段中频有避让记录；短版切点可复述且动机完整；响度按客户规格实测达标。做到这些，你交付的是对得上画面的配乐，而不是一段听起来很燃的音频。
:::

::: en
A trailer's impact comes from contrast and landings, not from being loud throughout. Generation models place loud and soft by musical logic and end sections on a fade, so the shape can feel right while every landing is wrong. This page judges against locked picture, a hit point list and delivery specifications, and uses no track audition: audio without picture cannot prove that an accent hit an edit point.

## The problem: why generated material misses picture

Ask for epic trailer music and you often get a cue at full climax from start to finish. It has no silence and no points that line up with picture. Trailers run roughly thirty seconds to two and a half minutes, and the common three-act shape is a habit rather than a rule. What is hard is the dozen hit points: dialogue, logo and title each have a landing, and an accent must fall on a cut, usually one or two frames early. A model does not understand edit points; it places accents by phrase, so the energy curve can look like a trailer while the landings are all displaced.

## Prerequisites and learning goals

You need a locked picture or at least a hit point list with timecode, and the ability to export stems or split by frequency band. By the end you should be able to write hit points as a timecode list; re-cut generated material by section instead of using a cue whole; review every landing against picture; and deliver cutdowns at the placement loudness.

## Mechanism and acceptance criteria

A trailer's force comes from the gap between quiet and explosive sections; the longer the quiet, the louder the drop feels. A hit point is not an arbitrary accent; it must align with a cut. A riser's length is set by the shot, not the bar. Half a second of silence before the drop often does more than another cymbal layer. The title needs a clean cadence without a long reverb tail.

| Object | Basis | Pass condition |
|---|---|---|
| Landings | Hit point list on locked picture | Accent one or two frames before cut |
| Silence | Section energy curve | A low-energy passage precedes the drop |
| Ending | Title shot | Clean cadence or cut to black, no fade |
| Loudness | Client and platform spec | Measured against the approved spec |
| Cutdowns | 15/30-second versions | Edit points explainable, motif intact |

## Executable steps

1. Obtain the locked picture and hit point list, write every point's role and timecode into the session, and mark the lead-in.
2. Generate material and split it into low end, percussion, brass and atmosphere; do not use a cue whole.
3. Re-cut these elements by section: atmosphere for the premise, percussion for rising pressure, brass and low end for the drop.
4. Generate or synthesise risers separately and size them to the shot, landing before the cut.
5. Leave half a second of silence before the drop to create contrast rather than adding another layer.
6. Give the title a clean cadence and check that the reverb tail is cut.
7. Watch every version against picture; many mismatches only appear on screen.
8. Measure loudness to the client and platform spec, export cutdowns and record edit points; see the [delivery checklist](../delivery-qc/).

## Diagram: the thirty-second cue timeline

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a hit-point sheet for a thirty-second trailer

A thirty-second trailer has six hit points. The generated cue had an accent at 7.2 seconds while the cut was at 8.0. The team re-cut to the cut and replaced a cymbal layer with half a second of silence.

| Timecode | Picture event | Music treatment | Result |
|---|---|---|---|
| 0:00 | Black to picture | Low-end pulse | Starts with picture |
| 0:02 | First shot | Motif enters | Identity established |
| 0:08 | Cut one | Accent two frames early | Hit |
| 0:15 | Dialogue | Midrange ducked 6 dB | Intelligibility passes |
| 0:24 | Drop | Half-second silence before | Contrast works |
| 0:30 | Title | Clean cadence | No long tail |

Generated material serves as an element library, while the final structure is decided by picture. Sound design carries half the impact; music supplies structure and the emotional line. See [sync and cue editing](../sync-and-cue-editing/).

## Failure cases and troubleshooting

- Continuous climax with no silence: split into four elements and delete layers before the drop instead of adding.
- Landings always late by half a beat: write the accent one or two frames early in timecode and review frame by frame.
- A reverb tail drags past the title: use a clean cadence and cut to black on the title shot.
- Dialogue unintelligible: duck the midrange by 6 dB at that timecode instead of lowering the whole track.
- A cutdown is just a trimmed final: recut from the motif so the 15-second version keeps complete phrasing.
- Waveform reviewed but picture ignored: play every version against locked picture; a waveform cannot show displacement.

## Exercise and acceptance criteria

Choose thirty seconds of picture with cuts, make your own hit point sheet, score one version from generated material and deliver 30-second and 15-second versions. Submit the hit point sheet, energy-curve screenshots, loudness record and both files. Pass when every accent lands one or two frames before its cut; silence precedes the drop; the title has a clean cadence; the dialogue section has a documented midrange duck; cutdown edit points are explainable with an intact motif; and loudness meets the client spec in measurement. Then you deliver music that fits picture, not just an exciting audio file.
:::
