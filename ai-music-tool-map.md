---
id: "ai-music-tool-map"
site: "ai"
cat: "A"
title: "工具地图"
title_en: "A Map of the Tools"
summary: "沿八阶段制作链定位工具，按输入输出与控制需求选型。"
summary_en: "Map tools across eight production stages, then choose by input, output and control needs."
level: "core"
tags: ["工具地图", "八阶段制作链", "工作流", "选型", "AI"]
tags_en: ["tool map", "eight-stage workflow", "workflow", "selection", "AI"]
alias: ["工具地图", "AI 工具", "八阶段制作链", "tool map"]
order: 1
links: ["[[glossary:daw]]", "[[glossary:stems]]", "[[glossary:midi-protocol]]"]
instances: ["groove-000006 | 节奏网格与分轨编辑的入口，适合检查事件是否可逐项修改", "groove-000007 | 同一节奏材料的不同演绎，用于比较微时序与人性化", "mutopia-000622 | 旋律与结构参照，用于说明符号素材进入音频制作前的编辑价值"]
sources: ["https://github.com/facebookresearch/audiocraft", "https://elevenlabs.io/docs/overview/capabilities/music", "https://deepmind.google/models/lyria/", "https://stability.ai/stable-audio", "https://help.suno.com/en/", "https://docs.acestudio.ai/", "https://github.com/MoonInTheRiver/DiffSinger", "https://github.com/magenta/magenta", "https://github.com/facebookresearch/demucs", "https://www.izotope.com/en/products/rx.html", "https://www.izotope.com/en/products/ozone/engineers", "https://y.qq.com/tme_studio/index.html", "https://tianyin.music.163.com/editor/", "https://platform.mureka.ai/docs/"]
updated: "2026-11-28"
---

::: zh
## 为什么工具地图不是排行榜

“用 AI 做音乐”不是打开一个网站，而是把需求变成可验收的文件。有人需要三分钟歌曲 Demo，有人只要一个能改的鼓组，还有人必须让素材留在本机。这些目标没有共同冠军，只有不同位置的工具。

本页讲**流程与接缝**：每一步吃什么、吐什么、到哪里必须换工具。横向比较输入、输出、可控性和授权，请继续读[模型横向对照](../ai-model-matrix/)；那一页负责过筛，本页负责把过筛后的工具接成生产线。下列名称只作类别例子，不表示排名。功能类别依据官方文档，入口核验日为 **2026-11-28**；版本、价格、套餐、许可和导出格式须查对应档案，并在交付前复查。

## 八阶段制作链

先画链，再买工具。每一阶段都应有输入、输出和验收人，缺一项就会把返工推给下一步。

