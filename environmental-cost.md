---
id: "environmental-cost"
site: "ai"
cat: "G"
title: "算力与环境"
title_en: "Compute and Environment"
summary: "生成有算力成本，规模一上来，账单与环境账都要算"
summary_en: "Generation costs compute, and at scale both the invoice and the environmental bill arrive"
level: "core"
tags: ["算力", "能耗", "批量", "小模型"]
tags_en: ["compute", "energy", "batching", "small models"]
alias: ["算力成本", "能耗", "compute cost"]
order: 8
links: []
instances: []
sources:
  - https://www.iea.org/reports/energy-and-ai
  - https://docs.codecarbon.io/3.3/explanation/methodology/
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论生成任务的资源与环境影响，需要依据能耗研究和实际任务测量记录；音乐时长或编制试听不能代替硬件功耗、运行时间和碳强度数据。"
---

::: zh
生成一首歌要耗电，训练一个模型更耗。厂商很少公布单次生成的能耗，公开数字又常把训练与推理混在一起。对使用者来说，能做的不是精确核算，而是减少浪费，并在对外的环保说法上保持诚实。本页不提供曲目试听或合成音作证据，因为一段 MIDI 的时长与编制无法说明硬件功耗、运行时间、数据中心效率或电网碳强度；判断只依据能耗研究方法、可复算的记录步骤与自绘核验清单。

## 难点在哪：为什么算不清

环境账比账单更难算清，有三个原因。第一，公开的能耗数字通常指训练总耗电，而用户日常触发的是推理，两者不在同一量级也不在同一时间尺度。第二，同一任务在不同显卡、不同数据中心、不同电网下排放差别很大，跨地区平均值没有意义。第三，厂商统计边界不一致，有的算上机房制冷与水电使用效率，有的只算设备功耗。因此本页不给出任何单次生成的碳排放数字，也不宣称某种路线“零碳”。可行的做法是把自己能控制的变量记下来：生成次数、任务时长、模型大小、是否批量、是否复用缓存。口径见[调用成本与配额](../ai-api-cost-map/)。

## 读者前提与学习目标

前提：你能看到自己任务的生成次数与运行时长，并能访问项目里的中间文件。学完后你应能做到四件事：区分训练与推理的边界；列出影响单次任务能耗的三个主要变量；用批处理与缓存减少无效生成；对外声明时只说可核查的具体措施，不作无依据的环保承诺。

## 它怎么运转：成本来自哪里

成本大致跟三件事走，时长、声部密度、迭代次数。生成三分钟立体声比生成三十秒单声道贵得多；一次出八个候选再挑一个，等于八倍推理。训练是集中一次的大开销，推理是分散持续的小开销，用户量一大，后者总量可能超过前者。机房的水与电、显卡的生产与报废也要计入总账，但这些数字依赖具体电网与设备，跨地区差别很大，不能拿一个平均值套所有服务。局部优化通常来自三个方向：缩短输出、提高一次通过率、复用已有结果。把“想清楚再生成”当成第一道节能措施，比换供应商更可控。

## 可执行步骤

1. 写清提示词再点生成，别用抽卡代替思考；把需求与验收条件先写进项目记录。
2. 批量任务集中跑，避免反复冷启动；同一批使用相同模型与参数时，资源利用率更高。
3. 能本地跑的小模型就本地跑：短素材、单声部、循环类需求，小模型常常够用。
4. 定长输出，需要三十秒就不要生成三分钟再剪；时长直接乘以推理成本。
5. 缓存与复用，同一段背景音乐不必每个视频重新生成；给缓存键带上模型版本。
6. 项目结束删掉不用的中间文件与云端副本，并记录删除范围。
7. 对外宣传避免“绿色 AI”“零碳”这类没有依据的说法，改为说明具体措施与核验日期。
8. 真要比较服务，先问清对方统计的是训练还是推理、包含哪些环节，再决定是否比较。

