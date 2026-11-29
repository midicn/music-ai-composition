---
id: "lab-revision-cost"
site: "ai"
cat: "H"
title: "改稿成本核算实验"
title_en: "Revision Cost Lab"
summary: "固定已验收版本，一次只改一处改稿项，把显性与隐性成本记在同一张表。"
summary_en: "Freeze an accepted version, change one revision item at a time, and record direct and hidden costs in one table."
level: "core"
tags: ["改稿成本", "单变量", "对照", "实测", "核算"]
tags_en: ["revision cost", "one variable", "controlled test", "measurement", "accounting"]
alias: ["改稿成本实测", "返工成本核算实验", "revision cost lab"]
order: 318
links: []
instances: []
sources:
  - https://replicate.com/docs/topics/predictions/data-retention
  - https://help.suno.com/en/
  - https://elevenlabs.io/use-policy
updated: "2026-11-29"
tool_verified: "2026-11-29"
example_mode: "references"
example_basis: "本页以固定已验收版本、一次只改一处改稿项的对照流程为证据，逐轮记录金额、积分、人工与返工；浏览器合成音与成本地图示意不构成任何价格或能力承诺。"
---

::: zh
## 读者前提与学习目标

前提是你已有一份验收通过的基准版本，能记录每次改稿的起止时间、重生成次数与人工分钟数，并且知道订阅、积分与人工工时不是同一种单位。目标是读完后把一次改稿拆成单一变量，逐轮核算金额、积分、人工、返工与风险成本，得出限定于本周期与核验日的成本结论。本页不写永久价格，也不替任何产品报价。

## 本页的证据边界

成本数字只来自你自己的记录与当前条款，不来自宣传页、示例截图或浏览器合成音。浏览器合成只解释流程，不是模型输出，也不能证明某次改稿免费或可用。成本地图是示意，不是任何平台的计价表；金额与积分按各自单位分别记录，不换算成对方。易变的套餐、积分规则、处理地区与保留策略按核验日 2026-11-29 记录，过期重核。

## 图示：八个成本桶