```image
{"src":"assets/images/ai-music-tool-map.svg","alt":"从需求、提示、生成、筛选到分轨、编辑、混音和交付的八节点 AI 音乐制作流程。","alt_en":"An eight-stage AI music workflow from brief and prompting through generation, selection, stems, editing, mixing and delivery.","caption":"自绘示意图：工具会变化，但流程与验收维度保持稳定。","caption_en":"Original diagram: tools change, while workflow stages and acceptance dimensions remain stable.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

| 阶段 | 输入 → 输出 | 代表工具或做法 | 边界与验收 |
|---|---|---|---|
| 1 需求 | 用途、时长、参考 → Brief、cue 表 | 人工简报、表格、传统笔记 | 写清受众、禁项、口播位与交付规格 |
| 2 提示与控制 | Brief、歌词、和弦 → 参数、模板 | 提示模板、和弦约束、参考音频 | 先固定一个变量，不把长提示当保证 |
| 3 生成 | 文本、旋律或音频 → 候选音频/MIDI | Suno、MusicGen、Lyria、Magenta | 记录模型与参数；先生成多个方向 |
| 4 筛选 | 候选 → 入选版本、问题清单 | 盲听、评分表、人工编辑 | 看结构、发音、接缝，不只听音色 |
| 5 结构化 | 成品或旋律 → 分轨、MIDI、声部 | Demucs、ACE Studio、DAW | 检查串音、量化、命名与起点对齐 |
| 6 编辑修复 | 分轨、干声 → 修整后的素材 | RX、DAW、人工演奏 | 保留处理前副本；防止修音抹掉表情 |
| 7 混音母带 | 分轨、参考 → 混音、母带 | Ozone、DAW、传统效果器 | 按投放目标检查动态、单声道与真峰值 |
| 8 交付归档 | 工程、分轨 → 指定格式与记录 | DAW、文件检查、来源清单 | 每个文件实际打开；条款和版本随包保存 |

这不是必须做八次 AI 生成。器乐短片可能从第三阶段直接到第七阶段；歌曲 Demo 若只需成品，可跳过拆轨，但素材来源和授权记录不能跳。

## 四类输入输出，八种工作

按数据形态先分四类，能避免把“能生成音频”误当成“能进入工程”。同一产品可能跨类，能力仍要以具体入口和导出结果为准。

| 输入输出族 | 覆盖工作 | 代表例子 | 适用边界 |
|---|---|---|---|
| 文本/条件 → 音频 | 整曲、器乐与音效 | Suno、Lyria；MusicGen、AudioGen、Stable Audio | 整曲适合快速 Demo；器乐和音效更适合素材层，但旋律、剪辑点和长度仍要验收 |
| 音频 → 音频 | 续写、编辑、分离、修复 | Eleven Music、Stable Audio；Demucs、iZotope RX | 参考不等于复刻；分离不是原始录音，修复过度会伤及瞬态与空间 |
| 符号 → 符号/音频 | MIDI、和声、旋律、歌声控制 | Magenta、AIVA；ACE Studio、DiffSinger | 音符精确便于修改，但 MIDI 不含音色；声库与声音授权要另查 |
| 音频/控制 → 工程 | 修音、混音、母带与宿主整合 | iZotope、DAW 插件、DAW 本身 | 插件依赖宿主兼容性；助手建议只是起点，不能替代监听和判断 |

还要单独看**运行形态**。本地部署适合隐私、离线和可改造流程，代价是硬件、环境与维护；API 适合批量、排队和系统集成，代价是网络、密钥、任务状态与调用成本。它们与“生成类别”是两条轴，不能混为一谈。

## 模型、产品、插件与 API

**模型**是完成推理的权重与算法，例如 MusicGen 或 DiffSinger。它规定能接受什么条件、输出什么数据，但不自带完整项目流程。

**产品**把模型、界面、账号、存储和导出包装成可用的服务，例如 Suno 网页、天音工作台。产品名常与模型名不同；换模型不一定换产品，换产品也可能仍用同一模型。

**插件**是把处理能力嵌进宿主的软件模块，例如 RX 的修复工具或母带助手。它通常不负责“从零写一首歌”，而是在既有音频上工作；要核对宿主、系统、插件格式和离线授权。

**API**是程序调用接口，不是另一种音质等级。同一个模型可以同时有网页、插件和 API，但权限、功能、配额未必相同。判断时问：我要一次操作，还是可追踪、可重试的重复生产？

## 按交付物选型

从最终文件倒推，比从演示曲正推可靠。

- **完整歌曲 Demo**：文本到整曲产品最快；若要改歌词结构、换唱腔或发行，继续核查导出和声音权利。
- **器乐配乐或音效**：器乐/音效模型加 DAW 更灵活；确认是否支持精确时长、循环点和干净尾音。
- **可编辑编曲**：MIDI/符号工具加分轨或原始工程；只给立体声成品就无法真正替换声部。
- **歌声**：要整曲演唱可选歌曲产品；要逐字控制歌词、音高和时值，选歌声合成，并预留咬字修整。
- **老音频修复或成品拆轨**：分离、修复与母带工具优先；先做短样本，再决定是否整批处理。
- **游戏或影视交付**：除文件外，还要时间码、循环点、分层文件和命名规则，不能只看音乐是否好听。

## 按控制需求选型

把控制分成三档。**方向控制**是风格、情绪、配器和段落；**结构控制**是时长、小节、和弦与镜头落点；**事件控制**是每个音符、音素、包络和效果参数。越往右，越应使用符号、DAW 或人工演奏，而不是继续堆提示词。

整曲模型适合探索方向，不保证逐拍同步；MIDI 能锁节奏，却不自动带来真实音色；分离能降低重混门槛，却不能还原被焊在一起的混音决定。遇到必须精确的音高、歌词时值或镜头点，应及早上传统工具。返工时间也是控制成本：一个不能导出的好结果，可能比一个普通但可改的结果更贵。

## 权利、成本与核验

先过四项硬条件，再试听。**输入权利**：歌词、参考曲、人声和上传素材是否有权使用；**输出权利**：能否商用、发行、投广告，是否需要披露；**声音权利**：是否模仿特定真人或使用受限声库；**数据边界**：素材是否留存、能否删除、是否跨境处理。

成本按“一次交付总成本”算，包括生成费、订阅或买断、插件与声库、硬件、维护和人工返工。本地不等于免费，开源不等于输出可商用，付费也不自动买断声音权利。具体版本、价格与许可易变，本页不写死。先查 frontmatter 官方来源，再进入[网易天音](../model-netease-tianyin/)、[ACE Studio](../model-ace-studio/)、[天琴](../model-tme-tianqin/)等对应档案，记录核验日、账号档位与条款，并在交付前复查。

## 组合工作流：少换工具，保留退路

专业流程通常只让 AI 做最省时间的环节。歌曲 Demo 可以是“Brief → 整曲候选 → 人工筛选 → DAW 修混 → 交付”；广告可以是“cue 表 → 器乐/音效素材 → DAW 对点 → 传统混音母带”。需要修改和声时，让 MIDI 工具先给骨架；需要中文咬字时，用可编辑的歌声合成收口。

中国工具也不是独立技术路线，而是同一链条上的不同入口：网易天音覆盖作词、编曲与演唱初稿；ACE Studio 偏 MIDI 驱动的歌声控制；腾讯音乐天琴偏分轨、分析与曲谱；天工相关服务与 Mureka 提供整曲生成入口。它们分别适合中文 Demo、声部修改、成品分析和快速 audition，具体功能与条款按当前档案核验。

无论选哪条链，都保留原始候选、未压缩分轨、工程、参数和授权记录。工具会迁移，项目不应被锁死。

## 练习：画一条 30 秒广告工具链

为“新品上市、30 秒、有口播、品牌点在第 24 秒”画一张八节点图。不要先选产品，先填下面的交接单。

1. 把 Brief 写成时间线：前 2 秒钩子、口播避让区、第 24 秒品牌落点、收尾；标明必须让出的频段与动态空间。
2. 给每个节点写“输入 → 输出”。候选生成只写音频，筛选后必须有带时间码的选中版本；进入 DAW 时要有分轨或 MIDI。
3. 为整曲、器乐/音效、符号、歌声、修复/母带各留一个候选类别，再选代表工具；不能编辑的节点写人工兜底。
4. 在三个门卫前打勾：上传素材有权吗？输出能投广告吗？工程和分轨能按客户格式打开吗？任何一项存疑就暂停交付。
5. 最后做一次短样本对点，检查第 24 秒落点、口播清晰度、手机外放和单声道；保存 30/15/6 秒版本及来源记录。

验收标准不是“用了多少 AI”，而是每个节点都有可追溯输入、可打开输出和明确负责人；第 24 秒能对齐，口播不被盖住，权利链没有断点。下面的节奏网格只用于练习“事件可编辑”，不是任何模型的生成结果。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":120,"label":"八格节奏控制练习","label_en":"Eight-step control exercise","hint":"浏览器合成节奏，只说明网格上的事件可逐格修改；不是模型输出，也不代表广告成品。","hint_en":"A browser-synthesized grid for editing events one step at a time; it is not model output or an advertisement master."}
```
:::

