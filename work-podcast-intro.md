---
id: "work-podcast-intro"
site: "ai"
cat: "K"
title: "播客片头"
title_en: "A Podcast Intro"
summary: "片头是每周复用的模板，人声清楚比音乐好听更重要"
summary_en: "An intro is a weekly template; clear speech matters more than a pretty bed."
level: "core"
tags: ["播客", "片头", "人声", "响度"]
tags_en: ["podcast", "intro", "voice", "loudness"]
alias: ["播客片头", "节目片头", "podcast intro"]
order: 2
links: ["[[glossary:loudness-normalization]]", "[[glossary:mixdown]]", "[[glossary:reference-track]]"]
instances: []
sources:
  - https://support.spotify.com/us/creators/article/podcast-specification-doc/
  - https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/
updated: "2026-11-28"
example_mode: "references"
example_basis: "播客片头要结合口播可懂度、片尾衔接与分发平台文件规格验收；单独播放配乐无法证明人声清楚、整集响度一致或上传编码符合要求，证据只取平台规格、操作步骤与自绘图。"
---

::: zh
## 需求长什么样

一期播客的固定片头通常在二十到四十秒，包含节目名、主播名、一句口号和一段可辨识的音乐标签。片头之后要接得上正片，结尾还要有更短的收尾。节目每周更新、片头每次一样，模板比单条文件更重要。客户还会要求赞助口播版和视频版。验收对象是片头与整集拼接后的文件，单独播放一段配乐不能证明人声可懂或平台规格达标。

## 读者前提与学习目标

前提：你能录制并导出一条干净的主播人声，有一套可重复使用的工程模板，并能读取 LUFS 与真峰值。学完你应能做到四件事：写出十五到二十五秒的口播稿并计时；把循环床压到人声下 6 到 9 dB；做一段可单独抽出的音乐标签；按平台规格导出 wav 与 mp3 并核对响度。本页不把合成音当作证据，只用可核查的规格与步骤。

## 工具与权利边界

铺底用 Suno 或 Udio 生成无人声循环床，需要唱节目名时用 ACE Studio；人声在 Ableton Live、Logic Pro 或 REAPER 里录和修；iZotope RX 处理喷麦、齿音与底噪，Ozone 统一响度。Demucs 只用于旧素材或参考曲，分不出干净的播客人声。工具的功能、版本、价格与条款会变，编辑按 2026-11-28 核对官方说明，推断处标明，不作永久承诺。授权要覆盖节目、赞助口播与视频；平台允许生成不等于取得著作权，也不等于不侵权，清单不是法律保证。

## 可执行步骤

1. 写十五到二十五秒的口播稿，念一遍计时，删掉多余的字。
2. 录主播人声，修齿音与呼吸，不改变语速与重音。
3. 生成两三个无人声循环床，速度与情绪贴近节目基调。
4. 把床垫在人声下，做 6 到 9 dB 的侧链或手写自动化。
5. 单独做三到五秒的音乐标签，片尾用同素材的短版。
6. 所有素材放一个工程、统一命名，方便下周直接替换。
7. 统一响度后导出 wav 与 mp3，按平台规格逐项核对。

## 图示：歌词与声音权利分开核对

