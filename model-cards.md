---
id: "model-cards"
site: "ai"
cat: "G"
title: "模型卡怎么读"
title_en: "Reading a Model Card"
summary: "先看限制与训练数据，再看分数是谁评的"
summary_en: "Read the limitations and training data before the scores"
level: "core"
tags: ["模型卡", "训练数据", "评测口径", "能力边界"]
tags_en: ["model cards", "training data", "evaluation", "limitations"]
alias: ["模型卡", "model card", "模型说明"]
order: 160
links: ["[[glossary:timbre]]", "[[glossary:midi-protocol]]", "[[instrument:voice]]"]
instances: []
sources:
  - https://arxiv.org/abs/1810.03993
  - https://arxiv.org/abs/1803.09010
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页介绍模型卡与数据说明的阅读方式，需核对研究原文对用途、数据与局限的定义；固定曲目试听或浏览器合成音不能验证训练信息、许可或评测口径，因此以可核查论文、字段清单与自绘图为依据。"
---

::: zh
两张模型卡，一张写综合评测第一，另一张写中文长句容易漂、超过三分钟结构会散。后者更能帮你决定要不要用。模型卡的价值不在排名，而在它敢写出哪些输入会坏。

## 一张卡最有用的部分

先读限制与训练数据，再读分数。排名告诉你它在谁的测试里赢了，限制告诉你它在什么条件下会坏。一个不写限制的模型卡，参考价值低于一张写清失败条件的卡。本页不用曲目试听或合成音作证据：固定播放无法验证某模型的训练信息、许可或评测口径；依据只取研究原文、可核查字段清单、操作步骤与自绘图。

## 读者前提与学习目标

前提：你能访问候选工具的模型卡或数据说明，并有一小批自己的素材可用于复核。学完后你应能做到：从卡里找出训练数据构成与限制条件；分辨内部听测、众包偏好与盲听 AB 三种评测口径；把平台许可、著作权与不侵权三件事分开；写出一份自己的小基准。

## 四个字段，四种追问

| 字段 | 卡上常见写法 | 要追问的 |
|---|---|---|
| 训练数据 | 公开音频与授权曲库 | 覆盖哪些语种、年代、录音类型；有没有退出机制 |
| 限制 | 可能产生伪影 | 哪种编制、多长、什么人声会坏 |
| 评测 | 主观评分四点二 | 谁评的、几人、是否盲听、参考是什么 |
| 许可 | 可商用、需署名 | 权重、输出、训练三件事分别怎么规定 |

训练数据那一行最容易被一句数百万首带过。要问的是构成，不是数量：里面有没有你需要的语言与传统，录音多还是 MIDI 多，人声占多少。限制那一行也一样，写可能有伪影等于没写，写超过两分钟的器乐会重复才有用。许可那一行要分清权重、输出和训练用途，三者常被混成一句可商用。

## 图示：权利核验清单

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 评测数字的三种口径与具体案例

同一句优于上一代，可能来自内部听测、众包偏好或盲听 AB。内部听测样本小；众包偏好测的是第一印象；盲听 AB 只回答两个片段里更喜欢哪个。三种都不能直接推到你手上的任务。具体做法是：先找评测集，看用什么素材、多长、有没有覆盖你的语言与编制；再用五到十条自己的素材做复核，固定提示、固定种子、固定听辨人，记录坏在哪。例如某卡写主观评分四点二，却没有写语种；你手上是中文长句，那就把这条分数当作空白，只用自己的样本判断。

| 口径 | 它能回答 | 它不能回答 |
|---|---|---|
| 内部听测 | 小样本下的团队偏好 | 跨语言、跨编制的泛化 |
| 众包偏好 | 第一印象 | 长时间细听的可用性 |
| 盲听 AB | 两个片段更喜欢哪个 | 绝对质量与失败原因 |

## 模型卡管不到的地方

未评估不是缺陷，是提示。模型卡是筛选器，不是验收单；它帮你排除明显不合适的模型，剩下的必须用自己的材料试。读完卡再试听，顺序反了，耳朵会替分数找理由。卡片也不会替你回答权利问题：平台许可不等于拥有著作权，更不等于不侵权；遇到争议请咨询专业人士，本页不提供法律保证。

## 权利与许可怎么看

按六项核验：用途、素材来源、声音同意、模型条款、署名披露、地域与期限。任一项未知就进待确认，任一项为否就阻断交付，不要靠推测跳过。把每项结论与查证日期写进记录，条款变化后重新核对；不要写永久承诺。交付说明里写清工具名称、版本与当时条款，参考[署名与披露](../attribution-and-disclosure/)。

