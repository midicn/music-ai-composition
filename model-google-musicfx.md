---
id: "model-google-musicfx"
site: "ai"
cat: "I"
title: "Google MusicFX / Lyria 系"
title_en: "Google MusicFX / Lyria"
summary: "按具体入口与 Lyria 版本核对人声、时长和导出。"
summary_en: "Distinguish early MusicFX from current Lyria versions when checking vocals, length and controls."
level: "core"
tags: ["模型档案", "音乐生成", "Lyria", "版本选型"]
tags_en: ["model profile", "music generation", "Lyria", "version selection"]
alias: ["MusicFX", "Lyria", "Google 音乐生成"]
order: 6
model_vendor: "Google"
model_form: "网页或接口（依具体产品）"
model_input: ["文本（其他输入依入口核对）"]
model_output: ["音频"]
model_licence: "商用与再分发范围随产品与云服务条款变化，需逐项核对"
model_verified: "2026-11-03"
links: ["[[glossary:timbre]]", "[[instrument:violin]]", "[[period:contemporary]]"]
instances: []
sources:
  - https://deepmind.google/models/lyria/
  - https://deepmind.google/models/model-cards/lyria-3/
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页介绍 Google 音乐生成研究与服务，证据来自官方模型页、模型卡与可复算的试用记录；普通 MIDI 不是相关模型输出，不能证明当前人声、长度或控制功能，故用核对表与自绘图而非曲目试听。"
---

::: zh
早期 MusicFX 入口与现行 Lyria 模型不能共用一组规格。Google 当前官方页面介绍 Lyria 3.5，并列出人声、音乐表现与可变歌曲长度；Lyria 3 另有独立模型卡。这些说明属于相应版本，不能据此认定旧 MusicFX 界面已获得全部新功能。本页只做可核查的对照，不把任何现成 MIDI 当模型输出。

## 读者前提与学习目标

前提：你能写一份固定需求的音乐 Brief，知道自己的账号能进哪个入口，并能保存候选的原文件与标识。学完你应能做到四件事：写全产品入口、模型版本与日期；按任务逐项核对能力；换版本时另起一轮记录；判断导出的文件能否交给剪辑师或混音师。

## 定位与版本边界

【官方声明】当前官方页面介绍 Lyria 3.5，列出人声、音乐表现与可变歌曲长度；Lyria 3 另有独立模型卡。【编辑推断】这些说明只属于相应版本，旧 MusicFX 界面是否具备新功能，必须在实际入口核对，不能从另一个 Google 产品推定。查资料和记录测试时写全产品入口、模型版本及日期，仅写 Google 音乐生成不足以复现一次测试。

| 需要完成的任务 | 在实际入口检查 | 记录什么 |
|---|---|---|
| 带人声的歌曲 | 歌词输入、目标语种及逐句修改 | 实际咬字与段落时间点 |
| 器乐与画面铺底 | 可选长度、结尾与循环方式 | 按当前画面调整的结果 |
| 接回 DAW | 导出格式、实际起点、尾音、分轨 | 对方能否完成后续工作 |
| 自动化调用 | 对应接口、账号与地区范围、配额 | 返回方式与限流表现 |

## 输入与产出

输入随入口不同：文本描述、歌词或其他条件以实际入口为准；输出是音频。不要把风格描述当成对速度、调性或和声的精确控制。若入口提供专门参数，记录实际值；若只接受文字，把要求写进 [音乐 Brief 模板](../music-brief-template/) 再测量生成结果是否满足。商用、发布与再分发按所用产品条款核对，不从另一个 Google 产品推定。

## 可执行步骤

1. 写固定 Brief：用途、受众、时长、结构、声音、输入、交付和验收八项写清，然后冻结需求。
2. 记录入口：写全产品名称、模型版本、账号地区与核验日期，不写笼统的 Google 音乐生成。
3. 生成多条：同一 Brief 保留候选的原文件与标识，不覆盖、不重命名成最终稿。
4. 逐项核对：按上表检查结构、人声、画面节点和可修改范围，记具体时间点。
5. 分离版本：换产品入口或模型版本时另起一轮，避免把版本差异当成提示词效果。
6. 离线复听：在脱离生成页面的位置重新打开导出文件，再判断能否交给剪辑或混音环节。

