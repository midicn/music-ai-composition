---
id: "training-data-and-consent"
site: "ai"
cat: "G"
title: "训练数据与同意"
title_en: "Training Data and Consent"
summary: "模型学过什么，决定你能拿它做什么，也决定谁本该被问过"
summary_en: "What a model learned shapes what you can do with it, and who should have been asked"
level: "core"
tags: ["训练数据", "同意", "数据来源", "采购"]
tags_en: ["training data", "consent", "provenance", "procurement"]
alias: ["训练数据", "数据来源", "training data"]
order: 1
links: ["[[glossary:public-domain]]", "[[glossary:music-copyright]]", "[[glossary:sample-clearance]]"]
instances: []
sources:
  - https://copyright.gov/ai/
  - https://help.suno.com/en/articles/9709569
updated: "2026-11-28"
example_mode: "references"
example_basis: "训练数据与同意须查模型披露、素材来源与适用法律边界，不能由听感反推训练集；任何一首音乐的播放都不能证明权利人已同意训练，也不构成法律意见。"
---

::: zh
产品页常用"数百万首曲目""授权与公开数据"描述训练集。对使用者来说这不是八卦，而是两件实际的事：输出能不能商用，上传的素材会不会进入下一轮训练。两件事都取决于数据从哪来、有没有人同意过。本页提供采购核验清单，不给法律保证；平台条款不等于著作权，也不等于不侵权，具体边界请向律师核实。

## 问题：为什么要问训练集

模型对素材的使用方式决定了两件事：你拿输出去做商业项目时依据是什么，以及你上传的参考音频是否会被保留或用于再训练。这两件都不能从听感反推。播放任意一首歌既不能证明它进入了训练集，也不能证明权利人同意了训练。判断依据只能是供应商的书面披露、当时保存的条款快照和适用的法律边界。

## 读者前提与学习目标

前提：你能读懂服务条款与隐私政策的基本结构，知道版权、表演者权与录音制作者权是不同层次。学完后你应能做到四件事：列出训练数据的类别与时间范围；区分符号层、音频层与文本层的权利；向供应商提出四个书面问题；建立可追溯的采购留档。

## 机制：三层数据三种权利

训练数据至少分三层。谱面与 MIDI 是符号层，只有音高、时值、力度。录音是音频层，带演奏者的触键、气息与房间，还叠着表演者与录音制作者。歌词与元数据是文本层。三层的权利不同，需要征求同意的对象也不同。符号层的民歌常标着"传统"，但传统不是授权，只表示没有已知权利人，采集者、编曲者、译配者都可能是具体的人。模型把三层混在一起学，输出里分辨不出来源，你也就无法从结果反推它学了谁。

| 层次 | 内容 | 需要核对的对象 |
|---|---|---|
| 符号层 | 音高、时值、力度、歌词文本 | 曲作者、改编者、译配者 |
| 音频层 | 演奏、气息、房间、母带 | 表演者、录音制作者 |
| 文本层 | 歌词、元数据、描述 | 词作者、数据库编排者 |
| 平台层 | 服务条款、用途与地域 | 供应商当前条款快照 |

## 可执行步骤

1. 向供应商索要训练数据类别与时间范围，不接受"公开可得"这类笼统说法。
2. 问清是否有过滤与退出机制，权利人能否要求移除，处理周期如何。
3. 问清你的输入是否用于训练、能否关闭，以及关闭后哪些功能会受影响。
4. 要求书面说明商用授权范围，是否覆盖你所在地区与发行渠道。
5. 把采购日期、条款快照、对方答复邮件放进项目文件夹，存的是当时那一版。
6. 跨境项目逐条列出数据存放地、处理地和传输路径，不假设各地规则相同。
7. 对无法获得书面答复的供应商，把该项标为待确认，不据此放行商业交付。
8. 涉及具体权利判断时咨询律师，本页清单不构成法律意见。

## 图示：权利核验清单

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一次供应商问询

一支广告团队准备把生成素材用于商业投放，向供应商发出四个问题并收到答复。团队只把可写入文件的答复视为有效，口头承诺记为待确认。

| 问题 | 答复摘要 | 记录状态 | 处理 |
|---|---|---|---|
| 训练数据类别与时间 | 录音与符号混合，未给年份区间 | 部分回答 | 标为待确认 |
| 过滤与退出 | 有表单，处理周期三十天 | 书面 | 记录链接与日期 |
| 输入是否训练 | 默认开启，可关闭 | 书面 | 项目内关闭 |
| 商用范围 | 覆盖全球线上投放 | 书面 | 写入采购单 |
| 录音表演者授权 | 未明确 | 未知 | 阻断该素材使用 |

结论是工具可用于该项目，但涉及明确表演者录音的素材被单独隔离，等待书面答复；团队没有把平台许可当成著作权证明。署名披露要求见[署名与披露](../attribution-and-disclosure/)。

## 失败案例与排查

- 把"授权与公开数据"当成完整披露：要求给出类别与时间范围，拿不到就标待确认。
- 从输出反推训练集：听感无法证明来源，停止这种推断，改为查书面材料。
- 把"传统"当成授权：传统只表示无已知权利人，改编与采集仍可能涉及具体的人。
- 口头承诺不留痕：所有答复写入邮件或文件并保存快照，聊天不算记录。
- 关闭训练选项后功能受损却未记录：逐项列出受影响功能，再决定是否接受。
- 把平台许可当不侵权保证：平台条款只约束你与平台的关系，不替代权利核查。

