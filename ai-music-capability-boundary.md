---
id: "ai-music-capability-boundary"
site: "ai"
cat: "A"
title: "AI 音乐能力边界"
title_en: "Capability Boundaries of AI Music"
summary: "先判断任务是否需要精确控制与权利证据，再决定用不用 AI。"
summary_en: "Decide whether a task needs precise control and rights evidence before choosing AI."
level: "core"
tags: ["能力边界", "选型", "可控性", "权利", "人工流程"]
tags_en: ["capability boundary", "selection", "control", "rights", "human workflow"]
alias: ["何时不用 AI", "AI 不适合", "capability boundary"]
order: 279
links: []
instances: []
sources:
  - https://github.com/facebookresearch/audiocraft
  - https://help.suno.com/en/
  - https://stability.ai/guides/stable-audio-3-prompt-guide
updated: "2026-11-29"
example_mode: "references"
example_basis: "本页讨论 AI 音乐何时让位于传统工具或人工流程，需要按具体交付物核对事件控制、权利、隐私与稳定性；普通曲目试听只能说明成品好听，不能证明某个边界成立，因此以官方文档、流程步骤与自绘图为证据。"
---

::: zh
生成一段动听的音乐越来越容易，难的是判断这段音乐能不能进入交付流程。当任务要求逐事件控制、可撤回的权利、离线稳定或真人表达优先时，路线选择往往不是挑哪个模型，而是决定不用生成式 AI。本页给出一套可执行的边界判断，让不用 AI 成为有依据的生产决定，而不是保守或偷懒。

## 读者前提与学习目标

前提是你已能写出交付物、时长、格式和验收口径，并且知道生成式音乐、符号编辑和人工演奏不是同一件事。目标是读完后能在五分钟内判断某个任务该走生成、传统工具还是混合路线，同时给出理由与证据。不必先学完提示词技巧，反而要先学会在什么时候停手：一条走错路线的任务，再好的提示也救不回来。

## 图示：能力边界的五道闸

