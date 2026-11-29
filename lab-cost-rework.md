---
id: "lab-cost-rework"
site: "ai"
cat: "H"
title: "成本与返工估算"
title_en: "Cost and Rework Estimation"
summary: "用固定任务跑成本与返工估算，一次只改一项，核对金额与积分。"
summary_en: "Run a cost and rework estimate on a fixed task, changing one input at a time and keeping money and credits separate."
level: "core"
tags: ["成本估算", "返工", "实测", "预算", "积分"]
tags_en: ["cost estimation", "rework", "lab test", "budget", "credits"]
alias: ["成本与返工估算", "返工成本实测", "cost rework lab"]
order: 304
links: []
instances: []
sources:
  - https://elevenlabs.io/docs/api-reference/music/compose
  - https://github.com/facebookresearch/audiocraft
  - https://replicate.com/docs/topics/predictions/data-retention
example_mode: "references"
example_basis: "本页用固定任务、填写记录与可复核的算式作证据，不以曲目试听或合成器演示推断成本；单价与档位按核验日快照填写，不承诺长期不变。"
updated: "2026-11-29"
---

::: zh
一次生成便宜，不等于一次交付便宜。返工、候选数、订阅、硬件、人工筛选和维护经常比调用费更贵，而积分与现金混在一起会让预算看起来比实际宽松。本页用一条固定任务做样本，一次只改一个成本项，找出让总成本越过预算闸门的那一项。