## 图示：三条路线怎么选

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一次可比较的试用

给一个虚构的三十秒产品短片写一份固定 Brief：器乐铺底、前两秒钩子、口播避让、品牌落点。在同一入口用同一 Brief 生成三条，记录原文件与标识。A 在口播段仍有旋律冲突；B 的长度刚好、结尾干净，可用；C 的情绪接近但起点偏晚，需手动裁切。把入口换成另一模型版本后另起一轮，不把 B 与新版结果混为一次提示词对比。最后在 DAW 里重开 B，确认剪辑师能完成后续工作。

| 候选 | 入口与版本 | 结果 | 判定 |
|---|---|---|---|
| A | 入口一，Lyria 3.5 | 口播段旋律冲突 | 丢弃 |
| B | 入口一，Lyria 3.5 | 长度合适，结尾干净 | 留用 |
| C | 入口一，Lyria 3.5 | 起点偏晚 | 需裁切 |
| D | 入口二，另一版本 | 另起一轮 | 不混比 |

## 失败案例与排查

- 把旧 MusicFX 的功能按 Lyria 3.5 模型卡理解：写全入口与版本，重新在实际入口核对，不从别的 Google 产品推定。
- 风格描述被当成速度、调性或和声控制：只把它当风格条件；需要精确控制就找专门参数或有输入能力的模型。
- 换版本后以为提示词变差：另起一轮记录，版本差异与提示词差异分开。
- 导出文件在生成页里正常、到 DAW 里起点或尾音不对：离线复听并记时间点，必要时手动裁切。
- 商用或再分发被默认允许：按所用产品条款逐项核对，平台许可不等于著作权，也不等于不侵权。
- 别人账号没有相同功能：记录账号地区与可用范围，不把一次试用当成普遍可用。

## 练习与验收标准

选一个虚构的十五秒短片，写一份固定 Brief，在同一入口生成三条并另起一轮换版本再生成一条。交付 Brief、四条原文件与标识、一张逐项核对表和一段结论。验收标准是：入口、版本、账号地区与日期写全；三条同轮只改生成随机性；换版本单独建轮；每条都有具体时间点；导出文件已在 DAW 中重开；商用与再分发按当前产品条款记录；价格、许可与隐私状态写明核验日 2026-11-28，不作永久承诺。做到这些，你得到的才是可复现的试用记录，而不是版本混比后的印象。

## 版本、许可与替代

证据口径：官方声明只取官方模型页与模型卡的当前文字，编辑推断只给使用建议，本页不声称已对当前版本做实测；价格、许可与隐私状态核验日 2026-11-28。商用与再分发范围随产品与云服务条款变化，逐项核对，不从另一个产品推定；平台许可不等于著作权，也不等于不侵权。替代与比较可参考 [模型卡怎么读](../model-cards/) 和 [按任务选工具](../choosing-a-tool/)；需要更像草稿机的整曲可看 [DiffRhythm](../model-diffrhythm/)。
:::

::: en
Early MusicFX entries and current Lyria models should not share one undifferentiated specification. Google's current official page presents Lyria 3.5 with vocals, musicality and variable song lengths; Lyria 3 also has its own model card. These descriptions belong to the respective versions and do not establish that an older MusicFX interface has every newer feature. This page offers checkable comparisons and never treats existing MIDI as model output.

## Prerequisites and learning goals

You need to write a fixed music brief, know which entry your account can reach and be able to keep original candidate files with identifiers. By the end you should be able to record the product entry, model version and date in full; check capabilities task by task; start a new round when changing versions; and judge whether exports can be handed to an editor or mixer.

## Position and version boundary

[Official statement] The current official page presents Lyria 3.5 with vocals, musicality and variable song lengths; Lyria 3 has a separate model card. [Editorial inference] Those statements belong only to their versions, so whether an older MusicFX interface has new features must be checked in the actual entry and cannot be inferred from another Google product. Record the product entry, model version and date when reading documentation or testing; Google music generation alone cannot reproduce a test.

