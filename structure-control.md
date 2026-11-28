---
id: "structure-control"
site: "ai"
cat: "C"
title: "段落结构控制"
title_en: "Controlling Song Structure"
summary: "用小节数、进入退出、能量曲线和动机重复设计结构，再逐段验收与拼接。"
summary_en: "Design form with bar counts, entries, exits, an energy curve and recurring motives, then verify and stitch each section."
level: "core"
tags: ["段落", "主副歌", "桥段", "转场"]
tags_en: ["sections", "verse and chorus", "bridge", "transitions"]
alias: ["结构控制", "段落控制", "song structure"]
order: 131
links: ["[[glossary:ternary-form]]", "[[glossary:strophic-form]]", "[[glossary:cadence]]"]
instances: ["thesession-015842", "atepp-007103", "mutopia-000498", "cyberhymnal-001486"]
sources:
  - "Walter Piston, Harmony 与 William Caplin, Classical Form（Oxford）中关于段落划分与终止式的判断。"
  - "文本提示里的段落标记与结构控制，依据公开模型文档与制作实践。"
updated: "2026-11-28"
---

::: zh
## 标签不是控制保证

“前奏、主歌、副歌、桥段”只是目录，不是施工图。模型可能唱出标签、忽略顺序，或让同名段落完全一样。可执行的结构信息包括：占几小节，怎样分句，谁先进入和退出，能量如何变化，哪个动机回来，最后落在哪里。

先写结构表，再生成，最后按时间轴复核，而不是检查提示里有没有那几个词。不同模型支持不同，标签不能替代听觉验收。方法见[提示词结构](../prompt-anatomy/)与[速度、调性与曲式](../tempo-key-and-form-in-prompts/)。

## 先分清段落、小节与乐句

段落承担较大功能，例如主歌呈示、副歌释放、桥段对比。小节是节拍单位，乐句是有呼吸感的音乐单位；十六小节主歌可分成四个四小节乐句，但不必每首都方整。

小节管长度，乐句管呼吸，段落管功能。先定骨架，再分别写进入、退出和织体。若歌词需要六小节，可写成四加二的不等长乐句，在第二句尾部留白；不要为凑方整切断唱词。

## 一张结构表必须回答六个问题

| 项目 | 要写的内容 | 反例 |
|---|---|---|
| 位置与长度 | 第几小节到第几小节，共几小节 | “来一段副歌” |
| 功能 | 呈示、推进、释放、对比或收束 | “情绪更高” |
| 进入方式 | 哪个声部先动，强拍还是弱拍进 | “自然进入” |
| 退出方式 | 齐停、留白、过门或声部撤离 | “平滑过渡” |
| 能量与织体 | 密度、音区、节奏和声部数量 | “更丰富” |
| 材料与终止 | 重复或变化哪个动机，落在哪个和弦 | “随便结束” |

进入和退出都要有先后。比如“鼓保持 pulse，贝斯先停，最后两小节军鼓过门，第一拍全体停”，比“激情转入副歌”明确。若用直接硬切，就说明这是有意对比；若没有设计接缝，不要指望模型自动补一个。

## 从图读到可执行的边界

