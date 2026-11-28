---
id: "prompt-templates"
site: "ai"
cat: "B"
title: "提示模板"
title_en: "Prompt Templates"
summary: "把反复验证有效的提示存成模板，换素材时只改变量。"
summary_en: "Save prompts that repeatedly work as templates and change only the variables per job."
level: "core"
tags: ["模板", "提示", "复用", "效率"]
tags_en: ["template", "prompt", "reuse", "efficiency"]
alias: ["提示模板", "模板化", "prompt template"]
order: 10
links: ["[[glossary:tempo]]", "[[glossary:timbre]]", "[[glossary:daw]]"]
instances: []
sources: ["https://stability.ai/guides/stable-audio-3-prompt-guide", "https://facebookresearch.github.io/audiocraft/api_docs/audiocraft/models/musicgen.html", "https://help.suno.com/en/articles/3726721"]
updated: "2026-11-28"
example_mode: "references"
example_basis: "提示模板要列清固定描述与可变参数，并在所用模型上比较多个输出；任意一段音乐无法验证模板的控制范围或跨版本稳定性。"
---

::: zh
## 模板解决什么问题

模板不是一串“电影感、高级、震撼”的形容词，而是一张可填写的制作单。它把已经有效的描述固定下来，把项目差异集中到几个槽位，让下一次生成不必从空白框开始。先复制本文模板跑出候选，再修改；不要先设计一套庞大系统。

模板要同时管住两件事：音乐内容与生成条件。内容写进模型实际提供的输入框；模型、时长、采样参数和排除功能记在实验记录里。方括号是给你看的变量标记，不是跨模型通用语法。

## 先按图拆开一条模板

```image
{"src":"assets/images/prompt-template-anatomy.svg","alt":"提示模板由固定骨架、变量槽、排除项和版本记录组成，生成结果经过盲听和单变量修改后归档。","alt_en":"A prompt template combines a fixed skeleton, variable slots, exclusions and version records, followed by blind listening, single-variable revision and archiving.","caption":"自绘示意图：模板提高复用效率，但每次只改一个变量才能判断效果。","caption_en":"Original diagram: templates improve reuse, but changing one variable at a time makes results interpretable.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

照图从左到右填：固定骨架写风格、主奏乐器、节奏、情绪和制作质感；变量槽只放这次项目的主题、速度、调性或时长；排除项先查模型有没有对应字段；版本记录写清模型名称、参数、日期和结果。生成后先盲听筛掉明显失败，再做单变量修改，最后连同原提示一起归档。图里的流程就是下面三条模板的使用顺序。

```prompt-builder
{"title":"提示词构建器","title_en":"Prompt builder","description":"填写用途、声音和结构，生成一条可复制的提示；方括号内容必须替换。","description_en":"Describe purpose, sound and structure to assemble a copyable prompt. Replace every bracketed value."}
```

## 完整模板结构

每条模板都按六行建档，缺一行就不算完整：

1. **用途**：交付什么，给谁听，占多少秒。
2. **条件**：平台、模型或版本、输入字段是否可用。
3. **骨架**：每次不变的音乐描述。
4. **变量**：用方括号标出；本轮只替换一个。
5. **参数**：填界面实际显示的选项，不虚构参数名。
6. **验收**：能听见、能测量、能进入下一步编辑的标准。

Stability AI 的 [Stable Audio 3.0 提示指南](https://stability.ai/guides/stable-audio-3-prompt-guide)建议先写曲风，再写主要乐器与节奏元素，随后补情绪、编曲和制作特征；它也明确给出 `TrackType: Music`、`TrackType: Instrument`、`TrackType: SFX` 等可选标签。这些是该模型的标签，不能原样搬去别的平台。官方还说明 Stable Audio 3.0 主要面向器乐，不用于生成可理解歌词。

## 可复制模板一：歌曲

**用途与条件**：做有人声的歌曲 Demo。适用于提供 Custom 模式、独立歌词与风格字段的 Suno 账号；模型名称以生成当日账号显示为准。本文不写死版本号，也不承诺 BPM、调性或时长一定被锁定。先确认字段存在再粘贴。

```
【固定骨架】
Title: [工作标题]
Style: indie pop, warm intimate lead vocal, bright fingerpicked acoustic guitar, soft synth bass, tight electronic drums, restrained verses and a wide open chorus, clean contemporary production
Lyrics structure: [Intro] [Verse 1] [Pre-Chorus] [Chorus] [Verse 2] [Chorus] [Bridge] [Final Chorus] [Outro]

