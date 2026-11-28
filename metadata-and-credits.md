---
id: "metadata-and-credits"
site: "ai"
cat: "H"
title: "元数据与署名"
title_en: "Metadata and Credits"
summary: "元数据是录音的身份，署名与披露都要具体"
summary_en: "Metadata is the identity of a recording; credits and disclosure must be specific."
level: "core"
tags: ["元数据", "ISRC", "署名", "披露"]
tags_en: ["metadata", "ISRC", "credits", "disclosure"]
alias: ["元数据", "署名", "credits and disclosure"]
order: 5
links: ["[[glossary:isrc]]", "[[glossary:music-copyright]]", "[[glossary:public-domain]]"]
instances: []
sources:
  - https://isrc.ifpi.org/isrc-standard/isrc-handbook
  - https://isrc.ifpi.org/why-use-isrc/using-isrc
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论录音标识、元数据字段与署名披露，需核对 ISRC 规则、文件字段和实际制作贡献；固定曲目试听或浏览器合成音不能证明标识分配正确、版权行完整或署名符合约定，因此以可核查规则、操作步骤与自绘图为依据。"
---

::: zh
AI 生成的文件最容易变成孤儿：名字叫 output_final.wav，没有工具版本，没有作者，没有授权说明。三个月后要授权、要结算、要证明这条曲子怎么来的，全都找不到。元数据不是发行平台才需要的东西，它是这条录音的身份。

## 问题：文件会变成孤儿

没有元数据的文件在交付那一刻就失去了可追溯性。谁做的、用了什么工具与版本、哪部分是生成的、素材从哪里来，这些只留在制作人的记忆里。人员一换、版本一多，客户问一句这条录音能不能授权，就没人能答。本页不用曲目试听或合成音作证据：固定播放无法证明标识分配正确、版权行完整或署名符合约定；依据只取 ISRC 规则、文件字段、可复算步骤与自绘图。

## 读者前提与学习目标

前提：你能导出带标签的音频文件，能访问项目的制作记录，并知道交付对象要求哪些字段。学完后你应能做到：按作品、录音、文件、权利四层写清字段；正确理解 ISRC 标识的是录音而不是作品；写出具体而非空泛的署名与披露；在交付前做一次可复现性检查。

## 字段与层级

至少写清四层。作品层：曲名、作曲家、作品号、乐章。录音层：演奏者、制作人、录音日期、ISRC。文件层：采样率、位深、时长、版本号。权利层：版权行、授权方式、样本来源、工具与版本。ISRC 是十二位，国家两位、登记方三位、年份两位、序号五位，它标识一次录音，不是一首作品，所以新混音、新剪辑通常要重新申请；不要自己编代码，通过发行方或登记机构取得。字段缺失时写待确认，不要填空值或猜测值。

## 图示：交付与验收流程

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一次授权查询

客户三个月后要求把一条三十秒广告曲授权到另一个地区。交付包里只有一个 wav 和一句 AI 辅助完成。复核时先查作品层：曲名与作曲家字段为空，传统曲调被填成传统当作者；再查录音层：ISRC 缺失，无法确认是哪一次录音；再查权利层：样本来源与工具版本没记，无法回答素材是否可再用。结果是要回到工程和聊天记录重建信息，授权被迫延后。若交付时按四层写全并附清单，这次查询只需查表。

| 层级 | 交付时的实际记录 | 后果 |
|---|---|---|
| 作品 | 作曲家为空，曲名不规范 | 无法确认作品归属 |
| 录音 | 无 ISRC | 无法定位是哪次录音 |
| 文件 | 无版本号与规格 | 无法确认交付的是哪一版 |
| 权利 | 无来源与工具记录 | 无法回答再授权问题 |

## 署名与披露

人该记的记全：概念、编曲、剪辑、混音、母带分别是谁，写清楚。工具也要署，写名称、版本与角色，例如人声由某工具生成，编曲与混音由某人完成。披露要短而具体：不要写本作品由 AI 辅助这种空话，写清哪一部分是生成的、哪一部分是人工的。不要声称百分之百人工，也不要隐瞒；平台和客户的政策不同，交付前查一遍。传统曲调没有可确认的作曲家，就留空并注明待确认，不要填传统当作者。平台许可不等于著作权，也不等于不侵权；本页不构成法律保证，权利有争议时请咨询专业人士。

## 失败案例与排查

- 文件名叫 final_v2_reallyfinal：改成项目代号、作品名、版本与日期，写进清单。
- 把作品和录音混为一层：分四层填写，新混音另申请 ISRC。
- 自己编了 ISRC：通过发行方或登记机构取得，并在清单里记分配记录。
- 披露写成一句 AI 辅助：拆到具体部分，写清生成与人工各自负责什么。
- 元数据只写在邮件正文：随文件一起交付，并使用同一份清单，见[交付清单](../delivery-manifest-template/)。
- 以为平台允许商用就等于拥有权利：逐项核对来源与授权，参考[署名与披露](../attribution-and-disclosure/)。

