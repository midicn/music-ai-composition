---
id: "text-to-music-models"
site: "ai"
cat: "A"
title: "文本生成音乐模型"
title_en: "Text-to-Music Models"
summary: "一句话生成音频靠概率采样加人工筛选；先分路线，再核对版本与权利。"
summary_en: "A sentence becomes audio through probabilistic sampling and human selection; choose a route first, then verify versions and rights."
level: "core"
tags: ["文本生成", "生成模型", "采样", "AI"]
tags_en: ["text to music", "generative model", "sampling", "AI"]
alias: ["文本生成音乐", "文生音乐", "text to music", "TTM"]
order: 2
links: ["[[glossary:timbre]]", "[[glossary:tempo]]", "[[glossary:daw]]"]
instances: []
sources:
  - https://arxiv.org/abs/2306.05284
  - https://facebookresearch.github.io/audiocraft/api_docs/audiocraft/models/musicgen.html
updated: "2026-11-28"
example_mode: "references"
example_basis: "文本生成音乐的条件输入、采样参数和模型架构应查研究原文与官方接口，播放曲库曲目不能证明任何模型能力；本页用可核查资料与逐步核验流程替代曲目试听。"
---

::: zh
这一页写给准备把一句话变成可用音频的制作者。读完你应先分清云端闭源、开放权重和本地部署三条路线，理解采样为什么带来随机性，并用可复现的步骤完成一次小批量筛选。所有模型版本、价格、下载、分轨、许可与隐私条款按 2026-11-28 核对，不作为永久承诺。

## 读者前提与学习目标

前提：你听过生成音频，知道提示词、随机种子和导出格式大致是什么。目标有三个：分清官方声明、编辑实测与编辑推断；按固定种子跑一次多样本对照；用对照表判断哪条路线适合当前交付。若你要的是可控人声而不是器乐音频，先读[歌声合成：VOCALOID 系](../model-vocaloid-family/)；比较成本口径见[调用成本与配额](../ai-api-cost-map/)。

## 一张图分清三条模型路线

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

示意图把云端闭源、开放权重与本地部署并列比较。选型先分路线，再比模型名字；三条路线在输入、控制、交付、成本、隐私上取舍不同，听到一段好听的样本不能推断它的控制权或权利范围。

## 证据分级：官方声明、编辑实测、编辑推断

| 信息类型 | 可写进档案的内容 | 依据与核验日 |
|---|---|---|
| 官方声明 | 模型从音频与文本的统计关系中学习，生成时按条件采样；温度等参数影响随机程度 | 研究原文与官方接口文档，核验日 2026-11-28 |
| 编辑实测 | 固定提示与种子后连续生成多条，输出不同；只改乐器描述时人声与情绪描述容易保持稳定 | 本机对照测试，核验日 2026-11-28 |
| 编辑推断 | 文本对和声、配器等结构信息约束较弱；长结构中段松散与缺少曲式概念有关 | 编辑判断，非承诺，核验日 2026-11-28 |

版本、价格、下载方式、分轨能力、许可与隐私政策变化很快。引用时写明核验日与来源，不写成永久有效的承诺。曲库里有一段相近音乐，不能证明它是由某个模型生成的，也不能证明训练数据来源。

## 核验流程：一次可复现的生成

1. 选路线：按交付物、控制需求、数据去向和预算，先定云端、开放权重或本地，再看具体模型名字。
2. 固定条件：写下提示全文、随机种子、时长、采样参数、模型版本与生成日期，缺一项就难以复现。
3. 多样本生成：同一条件一次产出若干候选，先听整体走向，再听细节，不在明显不合适的候选上修。
4. 单变量调整：每轮只改风格、乐器、速度或排除项中的一项，保留新旧两份输出作对照。
5. 权利与留证：核对条款里的商用、署名、训练用途和数据保留，保存提示、种子、版本与导出文件，交付前按[候选评审流程](../evaluating-generations/)筛选。

## 对照表：三条路线的取舍

| 维度 | 云端闭源 | 开放权重 | 本地部署 |
|---|---|---|---|
| 输入与控制 | 网页或 API，参数由平台定义 | 自行组织提示与采样参数 | 完全自控，可改代码 |
| 交付与分轨 | 以平台当前导出为准 | 取决于模型与工具链 | 取决于本地工具链 |
| 成本口径 | 订阅、积分或按量 | 下载与算力自担 | 硬件、电力与维护 |
| 隐私与数据 | 输入上传与保留按条款 | 自行管理，但工具链可能联网 | 数据可不出本机 |
| 适合情形 | 快速试听、需求波动 | 要改参数、可复现实验 | 数据敏感、批量稳定 |

一张对照表只能帮助筛选，不能替代条款核验。若结论依赖某个未核实的单价或导出能力，先做小规模试点再决定。

## 失败案例与排查

- 同一个提示每次结果差很多：采样随机性在起作用，没有固定种子。排查时固定种子与参数，再跑一次确认差异来源。
- 中段松散、结构不像完整曲子：文本对曲式的约束弱。排查时缩小生成长度，分段生成后在 DAW 里拼接，别指望一句话给出完整曲式。
- 想要分轨却发现平台不提供：分轨能力随版本变化。排查时按核验日查当前导出说明，需要分轨就换支持分轨的路线或用[分轨与格式](../file-formats-and-stems/)里的方法。
- 把相似音色当成侵权证据或许可证明：听感不能证明训练数据来源。排查时只记录可查条款，权利问题按[训练数据与同意](../training-data-and-consent/)处理。