【变量槽】
Theme: [写下这次唯一要表达的主题]
Tempo: [目标速度，只作描述，不当作保证]
Language: [歌词语言]

【可复制歌词】
[Intro]
[Verse 1]
[第一句画面]
[第二句动作]
[Pre-Chorus]
[情绪转折]
[Chorus]
[一句可重复的钩子]
[第二句回答]
[Verse 2]
[新的细节]
[Chorus]
[重复同一钩子]
[Bridge]
[最短的一段反差]
[Final Chorus]
[重复同一钩子]
[Outro]

【参数与版本】
Model: [记录账号显示的模型名称]
Plan/interface: [记录套餐与网页或 App]
Exclude field: [仅当界面提供时填写；没有就留空]
Date: [YYYY-MM-DD]
```

**怎么用**：只替换方括号内容，保留段落顺序；风格栏只写声音，不写剧情。生成至少两组候选，标为 A1/A2、B1/B2。若提供 Exclude 字段，只填一个具体排除项；不要把 `no drums` 当成所有平台都认识的负面提示语法。

**验收**：主题词确实被唱出；段落标记没有被当歌词唱出；副歌能独立记住；鼓与主唱不互相遮盖；导出的音频能打开并保留段落。**失败案例**：歌词里出现“Verse”字样，或副歌变成念白。前者删掉多余标记，后者缩短副歌句长并固定钩子，不靠追加十个形容词修复。

## 可复制模板二：配乐

**用途与条件**：32 秒产品短片器乐床。适用于 Stable Audio 3.0；官方指南支持用 `TrackType: Music` 表示完整音乐。时长从当前界面或所用接口支持的选项中选择，不把提示里的秒数当精确裁剪保证。

```
TrackType: Music, restrained warm indie electronic instrumental, 96 BPM, muted fingerpicked electric piano, soft round bass, light brushed percussion, gentle pulse, intimate and optimistic, subtle analog texture, clear melodic motif, compact arrangement with a gradual lift and a clean resolving ending, space for narration

【变量槽】
BPM: [96]
Lead instrument: [muted fingerpicked electric piano]
Mood: [intimate and optimistic]
Narration space: [space for narration]

【参数与版本】
Target duration: [32 seconds，以可用选项为准]
Output format: [界面提供的格式]
Reference audio: [无]
Seed: [仅当界面提供并记录]
Date: [YYYY-MM-DD]
Template version: SCORE-01
```

**怎么用**：先保持 96 BPM 生成三条，选结构最完整的一条。需要更亮时只换主奏乐器，需要更松时只换一个情绪词。不要同时改速度、调性和编制，否则无法归因。

**验收**：前两秒能建立氛围；口播出现时没有持续高频主奏抢占注意力；第 32 秒附近有可接受的收尾；在耳机和手机外放都能听清节奏。**失败案例**：前奏太长、主题迟迟不进。把“compact arrangement”移到前部，减少修饰词；仍失败就截取有效段落重新接尾，而不是继续堆“epic”。

## 可复制模板三：音效

**用途与条件**：一次性的木质抽屉重击。适用于 Stable Audio 3.0；官方指南用 `TrackType: SFX` 表示音效或单次事件，并建议写清声源、触发动作、时长与空间特征。不要期待它生成一整套连续拟音。

```
TrackType: SFX, a single heavy wooden drawer slammed shut, blunt low-mid thud, brief wooden rattle followed by a fast decay, close microphone perspective, small dry room, subtle analog distortion, isolated sound effect with no musical phrase

【变量槽】
Source: [wooden drawer]
Action: [slammed shut]
Body: [blunt low-mid thud]
Decay: [fast decay]
Space: [small dry room]