```image
{"src":"assets/images/cost-map.svg","alt":"生成、订阅、积分、返工、人工、硬件、维护和风险八个成本桶汇总为单次可交付总成本，金额与积分分开记录并避免重复计算。","alt_en":"Generation, subscription, credits, rework, labour, hardware, maintenance and risk sum to the total cost per deliverable, with money and credits recorded separately and no double counting.","caption":"自绘示意图：先统一周期与单位，再把显性支出和隐性成本放在一张地图里。","caption_en":"Original diagram: align the time period and units, then map direct spending and hidden costs together.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 读者前提与学习目标

你需要一条能重复执行的任务样本、一份单价与积分快照、预算上限和一张记录表。不需要财务背景，但要能区分金额与积分，并把小时、月和单次交付统一到同一周期。读完你应该能列出八个成本桶、写出基础单位与计费单位的算式、单独挪动一个变量，并判断哪一项才是真正的成本瓶颈。背景见[AI API 成本地图](../ai-api-cost-map/)与[工具迁移与锁定](../tool-churn-and-lock-in/)。

## 总成本由哪些桶组成

八个桶是生成、订阅、积分、返工、人工、硬件、维护和风险。基础单位等于时长乘候选数；返工单位等于基础单位乘返工率；计费单位等于两者之和。金额合计等于计费单位乘单价再加订阅、硬件与按月维护费；积分合计等于计费单位乘每单位积分，不与金额相加，也不擅自换算。若订阅已含用量，就把单价或积分置零，避免重复计算。

## 输入：固定交付与基线参数

样本固定为一条 30 到 90 秒的交付：时长、候选数、返工率、单价、每单位积分、订阅、硬件、月维护费、月数、预算上限逐项写清。单价和积分按核验日 2026-11-29 的账号档位与官方页面快照填写，不写永久价格，也不把历史档位当当前规格。样本只读保存，工作副本每轮重新生成。

## 变量：一次只改一个成本项

第一轮按真实参数得到基线。之后每轮只改一项：第二轮只把返工率从低值调到高值，第三轮只把候选数加倍，第四轮只把订阅改为含用量的档位并把单价归零，第五轮只加入硬件与维护。其余参数逐字不变。把几项改动混在一轮里，就无法知道是哪一项让总成本越线。

## 记录字段与通过线

每轮记录轮次、改动项、八个桶的金额或积分、基础单位、返工单位、计费单位、合计、瓶颈项和是否越过预算闸门。通过线是金额合计不超预算、积分单独列示且不与金额混算、没有同一项被重复计算、瓶颈项能被指名。任一轮越线即不通过，不能用平均分或口头承诺抵消。

```cost-calculator
{"title":"固定任务成本与返工估算","title_en":"Fixed-task cost and rework estimate","description":"按时长、候选数、返工率与订阅估算；金额与积分分账，单价按核验日快照。","description_en":"Estimate from duration, candidates, rework rate and subscription. Cash and credits stay separate; prices follow a dated snapshot.","duration":1,"candidates":4,"reworkRate":25,"unitPrice":0.5,"creditsPerUnit":10,"subscription":50,"hardware":0,"maintenance":10,"months":1}
```

## 具体案例：返工率翻倍

基线是一条 60 秒交付，四个候选，返工率 25%，单价与订阅按核验日快照填写，金额合计在预算内，瓶颈是订阅。第二轮只把返工率改为 50%，时长、候选数、单价和订阅都不动：计费单位上升，金额合计越过预算，瓶颈从订阅变为生成调用。结论是该任务先压候选数或提高一次通过率，而不是去谈订阅折扣。若把返工率改回去而预算仍越线，就说明记录有误，需要复核算式。

## 失败案例与排查

常见失败有三种。一是把积分按某个汇率折进金额，制造虚假的低价，正确做法是两列并排、永不相加。二是订阅已含用量却仍计调用单价，同一用量被算两次，应把单价或积分置零并注明依据。三是拿月维护费去和单次交付比较，周期不一致，应先把月数换算到同一交付周期。出现合计异常时，先核对基础单位与返工单位，再看是否重复计算。

## 练习：自己跑一遍

取一条你做过的交付，按上述协议跑五轮：基线、返工率翻倍、候选数加倍、订阅含用量、加入硬件维护。每轮只输出一张记录表，列出八桶、计费单位、金额合计、积分合计和瓶颈项。把五张表并排，指出首次越线的一轮、导致越线的单项，以及如果只回退这一项是否能恢复到预算内。

## 验收标准与归档

通过标准是五轮记录齐全、每轮八桶与算式对应、金额与积分始终分列、无重复计算、越线轮次能指名改动项、且至少有一轮的瓶颈与安全轮不同。归档时保存任务样本、五张记录、单价与积分快照、预算来源、复核人和核验日 2026-11-29。权利侧的阻断项另行核验，见[单项目权利核验](../lab-rights-check-one-project/)与[评测与验收路径](../learn/evaluation/)。
:::

::: en
A cheap generation does not mean a cheap delivery. Rework, candidate counts, subscriptions, hardware, manual selection and maintenance often cost more than the call itself, and mixing credits with cash makes a budget look looser than it is. This page uses one fixed task and changes one cost input at a time to find which item pushes total cost past the budget gate.

```image
{"src":"assets/images/cost-map.svg","alt":"生成、订阅、积分、返工、人工、硬件、维护和风险八个成本桶汇总为单次可交付总成本，金额与积分分开记录并避免重复计算。","alt_en":"Generation, subscription, credits, rework, labour, hardware, maintenance and risk sum to the total cost per deliverable, with money and credits recorded separately and no double counting.","caption":"自绘示意图：先统一周期与单位，再把显性支出和隐性成本放在一张地图里。","caption_en":"Original diagram: align the time period and units, then map direct spending and hidden costs together.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need a repeatable task sample, a price and credit snapshot, a budget ceiling and a record sheet. No finance background is required, but you must keep cash and credits apart and align hours, months and per-delivery units to one period. By the end you should be able to list eight cost buckets, write the formula for base and billable units, move one variable at a time and name the real bottleneck. See the [AI API cost map](../ai-api-cost-map/) and [tool churn and lock-in](../tool-churn-and-lock-in/).

## What makes up total cost

The eight buckets are generation, subscription, credits, rework, labour, hardware, maintenance and risk. Base units equal duration times candidates; rework units equal base units times the rework rate; billable units are the sum. Cash total is billable units times unit price plus subscription, hardware and monthly maintenance. Credit total is billable units times credits per unit; it is never added to cash or converted by an invented rate. When a subscription already includes usage, set the unit price or credits to zero to avoid double counting.

## Input: a fixed delivery and baseline settings

Fix the sample as one 30 to 90 second delivery and write down duration, candidates, rework rate, unit price, credits per unit, subscription, hardware, monthly maintenance, month count and budget ceiling. Fill prices and credits from the account tier and official page snapshot dated 2026-11-29. Do not state permanent prices or treat past tiers as current specifications. Keep the sample read-only and regenerate the working copy each round.

## Variable: change one cost input at a time

Round one uses the real settings and forms the baseline. Each later round changes only one item: round two raises only the rework rate, round three only doubles the candidate count, round four only switches to a subscription that includes usage and zeroes the unit price, round five only adds hardware and maintenance. Every other parameter stays word-for-word the same. Bundling changes makes it impossible to identify which one crossed the line.

## Record fields and pass line

Each round records the round number, changed item, cash or credits for all eight buckets, base units, rework units, billable units, total, bottleneck and whether the budget gate was crossed. The pass line is a cash total within budget, credits listed separately and never mixed with cash, no item counted twice, and a named bottleneck. Any round over the line fails; an average score or a verbal promise cannot offset it.

```cost-calculator
{"title":"固定任务成本与返工估算","title_en":"Fixed-task cost and rework estimate","description":"按时长、候选数、返工率与订阅估算；金额与积分分账，单价按核验日快照。","description_en":"Estimate from duration, candidates, rework rate and subscription. Cash and credits stay separate; prices follow a dated snapshot.","duration":1,"candidates":4,"reworkRate":25,"unitPrice":0.5,"creditsPerUnit":10,"subscription":50,"hardware":0,"maintenance":10,"months":1}
```

## Worked case: doubling the rework rate

The baseline is a 60 second delivery with four candidates, a 25% rework rate and prices from the dated snapshot; the cash total sits inside the budget and the bottleneck is the subscription. Round two changes only the rework rate to 50%, leaving duration, candidates, unit price and subscription untouched. Billable units rise, the cash total crosses the budget and the bottleneck shifts from subscription to generation calls. The fix is to cut candidates or improve first-pass acceptance, not to negotiate a subscription discount. If the rate returns to baseline and the budget still fails, the record is wrong and the formula needs review.

## Failure cases and troubleshooting

Three failures are common. First, converting credits into cash at an invented rate to show a lower price; keep two columns and never add them. Second, counting usage both through an inclusive subscription and through a unit price; zero one of them and note the basis. Third, comparing monthly maintenance with a single delivery; convert months into the same delivery period. When a total looks wrong, check base and rework units first, then look for double counting.

## Exercise: run it yourself

Take a delivery you have made and run five rounds: baseline, doubled rework rate, doubled candidates, inclusive subscription and added hardware plus maintenance. Produce one sheet per round listing all eight buckets, billable units, cash total, credit total and bottleneck. Line the five sheets up and identify the first round that crossed the line, the single item responsible and whether reverting only that item returns the total inside budget.

## Acceptance and archiving

Pass when all five rounds are recorded, each round maps eight buckets to the formula, cash and credits stay in separate columns throughout, nothing is counted twice, the failing round names its changed item, and at least one round has a different bottleneck from the safe round. Archive the task sample, five sheets, price and credit snapshot, budget source, reviewer and the check date 2026-11-29. Rights blockers are checked separately; see the [rights check for one project](../lab-rights-check-one-project/) and the [evaluation and acceptance path](../learn/evaluation/).
:::
