---
id: "learn/mastery"
site: "ai"
cat: "A"
title: "从零到独立交付"
title_en: "From Zero to Independent Delivery"
summary: "一条纵向主线，从判断该不该用走到独立完成可复核的交付。"
summary_en: "One through-line, from deciding whether to use AI at all to independently delivering a checkable result."
level: "core"
tags: ["学习路径", "纵向主线", "独立交付", "全流程", "复盘"]
tags_en: ["learning path", "through-line", "independent delivery", "end to end", "review"]
alias: ["独立交付路径", "从零到交付", "mastery path", "纵向主线"]
order: 326
links: []
instances: []
sources:
  - https://help.suno.com/en/
  - https://github.com/facebookresearch/audiocraft
  - https://huggingface.co/docs/diffusers/en/using-diffusers/reusing_seeds
  - https://www.copyright.gov/ai/
  - https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/
example_mode: "references"
example_basis: "本页是贯穿路径，按交付顺序串接各专题的可核查判据、验收清单与条款证据，不靠曲目试听或合成器示意替代结论。"
updated: "2026-12-01"
---

::: zh
这条路径不是第十个平铺专题，而是把已有条目按一次真实交付的时间顺序串成主线。前九条路径按主题并列，读者常常知道每一步在哪里，却不知道下一步该接什么、何时算完成。主线从判断该不该用开始，到接单与复盘结束；每一步只回答本步的决定，细节交给对应专题，不在本页复制。读法是按顺序走完十步，每步留下产出物和判据再进下一步；某步卡住时顺着链接读完整条目，补完带着产出物回到主线。

