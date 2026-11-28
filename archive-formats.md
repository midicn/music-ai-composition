---
id: "archive-formats"
site: "ai"
cat: "H"
title: "归档格式"
title_en: "Archiving Formats"
summary: "归档选格式看的是十年后还能不能打开"
summary_en: "Choose archive formats by whether they still open in ten years"
level: "core"
tags: ["归档", "无损", "工程文件", "生成记录"]
tags_en: ["archiving", "lossless", "session files", "generation logs"]
alias: ["归档格式", "长期保存", "archive formats"]
order: 180
links: ["[[glossary:bit-depth]]", "[[glossary:sample-rate]]", "[[glossary:master-rights]]"]
instances: []
sources:
  - https://www.loc.gov/preservation/digital/formats/
  - https://www.archives.gov/preservation/
updated: "2026-11-28"
example_mode: "references"
example_basis: "归档格式是否可用，需要依据档案机构的格式说明并对实际文件做校验与重开测试；普通 MIDI 回放只能证明当前能播放，不能证明无损容器、冻结分轨或工程依赖在十年后仍可打开。"
---

::: zh
三年后要重混，工程能打开，插件却找不到；母带还在，生成记录没了。备份防的是硬盘坏，归档防的是格式、插件与上下文消失。两件事都做，才算留住。本页按用途给格式清单、校验步骤与迁移周期，依据来自档案机构格式文档与实际文件检查，而不是一段 MIDI 回放。

## 问题：归档不是备份

备份解决介质损坏，归档解决软件、插件与上下文消失。一个能播放的 MP3 不等于可重混的工程，一份能打开的工程也不等于权利清楚的交付。格式选择的标准不是"专业"，而是十年后还有没有软件能打开。格式建议以档案机构文档为准，核验日 2026-11-28；哪些依赖最容易失效来自编辑实测与推断。

## 读者前提与学习目标

前提：你能导出 WAV、FLAC、MIDI 与工程文件，并能算校验值。学完应做到：按只听、再编辑、归档三种用途决定导出内容；写出四类文件的格式与附带清单；做一次校验、双拷贝与抽读；在插件或系统停止支持时按周期迁移。

## 四类文件，四种格式

| 类别 | 首选 | 可接受 | 不要单独存 | 附带 |
|---|---|---|---|---|
| 工程 | DAW 工程加冻结分轨 | 导出的轨道 | 只有工程文件 | 插件清单、版本、授权 |
| 分轨 | 24 位 WAV，工程采样率 | FLAC | MP3 当唯一副本 | 增益、起点、命名表 |
| 母带 | 24 位 WAV 加 DDP | FLAC | 流媒体转码版 | 响度、ISRC、校验值 |
| 生成记录 | 纯文本或 CSV | PDF 截图 | 只留网页历史 | 工具版本、提示词、条款快照 |

WAV 与 FLAC 的解码器到处都有，工程文件依赖 DAW 版本，插件更脆弱。所以工程包必须带冻结分轨，哪怕体积翻倍。把有损文件转成无损只是变大，不是保存。

## 可执行步骤：校验、拷贝与迁移

1. 每个文件算 SHA-256，清单放在包的第一层，写明核验日。
2. 两份拷贝，不同介质，一份异地，并记录存放位置。
3. 每年抽读一次，确认还能打开，读取记录也留下。
4. 三到五年，或系统、DAW、插件停止支持时迁移。
5. 优先转到开放格式，原格式保留，不覆盖源文件。
6. 迁移后重跑校验，确认新旧包的校验值一致或记录差异原因。

## 图示：先问对方要做什么

只听的人要立体声成品，要再编辑的人要分轨与工程，归档的人要无损文件加来源记录。先问清用途，再决定导出什么；交付前还要过六项核对，缺一项就退回。

