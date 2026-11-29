---
id: "tool-ai-audiobook"
site: "ai"
cat: "J"
title: "有声书工具"
title_en: "Audiobook Tools"
summary: "有声书的难点不在音色，而在几十万字的读音一致与章节交付。"
summary_en: "The hard part of an audiobook is not the voice but consistent pronunciation and clean chapter delivery."
level: "core"
tags: ["有声书", "旁白", "发音", "交付"]
tags_en: ["audiobook", "narration", "pronunciation", "delivery"]
alias: ["语音合成", "有声书制作", "长文本朗读"]
order: 259
links: ["[[glossary:loudness-normalization]]", "[[glossary:lufs]]", "[[glossary:music-copyright]]", "[[glossary:public-domain]]"]
tool_kind: "service"
tool_vendor: "ElevenLabs、Microsoft Azure AI Speech"
tool_form: "服务"
tool_platforms: ["浏览器", "macOS", "Windows"]
tool_price: "按量 + 订阅"
tool_jobs: ["有声书", "旁白", "本地化"]
tool_verified: "2026-11-29"
instances: []
sources:
  - https://www.w3.org/TR/speech-synthesis/
  - https://help.acx.com/s/article/what-are-the-acx-audio-submission-requirements
updated: "2026-11-28"
example_mode: "references"
example_basis: "有声书工具涉及发音标记、分章与平台准入，ACX 对未经授权的合成朗读另有限制；普通音频播放不能证明全文发音合格或具备投稿资格。"
---

::: zh
选中一个好听的声音，只是有声书最前面的一步。真正决定成败的是几十万字里同一个名字每次都读一样，以及几十个章节交出去格式一致。本页把平台要求标为官方声明（核验日 2026-11-29），把分块与词典的做法标为编辑实测，把适用范围标为编辑推断；价格、许可与条款都按当前版本核对，不写永久承诺。

## 问题：难点在读音一致与章节交付

一次贴进十万字，语音合成会截断、超时或从头重来。更隐蔽的问题是读音漂移：同一个人名在前三章读对，到第七章变成另一个音；同一组数字在对话里和旁白里读法不同。听众不会夸你声音好，只会因为一个名字读错而退出。章节层面还有首尾留白、响度与文件命名的不一致，连播时格外刺耳。本页只用可复现的样章流程与平台现行条款做证据，不用一段朗读试听来证明整本书合格。

## 读者前提与学习目标

前提：有一段可公开处理的样章文本、目标平台的准入要求入口，以及能试听与管理词典的工具。学完后你应能做到四件事：把长文本切成可重录的块；建立并维护发音词典；按章节清单交付；在批量制作前确认平台是否接受合成朗读。

## 机制：长文本分块与发音词典

按章或按场景切成一到三千字的块，每块单独生成、单独试听、单独重录；段落之间用停顿标记而不是空行，数字、单位与日期先写成要读出来的形式。角色对白与旁白分轨生成，后面才好调音量与语气。发音词典是成败点：人名、地名与品牌先列清单，按出现顺序建词条；多音字按上下文写；数字与符号写成口语；英文缩写逐条指定是逐字母还是连读；音标或近似拼写二选一，团队统一；词条区分大小写与词形变化，复数与所有格单独加。每改一次词典，抽三处回听，确认没有连带改坏别处。这些做法属编辑实测，不同引擎的标记语法要按当前文档核对。

## 可执行步骤

1. 查准入：先确认目标平台当前是否接受合成朗读；以平台现行条款为准，不沿用旧结论。
2. 建词典：列出人名、地名、品牌、缩写与多音字，按出现顺序写条目并统一拼写约定。
3. 切块：按章或场景切成一到三千字的块，数字、日期、单位写成口语形式。
4. 分轨：角色对白与旁白分开生成，便于分别调音量与语气。
5. 做样章：先做一章样带，定下词典、停顿与响度，再批量生产。
6. 逐章试听：每章听前三句与最后一句，专有名词逐个核对，词典改动后抽三处回听。
7. 交付对齐：每章一个文件，文件名带书号、章号与版本；首尾留白按接收平台要求设置。
8. 留证：保存未处理干声、词典版本、生成参数与授权范围，改稿时不必重生成整章。

