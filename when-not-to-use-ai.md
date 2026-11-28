---
id: "when-not-to-use-ai"
site: "ai"
cat: "H"
title: "何时不该用 AI"
title_en: "When Not to Use AI"
summary: "用六道闸门判断何时该换工具"
summary_en: "Six gates for deciding when to choose another tool"
level: "core"
tags: ["判断", "录音", "版权", "伦理", "隐私", "交付"]
tags_en: ["judgement", "recording", "copyright", "ethics", "privacy", "delivery"]
alias: ["不该用 AI", "工具边界", "limits of AI", "when not to use AI"]
order: 11
links: ["[[glossary:music-copyright]]", "[[glossary:public-domain]]", "[[glossary:master-rights]]"]
instances: []
sources: ["https://elevenlabs.io/use-policy", "https://suno.com/privacy/"]
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论制作路线的决策框架，需要依据项目控制要求、授权与隐私证据、运行时验收和原始资料判断；生成一段音乐不能证明素材可上传、输出可商用或来源可核验。"
---

::: zh
“何时不用 AI”不是给技术划禁区，而是给项目选更可控的路线。生成器擅长给候选，不天然擅长兑现每个约束。先写交付物，再过六道闸门；硬约束不满足，就换用 DAW、MIDI、采样器、实录或人工研究。通过闸门只说明值得试用，不代表结果合格。

## 六道闸门：先排除，再比较

把“必须做到”与“有更好”分开。前者是准入门槛，不能用好听抵消；后者才进入成本与体验比较。六类情形都不必全中，命中一类就应暂停自动生成，先找替代路线。

| 闸门 | 要问的问题 | 不满足时的替代路线 |
|---|---|---|
| 精确事件控制 | 每个重音、音高、长度和切点能否逐项编辑并验收？ | MIDI、谱面、采样器、音频剪辑 |
| 权利与隐私 | 输入、声音和输出是否有允许本次用途的明确依据？ | 自制素材、已清权录音、本地处理 |
| 实时稳定 | 断网、低延迟和重复运行时会不会失效？ | 预渲染音频、宿主插件、现场备份 |
| 真人表达 | 作品价值是否来自具体人物的决定、演奏或在场？ | 真人演奏、演唱、主持与即兴 |
| 传统工具更快 | 手动完成是否比生成、筛选和返工更省总工时？ | 直接写、弹、录、剪 |
| 可验证来源 | 引用内容能否回到原始乐谱、录音或权威记录？ | 查原始资料、咨询专家、标注未知 |

## 精确事件控制：把“差不多”改成可验收

如果第 12 小节必须落指定重音，第 18 秒必须收掉混响尾，提示词里的“准确”只是愿望。在时间线上逐项核对起点、音高、力度、长度与格式；修一处是否牵动全曲；拿不到分轨或 MIDI 时，能否在工期内改完。若只能反复重生，小修改就成了抽奖。

给乐手的谱、必须能弹的 riff、逐帧对齐的短 cue，优先用符号 MIDI、记谱或实录。AI 可给节奏动机或音色参考，最终事件由可编辑工具落地。控制粒度不足时，换工具比继续修饰提示词更便宜。

## 权利与隐私：把“能上传”当成独立问题

声音好听，不等于有权上传母带、客户素材或未公开 demo；条款允许输出，也不等于客户拥有所需权利。先确认素材来源、声音同意、数据处理方式、输出用途与披露要求。法律辖区、平台版本和合同约定都要核对，本文不是法律意见。

没有明确依据时，不用“只生成一小段”绕过问题。改用自制演奏、相应许可素材或经评估的本地流程；本地运行也不自动清除输入素材的权利限制。权利与隐私边界应在生成前写进需求单。

## 实时稳定：交付的是运行结果，不是试听惊喜

直播、展览和现场演出要验收延迟、断网、资源占用、长时运行与故障切换。云端生成受网络、队列、套餐和模型更新影响，一次成功不能证明整晚稳定。需要即时触发或连续播放时，优先预渲染、循环素材、宿主采样器或确定性插件。