```image
{"src":"assets/images/stems-and-formats.svg","alt":"按只听、再编辑和归档三种用途，分别导出立体声成品、分轨与工程、无损文件并附来源记录，右侧列出交付前六项核对。","alt_en":"Listening, further editing and archiving lead to stereo masters, stems and sessions, or lossless files with source records; six pre-delivery checks are listed.","caption":"自绘示意图：先问对方要做什么，再决定导出什么。","caption_en":"Original diagram: ask what the recipient will do before deciding what to export.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一个三年后要重混的项目包

一支广告的素材包在三年后被重新调用。包里有 24 位 WAV 分轨与冻结音频、DAW 工程、插件清单与版本、纯文本的提示词与条款快照、SHA-256 清单。重混时工程因 DAW 升级打不开，但冻结分轨齐全，直接用分轨重建；生成记录里的提示词让团队确认哪条候选是当年选中的版本。

| 文件 | 格式 | 三年后状况 | 起作用的原因 |
|---|---|---|---|
| 分轨 | 24 位 WAV | 可直接重混 | 与工程采样率一致 |
| 冻结音频 | WAV | 补上缺失插件 | 工程包内附带 |
| 工程 | DAW 工程 | 打不开 | 依赖旧版本 |
| 生成记录 | 纯文本 | 可核对候选 | 提示词与条款快照齐全 |

## 失败案例与排查

- 只留工程文件：补冻结分轨与插件清单，否则工程打不开就全丢。
- 把 MP3 当唯一副本：换成 24 位 WAV 或 FLAC，MP3 只作预览。
- 有损转无损就当保存：重跑校验并说明来源，不要误标为母带。
- 只有一份本地拷贝：补异地介质并记录位置，避免单点故障。
- 清单没写核验日：每次抽读与迁移都记日期，否则明年不知道上次查过什么。
- 权利证据缺失：音质再好也说不清能不能用，把条款快照与人声同意一起归档。

## 练习与验收标准

为一个十轨项目做一份归档包，交付格式表、SHA-256 清单、两份拷贝的记录与一张抽读表。验收标准是：四类文件各有首选与可接受格式；工程包带冻结分轨与插件清单；分轨为 24 位 WAV 或 FLAC；生成记录是纯文本或 CSV；清单在包第一层且写明核验日；两份拷贝在不同介质且一份异地；抽读与迁移周期写明；权利快照随包保存。打包流程见[存档](../archiving-ai-work/)，导出清单见[交付清单](../delivery-manifest-template/)。做到这些，十年后你还能回答这是什么、怎么做的、能不能用。
:::

::: en
Three years later the session opens but a plug-in is gone; the master survives but the generation log does not. Backup guards against a failed drive; archiving guards against the loss of formats, plug-ins and context. You need both. This page gives format lists by purpose, checksum steps and migration cycles, grounded in archive format documentation and real file checks rather than a MIDI playback.

## The problem: archiving is not backup

Backup solves media failure; archiving solves the disappearance of software, plug-ins and context. A playable MP3 is not a remixable session, and an openable session is not a rights-clear delivery. Choose a format by whether software will still open it in ten years, not by whether it sounds professional. Format advice follows archive institutions, verified on 2026-11-28; which dependencies fail first is editorial testing and inference.

## Prerequisites and learning goals

You can export WAV, FLAC, MIDI and session files and compute checksums. By the end you should be able to decide exports by three uses, listening, further editing and archiving; write a format and companion list for four file types; run a checksum, two-copy and sample-read cycle; and migrate when an OS, DAW or plug-in loses support.

## Four file types, four formats

| Category | Preferred | Acceptable | Never the only copy | Keep with it |
|---|---|---|---|---|
| Session | DAW project plus frozen stems | Exported tracks | The project file alone | Plug-in list, version, licences |
| Stems | 24-bit WAV at the session rate | FLAC | An MP3 as the only copy | Gain, start point, naming map |
| Master | 24-bit WAV plus DDP | FLAC | A streaming transcode | Loudness, ISRC, checksums |
| Generation log | Plain text or CSV | PDF screenshots | Browser history alone | Tool version, prompts, terms snapshot |

WAV and FLAC decoders are everywhere, while session files depend on a DAW version and plug-ins are more fragile still. That is why a session package must include frozen stems, even when it doubles the size. Converting a lossy file to lossless only makes it bigger; it is not preservation.

## Executable steps: checksums, copies and migration

1. Hash every file with SHA-256, put the manifest at the top level and write the verification date.
2. Keep two copies on different media, one offsite, and record where they are.
3. Read a sample once a year to confirm it still opens, and keep the read log.
4. Migrate every three to five years, or when the OS, DAW or a plug-in loses support.
5. Prefer open formats, keep the originals and never overwrite source files.
6. Re-run checksums after migration and confirm they match, or record why they differ.

## Diagram: ask what the recipient will do

A listener needs a stereo master, an editor needs stems and sessions, and an archive needs lossless files plus source records. Ask the use before deciding the export, and clear six pre-delivery checks; a missing item means a return.

```image
{"src":"assets/images/stems-and-formats.svg","alt":"按只听、再编辑和归档三种用途，分别导出立体声成品、分轨与工程、无损文件并附来源记录，右侧列出交付前六项核对。","alt_en":"Listening, further editing and archiving lead to stereo masters, stems and sessions, or lossless files with source records; six pre-delivery checks are listed.","caption":"自绘示意图：先问对方要做什么，再决定导出什么。","caption_en":"Original diagram: ask what the recipient will do before deciding what to export.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a package recalled three years later

An ad package was recalled three years after delivery. It held 24-bit WAV stems and frozen audio, the DAW session, a plug-in list with versions, plain-text prompts and a terms snapshot, and a SHA-256 manifest. The session no longer opened after a DAW upgrade, but frozen stems were complete, so the remix was rebuilt from them. The generation log let the team confirm which candidate had been chosen.

| File | Format | State after three years | Why it worked |
|---|---|---|---|
| Stems | 24-bit WAV | Directly remixable | Same sample rate as the session |
| Frozen audio | WAV | Replaced a missing plug-in | Included inside the package |
| Session | DAW project | Would not open | Depended on an old version |
| Generation log | Plain text | Candidate checkable | Prompts and terms snapshot intact |

## Failure cases and troubleshooting

- Only the session file was kept: add frozen stems and a plug-in list, or a failed open loses everything.
- An MP3 is the only copy: replace it with 24-bit WAV or FLAC and keep the MP3 as a preview.
- A lossy file was converted to lossless and labelled preserved: re-run checksums and state the provenance instead of calling it a master.
- Only one local copy exists: add an offsite medium and record its location.
- The manifest has no verification date: log every read and migration, or next year's check has no baseline.
- Rights evidence is missing: perfect sound still cannot answer whether the work may be used; archive the terms snapshot and voice consent too.

## Exercise and acceptance criteria

Build an archive package for a ten-track project. Submit a format table, a SHA-256 manifest, records for two copies and a sample-read sheet. Pass when each of the four file types has a preferred and an acceptable format; the session package includes frozen stems and a plug-in list; stems are 24-bit WAV or FLAC; the generation log is plain text or CSV; the manifest sits at the top level with a verification date; two copies are on different media with one offsite; read and migration cycles are written down; and the rights snapshot is stored with the package. See [archiving the work](../archiving-ai-work/) for packaging and the [delivery manifest](../delivery-manifest-template/) for exports. Then, ten years from now, you can still answer what this is, how it was made and whether it can be used.
:::
