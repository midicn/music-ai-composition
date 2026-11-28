---
id: "chord-lock"
site: "ai"
cat: "C"
title: "和弦锁定"
title_en: "Locking Harmony"
summary: "用级数锁走向，用低音核对转位，锁太死会压扁旋律"
summary_en: "Lock the progression by scale degree and check the bass, knowing that too much locking flattens the melody."
level: "core"
tags: ["和弦", "级数", "低音", "转位", "和声节奏"]
tags_en: ["chords", "roman numerals", "bass", "inversions", "harmonic rhythm"]
alias: ["和弦锁定", "锁定和声", "chord lock"]
order: 133
links: ["[[glossary:borrowed-chord]]", "[[glossary:modulation]]", "[[glossary:pivot-chord]]"]
instances: ["pdmx-000575 | G 小调恰空以固定低音型贯穿变奏，适合观察低声部锚点与上方和声变化", "giantmidi-000504 | Folia 的和声骨架适合按级数记录反复出现的低音与终止", "giantmidi-004867 | G 大调恰空适合比较固定低音上的和声节奏与声部连接", "pdmx-002370 | 浪漫派钢琴材料，适合练习在复杂声部中区分低音、延留音与真正换和弦"]
sources: ["Walter Piston, Harmony（Norton）与 Aldwell & Schachter, Harmony and Voice Leading 中关于级数、转位与转调的写法。", "文本条件中的调性与和弦表达，依据公开模型文档。"]
updated: "2026-11-28"
---

::: zh
## 和弦对了，不等于和声被锁住

提示写 C–G–Am–F，四个和弦可能都在，低音却每小节翻上去，副歌进不来。和弦锁定要核对调性与级数、最低音、换和弦时机，以及旋律与当前和弦的关系。只列音名，转位、排列和时长仍由模型决定。

级数、斜线和拍点是输入条件；导出 MIDI 的音高、起点和时长才是证据。即使有和弦控件，文字也不是精确和弦保证，必须逐段测量。

## 把段落边界画成和声检查表

把段落图读成和声边界表：先标主歌、副歌和桥段，再在进入、退出与转调处写下调性、级数、低音和换和弦位置。

