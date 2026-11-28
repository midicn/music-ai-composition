---
id: "ai-model-matrix"
site: "ai"
cat: "A"
title: "模型横向对照"
title_en: "A Model Comparison Matrix"
summary: "用十轴矩阵比较候选，先过六项硬门，再按项目需求评分。"
summary_en: "Compare candidates across ten axes, clear six hard gates, then score them against the project brief."
level: "core"
tags: ["模型对照", "选型", "可控性", "授权", "版本核验"]
tags_en: ["model comparison", "selection", "control", "licensing", "version verification"]
alias: ["模型矩阵", "横向对照", "model matrix"]
order: 121
links: ["[[glossary:timbre]]", "[[glossary:stems]]", "[[glossary:midi-protocol]]"]
instances: ["groove-000006 | 节奏网格与分轨编辑的入口，适合检查事件是否可逐项修改", "groove-000007 | 同一节奏材料的不同演绎，用于比较微时序与人性化", "mutopia-000622 | 旋律与结构参照，用于说明符号素材进入音频制作前的编辑价值"]
sources: ["https://huggingface.co/facebook/musicgen-small", "https://elevenlabs.io/docs/overview/capabilities/music"]
updated: "2026-11-28"
---

::: zh
## 矩阵不是排行榜

两个候选都叫“生成音乐”，可能一个只交立体声成品，另一个能导入 DAW 继续改。矩阵的第一步不是打分，而是把比较单位写清：**具体入口＋模型或版本＋账号档位＋使用地区＋核验日期**。少了任何一项，同名候选也可能不是同一件事。

本页是选型枢纽。先到[工具地图](../ai-music-tool-map/)按制作阶段找类别，再回这里排除候选；筛选顺序可对照[选型方法](../choosing-a-tool/)。下表的类别与虚构代表只讲方法，不宣称任何产品的当前能力，也不提供永久价格。