## 图示：按任务找工具

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一章样带的制作

一本二十万字的书先做第一章约四千字，切成三个块。第一块含十二个专有名词，全部写入词典；其中“行长”按上下文写成“银行的行长”，避免读成行列的行。数字“2026 年 3 月 5 日”写成“二〇二六年三月五日”，英文缩写按条目指定逐字母读。生成后逐块试听，发现第二块把另一个地名读错，补词条后只重录该块。交付前把三块接成一章，按整体响度对齐，首尾各留平台要求的 room tone，文件名写成书号－章号－版本。全书连播时再抽查相邻章节的音量变化。官方声明方面，ACX 当前要求真人朗读，除非另获授权；达到其 RMS、峰值与底噪指标并不等于获准提交 AI 朗读，条款以投稿当日版本为准。

| 环节 | 记录 | 判定 |
|---|---|---|
| 切块 | 第一章 3 块，约 4 千字 | 可重录 |
| 词典 | 12 个专名＋多音字 | 通过 |
| 重录 | 第二块地名读错，补词条重录 | 已修正 |
| 交付 | 首尾留白按平台要求 | 通过 |
| 准入 | 平台条款核验日 2026-11-29 | 需复核 |

## 失败案例与排查

- 长文本被截断或从头重来：按章切成一到三千字的块，每块单独生成。
- 同一名字读音不一致：补词典条目，并统一音标或近似拼写约定，不要混用。
- 词典改动后别处变坏：每次改动抽三处回听，确认没有连带影响。
- 首尾字被切掉：按平台要求设置留白；ACX 建议保留 1–5 秒 room tone，不能直接套用半秒静音。
- 相邻章音量跳变：按整体响度对齐并连播抽查，不要只看单章峰值。
- 以为达标就能投稿：技术指标合格不等于平台准入，条款要单独核对。
- 克隆声音未获同意：必须拿到本人书面同意，公开发布按平台要求披露合成语音；参见[训练数据与同意](../training-data-and-consent/)。

## 练习与验收标准

取一章约三千字的文本，交付切块清单、发音词典、样章录音、章节交付检查表和平台准入核验记录。验收标准是：块大小在一到三千字且可单独重录；专名、多音字、数字与缩写都有条目；音标或近似拼写只用一个约定；首尾留白按接收平台要求，响度全书一致；元数据写全书名、章号、作者与朗读者；保留未处理干声；平台准入与声音授权标注核验日期且不写永久承诺。做到这些，批量制作才不会在第七章因为一个名字读错而返工。
:::

::: en
Choosing a pleasant voice is only the first step in an audiobook. Success depends on reading the same name the same way across hundreds of thousands of words and delivering dozens of chapters with consistent specs. This page labels platform requirements as official claims (verified 2026-10-31), the chunking and lexicon practices as editorial measurements, and scope judgements as editorial inferences. Prices, licences and terms are checked against current versions, with no permanent promises.

## The problem: consistency and chapter delivery

Paste a hundred thousand words at once and the engine truncates, times out or starts over. A subtler failure is pronunciation drift: a name is right in chapters one to three and wrong in chapter seven, and the same number reads differently in dialogue and narration. Listeners will not praise the voice; they will leave because one name was misread. Chapter-level inconsistency in head and tail spacing, loudness and filenames is equally jarring in continuous playback. This page uses a reproducible sample-chapter workflow and the platform's current terms as evidence, never a single audition as proof that a whole book is acceptable.

## Prerequisites and learning goals

You need a sample chapter you may process, the entry point to the receiving platform's requirements, and tools for auditioning and managing a lexicon. By the end you should be able to split long text into re-recordable chunks; build and maintain a pronunciation lexicon; deliver against a chapter checklist; and confirm before batch production whether the platform accepts synthetic narration.

## How it works: chunking and the lexicon