```image
{"src":"assets/images/when-not-to-use-ai.svg","alt":"当精确事件控制、权利、隐私、实时稳定或真人表达优先时，应使用传统工具或人工流程。","alt_en":"Use conventional tools or human workflows when precise event control, rights, privacy, real-time stability or human expression takes priority.","caption":"自绘示意图：不用 AI 是选择更可控的生产方式。","caption_en":"Original diagram: choosing not to use AI can be the more controllable production decision.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：从需求到路线决定

按顺序做，不要跳到试听。

1. 写清交付物：给谁听、在哪播放、时长、格式、版本数、修改次数和截止日。写不出来就不能判断边界。
2. 逐项问五个硬边界：精确事件控制、权利、隐私、实时稳定、真人表达。每项只写是、否或未知。
3. 任一项为否或未知，就暂停生成路线，改为传统工具、人工流程或混合路线；未知必须先补证据，不能默认通过。
4. 做一次最小可行验证：只用一小段输入，检查真实导出、可编辑性和权利文件，而不是看宣传页。
5. 记录决定：写清模型或版本、账号档位、地区、核验日、拒绝理由和复查触发条件，存档供审计。

## 五项硬边界的核对清单

| 边界 | 触发条件 | 更稳妥的路线 |
|---|---|---|
| 精确事件控制 | 某一秒必须有鼓点、和弦或镜头落点，且要能逐项手改 | DAW、MIDI 编辑、人工编写 |
| 权利 | 输入来自客户、第三方录音或需撤回的授权，输出用途尚未写明 | 人工流程加书面授权，先清权再生成 |
| 隐私 | 素材不得出本机，或涉及未公开的人声与身份 | 本地工具或完全人工流程 |
| 实时稳定 | 直播、游戏、交互场景需要每次响应一致且可回退 | 预制素材加确定性播放逻辑 |
| 真人表达 | 作品价值依赖特定演奏者的语气、口音或署名 | 真人演奏与录音，AI 只做辅助整理 |

这张表不是能力排名，而是止损规则：一项触发就足以改变路线。更细的工具比较见[工具地图](../ai-music-tool-map/)和[选型方法](../choosing-a-tool/)。

## 具体案例：三十秒广告的落点

客户要一条三十秒器乐，品牌落点固定在第 24 秒，还要交付十五秒和六秒剪版。生成路线可以很快给出三种情绪方向，适合在提案阶段听气氛；但它不能保证第 24 秒的落点逐次一致，也不能保证剪版切点干净。

可行做法是混合路线：先用生成得到情绪与配器参考，再由人在 DAW 或 MIDI 里重建事件、锁定落点、写出剪版切点，最后按投放规格验收响度。生成在这里是灵感来源，不是交付主体。如果客户只要求氛围样片、不要求精确落点，走纯生成路线反而更短。

## 失败案例与排查

| 症状 | 常见原因 | 排查与修正 |
|---|---|---|
| 宣传页写着支持某功能，实际账号导不出 | 把产品入口当成可用能力，或忽略账号档位与地区 | 用同一账号做一次小样本导出，记录版本与核验日 |
| 试听片段很好听，进入剪辑却发现无法局部改 | 把成品质量当成可编辑性 | 要求分轨、MIDI 或工程，再做一次局部修改测试 |
| 权利或隐私项无人确认就进入批量 | 把未知当成通过，或以为付费即买断 | 回到清单逐项补证据，任一项未知就暂停批量 |
| 直播或游戏里每次听起来都不一样 | 把概率生成放进需要确定性响应的环节 | 改为预制素材加固定播放逻辑，保留回退版本 |

## 易变事实与核验日

模型功能、套餐、导出格式、条款和处理地区都会变化，因此本页不写永久价格或固定功能清单。所有易变事实按核验日 2026-11-29 记录，并保存模型或版本名、代码提交、接口版本、账号档位、地区、条款链接和导出样本。核验日过久、文档与实测冲突、或关键能力停止维护时，重新跑一遍边界清单，不要沿用旧结论。

## 相邻主题与互链

能力边界决定要不要进入生成流程；[AI 音乐术语地图](../ai-music-literacy-map/)帮你把需求翻译成可核对的词；[人机协作决策点](../human-in-the-loop-decisions/)说明哪些环节必须保留人工；[AI 输出与版权](../copyright-of-ai-output/)解释为什么权利边界不能靠试听判断。选型时这几页按顺序读，比直接比较模型名字更有效。

## 练习与验收标准

选一个真实任务，按步骤写出交付物与五项边界的结论，标注每项证据来自文档、实测还是教学假设，再决定路线并做一次最小可行验证。验收标准是：五项没有空白；未知项没有被当成通过；拒绝理由可复查；决定里写有核验日和复查触发条件；最小验证用的输入与导出都能复现。做到这些，你就能说清为什么不用 AI，而不是只说它不好用。
:::

::: en
Generating a pleasant piece of music is getting easier; deciding whether it can enter your delivery pipeline is not. When a task requires event-level control, revocable rights, offline stability or the primacy of human expression, the choice is often not which model to use but whether to use generative AI at all. This page gives an executable boundary test so that declining AI becomes a reasoned production decision rather than caution or laziness.

## Reader prerequisites and learning goals

The prerequisite is that you can already state the deliverable, duration, format and acceptance criteria, and that you know generative music, symbolic editing and human performance are not interchangeable. The goal is to decide within five minutes whether a task goes to generation, conventional tools or a hybrid route, with reasons and evidence. Learning prompt tricks is secondary; learning when to stop is primary, because a task on the wrong route cannot be rescued by a better prompt.

## Diagram: five gates of capability boundaries

```image
{"src":"assets/images/when-not-to-use-ai.svg","alt":"当精确事件控制、权利、隐私、实时稳定或真人表达优先时，应使用传统工具或人工流程。","alt_en":"Use conventional tools or human workflows when precise event control, rights, privacy, real-time stability or human expression takes priority.","caption":"自绘示意图：不用 AI 是选择更可控的生产方式。","caption_en":"Original diagram: choosing not to use AI can be the more controllable production decision.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Actionable steps: from brief to route decision

Work in order; do not jump straight to listening.

1. Write the deliverable: who listens, where it plays, duration, format, version count, allowed revisions and deadline. Without this, boundaries cannot be judged.
2. Ask the five hard boundaries one by one: precise event control, rights, privacy, real-time stability and human expression. Each answer is yes, no or unknown.
3. If any answer is no or unknown, pause the generation route and switch to conventional tools, a human workflow or a hybrid route. Unknown requires evidence; it never defaults to pass.
4. Run one minimal viability check: use a short input and inspect the actual export, editability and rights documents, not a marketing page.
5. Record the decision: model or version, account tier, territory, verification date, rejection reason and a trigger for review; archive it for audit.

## Checklist for five hard boundaries

| Boundary | Trigger condition | Safer route |
|---|---|---|
| Precise event control | A drum hit, chord or picture cue must land at an exact second and be editable item by item | DAW, MIDI editing, human composition |
| Rights | Inputs come from a client, third-party recording or revocable consent, and output use is still undefined | Human workflow with written permission; clear rights before generating |
| Privacy | Material must not leave the machine, or involves unreleased voices and identities | Local tools or a fully human workflow |
| Real-time stability | Live, game or interactive settings require identical, reversible responses each time | Prebuilt assets with deterministic playback logic |
| Human expression | The value depends on a particular performer's phrasing, accent or credit | Human performance and recording; AI only assists with organisation |

This table is a stop rule, not a capability ranking: one trigger is enough to change the route. For a closer tool comparison, see the [tool map](../ai-music-tool-map/) and the [selection method](../choosing-a-tool/).

## Concrete case: a hit point in a thirty-second ad

A client wants a thirty-second instrumental with the brand hit fixed at second 24, plus fifteen- and six-second cutdowns. A generation route can quickly propose three moods, which is useful for pitching atmosphere; it cannot guarantee that the hit lands identically at second 24 or that cutdown points stay clean.

A workable route is hybrid: use generation for mood and instrumentation reference, then have a person rebuild the events in a DAW or MIDI, lock the hit and write the cutdown points, and finally check loudness against the placement specification. Generation is the inspiration source, not the deliverable. If the client only wants an atmosphere sample with no exact cue, a pure generation route is actually shorter.

## Failure case and troubleshooting

| Symptom | Likely cause | Check and fix |
|---|---|---|
| A marketing page claims a feature but the actual account cannot export it | Product entry confused with usable capability, or tier and territory ignored | Run one small export on the same account; record version and verification date |
| A preview sounds good but cannot be edited locally in detail | Audio quality confused with editability | Require stems, MIDI or a session, then test one local revision |
| Rights or privacy were never confirmed before batch work | Unknown treated as pass, or payment mistaken for a buyout | Return to the checklist and add evidence; pause the batch while any item is unknown |
| A live or game cue sounds different every time | Probabilistic generation used where deterministic response is required | Switch to prebuilt assets with fixed playback logic and keep a reversible version |

## Volatile facts and verification date

Model features, plans, export formats, terms and processing regions all change. This page therefore fixes no permanent price or feature list. Every volatile fact is recorded against verification date 2026-11-29 together with the model or version name, code commit, API version, account tier, territory, terms link and export sample. If the date is stale, documentation conflicts with measurement, or a key capability is unmaintained, rerun the boundary checklist instead of carrying forward an old conclusion.

## Related topics and cross-links

Capability boundaries decide whether to enter a generation workflow at all. The [AI music literacy map](../ai-music-literacy-map/) helps translate a brief into checkable terms; [human-in-the-loop decision points](../human-in-the-loop-decisions/) marks the stages that must keep a person; [copyright of AI output](../copyright-of-ai-output/) explains why rights boundaries cannot be settled by listening. Read these in order before comparing model names.

## Exercise and acceptance criteria

Take one real task, write the deliverable and conclusions for all five boundaries, label each piece of evidence as documentation, measurement or teaching assumption, then decide the route and run one minimal viability check. Pass when no item is blank, unknown items were not treated as pass, the rejection reason is reviewable, the decision carries a verification date and a review trigger, and the check input and export can be reproduced. Then you can explain why not to use AI, rather than merely saying it is not good enough.
:::
