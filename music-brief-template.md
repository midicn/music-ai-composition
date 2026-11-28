---
id: "music-brief-template"
site: "ai"
cat: "B"
level: "core"
order: 200
tags: ["制作流程", "工作表"]
tags_en: ["production", "worksheet"]
alias: ["项目需求单：先把交付写清楚", "A Project Brief: Define the Deliverable"]
title: "项目需求单：先把交付写清楚"
title_en: "A Project Brief: Define the Deliverable"
summary: "把用途、段落、输入素材与验收条件写成一份可复制的制作说明。"
summary_en: "Turn use, sections, inputs and acceptance criteria into a reusable production brief."
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页说明实际制作流程与文件核验方法，工作表示例为虚拟教学项目；须以工具说明和自己的输出文件核对，普通MIDI或合成试听不能证明生成服务的效果。"
instances: []
sources: ["https://kb.stability.ai/knowledge-base/stable-audio-3-prompt-guide", "https://help.suno.com/en/articles/6141505"]
---

::: zh
## Brief 是制作协议，不是长提示词

Brief 回答“谁在什么场景使用什么文件，怎样算完成”；提示词只是它派生的生成指令。先分开**硬条件**（时长、人声、文件）、**偏好**（温暖、克制）和**待确认项**（响度、分轨）。待确认项须有责任人和期限，别用形容词掩盖缺项。工具不保证服从，同步与收尾可能仍需 DAW。

## 看图：八项字段与迭代闭环