Cut by chapter or scene into blocks of one to three thousand characters, generating, auditioning and re-recording each on its own. Mark paragraph pauses instead of relying on blank lines, and spell out numbers, units and dates the way they should be read. Generate dialogue and narration as separate tracks so level and tone can be adjusted later. The lexicon decides the result: list names, places and brands first and add entries in order of appearance; write heteronyms by context; spell numbers and symbols as speech; specify for each abbreviation whether it is spelled out or read as a word; choose IPA or respelling and keep one convention; respect case and inflections with plurals and possessives added separately. After every change, spot-check three places for collateral damage. These are editorial measurements; marker syntax differs by engine and must be checked against current documentation.

## Executable steps

1. Check eligibility: confirm whether the receiving platform currently accepts synthetic narration; use its current terms, not an old conclusion.
2. Build the lexicon: list names, places, brands, abbreviations and heteronyms, writing entries in order of appearance with one spelling convention.
3. Chunk: cut by chapter or scene into one-to-three-thousand-character blocks, spelling out numbers, dates and units.
4. Split tracks: generate character dialogue and narration separately so level and tone can be tuned independently.
5. Make a sample: produce one chapter to settle the lexicon, pauses and loudness before batch work.
6. Audition each chapter: listen to the first and last three sentences and check proper nouns one by one; after a lexicon change, spot-check three places.
7. Align delivery: one file per chapter, named with book, chapter and version; set head and tail spacing to the platform's requirement.
8. Keep evidence: save the untreated dry master, lexicon versions, generation parameters and licence scope so revisions need not regenerate a whole chapter.

## Diagram: locate the task

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: one sample chapter

A two-hundred-thousand-word book starts with a sample chapter of about four thousand characters split into three blocks. The first block contains twelve proper nouns, all entered in the lexicon; the heteronym for a bank executive is written by context so it is not read as a row of something. “March 5, 2026” is spelled out as speech, and every abbreviation is marked letter-by-letter or as a word. Auditioning block by block reveals a misread place name in block two; after adding an entry, only that block is regenerated. The three blocks are then joined, matched by integrated loudness, given the platform's required room tone at head and tail, and named with book, chapter and version. Continuous playback of the book includes spot checks of adjacent chapters. On the official side, ACX currently requires human narration unless otherwise authorised; meeting its RMS, peak and noise-floor limits does not establish permission to submit AI narration, and terms follow the version in force on the submission date.

| Stage | Record | Verdict |
|---|---|---|
| Chunking | Chapter one, 3 blocks, ~4k characters | Re-recordable |
| Lexicon | 12 names plus heteronyms | Pass |
| Re-record | Place name wrong in block two | Corrected |
| Delivery | Head and tail spacing per platform | Pass |
| Eligibility | Terms verified 2026-10-31 | Recheck needed |

## Failure cases and troubleshooting

- Long text is truncated or restarted: cut by chapter into one-to-three-thousand-character blocks and generate each separately.
- A name is read inconsistently: add a lexicon entry and keep one convention for IPA or respelling.
- A lexicon change breaks other passages: spot-check three places after every change.
- First or last words are clipped: set spacing to the platform's requirement; ACX recommends 1–5 seconds of room tone, and half a second of silence is not a universal specification.
- Adjacent chapters jump in level: match integrated loudness and check in continuous playback, not by single-chapter peaks.
- Passing technical limits is treated as permission: technical compliance and platform eligibility are separate checks.
- A cloned voice has no consent: obtain written consent from the person and disclose synthetic speech where the platform requires it; see [training data and consent](../training-data-and-consent/).

## Exercise and acceptance criteria

Take a chapter of about three thousand characters and submit a chunk list, a pronunciation lexicon, a sample recording, a chapter delivery checklist and a platform-eligibility verification record. Pass when chunks are one to three thousand characters and re-recordable; names, heteronyms, numbers and abbreviations all have entries; one spelling convention is used; head and tail spacing follows the receiving platform and loudness is consistent book-wide; metadata carries book, chapter, author and narrator; an untreated dry master is kept; and eligibility and voice authorisation carry verification dates with no permanent promises. Then batch production cannot be derailed in chapter seven by a single misread name.
:::
