---
id: "ai-api-cost-map"
site: "ai"
cat: "A"
title: "调用成本与配额"
title_en: "API Cost and Quotas"
summary: "计费单位决定成本结构；先算一次任务真正跑几遍，再谈单价。"
summary_en: "Billing units shape the real cost. Estimate how many runs a task takes before comparing headline rates."
level: "core"
tags: ["API", "成本", "计费", "配额"]
tags_en: ["API", "cost", "billing", "quotas"]
alias: ["调用成本", "计费口径", "API 配额"]
order: 123
links: ["[[glossary:licensing]]", "[[glossary:stems]]", "[[glossary:sync-license]]"]
instances: []
sources: ["https://replicate.com/docs/topics/billing", "https://replicate.com/docs/topics/predictions/rate-limits"]
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页核算订阅、积分、按量、本地硬件、人工返工、失败重试、存储与维护的总成本；所有金额、积分和工时均为虚构教学值，不构成任何服务报价。"
---

::: zh
一段三十秒的配乐，生成八次才有一条能用，调用费就不是标价，而是八次标价之和，再加上试听、剪辑和客户修改。真正该比较的是“每个可用交付物的总成本”：单价、配额、返工与交付数量缺一不可。

## 一张图看懂成本去向

订阅、积分、按量、本地硬件是采购入口；人工返工、失败重试、存储与维护是常被漏掉的出口。把它们放进同一时间范围，才能判断便宜路线是否真的便宜。