```image
{"src":"assets/images/choosing-a-tool.svg","alt":"模型横向对照矩阵以输入、输出、控制、时长、格式、部署、成本、权利、隐私和可复现为列，先淘汰硬门不合格候选，再比较通过者。","alt_en":"A horizontal model matrix compares input, output, control, duration, format, deployment, cost, rights, privacy and reproducibility, eliminating hard-gate failures before scoring survivors.","caption":"自绘示意图：把候选放进同一张矩阵，未知项不能当作通过。","caption_en":"Original diagram: place candidates in one matrix and never treat unknown cells as passes.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 十轴横向矩阵

每格只填三类内容：**已核验事实、实测结果、unknown**。宣传页能证明“有这个入口”，不能证明你的账号能导出、你的素材能上传或你的用途获准。证据优先取模型卡、接口文档、当前条款、许可文本和一次真实小样本导出。

| 轴 | 要填什么 | 证据与常见误判 |
|---|---|---|
| 输入 | 文本、歌词、MIDI、和弦、参考音频、人声；是否支持同时给多种条件 | 看接口参数和实际响应；“支持参考”不等于能精确复刻旋律 |
| 输出 | 整曲、器乐、人声、分轨、MIDI、工程；哪些能单独导出 | 必须打开文件检查；“有分轨”可能只是网页播放层 |
| 控制 | 方向、段落、小节、音符、音素、镜头点；哪些可手改 | 用一次修改测试；提示词里的段落名不是结构保证 |
| 时长 | 输入上限、单次输出、可续写长度、尾音与循环边界 | 记录实际版本和请求参数；不把历史上限当当前规格 |
| 格式 | WAV、MP3、MIDI、工程格式；采样率、位深、声道、起点对齐 | 在另一台电脑或独立播放器打开；文件后缀不等于内容正确 |
| 部署 | 云端、API、本地、宿主插件；硬件、网络、离线与批处理要求 | 本地要记录环境；“开源”不自动等于容易部署 |
| 成本 | 调用、订阅、买断、硬件、维护、人工返工与退出迁移 | 价格附核验日和档位；单次便宜不代表整次交付便宜 |
| 权利 | 输入授权、输出商用、发行、广告、署名、声音与采样许可 | 分层核对；付费不等于买断，生成也不等于取得版权 |
| 隐私 | 上传、留存、训练、删除、共享、地区与管理员访问 | 查数据条款和设置；服务器地区不等于全部处理辖区 |
| 可复现 | 模型标识、代码或接口版本、提示、种子、参数、文件与编辑记录 | 目标是过程可复核，不承诺跨版本波形完全相同 |

先横着读一行，确认候选解决同一个任务；再竖着读一列，找出交付风险。任何影响交付的空白都回到 unknown，并指定补证据的人。矩阵不是把宣传词抄进表格，而是把“据说”改写成可检查的条目。更细的版权边界见[AI 输出与版权](../copyright-of-ai-output/)，数据处理见[数据驻留与隐私](../ai-data-residency/)。

## 分清模型、产品、插件与 API

**模型**是算法与权重，决定接受什么条件、返回音频还是符号。**产品**把模型装进界面、账号、存储、套餐和导出流程；产品名不是模型名，升级产品也可能更换底层模型。**插件**把能力嵌入宿主，价值是少切窗口，但多了宿主、系统和离线授权依赖。

**API**是程序调用接口，不是音质等级。它适合批量、排队、重试和系统集成，代价是密钥、网络、任务状态、错误处理和预算。同一模型可以经网页、插件和 API 使用，三者的功能、配额、导出及条款未必一致。比较时分别建档，不能把某个档位的功能借给另一个入口。

## 六项硬门与评分

六项硬门是 delivery、control、files、rights、cost、privacy：交付物、控制、文件、权利、成本、隐私。每项只写 yes、no 或 unknown。**只有六项全 yes 才进入评分；no 淘汰，unknown 暂停并补证据。**高分不能抵消硬门失败，未知也不能默认放行。

```model-compare
{"title":"模型横向对照：硬门与评分","title_en":"Model matrix: hard gates and scoring","description":"六个虚构类别只演示筛选流程。未知项保持 unknown；只有本地 MIDI 候选六门全过，才能由你按同一项目实测评分。结果不是真实产品排名。","description_en":"Six fictional categories demonstrate screening only. Unknown stays unknown; only the local MIDI candidate clears every gate for you to score against the same project test. This is not a real-product ranking.","candidates":[{"id":"song-demo","name":"整曲 Demo（虚构）","name_en":"Song demo (fictional)","description":"快速得到带人声成品；修改深度、分轨、许可、费用和数据去向尚未核验。","description_en":"Fast vocal master; edit depth, stems, licensing, cost and data handling remain unverified.","gates":{"delivery":"yes","control":"unknown","files":"unknown","rights":"unknown","cost":"unknown","privacy":"unknown"}},{"id":"instrumental-cue","name":"器乐 Cue（虚构）","name_en":"Instrumental cue (fictional)","description":"可定时长并导出音频；输出广告权利仍待核验。","description_en":"Timed audio export is available in this exercise; advertising rights remain unverified.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"unknown","cost":"yes","privacy":"yes"}},{"id":"local-midi","name":"本地 MIDI（虚构）","name_en":"Local MIDI (fictional)","description":"教学设定：事件可编辑、文件可迁移，权利、成本与隐私均已假定核验通过。","description_en":"Teaching assumption: editable events and portable files, with rights, cost and privacy assumed verified.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"yes","cost":"yes","privacy":"yes"}},{"id":"singing-model","name":"歌声合成（虚构）","name_en":"Singing synthesis (fictional)","description":"歌词、音高与时值可改；声音授权尚未取得书面证据。","description_en":"Lyrics, pitch and timing are editable; written voice-rights evidence is still missing.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"unknown","cost":"yes","privacy":"yes"}},{"id":"cloud-separation","name":"云端分离（虚构）","name_en":"Cloud separation (fictional)","description":"能输出分轨；输入留存、删除、价格与授权均未核验。","description_en":"Produces stems; retention, deletion, pricing and licensing are all unverified.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"unknown","cost":"unknown","privacy":"unknown"}},{"id":"local-song","name":"本地整曲（虚构）","name_en":"Local song model (fictional)","description":"素材可留在本机，但只能整段生成，无法满足逐音符修改。","description_en":"Material stays local, but whole-section generation cannot meet note-level editing.","gates":{"delivery":"yes","control":"no","files":"yes","rights":"yes","cost":"yes","privacy":"yes"}}],"criteria":[{"id":"musical-fit","label":"音乐适配","label_en":"Musical fit","weight":2},{"id":"workflow-fit","label":"工作流适配","label_en":"Workflow fit","weight":1},{"id":"delivery-fit","label":"交付适配","label_en":"Delivery fit","weight":2},{"id":"repeatability","label":"可复现","label_en":"Repeatability","weight":1}]}
```

评分前，给候选同一份有权使用的输入、同一需求和相同预算，隐藏品牌并匹配响度。每项用 0–5 分：0 为不可用，3 为达到基本要求，5 为多次稳定达到且返工少；证据写进备注。加权均分是“分数×权重”之和除以权重之和，同分就并列。先看单项失败，再看均分；调权重必须为项目服务，不能为让偏爱候选获胜而调。方法见[生成结果评估量表](../evaluation-rubric/)。

## 版本核验、淘汰与退出

每次核验保存模型或检查点名称、代码提交、接口版本、账号档位、地区、条款与许可链接、核验日、导出文件和测试参数。先读[模型卡怎么读](../model-cards/)，再用一个二十秒样本确认输入、输出、时长和控制。接口能返回文件，不等于 DAW 能正确导入；还要检查起点、尾音、分轨对齐和命名。

候选出现以下情况应暂停或淘汰：硬门失败且无法补救；官方文档与实测冲突；关键功能停止维护；许可或数据条款改变；交付格式打不开；总成本超过预算；连续失败不能记录和复现。淘汰不是抹掉历史，而是移出常规推荐、标注日期与原因，保留旧结论供审计。退出时保存通用音频、MIDI、工程、原始候选、参数、许可与条款快照，并在另一台机器验证。具体做法见[退出与迁移](../ai-vendor-exit/)和[版本管理](../versioning-ai-projects/)。

## 三个案例的取舍

**歌曲 Demo。**今晚只要三个方向时，整曲路线更短；一旦客户要换和弦、替换声部或重录人声，就必须补分轨、MIDI 或工程。若只有立体声，应在报价和合同里写清后续修改等于重新制作，而不是承诺“随时能改”。

**三十秒器乐广告。**先写口播避让、品牌点和 15/6 秒剪版，再选器乐、MIDI 或音效路线。评分重点是定时长、可移动落点、干净尾音、无不需要的人声和交付格式。整曲候选即使好听，控制或文件门 unknown 也不能进盲听决赛。

**隐私敏感的分轨。**先证明输入不出机器，再比较本地分离模型。记录权重与代码许可、硬件、离线安装和批处理实测；“本地”只说明推理位置，不自动解决输入权利、输出许可或机器访问控制。云端候选在隐私门 unknown 时直接暂停。

## 练习：完成一张可交付矩阵

选两个真实入口，不要先写品牌冠军。为同一个“45 秒器乐、需分轨、第 24 秒落点、可离线、广告用途”任务填十轴矩阵，每格附证据或 unknown。再写六门结论，标出补证据负责人和截止日；只有全过者才进入盲听。

每候选用同一输入生成三次，记录版本、提示、种子、参数、费用和导出规格；随后要求缩短八小节并替换一个声部，比较是局部修改还是整首重来。按四项标准打 0–5 分，计算加权均分，保留同分并列。验收不是选出最高分，而是交付包能在另一台电脑打开、第 24 秒可对齐、分轨可编辑、权利和隐私证据齐全。最后导出评分报告，并按上面的淘汰规则写下保留、观察或退出的决定。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":120,"label":"模型对照节奏练习","label_en":"Model-comparison rhythm exercise","hint":"浏览器合成节奏，只用于比较同一事件网格在不同路线下的可编辑性；它不是模型输出。","hint_en":"A browser-synthesized grid for comparing event editability across routes; it is not model output."}
```