## 练习与验收标准

取一条自己生成的曲目，按四层补齐元数据，写一份署名与披露说明，并模拟一次三个月后的授权查询。验收标准是：四层字段各有实际值或待确认标记；ISRC 若使用则来自登记记录且注明对应录音；工具写明名称、版本与角色；披露具体到部分而不是笼统句子；元数据随文件交付且与清单一致；平台许可、著作权与不侵权三者被明确区分；能在一分钟内回答模拟查询。做到这些，这条录音才有可追溯的身份。

:::

::: en
AI-generated files become orphans easily: named output_final.wav, with no tool version, no author and no licence note. Three months later, licensing, payment or a provenance question arrives and nothing can be found. Metadata is not only for distributors; it is the identity of the recording.

## The problem: files become orphans

A file without metadata loses traceability at the moment of delivery. Who made it, which tools and versions were used, which parts were generated and where material came from all live only in the maker's memory. After a staff change or a few version bumps, a client asking whether the recording can be licensed gets no answer. This page uses no track audition or synthetic sound as evidence: fixed playback cannot prove that identifiers were assigned correctly, that copyright lines are complete or that credits match an agreement. The evidence is limited to ISRC rules, file fields, reproducible steps and an original diagram.

## Prerequisites and learning goals

You need to be able to export tagged audio files, access the project's production records and know which fields the recipient requires. By the end you should be able to write fields in four layers, work, recording, file and rights; understand that an ISRC identifies a recording rather than a composition; write specific rather than vague credits and disclosure; and run a reproducibility check before delivery.

## Fields and layers

Write at least four layers. Work: title, composer, catalogue number and movement. Recording: performer, producer, date and ISRC. File: sample rate, bit depth, duration and version. Rights: copyright line, licence, sample sources, tool and version. An ISRC has twelve characters, two for country, three for registrant, two for year and five for designation; it identifies one recording, not a composition, so a new mix or edit normally needs a new code. Never invent codes; obtain them through a distributor or registrar. Mark a missing field as unconfirmed rather than filling it with a guess.

## Diagram: the delivery and review flow

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a licensing query

Three months after delivery, a client asks to license a thirty-second advertising cue in another territory. The delivery package contained one wav and the phrase made with AI help. Review starts at the work layer: the composer field is empty and a traditional tune was entered as the author. At the recording layer the ISRC is missing, so the specific recording cannot be identified. At the rights layer the sample sources and tool versions are absent, so the question of whether the material can be reused cannot be answered. The team has to reconstruct information from sessions and chat logs, and licensing is delayed. With all four layers filled and a manifest attached, the same query is a table lookup.

| Layer | What was delivered | Consequence |
|---|---|---|
| Work | Composer empty, title informal | Ownership cannot be confirmed |
| Recording | No ISRC | The specific recording cannot be located |
| File | No version or specifications | The delivered version is ambiguous |
| Rights | No source or tool records | Re-licensing questions cannot be answered |

## Credits and disclosure

Credit the people fully: concept, arrangement, editing, mix and mastering, each by name. Credit the tools too, with name, version and role, for example vocals generated with a named tool, arrangement and mix by a named person. Disclosure should be short and specific; assisted by AI says nothing, while naming which part was generated and which was human does. Do not claim one hundred percent human, and do not hide AI use either; platform and client policies differ, so check before delivery. When a traditional tune has no identifiable composer, leave the field empty and mark it unconfirmed rather than writing Traditional as the author. A platform licence is not copyright ownership and is not a guarantee of non-infringement; this page offers no legal assurance, and disputed rights should be referred to a qualified professional.

## Failure cases and troubleshooting

- A file named final_v2_reallyfinal: replace it with project code, title, version and date, and record it in the manifest.
- Work and recording mixed into one layer: use four layers and apply for a new ISRC for a new mix.
- A self-invented ISRC: obtain one through a distributor or registrar and record the assignment.
- Disclosure reduced to one line about AI: break it down to specific parts and state what was generated and what was human.
- Metadata only in an email body: ship it with the files using the same manifest, see the [delivery manifest](../delivery-manifest-template/).
- Assuming platform permission to use commercially means owning rights: check sources and licences item by item; see [attribution and disclosure](../attribution-and-disclosure/).

## Exercise and acceptance criteria

Take one of your generated tracks, complete the four metadata layers, write a credits and disclosure statement, then simulate a licensing query three months later. Pass when every layer has a real value or an unconfirmed marker; any ISRC comes from a registration record and names its recording; tools have name, version and role; disclosure names specific parts instead of a vague sentence; metadata ships with the files and matches the manifest; platform licence, copyright ownership and non-infringement are explicitly distinguished; and you can answer the simulated query within one minute. Then the recording has an identity you can trace.
:::