【参数与版本】
Target duration: [1.5 seconds，以可用选项为准]
Output format: [界面提供的格式]
Template version: SFX-01
Date: [YYYY-MM-DD]
```

**怎么用**：先只换声源，再只换空间；每次生成三条。听的是瞬态、主体和尾音是否分开，不是“像不像电影”。

**验收**：起音清楚，没有多余长尾；主体不过度轰头；尾音能干净接入下一镜；单独听和放进画面都成立。**失败案例**：每次都变成鼓点或音乐片段。回到 `TrackType: SFX`，删掉情绪与曲风词，只留物体、动作、麦克风位置和衰减；若仍失败，改用录音或采样库。

## 变量设计与排除边界

一条模板保留三到五个变量足够。先定交付物，再定必须控制的变量；其余交给模型。把“复古”拆成可听项才有用：磁带底噪、较软的瞬态、窄一点的高频。变量要能单独回滚，例如只改 `[96]` 为 `[104]`，不要顺手换曲风。

Stable Audio 的提示标签与音频续写、局部重生成是不同能力；官方指南还提供音频到音频的噪声等级控制。它们都不能证明其他模型也有同样参数。MusicGen 的[官方 API 文档](https://facebookresearch.github.io/audiocraft/api_docs/audiocraft/models/musicgen.html)则明确列出 `duration`、`temperature`、`top_k`、`top_p`、`cfg_coef` 等生成参数；只有走该接口时才填写这些名称。

“排除项”因此分两层：模型有专用字段就填字段；没有就改写正面描述，例如把“不要大段独奏”改成“连续伴奏织体、简短动机”。不要把猜测的参数名、种子值或 `no vocals` 的保证写进模板。Suno 的字段与界面会随账号变化，使用[官方创建说明](https://help.suno.com/en/articles/3726721)并核对当前页面；本文歌曲模板的验收标准是工作方法，不是平台能力承诺。

## 单变量 A/B 实验

以配乐模板做速度实验。A 组固定 96 BPM，B 组只改为 104 BPM；其余文字、模型、时长、输入音频全部不动。每组各生成三条，用 A1–A3、B1–B3 命名，避免把同组抽签偏差当成速度效果。

先随机打乱六条音频，响度对齐后盲听。每人独立记录：律动是否成立、结构是否完整、主奏是否清楚、是否适合口播。再按速度估算 BPM，标记模型有没有服从描述。两条以上听出差异，才把这一轮结果写进模板；没有稳定差异，就保留原速度并记录“未证实”。一次只得到一个变量的证据，模板才不会变成道听途说。

## 失败记录与版本管理

失败案例要写成“症状—控制项—修复—结果”。例如：“96 BPM 听起来拖；只改 BPM 为 104；六条盲听后三条更紧凑；SCORE-01 默认速度改为 104。”不要写“这版更有高级感”。

每条记录保存模板版本、完整提示、变量值、模型显示名、参数、日期、音频文件名和验收结论。模板升级后重新跑基线；模型或界面变化时另开版本，不覆盖旧记录。失败样本也保留，它告诉你在哪种条件下该换工具。

## 练习与验收

选配乐模板，做 96、100、104 BPM 三组实验，每组三条。保持其他文字与参数完全相同，随机盲听，记录每组的结构、律动和可编辑性；导出后检查时长、开头、结尾和口播避让。

通过标准：留下九条原始音频、一张带时间点的评分表、一条完整模板和至少一个失败修复记录；能指出哪个变量有效、哪个未证实。模板只有在别人能复制你的输入并重复这次判断时，才算完成。
:::

::: en
## What templates solve

A template is not a pile of words like “cinematic, premium, epic.” It is a fillable production sheet: keep descriptions that already work, collect project differences into a few slots, and stop starting from an empty box. Copy a template below, generate candidates, then revise. Do not build a huge system first.

Manage two things together: musical content and generation conditions. Content goes into fields the model actually provides; model, duration, sampling settings, and exclusion features go into the experiment log. Brackets mark variables for you. They are not universal model syntax.

## Take the diagram apart first

```image
{"src":"assets/images/prompt-template-anatomy.svg","alt":"提示模板由固定骨架、变量槽、排除项和版本记录组成，生成结果经过盲听和单变量修改后归档。","alt_en":"A prompt template combines a fixed skeleton, variable slots, exclusions and version records, followed by blind listening, single-variable revision and archiving.","caption":"自绘示意图：模板提高复用效率，但每次只改一个变量才能判断效果。","caption_en":"Original diagram: templates improve reuse, but changing one variable at a time makes results interpretable.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Follow the diagram left to right. The fixed skeleton holds genre, lead instrument, rhythm, mood, and production character. Variable slots hold this job's theme, tempo, key, or duration. Check whether the model has an exclusion field. The version record captures model name, settings, date, and outcome. Blind-listen to reject obvious failures, change one variable, then archive the original prompt with the result. That is the operating sequence for all three templates.

```prompt-builder
{"title":"提示词构建器","title_en":"Prompt builder","description":"填写用途、声音和结构，生成一条可复制的提示；方括号内容必须替换。","description_en":"Describe purpose, sound and structure to assemble a copyable prompt. Replace every bracketed value."}
```

## The complete template structure

Give every template six lines. One missing line means the record is incomplete:

1. **Purpose:** what is being delivered, for whom, and for how long.
2. **Conditions:** platform, model or version, and available input fields.
3. **Skeleton:** musical descriptions that stay unchanged.
4. **Variables:** bracketed; change only one this round.
5. **Parameters:** use options the interface actually shows; invent nothing.
6. **Acceptance:** something audible, measurable, and usable in the next editing step.

Stability AI's [Stable Audio 3.0 prompt guide](https://stability.ai/guides/stable-audio-3-prompt-guide) recommends genre first, then main instruments and rhythmic elements, followed by mood, arrangement, and production character. It documents optional labels including `TrackType: Music`, `TrackType: Instrument`, and `TrackType: SFX`. These are model-specific labels, not portable syntax. The guide also states that Stable Audio 3.0 is primarily instrumental and is not intended to generate intelligible vocals.

## Copyable template 1: song

**Purpose and conditions:** a vocal song demo. Use a Suno account that offers Custom mode with separate lyrics and style fields; record the model name shown in the account that day. This article does not freeze a version number or promise that BPM, key, or duration will be locked. Check that the fields exist before pasting.

```
【Fixed skeleton】
Title: [working song title]
Style: indie pop, warm intimate lead vocal, bright fingerpicked acoustic guitar, soft synth bass, tight electronic drums, restrained verses and a wide open chorus, clean contemporary production
Lyrics structure: [Intro] [Verse 1] [Pre-Chorus] [Chorus] [Verse 2] [Chorus] [Bridge] [Final Chorus] [Outro]

【Variable slots】
Theme: [the single idea to express this time]
Tempo: [target tempo as a description, not a guarantee]
Language: [lyric language]

【Copyable lyrics】
[Intro]
[Verse 1]
[first image]
[second action]
[Pre-Chorus]
[emotional turn]
[Chorus]
[one repeatable hook]
[a second answering line]
[Verse 2]
[a new detail]
[Chorus]
[repeat the same hook]
[Bridge]
[the shortest contrasting passage]
[Final Chorus]
[repeat the same hook]
[Outro]

【Parameters and version】
Model: [record the model name shown in the account]
Plan/interface: [record plan and web or app]
Exclude field: [fill only if the interface provides it; otherwise blank]
Date: [YYYY-MM-DD]
```

**Use it:** replace only bracketed content and keep section order. Describe sound in the style field, not plot. Generate at least two pairs of candidates, labelled A1/A2 and B1/B2. If an Exclude field exists, enter one specific exclusion. Do not treat `no drums` as negative-prompt syntax understood everywhere.

**Acceptance:** the theme is actually sung; section labels are not sung; the chorus is memorable; drums do not mask the lead; exported audio opens and retains the sections. **Failure case:** “Verse” is sung, or the chorus turns into speech. Remove redundant labels in the first case; shorten chorus lines and retain the hook in the second. Ten extra adjectives will not fix either.

## Copyable template 2: score

**Purpose and conditions:** a 32-second instrumental bed for a product film. Use Stable Audio 3.0; its guide documents `TrackType: Music` for a full musical track. Choose duration from the current interface or API options. Seconds written in a prompt are not a precise trimming guarantee.

```
TrackType: Music, restrained warm indie electronic instrumental, 96 BPM, muted fingerpicked electric piano, soft round bass, light brushed percussion, gentle pulse, intimate and optimistic, subtle analog texture, clear melodic motif, compact arrangement with a gradual lift and a clean resolving ending, space for narration

【Variable slots】
BPM: [96]
Lead instrument: [muted fingerpicked electric piano]
Mood: [intimate and optimistic]
Narration space: [space for narration]

【Parameters and version】
Target duration: [32 seconds, subject to available options]
Output format: [format offered by the interface]
Reference audio: [none]
Seed: [only if offered and recorded]
Date: [YYYY-MM-DD]
Template version: SCORE-01
```

**Use it:** generate three candidates at 96 BPM and keep the most complete form. To make it brighter, change only the lead instrument; to loosen it, change only one mood word. Do not change tempo, key, and orchestration together.

**Acceptance:** atmosphere is established within two seconds; no sustained high lead competes with narration; the ending near 32 seconds is usable; the pulse survives headphones and phone speakers. **Failure case:** the intro is too long and the motif arrives late. Move “compact arrangement” earlier and remove modifiers. If it still fails, edit the useful section and build a new ending rather than adding “epic.”

## Copyable template 3: sound effect

**Purpose and conditions:** one wooden-drawer slam. Use Stable Audio 3.0; its guide documents `TrackType: SFX` for effects and one-shots and recommends describing source, triggering action, duration, and spatial character. Do not expect a continuous Foley sequence from one generation.

```
TrackType: SFX, a single heavy wooden drawer slammed shut, blunt low-mid thud, brief wooden rattle followed by a fast decay, close microphone perspective, small dry room, subtle analog distortion, isolated sound effect with no musical phrase

【Variable slots】
Source: [wooden drawer]
Action: [slammed shut]
Body: [blunt low-mid thud]
Decay: [fast decay]
Space: [small dry room]

【Parameters and version】
Target duration: [1.5 seconds, subject to available options]
Output format: [format offered by the interface]
Template version: SFX-01
Date: [YYYY-MM-DD]
```

**Use it:** change only the source first, then only the space; generate three each time. Judge attack, body, and tail separately, not whether it sounds “cinematic.”

**Acceptance:** clear attack without an excessive tail; controlled low-mid weight; a tail that cuts cleanly into the next shot; success both alone and against picture. **Failure case:** every result becomes a drum hit or musical phrase. Return to `TrackType: SFX`, remove mood and genre words, and keep only object, action, mic position, and decay. If it still fails, record Foley or use a sample library.

## Variables and exclusion boundaries

Three to five variables are enough. Define the deliverable first, then the variables that must be controlled; leave the rest to the model. Make adjectives audible: “vintage” might mean tape noise, softer transients, and narrowed highs. Every variable must be independently reversible, such as changing `[96]` to `[104]` without also changing genre.

Stable Audio's prompt labels are distinct from continuation and inpainting; its guide also documents noise level for audio-to-audio. None of this proves equivalent parameters elsewhere. MusicGen's [official API documentation](https://facebookresearch.github.io/audiocraft/api_docs/audiocraft/models/musicgen.html) explicitly lists generation parameters including `duration`, `temperature`, `top_k`, `top_p`, and `cfg_coef`. Use those names only through that interface.

Exclusions have two layers. Fill a dedicated field when one exists; otherwise rewrite positively, replacing “no long solos” with “continuous accompaniment texture, short motifs.” Never write guessed parameter names, seed values, or guaranteed negative-prompt behaviour into a template. Suno fields and interfaces vary by account. Check the current page against the [official creation help](https://help.suno.com/en/articles/3726721); the song template above is a working method, not a promise of platform capabilities.

## A single-variable A/B experiment

Use the score template for a tempo test. Group A stays at 96 BPM; group B changes only to 104 BPM. Keep all other text, model, duration, and input audio identical. Generate three per group and label them A1–A3 and B1–B3 so selection bias within a group is visible.

Randomize all six files, align loudness, and blind-listen. Each listener independently records pulse, structural completeness, lead clarity, and suitability under narration. Then estimate BPM to check whether the description was followed. Only write the result into the template when at least two listeners hear a consistent difference. Otherwise keep the original tempo and record “not confirmed.” One variable yields one piece of evidence; a template should not grow out of hearsay.

## Failure logs and version control

Write failures as “symptom—control—repair—result.” For example: “96 BPM drags; change only BPM to 104; three of six blind-listened results feel tighter; change the SCORE-01 default to 104.” Do not write “this version feels more premium.”

Save template version, complete prompt, variable values, displayed model name, settings, date, audio filenames, and acceptance decision. Rerun the baseline after a template upgrade. Start a new version when the model or interface changes; do not overwrite old records. Keep failures too. They show when to switch tools.

## Exercise and acceptance

Use the score template for 96, 100, and 104 BPM groups with three generations each. Keep every other word and setting identical. Randomize and blind-listen, then record structure, groove, and editability for each group. After export, check duration, opening, ending, and narration space.

Pass criteria: nine original audio files, one score sheet with timestamps, one complete template, and at least one documented repair. State which variable helped and which remained unconfirmed. A template is finished only when someone else can copy the inputs and repeat the judgement.
:::
