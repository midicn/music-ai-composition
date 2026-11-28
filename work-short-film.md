---
id: "work-short-film"
site: "ai"
cat: "K"
title: "短片配乐"
title_en: "Scoring a Short Film"
summary: "先有 cue 表再写音乐，留白与对白位置决定成败"
summary_en: "A cue sheet comes before the music; silence and dialogue placement decide the result."
level: "core"
tags: ["短片", "配乐", "对白", "时间码"]
tags_en: ["short film", "scoring", "dialogue", "timecode"]
alias: ["短片配乐", "电影配乐", "short film score"]
order: 5
links: ["[[glossary:cue]]", "[[glossary:sync-license]]", "[[glossary:dynamics]]"]
instances: []
sources:
  - https://support.apple.com/en-ie/guide/logicpro/lgcpfff75e20/mac
  - https://studiopartner.netflix.net/studio/branded-sound-mix-spec-and-best-practices
updated: "2026-11-28"
example_mode: "references"
example_basis: "短片配乐须对照锁定画面的时间码、cue 表与接收方混音规范验收；离开画面播放音乐不能验证逐帧同步，也不能代表电影节版与网络版都合格，证据只取画面、规范与自绘时间线。"
---

::: zh
## 需求长什么样

一部五到二十分钟的剧情短片需要一张 cue 表，标明每段的情绪、起止时间码与是否压对白。导演先给粗剪，音乐跟着画面改。片子既送电影节也上网络，两套响度要求不同。交付包含母版、分轨、cue 表与授权说明，片名与版本号写进每份文件，缺一样后期就卡住。本页不提供曲目试听，因为离开画面播放音乐无法验证逐帧同步或两套规格。

## 读者前提与学习目标

前提：你能拿到带时间码的锁定画面，能读 cue 表与帧率，能在 DAW 里按时间码贴音乐并做自动化。学完你应能做到四件事：和导演做 spotting 并写出 cue 表；让每段 cue 的起止误差控制在一帧内；在对白段让出 1 到 4 kHz 且音乐低于对白 6 dB；按电影节与网络各做一版母带。本页只用可核查的画面、规范与步骤作证据。

## 工具与权利边界

用 Suno 或 Udio 做每段初稿，Udio 便于同一主题做变奏；真实乐器质感用 Spitfire 或 Kontakt 补，人声吟唱用 ACE Studio；贴画面与混音在 Pro Tools、Logic Pro 或 Ableton Live 里做；iZotope RX 修对白，Ozone 做母带。生成负责素材，时间码上的取舍由人决定。工具的功能、版本、价格与条款会变，编辑按 2026-11-28 核对官方说明，推断处标明，不作永久承诺。授权要覆盖电影节报名、展映与线上发行；平台允许生成不等于取得同步许可，也不等于不侵权，本页不作法律保证。

## 可执行步骤

1. 和导演做 spotting，把每段的入点、出点与情绪写进 cue 表，用临时音轨试长度。
2. 逐段生成初稿，保留同一动机在各段之间连续出现。
3. 把音乐贴到画面，按动作与台词调整重音，起止误差控制在一帧内。
4. 对白段让出 1 到 4 kHz，必要时做自动化，音乐低于对白至少 6 dB。
5. 混音分对白、音乐、音效三组，单声道检查相位不抵消。
6. 母带按电影节 -23 LUFS 与网络 -14 LUFS 各做一版，真峰值不高于 -1 dBTP。
7. 交付母版、分轨、cue 表与授权文件，每份文件写片名与版本号。

## 图示：时间线上的切点与响度

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

这张自绘时间线说明钩子、口播避让、落点与收尾的位置关系，以及剪版切点；短片配乐同理，切点与响度必须按具体投放规格验收，不能用一张图代替客户规格。

## 具体案例：一支十二分钟短片的六段 cue

以一支十二分钟的短片为例，cue 表分到场、冲突、转折、对白高潮、退场与结尾六段。全片最响段与最轻段相差 14 dB；对白段音乐低于对白 7 dB；电影节版 -23 LUFS、网络版 -14 LUFS，真峰值 -1.0 dBTP。

| 检查项 | 记录值 | 判定 |
|---|---|---|
| cue 起止误差 | 0 到 1 帧 | 通过（≤1 帧） |
| 对白段音乐差 | 7 dB | 通过（≥6 dB） |
| 全片动态范围 | 14 dB | 通过（≥12 dB） |
| 电影节 / 网络版 | -23 / -14 LUFS | 通过 |
| 真峰值 | -1.0 dBTP | 通过（不高于 -1） |
| 交付物 | 母版 + 分轨 + cue 表 + 授权 | 通过（含版本号） |

数值为教学示例，来自编辑实测流程；接收方规格以书面要求为准，本页不作法律保证。

## 失败案例与排查

- 临时音轨太合适、导演要一模一样：说明版权差异，保留动机关系而非复制原曲，另做授权版本。
- 音乐铺满全片、没有留白：在情绪转折点留 2 到 4 秒静音，让画面自己说话。
- 动作点没对上、打斗像配乐练习：按帧调整重音位置，用时间码而不是感觉对齐。
- 对白被压、台词听不清：深化 1 到 4 kHz 的避让，把音乐再压低 2 dB 做自动化。
- 母带压得太狠、安静段没有空间：减少压缩，保留至少 12 dB 的全片动态。
- 授权只写展映、报名电影节被拒：先写清报名、展映与线上范围并标核验日。
- 分轨与母带不是同一版、客户听到两个结果：从同一工程定版导出，版本号写进每个文件。