提前准备离线副本与人工接管，在实际场地跑完整流程。若必须现场生成，先定义超时后的静音、备用轨或人工演奏。可预测的朴素声音，通常比不可预测的惊喜更适于作业系统。

## 真人表达：让作者身份与作品事实一致

当作品承诺某位乐手的演奏、某位歌手的诠释或一次不可重复的现场，生成替代品改变的就是作品事实。比赛、考试、要求真人演奏的专辑，应按规则由人完成。AI 可协助排练、记录或不影响该承诺的辅助层。

表达也属于普通人。纪念录音、家庭口述、文化仪式中的装饰音，可能需要当事人同意和语境理解。不只问“像不像”，还要问“谁有权决定它如何被使用”。需要透明时，具体说明哪部分由谁制作或生成。

## 传统工具更快：计算返工，不只计算生成

三十秒独奏，乐手录两遍可能比调几十次提示词更快；按钮音效直接合成或剪辑也可能更省事。比较总工时：沟通、上传、等待、筛选、修改、分轨、清权与归档都算。候选不能编辑时，初稿省下的时间往往在后期归还。

设止损点，例如两轮生成仍不满足硬条件就换路线。保留可用的音符、节奏或声音设计，在 DAW 中完成，不必把项目改造成适合模型的形式。

## 可验证来源：不要让流畅叙述冒充证据

制作历史节目、纪录片或音乐教育内容时，日期、作品编号、引文和归属必须能回到原始资料。流畅的 AI 介绍不能替代乐谱首页、馆藏记录、正式出版物或可追溯录音。把待核事实列成表，记录来源、页码或时间码、核对人与日期；查不到就标注未知。

来源凭证说明制作过程，但不自动证明版权归属或事实正确。引用 AI 概述要继续追到原始来源；无法核验的细节宁可删除。可追溯比叙述完整更重要。

