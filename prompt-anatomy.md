---
id: "prompt-anatomy"
site: "ai"
cat: "B"
title: "提示词结构"
title_en: "The Anatomy of a Prompt"
summary: "用八层提示写清音乐任务，再以单变量实验和实际输出验收。"
summary_en: "Write a musical brief in eight layers, then test it with single-variable revisions and output checks."
level: "core"
tags: ["提示词", "结构", "生成", "工作流"]
tags_en: ["prompt", "structure", "generation", "workflow"]
alias: ["提示词", "prompt", "提示结构", "八层提示"]
order: 1
links: ["[[glossary:tempo]]", "[[glossary:timbre]]", "[[glossary:daw]]"]
instances: []
sources: ["https://stability.ai/guides/stable-audio-3-prompt-guide", "https://www.ableton.com/en/live-manual/12/audio-clips-tempo-and-warping/", "https://facebookresearch.github.io/audiocraft/api_docs/audiocraft/models/musicgen.html"]
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页提示为原创教学需求，不代表任何模型的实测输出；控制能力、参数名称和导出规格须按所用模型官方文档及实际账户核验。"
---

::: zh
## 提示不是咒语，而是制作说明

提示词把脑海里的声音变成可检查的任务。它不保证服从，却能缩小候选范围、解释失败并支持复测。先写用途和验收，再写音乐细节；不要堆“高级、震撼、电影感”，也不要把平台参数名当通用咒语。

八层分别是用途、曲风、配器、速度/调性/拍号、结构、人声、制作、排除项。不必每次写满：音效可省略拍号，纯器乐可明确无人声。硬约束优先于偏好，控件能表达的条件不要硬塞进文字。

## 看图：八层与验收闭环

```image
{"src":"assets/images/prompt-anatomy.svg","alt":"用途、曲风、配器、速度、结构、人声、制作和排除项组成提示词，生成后按结构、歌词、音质和可编辑性验收。","alt_en":"Purpose, genre, instrumentation, tempo, structure, vocals, production and exclusions form a prompt, followed by structural, lyric, audio and editability checks.","caption":"自绘示意图：方括号是变量标记，不是跨模型通用语法。","caption_en":"Original diagram: brackets mark variables and are not universal model syntax.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

八层是检查表，不是模型规定的顺序。生成后检查四件事：段落是否正确，歌词是否唱对，音质是否合格，文件能否继续编辑。拿不到可编辑分轨，仍可能不适合项目。

## 八层分别写什么

1. **用途**：交付什么、在哪里播放、给谁听、目标多长。写“30秒产品短片器乐床，需给旁白留空间”，比“做一段背景音乐”更可测。
2. **曲风**：选一个主风格，补一两个可听特征。曲风词是快捷方式，不能替代乐器与节奏描述；避免同时堆叠互相冲突的流派。
3. **配器**：写谁演奏、怎样演奏、占多大空间。例如“指弹木吉他为主奏，圆润贝斯支撑低音，轻刷鼓保持律动”。不要只写“丰富配器”。
4. **速度/调性/拍号**：数值是目标，不是保证。可写“约96 BPM，D大调，4/4拍，中速摇摆”；若工具没有锁定控件，生成后仍须测速、听拍号并检查和声。
5. **结构**：写段落顺序、进入方式和能量变化。“八小节主歌后进入宽阔副歌”比“有副歌”具体；段落名称本身不会自动生成结构。
6. **人声**：明确无人声、无意义哼唱还是有歌词的演唱；再写音区、音色、语言和咬字需求。歌词另填时，不要把整首歌词重复进风格栏。
7. **制作**：描述音场、动态、瞬态和质感，如“近距离人声、紧凑干声鼓、温暖模拟纹理、清晰结尾”。这些词只描述目标，不替代后期混音。
8. **排除项**：只列真正会毁掉交付的项目，如“不要长独奏、不要突然静音”。有专用排除字段才使用；没有时改写为正面安排，不能假定 `no vocals` 在所有平台都有效。

## 模型特定语法：先查文档，再贴标签

Stability AI 的 [Stable Audio 3.0 官方提示指南](https://stability.ai/guides/stable-audio-3-prompt-guide)建议按曲风、主要乐器与节奏元素、情绪、编曲和制作特征的顺序组织描述。它文档化了可选标签：`TrackType: Music` 表示完整音乐，`TrackType: Instrument` 表示孤立乐器或分轨，`TrackType: SFX` 表示音效或单次事件。该指南同时说明，Stable Audio 3.0 主要面向器乐，不用于生成可理解歌词。

这些标签、音频到音频的 `init_noise_level`，以及 MusicGen 接口文档中的 `duration`、`temperature`、`top_k`、`top_p`、`cfg_coef`，都属于特定模型或接口。标签不是所有模型的必需语法，方括号在本文只标记待替换变量。也不要猜测“权重”“负面提示强度”等不存在的旋钮。速度、调性、时长即使写进文字，也要用实际输出核验。

## 完整提示一：歌曲 Demo

下面是一份可直接复制的工作表，不是某个平台的命令。将 Style 与 Lyrics 分别粘贴到工具实际提供的对应字段；若没有歌词字段，先核对模型是否支持带词演唱。段落标记是否被当作歌词，必须试听确认。

```
Style: warm indie pop, intimate female alto lead, fingerpicked acoustic guitar, soft round bass, tight electronic drums, restrained verses, open chorus, clean contemporary production, about 96 BPM, D major, 4/4
Vocals: clear English lead vocal, conversational verses, lifted chorus, no vocal chops
Structure: short intro, Verse 1, Pre-Chorus, Chorus, Verse 2, Chorus, Bridge, Final Chorus, short resolving outro
Exclude: no long instrumental solo, no sudden silence

