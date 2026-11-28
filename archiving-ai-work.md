---
id: "archiving-ai-work"
site: "ai"
cat: "H"
title: "存档"
title_en: "Archiving the Work"
summary: "存档要保证三年后还能重剪、授权与举证"
summary_en: "Archive so a re-edit, a licence or a claim is still possible years later."
level: "core"
tags: ["存档", "无损", "权利", "保留期"]
tags_en: ["archiving", "lossless", "rights", "retention"]
alias: ["存档", "长期保存", "cold archive"]
order: 10
links: ["[[glossary:bit-depth]]", "[[glossary:master-rights]]", "[[glossary:public-domain]]"]
instances: []
sources:
  - https://www.archives.gov/preservation/
  - https://www.loc.gov/preservation/
updated: "2026-11-28"
example_mode: "references"
example_basis: "存档是否可用，需要检查格式说明、收集外部媒体并重开项目来验证；固定曲目试听只能证明当前能听，不能证明工程依赖、权利证据与可恢复性在三年后仍成立。"
---

::: zh
项目结束时，最常见的做法是把一个 MP3 留在笔记本上，工程、分轨、提示词、模型条款、授权文件全部散落。三年后要重剪、要授权、要应对版权主张，才发现原始文件找不到。存档不是把文件堆起来，而是保证未来某个具体用途还能用得上。本页把打包内容、格式与保留期写成清单和步骤，依据来自档案机构说明与实际重开测试，不靠一段曲目试听放行。

## 问题：项目结束时只剩一个 MP3

丢失的往往不是成品，而是上下文：哪一版被选中、用什么工具与版本、人声是否取得同意、当时的条款怎么写。没有这些，三年后的授权与举证都无从谈起。保留期按合同与法律走，本文只给操作清单，不构成法律保证；平台许可不等于著作权，也不等于不侵权。格式建议以档案机构说明为准，核验日 2026-11-28。

## 读者前提与学习目标

前提：你能导出母带、分轨、工程与生成记录，并能算校验值。学完应做到：列出一个项目包的完整内容；按无损与开放格式取舍；写明 DAW 与插件版本；按合同与使用周期定保留期；在三年后仍能把包重开并回答权利问题。

## 存什么：一个项目包的清单

母带用二十四位 WAV，保留工程采样率，不做有损压缩。分轨、MIDI、工程文件、提示词与种子记录、模型条款的截图或 PDF、样本与人声授权、客户简报与验收记录、最终交付文件，全部收进同一个项目包。每个文件算校验值，清单也存进去。项目包用作品名加年份命名，清单放在第一层。权利证据包括当时的工具条款、输入授权、人声同意与披露文本，缺一项就标为待确认。

## 可执行步骤：打包与抽读

1. 建项目包目录，用作品名加年份命名，清单放在第一层。
2. 母带导出为 24 位 WAV，保留工程采样率，不升采样凑高清。
3. 收齐分轨、MIDI、工程、提示词与种子记录、条款快照与授权文件。
4. 记录打开工程所需的 DAW 与插件版本，纯文本与 PDF 优先。
5. 每个文件算校验值写入清单，写明核验日。
6. 两份拷贝，不同介质，一份异地，每半年到一年抽读一次。
7. 按合同与使用周期定保留期，权利证据覆盖作品使用周期。

## 图示：交付不是把文件发出去

交付流程从导出、命名、清单、复听到归档，缺分轨、命名含糊、无许可记录、复听不通过这四类情况都要退回。让对方能复现，才算交付完成；存档是这条流程的最后一步，不是把文件扔进冷盘。

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：三年后的一次重剪请求

一首制作音乐的客户在三年后要求剪出十五秒版本并授权新平台使用。项目包里有 24 位 WAV 母带与分轨、MIDI、DAW 工程、插件版本清单、提示词与种子记录、条款快照、人声同意与披露文本。重剪用分轨直接完成；授权核对条款快照与人声同意，确认新用途是否在原授权范围内，超出部分标为待确认并交客户与专业人士处理。

| 需要 | 包里的证据 | 结果 | 缺口 |
|---|---|---|---|
| 十五秒重剪 | 24 位分轨与 MIDI | 当天完成 | 无 |
| 新平台授权 | 条款快照加日期 | 原范围可核对 | 新用途需确认 |
| 人声使用 | 同意文本与披露稿 | 可举证 | 需核对是否覆盖新平台 |
| 工程重开 | DAW 与插件版本清单 | 旧版本可重建 | 需保留安装源 |

## 失败案例与排查

- 只留一个 MP3：补母带、分轨与工程，MP3 只作预览。
- 工程打不开：补插件清单与版本，冻结分轨作为退路。
- 为高清把 44.1 升到 96：改回工程采样率，升采样只是变大。
- 条款没在交付当时留档：按核验日补快照，并注明这是事后追溯。
- 权利证据散在聊天记录里：整理成文本与 PDF 放进项目包，并做披露文本核对。
- 只有一份本地拷贝：补异地介质并记录位置，每半年到一年抽读。

## 练习与验收标准