```image
{"src":"assets/images/structure-control.svg","alt":"六十四小节示例用段落和小节安排前奏、主歌、预副歌、副歌、间奏和尾奏，标出各段进入点与能量曲线，并检查接缝处的尾音、情绪和音色。","alt_en":"A sixty-four-bar example maps intro, verse, pre-chorus, chorus, bridge and outro, marking section entrances and an energy curve while checking tails, mood and timbre at each seam.","caption":"自绘示意图：结构控制不仅写段落，还要写清段落之间如何进入与过渡。","caption_en":"Original diagram: structure control defines not only sections but also how each section enters and transitions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

图中六十四小节只是阅读示例。沿时间轴确认段界，再看能量，最后检查接缝的尾音、情绪和音色；若之一突变，回到结构表修改进入或退出。

## 能量曲线不是音量越响越好

把每段能量记为一至五级：一级是独奏或少量声部，五级是满编配与高节奏密度。主副歌差异来自节奏细分、音区、和声张力、演唱力度与声部数量，不只是把副歌推响。

常见曲线是：前奏二级，主歌一级到二级，预副歌上升，副歌四级，第二主歌退回二级，桥段变疏，最后副歌到五级，尾奏回落。级数是相对坐标，不是 LUFS。若只差音量便会重复；若副歌没有反拍节奏与和声支撑，标签再大也没有释放感。

## 用动机重复制造记忆，用变化避免复印

挑一个两小节动机，规定节奏轮廓、落音或演唱姿势。第一次清楚呈示，第二次换配器或移调，副歌重复核心节奏，最后改变终止。完全重复建立身份，有限变化提供发展。

不要同时改节奏、音程、调性和歌词重音，每次只改一两个特征。两段主歌可用同一和弦进行，但更换低音走向或旋律落点；若仍像复制，先检查声部是否太满。织体控制见[编曲控制](../arrangement-control/)。

## 方案一：约三分十二秒的歌曲

以 100 BPM、4/4 为例，每小节 2.4 秒，八十小节约 192 秒。时长按“小节数 × 每小节秒数”估算，尾音另计。以下为原创教学方案，不是某首现有歌曲的曲式。

| 段落 | 小节 | 进入与退出 | 能量与动机任务 |
|---|---|---|---|
| 前奏 | 1–4 | 钢琴独奏；第四小节鼓轻入 | 二级；只露两小节动机的节奏轮廓 |
| 主歌一 | 5–20 | 主唱与轻鼓进；末句留半小节气口 | 一级至二级；四个四小节乐句，逐句补充低音 |
| 预副歌 | 21–24 | 贝斯加入；终止式悬而未决 | 三级；重复动机但提高音区 |
| 副歌一 | 25–32 | 全编配强拍进；最后一拍齐停 | 四级；钩子原样出现两次 |
| 主歌二 | 33–40 | 鼓与贝斯先恢复，第二乐句再进人声 | 二级；材料相同，低音走向改变 |
| 预副歌 | 41–44 | 吉他分解加密；停在属和弦 | 三级；为回归做准备 |
| 副歌二 | 45–52 | 直接进；末尾鼓过门 | 四级；钩子保持可辨认 |
| 桥段 | 53–60 | 鼓撤，和声换色；最后两小节渐强 | 一级后升三级；放慢动机，改变终止 |
| 最后副歌 | 61–76 | 全编配进；可在 69 小节加和声 | 五级；前半原样，后半提高八度 |
| 尾奏 | 77–80 | 主奏回收动机；渐弱并干净收束 | 二级至零；停在主和弦 |

可复制的工作表如下。把方括号换成实际内容；若工具没有独立歌词字段，先确认它能否生成可懂的人声。

```
Target: vocal song demo, about 100 BPM, D major, 4/4
Form: Intro 4 bars; Verse 1 16; Pre-Chorus 4; Chorus 8; Verse 2 8; Pre-Chorus 4; Chorus 8; Bridge 8; Final Chorus 16; Outro 4
Entry/exit: Verse begins with lead vocal over light drums; Pre-Chorus adds bass and suspends cadence; Chorus enters full band on the downbeat and stops together on its last beat; Bridge removes drums and rebuilds over two bars
Energy: restrained verses, rising pre-choruses, open choruses, sparse bridge, highest final chorus
Motif: retain a two-bar rhythmic shape; exact chorus hook repeats; vary only register and bass movement in Verse 2
Ending: four-bar instrumental outro, tonic resolution, controlled decay
```

## 方案二：精确到事件的三十秒配乐

以 120 BPM、4/4 为例，每小节两秒，十五小节正好三十秒。这里按事件而非歌曲段落设计：旁白、品牌落点和尾音优先于“必须有几个副歌”。

| 时间 | 小节 | 音乐动作 | 验收点 |
|---|---|---|---|
| 0–4 秒 | 1–2 | 两下拨弦建立两小节钩子 | 静音旁白也能识别开场 |
| 4–10 秒 | 3–5 | 低音与轻脉冲进入，主奏减薄 | 旁白进入时中频不拥挤 |
| 10–14 秒 | 6–7 | 节奏展开，动机移高 | 有第一次明确抬升 |
| 14–18 秒 | 8–9 | 撤掉一层主奏，只留脉冲 | 为下一句口播让位 |
| 18–26 秒 | 10–13 | 全编制回归，和声提亮 | 是全曲最强但受控的一段 |
| 26–28 秒 | 14 | 收窄织体，属和弦准备 | 不提前出现品牌音 |
| 28–30 秒 | 15 | 第一拍品牌落点，短尾音收束 | 落点准确，三十秒处无突切 |

```
Target: 30-second instrumental cue, about 120 BPM, D major, 4/4, exactly fifteen bars before editing
Timeline: 0–4 s hook; 4–10 s narration bed; 10–14 s first lift; 14–18 s thinner middle; 18–26 s full return; 26–28 s preparation; 28 s brand hit; 28–30 s decay
Motif: one two-bar plucked figure, varied by register rather than replaced
Exclusions: no long intro, no lead vocal, no competing transient at the brand hit
```

秒数仍须测量和剪辑，不能把提示当锁时保证。需要同步画面与剪版时，继续阅读[三十秒广告](../work-30s-ad/)和[同步与 cue 剪辑](../sync-and-cue-editing/)。

## 生成后验收：先画时间轴，再听音乐

先测实际 BPM，把小节换算成秒，在波形或 DAW 上标出段界。抽查第一主歌、第一次副歌和最后副歌；再不看提示盲听，独立标出段落变化。两套标记差异过大，说明结构不可靠。

再听密度差、动机回归、桥段新信息、出口和完整尾音。失败写成“时间点—症状—修改”。歌曲核对漏句与唱出的标记；配乐叠上实际旁白。筛选顺序见[评估生成结果](../evaluating-generations/)。

## 分段生成与拼接：把接缝当乐器设计

短结构优先一次生成；长曲失控时，按八或十六小节的完整乐句切块。冻结速度、调性、拍号、动机和音色说明。前块写如何退出，后块写从哪个和弦、哪个声部进入，并保留一小节上下文。

拼接不是头尾相接。把候选放到共同速度线，确认没有半拍漂移；在强拍或乐句边界对齐，保留自然尾音。用五十至一百五十毫秒短交叉淡化，避开军鼓瞬态；长混响可延长，但防止相位发虚。听总和、单声道和耳机，检查 click、flam、音量凹陷或空间突然变干。

续写只提供候选；不支持就在 DAW 手工剪辑。不要用大幅拉伸掩盖速度错误。块间音色差异太大时，统一配器说明或用同一母版剪接。返修记录见[局部返修单](../local-edit-repair-plan/)与[分段生成](../section-by-section-generation/)。

## 四类失败案例与对应动作

1. **标签被唱出来或顺序消失**：把结构标记移出歌词，缩短到三项硬约束；仍失败就改用独立段落生成，不要继续加形容词。
2. **副歌只是更响**：减少主歌密度，给副歌增加反拍节奏、和声支撑或音区变化；保持钩子不变，先验证一个变量。
3. **桥段像断掉的另一首歌**：检查调性、速度和尾音空间；让桥段保留动机核心，只改变节奏与终止式。
4. **拼接处双鼓或尾音被切**：回到完整乐句边界，删掉重复瞬态，重做短淡化并保留尾音；若已产生可闻拉伸伪影，换候选而不是继续修。

## 练习：交付一份可复核的结构包

选歌曲或三十秒配乐，写六列表和三至五级能量曲线，生成至少三条候选。按实际 BPM 重画时间轴，标出段界、动机返回和接缝。选一条只改一个结构变量，再生成三条，保留原版与修改版。

通过标准：顺序可听辨，进出有动作，至少两处动机回归，高潮不是单靠增响，结尾完整，失败有时间点和处理结果。交付结构表、提示、候选、验收表和拼接记录；能解释“为什么这样接”，才算控制结构。

```audiolab
{"type":"progression","key":"C4","degrees":["I","V","vi","IV"],"beat":0.9,"label":"合成和弦进行","label_en":"Synthesized chord sequence","hint":"浏览器合成示意；不是模型输出或处理前后对比。","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```
:::

::: en
## A label is not a control guarantee

“Intro, verse, chorus, bridge” is a contents list, not a construction plan. A model may sing the labels, ignore their order, or make identically named sections sound identical. Executable form specifies how many bars a section lasts, how it divides into phrases, who enters first, who exits first, how energy changes, which motive returns, and where the music resolves.

Write the form as a table before generation, then verify it against a timeline afterwards. Support for section labels, continuation and local editing differs between models; no label replaces listening acceptance. See [prompt anatomy](../prompt-anatomy/) and [tempo, key and form in prompts](../tempo-key-and-form-in-prompts/) for the surrounding workflow.

## Separate sections, bars and phrases

A section is a structural unit with a larger function: a verse presents, a chorus concentrates release, a bridge provides contrast. A bar is a metric unit; a phrase is a breathing musical unit. A sixteen-bar verse can contain four four-bar phrases, but not every song should be square.

Bars govern length, phrases govern breath, and sections govern function. Do not ask “an eight-bar chorus” to solve orchestration, lyrics and emotion at once. Build the skeleton first, then specify entrances, exits and texture. If a lyric needs six bars, write an irregular four-plus-two phrase and leave space at its end rather than cutting a sung line to satisfy symmetry.

## Six questions every structure table must answer

| Item | What to specify | Counterexample |
|---|---|---|
| Position and length | Start and end bars; total bars | “Add a chorus” |
| Function | Present, develop, release, contrast or close | “More emotional” |
| Entry | Which part moves first; strong or weak beat | “Natural entry” |
| Exit | Stop, rest, fill or part withdrawal | “Smooth transition” |
| Energy and texture | Density, register, rhythm and part count | “Richer” |
| Material and cadence | Motif repeated or varied; resolving chord | “End somehow” |

Both entry and exit need an order. “Drums keep the pulse, bass drops out, a two-bar snare fill leads to a full-band stop” is clearer than “an exciting move into the chorus.” If a hard cut is intentional, call it a deliberate contrast; otherwise do not expect the model to invent the seam.

## Read the diagram for actionable boundaries

```image
{"src":"assets/images/structure-control.svg","alt":"六十四小节示例用段落和小节安排前奏、主歌、预副歌、副歌、间奏和尾奏，标出各段进入点与能量曲线，并检查接缝处的尾音、情绪和音色。","alt_en":"A sixty-four-bar example maps intro, verse, pre-chorus, chorus, bridge and outro, marking section entrances and an energy curve while checking tails, mood and timbre at each seam.","caption":"自绘示意图：结构控制不仅写段落，还要写清段落之间如何进入与过渡。","caption_en":"Original diagram: structure control defines not only sections but also how each section enters and transitions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

The sixty-four-bar diagram is a reading example, not the template for the plans below. Confirm boundaries along the timeline, read energy above them, then check whether tails, mood and timbre remain coherent at every seam. If one changes abruptly, revise the entry or exit in the structure table.

## An energy curve is not a volume race

Rate each section from one to five: one might be a solo or very few parts, five the fullest arrangement and busiest rhythm. Verse–chorus contrast usually comes from rhythmic subdivision, register, harmonic tension, vocal delivery and part count together, not merely turning the chorus up.

One workable curve is: intro at two, verse rising from one to two, pre-chorus climbing, chorus at four, verse two back to two, bridge suddenly sparse, final chorus at five, then outro falling. These levels are relative coordinates, not LUFS. If levels one and two differ only in loudness, the sections will feel repeated; without new offbeat rhythm or harmonic support, a large chorus label still produces no release.

## Repeat motives for memory; vary them against copying

Choose a two-bar motive with a recognizable rhythmic contour, landing note or vocal gesture. Present it clearly, then repeat it with changed instrumentation or register. Keep the core rhythm in the chorus and alter the final cadence in the last section. Exact repetition creates identity; limited variation creates development. That balance matters more than constantly adding new melodies.

Do not change rhythm, intervals, key and lyric stress simultaneously. Change one or two features while preserving the core. Two verses may share a chord progression but use different bass movement or melodic landings; if they still feel copied, check whether too many parts enter. For texture after entry, see [arrangement control](../arrangement-control/).

## Plan 1: a song of about three minutes twelve

At 100 BPM in 4/4, one bar lasts 2.4 seconds and eighty bars last about 192 seconds. Estimate duration as bars multiplied by seconds per bar, then allow for decay. This is an original teaching plan, not the form of an existing song.

| Section | Bars | Entry and exit | Energy and material task |
|---|---|---|---|
| Intro | 1–4 | Solo piano; light drums enter in bar 4 | Level 2; expose only the motive’s rhythm |
| Verse 1 | 5–20 | Lead vocal and light drums; half-bar breath at the end | Levels 1–2; four phrases, bass added gradually |
| Pre-Chorus | 21–24 | Bass enters; cadence remains suspended | Level 3; same motive in a higher register |
| Chorus 1 | 25–32 | Full band on the downbeat; stop on the last beat | Level 4; hook appears twice unchanged |
| Verse 2 | 33–40 | Drums and bass first; voice enters in phrase two | Level 2; same material, different bass movement |
| Pre-Chorus | 41–44 | Guitar subdivision increases; stop on dominant | Level 3; prepare the return |
| Chorus 2 | 45–52 | Direct entry; drum fill at the end | Level 4; retain the recognizable hook |
| Bridge | 53–60 | Drums out, harmony changes colour; two-bar build | Level 1 rising to 3; slow the motive, change cadence |
| Final Chorus | 61–76 | Full band; optional harmony from bar 69 | Level 5; exact first half, octave lift second half |
| Outro | 77–80 | Lead recalls the motive; controlled decay | Level 2 to silence; resolve to tonic |

Copy and adapt this worksheet, replacing the bracketed values. If there is no separate lyrics field, first confirm that the tool can produce intelligible vocals.

```
Target: vocal song demo, about 100 BPM, D major, 4/4
Form: Intro 4 bars; Verse 1 16; Pre-Chorus 4; Chorus 8; Verse 2 8; Pre-Chorus 4; Chorus 8; Bridge 8; Final Chorus 16; Outro 4
Entry/exit: Verse begins with lead vocal over light drums; Pre-Chorus adds bass and suspends cadence; Chorus enters full band on the downbeat and stops together on its last beat; Bridge removes drums and rebuilds over two bars
Energy: restrained verses, rising pre-choruses, open choruses, sparse bridge, highest final chorus
Motif: retain a two-bar rhythmic shape; exact chorus hook repeats; vary only register and bass movement in Verse 2
Ending: four-bar instrumental outro, tonic resolution, controlled decay
```

## Plan 2: a thirty-second cue built around events

At 120 BPM in 4/4, a bar lasts two seconds and fifteen bars equal thirty seconds. Design this cue around events rather than pop-song sections: narration, the brand hit and the tail take priority over a mandatory number of choruses.

| Time | Bars | Musical action | Acceptance check |
|---|---|---|---|
| 0–4 s | 1–2 | Two plucks establish a two-bar hook | Opening reads with narration muted |
| 4–10 s | 3–5 | Bass and soft pulse enter; lead thins | Midrange leaves room for speech |
| 10–14 s | 6–7 | Rhythm opens; motive moves higher | First unmistakable lift |
| 14–18 s | 8–9 | Remove one lead layer; retain pulse | Space for the next spoken line |
| 18–26 s | 10–13 | Full arrangement returns; harmony brightens | Strongest but controlled passage |
| 26–28 s | 14 | Texture narrows; dominant prepares | Brand sound is not anticipated |
| 28–30 s | 15 | Brand hit on beat one; short decay | Accurate hit; no abrupt cut at thirty |

```
Target: 30-second instrumental cue, about 120 BPM, D major, 4/4, exactly fifteen bars before editing
Timeline: 0–4 s hook; 4–10 s narration bed; 10–14 s first lift; 14–18 s thinner middle; 18–26 s full return; 26–28 s preparation; 28 s brand hit; 28–30 s decay
Motif: one two-bar plucked figure, varied by register rather than replaced
Exclusions: no long intro, no lead vocal, no competing transient at the brand hit
```

Seconds still require measurement and editing; a prompt is not a timing lock. For picture sync and cutdowns, read [the thirty-second ad](../work-30s-ad/) and [sync and cue editing](../sync-and-cue-editing/).

## Accept the generation: draw the timeline before listening

Measure actual BPM, convert bars to seconds at that tempo, and mark every boundary in the waveform or DAW. Check at least three locations: the first verse, the first chorus and the final chorus. Then listen once without looking at the prompt and independently mark the changes you hear. Large disagreements between the two maps mean the form is unreliable.

After structure passes, inspect density contrast, motive returns, bridge information, audible exits and complete tails. Record failures as “timecode—symptom—change,” not “feels wrong.” For songs, check missing lyric lines and labels sung as text; for cues, add the real narration. See [evaluating generations](../evaluating-generations/) for the broader screening order.

## Segment and stitch: design the seam as an instrument

Prefer one generation for short forms. When a long piece collapses, cut at complete eight- or sixteen-bar phrases. Freeze tempo, key, meter, motive and timbre language first. Give every chunk its neighbours: the previous chunk needs an exit, the next needs an entering chord and part, and both benefit from one bar of context.

Stitching is not joining two file edges. Place candidates on a common tempo map and check for half-beat drift. Align to a downbeat or phrase boundary while preserving natural tails. Where a blend is needed, use a short 50–150 ms crossfade away from snare transients; long reverb may justify longer, but listen for phase weakness. Check the full mix, mono and headphones for clicks, flams, level dips or abruptly drier space.

If continuation exists, treat it as candidate generation; if not, edit in a DAW. Do not hide wrong tempo with heavy whole-section stretching, which damages attacks. When chunks sound like different bands, unify the orchestration brief or cut from one master instead. Use the [local repair plan](../local-edit-repair-plan/) and [section-by-section generation](../section-by-section-generation/) for detailed records.

## Four failures and the next action

1. **Labels are sung or order disappears:** move structure markers out of lyrics and reduce the brief to three hard constraints. If failure persists, generate sections separately rather than adding adjectives.
2. **The chorus is only louder:** thin the verse, then add offbeat rhythm, harmonic support or register contrast to the chorus. Keep the hook fixed and test one variable.
3. **The bridge sounds like another song:** inspect key, tempo and tail space. Preserve the motive’s core while changing rhythm and cadence.
4. **The join flams or clips the tail:** return to a complete phrase, remove duplicate attacks, rebuild a short crossfade and preserve decay. Replace a candidate with audible stretch artifacts instead of repairing it indefinitely.

## Exercise: deliver a reviewable structure package

Choose a song or thirty-second cue. Write the six-column table and a three-to-five-level energy curve, then generate at least three candidates. Redraw the timeline at the measured BPM, mark section boundaries, motive returns and seams, and record pass or fail for each item. Change one structural variable in a selected result and generate three more; compare them while retaining both versions.

Pass when section order is audible, entries and exits are concrete actions, a motive returns at least twice, the chorus or climax is not merely louder, the ending is complete, and every failure has a timecode and response. Deliver the structure table, prompt, candidates, acceptance sheet and one stitching record. Being able to explain why a seam works is the real test of structural control.

```audiolab
{"type":"progression","key":"C4","degrees":["I","V","vi","IV"],"beat":0.9,"label":"合成和弦进行","label_en":"Synthesized chord sequence","hint":"浏览器合成示意；不是模型输出或处理前后对比。","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```
:::