```image
{"src":"assets/images/lyric-writing-for-ai.svg","alt":"歌词从主题、叙事、押韵和段落结构出发，再经过音节、重音、换气和实际演唱检查。","alt_en":"Lyrics move from theme, narrative, rhyme and form through syllable, stress, breath and sung-performance checks.","caption":"自绘示意图：歌词写作、声音权利与模型能力分开核对。","caption_en":"Original diagram: lyric writing, voice rights and model capability are separate checks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

这张自绘图提醒：节目名唱句要经过音节、重音、换气与实际演唱检查，声音权利与模型能力分开核对；它不是跨模型通用语法或当前功能清单。

## 具体案例：一期二十秒片头的模板

以一期二十秒片头为例。口播稿 23 字，录音实长 18.5 秒；床生成 3 条，选 1 条做 6 dB 侧链；标签 3.5 秒，片尾短版 2 秒。拼接后测得整段 -16.1 LUFS、真峰值 -1.1 dBTP。

| 检查项 | 记录值 | 判定 |
|---|---|---|
| 片头长度 | 20.0 秒（约定 20 秒） | 通过 |
| 床与人声差 | 7 dB | 通过（6 到 9 dB） |
| 标签长度 | 3.5 秒，可单独抽出 | 通过 |
| 整段响度 / 真峰值 | -16.1 LUFS / -1.1 dBTP | 通过 |
| 单声道检查 | 不塌、无相位抵消 | 通过 |
| 授权范围 | 节目 + 赞助口播 + 视频 | 通过（附核验日） |

数值为教学示例，来自编辑实测流程，不是任何平台的报价或保证。

## 失败案例与排查

- 床太满、人声被压：把侧链加深到 9 dB，并在人声段切 1 到 4 kHz 的窄带。
- 片头超过四十秒、听众跳过：删口号，只留节目名与标签，压到 20 秒左右。
- 主播名读错、只能重录：录音前把易错专有名词标音，并保留一条备份条。
- 每期响度不同、连播忽大忽小：固定模板的母带增益与导出设置，不逐期手调。
- 标签与正片音乐不是一套：从同一工程提取短版，不另起素材。
- 授权只覆盖非商业、接赞助后重做：先写清节目、赞助与视频范围并标核验日；平台许可不等于著作权。

## 练习与验收标准

做一个二十到四十秒的可复用片头，交付片头文件、整集拼接文件、音乐标签、工程模板与授权清单。验收标准是：长度误差不超过半秒；整段 -16 LUFS、真峰值不高于 -1 dBTP；人声全程清楚、床低 6 到 9 dB；标签三到五秒且可单独抽出；单声道不塌；片头与整集都能独立播放；授权写明节目、赞助与视频范围并标核验日；工程留给下一期。做到这些，你交付的是每周能直接复用的模板，而不是一条孤立的音乐。
:::

::: en
## What the brief looks like

A fixed podcast intro runs twenty to forty seconds and carries the show name, the host name, one line of copy and a recognisable musical tag. It has to lead into the episode and end with a shorter outro. The show updates weekly and the intro stays the same, so a template matters more than a single file. Clients also ask for a sponsored-read version and a video version. The object being accepted is the intro joined to the full episode; playing a bed on its own cannot prove speech is intelligible or platform specs are met.

## Prerequisites and learning goals

You can record and export a clean host voice, have a reusable session template, and can read LUFS and true peak. By the end you should be able to write and time fifteen to twenty-five seconds of copy; duck the bed 6 to 9 dB below the voice; make a tag that lifts out on its own; and export wav and mp3 to platform spec with loudness checked. This page does not treat a synthetic sample as evidence, only verifiable specs and steps.

## Tools and rights boundary

Build the bed with Suno or Udio as an instrumental loop, and use ACE Studio when the show name is sung. Record and edit voice in Ableton Live, Logic Pro or REAPER; iZotope RX handles plosives, sibilance and room noise, Ozone sets loudness. Demucs is for old material or references, not for rescuing a host recording. Features, versions, prices and terms change: the editor checked official notes on 2026-11-28, inferences are marked, and no permanent claim is made. The licence must cover the show, sponsored reads and video; a platform allowing generation is neither copyright ownership nor a guarantee of non-infringement, and this checklist is not legal advice.

## Executable steps

1. Write fifteen to twenty-five seconds of copy, read it against a clock, and cut extra words.
2. Record the host, repair sibilance and breaths, and leave pacing and stress alone.
3. Generate two or three instrumental loop beds whose tempo and mood fit the show.
4. Sit the bed under the voice with 6 to 9 dB of ducking, by sidechain or drawn automation.
5. Make a separate three-to-five-second tag and a shorter outro from the same material.
6. Keep every asset in one session with one naming scheme, so next week is a swap, not a rebuild.
7. Set loudness once, export wav and mp3, and check each item against platform spec.

## Diagram: lyrics and voice rights are separate checks

```image
{"src":"assets/images/lyric-writing-for-ai.svg","alt":"歌词从主题、叙事、押韵和段落结构出发，再经过音节、重音、换气和实际演唱检查。","alt_en":"Lyrics move from theme, narrative, rhyme and form through syllable, stress, breath and sung-performance checks.","caption":"自绘示意图：歌词写作、声音权利与模型能力分开核对。","caption_en":"Original diagram: lyric writing, voice rights and model capability are separate checks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

This original diagram reminds us that a sung show name must pass syllable, stress, breath and sung-performance checks, with voice rights and model capability checked separately; it is not universal model syntax or a current feature list.

## Worked case: a twenty-second intro template

Take a twenty-second intro. The copy is 23 characters and the take runs 18.5 seconds; three beds are generated, one chosen with 6 dB of sidechain; the tag is 3.5 seconds and the outro short version 2 seconds. After joining, the segment reads -16.1 LUFS and -1.1 dBTP.

| Check | Recorded value | Verdict |
|---|---|---|
| Intro length | 20.0 s (20 s agreed) | Pass |
| Bed below voice | 7 dB | Pass (6 to 9 dB) |
| Tag length | 3.5 s, liftable | Pass |
| Loudness / true peak | -16.1 LUFS / -1.1 dBTP | Pass |
| Mono check | No collapse, no phase loss | Pass |
| Licence scope | Show + sponsor + video | Pass (with date) |

Figures are a teaching example from an editor-tested workflow, not a platform quotation or guarantee.

## Failure cases and troubleshooting

- The bed is too busy and presses on the voice: deepen the sidechain to 9 dB and cut a narrow 1 to 4 kHz band under speech.
- The intro passes forty seconds and listeners skip it: drop the slogan, keep name and tag, and compress to about twenty seconds.
- The host name is mispronounced and the take is unusable: mark proper nouns phonetically before recording and keep a backup take.
- Loudness drifts between episodes: fix the template's master gain and export settings instead of adjusting by hand each week.
- The tag and episode music come from different worlds: lift the short version from the same session, not a new source.
- The licence covers non-commercial use only and a sponsor forces a rebuild: state show, sponsor and video scope with a verification date; platform terms are not copyright.

## Exercise and acceptance criteria

Build a reusable twenty-to-forty-second intro and deliver the intro file, the joined episode file, the tag, the session template and a licence list. Pass when the length is within half a second; the segment sits at -16 LUFS with true peak no higher than -1 dBTP; speech stays clear with the bed 6 to 9 dB below; the tag runs three to five seconds and lifts out on its own; mono does not collapse; intro and episode each play independently; the licence states show, sponsor and video scope with a verification date; and the session is handed over. Then you have a template you can reuse every week, not an isolated piece of music.
:::