<div data-instances></div>
:::

::: en
## A matrix, not a leaderboard

Two candidates may both “generate music” while one returns only a stereo master and the other returns parts you can keep editing in a DAW. Start by defining the unit of comparison: **specific entry point + model or version + account tier + territory + verification date**. Omit any of these and the same product name may describe different capabilities.

This page is the selection hub. Locate categories by production stage in the [tool map](../ai-music-tool-map/), then return here to eliminate candidates; the [selection method](../choosing-a-tool/) supplies the screening order. Categories and fictional representatives below explain a method. They make no claim about current products and fix no permanent prices.

```image
{"src":"assets/images/choosing-a-tool.svg","alt":"模型横向对照矩阵以输入、输出、控制、时长、格式、部署、成本、权利、隐私和可复现为列，先淘汰硬门不合格候选，再比较通过者。","alt_en":"A horizontal model matrix compares input, output, control, duration, format, deployment, cost, rights, privacy and reproducibility, eliminating hard-gate failures before scoring survivors.","caption":"自绘示意图：把候选放进同一张矩阵，未知项不能当作通过。","caption_en":"Original diagram: place candidates in one matrix and never treat unknown cells as passes.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The ten-axis matrix

Every cell holds one of three things: a **verified fact, a measured result, or unknown**. A marketing page may establish that an entry point exists; it does not establish that your account can export it, your material may be uploaded or your use is permitted. Prefer model cards, API documentation, current terms, licence texts and one real sample export.

| Axis | What to record | Evidence and common mistake |
|---|---|---|
| Input | Text, lyrics, MIDI, chords, reference audio, voice; whether conditions can be combined | Check parameters and responses; “reference supported” does not mean exact melody reproduction |
| Output | Song, instrumental, vocal, stems, MIDI, session; what exports separately | Open the files; “has stems” may mean only browser playback layers |
| Control | Direction, sections, bars, notes, phonemes, picture hits; what can be edited manually | Run one revision; section names in a prompt do not guarantee structure |
| Duration | Input limit, output length, continuation limit, tails and loop boundaries | Record the actual version and request; never carry a historical limit forward as current |
| Format | WAV, MP3, MIDI, session format; sample rate, bit depth, channels and alignment | Open elsewhere; a file extension does not prove correct contents |
| Deployment | Cloud, API, local, host plug-in; hardware, network, offline and batch requirements | Record the local environment; open source does not mean easy deployment |
| Cost | Calls, subscription, purchase, hardware, maintenance, human rework and exit | Date and tier every price; a cheap single run may make an expensive delivery |
| Rights | Input permission, commercial output, release, advertising, credit, voice and sample licences | Check each layer; payment is not a buyout and generation does not confer copyright |
| Privacy | Upload, retention, training, deletion, sharing, territory and administrator access | Read data terms and settings; server location is not the whole processing jurisdiction |
| Reproducibility | Model identifier, code or API version, prompt, seed, settings, files and edit log | Aim for reviewable process, not identical waveforms across versions |

Read across a row to confirm that candidates address the same task, then down a column to find delivery risks. Any consequential blank returns to unknown, with a named owner for evidence. A matrix turns “supposedly” into checkable statements; it does not copy promotional language. See [copyright of AI output](../copyright-of-ai-output/) for rights boundaries and [data residency and privacy](../ai-data-residency/) for data handling.

## Separate models, products, plug-ins and APIs

A **model** is the algorithm and weights that determine accepted conditions and whether the return is audio or symbols. A **product** wraps a model in an interface, account, storage, plan and export flow; product and model names differ, and a product upgrade may replace the underlying model. A **plug-in** embeds capability in a host, reducing window switches while adding host, operating-system and offline-licensing dependencies.

An **API** is a programming interface, not a sound-quality tier. It suits batching, queues, retries and system integration, at the cost of keys, networks, job state, error handling and budgets. One model may be available through a web page, plug-in and API with different features, quotas, exports and terms. Create separate records rather than borrowing one tier's capabilities for another entry point.

## Six hard gates, then scoring

The six gates are delivery, control, files, rights, cost and privacy. Each accepts yes, no or unknown. **Only six yes answers reach scoring; no eliminates, and unknown pauses the candidate pending evidence.** A high score cannot offset a failed gate, and unknown never defaults to pass.

```model-compare
{"title":"模型横向对照：硬门与评分","title_en":"Model matrix: hard gates and scoring","description":"六个虚构类别只演示筛选流程。未知项保持 unknown；只有本地 MIDI 候选六门全过，才能由你按同一项目实测评分。结果不是真实产品排名。","description_en":"Six fictional categories demonstrate screening only. Unknown stays unknown; only the local MIDI candidate clears every gate for you to score against the same project test. This is not a real-product ranking.","candidates":[{"id":"song-demo","name":"整曲 Demo（虚构）","name_en":"Song demo (fictional)","description":"快速得到带人声成品；修改深度、分轨、许可、费用和数据去向尚未核验。","description_en":"Fast vocal master; edit depth, stems, licensing, cost and data handling remain unverified.","gates":{"delivery":"yes","control":"unknown","files":"unknown","rights":"unknown","cost":"unknown","privacy":"unknown"}},{"id":"instrumental-cue","name":"器乐 Cue（虚构）","name_en":"Instrumental cue (fictional)","description":"可定时长并导出音频；输出广告权利仍待核验。","description_en":"Timed audio export is available in this exercise; advertising rights remain unverified.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"unknown","cost":"yes","privacy":"yes"}},{"id":"local-midi","name":"本地 MIDI（虚构）","name_en":"Local MIDI (fictional)","description":"教学设定：事件可编辑、文件可迁移，权利、成本与隐私均已假定核验通过。","description_en":"Teaching assumption: editable events and portable files, with rights, cost and privacy assumed verified.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"yes","cost":"yes","privacy":"yes"}},{"id":"singing-model","name":"歌声合成（虚构）","name_en":"Singing synthesis (fictional)","description":"歌词、音高与时值可改；声音授权尚未取得书面证据。","description_en":"Lyrics, pitch and timing are editable; written voice-rights evidence is still missing.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"unknown","cost":"yes","privacy":"yes"}},{"id":"cloud-separation","name":"云端分离（虚构）","name_en":"Cloud separation (fictional)","description":"能输出分轨；输入留存、删除、价格与授权均未核验。","description_en":"Produces stems; retention, deletion, pricing and licensing are all unverified.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"unknown","cost":"unknown","privacy":"unknown"}},{"id":"local-song","name":"本地整曲（虚构）","name_en":"Local song model (fictional)","description":"素材可留在本机，但只能整段生成，无法满足逐音符修改。","description_en":"Material stays local, but whole-section generation cannot meet note-level editing.","gates":{"delivery":"yes","control":"no","files":"yes","rights":"yes","cost":"yes","privacy":"yes"}}],"criteria":[{"id":"musical-fit","label":"音乐适配","label_en":"Musical fit","weight":2},{"id":"workflow-fit","label":"工作流适配","label_en":"Workflow fit","weight":1},{"id":"delivery-fit","label":"交付适配","label_en":"Delivery fit","weight":2},{"id":"repeatability","label":"可复现","label_en":"Repeatability","weight":1}]}
```

Before scoring, give candidates the same authorised input, brief and budget; hide brands and match loudness. Score each criterion from 0 to 5: 0 is unusable, 3 meets the basic requirement, and 5 meets it repeatedly with little rework. Put evidence in the notes. The weighted mean is the sum of score times weight divided by the sum of weights; ties remain ties. Inspect failed dimensions before averages. Change weights to serve the project, never to make a favourite win. See the [generation evaluation rubric](../evaluation-rubric/).

## Verify versions, retire candidates and retain an exit

For every check, save the model or checkpoint name, code commit, API version, account tier, territory, terms and licence links, verification date, export files and test settings. Start with [how to read a model card](../model-cards/), then use a twenty-second sample to confirm input, output, duration and control. A successful API response does not prove a correct DAW import; also inspect start points, tails, stem alignment and names.

Pause or retire a candidate when a hard gate fails without remedy, documentation conflicts with measurement, a key capability is unmaintained, licensing or data terms change, exports will not open, total cost exceeds budget, or repeated failures cannot be logged and reproduced. Retirement is not deletion: remove the candidate from routine recommendations, date and explain the decision, and retain the old conclusion for audit. Save common audio, MIDI, sessions, original candidates, settings, licences and terms snapshots; verify them on another machine. See [exit and migration](../ai-vendor-exit/) and [version management](../versioning-ai-projects/).

## Three cases, three trade-offs

**Song demo.** A whole-song route is shorter when three directions are needed tonight. As soon as the client must change harmony, replace a part or re-record a vocal, add stems, MIDI or the session. If only stereo exists, state in the estimate and contract that later changes mean a new production rather than promising it is “always editable”.

**Thirty-second instrumental ad.** Write narration space, the brand hit and 15/6-second cutdowns before choosing instrumental, MIDI or effect tools. Score exact duration, a movable hit, clean tails, absence of unwanted vocals and delivery format. Even a good whole-song candidate stays out of the listening final while control or files remain unknown.

**Privacy-sensitive stems.** Prove that inputs never leave the machine before comparing local separation models. Record code and weight licences, hardware, offline installation and batch tests. “Local” describes inference location; it does not settle input rights, output licensing or machine access. Pause any cloud candidate whose privacy gate is unknown.

## Exercise: complete a deliverable matrix

Choose two real entry points without naming a winner. For one brief—45-second instrumental, stems required, hit at second 24, offline operation, advertising use—fill all ten axes with evidence or unknown. Record the six gate results, an owner and deadline for missing evidence; only full passes enter blind listening.

Generate three times per candidate from the same input, logging version, prompt, seed, settings, cost and export specifications. Then request eight fewer bars and one replaced part to test local editing against whole-song regeneration. Score the four criteria from 0 to 5, calculate weighted means and retain ties. Acceptance is not the highest average: the package must open on another computer, align at second 24, offer editable stems and include complete rights and privacy evidence. Export the scoring report and record a keep, observe or exit decision using the retirement rules above.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":120,"label":"模型对照节奏练习","label_en":"Model-comparison rhythm exercise","hint":"浏览器合成节奏，只用于比较同一事件网格在不同路线下的可编辑性；它不是模型输出。","hint_en":"A browser-synthesized grid for comparing event editability across routes; it is not model output."}
```

<div data-instances></div>
:::