```image
{"src":"assets/images/music-brief-template.svg","alt":"音乐 Brief 模板包含用途、受众、时长、结构、声音、输入、交付和验收八项，随后冻结需求、对比候选并逐次只修改一个变量。","alt_en":"A music brief covers purpose, audience, duration, structure, sound, inputs, delivery and acceptance, followed by frozen requirements, candidate comparison and single-variable iteration.","caption":"自绘示意图：先把共同验收的标准写清楚，再开始生成音乐。","caption_en":"Original diagram: define shared acceptance criteria before generating music.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

先冻结验收线，再生成候选；每次只改一个变量。硬条件超能力时换路线。

## 八项字段：逐项教你怎么写

每项都写“具体值＋检查方法”，不要只写形容词。下表可直接作为写作提示。

| 字段 | 怎么写 | 避免什么 |
|---|---|---|
| 用途 | 写交付物、场景和任务：片头建立识别，广告床留品牌点，循环可重复，Demo 保留动机；再划清剪辑、混音、改版和同步范围 | 只写“背景音乐” |
| 受众 | 写地点、设备，以及是否同时看画面或听人声；把“手机外放且旁白清楚”转成减少遮蔽和竞争声部 | 只写年龄或“老少皆宜” |
| 时长 | 写总长、可用区间、尾音、循环与裁切；给容差，如“30.0秒±0.1秒，最后0.2秒衰减完” | 只写“短一点” |
| 结构 | 按时间写进入、重点、让位和收尾；如“0–4秒出现动机，4–24秒降低密度，24–30秒回归并解决” | 只列段落名称 |
| 声音 | 写风格、乐器角色、速度、调性、拍号、人声、密度、动态与质感；排除项只列人声、长独奏等硬问题 | 堆“温暖、高级、丰富” |
| 输入 | 记录文件名、版本、格式、时长、用途和限制；说明参考音频借什么、MIDI 锁什么、哪些内容不能改；先核对权利与隐私 | 上传来路不明或无关素材 |
| 交付 | 写格式、声道、采样率、位深、起点、尾音、命名、版本、日期、接收人和轮次；区分混音、分轨、MIDI 与工程 | 把分离轨当工程轨 |
| 验收 | 技术项写测量方法，用途项写试听场景，主观项写维度和决定人；记录日期、版本、结果与动作 | 用“整体不错”代替结论 |

声音目标不是工具保证。精确速度、调性、同步或收尾应使用实际控件，并在输出后测量、试听；工具做不到时安排人工演奏或编辑。用途不清时先问“听众应记住什么”，交付不清时先问“下一位工作者需要哪个文件”。

## 完整虚拟 Brief：30秒读书播客片头

以下项目、文件、日期与规格均为教学虚构，不是本站音频或平台标准。

**用途与受众**：《纸上旅行》第12期片头v1，用四音主题建立识别，再退到主持人身后并收束；面向耳机与手机外放听众。**负责人**：林岚确认，周宁验收；12月3日18:00前交付，两轮修改。

**时长与结构**：总长30.0秒±0.1秒，主持人语音固定在4.0–24.0秒，最后0.2秒完成自然衰减。

| 时间 | 音乐任务 | 验收重点 |
|---|---|---|
| 0–4秒 | 木吉他呈现四音主题，轻打击乐进入 | 主题清楚，不盖第4秒人声 |
| 4–24秒 | 只保留和弦与轻节奏 | 叠旁白后字句可懂，无长旋律 |
| 24–27秒 | 主题回归，情绪略上扬 | 与开头可识别为同一主题 |
| 27–30秒 | 和声解决，节奏停止并衰减 | 无突停、无截断尾音 |

**声音**：原声器乐，约90 BPM、D大调、4/4；木吉他主奏，贝斯与轻刷鼓辅助。4–24秒无主奏，全程无人声、无歌词、无长独奏。偏好清晰瞬态；速度与调性须核验。

**输入**：`host_voice_v3.wav` 为已获授权的48 kHz/24-bit单声道干声，语音从4.0秒开始，仅本地使用；`theme_notes.txt` 记录动机。不用商业参考；条件变化时先暂停并更新 Brief。

**交付**：`paper_trip_ep12_intro_v03_mix.wav` 与 `paper_trip_ep12_intro_v03_music.wav`，均为48 kHz/24-bit立体声 WAV，起点0秒、长30.0秒；前者叠主持人，后者仅含音乐。`notes.txt` 记录工具版本、参数、修改和限制。约定−18 LUFS±1、真峰值≤−1 dBTP，并非通用标准；不含分轨、工程和 MIDI。

**验收**：查文件、规格、时长与结构；叠回v3旁白，在耳机和手机外放确认4–24秒可懂、主题回归、结尾完整。周宁记录结果；硬门槛失败即返修，新创意不计入两轮修改。

## 模糊需求诊断

| 模糊说法 | 缺失信息 | 先问什么 | 可操作改写 |
|---|---|---|---|
| “高级、温暖、有电影感” | 场景、乐器、密度 | 在哪播放？与何人声或画面共存？ | 写主奏、密度、动态和排除项 |
| “像某首歌，但别抄袭” | 借鉴维度、权利边界 | 借节奏、配器还是情绪？能否上传？ | 用文字写可迁移特征，不复制录音 |

先补用途、交付和验收，再补声音；明确候选数、预算和决定人。无法回答时先做只验证单一问题的样片。

## 修改前后对照

**修改前**：“给读书播客做个30秒片头，温暖高级有电影感，吉他有感情，别盖人声，随便来几版，给我WAV。”

它没有语音时间、结构、乐器角色、规格和验收人。“有感情”无法执行，“别盖人声”没有检查区间，“WAV”没有版本与声道。

**修改后**：“为中文通勤听众制作30.0秒器乐片头：0–4秒建立四音木吉他主题，4–24秒主持人说话时只保留和弦与轻节奏，24–27秒主题回归，27–30秒解决并衰减。约90 BPM、D大调，木吉他主奏，贝斯与轻刷鼓辅助，无人声、无长独奏。交付48 kHz/24-bit立体声混音与纯音乐WAV，各30.0秒；叠旁白后确认4–24秒可懂、结尾不截断，由编辑验收。”

每句都应对应决定或检查。工具不能精确保留动机时，应增加人工演奏或编辑，而不是继续改形容词。

## 从 Brief 到候选

提示词只提取生成所需信息。虚拟项目可派生为以下试作文本；它不是平台命令，字段和参数须按工具文档填写。

```
Warm restrained acoustic instrumental for a reading podcast, fingerpicked acoustic guitar playing a four-note theme, round bass, light brushed drums and shaker, around 90 BPM, D major, 4/4. Establish the theme in the first four seconds, reduce to chords and light rhythm under narration from four to twenty-four seconds, return to the theme from twenty-four to twenty-seven seconds, then resolve and decay by thirty seconds. No vocals, no lyrics, no long solo.
```

同一 Brief 生成三条候选，记录工具版本、日期、提示、实际参数、种子（仅支持时）和路径。先淘汰硬条件失败者，再在相近响度下比较结构、旁白避让、主题与音质。第二轮只改一个变量，如降低中段密度。DAW 完成裁切、同步和尾音后重新检查，并写入[候选试听记录表](../generation-review-sheet/)。

## 验收清单

**生成前**

- [ ] 八项已填；待确认项有责任人和期限，硬条件与偏好已分开。
- [ ] 输入有版本、用途、权利与隐私检查，冲突已解决。
- [ ] 工具能力、交付格式和替代路线已核对。

**候选阶段**

- [ ] 原文件、完整提示、实际参数和记录均保留。
- [ ] 先查时长、结构、人声、同步和可用性，再在相近响度下听音色。
- [ ] 每次只改一个主要变量，并记录是否改善。

**交付前**

- [ ] 文件齐全，命名、版本、格式、声道与规格符合 Brief。
- [ ] 已从新位置独立打开，开头、结尾、尾音及真实场景中的旁白、画面或循环接缝正常。
- [ ] 分轨若存在，共同起点、完整性和来源已核对；响度与真峰值按项目规格测量。
- [ ] 限制、修改、素材来源和确认结果随最终版归档。

完整文件核对见[交付前检查](../delivery-qc/)，逐轮客户确认见[客户审阅](../client-review-workflow/)。

## 练习：把模糊需求变成可验收 Brief

选一个15秒竖屏产品短片，另做6秒裁切；口播占3–11秒，品牌点必须在12.0秒。

1. 写八项字段，各给一个具体值；标出三项硬条件、两项偏好和一项待确认项。
2. 画15秒时间线，再设计6秒裁切，写明保留主题、删除段落和切口禁忌。
3. 请同学仅凭 Brief 指出三个验收动作；若做不到，继续补标准。
4. 派生短提示，制作三条候选；第二轮只改一个变量并记录。
5. 叠口播后在耳机与手机外放验收15秒版；独立打开6秒版，检查品牌点与结尾。
6. 提交两张时间线、两版 Brief、六条候选记录、文件清单和未通过项说明。

通过标准：硬条件可测；6秒版不是机械截断；修改都有时间点和动作；文件均能独立打开。再用[竖屏视频配乐](../vertical-video-scoring/)补画面检查，用[提示词结构](../prompt-anatomy/)转换生成指令。

## 何时换路线

逐音修改需要而工具只返回混音时，安排转写、重演奏或编辑；要求工程而只有音频或分离轨时先说明差异；权利、隐私或格式不明时停止上传。
:::

::: en
## A brief is a production agreement, not a long prompt

A brief answers “Who uses which file, in what situation, and what counts as finished?” A prompt is only a short instruction derived from it. Separate **hard constraints** (duration, vocals, files), **preferences** (warmth, restraint) and **open decisions** (loudness, stems). Open decisions need an owner and deadline. Tools do not guarantee textual compliance; sync points and endings may still require DAW work.

## Read the diagram as an iteration loop

```image
{"src":"assets/images/music-brief-template.svg","alt":"音乐 Brief 模板包含用途、受众、时长、结构、声音、输入、交付和验收八项，随后冻结需求、对比候选并逐次只修改一个变量。","alt_en":"A music brief covers purpose, audience, duration, structure, sound, inputs, delivery and acceptance, followed by frozen requirements, candidate comparison and single-variable iteration.","caption":"自绘示意图：先把共同验收的标准写清楚，再开始生成音乐。","caption_en":"Original diagram: define shared acceptance criteria before generating music.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Freeze requirements and acceptance criteria, then generate candidates. Preserve originals and change one variable at a time. If a hard constraint exceeds the tool's capability, change route instead of adding adjectives.

## The eight fields: what to write and why

Write a concrete value and a check for each field, not an adjective.

| Field | What to write | What to avoid |
|---|---|---|
| Purpose | Deliverable, setting and job: an opening establishes identity, an advert leaves a brand point, a loop repeats, a demo preserves a motif; define editing, mixing, cutdown and sync scope | Merely “background music” |
| Audience | Location, device and competing picture or speech; translate “phone speakers with clear narration” into less masking and fewer competing parts | Age alone or “everyone” |
| Duration | Total, usable range, tail, loop and cutdowns; use tolerances such as “30.0 s ±0.1, decay complete in the final 0.2 s” | “A little shorter” |
| Structure | Timed functions: “0–4 s introduces a motif, 4–24 s reduces density, 24–30 s returns and resolves” | Section names alone |
| Sound | Style, instrumental roles, tempo, key, meter, vocals, density, dynamics and texture; hard exclusions only | Piling on “warm, premium, rich” |
| Inputs | Filename, version, format, duration, purpose and limits; state what reference audio lends, what MIDI locks and what cannot change; check rights and privacy | Untraceable or unrelated assets |
| Delivery | Format, channels, sample rate, bit depth, start, tail, name, version, deadline, recipient and rounds; distinguish mix, stems, MIDI and session | Calling separated stems session tracks |
| Acceptance | Measurement for technical items, listening context for use cases, dimensions and approver for subjective items; record date, version, result and action | “Generally good” as a conclusion |

Sound targets are not guarantees. Use actual controls for precise tempo, key, sync or endings, then measure and listen; arrange live performance or editing when the tool cannot comply. If purpose is unclear, ask what the audience should remember. If delivery is unclear, ask which file the next worker needs.

## Complete fictional brief: a 30-second reading-podcast opening

The project, files, dates and specifications below are invented for teaching, not audio generated by this site or a platform standard.

**Purpose and audience:** “Paper Journey,” episode 12 opening v1. Establish identity with a four-note theme, move behind the host and resolve completely. It serves Chinese listeners using commuting headphones and phone speakers. **Ownership:** Lin Lan approves requirements; Zhou Ning accepts delivery by 18:00 on 3 December 2026, including two revision rounds.

**Duration and structure:** 30.0 seconds ±0.1. The host speaks from 4.0–24.0 seconds; natural decay completes in the final 0.2 seconds.

| Time | Musical task | Acceptance focus |
|---|---|---|
| 0–4 s | Guitar presents a four-note theme; light percussion enters | Clear motif without masking speech at 4 s |
| 4–24 s | Chords and light rhythm only | Intelligible narration; no long melody |
| 24–27 s | Theme returns with a slight lift | Recognizably the opening theme |
| 27–30 s | Harmony resolves; rhythm stops and decays | No abrupt stop or truncated tail |

**Sound:** warm, restrained acoustic instrumental, around 90 BPM, D major, 4/4. Fingerpicked guitar leads; round bass, brushed drums and shaker support. No lead melody from 4–24 seconds. Hard constraints: no vocals, lyrics or long solo. Preferences: moderate room character and clear transients. Verify tempo and key in the output.

**Inputs:** `host_voice_v3.wav` is an authorized 48 kHz/24-bit mono dry recording with speech starting at 4.0 seconds, used locally and not uploaded by default. `theme_notes.txt` records the motif. No commercial song is used as reference. Pause and update the brief if files, permission or privacy conditions change.

**Delivery:** `paper_trip_ep12_intro_v03_mix.wav` and `paper_trip_ep12_intro_v03_music.wav`, both 48 kHz/24-bit stereo WAV, starting at zero and lasting 30.0 seconds. The first includes the host; the second is music only. Add `notes.txt` with tool version, settings, revisions and limits. This fictional project specifies −18 LUFS±1 and true peak no higher than −1 dBTP, not universal values. Stems, sessions and MIDI are excluded.

**Acceptance:** verify files, properties and duration, then inspect all four sections. Place v3 narration over the mix and listen on headphones and a phone speaker, checking intelligibility from 4–24 seconds, recognizable theme return and an untruncated ending. Zhou Ning records pass or fail. Failed hard gates require revision; new creative directions do not count within the two rounds.

## Diagnose vague requests

| Vague request | Missing information | Ask first | Operational rewrite |
|---|---|---|---|
| “Premium, warm, cinematic” | Setting, instruments, density | Where will it play? What shares it? | Name lead, density, dynamics and exclusions |
| “Like this song, but don't copy” | Transferable traits, rights | Borrow rhythm, instruments or mood? May it be uploaded? | Describe transferable features; do not duplicate the recording |

Restore purpose, delivery and acceptance before refining sound; define candidate count, budget and decision-maker. If answers are unavailable, make a sample that tests one question.

## Before and after

**Before:** “Make a 30-second reading-podcast intro: warm, premium, cinematic, emotional guitar, don't cover the voice, a few versions, WAV please.”

It lacks speech timing, structure, instrumental roles, specifications and an approver. “Emotional” is not executable, “don't cover the voice” has no protected range, and “WAV” gives no version or channels.

**After:** “Create a 30.0-second instrumental opening for Chinese commuters. Establish a four-note guitar theme from 0–4 seconds; use chords and light rhythm while the host speaks from 4–24 seconds; return to the theme from 24–27 seconds; resolve and decay from 27–30 seconds. Target around 90 BPM in D major, with guitar leading, bass and light brushed drums supporting, no vocals or long solo. Deliver 48 kHz/24-bit stereo mix and music-only WAV files, each 30.0 seconds. With the specified narration added, check intelligibility from 4–24 seconds on headphones and a phone and an untruncated ending; the editor accepts.”

The point is not length: every sentence supports a decision or check. If the tool cannot preserve the motif, add live performance or editing rather than more adjectives.

## From brief to candidates

A prompt extracts only generation-relevant information. The fictional project could produce this trial text; it is not a platform command, and fields and settings must follow the tool's documentation.

```
Warm restrained acoustic instrumental for a reading podcast, fingerpicked acoustic guitar playing a four-note theme, round bass, light brushed drums and shaker, around 90 BPM, D major, 4/4. Establish the theme in the first four seconds, reduce to chords and light rhythm under narration from four to twenty-four seconds, return to the theme from twenty-four to twenty-seven seconds, then resolve and decay by thirty seconds. No vocals, no lyrics, no long solo.
```

Generate three candidates from one brief and record tool version, date, complete prompt, actual settings, seed when supported and path. Eliminate hard-gate failures, then compare form, narration space, motif and sound at similar loudness. Change one variable in round two, such as reducing middle density. Recheck trimming, sync and tail after DAW work and update the [candidate listening log](../generation-review-sheet/).

## Acceptance checklist

**Before generation**

- [ ] All eight fields are filled; open decisions have owners and deadlines; constraints and preferences are separated.
- [ ] Inputs have versions, purposes, rights and privacy checks; conflicts are resolved.
- [ ] Capability, delivery formats and alternative routes are verified.

**Candidate stage**

- [ ] Originals, complete prompts, actual settings and notes are preserved.
- [ ] Duration, form, vocals, sync and usability are checked before timbre at similar loudness.
- [ ] Each revision changes one main variable and records the result.

**Before delivery**

- [ ] Files match required names, versions, formats, channels and specifications.
- [ ] Files open independently from a new location; starts, endings, tails and real-context narration, picture or loop seams pass.
- [ ] Existing stems have verified common starts, completeness and origin; loudness and true peak meet project specifications.
- [ ] Limits, revisions, sources and approval results are archived with the final version.

See [pre-delivery checks](../delivery-qc/) for file verification and [client review workflow](../client-review-workflow/) for revision rounds.

## Exercise: turn a vague request into an acceptable brief

Choose a 15-second vertical product film and make a 6-second cutdown. Narration occupies 3–11 seconds; the brand point must occur at 12.0 seconds.

1. Fill all eight fields with a concrete value each. Mark three hard constraints, two preferences and one open decision.
2. Draw the 15-second timeline, then design the cutdown: surviving motif, removed section and forbidden cuts.
3. Ask another learner to identify three acceptance actions from the brief alone. If they cannot, improve the criteria.
4. Derive a short prompt and make three candidates. Change one variable in round two and record it.
5. Add narration and check the 15-second version on headphones and a phone. Open the 6-second version independently and inspect the brand point and ending.
6. Submit two timelines, two brief versions, six candidate records, a file list and failed-item notes.

Pass standard: hard constraints are measurable; the cutdown is not a mechanical truncation; revisions have timestamps and actions; every file opens independently. Use [vertical video scoring](../vertical-video-scoring/) for picture checks and [prompt anatomy](../prompt-anatomy/) for generation instructions.

## When to change route

If note-by-note editing is essential but the tool returns mixed audio, plan transcription, replay or another edit. If an original session is required but only audio or separated stems exist, explain the difference before generation. Stop before uploading when rights, privacy or format cannot be verified. A brief cannot guarantee first-try success; it makes failure locatable, revisions attributable and delivery verifiable.
:::