| Task | Check in the actual entry | Record |
|---|---|---|
| Songs with vocals | Lyric input, target language and line editing | Real diction and section time points |
| Instrumental beds for picture | Duration choices, endings, looping | Adjustment to the current edit |
| DAW handoff | Export format, actual start, tails, stems | Whether the recipient can continue |
| Automated calls | Endpoint, account and region, quotas | Response format and rate limits |

## Input and output

Input varies by entry: text descriptions, lyrics or other conditions follow the actual interface, and output is audio. A style description is not precise tempo, key or harmony control. Record dedicated parameter values where available; when the entry only accepts text, put the requirement into the [music brief template](../music-brief-template/) and measure whether the output meets it. Check commercial use, publication and redistribution under the selected product terms rather than inferring them from another Google product.

## Executable steps

1. Write a fixed brief covering purpose, audience, duration, structure, sound, inputs, delivery and acceptance, then freeze it.
2. Record the entry: product name, model version, account region and verification date, not a vague Google music generation label.
3. Generate several candidates: keep original files and identifiers for the same brief, without overwriting or renaming them as finals.
4. Check item by item: use the table above for structure, vocals, picture events and editing scope, noting specific time positions.
5. Separate versions: start a new round when changing entry or model version so version differences are not mistaken for prompt effects.
6. Reopen offline: open exports outside the generation page before judging whether editing or mixing can continue.

## Diagram: choosing a route

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: one comparable trial

Write one fixed brief for a fictional thirty-second product film: instrumental bed, a hook in the first two seconds, space for narration and a brand hit. Generate three candidates in one entry from the same brief, keeping originals and identifiers. A still has melody under narration; B has the right length and a clean ending, so it is usable; C is close in mood but starts late and needs a manual cut. After switching to another model version, start a separate round rather than mixing B with the new result into one prompt comparison. Finally reopen B in a DAW and confirm an editor can continue.

| Candidate | Entry and version | Result | Verdict |
|---|---|---|---|
| A | Entry one, Lyria 3.5 | Melody under narration | Discard |
| B | Entry one, Lyria 3.5 | Right length, clean ending | Keep |
| C | Entry one, Lyria 3.5 | Starts late | Needs cut |
| D | Entry two, another version | Separate round | Not compared |

## Failure cases and troubleshooting

- Old MusicFX features are read through the Lyria 3.5 model card: write the entry and version in full, recheck in the actual interface and infer nothing from another Google product.
- A style description is treated as tempo, key or harmony control: use it only as a style condition; find dedicated parameters or a model with explicit inputs for precise control.
- A version change looks like worse prompting: start a separate round and keep version and prompt differences apart.
- An export plays in the generation page but starts or ends wrongly in a DAW: reopen offline, note time points and cut manually if needed.
- Commercial use or redistribution is assumed: check the selected product terms item by item; a platform licence is not copyright ownership and not a guarantee of non-infringement.
- Another account lacks the feature: record account region and availability; one trial is not universal access.

## Exercise and acceptance criteria

Take a fictional fifteen-second short film, write one fixed brief, generate three candidates in one entry and one more after changing version. Submit the brief, four originals with identifiers, a check table and a conclusion. Pass when entry, version, account region and date are written in full; the three same-round candidates differ only in generation randomness; the version change is a separate round; every candidate has concrete time points; exports were reopened in a DAW; commercial use and redistribution follow current product terms; and price, licence and privacy states carry the verification date 2026-11-28 with no permanent promise. Then you have a reproducible trial record, not an impression built from mixed versions.

## Version, licence and alternatives

Evidence key: official statements here are limited to current official model pages and cards, editorial inferences are advice only, and no fresh hands-on test of the current version is claimed; price, licence and privacy states were verified on 2026-11-28. Commercial and redistribution scope changes with product and cloud terms, so check item by item and infer nothing from another product; a platform licence is not copyright ownership and not a guarantee of non-infringement. For route comparison see [how to read a model card](../model-cards/) and [choose by task](../choosing-a-tool/); for a faster sketch-style full song see [DiffRhythm](../model-diffrhythm/).
:::
