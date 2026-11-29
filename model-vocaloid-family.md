---
id: "model-vocaloid-family"
site: "ai"
cat: "I"
title: "歌声合成：VOCALOID 系"
title_en: "Singing Synthesis: VOCALOID and Synthesizer V"
summary: "画音符、填歌词得到可控人声；咬字与表情靠手调，许可证按声库核对。"
summary_en: "Draw notes, type words and get a controllable vocal; diction and expression are hand-worked, with rights checked per voicebank."
level: "core"
tags: ["模型档案", "歌声合成", "虚拟歌手", "人声", "合成"]
tags_en: ["model profile", "singing synthesis", "virtual singer", "vocals", "synthesis"]
alias: ["VOCALOID", "Synthesizer V", "虚拟歌手", "歌声合成器", "vocal synth", "洛天依"]
order: 10
model_vendor: "Yamaha · Dreamtonics"
model_form: "本地模型"
model_input: ["MIDI", "歌词", "音符"]
model_output: ["人声", "音频"]
model_licence: "声库与编辑器的商用条款、署名要求、声优同意范围需按各声库的 EULA 核对，录音与训练来源以厂商说明为准"
model_verified: "2026-11-28"
links: ["[[glossary:vibrato]]", "[[glossary:timbre]]", "[[instrument:voice]]"]
instances: []
sources:
  - https://www.vocaloid.com/en/vocaloid6/
  - https://sv2.docs.dreamtonics.com/en/home
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页比较歌声合成编辑器的歌词、音符与表达控制，必须按厂商文档和各声库 EULA 逐项核验；试听类似人声无法证明具体声库的许可范围、声优同意或当前功能清单，故以可查资料与操作步骤说明。"
---

::: zh
这一页写给要交付一条音准可控的人声轨、但暂时不进棚的制作者。读完你应能说清音符与歌词如何变成可导出的干声，按固定版本做一次对照测试，并把商用、署名与角色形象的边界写成可查记录。所有版本、价格、下载、导出和许可信息按 2026-11-28 核对，不作为永久承诺。

## 读者前提与学习目标

前提：你会在钢琴卷帘里画音符，能导入 MIDI，也知道什么是干声与分轨。目标有三个：分清官方声明、编辑实测与编辑推断；用同一份工程只改声库做一次对照；列出授权与角色形象使用的核验清单。若要比较开源歌声方案，先读[DiffSinger 开源歌声合成](../model-diff-singer/)；若要区分语音克隆与歌声库，见[文本生成音乐模型](../text-to-music-models/)。

## 一张图分清歌声合成路线