```image
{"src":"assets/images/when-not-to-use-ai.svg","alt":"当精确事件控制、权利、隐私、实时稳定或真人表达优先时，应使用传统工具或人工流程。","alt_en":"Use conventional tools or human workflows when precise event control, rights, privacy, real-time stability or human expression takes priority.","caption":"自绘示意图：不用 AI 是选择更可控的生产方式。","caption_en":"Original diagram: choosing not to use AI can be the more controllable production decision.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 四个案例：把闸门放进项目

**广告。** 三十秒成片还要剪成十五秒、六秒，品牌落点与口播避让不能漂。先用时间线写死事件，再决定是否用 AI 探索音色。AI 适合做参考，最终重音、尾音和切版用音频或 MIDI 对齐；上传客户素材前确认授权与保密条款。详见[三十秒广告](../work-30s-ad/)。

**游戏。** 成品歌不等于可交互资产。循环接缝、任意小节切换、分层触发、内存与运行稳定性必须先验收，再谈风格。可用生成寻找素材方向，但最终由宿主中间件、采样器和预渲染文件控制；实际引擎中的表现优先于展示版。

**录音。** 客户要的是可修改、可补录的表演，不是一次偶然好听的整轨。先录节奏组与主奏，保留分轨、工程和原始文件；需要更多质感时，再用 AI 做不影响权利与表演事实的辅助。若交付合同禁止生成，就整条路径都不用。

**现场演出。** 灯光、视觉和音乐需要共享触发信号时，稳定与接管优先。预渲染曲目、硬件采样器和本地插件更容易测试；生成系统只作为经过完整彩排的辅助层。准备离线备份和失败时的静音或人工方案，不能把网络成功率交给观众承担。

## 自检表：生成前写答案

- [ ] 交付物、时长、格式、分轨和不可妥协的事件是否已写清？
- [ ] 每个硬约束是否有可执行验收，而不是“更好听”？
- [ ] 输入、声音、输出与用途的权利依据是否齐全？
- [ ] 数据会上传到哪里，保留多久，谁能访问？
- [ ] 实时场景是否做过断网、超时与长时运行测试？
- [ ] 真人表演、比赛规则或客户承诺是否要求人工完成？
- [ ] 手动完成的总工时是否更少，返工上限是多少？
- [ ] 事实、引文与归属能否追溯到原始资料？
- [ ] 失败时改用哪种工具，谁接管，备用资产在哪里？
- [ ] 使用范围、披露方式和条款核对日是否已记录？

任何答案停在“不知道”，就先补证据或换路线。不用 AI 不是失败，而是承认不同工具掌握不同控制面。把精确交给 MIDI，把现场交给经过测试的系统，把表达交给有权决定的人，把生成留给真正能节省返工的环节。
:::

::: en
“When not to use AI” is not a forbidden zone. It is a more controllable route for a project. Generators offer candidates but do not automatically honour constraints. Define the deliverable, pass six gates, then switch to a DAW, MIDI, sampler, recording or human research if a hard requirement fails. Passing only makes a trial worthwhile; it does not make the output acceptable.

## Six gates: eliminate before comparing

Separate “must achieve” from “nice to have.” The former is an admission requirement that a pleasing sound cannot compensate for; only the latter belongs in a cost-and-experience comparison. You do not need to trigger every category. One is enough reason to pause automatic generation and find another route.

| Gate | Question to ask | Alternative when it fails |
|---|---|---|
| Precise event control | Can every accent, pitch, duration and edit point be individually controlled and checked? | MIDI, notation, sampler, audio editing |
| Rights and privacy | Is there a clear basis for this use of the input, voice and output? | Self-made material, cleared recordings, local processing |
| Real-time stability | Will it survive latency, disconnection and repeated operation? | Rendered audio, host plug-ins, live backup |
| Human expression | Does the work depend on a particular person’s decisions, performance or presence? | Human performance, singing, hosting, improvisation |
| Conventional tools are faster | Is manual work cheaper in total hours than generation, selection and rework? | Write, play, record or edit directly |
| Verifiable sources | Can claims be traced to original scores, recordings or authoritative records? | Consult originals, ask experts, mark unknowns |

## Precise event control: replace “almost” with acceptance

If bar 12 needs a particular accent and the reverb tail must end at 18 seconds, “accurate” in a prompt is only a wish. Check onsets, pitches, velocities, durations and formats on the timeline. Does one edit disturb the whole piece? Without stems or MIDI, can the required changes fit the schedule? If the only method is repeated generation, small changes become a lottery.

Scores, playable riffs and frame-aligned cues belong in symbolic MIDI, notation or live recording. AI can suggest motifs or timbres, while editable tools place final events. When control granularity is insufficient, changing tools is cheaper than polishing prompts.

## Rights and privacy: treat upload permission separately

A good sound does not establish permission to upload masters, client material or an unreleased demo. Terms allowing output do not give a client the rights they need. Check provenance, voice consent, data handling, output use and disclosure. Verify jurisdiction, platform version and contract terms; this page is not legal advice.

Do not use “only a short generation” to bypass missing permission. Choose self-made performances, appropriately licensed material or an assessed local workflow. Local processing does not remove input restrictions. Put rights and privacy boundaries in the brief before generation.

## Real-time stability: deliver operation, not a lucky audition

For streams, installations and live shows, acceptance includes latency, disconnection, resource use, long runs and failure handling. Cloud generation depends on networks, queues, plans and model updates; one success cannot prove a stable evening. For immediate triggering or continuous playback, prefer rendered files, loops, host samplers or deterministic plug-ins.

Prepare an offline copy and human takeover, then test the whole workflow at the venue. If generation must happen live, define silence, a backup track or human performance on timeout. Predictable plain sound usually serves an operational system better than surprise.

## Human expression: keep authorship and facts aligned

When a work promises a particular musician’s performance, a singer’s interpretation or an unrepeatable live event, substitution changes the facts. Competitions, exams and albums sold on human performance must follow their rules with people doing the promised work. AI may help with rehearsal, documentation or auxiliary layers that leave the promise intact.

Expression also belongs to ordinary people. Memorial recordings, family oral histories and cultural ornaments may require consent and context. Ask not only “does it sound similar?” but “who decides how this is used?” When transparency is needed, identify who made or generated each part.

## Conventional tools are faster: count rework, not just generation

For a thirty-second solo, two takes may be faster than dozens of prompt adjustments; a button sound may be quicker to synthesize or cut. Count total hours: briefing, upload, waiting, selection, revision, stems, clearance and archiving. When candidates cannot be edited, initial time savings are repaid in post-production.

Set a stop-loss rule, such as switching after two generations that still fail hard requirements. Keep useful notes, rhythms or sound design and finish in the DAW. Do not reshape the project around the model.

## Verifiable sources: fluency is not evidence

For historical programmes, documentaries and music education, dates, work numbers, quotations and attributions must lead back to originals. Fluent AI prose cannot replace a score’s first page, a catalogue record, a formal publication or a traceable recording. List facts awaiting verification with source, page or timecode, reviewer and date. Mark what cannot be found.

Provenance credentials document process but do not prove ownership or accuracy. Follow an AI summary back to original sources and remove unverifiable details. Traceability matters more than a complete-sounding narrative.

```image
{"src":"assets/images/when-not-to-use-ai.svg","alt":"当精确事件控制、权利、隐私、实时稳定或真人表达优先时，应使用传统工具或人工流程。","alt_en":"Use conventional tools or human workflows when precise event control, rights, privacy, real-time stability or human expression takes priority.","caption":"自绘示意图：不用 AI 是选择更可控的生产方式。","caption_en":"Original diagram: choosing not to use AI can be the more controllable production decision.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Four cases: apply the gates to projects

**Advertising.** A thirty-second film also needs fifteen- and six-second cutdowns, while the brand hit and narration space must not drift. Fix events on the timeline first, then decide whether AI is useful for exploring timbres. Generation can provide references, but accents, tails and cutdowns should be aligned in audio or MIDI. Confirm permission and confidentiality before uploading client material. See the [thirty-second ad](../work-30s-ad/).

**Games.** A finished song is not an interactive asset. Accept loop seams, arbitrary bar switches, layer triggering, memory and runtime stability before discussing style. Generation may help discover material directions, but host middleware, samplers and rendered files should control the result. Behaviour in the actual engine outranks a polished demonstration.

**Recording.** When a client wants a modifiable performance that can be supplemented, not an accidentally pleasing stereo take, record the rhythm section and lead parts first. Preserve stems, the session and original files. Use AI for auxiliary texture only when rights and the facts of the performance remain intact. If the contract forbids generation, do not use it anywhere in that route.

**Live performance.** When lighting, visuals and music share trigger signals, stability and takeover come first. Rendered tracks, hardware samplers and local plug-ins are easier to test; a generation system belongs only in a fully rehearsed auxiliary layer. Prepare an offline backup and a silent or human fallback. Do not make the audience carry the network success rate.

## Self-check: answer before generating

- [ ] Are the deliverable, duration, formats, stems and non-negotiable events written down?
- [ ] Does every hard requirement have an executable acceptance test rather than “sounds better”?
- [ ] Is the rights basis complete for the input, voice, output and intended use?
- [ ] Where will data be uploaded, how long is it retained and who can access it?
- [ ] Has the real-time scenario been tested for disconnection, timeout and long runs?
- [ ] Do human-performance promises, competition rules or client terms require a person?
- [ ] Is manual work faster in total hours, and what is the rework limit?
- [ ] Can facts, quotations and attributions be traced to original sources?
- [ ] Which tool takes over on failure, who operates it and where is the backup asset?
- [ ] Are the use scope, disclosure method and terms check date recorded?

If any answer is “we do not know,” gather evidence or change routes. Not using AI is not a failure; it recognises that different tools provide different control. Leave precision to MIDI, live operation to a tested system, expression to the people entitled to decide, and generation to the places where it genuinely reduces rework.
:::