| 变量 | 可控制的动作 | 记录方式 |
|---|---|---|
| 生成次数 | 先写提示、设一次通过率门槛 | 任务历史导出 |
| 输出时长 | 按用途定长，不生成后硬剪 | 工程时长与导出规格 |
| 模型大小 | 小需求用小模型 | 模型名与版本快照 |
| 批与缓存 | 集中运行、带版本键复用 | 缓存键与命中记录 |
| 生命周期 | 删除中间文件与云副本 | 删除清单与日期 |

## 图示：环境主张的核验清单

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：把一段背景音乐的需求压缩三次

一个短视频项目最初的需求是“生成三分钟氛围音乐，每个视频各出一条”。先按定长输出改为三十秒，推理时长降到约十分之一。再把八个视频共用的同一段背景音乐改为一次生成并缓存，缓存键带上模型版本，生成次数从八次降到一次。最后把需求里的“大编制管弦”改为两件 synth 加一层 pad，按小模型路线本地渲染短循环。三次改动都不改变最终听感目标，却把无效生成压到接近零。对外说明只写这三件具体措施与核验日期，不写“低碳”“零碳”等无法依据的形容。若改用别的供应商，先确认其统计边界与本页口径是否一致，再比较。

## 失败案例与排查

- 用抽卡代替提示：候选数量暴涨，先冻结需求与验收条件，再生成。
- 生成三分钟再剪成三十秒：时长直接计费，改为按用途定长输出。
- 每个视频重复生成同一段：加缓存与版本键，复用前确认模型版本未变。
- 引用“绿色 AI”宣传却没有数据源：改为列具体措施、统计边界与核验日期。
- 拿跨地区平均碳强度套本地项目：改用可查的本地电网数据，或明确标注未知。
- 把平台许可当成版权保证：平台许可不等于著作权，也不等于不侵权；本页的数字主张同样需要核验，详见[模型卡怎么读](../model-cards/)。

## 练习与验收标准

选一个真实的短视频配乐需求，记录原始生成次数与时长，再做两轮压缩。交付一张前后对照表、一份缓存键说明、一段对外措辞。验收标准是：时长与生成次数都有原始记录；缓存键含模型版本并注明命中条件；小模型替代方案保留了可核查的听感验收；对外措辞只描述具体措施与核验日期，没有无依据的环保承诺；所有跨服务比较都先写明统计边界。做到这些，你算的是自己能负责的账，而不是转述厂商的口号。授权与披露的核验方式见[署名与披露](../attribution-and-disclosure/)。
:::

::: en
Generating a track draws power, and training a model draws far more. Vendors rarely publish the energy of a single generation, and public figures often blur training with inference. A user cannot audit this precisely, but can cut waste and stay honest in any environmental claim. This page offers no track audition or synthesised sound as evidence, because a MIDI file's duration and instrumentation say nothing about hardware power, runtime, data-centre efficiency or grid carbon intensity; the evidence is limited to energy-accounting methods, reproducible logging steps and an original verification checklist.

## Where it gets hard: why the account is unclear

Environmental accounting is harder than billing for three reasons. First, published energy figures usually describe total training consumption, while users trigger inference, which is a different order of magnitude and a different time scale. Second, the same task on different accelerators, in different data centres, on different grids produces very different emissions, so cross-region averages are meaningless. Third, vendors draw boundaries differently: some include cooling and power usage effectiveness, others count device draw only. This page therefore gives no per-generation carbon figure and claims no route is “zero carbon”. The practical approach is to record the variables you control: generation count, task duration, model size, whether work was batched and whether results were reused. See [API cost and quotas](../ai-api-cost-map/) for the accounting basis.

## Prerequisites and learning goals

You need visibility into your task count and runtime, plus access to the project's intermediate files. By the end you should be able to separate training from inference boundaries; list the three main variables affecting a task's energy; reduce useless generation with batching and caching; and make public claims that state only verifiable measures and no unfounded promises.