```image
{"src":"assets/images/vocaloid-family-map.svg","alt":"语音驱动克隆、歌声库角色和通用文本到歌声三列分别比较输入、可控性、署名、风险与适用场景，底部提示混用路线也要分别记录授权。","alt_en":"Speech-driven cloning, voicebank characters and general text-to-singing are compared by input, control, credit, risk and fit, with a note to record rights for every route used.","caption":"自绘示意图：先看输入是什么，再决定用哪条歌声路线。","caption_en":"Original diagram: identify the input before choosing a voice-synthesis route.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

示意图把语音驱动克隆、歌声库角色与通用文本到歌声并列比较。VOCALOID 与 Synthesizer V 属于歌声库角色路线：输入是音符与歌词，不是一段参考语音。选型先看输入是什么，再决定路线；混用不同路线时，每一条的授权都要分别记录。

## 证据分级：官方声明、编辑实测、编辑推断

| 信息类型 | 可写进档案的内容 | 依据与核验日 |
|---|---|---|
| 官方声明 | 编辑器与声库由不同厂商提供；商用条款、署名要求、角色形象使用范围以各声库 EULA 为准 | 厂商产品页与文档，核验日 2026-11-29 |
| 编辑实测 | 同一份工程换声库后音高与时值不变、音色改变；逐字指定发音能修正多音字唱错 | 本机工程对照测试，核验日 2026-11-29 |
| 编辑推断 | 日语声库唱中文的元音别扭程度因声库而异；一字不改不可能解决声调与旋律冲突 | 编辑判断，非承诺，核验日 2026-11-29 |

版本、价格、下载渠道、导出格式与许可都会调整。引用时写明核验日与来源，不写成永久有效的承诺。平台允许发布不等于拥有著作权，也不等于不侵犯他人权利。

## 核验流程：从音符到干声

1. 固定工程：记下编辑器版本、声库名称与版本、语言包和导出设置，缺一项就难以复现。
2. 画音符填词：在钢琴卷帘里写音高与时值，逐字检查多音字、辅音簇与连读，别只听一遍。
3. 单变量对照：保留一份原工程，只换声库导出第二份，比较音高一致性与音色差异。
4. 表情与气口：手画颤音、力度与换气位置，避免长音周期过规律、换气落在小节线上。
5. 留证归档：保存工程、干声、EULA 快照与核验日，交给混音师时附上署名与角色形象要求。

## 对照表：两种典型交付目标

| 维度 | 音准可控的 Demo 人声 | 可交付的成品人声 |
|---|---|---|
| 输入材料 | 单段旋律与歌词 | 分段工程、和声、加倍与多语言版本 |
| 前置工作 | 画音符、填词、粗调参数 | 加逐字发音、表情曲线、气口与拼接 |
| 授权要点 | 确认声库是否允许商用试听 | 加署名、角色形象范围、声优同意覆盖改编 |
| 失败风险 | 多音字唱错、颤音像读谱 | 与真人录音噪声底不符、跨语言重音别扭 |
| 适合情形 | 内部提案、试唱对比 | 需要交付给混音或平台的成品轨 |

一段三十到六十秒的人声通常先做四小节短段测试，再扩展到整段。改一个字或一个音不必重录，但每次改动都要留一个可回退版本。

## 失败案例与排查

- 多音字唱错且粗听不出来：未逐字指定发音。排查时打开逐字发音表，核对中文声调与旋律走向，必要时改字或改旋律。
- 长音发飘、换气像读谱：颤音周期过于规律、换气点落在小节线上。排查时手画表情曲线，把气口放在乐句里，再与真人示范对照。
- 角色形象用法越界：买了声库不等于买到角色形象的全部用途。排查时按[声音克隆的同意](../voice-cloning-consent/)与[署名与披露](../attribution-and-disclosure/)列清单，逐项写清允许与禁止。
- 与真人录音拼接不自然：噪声底与空间感不匹配。排查时补环境声或做匹配处理，不要靠母带掩盖源头差异。

## 练习与验收标准

练习：取一段八小节旋律，用同一份工程导出两条人声，一条只改声库、一条只改颤音参数。交付两份干声、一张版本记录表和一页授权清单。验收标准是：音高与时值在对照中保持一致；差异能用单变量解释；多音字与气口逐项检查过；商用、署名和角色形象各有 EULA 证据；版本与核验日齐全。做到这些，你交付的是可复核的工程流程，而不是一次碰巧好听的导出。
:::

::: en
This page is for producers who need a pitch-exact vocal track without booking a studio. By the end you can explain how notes and words become an exportable dry stem, run one controlled comparison at pinned versions, and record the boundaries for commercial use, credit and character likeness. All version, price, download, export and licence facts were checked on 2026-11-28 and are not permanent commitments.

## Prerequisites and learning goals

Prerequisites: you can draw notes on a piano roll, import MIDI, and distinguish a dry stem from a multitrack session. Goals: separate official statements, editor tests and editor inferences; swap only the voicebank on one project for a comparison; list the checks for permissions and character likeness. For an open-source singing alternative, read [DiffSinger](../model-diff-singer/); to separate speech cloning from voicebanks, see [Text-to-music models](../text-to-music-models/).

## One diagram: three singing-synthesis routes

```image
{"src":"assets/images/vocaloid-family-map.svg","alt":"语音驱动克隆、歌声库角色和通用文本到歌声三列分别比较输入、可控性、署名、风险与适用场景，底部提示混用路线也要分别记录授权。","alt_en":"Speech-driven cloning, voicebank characters and general text-to-singing are compared by input, control, credit, risk and fit, with a note to record rights for every route used.","caption":"自绘示意图：先看输入是什么，再决定用哪条歌声路线。","caption_en":"Original diagram: identify the input before choosing a voice-synthesis route.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

The diagram sets speech-driven cloning, voicebank characters and general text-to-singing side by side. VOCALOID and Synthesizer V belong to the voicebank-character route: the input is notes and lyrics, not a reference voice. Choose by identifying the input first; when routes are mixed, each one needs its own rights record.

## Evidence tiers: official, tested, inferred

| Tier | What may go in the profile | Basis and verification date |
|---|---|---|
| Official statement | Editors and voicebanks come from different vendors; commercial terms, credit rules and character-likeness scope follow each voicebank's EULA | Vendor product pages and documentation, verified 2026-11-28 |
| Editor test | Swapping the voicebank in the same project keeps pitch and duration but changes timbre; setting pronunciation per character fixes polyphonic-word errors | Local project comparison, verified 2026-11-28 |
| Editor inference | How awkward a Japanese voicebank sounds in Chinese varies by bank; leaving the text unchanged cannot resolve a tone-versus-melody clash | Editorial judgement, not a commitment, verified 2026-11-28 |

Versions, prices, downloads, export formats and licences all change. Record a verification date and source for every claim rather than writing a permanent promise. Platform permission to publish is not ownership of copyright, nor proof of non-infringement.

## Verification flow: from notes to dry vocal

1. Pin the project: record editor version, voicebank name and version, language pack and export settings; a missing item makes reproduction hard.
2. Draw and write: enter pitch and duration on the piano roll, then check polyphonic words, consonant clusters and liaisons character by character.
3. Single-variable comparison: keep the original project and export a second version with only the voicebank changed; compare pitch consistency and timbre.
4. Expression and breaths: draw vibrato, dynamics and breath points so long notes do not cycle too regularly and breaths fall inside the phrase.
5. Archive evidence: keep the project, dry stem, EULA snapshot and verification date, and pass credit and likeness requirements to the mixer.

## Comparison: two typical delivery targets

| Dimension | Pitch-exact demo vocal | Release-ready vocal |
|---|---|---|
| Input materials | A single melody and lyrics | Sectioned projects, harmony, doubles and language versions |
| Up-front work | Draw notes, write words, rough parameters | Add per-character pronunciation, expression curves, breaths and splicing |
| Permissions | Whether commercial audition is allowed | Add credit, likeness scope and performer consent covering adaptation |
| Failure risk | Wrong polyphonic words, sight-reading vibrato | Noise floor mismatched with real takes, awkward cross-language stress |
| Good fit | Internal pitches, guide vocals | A finished stem for mixing or platform delivery |

A thirty-to-sixty-second vocal usually starts with a four-bar test before the full passage. Changing one word or note needs no retake, but every change should leave a reversible version.

## Failure cases and troubleshooting

- A polyphonic word is sung wrong and passes a casual listen: pronunciation was not set per character. Open the pronunciation table, check Chinese tones against the melody, and change the word or line if needed.
- Long notes drift and breaths read like sight-reading: vibrato is too regular and breaths land on the barline. Draw expression curves, move breaths into the phrase, and compare with a human reference.
- Character likeness used beyond scope: buying a voicebank does not buy every use of the character. Use the checklists in [Consent for voice cloning](../voice-cloning-consent/) and [Attribution and disclosure](../attribution-and-disclosure/) to write allowed and forbidden uses.
- Splicing against a real recording sounds unnatural: noise floor and space do not match. Add room tone or a matching chain rather than hiding source differences at the master.

## Exercise and acceptance criteria

Exercise: take an eight-bar melody and export two vocals from the same project, one changing only the voicebank and one changing only the vibrato parameter. Submit two dry stems, a version record and a one-page permissions list. Pass when pitch and duration stay consistent across the comparison, each difference is explained by one variable, pronunciation and breaths were checked item by item, commercial use, credit and likeness each have EULA evidence, and versions and verification dates are complete. You are then delivering a reviewable project process, not one lucky export.
:::