为一个已交付的小项目建一份存档包，交付目录清单、格式表、校验清单、抽读记录与权利证据表。验收标准是：作品名加年份命名且清单在第一层；母带为 24 位 WAV 并保留采样率；分轨、MIDI、工程、生成记录、条款快照与授权文件齐全；DAW 与插件版本写明；每个文件有校验值与核验日；两份拷贝在不同介质且一份异地；保留期覆盖作品使用周期；平台许可与著作权、不侵权明确区分，未确认的用途标为待确认。格式取舍见[归档格式](../archive-formats/)，交付流程见[交付前检查](../quality-checklists/)。做到这些，三年后的重剪、授权与举证才有依据。
:::

::: en
Projects usually end with an MP3 on a laptop while sessions, stems, prompts, model terms and licences scatter. Three years later a re-edit, a licence or a claim arrives and the originals cannot be found. Archiving is not piling up files; it is making sure a specific future use is still possible. This page turns package contents, formats and retention into lists and steps, grounded in archive guidance and real reopen tests rather than a track audition.

## The problem: only an MP3 at handover

What goes missing is rarely the finished audio but the context: which take was chosen, which tool and version made it, whether voice consent was obtained and what the terms said at the time. Without these, a later licence or claim has no basis. Retention follows contract and law; this page is an operational checklist, not legal advice. A platform licence is not copyright ownership and not a guarantee of non-infringement. Format advice follows archive institutions, verified on 2026-11-28.

## Prerequisites and learning goals

You can export a master, stems, sessions and generation records, and can compute checksums. By the end you should be able to list the full contents of a project package; choose lossless and open formats; record DAW and plug-in versions; set retention by contract and use period; and reopen the package three years later to answer rights questions.

## What to keep: a project-package checklist

A 24-bit WAV master at the project sample rate, with no lossy compression. Stems, MIDI, session files, prompt and seed records, snapshots of model terms, sample and voice licences, the client brief and sign-off, and delivered files, all in one package. Hash every file and store the list with them. Name the package with the work and year, and put the manifest at the top level. Rights evidence includes the terms in force, input licences, voice consent and the disclosure text; a missing item is marked pending.

## Executable steps: packaging and sample reads

1. Create a package directory named with the work and year, with the manifest at the top level.
2. Export the master as a 24-bit WAV at the project sample rate; do not upsample for appearance.
3. Gather stems, MIDI, sessions, prompt and seed records, terms snapshots and licence files.
4. Record the DAW and plug-in versions needed to open the session; prefer plain text and PDF.
5. Hash every file into the manifest and write the verification date.
6. Keep two copies on different media, one offsite, and read a sample every six to twelve months.
7. Set retention by contract and use period, with rights evidence covering the life of the work.

## Diagram: delivery means reproducibility

Delivery flows from export and naming through manifest, review and archive. Missing stems, vague filenames, no licence record and a failed re-listen are all return conditions. The recipient must be able to reproduce the result; archiving is the last step of that flow, not a folder on a cold drive.

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a re-edit request three years later

A production-music client asked for a fifteen-second cut and a new-platform licence three years after delivery. The package held a 24-bit WAV master and stems, MIDI, the DAW session, a plug-in version list, prompt and seed records, a terms snapshot, voice consent and the disclosure text. The cut was made from stems the same day. The licence was checked against the terms snapshot and consent; uses outside the original scope were marked pending and referred to the client and a professional.

| Need | Evidence in the package | Result | Gap |
|---|---|---|---|
| Fifteen-second cut | 24-bit stems and MIDI | Done same day | None |
| New-platform licence | Dated terms snapshot | Original scope checkable | New use needs confirmation |
| Voice use | Consent and disclosure text | Provable | Must check new platform coverage |
| Session reopen | DAW and plug-in version list | Old versions rebuildable | Keep installers |

## Failure cases and troubleshooting

- Only an MP3 was kept: add master, stems and session; keep the MP3 as a preview.
- The session will not open: add a plug-in list with versions and keep frozen stems as the fallback.
- A 44.1 kHz master was upsampled to 96: return to the project sample rate; upsampling only adds size.
- Terms were not snapshotted at delivery: add a dated snapshot and label it retrospective.
- Rights evidence sits in chat history: turn it into text and PDF inside the package, with a disclosure check.
- Only one local copy exists: add an offsite medium, record it and read a sample every six to twelve months.

## Exercise and acceptance criteria

Build an archive package for a small delivered project. Submit a directory list, a format table, a checksum manifest, a sample-read record and a rights-evidence table. Pass when the package is named with work and year with the manifest at the top level; the master is a 24-bit WAV at the project rate; stems, MIDI, session, generation records, terms snapshot and licences are present; DAW and plug-in versions are written down; every file has a checksum and verification date; two copies are on different media with one offsite; retention covers the use period; and platform permission is explicitly distinguished from copyright and non-infringement, with unresolved uses marked pending. See [archiving formats](../archive-formats/) for format choices and [quality checklists](../quality-checklists/) for the delivery flow. Then a re-edit, a licence and a claim all have something to stand on.
:::