```image
{"src":"assets/images/cost-map.svg","alt":"生成、订阅、积分、返工、人工、硬件、维护和风险八个成本桶汇总为单次可交付总成本，金额与积分分开记录并避免重复计算。","alt_en":"Generation, subscription, credits, rework, labour, hardware, maintenance and risk sum to the total cost per deliverable, with money and credits recorded separately and no double counting.","caption":"自绘示意图：先统一周期与单位，再把显性支出和隐性成本放在一张地图里。","caption_en":"Original diagram: align the time period and units, then map direct spending and hidden costs together.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 输入与变量

固定输入写清七件事：已验收基准版本及其校验值、交付物全文、入口与模型版本、账号档位与地区、非提示参数与种子、导出格式、核算周期与单位。变量是改稿清单中的一处：例如把品牌落点从第 24 秒移到第 20 秒，或只把主奏乐器从钢琴换成吉他。每轮只改这一处，其余条件逐字不动。基线 A0 为不再改稿的已验收版本，成本记为已发生；B1 与 B2 都从 A0 另起，不在 B1 上叠加第二处改动。

## 记录字段

每轮至少记十二项：轮次编号、改稿项与改动前后取值、基准版本校验值、入口与模型版本、档位与地区、重生成次数、积分消耗、金额支出、人工分钟数与人数、返工说明、交付前复核是否通过、核验日与条款链接。金额和积分分列，不写在同一求和里；人工按实际分钟记，不按估计；返工要写明是哪一轮退回。记录表与导出一起归档，别人应能只凭记录表重算成本。

## 可执行步骤

第一步，冻结 A0，写下校验值并停止改动。第二步，从改稿清单挑一处，写成一句可判定的问题，例如“落点前移四秒需要多少重生成与人工”。第三步，只改这一处得到 B1，其余输入逐字不变。第四步，按固定协议重生成并导出，记录次数、积分、金额与人工分钟。第五步，做交付前复核，未通过则记返工并写明退回轮次。第六步，从 A0 另起 B2 测第二处改稿，不叠加。第七步，汇总八个成本桶，统一周期与单位后写结论。第八步，归档版本、记录表与导出文件。

## 具体案例：品牌落点前移四秒

虚构项目已有一条三十秒器乐通过验收，A0 锁定不再改。B1 只把品牌落点从第 24 秒移到第 20 秒：按固定协议重生成三次，积分消耗记三次，人工用四十分钟在 DAW 里重新锁定落点并改十五秒剪版切点；交付前复核通过，本轮无返工。B2 从 A0 另起，只把主奏乐器从钢琴换成吉他：重生成两次，人工用二十五分钟，复核发现音色与铺底冲突而退回一次，返工记为一次重生成加十五分钟。结论写“在本周期与本次设置下，落点前移的成本主要是人工，换主奏乐器的成本主要是返工风险”，不写“某平台更贵”。

## 失败案例与排查

第一种，一轮里同时改落点、乐器与速度，成本无法归因；排查是回到 A0 只改一处。第二种，把积分当金额直接相加，或同一笔订阅在多个轮次重复计算；排查是金额与积分分列，按周期去重。第三种，只算重生成费用，漏掉人工与返工；排查是八个桶逐项填写，无发生也写零。第四种，用浏览器合成音当作改稿已完成的证据；排查是只用真实导出与复核记录。第五种，沿用过期价格或条款；排查是按核验日重查并把旧数字作废。

## 通过线与验收

判定规则在实验前写死：每轮只改一处且有改动前后取值；八个成本桶逐项填写，无发生记零；金额与积分分列且不重复计算；人工按实际分钟；交付前复核有通过或不通过的明确结论；没有用浏览器合成音充当证据。全部满足才记有效。验收时他人能凭记录表重算同一周期的总成本。成本口径见[生成结果评估量表](../evaluation-rubric/)，权利与条款见[AI 输出与版权](../copyright-of-ai-output/)。

## 练习与交付

选一份已验收版本与两处改稿项，做 A0、B1、B2 三轮，记录重生成次数、积分、金额、人工与返工。交付基准版本说明、改稿清单、记录表、导出文件与一页结论。通过标准是他人能凭记录表重算同一周期总成本，结论限定在本周期与核验日，没有永久价格承诺。
:::

::: en
## Prerequisites and learning goals

The prerequisite is that you already have an accepted baseline version, can record the start and end time, regeneration count and labour minutes of every revision, and know that subscriptions, credits and labour hours are not the same unit. By the end you should be able to split one revision into a single variable, account for money, credits, labour, rework and risk round by round, and reach a cost conclusion limited to this period and the verification date. This page fixes no permanent price and quotes no product.

## Evidence boundary of this page

Cost figures come only from your own records and current terms, not from a marketing page, an example screenshot or browser-synthesised sound. Sound synthesised in the browser illustrates the procedure only; it is not model output and cannot prove that a revision is free or usable. The cost map is illustrative and is not a price list for any platform; money and credits are recorded in their own units and never converted into each other. Volatile plans, credit rules, processing regions and retention policies are recorded against verification date 2026-11-29 and rechecked when it passes.

## Diagram: the eight cost buckets

```image
{"src":"assets/images/cost-map.svg","alt":"生成、订阅、积分、返工、人工、硬件、维护和风险八个成本桶汇总为单次可交付总成本，金额与积分分开记录并避免重复计算。","alt_en":"Generation, subscription, credits, rework, labour, hardware, maintenance and risk sum to the total cost per deliverable, with money and credits recorded separately and no double counting.","caption":"自绘示意图：先统一周期与单位，再把显性支出和隐性成本放在一张地图里。","caption_en":"Original diagram: align the time period and units, then map direct spending and hidden costs together.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Input and variable

The fixed input records seven things: the accepted baseline version and its checksum, full brief, entry point and model version, account tier and territory, non-prompt settings and seed, export format, and the accounting period with units. The variable is one item from the revision list, such as moving the brand hit from second 24 to second 20, or changing only the lead instrument from piano to guitar. Each round changes that one item and nothing else, word for word. The baseline A0 is the accepted version with no further revision and its cost is already incurred; B1 and B2 both start again from A0, never stacking a second revision on B1.

## Fields to record

Each round records at least twelve items: run number, revision item with values before and after, baseline checksum, entry point and model version, tier and territory, regeneration count, credits spent, money spent, labour minutes and headcount, rework note, whether pre-delivery review passed, and verification date with terms link. Money and credits are listed in separate columns and never summed together; labour uses actual minutes rather than estimates; rework names the round that was returned. Archive the record table with the exports so another person can recompute the cost from the table alone.

## Executable steps

Step one, freeze A0, write its checksum and stop changing it. Step two, pick one item from the revision list and phrase it as a decidable question, such as “how many regenerations and labour minutes does moving the hit four seconds earlier take”. Step three, change only that item to produce B1 with every other input identical. Step four, regenerate and export under the fixed protocol, recording count, credits, money and labour minutes. Step five, run the pre-delivery review; if it fails, record rework and name the returned round. Step six, start B2 from A0 for the second revision rather than stacking. Step seven, total the eight buckets after aligning the period and units, then write the conclusion. Step eight, archive versions, record table and exports.

## Concrete case: moving the brand hit four seconds earlier

A fictional project already has a thirty-second instrumental accepted, with A0 locked against further changes. B1 moves only the brand hit from second 24 to second 20: three regenerations under the fixed protocol, credits recorded as three, and forty labour minutes to relock the hit in a DAW and rewrite the fifteen-second cutdown point; pre-delivery review passes and this round has no rework. B2 starts again from A0 and changes only the lead instrument from piano to guitar: two regenerations and twenty-five labour minutes, with review finding a clash between the timbre and the pad and returning it once, so rework is one regeneration plus fifteen minutes. The conclusion reads “in this period and these settings, moving the hit is mainly a labour cost and changing the lead instrument is mainly a rework risk”, not “one platform is more expensive”.

## Failure cases and troubleshooting

First, changing hit, instrument and tempo in one round so cost cannot be attributed; fix it by returning to A0 and changing one item. Second, adding credits to money as if they were one figure, or counting one subscription in several rounds; fix it by separating money from credits and de-duplicating by period. Third, counting regeneration fees only and omitting labour and rework; fix it by filling all eight buckets, writing zero where nothing occurred. Fourth, using browser-synthesised sound as proof that a revision is complete; fix it by recording only real exports and review records. Fifth, reusing expired prices or terms; fix it by rechecking against the verification date and voiding the old figures.

## Pass line and acceptance

Write the decision rule before the experiment: each round changes one item with values recorded before and after; all eight buckets are filled with zero where nothing occurred; money and credits are separate and not double counted; labour uses actual minutes; pre-delivery review has an explicit pass or fail conclusion; and no browser-synthesised sound served as evidence. Only when all hold is a round marked effective. At acceptance, another person can recompute the total cost for the same period from the record table. See the [generation evaluation rubric](../evaluation-rubric/) for scoring definitions and [copyright of AI output](../copyright-of-ai-output/) for rights and terms.

## Exercise and deliverable

Take one accepted version and two revision items, run A0, B1 and B2, and record regenerations, credits, money, labour and rework. Deliver the baseline description, revision list, record table, exports and a one-page conclusion. Pass when another person can recompute the same period total from the record table, the conclusion is limited to this period and the verification date, and no permanent price claim appears.
:::
