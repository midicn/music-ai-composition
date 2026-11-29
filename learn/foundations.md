---
id: "learn/foundations"
site: "ai"
cat: "A"
title: "基础原理路径"
title_en: "Foundations Path"
summary: "从能力边界、概率生成到人机分工，用可核查判据判断 AI 能用在哪。"
summary_en: "From capability limits and probabilistic generation to human roles, decide where AI fits with checkable criteria."
level: "core"
tags: ["学习路径", "基础原理", "能力边界", "概率生成", "人机协作"]
tags_en: ["learning path", "foundations", "capability limits", "probabilistic generation", "human in the loop"]
alias: ["基础路径", "原理学习路径", "foundations path"]
order: 325
links: []
instances: []
sources:
  - https://github.com/facebookresearch/audiocraft
  - https://huggingface.co/docs/diffusers/en/using-diffusers/reusing_seeds
  - https://help.suno.com/en/
  - https://www.copyright.gov/ai/
example_mode: "references"
example_basis: "本页用可核查的能力边界判据、单变量对照记录与决策表作证据，不以曲目试听或合成器示意代替原理结论。"
updated: "2026-11-29"
---

::: zh
很多人对 AI 做音乐的第一印象来自几条惊艳演示，于是把"能生成一段"当成"什么都能交付"。基础原理要回答的恰恰相反：它在什么条件下可靠，什么情况下必须换路线，以及人应该在哪几步保留决定权。这条路径把能力边界、概率生成、人机分工和术语地图串起来，最后用一个可验收的小项目收口。