Lyrics:
[Verse 1]
Streetlights fade across the square
I trace the route that wasn't there
[Pre-Chorus]
Every step becomes a spark
[Chorus]
We are louder than the dark
One small heart and one guitar
We are louder than the dark
[Verse 2]
Morning breaks above the wires
Hands unclench and lift us higher
[Chorus]
We are louder than the dark
One small heart and one guitar
[Bridge]
Let the quiet hear us now
[Final Chorus]
We are louder than the dark
One small heart and one guitar
```

验收时逐句核对歌词，检查副歌钩子是否可记住、鼓是否遮住主唱、段落是否齐全、结尾是否完整。若“Verse”被唱出来，删去多余标记；若副歌变成念白，先缩短句长并固定钩子，别靠增加形容词补救。

## 完整提示二：30秒产品短片配乐

本条使用 Stable Audio 3.0 的 `TrackType: Music`。秒数作为文字目标，实际时长仍以当前界面或接口支持的选项为准。适合前奏短、旁白进入后配器减薄的短片床。

```
TrackType: Music, restrained warm indie electronic instrumental, about 96 BPM, D major, 4/4, muted fingerpicked electric piano, soft round bass, light brushed percussion, intimate and optimistic, subtle analog texture, compact eight-bar opening, gentle lift under narration, sparse middle, full but controlled final section, clean resolving ending, space for voice-over
```

检查前两秒是否建立氛围，叠旁白听中频遮蔽；测实际时长和速度，确认高潮不盖品牌落点、结尾无拖尾。需要更亮时只换主奏乐器；需要更紧凑时只删一个修饰词。若结构反复失败，截取有效段落重新接尾，或改用传统编曲。

## 单变量迭代：让修改可归因

固定模型、字段和输入，每次只改一个变量。例如A组保持96 BPM，B组只改为104 BPM，其余文字完全不动，各生成三条，命名A1–A3、B1–B3。随机顺序、匹配响度后盲听，记录律动、结构、主奏清晰度和旁白适配，再测量实际速度。无稳定差异写“未证实”，不要凭一版胜负升级规则。

记录完整提示、模型与日期、实际参数、候选文件名、失败时间点和处理结果。可复现首先指过程可复核，不是承诺同一提示得到同一波形。模型或界面变化后另开基线，不覆盖旧记录。

## 失败排查：先定位，再改词

按四层排查。**输入层**：字段是否填错、歌词是否混进风格栏、参考音频是否真的有权利。**约束层**：是否同时要求冲突的曲风、速度和编制；把硬条件减到三项。**模型层**：该模型是否支持人声、分轨或局部编辑；不支持就换路线。**随机层**：同条件多生成几条，区分偶发失败与稳定偏差。

常见症状对应不同动作：速度漂移先测实际BPM，再决定提示、时间线编辑还是DAW处理；结构缺失先写清段落顺序，仍失败就分段生成并检查接缝；音质浑浊先减少声部和长混响，不要立刻堆均衡器。Ableton Live 官方手册说明，音频片段可关闭Warp并跟随歌曲速度，也可手动拉伸；这属于后期校正，不是生成模型服从提示的证明。排查方法见[提示排错](../prompt-debugging/)，迭代记录见[迭代修改](../iterative-refinement/)。

## 练习：用八层完成一次可复核交付

选一个30秒短片任务，先写八层需求单，只保留三项硬约束；复制歌曲或配乐提示，生成三条候选。按结构、歌词或旁避让、音质、可编辑性四项打分，任何硬项失败即淘汰。选一条只改配器，再生成三条；随机盲听比较，最后导出并检查真实时长、开头、结尾和文件可打开性。

通过标准是留下六条原始音频、两版完整提示、一张带时间点的评分表和一个失败修复记录；能说明哪项修改有效、哪项未证实。下一步用[项目需求单](../music-brief-template/)固定交付，用[提示模板](../prompt-templates/)保存有效骨架。
:::

::: en
## A prompt is a production brief, not a spell

A useful prompt turns an imagined sound into a task someone else can inspect. It does not guarantee obedience, but it narrows the candidate pool, explains failures, and supports retesting. Write purpose and acceptance before musical detail. A pile of “premium, epic, cinematic” adjectives is not a brief, and one platform's parameter names are not universal magic words.

This article organizes a prompt into eight layers: purpose, genre, instrumentation, tempo/key/meter, structure, vocals, production, and exclusions. You do not need all eight every time: a five-second effect can omit meter, and an instrumental can explicitly request no vocals. Put hard constraints before preferences, and keep conditions in dedicated controls when the tool provides them.

## Read the diagram as a checking loop

```image
{"src":"assets/images/prompt-anatomy.svg","alt":"用途、曲风、配器、速度、结构、人声、制作和排除项组成提示词，生成后按结构、歌词、音质和可编辑性验收。","alt_en":"Purpose, genre, instrumentation, tempo, structure, vocals, production and exclusions form a prompt, followed by structural, lyric, audio and editability checks.","caption":"自绘示意图：方括号是变量标记，不是跨模型通用语法。","caption_en":"Original diagram: brackets mark variables and are not universal model syntax.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

The eight layers are a checklist, not a model-mandated order. After generation, ask four questions: did the intended sections appear, were the lyrics sung correctly, does the audio quality support the use, and can the files be edited further? A complete prompt that yields no editable stems may still be wrong for the project.

## What each layer contributes

1. **Purpose:** deliverable, placement, audience, and target length. “Thirty-second instrumental bed for a product film with narration space” is testable; “some background music” is not.
2. **Genre:** choose one main style and one or two audible traits. Genre is shorthand, not a substitute for instruments and rhythm. Avoid stacking conflicting labels.
3. **Instrumentation:** state who plays, how, and how much space they occupy: “fingerpicked acoustic guitar leads, round bass supports the low end, lightly brushed drums maintain pulse.” “Rich orchestration” says too little.
4. **Tempo/key/meter:** numbers are targets, not guarantees. “Around 96 BPM, D major, 4/4, medium swing” still requires tempo measurement, meter listening, and harmonic checking when no lock control exists.
5. **Structure:** specify section order, entrances, and energy changes. “Eight-bar verse into an open chorus” is clearer than “with a chorus.” A section name alone does not create form.
6. **Vocals:** choose no vocals, non-lexical vocal texture, or intelligible sung lyrics; then specify register, timbre, language, and articulation. When lyrics have their own field, do not duplicate the whole song in the style field.
7. **Production:** describe space, dynamics, transients, and texture: “close vocal, tight dry drums, warm analog character, clear ending.” These are targets, not a substitute for mixing.
8. **Exclusions:** list only project-breaking problems, such as long solos or sudden silence. Use a dedicated exclusion field only when it exists. Otherwise rewrite positively; do not assume `no vocals` works everywhere.

## Model-specific syntax: check the documentation first

Stability AI's [Stable Audio 3.0 prompt guide](https://stability.ai/guides/stable-audio-3-prompt-guide) recommends genre, main instruments and rhythmic elements, then mood, arrangement, and production character. It documents optional labels: `TrackType: Music` for a full track, `TrackType: Instrument` for an isolated instrument or stem, and `TrackType: SFX` for an effect or one-shot. The same guide states that Stable Audio 3.0 is primarily instrumental and is not intended to produce intelligible vocals.

Those labels, the audio-to-audio `init_noise_level`, and MusicGen API parameters including `duration`, `temperature`, `top_k`, `top_p`, and `cfg_coef` belong to particular models or interfaces. Tags are not mandatory everywhere, and brackets in this article only mark variables to replace. Do not invent knobs such as “prompt weight” or “negative strength.” Even when tempo, key, or duration appears in text, verify the actual output.

## Complete prompt 1: song demo

This is a copyable worksheet, not a command for one platform. Paste Style and Lyrics into the corresponding fields your tool actually provides. If there is no lyrics field, first check whether the model supports intelligible singing. Listen for whether section labels are sung as text.

```
Style: warm indie pop, intimate female alto lead, fingerpicked acoustic guitar, soft round bass, tight electronic drums, restrained verses, open chorus, clean contemporary production, about 96 BPM, D major, 4/4
Vocals: clear English lead vocal, conversational verses, lifted chorus, no vocal chops
Structure: short intro, Verse 1, Pre-Chorus, Chorus, Verse 2, Chorus, Bridge, Final Chorus, short resolving outro
Exclude: no long instrumental solo, no sudden silence

Lyrics:
[Verse 1]
Streetlights fade across the square
I trace the route that wasn't there
[Pre-Chorus]
Every step becomes a spark
[Chorus]
We are louder than the dark
One small heart and one guitar
We are louder than the dark
[Verse 2]
Morning breaks above the wires
Hands unclench and lift us higher
[Chorus]
We are louder than the dark
One small heart and one guitar
[Bridge]
Let the quiet hear us now
[Final Chorus]
We are louder than the dark
One small heart and one guitar
```

Check every lyric, the memorability of the chorus hook, drum/vocal masking, section completeness, and the ending. If “Verse” is sung, remove redundant labels. If the chorus becomes speech, shorten lines and retain the hook rather than adding adjectives.

## Complete prompt 2: 30-second product-film score

This prompt uses `TrackType: Music`, documented by Stable Audio 3.0. Seconds in the text are a target; choose the actual duration from current interface or API options. The brief suits a short intro and a thinner arrangement once narration begins.

```
TrackType: Music, restrained warm indie electronic instrumental, about 96 BPM, D major, 4/4, muted fingerpicked electric piano, soft round bass, light brushed percussion, intimate and optimistic, subtle analog texture, compact eight-bar opening, gentle lift under narration, sparse middle, full but controlled final section, clean resolving ending, space for voice-over
```

Check whether atmosphere arrives within two seconds, then audition with narration for masking. Measure actual duration and tempo, ensure the climax does not cover the brand hit, and inspect the tail. For more brightness, change only the lead instrument; for a tighter result, remove one modifier. If form repeatedly fails, edit the useful section into a new ending or switch to conventional arrangement.

## Single-variable iteration: make changes attributable

Keep model, fields, duration, and input audio fixed. Change one variable at a time. Group A stays at 96 BPM; group B changes only to 104 BPM, with every other word identical. Generate three per group and label them A1–A3 and B1–B3. Randomize order, match loudness, and blind-listen for pulse, structure, lead clarity, and narration fit; then measure tempo. Record “not confirmed” when no stable difference appears instead of promoting one lucky take into a rule.

Save the complete prompt, displayed model name and date, actual settings, candidate filenames, failure timestamps, and outcomes. Reproducibility primarily means a reviewable process, not a promise of identical waveforms. Establish a new baseline when the model or interface changes; do not overwrite old records.

## Troubleshooting: locate the failure before rewording

Check four layers. **Input:** wrong field, lyrics in the style box, or reference audio without cleared rights. **Constraints:** conflicting genre, tempo, or orchestration; reduce hard requirements to three. **Model:** whether it supports vocals, stems, or local editing; change route when it does not. **Randomness:** generate several takes under identical conditions to separate occasional failure from stable bias.

Different symptoms need different actions. For tempo drift, measure BPM before choosing prompting, timeline editing, or DAW correction. For missing form, clarify section order; if that fails, generate sections and inspect the joins. For muddiness, reduce parts and long reverb before reaching for EQ. Ableton's Live manual explains that audio clips can follow song tempo with Warp off or be stretched manually; that is post-production correction, not proof that a generator obeyed the prompt. See [prompt debugging](../prompt-debugging/) and [iterative refinement](../iterative-refinement/).

## Exercise: complete one reviewable delivery

Choose a thirty-second film task and write the eight-layer brief with only three hard constraints. Copy the song or score prompt and generate three candidates. Score structure, lyrics or narration clearance, audio quality, and editability; reject any hard failure. Select one result, change only instrumentation, and generate three more. Randomize and blind-listen, then export and check actual duration, opening, ending, and file integrity.

Pass criteria: six original audio files, two complete prompts, one timestamped score sheet, and one documented repair. Explain which change helped and which remained unconfirmed. Next, freeze the deliverable with the [music brief template](../music-brief-template/) and save the working skeleton with [prompt templates](../prompt-templates/).
:::
