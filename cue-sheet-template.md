---
id: "cue-sheet-template"
site: "ai"
cat: "F"
title: "配乐时间表：把画面事件写成音乐任务"
title_en: "A Music Spotting Sheet"
summary: "按时间码记录对白、转场与音乐进入退出，区分音乐需求表和版权cue sheet。"
summary_en: "Log dialogue, transitions and music entries; distinguish a production spotting sheet from a rights cue sheet."
level: "core"
tags: ["制作流程", "工作表"]
tags_en: ["production", "worksheet"]
alias: ["配乐时间表：把画面事件写成音乐任务", "A Music Spotting Sheet"]
order: 206
instances: []
sources:
  - https://help.ableton.com/hc/en-us/articles/209773125-Using-Video
  - https://help.ableton.com/hc/en-us/articles/360010120320-SMPTE-Timecode-FAQ
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页说明实际制作流程与文件核验方法，工作表示例为虚拟教学项目；须以工具说明和自己的输出文件核对，普通 MIDI 或合成试听不能证明生成服务的效果。"
---

::: zh
本页的表是制作时使用的配乐时间表，用来把画面事件翻成音乐任务；它不是向版权组织申报作品的版权 cue sheet。两张表用途不同，混用会让制作沟通和权利申报同时出错。下面给出可复算的填写步骤和一张虚拟教学示例。

## 问题：把画面事件翻成音乐任务

看片时记下的往往是感受：这里要紧张、那里要温暖。这些词无法直接交给生成工具或编辑。配乐时间表要求把每个事件写成四列：时间段、画面或对白、音乐任务、检查与交付。写清音乐何时进入、变化、退出，以及它是必须对齐的强同步点还是允许浮动的过渡。

## 读者前提与学习目标

前提：你能打开带同一版画面的编辑工程，并知道该项目的帧率与时间码起点。学完后你应能做到四件事：正确解释时码的帧字段；把画面事件写成可执行的音乐任务；区分制作时间表和版权 cue sheet；在画面改版后标出受影响段落并保留旧版记录。

## 时间码与两种表

00:00:10:12 是时、分、秒、帧写法，最后一项必须结合帧率解释，不能当作百分之一秒。制作时间表服务于制作：记录音乐需求与检查点。版权 cue sheet 服务于申报：记录作品名、作者、权利人、使用时长与方式，两者不能互相替代。帧率与时间码起点须在开始前固定，否则表里所有数字都要重算。官方说明以所用工具的当前版本为准，本页核验日为 2026-11-28，不写永久承诺。

## 可执行步骤：从看片到交付

1. 固定画面版本、帧率与时间码起点，写入表头。
2. 通看一遍，只标事件：标题、口播、转场、片尾，不写形容词。
3. 为每个事件写音乐任务：进入、变化、退出，以及必须同步或允许浮动。
4. 压缩成短提示或分段任务，避免把整张表塞进一个提示词。
5. 生成后导入带同一版画面的 DAW，核对实际起止，不以提示中的时长作为合格证据。
6. 工具不支持精确段落时，先做适合剪接的较长素材，再按时间表编辑；固定击点预留人工编配。
7. 画面更新时另存版本，标出改动与受影响段落，交付说明写清配的是哪一版。
8. 音乐文件与时间表一起归档，参照[交付清单：文件、规格与版本记录](../delivery-manifest-template/)。

## 图示：先写清共同验收标准

