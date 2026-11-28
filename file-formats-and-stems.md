---
id: "file-formats-and-stems"
site: "ai"
cat: "H"
title: "文件与分轨"
title_en: "Files and Stems"
summary: "交付包的目标不是给全，而是让对方能接着做"
summary_en: "A delivery package exists so someone else can continue the work."
level: "core"
tags: ["分轨", "交付", "命名", "采样率"]
tags_en: ["stems", "delivery", "naming", "sample rate"]
order: 4
links: ["[[glossary:stems]]", "[[glossary:sample-rate]]", "[[glossary:bit-depth]]"]
instances: []
sources:
  - https://www.ableton.com/en/manual/managing-files-and-sets/
  - https://help.suno.com/
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讲导出规格、分轨结构与交付命名，须以工具导出选项和实际文件清单核对；固定曲目试听无法证明是否提供独立声部或完整工程依赖。"
---

::: zh
只交一个立体声混音，合作就到此为止，对方没法改贝斯，也没法替换一个音色。另一个极端是丢过去四十个未整理的文件，没有速度、没有起点、没有说明，接收的人要花半天重建工程。交付包的目标不是给全，而是让对方能在你的基础上继续工作。

## 读者前提与学习目标

前提：你手上已有一版可听的成品或候选，知道它的速度、调性和工程使用的采样率；你能操作所用工具的导出功能，并有一个接收方的 DAW 或至少知道对方用什么软件。不需要掌握母带处理。

学完你能回答三件事：第一，对方要拿这些文件做什么，决定该导出混音、分轨、MIDI 还是工程；第二，采样率、位深、命名和余量怎么写进说明；第三，交付前怎么用一个五分钟检查避免对方一天返工。

## 一张图看懂交付包