## 练习与验收标准

选两个候选模型，读完各自的模型卡后做一份对照表，并用五到十条自己的素材做小基准，交付表格、失败记录和一份选用结论。验收标准是：训练数据追问到构成而不是数量；限制写到具体编制、长度与人声；评测口径标明是谁评的、几人、参考是什么；六项权利核验逐项有结论或待确认标记；未评估项没有被当成缺陷或保证；平台许可、著作权与不侵权三者分开写；结论只针对自己的素材成立。做到这些，模型卡才是筛选器而不是广告。
:::

::: en
Two model cards: one says it ranks first on an overall benchmark, the other says long Chinese sentences drift and structure collapses past three minutes. The second one helps you decide. A model card earns its keep by naming the inputs that break, not by winning a table.

## The most useful part of a card

Read limitations and training data before scores. A ranking tells you whose test it won; limitations tell you under what conditions it fails. A card that names no limits is less useful than one that spells out failure conditions. This page uses no track audition or synthetic sound as evidence: fixed playback cannot verify a model's training information, licence or evaluation basis. The evidence is limited to the research papers, checkable field lists, reproducible steps and an original diagram.

## Prerequisites and learning goals

You need access to candidate model cards or dataset documentation and a small set of your own material for verification. By the end you should be able to find training-data composition and limitations in a card; distinguish internal listening panels, crowd preference and blind AB; separate platform permission, copyright ownership and non-infringement; and write a small benchmark of your own.

## Four fields, four follow-up questions

| Field | Usual wording | What to ask |
|---|---|---|
| Training data | Public audio and licensed catalogues | Which languages, eras and recording types; is there an opt-out route |
| Limitations | May contain artefacts | Which ensemble, what length, which vocal style fails |
| Evaluation | Subjective score of 4.2 | Who rated, how many, was it blind, against what reference |
| Licence | Commercial use, credit required | What is said separately about weights, outputs and training |

The training-data row is usually dispatched with millions of tracks. Ask about composition instead of count: does it include the languages and traditions you need, is it mostly recordings or MIDI, how much of it is voice. The limitations row has the same problem: may contain artefacts says nothing, while instrumental pieces over two minutes start repeating is useful. The licence row must be split into weights, outputs and training uses, which are often collapsed into one phrase about commercial use.

## Diagram: the rights checklist

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Three kinds of evaluation numbers: a worked case

The same claim of beating the previous version can come from an internal listening panel, a crowd preference test or a blind AB. An internal panel is small, a crowd test measures first impressions, and blind AB only says which of two clips someone preferred. None transfers directly to your task. Find the evaluation set first: which material, what length, does it cover your language and ensemble. Then verify with five to ten of your own pieces, fixing prompts, seeds and listener, and write down how each fails. For example, a card may claim a subjective score of 4.2 without naming any language; if your work is long Chinese sentences, treat that score as blank information and judge only from your own samples.

| Basis | What it answers | What it cannot answer |
|---|---|---|
| Internal panel | Team preference in a small sample | Generalisation across languages and ensembles |
| Crowd preference | First impressions | Usability under long, attentive listening |
| Blind AB | Which of two clips was preferred | Absolute quality or failure causes |

## Where the model card stops

Not evaluated is a prompt, not a defect. A model card is a filter, not an acceptance test: it removes clearly unsuitable models, and the rest must be tried on your own material. Listen after reading the card, not before, or your ears will start arguing for the score. The card also cannot answer rights questions: platform permission is not copyright ownership and is no guarantee of non-infringement. Refer disputes to a qualified professional; this page offers no legal assurance.

## Reading rights and licence claims

Check six items: use, material source, voice consent, model terms, credit and disclosure, and territory and duration. Any unknown goes to a waiting list and any no blocks release; do not skip an item by guessing. Record each conclusion with its verification date and recheck when terms change; make no permanent promises. In delivery notes, state the tool name, version and applicable terms; see [attribution and disclosure](../attribution-and-disclosure/).

## Exercise and acceptance criteria

Choose two candidate models, write a comparison table after reading their cards, then run a small benchmark on five to ten of your own pieces. Submit the table, a failure record and a selection conclusion. Pass when training data is examined for composition rather than count; limitations name specific ensembles, lengths and vocal styles; evaluation basis states who rated, how many and against what reference; all six rights checks have a conclusion or an unconfirmed marker; unevaluated items are not treated as defects or guarantees; platform permission, copyright ownership and non-infringement are written separately; and the conclusion applies only to your own material. Then the model card is a filter rather than an advertisement.
:::