## 练习与验收标准

练习：写一条包含风格、乐器、速度与排除项的提示，固定种子生成多条候选，只改乐器描述再生成一组。交付一份条件记录、两张对照表和一页筛选结论。验收标准是：种子与版本可追溯；两组差异能用单变量解释；每条路线都写清核验日；不把曲库播放当作模型能力证据；不把平台许可写成著作权或不侵权保证。做到这些，你比较的是可复现的流程，而不是一次偶然的好听样本。
:::

::: en
This page is for producers about to turn one sentence into usable audio. By the end you can separate closed cloud, open-weight and local routes, explain why sampling brings randomness, and run a reproducible small-batch selection. All model versions, prices, downloads, stems, licences and privacy terms were checked on 2026-11-28 and are not permanent commitments.

## Prerequisites and learning goals

Prerequisites: you have heard generated audio and broadly know what a prompt, a random seed and an export format are. Goals: separate official statements, editor tests and editor inferences; run one multi-sample comparison at a fixed seed; use a comparison table to pick a route for the current delivery. If you need a controllable vocal rather than instrumental audio, read [Singing synthesis: VOCALOID and Synthesizer V](../model-vocaloid-family/); for cost bases see [API cost and quotas](../ai-api-cost-map/).

## One diagram: three model routes

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

The diagram sets closed cloud, open-weight and local deployment side by side. Choose a route before comparing model names: the three trade off differently on input, control, delivery, cost and privacy, and one pleasing sample says nothing about control or rights.

## Evidence tiers: official, tested, inferred

| Tier | What may go in the profile | Basis and verification date |
|---|---|---|
| Official statement | Models learn statistical relations between audio and text and sample under conditioning at generation time; parameters such as temperature affect randomness | Research paper and official API documentation, verified 2026-11-28 |
| Editor test | With prompt and seed fixed, repeated generations differ; changing only the instrument description tends to leave the vocal and mood description stable | Local comparison test, verified 2026-11-28 |
| Editor inference | Text weakly constrains harmony and orchestration; loose middles in long forms relate to the absence of a real sense of form | Editorial judgement, not a commitment, verified 2026-11-28 |

Versions, prices, downloads, stem support, licences and privacy policies change quickly. Record a verification date and source for every claim rather than writing a permanent promise. A similar piece in a library proves neither that a model produced it nor where its training data came from.

## Verification flow: one reproducible generation

1. Choose a route: pick cloud, open-weight or local by deliverable, control needs, data destination and budget before naming a model.
2. Pin conditions: write the full prompt, seed, duration, sampling parameters, model version and generation date; any missing item breaks reproduction.
3. Generate multiple samples: produce several candidates under one condition, judge the overall arc before detail, and do not polish one that is clearly wrong.
4. Adjust one variable: change only style, instrument, tempo or an exclusion per round, keeping both outputs for comparison.
5. Record rights and evidence: check commercial use, credit, training use and data retention in the terms; keep prompts, seeds, versions and exports, then screen with [evaluating generations](../evaluating-generations/).

## Comparison: trade-offs across three routes

| Dimension | Closed cloud | Open weight | Local deployment |
|---|---|---|---|
| Input and control | Web or API, parameters defined by the platform | You assemble prompts and sampling parameters | Full control, code can be changed |
| Delivery and stems | Based on current platform exports | Depends on model and toolchain | Depends on local toolchain |
| Cost basis | Subscription, credits or metered use | Download and compute are yours | Hardware, power and upkeep |
| Privacy and data | Upload and retention follow the terms | Self-managed, though tools may connect online | Data can stay on the machine |
| Good fit | Fast auditions, volatile demand | Parameter changes, reproducible experiments | Sensitive data, stable batches |

A table narrows the choice but does not replace terms review. If the decision rests on an unverified price or export capability, run a small pilot first.

## Failure cases and troubleshooting

- One prompt gives wildly different results: sampling randomness without a fixed seed. Pin the seed and parameters, then rerun to locate the source of the difference.
- A loose middle that does not feel like a complete piece: text constrains form weakly. Generate shorter sections and assemble them in a DAW instead of expecting one sentence to deliver a full form.
- Stems are needed but the platform does not offer them: stem support changes by version. Check current export documentation against the verification date, then switch routes or use the methods in [stems and formats](../file-formats-and-stems/).
- A similar timbre treated as infringement evidence or a licence proof: listening cannot establish training provenance. Record only checkable terms and handle rights questions under [training data and consent](../training-data-and-consent/).

## Exercise and acceptance criteria

Exercise: write one prompt covering style, instrument, tempo and exclusions, generate several candidates at a fixed seed, then generate another set changing only the instrument description. Submit one condition record, two comparison tables and a one-page screening conclusion. Pass when seed and version are traceable, each difference is explained by one variable, every route carries a verification date, library playback is never used as evidence of model capability, and platform permission is never written as copyright ownership or non-infringement. You are then comparing a reproducible process, not one lucky pleasing sample.
:::