```image
{"src":"assets/images/stems-and-formats.svg","alt":"按只听、再编辑和归档三种用途，分别导出立体声成品、分轨与工程、无损文件并附来源记录，右侧列出交付前六项核对。","alt_en":"Listening, further editing and archiving lead to stereo masters, stems and sessions, or lossless files with source records; six pre-delivery checks are listed.","caption":"自绘示意图：先问对方要做什么，再决定导出什么。","caption_en":"Original diagram: ask what the recipient will do before deciding what to export.","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：从导出到打包

按顺序做，每一步都对照接收方的需求：

1. 先问清对方要做什么：只播放、继续编辑，还是归档。
2. 导出一份完整混音，按要求留母带余量；若加了限制器，写进说明。
3. 按项目需要导出纯伴奏与清唱版本。
4. 按总线分组导出分轨：鼓、贝斯、和声乐器、主奏、人声、效果各一组。
5. 生成工具能导出 MIDI 的，附上 MIDI，让对方可以换音色。
6. 带混响或延迟的轨道给干声与湿声各一份，再写一份说明文件。

| 用途 | 导出什么 | 附带说明 |
|---|---|---|
| 只听 | 立体声成品，按平台响度规格 | 是否含限制器、峰值余量 |
| 再编辑 | 总线分轨与 MIDI、工程文件 | 速度、调性、采样率、插件版本 |
| 归档 | 无损文件与工程依赖 | 来源、生成日期、工具版本 |

## 具体案例：三十秒广告的交付清单

虚拟教学项目里，三十秒广告配乐要交给外部剪辑师。交付包含八项，逐项写明：

| 序号 | 文件 | 规格 |
|---|---|---|
| 1 | 完整混音 | 24-bit WAV，48 kHz，峰值留 1 dB 余量 |
| 2 | 十五秒与六秒剪版 | 同规格，切点与画面标记对齐 |
| 3 | 纯伴奏 | 无人声，供临时对白使用 |
| 4 | 总线分轨 | 鼓、贝斯、和声、主奏、人声、效果六组 |
| 5 | 人声干声与湿声 | 各一份，湿声保留原混响 |
| 6 | MIDI | 两份，供替换音色 |
| 7 | 工程文件 | 注明软件版本与插件清单 |
| 8 | 说明文件 | 速度、调性、采样率、位深、日期、来源 |

命名统一为项目、曲名、版本、分轨名、速度、日期，用 ASCII，不用空格，版本号补零，例如 Brand_Intro_v03_Drums_120_20261128.wav。同一项目的分轨名跨版本保持一致，对方的模板才不用重做。交付前用接收方的 DAW 打开一次，确认轨道数、起点与采样率一致。

## 失败案例与排查

| 失败现象 | 常见原因 | 排查方法 |
|---|---|---|
| 分轨相加还原不出混音 | 各轨有增益补偿或效果总线重复 | 在说明里写出增益偏移，重新叠加验证 |
| 对方无法换音色 | 只给了音频，没有 MIDI | 检查工具是否支持 MIDI 导出，补交 |
| 文件命名含空格或非 ASCII | 跨平台脚本或模板失效 | 按 ASCII 无空格规则批量重命名 |
| 采样率被随意上采样 | 把 44.1 kHz 成品升到 96 kHz 冒充高清 | 保持工程原始采样率，不虚标 |
| 工程打开缺插件或素材 | 未收集依赖、未记录插件版本 | 打包依赖并写清版本，重开验证 |

## 练习与验收标准

练习：为一首六十秒曲子设计交付包，按只听、再编辑、归档三种用途分别列出文件清单，写出命名规则与说明文件内容，并用虚构规格填一张八项清单，标出每项对应的验收证据。

验收标准：清单按用途分组，不是简单堆文件；分轨按总线而非一件乐器一轨；采样率、位深与余量写明且未被虚标；命名全为 ASCII、无空格、版本号补零；说明含速度、调性、文件版本与插件；接收方 DAW 打开后轨道数、起点和采样率一致。做到这些，交付包才真正让对方能接着做。
:::

::: en
A stereo mix alone ends the collaboration: nobody can change the bass or swap a sound. The opposite extreme is forty unlabelled files with no tempo, start point or notes, forcing the recipient to rebuild the session. A delivery package is not about sending everything but about letting someone continue from where you stopped.

## Prerequisites and learning goals

Prerequisites: you already have a listenable final or candidate, know its tempo, key and project sample rate, can operate the export function of your tool, and have a recipient DAW or at least know which software the recipient uses. Mastering expertise is not required.

By the end you can answer three questions: first, what the recipient will do with the files, which decides whether to export a mix, stems, MIDI or a project; second, how to write sample rate, bit depth, naming and headroom into a note; third, how a five-minute pre-delivery check prevents a day of reconstruction for the recipient.

## The delivery package at a glance

```image
{"src":"assets/images/stems-and-formats.svg","alt":"按只听、再编辑和归档三种用途，分别导出立体声成品、分轨与工程、无损文件并附来源记录，右侧列出交付前六项核对。","alt_en":"Listening, further editing and archiving lead to stereo masters, stems and sessions, or lossless files with source records; six pre-delivery checks are listed.","caption":"自绘示意图：先问对方要做什么，再决定导出什么。","caption_en":"Original diagram: ask what the recipient will do before deciding what to export.","width":1200,"height":720,"loading":"lazy"}
```

## Executable steps from export to package

Work in order and check each step against the recipient's needs:

1. Ask first what the recipient will do: playback only, further editing, or archiving.
2. Export a full mix with the requested mastering headroom; note any limiter in the readme.
3. Export instrumental and vocal-only versions where relevant.
4. Export stems grouped by bus: drums, bass, harmony, lead, vocals and effects.
5. Include MIDI where the tool exports it, so the recipient can change sounds.
6. Provide dry and wet versions of anything with reverb or delay, then add a readme.

| Use | Export | Accompanying note |
|---|---|---|
| Listen only | Stereo master to the platform loudness spec | Limiter status and peak headroom |
| Further editing | Bus stems plus MIDI and project file | Tempo, key, sample rate, plug-in versions |
| Archiving | Lossless files and project dependencies | Provenance, generation date, tool version |

## Worked case: a thirty-second ad package

In a fictional teaching project, a thirty-second ad cue goes to an outside editor. The package contains eight items, each specified:

| No. | File | Specification |
|---|---|---|
| 1 | Full mix | 24-bit WAV, 48 kHz, 1 dB peak headroom |
| 2 | Fifteen- and six-second cutdowns | Same spec, cuts aligned to picture markers |
| 3 | Instrumental | No vocals, for temporary dialogue |
| 4 | Bus stems | Six groups: drums, bass, harmony, lead, vocals, effects |
| 5 | Vocal dry and wet | One each, wet retaining the original reverb |
| 6 | MIDI | Two files, for sound replacement |
| 7 | Project file | Software version and plug-in list noted |
| 8 | Readme | Tempo, key, sample rate, bit depth, date, provenance |

Name files as project, track, version, stem, tempo and date in ASCII without spaces, with zero-padded versions, for example Brand_Intro_v03_Drums_120_20261128.wav. Keep stem names identical across versions so the recipient's template still works. Open the package once in the recipient's DAW and confirm track count, start point and sample rate.

## Failure cases and troubleshooting

| Failure | Common cause | Diagnostic |
|---|---|---|
| Stems do not sum to the mix | Per-track gain offsets or duplicated effect buses | Document gain offsets and recombine to verify |
| Recipient cannot change sounds | Audio only, no MIDI | Check MIDI export support and supply it |
| Names contain spaces or non-ASCII | Cross-platform scripts or templates break | Batch-rename to ASCII, no spaces |
| Sample rate arbitrarily upsampled | A 44.1 kHz render raised to 96 kHz to look high-res | Keep the project rate and do not overstate |
| Project opens with missing plug-ins or assets | Dependencies not collected and versions not recorded | Bundle dependencies, list versions, reopen to verify |

## Exercise and acceptance criteria

Exercise: design a delivery package for a sixty-second song. List files separately for listen-only, further-editing and archiving uses, write the naming rule and readme content, and fill an eight-item checklist with fictional specs, marking the evidence for each item.

Pass when the list is grouped by use rather than dumped as files; stems are bus-grouped rather than one instrument per track; sample rate, bit depth and headroom are stated without inflation; naming is all ASCII with no spaces and zero-padded versions; the readme includes tempo, key, file versions and plug-ins; and the recipient's DAW opens the package with matching track count, start point and sample rate. Then the package truly lets someone continue.
:::