```image
{"src":"assets/images/song-demo-path.svg","alt":"从需求、提示、生成、筛选到编辑和交付的六步学习路径，每一步都有产出物和验收点。","alt_en":"A six-step learning path from brief and prompt through generation, selection, editing and delivery, with a checkable output at every step.","caption":"自绘示意图：每一轮只改一个变量，先确认能用、能改、权利清楚。","caption_en":"Original diagram: change one variable at a time and confirm usability, editability and rights first.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 这条主线怎么走

这条主线按交付顺序走十步：判断、brief、素材、挑选、修补、复现、权利、交付、接单复盘。每一步都先说清做什么、为什么放在这个位置、完成判据是什么，再给出通往专题的路径。它不替代专题：想深钻某一步，顺着链接读完整条目，回来时带着产出物而不是笔记。完成判据是你能用一句话说出下一阶段的目标、上一阶段的产出和当前验收点，并能解释为什么这一步必须排在前面。起步时先读[基础原理路径](../foundations/)补齐能力边界与随机性的底层判断。

## 先判断该不该用 AI

这一步把需求的硬约束逐条核对：事件是否要精确到帧、素材能否离开本地、是否必须可商用、是否要在指定设备实时运行、是否要求真人表达。命中任何一条，就把该部分移出 AI 范围，交给编辑、真人演奏或固定素材。放在第一步，是因为路线选错后每一步都白做，而这是唯一能让整条主线改道的关口。完成判据是一句可复核的结论，写明哪部分交给 AI、哪部分不交、依据哪条硬约束。逐条判据见[何时不该用 AI](../../concept-when-not-to-use/)，硬约束最密集的影视与游戏场景见[影视视频路径](../film-video/)与[游戏音频路径](../game-audio/)。

## 写第一份 brief

把用途、受众、时长、结构、声音、输入、交付、验收八项写成一页文档，先冻结需求再生成。放在判断之后，是因为确认了 AI 能做的范围，才有必要把共同验收标准写清楚；没有 brief，后面挑候选只会变成口味之争。完成判据是第二个人只读这份文档就能独立判断一条候选是否合格，且硬约束单独列出。字段与模板见[音乐 Brief 模板](../../music-brief-template/)。

## 出第一段可用素材

按冻结的 brief 生成候选，固定模型版本与种子，一次只改一个变量，并留下参数记录。放在 brief 之后，是因为先拿到能用的最小素材，才谈得上挑选和修补；直接追求成品会掩盖问题。完成判据是至少三条候选可回放，每条都有版本、种子与提示词记录，其中一条结构稳定。完整歌曲流程见[歌曲 Demo 路径](../song-demo/)。

## 学会挑：盲听与单变量

把候选等电平、去标识、随机排序后独立打分，拒绝时写明理由；复测时只改一个变量，保留前后版本。放在素材之后，是因为挑错底子，后面修得再好也是在错误的素材上修。完成判据是有一份盲听记录和至少一条写明理由的拒绝记录，单变量复测能说明该变量是否真的起作用。评分维度与复核流程见[评估路径](../evaluation/)。

## 修结构、换掉 AI 味最重的层

导出分轨，先做 Solo 与串音检查，再整理增益、平衡与空间，把 AI 味最重的一层换成真人演奏或更合适的素材，最后才做母带。放在挑选之后，是因为源头的错误不能靠母带掩盖，结构性问题要在编辑阶段解决。完成判据是替换层能单独回放，替换前后有对照记录，合奏、单声道与播放系统复核通过。分轨编辑细节见[分轨混音](../../mixing-ai-stems/)，再往下接[制作人 DAW 路径](../producer-daw/)与[声音设计路径](../sound-design/)。

## 让结果可复现

给每条候选记录提示词版本、模型版本、种子、参数与条款日期，把配方、输出和判定一起归档。放在修结构之后，是因为交付后返工或换人接手时，能否复现取决于此刻的记录而不是记忆。完成判据是第二个人只凭归档材料就能重跑出结构相近的一条候选，且未公开设置标为未知而不是猜值。做法见[提示词版本管理](../../project-prompt-versioning/)，本地与 API 混合流水线的版本键见[API 与本地路径](../api-local/)。

## 权利与署名

逐项核对用途、素材来源、声音同意、模型条款、署名披露与地域期限，任一未知进入待确认，任一否即阻断。放在交付前，是因为这是最后一道硬门：平台允许导出不等于拥有著作权，也不等于不侵权。完成判据是权利表每一项都有证据来源与日期，平台许可与著作权结论分开写，署名要求落到交付物中。完整判断见[商业权利路径](../commercial-rights/)。

## 交付清单

按对方用途导出母版、分轨、工程与无损备份，统一命名，写清单、readme 与来源记录，复听后归档。放在权利之后，是因为交付不是把文件发出去，而是让对方能复现和再编辑；漏分轨或许可记录会被退回。完成判据是清单逐项可勾选、命名不含歧义、复听通过，第二个人能按清单独立完成一次交付。模板见[交付清单模板](../../delivery-manifest-template/)。

## 接单与复盘

用验收闸门复核本次交付的四维打分与决定节点，记录返工原因、成本与耗时，把可复用的配方沉淀为模板。放在最后，是因为主线到此闭环：复盘把一次成功变成下次可交付的能力。完成判据是一页复盘记录写清哪些判据有效、哪些预估失真、下一轮改哪一个变量，并能据此更新 brief 模板。闸门做法见[候选验收闸门](../../project-evaluation-gate/)。
:::

::: en
This path is not a tenth parallel topic; it threads existing entries into one main line in the order of a real delivery. The first nine paths sit side by side by subject, so readers often know where each step lives but not what comes next or when it counts as done. The main line starts with whether to use AI at all and ends with taking the job and reviewing it. Each step answers only its own decision and hands details to the matching specialty path without copying that content here. Walk the ten steps in order, leaving an output and a verdict at each before moving on; if a step stalls, follow its link and return with an output rather than notes.

```image
{"src":"assets/images/song-demo-path.svg","alt":"从需求、提示、生成、筛选到编辑和交付的六步学习路径，每一步都有产出物和验收点。","alt_en":"A six-step learning path from brief and prompt through generation, selection, editing and delivery, with a checkable output at every step.","caption":"自绘示意图：每一轮只改一个变量，先确认能用、能改、权利清楚。","caption_en":"Original diagram: change one variable at a time and confirm usability, editability and rights first.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to walk this main line

The main line runs ten steps in delivery order: decide, brief, material, select, repair, reproduce, rights, deliver, review. Each step states what to do, why it sits where it does, and what counts as done, then points to a specialty path. It does not replace those paths: go deep through the links and come back with an output, not notes. Pass when you can say in one sentence the next stage's goal, the previous stage's output and the current acceptance point, and explain why this step must come first. Start with the [foundations path](../foundations/) for the underlying judgement on capability limits and randomness.

## Decide first whether to use AI at all

Check the hard constraints one by one: must events land on a specific frame, may material leave the machine, is commercial use required, must it run in real time on a given device, or is a human performance required? If any applies, move that part out of AI scope to editing, a live player or fixed material. This sits first because a wrong route wastes every later step, and it is the only gate that can reroute the whole line. Pass when you have one checkable sentence naming what goes to AI, what does not, and which hard constraint decided it. The criteria are in [when not to use AI](../../concept-when-not-to-use/); the densest constraints appear in the [film and video path](../film-video/) and the [game audio path](../game-audio/).

## Write your first brief

Write purpose, audience, duration, structure, sound, inputs, delivery and acceptance into a one-page document, and freeze the requirements before generating. This follows the decision step because only after confirming what AI may do does it make sense to fix shared acceptance criteria; without a brief, choosing candidates degenerates into a matter of taste. Pass when a second person can judge a candidate's eligibility from the document alone, with hard constraints listed separately. The fields and template are in [the music brief template](../../music-brief-template/).

## Produce the first usable material

Generate candidates against the frozen brief, fix the model version and seed, change one variable at a time, and log the parameters. This follows the brief because you need a usable minimum before selection and repair make sense; chasing a finished master early hides faults. Pass when at least three candidates can be replayed, each with a version, seed and prompt record, and one is structurally stable. The full song workflow is in the [song demo path](../song-demo/).

## Learn to choose: blind listening and one variable

Level-match the candidates, de-identify and randomise them, score independently, and write reasons for every rejection; retest with only one variable changed and keep both versions. This follows material production because a wrong base cannot be rescued by later repairs. Pass when you have a blind-listening record and at least one rejection with a written reason, and a one-variable retest shows whether that variable actually mattered. Dimensions and review flow are in the [evaluation path](../evaluation/).

## Fix structure and replace the most AI-sounding layer

Export stems, run solo and bleed checks first, then set gain, balance and space, replace the most AI-sounding layer with a live performance or a better-fitting asset, and only then master. This follows selection because faults at the source cannot be hidden by mastering and structural problems must be solved at the editing stage. Pass when the replacement layer plays back on its own, before-and-after records exist, and ensemble, mono and playback-system checks pass. Stem editing details are in [mixing AI stems](../../mixing-ai-stems/), then continue to the [producer DAW path](../producer-daw/) and the [sound design path](../sound-design/).

## Make the result reproducible

Record the prompt version, model version, seed, parameters and terms date for every candidate, and archive the recipe with its outputs and verdicts. This follows the repair step because after delivery or a handover, reproducibility depends on records made now, not on memory. Pass when a second person can rerun a structurally similar candidate from the archive alone and undisclosed settings are marked unknown rather than guessed. See [prompt versioning](../../project-prompt-versioning/), and the version keys for local and API pipelines in the [API and local path](../api-local/).

## Rights and credit

Check use, asset provenance, voice consent, model terms, credit disclosure and territory one by one; anything unknown waits and any no blocks release. This sits just before delivery because it is the last hard gate: platform permission to export is not copyright ownership and not a guarantee of non-infringement. Pass when every rights-table item has a dated evidence source, platform permission and copyright conclusions are written separately, and credit requirements are carried into the deliverables. The full judgement is in the [commercial rights path](../commercial-rights/).

## The delivery manifest

Export the master, stems, session and a lossless backup to match what the recipient will actually do, use consistent names, write the manifest, readme and provenance record, review by listening, then archive. This follows the rights step because delivery means enabling the other side to reproduce and re-edit, not just sending files; missing stems or licence records get returned. Pass when every manifest item can be ticked, names are unambiguous, review passes, and a second person can complete a delivery from the manifest alone. The template is in [the delivery manifest template](../../delivery-manifest-template/).

## Take the job and review the project

Use the acceptance gate to recheck the four-dimension scores and signed decision nodes, record rework causes, cost and time, and turn reusable recipes into templates. This comes last because the line closes here: review turns one success into a repeatable capability. Pass when a one-page review states which criteria worked, which estimates were off, which single variable to change next round, and updates the brief template accordingly. The gate method is in [the candidate acceptance gate](../../project-evaluation-gate/).
:::