## How it runs: where the cost comes from

Cost tracks three things: duration, density and iterations. Three minutes of stereo costs much more than thirty seconds of mono, and asking for eight candidates to keep one means eight times the inference. Training is one large concentrated expense, inference is many small continuous ones, and at volume the second can outweigh the first. Water and power at the data centre, plus the manufacture and disposal of accelerators, belong in the total as well, but those figures depend on a specific grid and a specific machine, vary widely by region, and cannot be averaged across all services. Local optimisation usually comes from three directions: shorter output, higher first-pass acceptance and reuse of existing results. Treating “think before you generate” as the first efficiency measure is more controllable than switching vendors.

## Executable steps

1. Write the prompt properly before pressing generate, and do not use the slot machine in place of thought; freeze requirements and acceptance criteria in the project record first.
2. Batch jobs and avoid repeated cold starts; a batch using the same model and parameters uses resources more efficiently.
3. Run a small local model where it is enough, since short, monophonic and loop-based needs rarely require the largest one.
4. Fix output length: thirty seconds of need should not produce three minutes of audio to trim, since duration multiplies inference cost.
5. Cache and reuse: one background cue does not need regenerating per video; include the model version in the cache key.
6. Delete unused intermediates and cloud copies when a project ends, and record the deletion scope.
7. In public claims, avoid “green AI” and “zero carbon” without evidence, and state concrete measures with verification dates instead.
8. If you must compare providers, ask whether the number covers training or inference and which stages before deciding it is comparable.

| Variable | Controllable action | How to record |
|---|---|---|
| Generation count | Write prompts first, set a first-pass threshold | Task-history export |
| Output length | Fix length by use, do not trim long renders | Session length and export spec |
| Model size | Use a small model for small needs | Model name and version snapshot |
| Batch and cache | Run together, reuse with version keys | Cache keys and hit records |
| Lifecycle | Delete intermediates and cloud copies | Deletion list and date |

## Diagram: verification checklist for environmental claims

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: compress one background cue three times

A short-video project starts with “generate three minutes of ambient music, one per video.” First, fix output length at thirty seconds, cutting inference time to about one tenth. Next, generate one background cue for eight videos and cache it with a versioned key, reducing generations from eight to one. Finally, replace “large orchestral scoring” with two synths plus a pad and render a short loop locally on a small model. None of the three changes alters the intended listening result, yet useless generation falls to near zero. The public note states only those three measures and a verification date, without “low carbon” or “zero carbon” claims. When switching providers, first confirm that their accounting boundary matches this page's before comparing.

## Failure cases and troubleshooting

- Slot-machine prompting: candidate counts explode; freeze requirements and acceptance criteria before generating.
- Generating three minutes to cut thirty seconds: duration is billed; fix length by intended use.
- Regenerating the same cue for every video: add a cache with a version key and confirm the model version has not changed before reuse.
- Quoting “green AI” with no data source: replace it with concrete measures, accounting boundaries and verification dates.
- Applying a cross-region average carbon intensity to a local project: use a verifiable local grid figure, or mark the value as unknown.
- Treating platform terms as a copyright guarantee: platform terms are not copyright ownership and not a guarantee of non-infringement; numeric claims on this page need verification too, see [how to read a model card](../model-cards/).

## Exercise and acceptance criteria

Take a real short-video scoring request, log the original generation count and duration, then make two rounds of reduction. Submit a before-and-after table, a cache-key note and a public-wording draft. Pass when original counts and durations are recorded; cache keys include model version and hit conditions; the small-model substitute keeps a checkable listening criterion; the public wording states only specific measures and verification dates with no unfounded environmental promise; and every cross-service comparison states its accounting boundary first. Then you are accounting for what you control rather than repeating a vendor slogan. For rights and disclosure checks see [attribution and disclosure](../attribution-and-disclosure/).
:::