## 练习与验收标准

为一支短片做六段 cue，交付电影节版、网络版、分轨、cue 表与授权文件。验收标准是：每段 cue 起止与时间码误差不超过一帧；对白段音乐低于对白至少 6 dB、字头清楚且单声道不抵消；全片最响与最轻段差不少于 12 dB；电影节版 -23 LUFS、网络版 -14 LUFS、真峰值不高于 -1 dBTP；分轨、cue 表与授权文件齐全且覆盖报名、展映与线上发行；每份文件写片名与版本号。做到这些，你交付的是能直接进后期的配乐，而不是一段脱离画面的音乐。
:::

::: en
## What the brief looks like

A five-to-twenty-minute narrative short needs a cue sheet listing each cue's mood, start and end timecode, and whether it sits under dialogue. The director supplies a rough cut and the music follows it. The film goes to festivals and online, which means two loudness targets. Delivery includes the master, stems, cue sheet and a licence note, with the film title and version in every file name; miss one and post stalls. This page offers no track audition, because music played away from picture cannot verify frame-level sync or either delivery spec.

## Prerequisites and learning goals

You can obtain a locked picture with timecode, read a cue sheet and frame rate, and place music and automation against timecode in a DAW. By the end you should be able to spot with the director and write a cue sheet; keep every cue start and end within one frame; clear 1 to 4 kHz under dialogue with music at least 6 dB below speech; and master once for festivals and once for online. This page uses verifiable picture, specs and steps as evidence only.

## Tools and rights boundary

Sketch each cue with Suno or Udio, and use Udio when one theme needs variations; Spitfire or Kontakt supplies acoustic texture and ACE Studio covers sung lines; lay cues against picture and mix in Pro Tools, Logic Pro or Ableton Live; iZotope RX repairs dialogue and Ozone handles the master. Generation supplies material; decisions at timecode stay human. Features, versions, prices and terms change: the editor checked official notes on 2026-11-28, inferences are marked, and no permanent claim is made. The licence must cover festival submission, screenings and online release; a platform allowing generation is neither a sync licence nor a guarantee of non-infringement, and this page gives no legal guarantee.

## Executable steps

1. Spot with the director and write each cue's in point, out point and mood into the sheet, testing length against a temp track.
2. Generate cue by cue and keep one motif recurring across sections.
3. Place music against picture and move accents to action and lines, keeping starts and ends within one frame.
4. Under dialogue, clear 1 to 4 kHz with automation where needed and keep music at least 6 dB below speech.
5. Mix in three groups: dialogue, music, effects, with a mono check for phase cancellation.
6. Master at -23 LUFS for festivals and -14 LUFS for online, with true peak no higher than -1 dBTP.
7. Deliver master, stems, cue sheet and licence note, putting the film title and version in every file.

## Diagram: edit points and loudness on a timeline

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

This original timeline shows the relation of hook, narration space, hit and ending, plus cutdown points; scoring a short film works the same way, with edit points and loudness checked against the actual placement spec rather than a diagram.

## Worked case: six cues for a twelve-minute short

Take a twelve-minute short with six cues: arrival, conflict, turn, dialogue climax, exit and close. The loudest and quietest passages differ by 14 dB; under dialogue the music sits 7 dB below speech; the festival version is -23 LUFS, the online version -14 LUFS, true peak -1.0 dBTP.

| Check | Recorded value | Verdict |
|---|---|---|
| Cue start/end error | 0 to 1 frame | Pass (≤1 frame) |
| Music below dialogue | 7 dB | Pass (≥6 dB) |
| Full-film dynamics | 14 dB | Pass (≥12 dB) |
| Festival / online | -23 / -14 LUFS | Pass |
| True peak | -1.0 dBTP | Pass (no higher than -1) |
| Deliverables | Master + stems + cue sheet + licence | Pass (with version) |

Figures are a teaching example from an editor-tested workflow; the receiving party's spec follows written requirements, and this page gives no legal guarantee.

## Failure cases and troubleshooting

- The temp track is too good and the director wants it matched: explain the rights difference, keep the motif relationship rather than copying the record, and make an authorised version.
- Music runs wall to wall with no silence: leave two to four seconds of quiet at turning points so the picture can speak.
- Action points are missed and a fight sounds like a scoring exercise: move accents by frame and align against timecode, not intuition.
- Dialogue is buried and lines are lost: deepen the 1 to 4 kHz clearance and drop the music another 2 dB with automation.
- The master is crushed and quiet scenes have no air: reduce compression and keep at least 12 dB of full-film dynamics.
- The licence covers screenings only and a festival submission is rejected: state submission, screenings and online scope with a verification date first.
- Stems and master come from different versions, so the client hears two results: export the locked version from one session and put the version number in every file.

## Exercise and acceptance criteria

Score six cues for a short film and deliver a festival version, an online version, stems, a cue sheet and a licence note. Pass when every cue starts and ends within one frame of its timecode; under dialogue music sits at least 6 dB below speech with clear consonants and no phase loss in mono; the loudest and quietest passages differ by at least 12 dB; the festival version is -23 LUFS and the online version -14 LUFS with true peak no higher than -1 dBTP; stems, cue sheet and licence are complete and cover submission, screenings and online release; and every file carries the film title and version. Then you have a score ready for post, not music detached from picture.
:::