```image
{"src":"assets/images/cost-map.svg","alt":"成本地图从订阅、积分、按量和本地硬件四条入口，经过生成、筛选、返工、存储与维护，汇入每个可用交付物的总成本，并由预算闸门控制继续、暂停或换路线。","alt_en":"A cost map connects subscriptions, credits, metered use and local hardware through generation, selection, rework, storage and maintenance to total cost per accepted deliverable, with budget gates controlling continue, pause or route changes.","caption":"自绘示意图：采购入口不同，但总成本都要回到可用交付物、工时与风险。","caption_en":"Original diagram: procurement routes differ, but total cost must return to accepted deliverables, labour and risk.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 把总成本写成可复算公式

先统一比较周期，例如一个项目或十二个月。现金总成本＝订阅分摊＋按量超额＋硬件分摊＋人工工时＋失败与重试＋存储传输＋维护。积分另账，不能直接加到现金里；兑换比例、有效期和是否滚存都要按当前条款记录。

| 成本项 | 要记录什么 | 常见漏算 |
|---|---|---|
| 订阅 | 周期、包含用量、并发、超额规则 | 为没用完的额度持续付费 |
| 积分 | 发放、消耗、过期、补充价格 | 把积分当现金或假设永久有效 |
| 按量 | 计费对象、单次数量、最低消费 | 只算成功任务，漏掉输入与失败 |
| 本地硬件 | 采购分摊、电力、散热、闲置、故障 | 只算显卡，不算等待与运维 |
| 人工 | 试听、编辑、混音、沟通、客户返工 | 把“自己的时间”记为零 |
| 存储维护 | 候选、工程、备份、流量、升级复测 | 只保存成品，忽略重建成本 |

单位成本＝现金总成本÷通过验收的交付物数量。分母要用“可用”而非“生成”：十条只留一条，单位成本就按十条分摊。若人工也按内部成本计价，不要再次把它加进利润或报价。

## 四种采购路线怎么选

订阅适合用量稳定、需要持续权限的团队；先确认包含的生成量、导出权、商用权和队列优先级。订阅不是无限量，闲置月份也不会退回。积分适合小额探索，但要把赠送积分、付费积分和过期日分开；积分耗尽时，工作停下的损失可能高于补充费用。

按量适合项目少、单次长或需求波动大的工作。核对输入与输出如何计费、失败和取消是否收费、最小时长或分辨率是否触发更高档位。限流还会把现金问题变成交付延期问题，因此要把并发和排队写入[项目需求单](../music-brief-template/)。

本地硬件适合数据不能外传、批量稳定且利用率高的任务。除设备采购外，还要计入电力、散热、备份、升级、故障替换和操作员时间。低利用率会把每件成品摊得很贵。路线比较可参考[云端与本地模型](../cloud-vs-local-models/)，最后用实际小批量测试，而不是只看理论吞吐。

## 返工、失败、存储与维护为何会吞预算

返工分两种：内容不合格需要重做，需求变化需要改版。前者靠验收条件减少，后者靠冻结范围与修订次数控制。每轮只改一个主要变量，并保存[候选试听记录](../generation-review-sheet/)，否则无法判断钱花在了改进还是重复抽签。

失败重试要先区分原因：输入错误、服务故障、超时和模型输出不合格。是否收费以账单条款为准，但试听、排查和等待都会耗时。设置重试上限与退避策略，达到上限就转人工编辑，不让自动循环放大账单。

存储按“数据量×保留月数”估算，包含原始候选、分轨、工程、备份和下载流量。维护则包含依赖升级、模型版本复测、密钥轮换、监控和归档恢复测试。把保留期写进流程，比项目结束后手工删文件更可靠；方法见[可复现](../reproducibility/)。

## 用计算器做一次路线试算

下面是一组虚构默认值，不代表任何供应商价格。金额与积分分开计算，结果不含税与未列明服务费；不适用的路线可置零。若订阅已经包含用量，把对应单价或积分设为零，避免重复收费。硬件可填本项目分摊额，而不是默认整台设备归一个项目。

```cost-calculator
{"title":"总成本试算（虚构教学值）","title_en":"Total-cost sandbox (fictional)","description":"用交付工时、候选数和返工率试算总成本；默认值均为虚构，金额与积分分账，不含税与未列明服务费。","description_en":"Estimate total cost from delivery hours, candidates and rework. All defaults are fictional; cash and credits stay separate, excluding tax and unlisted fees.","duration":3,"candidates":4,"reworkRate":25,"unitPrice":0.5,"creditsPerUnit":10,"subscription":20,"hardware":120,"maintenance":5,"months":1}
```

计算器适合比较路线和做敏感性测试，不能替代逐项账单。至少跑三组：基准、返工加倍、交付数量减半。若结论在合理区间内翻转，说明决策依赖未验证假设，应先做小规模试点。

## 两个项目测算案例

以下金额使用虚构成本单位 CU，工时按虚构内部成本 40 CU/小时；积分只记录数量，不折现。案例用于演示算法，不是报价或行业均值。

**案例一：三十秒广告，交付三十、十五、六秒版本。** 采用按量路线。共生成十八条候选，另有三次计费重试，每次虚构 1.2 CU，调用费为 25.2 CU。Brief、试听、剪辑混音和一次客户修改共七小时，人工 280 CU；两个月存储与传输 16 CU。现金总成本 321.2 CU，另耗 210 积分。调用费仅占现金总成本约 7.8%，瓶颈是人工。若三十 CU 的虚构月订阅已包含这些生成，就应扣除重复的调用费，再比较订阅是否值得。

| 案例一 | 计算 | 现金 CU |
|---|---|---:|
| 生成与计费重试 | 21×1.2 | 25.2 |
| 人工 | 7×40 | 280 |
| 存储传输 | 8×2 | 16 |
| 合计 | 不含积分 | 321.2 |

**案例二：十二个月内部循环素材库，每月验收六十条。** 采用本地路线。硬件采购 240 CU，按十二个月分摊；电力 72 CU，维护十二小时计 480 CU，备份存储 120 CU。搭建、筛选和修复共六十八小时，人工 2720 CU。现金总成本 3632 CU，积分零。人工约占 74.9%，是最大瓶颈；硬件占 6.6%。批量下降或候选闲置会推高硬件分摊，应重新计算。

| 案例二 | 计算 | 现金 CU |
|---|---|---:|
| 硬件分摊 | 240÷12×12 | 240 |
| 电力 | 6×12 | 72 |
| 维护 | 12×40 | 480 |
| 存储备份 | 10×12 | 120 |
| 人工 | 68×40 | 2720 |
| 合计 | 十二个月 | 3632 |

## 找到成本瓶颈

不要先砍单价。先看现金和积分各自花在哪里，再看每个可用交付物消耗多少工时。账单涨而成品数不涨，通常是返工；金额小而积分消耗快，通常是额度规则；工时占比最高，则要改验收和编辑流程。

| 信号 | 更可能的瓶颈 | 下一步 |
|---|---|---|
| 调用增加，验收数不变 | 重试或筛选标准不清 | 算计费次数÷可用数，先改 Brief |
| 积分先耗尽 | 配额与任务量不匹配 | 分批、降候选或暂停补购 |
| 人工远高于调用费 | 试听、修音、沟通返工 | 设验收门与修订边界 |
| 本地单件成本上升 | 利用率下降或维护增加 | 重算分摊，考虑云端混合 |
| 存储持续膨胀 | 候选和备份无保留期 | 分层归档，定期恢复测试 |

敏感项按“影响金额×不确定性”排序。例如候选数、返工率、人工小时通常比一角几分单价更值得先核实；没有账单样本时，不要伪造精确到分的预测。

## 预算闸门与停止条件

预算闸门要在生成前写入项目记录，达到条件就执行，不靠当天心情决定。

1. **范围闸门。** 冻结交付物、版本、规格、权利与允许修订次数；新增需求先估成本再确认。
2. **试点闸门。** 先花总预算的一小部分和限定工时，验证候选可用率、计费口径与导出权限。没有验收样本，不开放全量批次。
3. **单件闸门。** 为每个交付物设现金、积分和人工上限。达到上限仍未通过验收，转人工修复、换路线或缩小范围。
4. **预测闸门。** 用“已发生＋已承诺＋剩余工作估算”预测总额。达到预算八成且关键验收未过，暂停并重批，而不是希望最后几轮一定成功。
5. **权利与隐私闸门。** 来源、用途、声音同意或数据上传条件未确认时，不计成本先放行；这类返工无法靠多买额度解决。
6. **关账闸门。** 现金、积分、工时分别对账，记录废弃候选和未用额度，再更新下一项目的默认值。完整交付检查见[交付前检查](../delivery-qc/)。

## 练习：为一首歌建立成本账

选一首九十秒歌曲，设定“两条成品、一次修改、必要分轨”的范围。记录账号方案、计费单位、失败规则和限流，再用虚构值填计算器，测试三组返工率和候选数。练习不要求真实付费，但每个数字都要标明来自账单、条款、计时记录或教学假设。

交付一张成本表、一张候选验收记录和一段闸门结论。验收标准是：现金与积分没有混算；失败、人工、存储和维护至少各有一行；每个成品都能复算单位成本；最大瓶颈有证据；预算达到停止条件时会明确写“暂停”。做到这些，你比较的就不再是平台标价，而是把作品真正做完的总成本。
:::

::: en
A thirty-second cue that needs eight generations before one is usable costs eight times the list rate, plus listening, editing and client revisions. Compare total cost per accepted deliverable, accounting for price, quota, rework and output count.

## Read the cost map

Subscriptions, credits, metered use and local hardware are procurement entries. Human rework, failed retries, storage and maintenance are exits that are often omitted. Put them on one time basis before deciding that a cheaper route is genuinely cheaper.

```image
{"src":"assets/images/cost-map.svg","alt":"成本地图从订阅、积分、按量和本地硬件四条入口，经过生成、筛选、返工、存储与维护，汇入每个可用交付物的总成本，并由预算闸门控制继续、暂停或换路线。","alt_en":"A cost map connects subscriptions, credits, metered use and local hardware through generation, selection, rework, storage and maintenance to total cost per accepted deliverable, with budget gates controlling continue, pause or route changes.","caption":"自绘示意图：采购入口不同，但总成本都要回到可用交付物、工时与风险。","caption_en":"Original diagram: procurement routes differ, but total cost must return to accepted deliverables, labour and risk.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Make total cost reproducible

Choose one comparison period, such as a project or twelve months. Cash total = allocated subscription + metered overage + allocated hardware + labour + failures and retries + storage and transfer + maintenance. Keep credits in a separate ledger: never add them directly to cash. Record conversion terms, expiry and rollover from the current plan.

| Cost | What to record | Common omission |
|---|---|---|
| Subscription | Cycle, included use, concurrency, overage | Paying continuously for unused allowance |
| Credits | Grants, consumption, expiry, top-up terms | Treating credits as cash or permanent |
| Metered use | Billed object, quantity per run, minimums | Counting successes but not inputs or failures |
| Local hardware | Purchase allocation, power, cooling, idle time, failures | Counting the GPU but not waiting or upkeep |
| Labour | Audition, edit, mix, communication, client rework | Valuing your own time at zero |
| Storage and upkeep | Candidates, sessions, backups, traffic, upgrade tests | Saving finals but ignoring reconstruction |

Unit cost = cash total ÷ accepted deliverables. Use “accepted,” not “generated”: if ten outputs yield one keeper, allocate cost across ten. If labour is already priced at an internal rate, do not add it again to margin or a quotation.

## Choose among four procurement routes

Subscriptions suit stable use and teams that need continuing access. Confirm included generations, export rights, commercial use and queue priority. A subscription is not unlimited, and idle months are not refunded. Credits suit small experiments, but separate granted, purchased and expiring balances. When credits run out, the cost of stopped work may exceed the top-up.

Metered use suits occasional projects, long individual jobs or volatile demand. Check how inputs and outputs are billed, whether failures and cancellations cost money, and whether minimum duration or resolution triggers a higher tier. Rate limits also turn a cash issue into a delivery-delay issue, so record concurrency and queueing in the [music brief](../music-brief-template/).

Local hardware suits tasks whose data cannot leave the premises, stable batches and high utilisation. Add power, cooling, backups, upgrades, failure replacement and operator time to purchase cost. Low utilisation makes each accepted item expensive. Compare routes with [cloud and local models](../cloud-vs-local-models/), then test a real small batch instead of trusting theoretical throughput.

## Why rework, retries, storage and upkeep consume budget

Rework has two causes: content fails acceptance, or requirements change. Reduce the first through acceptance criteria and the second through frozen scope and revision limits. Change one main variable per round and keep a [candidate review record](../generation-review-sheet/); otherwise you cannot tell improvement from repeated sampling.

Classify failed retries by cause: invalid input, service fault, timeout or unacceptable output. Billing terms decide whether a failed job is charged, but listening, diagnosis and waiting still consume resources. Set a retry ceiling and backoff policy; after the ceiling, switch to manual editing rather than letting an automatic loop inflate the bill.

Estimate storage as data volume × retained months, including original candidates, stems, sessions, backups and downloads. Maintenance covers dependency upgrades, model-version retests, key rotation, monitoring and archive-restoration tests. Put retention in the workflow instead of deleting files by hand after the project; see [reproducibility](../reproducibility/).

## Test a route with the calculator

These fictional defaults represent no vendor's prices. Cash and credits are calculated separately, excluding tax and unlisted fees; set unused routes to zero. If a subscription already includes usage, set the corresponding unit price or credits to zero to avoid double counting. Hardware may be the amount allocated to this project rather than an entire machine.

```cost-calculator
{"title":"总成本试算（虚构教学值）","title_en":"Total-cost sandbox (fictional)","description":"用交付工时、候选数和返工率试算总成本；默认值均为虚构，金额与积分分账，不含税与未列明服务费。","description_en":"Estimate total cost from delivery hours, candidates and rework. All defaults are fictional; cash and credits stay separate, excluding tax and unlisted fees.","duration":3,"candidates":4,"reworkRate":25,"unitPrice":0.5,"creditsPerUnit":10,"subscription":20,"hardware":120,"maintenance":5,"months":1}
```

The calculator supports route comparisons and sensitivity tests, not a replacement for itemised billing. Run at least three cases: baseline, doubled rework and half the deliverables. If the decision flips within a reasonable range, it depends on unverified assumptions; run a small pilot first.

## Two worked project estimates

The examples use fictional cost units, CU, and a fictional internal labour rate of 40 CU/hour. Credits remain a quantity and are never converted into cash. These demonstrate arithmetic, not quotations or industry averages.

**Case 1: a thirty-second ad with 30/15/6-second versions.** Use a metered route. Eighteen candidates and three billed retries at a fictional 1.2 CU each cost 25.2 CU. Briefing, audition, editing, mixing and one client revision take seven hours, costing 280 CU; storage and transfer for two months cost 16 CU. Cash total is 321.2 CU, with 210 credits consumed separately. Calls account for about 7.8% of cash; labour is the bottleneck. If a fictional 30 CU monthly subscription includes these generations, remove the duplicated call charge before judging whether the subscription is worthwhile.

| Case 1 | Calculation | Cash CU |
|---|---|---:|
| Generation and billed retries | 21×1.2 | 25.2 |
| Labour | 7×40 | 280 |
| Storage and transfer | 8×2 | 16 |
| Total | Credits excluded | 321.2 |

**Case 2: an internal loop library accepting sixty loops monthly for twelve months.** Use a local route. Allocate 240 CU of hardware across twelve months; electricity costs 72 CU, twelve maintenance hours cost 480 CU, and backup storage costs 120 CU. Setup, selection and repair take sixty-eight hours, costing 2720 CU. Cash total is 3632 CU and credits are zero. Labour is about 74.9% and the largest bottleneck; hardware is 6.6%. Lower volume or idle candidates raise hardware allocation, so recalculate.

| Case 2 | Calculation | Cash CU |
|---|---|---:|
| Hardware allocation | 240÷12×12 | 240 |
| Electricity | 6×12 | 72 |
| Maintenance | 12×40 | 480 |
| Storage and backup | 10×12 | 120 |
| Labour | 68×40 | 2720 |
| Total | Twelve months | 3632 |

## Locate the bottleneck

Do not cut the unit price first. See where cash and credits went, then measure labour per accepted deliverable. A rising bill with no increase in keepers usually means rework; small cash spending with fast credit depletion usually means allowance rules; dominant labour means the acceptance and editing workflow needs redesign.

| Signal | Likely bottleneck | Next action |
|---|---|---|
| More calls, same acceptance count | Retries or unclear selection criteria | Calculate billed runs÷keepers; fix the brief |
| Credits run out first | Allowance mismatched to volume | Batch, reduce candidates or pause top-ups |
| Labour far exceeds call cost | Audition, repair or revision loops | Add acceptance gates and revision limits |
| Rising local unit cost | Lower utilisation or more upkeep | Recalculate allocation; consider hybrid cloud |
| Storage keeps growing | No retention for candidates or backups | Tier archives and test restoration regularly |

Rank sensitive inputs by financial impact × uncertainty. Candidate count, rework and labour hours usually deserve verification before tiny unit-price differences. Without billing samples, do not invent cent-level forecasts.

## Budget gates and stop conditions

Write budget gates into the project record before generation and execute them when triggered, rather than deciding from mood.

1. **Scope gate.** Freeze deliverables, versions, specifications, rights and allowed revisions. Estimate new requirements before accepting them.
2. **Pilot gate.** Spend a small share of budget and a fixed amount of time to verify acceptance rate, billing basis and export access. Do not open a full batch without an accepted sample.
3. **Per-item gate.** Set cash, credit and labour ceilings for each deliverable. If it still fails at the ceiling, repair manually, change route or reduce scope.
4. **Forecast gate.** Forecast “spent + committed + estimated remaining.” At 80% of budget with key acceptance incomplete, pause and seek a new approval instead of assuming the next few runs will succeed.
5. **Rights and privacy gate.** Do not release spending or material when source, use, voice consent or upload conditions remain unresolved. More quota cannot repair that rework.
6. **Closeout gate.** Reconcile cash, credits and hours separately, record discarded candidates and unused allowance, then update defaults for the next project. Use the full [delivery checklist](../delivery-qc/).

## Exercise: build a cost ledger for one song

Choose a ninety-second song and define a scope of “two finished versions, one revision and required stems.” Record the plan, billing unit, failure rules and rate limits, then fill the calculator with fictional values and test three rework/candidate scenarios. Real payment is unnecessary, but label every number as billing, terms, a time record or a teaching assumption.

Submit one cost table, one candidate-acceptance record and a gate decision. Pass when cash and credits are separate; failures, labour, storage and maintenance each have a row; unit cost can be recalculated for every deliverable; the largest bottleneck has evidence; and the stop condition produces an explicit “pause.” Then you are comparing the total cost of finishing work, not a platform's headline price.
:::