```image
{"src":"assets/images/structure-control.svg","alt":"六十四小节段落图被用作和弦锁定检查表，在主歌、副歌与桥段边界标出调性、级数、低音、转位及和声节奏，并检查接缝处的延留音与尾音。","alt_en":"A sixty-four-bar section map doubles as a harmony-lock checklist, marking key, scale degrees, bass, inversion and harmonic rhythm at verse, chorus and bridge boundaries while checking suspensions and tails at seams.","caption":"自绘示意图：把和声约束写进段落边界，再逐小节核对；图中安排不是精确和弦进行保证。","caption_en":"Original diagram: place harmony constraints at section boundaries and verify bar by bar; the diagram is not a guarantee of an exact chord progression.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

不必锁每个装饰音。优先锁段落开头、终止式、转调两小节和副歌第一拍；这些锚点比堆形容词更有效。段落写法见[段落结构控制](../structure-control/)。

## 级数锁功能，也锁调内关系

级数用调内位置表达功能。C 大调中，I 是 C 大三和弦，V 是 G 大三和弦，vi 是 A 小三和弦；ii、iii 用小写，vii° 表示减三和弦。换到 D 大调，I–V–vi–IV 对应 D–A–Bm–G，功能不变。

| 写法 | 含义 | 生成后核对 |
|---|---|---|
| C 大调，I–V–vi–IV | 调内四个功能及顺序 | 根音级数是否逐项出现 |
| V6 | 属和弦第一转位，C 大调最低音为 B | 最低音是否为 B，而非只听到 G |
| IV/F | 四级的第二转位，最低音为 F | F 是否确实位于所有和声音符之下 |
| 第 9 小节 iv→I | 大调借用小下属后回主和弦 | 四级三音是否降低，解决到哪里 |
| C 转 D，第 9–10 小节过渡 | 用共同和弦连接两个调 | 过渡和弦是否同时属于两调 |

转调要写旧调结束、共同和弦、新调开始与主和弦。C 大调的 G 也是 D 大调的 IV，可作 pivot，是否顺畅仍取决于旋律、低音和终止。借用和弦要写功能与位置，否则可能被当错音；V/V 等次级属和弦要写目标，勿与转位斜线混淆。

## 低音与转位：先确认谁在最下面

根音属于和弦名称，低音是实际最低的和声音符。C/E 的根音仍是 C，低音为 E。原位与转位改变低音位置，不改变级数，却会改变稳定感。

C 大调五小节可写 I(C)、I6(E)、IV(F)、V(G)、I(C)。低音线 C–E–F–G–C 容易核对，上方声部可保留共同音并就近移动。只写“平滑低音”没有终点和位置，模型仍会自由选择。

测量先排除打击乐，再找正在发声的最低音高。琶音每拍的最低点可能不同；持续低音跨小节时，别把后续和弦最低音当成新低音。经过音、倚音与琶音短暂改变最低点，要结合音长和功能判断。

## 和声节奏：和弦停留多久，与鼓点无关

和声节奏指和弦更换的频率，不是音符节奏。I 可以持续两小节，也可以每拍换一次；同一个和弦内重新弹奏三次，不等于换了三次和弦。提示应写“每小节一个”“每两小节一个”或“第几拍更换”，并说明是否保留共同音。

| 段落 | 级数 | 低音 | 更换位置 |
|---|---|---|---|
| 主歌 1–8 | I–V–vi–IV | C–G–A–F | 每小节第一拍 |
| 预副歌 9–12 | ii–V–I–V | D–G–C–G | 每小节第一拍 |
| 副歌 13–20 | I–V–vi–IV | C–B–A–F | 每小节第一拍，V 用第一转位 |

悬留与预期音会让“换和弦”听起来提前或延后。可以让旋律先保持旧音，再在指定拍解决；也可以让和声提前进入而旋律晚一拍落位。关键是把允许的经过音、悬留音和解决位置写出来，否则生成后很难区分有意设计还是漏改。速度与拍号先统一，再谈拍点，参见[速度、调性与曲式](../tempo-key-and-form-in-prompts/)。

## 锁定边界：硬约束、软偏好与开放区

把每条要求分成三层。**硬约束**是关键调性、段落级数、指定低音、换和弦拍点和终止；**软偏好**是就近连接、减少跳进、副歌明亮；**开放区**是经过音、装饰节奏、部分内声部。把所有音符都锁进和弦音，会得到正确但机械的旋律。

一个可执行的边界是：主歌锁 I–V–vi–IV 与每小节低音，副歌锁第一拍和最后终止，桥段只锁转调前后的共同和弦。其余声部允许合理运动。若工具支持原生 MIDI 或和弦输入，优先使用；纯文本模型通常只能表达倾向。无论哪种入口，生成后仍按同一张表验收。

```prompt-builder
{"title":"和弦锁定提示构建器","title_en":"Chord-lock prompt builder","description":"把调性、级数、低音、转位、和声节奏和验收边界组合成可复制文本；它只组合文字，不调用模型，也不保证精确执行。","description_en":"Combine key, scale degrees, bass, inversions, harmonic rhythm and acceptance boundaries into copyable text. It only assembles wording, calls no model and guarantees no exact execution."}
```

下面是原创教学模板，不是模型专用语法。把方括号换成实际值，只保留当前工具真正支持的输入：

```
调性：[C 大调]。段落：[主歌 1–8 小节]，4/4，目标 [96] BPM。
和声：I–V–vi–IV，每小节第一拍更换；低音依次为 C–G–A–F，均用原位。
边界：第 8 小节停在 V，下一段第一拍回 I；转位仅在第 [4] 小节允许 V6。
旋律：以级数和弦音为骨架，允许经过音和邻音；避免在强拍形成未计划的半音碰撞。
验收：导出 MIDI，逐小节记录级数、最低音、换和弦拍点与终止。文字条件不视为精确执行保证。
```

## 旋律冲突：不是每个非和弦音都要修

旋律 naturally 会使用经过音、邻音、倚音、悬留音与先现音。它们短暂不属于当前和弦，却可能正是句子的动力。把旋律全部吸附到和弦音，虽然每帧都“和谐”，却会切断级进、重音与呼吸。

先标出旋律重音和长音，再判断冲突。C 大调中，导音 B 常倾向到 C，四级音 F 常倾向到 E；属和弦里的 B 若被重复到旋律和内声部，也容易失去层次。遇到新和弦与长旋律音碰撞，不要立即移旋律，依次尝试：延迟换和弦、改用含该音的转位、调整另一个内声部，或只改冲突的一拍。

例如旋律长音 B 遇到 F 大三和弦，会形成需要解释的增四度。可以让 F 和弦晚一拍进入并让 B 先解决到 C，也可以把 B 改成 A 或 C；若作品明确需要变化音，就写明它是 borrowed tone 及其去向。判断依据是乐句功能，不是“所有音必须在和弦里”的单一规则。更多输入取舍见[旋律控制](../melody-control/)。

## 生成后测量：用音高和时间，不靠印象

拿到 MIDI 后，先另存原件，核对工程速度、拍号、小节起点和通道。速度不对时，先把音符放到正确网格，否则第几拍的结论全错。音频成品没有独立音符事件，只能借助转谱、钢琴卷帘或人工标记，并明确结果的不确定性。

1. **列目标表。** 每段写调性、预期级数、低音、转位、和声节奏和终止，缺项不开始比较。
2. **抽和声快照。** 在每个预期换和弦点及其前后，收集同时发声的音高集合；按音名归类，排除打击乐和极短装饰音。
3. **追最低音。** 每个采样点记录最低音与持续时长，区分持续低音、琶音最低点和真正转位。
4. **数更换点。** 在目标拍点左右寻找共同音消失、新音进入与低音变化；重新奏响同一和弦不算换和弦。
5. **查段界。** 单独听转调前两小节、副歌第一拍和最后终止，标记尾音重叠、意外空拍和多余经过和弦。

输出一张“目标—实测—差异—动作”表。例如目标 V6、实测 V 原位，就记录最低音为 G 而不是 B，再决定是否值得修。数值用于定位，不能用某个固定偏差阈值代替听感；只有 MIDI 与听感都通过，才算锁定成功。筛选流程见[评估生成结果](../evaluating-generations/)。

## MIDI 与 DAW 修正：先低音，再内声部

1. **备份与分轨。** 保留生成文件，按旋律、和声、低音和打击乐拆分；确认没有通道把鼓映射成音高。
2. **校正网格。** 统一 tempo、拍号和共同起点，只处理确认的错位，不整轨量化。
3. **修低音。** 按目标表改每小节最低音；若上方已含完整和弦，优先移动低音而不是重写全部和弦。
4. **补或删和弦音。** 转位后检查和弦三音、五音是否缺失；删除额外音前先看它是否构成经过、悬留或 borrowed chord。
5. **连内声部。** 保留共同音，缩短旋律大跳；避免导音不必要的重复，不用声部交叉制造混乱。
6. **修和声节奏。** 调整和弦音起点、音长与释放，保留尾音；音频拼接时用短淡化并检查瞬态，不用拉伸掩盖速度错误。
7. **回听与回退。** 先听旋律加低音，再加入和声，最后听总和；每次只改一类事件，失败就回到上一版。

编辑无法恢复明确结构时，应换候选或局部重生成，而不是把整曲修成另一首。MIDI 导入、命名与回读检查见[DAW 导入检查单](../daw-import-checklist/)与[MIDI 后期编辑](../midi-post-editing/)。

## 四类失败案例与下一步

1. **级数全对，低音全错。** 根音出现不代表转位正确。按小节列出最低音，只修低音；若旋律依赖原低音，先解决冲突再移动。
2. **和弦密度失控。** 每拍出现新和弦，常由过多经过音、重复触发或提示冲突造成。先保留段落锚点，删去未要求的中间和弦，再把密度减半。
3. **副歌更响却不推进。** 和声与主歌完全相同，低音和终止也没有变化。给副歌换 bass line 或终止方向，一次只改一个变量，不靠增加配器掩盖。
4. **转调像断歌。** 新调出现太早，旧调尾音未解决。退回两小节共同和弦，统一速度与音区，保留一个可辨认的旋律音作为接缝。

失败记录要写“小节 + 声部 + 现象 + 证据 + 动作”。“感觉不对”无法复测；“第 12 小节最低音为 A，目标为 B”可以定位到一次转位修正。

## 练习：做四版可复核的和声锁定

选八小节、4/4、96 BPM 的 C 大调器乐。A 用 I–V–vi–IV，每小节一个原位和弦；B 只把 V 改成 V6；C 只把每小节一个改为每两拍一个；D 保留 A 的锚点，加入一个带解决的悬留音。每版至少生成两条候选，匹配响度后随机盲听。

交付目标表、MIDI 测量表、四版音频和修改记录。通过标准是：级数与段界可辨认，最低音与转位有证据，和声节奏没有意外加倍，旋律冲突能解释，转调或终止没有断接；能说出哪一处是软偏好、哪一处是硬约束。不要把浏览器合成示例当成模型结果或精确转位示范。

```audiolab
{"type":"progression","key":"C4","degrees":["I","V","vi","IV"],"beat":0.9,"label":"合成级数进行练习","label_en":"Synthesized degree progression","hint":"浏览器合成示意；只用于熟悉级数顺序，不演示转位、和声节奏或模型锁定效果。","hint_en":"A browser-synthesized degree-order exercise; it does not demonstrate inversion, harmonic rhythm or model locking."}
```

这个组件提供固定级数顺序，不能替代自己的 A–D 候选。练习的价值在于能打开 MIDI、指出最低音和换和弦点，并解释每次修改为何没有破坏旋律。
:::

::: en
## Correct chords do not prove locked harmony

Write C–G–Am–F and all four chords may appear while the bass leaps upward every bar and the chorus never lifts. Harmony locking checks at least four things: key and scale degrees, the lowest sounding note, when each chord changes, and how melody meets the current harmony. Chord names alone leave inversion, voicing and duration to the model.

Separate targets from evidence. Degrees, slashes and beat positions are conditions sent to a generator; actual pitches, onsets and durations in exported MIDI are the acceptance record. Even a dedicated chord control does not turn prose into an exact-chord guarantee. Measure the export section by section instead of declaring success because the prompt was complete.

## Turn section boundaries into a harmony checklist

The diagram was drawn to map form. Read it as a boundary table for harmony: mark verse, chorus and bridge first, then specify key, degrees, bass and chord-change positions at every entrance, exit and modulation.

```image
{"src":"assets/images/structure-control.svg","alt":"六十四小节段落图被用作和弦锁定检查表，在主歌、副歌与桥段边界标出调性、级数、低音、转位及和声节奏，并检查接缝处的延留音与尾音。","alt_en":"A sixty-four-bar section map doubles as a harmony-lock checklist, marking key, scale degrees, bass, inversion and harmonic rhythm at verse, chorus and bridge boundaries while checking suspensions and tails at seams.","caption":"自绘示意图：把和声约束写进段落边界，再逐小节核对；图中安排不是精确和弦进行保证。","caption_en":"Original diagram: place harmony constraints at section boundaries and verify bar by bar; the diagram is not a guarantee of an exact chord progression.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Do not write instructions for every ornament. Lock structurally decisive points first: section openings, cadences, two bars around modulation and the chorus downbeat. Anchoring these places is more useful than adding adjectives when whole-song locking fails. See [controlling song structure](../structure-control/).

## Degrees lock function and key relationships

Roman numerals express function by scale position. In C major, I is C major, V is G major and vi is A minor; ii and iii use lowercase, while vii° marks diminished quality. Case already carries the third. In D major, I–V–vi–IV becomes D–A–Bm–G without changing the functional relationship.

| Instruction | Meaning | Export check |
|---|---|---|
| C major, I–V–vi–IV | Four in-key functions and their order | Does each degree appear in sequence? |
| V6 | First inversion of V; lowest note B in C major | Is the bass B rather than merely an audible G? |
| IV/F | Second inversion of IV; bass F | Is F below every sounding harmonic pitch? |
| Bar 9, iv→I | Borrowed minor subdominant returns to tonic | Is the fourth-degree third lowered, and where does it resolve? |
| C to D, bars 9–10 transition | Connect keys through a common chord | Is the transition chord valid in both keys? |

A modulation needs the old key's ending bar, the common chord, the new key's first bar and its tonic. G in C major is IV in D major and can serve as a pivot; smoothness still depends on melody, bass and surrounding cadences. Give borrowed chords a function and location, or the model may treat them as mistakes. A secondary dominant such as V/V also needs its target; do not confuse that slash with inversion.

## Bass and inversion: identify the lowest voice first

A root belongs to the chord name; a bass is the actual lowest harmonic pitch. C/E still has root C but bass E. Root, first and second inversions change bass position, not scale-degree identity, while changing perceived stability.

For a five-bar C-major passage, use C under I, E under I6, F under IV, G under V, then C under I. The bass line C–E–F–G–C is easy to audit while upper voices retain common tones and move locally. “Smooth bass” alone supplies neither destinations nor bar-by-bar positions.

Exclude percussion, then find the lowest sounding pitched voice at each measurement point. An arpeggio may expose a different lowest pitch on each beat; a sustained bass can continue beneath later chords. Passing notes, appoggiaturas and bass arpeggios may briefly change that floor, so interpret duration and function before declaring a new inversion.

## Harmonic rhythm is not the drum pattern

Harmonic rhythm describes how often harmony changes, not note rhythm. I may last two bars or change every beat; striking one triad three times does not create three chords. Write “one per bar,” “one every two bars,” or the exact change beat, then state whether common tones sustain.

| Section | Degrees | Bass | Change point |
|---|---|---|---|
| Verse 1–8 | I–V–vi–IV | C–G–A–F | Beat 1 of each bar |
| Pre-Chorus 9–12 | ii–V–I–V | D–G–C–G | Beat 1 of each bar |
| Chorus 13–20 | I–V–vi–IV | C–B–A–F | Beat 1; V in first inversion |

Suspensions and anticipations can make a change seem early or late. Melody may hold an old note before resolving, or harmony may arrive while melody lands one beat later. Name permitted non-chord tones and resolution positions; otherwise intentional design is hard to distinguish from an error. Align tempo and metre before beat positions; see [tempo, key and form in prompts](../tempo-key-and-form-in-prompts/).

## Lock boundaries: hard constraints, preferences and open space

Classify every instruction. **Hard constraints** cover key, section degrees, specified bass, change beats and cadences. **Soft preferences** cover nearby voice leading, reduced leaps and chorus brightness. **Open space** covers passing notes, ornaments and some inner voices. Forcing every melody note into a chord produces correct but mechanical motion.

One workable boundary locks verse degrees and bar-by-bar bass, the chorus downbeat and final cadence, and only the common chords around bridge modulation. Other voices may move sensibly. Prefer native MIDI or chord inputs when available; text-only models usually express tendencies. Either route still needs the same export checklist.

```prompt-builder
{"title":"和弦锁定提示构建器","title_en":"Chord-lock prompt builder","description":"把调性、级数、低音、转位、和声节奏和验收边界组合成可复制文本；它只组合文字，不调用模型，也不保证精确执行。","description_en":"Combine key, scale degrees, bass, inversions, harmonic rhythm and acceptance boundaries into copyable text. It only assembles wording, calls no model and guarantees no exact execution."}
```

This original teaching template is not model-specific syntax. Replace bracketed values and retain only inputs the current tool actually supports:

```
Key: [C major]. Section: [Verse, bars 1–8], 4/4, target [96] BPM.
Harmony: I–V–vi–IV, changing on beat 1 of each bar; bass C–G–A–F, all root position.
Boundaries: stop on V in bar 8 and return to I on the next section's downbeat; permit V6 only in bar [4].
Melody: use chord tones as a skeleton with passing and neighbouring tones; avoid unplanned semitone clashes on strong beats.
Acceptance: export MIDI and log degrees, lowest notes, change beats and cadences bar by bar. Text conditions are not exact-execution guarantees.
```

## Melody conflict: not every non-chord tone needs repair

Melody naturally uses passing, neighbouring, appoggiatura, suspension and anticipation tones. They may not belong to the current chord, yet they create motion. Snapping every note to a chord tone can produce frame-by-frame consonance while breaking direction, stress and breath.

Mark melodic accents and long notes before judging clashes. In C major, leading tone B often tends to C and fourth-degree F toward E; doubling B in melody and an inner voice can also weaken hierarchy. When a new chord conflicts with a held melody note, try delaying the change, choosing an inversion containing that note, revoicing another inner part, or editing only the clashing beat.

For example, a held B against F major creates an augmented fourth that needs explanation. Let F enter a beat later while B resolves to C, or change B to A or C; if the tritone is deliberate, identify it as a borrowed tone and state its destination. Phrase function decides the repair. “Every note must be chordal” is not a sufficient rule. See [controlling melody](../melody-control/) for input trade-offs.

## Measure after generation with pitches and time

Save the MIDI unchanged, then verify project tempo, metre, bar origin and channels. Place notes on the correct grid first; otherwise every beat-level conclusion is wrong. Finished audio lacks independent note events, so transcription, a piano roll or manual marking is required, with uncertainty stated.

1. **Build the target table.** Record key, expected degrees, bass, inversion, harmonic rhythm and cadence for every section before comparison.
2. **Sample harmony.** At each intended change point and either side, collect simultaneously sounding pitches; classify note names while excluding percussion and very short ornaments.
3. **Track the floor.** Record lowest note and duration at each sample, distinguishing sustained bass, arpeggio low points and real inversions.
4. **Count changes.** Near target beats, look for disappearing common tones, entering new tones and bass motion. Rearticulating the same chord is not a change.
5. **Inspect seams.** Listen separately to two bars before modulation, chorus downbeats and final cadences; mark overlapping tails, accidental rests and extra transition chords.

Produce a target–measured–difference–action table. If the target is V6 but the export has root-position V, record bass G rather than B and decide whether repair is justified. Numbers locate problems; no fixed tolerance replaces listening. Locking passes only when MIDI evidence and listening agree. See [evaluating generations](../evaluating-generations/).

## MIDI and DAW repair: bass first, inner voices second

1. **Preserve and split.** Keep the generated file; separate melody, harmony, bass and percussion, checking that drums are not mapped to pitched channels.
2. **Align the grid.** Unify tempo, metre and start point, correcting only confirmed displacement rather than quantising everything.
3. **Repair bass.** Change each bar's lowest note from the target table. If the upper voices already form a complete chord, move the bass before rewriting the whole voicing.
4. **Complete or remove tones.** After inversion, check whether third and fifth survive. Before deleting an extra note, test for a passing tone, suspension or borrowed chord.
5. **Connect inner voices.** Retain common tones, reduce large melodic leaps and avoid unnecessary leading-tone doubling or voice crossing.
6. **Repair harmonic rhythm.** Adjust chord onsets, lengths and releases while preserving tails. Use short crossfades for audio joins and inspect transients; never disguise tempo errors through stretching.
7. **Listen and revert.** Hear melody plus bass first, then harmony, then the sum. Change one event class at a time and return to the prior version after failure.

When editing cannot recover the intended structure, choose another candidate or regenerate locally instead of repairing the piece into a different song. See the [DAW import checklist](../daw-import-checklist/) and [MIDI post-editing](../midi-post-editing/).

## Four failures and their next actions

1. **Degrees correct, bass wrong.** Root presence does not prove inversion. List the lowest note per bar and repair bass first; resolve melodic dependence before moving it.
2. **Harmonic density explodes.** New chords on every beat often come from excess passing tones, repeated triggers or conflicting instructions. Keep section anchors, remove unrequested intermediate chords, then halve density.
3. **The chorus is louder but static.** Identical harmony, bass and cadence make a weak lift. Change the chorus bass line or cadential direction, one variable at a time, rather than hiding repetition with more instruments.
4. **Modulation sounds like another song.** The new key arrives early while old-key tails remain unresolved. Return to two bars of common harmony, align tempo and register, and retain one recognisable melody tone across the seam.

Write failures as “bar + part + symptom + evidence + action.” “Feels wrong” cannot be retested; “bar 12 bass is A, target B” locates an inversion repair.

## Exercise: build four auditable harmony locks

Choose eight bars of C-major instrumental music in 4/4 at 96 BPM. A uses I–V–vi–IV, one root-position chord per bar; B changes only V to V6; C changes only to one chord every two beats; D retains A's anchors and adds one resolving suspension. Generate at least two candidates per version, match loudness and randomise blind listening.

Submit the target table, MIDI measurement sheet, four audio versions and revision log. Pass when degrees and boundaries are recognisable, bass and inversion have evidence, harmonic rhythm does not accidentally double, melodic clashes are explainable, and modulation or cadence has no broken join. Identify which requirements are hard constraints and which are preferences. Never present a browser-synthesized example as model output or an exact inversion demonstration.

```audiolab
{"type":"progression","key":"C4","degrees":["I","V","vi","IV"],"beat":0.9,"label":"合成级数进行练习","label_en":"Synthesized degree progression","hint":"浏览器合成示意；只用于熟悉级数顺序，不演示转位、和声节奏或模型锁定效果。","hint_en":"A browser-synthesized degree-order exercise; it does not demonstrate inversion, harmonic rhythm or model locking."}
```

The component supplies a fixed degree order, not your A–D candidates. The exercise succeeds when you can open MIDI, identify bass and change points, and explain why each edit preserved melody.
:::