```image
{"src":"assets/images/when-not-to-use-ai.svg","alt":"当精确事件控制、权利、隐私、实时稳定或真人表达优先时，应改用非 AI 路线；图下方列出五类优先条件。","alt_en":"When precise event control, rights, privacy, real-time stability or human expression take priority, switch away from AI; five priority conditions are listed below.","caption":"自绘示意图：先判断该不该用，再决定怎么用。","caption_en":"Original diagram: decide whether to use AI before deciding how.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 这条路径教你什么

你会学会先说清一次任务到底要什么，再用能力边界判据筛掉不该交给 AI 的部分；理解种子、模型版本与随机性各自的作用，知道为什么同环境重复与跨环境一致是两种不同结论；在流程里标出人必须拍板的节点；最后独立完成一段可复核的最小交付。不需要编程或统计背景，但要愿意写记录、做对照、如实标注不确定项。建议每次 45 到 75 分钟，结课前完成一次三候选对照。原理入口见[AI 音乐能力边界](../../ai-music-capability-boundary/)与[概率生成基础](../../probabilistic-generation-basics/)。

## 开始前：定义你要交付什么

先写下用途、受众、时长、交付格式和验收人。没有这五项，后面所有"能不能用 AI"的判断都会变成口味之争。把硬约束单独列出：事件必须落在指定帧、素材不得离开本地、必须可商用、必须在某设备实时运行——任一条都可能是换路线的理由。术语不统一时先查[AI 音乐术语地图](../../ai-music-literacy-map/)，确保"分轨""循环""种子"说的是同一件事。

## 第一步：划能力边界

按[何时不该用 AI](../../when-not-to-use-ai/)的五类优先条件逐条核对：精确事件控制、权利、隐私、实时稳定、真人表达。命中任何一条，就把该部分从 AI 范围里移出去，交给编辑、真人演奏或固定素材。边界判据不是"这次生成得好不好"，而是"任务性质是否要求模型不擅长保证的东西"。把结论写成一句可复核的话，例如"口播避让要精确到帧，交给人工剪辑；氛围床可交给生成"。

## 第二步：理解随机与版本

读[概率生成基础](../../probabilistic-generation-basics/)：种子固定的是随机数起点，不是权重、预处理、精度或隐藏设置。同一次任务分别在"同环境重复"和"跨版本/跨设备"两种条件下测试，结论不能互相替代。做一次[种子复现实测](../../lab-seed-repeatability/)，三次输出都留存并记校验值；把未公开的设置标成未知，不猜值。做[能力边界判别实验](../../lab-capability-boundary/)时，一次只改一个变量，观察输出是否随该变量系统性变化。

## 第三步：标出人的决策点

用[人机协作决策点](../../human-in-the-loop-decisions/)把流程拆成"机器提议、人决定"和"人定义、机器执行"两类节点。至少保留四个决定权：验收条件、候选取舍、权利确认、最终交付。写清每个节点谁签字、依据什么记录；人味与表达取舍见[保留人味](../../preserving-human-expression/)。没有签字节点的流程，出问题时会找不到负责的人。

## 第四步：选模型前先对照

不要按名气选模型。用[模型选型对照实验](../../lab-model-selection/)固定同一任务，逐个对照输入形式、可控性、输出格式、权利与隐私条款；没有负面条件字段就别假设排除项生效。文本到音乐的能力差异见[文本生成音乐模型](../../text-to-music-models/)，选型流程见[AI 音乐工具地图](../../ai-music-tool-map/)。把对照结果写成决策表，而不是一句"某模型最好"。

## 第五步：具体案例，三十秒片头

一个 independ 短片要 30 秒片头，0–4 秒建立氛围，4–24 秒给口播留空间，24–30 秒落点收尾，交付立体声母版与可用分轨，素材不得离开本地。按边界判据：口播避让精确到帧，交给人工剪辑；氛围床可本地生成。按模型对照：选能本地运行、可固定种子、能导出分轨的路线。做三次同参数生成并记录，取结构稳定的一版进工程。这个案例的完整做法见[第一段可验证曲](../../project-first-verified-track/)。

## 第六步：失败案例与排查

- 把演示效果当能力承诺：回到任务性质，用边界判据重新筛，别用一次成功替代条件分析。
- 固定种子后声称跨版本逐位一致：那是两种结论，分别测试，别合并表述。
- 一次改多个变量却只记一个结论：回到单变量协议，重做对照并保留前后输出。
- 把平台许可当成著作权：平台允许导出不等于拥有底层权利，结论分开写。
- 全流程无人签字：补上验收、取舍、权利、交付四个决定节点与记录人。
- 术语理解不一致就开工：先查术语地图，统一"分轨""循环""种子"的定义。

## 第七步：权利、成本与归档

基础阶段就要把权利和成本记进同一份表：素材来源、生成平台条款日期、模型版本、人工修改、预计返工与硬件成本。权利结论见[AI 生成内容的版权](../../copyright-of-ai-output/)，成本口径见[成本地图](../../ai-api-cost-map/)，逐项检查见[单项目权利检查](../../lab-rights-check-one-project/)。把配方、三次输出、判定、条款截图和决定节点签字一起归档，半年后回来仍能复述当时为什么选这条路线。

## 结课项目：一份可复核的最小交付

选一个 30 到 90 秒的真实或虚构需求，完成：用途与硬约束清单；能力边界判定及被移出 AI 范围的部分；一次单变量对照记录；四个决定节点签字；权利与成本表；母版、分轨、工程与一页 readme。通过标准是：每项结论都有可核查依据；未公开设置标为未知；权利与平台许可分开写；第二个人只凭归档材料能复述你的路线选择；若对方需要追问你才能判断，就回去补记录。做到这些，你就不只是"会生成"，而是能判断何时该用、如何用、何时换路线。
:::

::: en
Most first impressions of AI music come from striking demos, so "it generated something" gets mistaken for "it can deliver anything". Foundations answers the opposite question: when is it reliable, when must you switch routes, and where must a human keep the deciding vote? This path links capability limits, probabilistic generation, human roles and a shared vocabulary, then closes with one checkable mini-delivery.

```image
{"src":"assets/images/when-not-to-use-ai.svg","alt":"When precise event control, rights, privacy, real-time stability or human expression take priority, switch away from AI; five priority conditions are listed below.","alt_en":"When precise event control, rights, privacy, real-time stability or human expression take priority, switch away from AI; five priority conditions are listed below.","caption":"Original diagram: decide whether to use AI before deciding how.","caption_en":"Original diagram: decide whether to use AI before deciding how.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What this path teaches

You will learn to state what a task actually requires, screen out parts that should not go to AI using capability criteria, understand what seeds, model versions and randomness each control, distinguish same-environment repeatability from cross-environment identity, mark the nodes where humans must decide, and finally complete one checkable minimal delivery. No programming or statistics background is needed, but you must be willing to write records, run comparisons and mark uncertainty honestly. Allow 45 to 75 minutes per session and finish one three-candidate comparison before the capstone. Start with [AI music capability boundaries](../../ai-music-capability-boundary/) and [probabilistic generation basics](../../probabilistic-generation-basics/).

## Before you start: define the delivery

Write down use, audience, duration, delivery format and acceptor first. Without these five, every "can AI do this" judgement becomes a matter of taste. List hard constraints separately: events must land on a specific frame, material may not leave the machine, commercial use is required, or it must run in real time on a given device. Any one can be a reason to switch routes. If terminology is unclear, check the [AI music literacy map](../../ai-music-literacy-map/) so stems, loops and seeds mean the same thing to everyone.

## Step 1: draw the capability boundary

Go through the five priority conditions in [when not to use AI](../../when-not-to-use-ai/): precise event control, rights, privacy, real-time stability and human expression. If any applies, move that part out of AI scope to editing, a live performance or fixed material. The criterion is not "did this generation turn out well" but "does the task demand something the model cannot guarantee". Write the conclusion as a checkable sentence, for example "narration ducking must be frame-accurate, so it goes to manual editing; the ambience bed may be generated".

## Step 2: understand randomness and versions

Read [probabilistic generation basics](../../probabilistic-generation-basics/): a seed fixes a random-number starting point, not weights, preprocessing, precision or hidden settings. Test the same task under two conditions—same-environment repeatability and cross-version or cross-device—and never merge the two conclusions. Run the [seed repeatability lab](../../lab-seed-repeatability/), keep all three outputs with checksums, and mark undisclosed settings as unknown rather than guessing. In the [capability boundary lab](../../lab-capability-boundary/), change one variable at a time and observe whether output shifts systematically with it.

## Step 3: mark human decision points

Use [human-in-the-loop decisions](../../human-in-the-loop-decisions/) to split the flow into "machine proposes, human decides" and "human defines, machine executes". Keep at least four decisions with humans: acceptance conditions, candidate selection, rights confirmation and final delivery. State who signs each node and on what record; see [preserving human expression](../../preserving-human-expression/) for taste and expression choices. A flow with no signing nodes leaves no accountable person when something goes wrong.

## Step 4: compare models before choosing

Do not choose by reputation. In the [model selection lab](../../lab-model-selection/), fix one task and compare input form, controllability, output format, rights and privacy terms one model at a time; if there is no negative-conditioning field, do not assume exclusions work. See [text-to-music models](../../text-to-music-models/) for capability differences and the [AI music tool map](../../ai-music-tool-map/) for the selection flow. Record the result as a decision table, not "model X is best".

## Step 5: worked case, a thirty-second opener

An independent short film needs a 30-second opener: 0–4s establish mood, 4–24s leave room for narration, 24–30s land the brand; deliver a stereo master with usable stems, and no material may leave the machine. By the boundary criteria, narration ducking must be frame-accurate and goes to manual editing; the ambience bed may be generated locally. By model comparison, choose a route that runs locally, fixes seeds and exports stems. Generate three times with the same parameters, keep the structurally stable take and bring it into the session. The full method is in [a first verifiable track](../../project-first-verified-track/).

## Step 6: failure cases and checks

- A demo was treated as a capability promise: return to task nature, re-screen with boundary criteria, and do not substitute one success for conditional analysis.
- Bit identity was claimed across versions after fixing the seed: those are two conclusions; test separately and describe them separately.
- Several variables changed but only one conclusion was recorded: return to the single-variable protocol and redo the comparison with both outputs kept.
- Platform permission was treated as copyright: export permission is not ownership of underlying rights; keep the conclusions separate.
- Nobody signed off anywhere: add the four decision nodes—acceptance, selection, rights, delivery—with records and names.
- Work started before terminology was aligned: check the literacy map and agree on stems, loops and seeds first.

## Step 7: rights, cost and archiving

From the start, keep rights and cost in one table: asset provenance, platform terms date, model version, human edits, expected rework and hardware cost. See [copyright of AI outputs](../../copyright-of-ai-output/) for rights conclusions, the [cost map](../../ai-api-cost-map/) for cost categories and the [single-project rights check](../../lab-rights-check-one-project/) for item-by-item checks. Archive the recipe, three outputs, verdict, terms screenshots and signed decision nodes together so that six months later you can still explain why you chose this route.

## Capstone: a checkable minimal delivery

Pick a real or fictional 30-to-90-second need and complete: a use and hard-constraint list; a capability-boundary verdict with the parts moved out of AI scope; one single-variable comparison record; four signed decision nodes; a rights and cost table; and a master, stems, session and one-page readme. Pass when every conclusion has checkable evidence, undisclosed settings are marked unknown, rights and platform permission are written separately, and a second person can restate your route choice from the archive alone. If they must ask you to decide, go back and add records. At that point you are not just able to generate—you can judge when to use AI, how to use it, and when to switch routes.
:::