::: en
## Why this is not a leaderboard

Making music with AI is not opening one website. It is turning a need into files that pass acceptance checks. One person needs a three-minute song demo, another needs an editable drum part, and a third must keep every source on their own machine. These jobs have no common winner, only tools suited to different positions.

This page covers **workflow and handoffs**: what each stage consumes, what it returns, and where you must switch tools. For side-by-side comparison of input, output, control and licensing, continue to the [model comparison matrix](../ai-model-matrix/). That page filters the field; this one connects the survivors into a production line. Names below are category examples, not a ranking. Capability categories follow official documentation, with entry points checked on **2026-11-28**. Verify versions, prices, plans, licences and export formats in the corresponding profiles and recheck before delivery.

## The eight-stage production chain

Draw the chain before buying tools. Every stage needs an input, an output and an acceptance owner; omit one and rework moves downstream.

```image
{"src":"assets/images/ai-music-tool-map.svg","alt":"从需求、提示、生成、筛选到分轨、编辑、混音和交付的八节点 AI 音乐制作流程。","alt_en":"An eight-stage AI music workflow from brief and prompting through generation, selection, stems, editing, mixing and delivery.","caption":"自绘示意图：工具会变化，但流程与验收维度保持稳定。","caption_en":"Original diagram: tools change, while workflow stages and acceptance dimensions remain stable.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

| Stage | Input → output | Examples | Boundary and acceptance |
|---|---|---|---|
| 1 Brief | Use, duration, references → brief, cue sheet | Human brief, spreadsheet, notes | Define audience, exclusions, narration space and delivery spec |
| 2 Prompt and control | Brief, lyrics, chords → parameters, template | Prompt templates, chord conditions, audio references | Change one variable first; a long prompt is no guarantee |
| 3 Generate | Text, melody or audio → candidate audio/MIDI | Suno, MusicGen, Lyria, Magenta | Log model and parameters; explore several directions |
| 4 Select | Candidates → chosen version, issue list | Blind listening, rubric, human editing | Judge structure, diction and joins, not timbre alone |
| 5 Structure | Mix or melody → stems, MIDI, parts | Demucs, ACE Studio, DAW | Check bleed, quantisation, names and shared start points |
| 6 Edit and repair | Stems, dry vocals → repaired material | RX, DAW, human performance | Keep pre-processing copies; avoid erasing expression |
| 7 Mix and master | Stems, references → mix, master | Ozone, DAW, conventional processors | Check dynamics, mono and true peaks against placement specs |
| 8 Deliver and archive | Session, stems → required files and records | DAW, file checks, source manifest | Open every file; archive terms and version records |

This does not mean eight AI generations. An instrumental short may jump from stage 3 to stage 7; a song demo that needs only a finished mix may skip stem extraction. Source and rights records are never optional.

## Four input/output families, eight kinds of work

Classify by data shape first, so “generates audio” is not mistaken for “enters my session”. One product may span families, but capabilities still depend on the exact interface and exported files.

| Input/output family | Work covered | Examples | Practical boundary |
|---|---|---|---|
| Text/conditions → audio | Whole songs, instrumentals, effects | Suno, Lyria; MusicGen, AudioGen, Stable Audio | Whole songs suit quick demos; instrumental and effect tools suit asset layers, but melody, edit points and length still need checking |
| Audio → audio | Continuation, editing, separation, repair | Eleven Music, Stable Audio; Demucs, iZotope RX | A reference is not a replica; separation is not the original recording, and repair can damage transients and space |
| Symbols → symbols/audio | MIDI, harmony, melody, singing control | Magenta, AIVA; ACE Studio, DiffSinger | Exact notes are editable, but MIDI has no timbre; voicebank and voice rights need separate checks |
| Audio/control → session | Tuning, mixing, mastering, host integration | iZotope, DAW plug-ins, the DAW itself | Plug-ins depend on host compatibility; assistant suggestions are starting points, not substitutes for judgement |

Also examine **delivery form**. Local deployment suits privacy, offline work and modification, at the cost of hardware, setup and maintenance. An API suits batching, queues and system integration, at the cost of network dependence, keys, job state and usage costs. These are separate axes from generation categories.

## Models, products, plug-ins and APIs

A **model** is the algorithm and weights performing inference, such as MusicGen or DiffSinger. It defines accepted conditions and output data, but does not provide a complete project workflow.

A **product** wraps a model with an interface, account, storage and export. Suno’s web service and Tianyin’s workspace are examples. Product and model names often differ: a product can change models, and different products can use the same model.

A **plug-in** embeds processing in a host, such as an RX repair tool or mastering assistant. It usually works on existing audio rather than composing from nothing. Check host, operating system, plug-in format and offline activation.

An **API** is a programming interface, not a sound-quality tier. One model may offer a web page, plug-in and API with different permissions, features and quotas. Ask whether you need one operation or repeatable production with tracking and retries.

## Choose by deliverable

Work backwards from the final file instead of forwards from a demo.

- **Complete song demo**: text-to-song products are fastest; check export and voice rights if lyrics, delivery or release will change.
- **Instrumental cue or effect**: an instrumental/effect model plus a DAW is flexible; confirm exact duration, loop points and clean tails.
- **Editable arrangement**: symbolic tools plus stems or the original session; a stereo master cannot truly replace a part.
- **Singing**: song products handle complete performances; singing synthesis offers syllable-level lyrics, pitch and timing, with time reserved for diction repair.
- **Restoration or stem extraction**: separation, repair and mastering tools come first; test a short excerpt before batch processing.
- **Game or film delivery**: timecode, loops, layered files and naming matter alongside musical quality.

## Choose by control needs

Use three control levels. **Direction control** covers style, mood, instrumentation and sections. **Structural control** covers duration, bars, harmony and picture hits. **Event control** covers individual notes, phonemes, envelopes and effect parameters. Moving right calls for symbolic tools, a DAW or human performance, not longer prompts.

Whole-song models explore direction without guaranteeing beat-accurate sync. MIDI locks timing without automatically providing realistic sound. Separation lowers remixing barriers without recovering decisions welded into a mix. When pitch, lyric timing or picture points must be exact, bring in conventional tools early. Rework is also a control cost: a wonderful but non-exportable result may cost more than an ordinary editable one.

## Rights, cost and verification

Clear four hard gates before listening. **Input rights**: may you use the lyrics, reference track, voice and uploaded material? **Output rights**: may you commercialise, release or advertise, and is disclosure required? **Voice rights**: does the result imitate a real person or use a restricted voicebank? **Data boundaries**: is material retained, deletable or processed across borders?

Calculate total delivery cost: generation, subscription or purchase, plug-ins, voicebanks, hardware, maintenance and manual rework. Local is not automatically free, open source does not automatically permit commercial output, and payment does not automatically buy voice rights. This page deliberately fixes no version, price or licence. Start from the official sources in frontmatter, then consult profiles such as [NetEase Tianyin](../model-netease-tianyin/), [ACE Studio](../model-ace-studio/) and [TME Tianqin](../model-tme-tianqin/). Record the check date, account tier and terms, then verify again before delivery.

## Combined workflows: fewer switches, usable exits

Professional workflows usually assign AI only the stages where it saves the most time. A song demo can be “brief → whole-song candidates → human selection → DAW polish → delivery”. An advertisement can be “cue sheet → instrumental/effect assets → DAW alignment → conventional mix and master”. Use symbolic tools for a harmonic skeleton and editable singing synthesis when Chinese diction matters.

Chinese tools are not a separate technical route; they are different entries on the same chain. NetEase Tianyin covers lyric, arrangement and singing drafts; ACE Studio focuses on MIDI-driven vocal control; TME Tianqin covers stems, analysis and scores; Tiangong-related services and Mureka offer whole-song generation. They suit Chinese demos, part editing, mix analysis and quick auditions respectively. Verify current features and terms in their profiles.

Whichever chain you choose, retain original candidates, uncompressed stems, sessions, parameters and rights records. Tools may change; the project should not be locked in.

## Exercise: map a 30-second advertisement

Draw an eight-node chain for “product launch, 30 seconds, narration, brand hit at second 24”. Do not choose products first; complete the handoff sheet.

1. Turn the brief into a timeline: a two-second hook, narration space, the brand hit at 24 seconds and an ending. Mark frequency and dynamics that must remain clear.
2. Write “input → output” for every node. Generation returns audio; selection returns a timecoded chosen version; the DAW receives stems or MIDI.
3. Reserve one candidate category each for whole songs, instrumentals/effects, symbols, singing and repair/mastering, then choose representative tools. Mark a manual fallback wherever editing is impossible.
4. Stop at three gates: do you have rights to uploads, may the output be used in advertising, and can the client open the session and stems? Any unresolved answer blocks delivery.
5. Align a short excerpt, checking the 24-second hit, narration clarity, phone speakers and mono. Save 30/15/6-second versions and source records.

Acceptance is not “how much AI was used” but traceable inputs, openable outputs and a named owner at every node. The 24-second hit must align, narration must remain clear and the rights chain must remain intact. The rhythm grid below practises editable events; it is not model output.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":120,"label":"八格节奏控制练习","label_en":"Eight-step control exercise","hint":"浏览器合成节奏，只说明网格上的事件可逐格修改；不是模型输出，也不代表广告成品。","hint_en":"A browser-synthesized grid for editing events one step at a time; it is not model output or an advertisement master."}
```
:::