```image
{"src":"assets/images/music-brief-template.svg","alt":"音乐 Brief 模板包含用途、受众、时长、结构、声音、输入、交付和验收八项，随后冻结需求、对比候选并逐次只修改一个变量。","alt_en":"A music brief covers purpose, audience, duration, structure, sound, inputs, delivery and acceptance, followed by frozen requirements, candidate comparison and single-variable iteration.","caption":"自绘示意图：先把共同验收的标准写清楚，再开始生成音乐。","caption_en":"Original diagram: define shared acceptance criteria before generating music.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：30 秒片头的时间表

以下为虚拟教学项目，表中为便于阅读使用分秒；正式项目按接收方的时间码约定填写。

| 时间段 | 画面或对白 | 音乐任务 | 检查与交付 |
|---|---|---|---|
| 00:00–00:04 | 标题出现 | 简短进入，建立主题 | 起点与画面标记一致 |
| 00:04–00:24 | 口播主体 | 减少旋律活动，保留推进 | 叠入口播检查清晰度 |
| 00:24–00:30 | 片尾标识 | 收束主题并保留尾音 | 结束点可编辑，无硬截断 |
| 全段 | 两处转场 | 允许浮动，不强制对齐 | 转场前后各留 0.5 秒余量 |

四个段落里有两处强同步、两处浮动，因此不必把每个画面动作都写成强拍。表中「检查与交付」列是验收依据，不是事后补写的说明；权利申报另用版权 cue sheet，见[署名与披露](../attribution-and-disclosure/)。

## 失败案例与排查

- 把帧当百分之一秒：先确认帧率，再重算所有时码。
- 把制作表当版权 cue sheet：分别建文件，申报信息单列。
- 事件写成形容词：改写成时间段 + 具体音乐任务。
- 所有画面动作都写成强拍：区分必须同步与允许浮动，减少无谓击点。
- 用提示里的「30 秒」当验收结论：导入同一版画面实测起止与尾音。
- 画面改版但交付说明不写版本：另存版本并标出受影响段落。
- 音乐与时间表分开存：一起归档，便于判断是素材错误还是版本错位。

## 练习与验收标准

选一段 30 秒的虚拟片头，做一张至少四行的时间表，再写一段交付说明。验收标准是：表头写明画面版本、帧率与时间码起点；每行都有时间段、事件、音乐任务和检查项；至少两行标注必须同步或允许浮动；时码末位按帧率解释；生成结果按同一版画面实测过起止；交付说明写清配的是哪一版；表中没有形容词式需求。做到这些，这张表才能作为制作与验收的共同依据。
:::

::: en
The sheet on this page is a production spotting sheet that turns picture events into music tasks. It is not a copyright cue sheet filed with a collecting society. Mixing the two causes errors in both production communication and rights reporting. Below are reproducible steps and a fictional teaching example.

## The problem: turning picture events into music tasks

Notes taken while watching are usually feelings: tense here, warm there. Those words cannot be handed to a generation tool or an editor. A spotting sheet requires four columns per event: time range, picture or dialogue, music task, and check and delivery. Write down when music enters, changes and exits, and whether it is a strict sync point or a flexible transition.

## Prerequisites and learning goals

You need an edit project with the same picture version and you must know the frame rate and timecode origin. By the end you should be able to interpret the frame field correctly; write picture events as executable music tasks; distinguish a production sheet from a rights cue sheet; and mark affected sections and keep the old version after a picture change.

## Timecode and the two kinds of sheet

00:00:10:12 means hours, minutes, seconds and frames; the last field depends on the frame rate and is not hundredths of a second. A production spotting sheet serves production: music needs and checkpoints. A rights cue sheet serves reporting: title, writers, rightsholders, duration and manner of use; neither replaces the other. Fix frame rate and timecode origin before starting, or every number must be recalculated. Official guidance follows the current version of your tool; verification date 2026-11-28, with no permanent promise.

## Executable steps: from viewing to delivery

1. Fix picture version, frame rate and timecode origin in the sheet header.
2. Watch once and log events only: title, narration, transitions, end card, no adjectives.
3. For each event, write the music task: entry, change, exit, and strict sync or flexible transition.
4. Compress the sheet into short prompts or section requests instead of pasting the whole table into one prompt.
5. Import the result beside the same picture version in the DAW and measure actual starts and ends; a "30 seconds" prompt is not evidence of compliance.
6. If precise sections are unavailable, create longer editable material and cut to the sheet; reserve manual arranging for fixed hits.
7. When picture changes, save another version, mark the edit and affected sections, and state which version was scored in the delivery notes.
8. Archive the music with the sheet, following the [Delivery Manifest Template](../delivery-manifest-template/).

## Diagram: define shared acceptance first

```image
{"src":"assets/images/music-brief-template.svg","alt":"音乐 Brief 模板包含用途、受众、时长、结构、声音、输入、交付和验收八项，随后冻结需求、对比候选并逐次只修改一个变量。","alt_en":"A music brief covers purpose, audience, duration, structure, sound, inputs, delivery and acceptance, followed by frozen requirements, candidate comparison and single-variable iteration.","caption":"自绘示意图：先把共同验收的标准写清楚，再开始生成音乐。","caption_en":"Original diagram: define shared acceptance criteria before generating music.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a spotting sheet for a 30-second opener

The following is a fictional teaching project; minutes and seconds are used for readability. Use the agreed timecode format in a production.

| Range | Picture or dialogue | Music task | Check and delivery |
|---|---|---|---|
| 00:00–00:04 | Title | Establish a short theme | Start aligned with the picture marker |
| 00:04–00:24 | Narration | Reduce melodic activity, retain motion | Audition under narration |
| 00:24–00:30 | Closing identity | Resolve the theme and retain the tail | Editable ending, no abrupt cut |
| Whole piece | Two transitions | Flexible, not forced to hits | Half-second headroom on each side |

Two of the four events are strict sync and two are flexible, so not every picture action needs a musical accent. The check column is the acceptance basis, not a note added afterwards. Rights reporting uses a separate copyright cue sheet; see [Attribution and Disclosure](../attribution-and-disclosure/).

## Failure cases and troubleshooting

- Treating frames as hundredths of a second: confirm frame rate, then recalculate all timecodes.
- Using a production sheet as a rights cue sheet: keep separate files and list reporting data on its own.
- Writing adjectives instead of events: rewrite as time range plus concrete music task.
- Forcing every picture action to a downbeat: mark strict versus flexible and remove needless hits.
- Treating a "30 seconds" prompt as the verdict: measure start, end and tail against the same picture version.
- Changing picture without stating the version in delivery notes: save another version and flag affected sections.
- Storing music apart from the sheet: archive them together to tell a material error from a version mismatch.

## Exercise and acceptance criteria

Take a fictional thirty-second opener and produce a sheet of at least four rows plus a delivery note. Pass when the header states picture version, frame rate and timecode origin; every row has a time range, an event, a music task and a check item; at least two rows are labelled strict or flexible; the frame field is interpreted by frame rate; generated material was measured against the same picture version; the delivery note states which version was scored; and no requirement is written as an adjective. Then the sheet works as a shared basis for production and acceptance.
:::