## 练习与验收标准

选一个正在使用的生成工具，按四个问题写一封问询，并把答复整理成一张六项核验表。交付问询原文、答复快照、核验表和一项阻断决定。验收标准是：训练数据与时间范围有明确结论或标为待确认；过滤与退出机制有链接和日期；输入用途可关闭且记录了影响；商用范围含地区与渠道；条款快照保存了版本日期；至少一项因未知而被阻断。做到这些，你得到的是可追溯的采购判断，而不是一句"应该没问题"。
:::

::: en
Product pages describe training data as millions of tracks and licensed and public data. For a user this is not gossip but two practical questions: on what basis can output be used commercially, and will uploaded material be retained or used in another training round. Neither can be inferred from listening. Playing a song proves neither that it entered a training set nor that its rights holder consented. The evidence is written disclosure, a terms snapshot and the applicable legal boundary. This page is a procurement checklist, not legal advice; platform terms are not copyright ownership and not a guarantee of non-infringement, so confirm specifics with a lawyer.

## The problem: why ask about training data

How a model used material determines the basis for commercial work and whether your uploads are kept or reused. Neither is recoverable from sound. Audio playback cannot show that a track was in the training set or that anyone consented. Only written vendor disclosure, the terms you saved at the time and the applicable legal boundary can support a decision.

## Prerequisites and learning goals

You need to read the basic structure of terms and privacy policies, and to know that copyright, performers' rights and recording-producer rights are distinct layers. By the end you should be able to list data categories and date ranges; separate symbolic, audio and text rights; put four questions to a vendor in writing; and build a traceable procurement record.

## Mechanism: three layers, three kinds of rights

Training data has at least three layers. Scores and MIDI are symbolic, holding pitch, duration and velocity. Recordings are audio, carrying touch, breath and room, with performers and producers layered on top. Lyrics and metadata are text. The layers carry different rights and require consent from different people. A folk tune in symbolic form is often labelled traditional, but traditional is not a licence; it only means no known rights holder, while a collector, an arranger or a translator may each be a specific person. A model learns all layers together, so output cannot reveal provenance and you cannot work it back from a result.

| Layer | Content | What to check |
|---|---|---|
| Symbolic | Pitch, duration, velocity, lyric text | Composer, arranger, translator |
| Audio | Performance, breath, room, master | Performer, recording producer |
| Text | Lyrics, metadata, descriptions | Lyricist, database compiler |
| Platform | Terms, use and territory | Current vendor terms snapshot |

## Executable steps

1. Ask the vendor for data categories and date ranges; do not accept publicly available as an answer.
2. Ask whether filtering and an opt-out route exist, whether rights holders can request removal, and the processing time.
3. Ask whether your inputs are used for training, whether that can be switched off, and what breaks when it is.
4. Request a written statement of commercial licence scope, including your territory and distribution channels.
5. Put the purchase date, terms snapshot and reply emails in the project folder, keeping the version you agreed to.
6. For cross-border work, list data storage location, processing location and transfer path; do not assume rules are the same everywhere.
7. Mark any vendor without written answers as pending confirmation and do not release commercial work on that basis.
8. Consult a lawyer for specific rights questions; this checklist is not legal advice.

## Diagram: the rights checklist

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: one vendor inquiry

An ad team planned to use generated material commercially and sent four questions to the vendor. Only answers that could be put in a file counted as valid; verbal promises were logged as pending.

| Question | Answer summary | Record status | Action |
|---|---|---|---|
| Data categories and dates | Mixed audio and symbolic, no year range | Partial | Marked pending |
| Filtering and opt-out | Form exists, 30-day processing | Written | Link and date saved |
| Inputs used for training | Default on, can be disabled | Written | Disabled for the project |
| Commercial scope | Global online placement | Written | Entered on purchase order |
| Performer consent for recordings | Not stated | Unknown | Blocked that material |

The tool was usable for the project, but material with unclear performer consent was isolated pending written answers. The team did not treat platform permission as proof of copyright. See [attribution and disclosure](../attribution-and-disclosure/).

## Failure cases and troubleshooting

- Licensed and public data taken as full disclosure: ask for categories and date ranges and mark pending if absent.
- Inferring training data from output: listening cannot establish provenance; switch to written material.
- Traditional treated as a licence: it only means no known holder; collection and arrangement can still involve real people.
- Verbal promises left untraced: put every answer in email or a file with a snapshot; chat is not a record.
- Disabling training breaks features without a note: list the affected features before deciding.
- Platform terms taken as non-infringement: they govern your relationship with the platform and do not replace rights checks.

## Exercise and acceptance criteria

Pick a generation tool you use, write an inquiry with the four questions and organise the answers into a six-item checklist. Submit the inquiry, answer snapshots, checklist and one blocking decision. Pass when categories and dates have a clear result or are marked pending; filtering and opt-out have a link and date; input use can be disabled with impacts recorded; commercial scope includes territory and channels; the terms snapshot has a version date; and at least one item is blocked for being unknown. Then you have a traceable procurement judgement rather than a confident guess.
:::
