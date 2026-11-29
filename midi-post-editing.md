---
id: "midi-post-editing"
site: "ai"
cat: "C"
title: "MIDI 后期编辑"
title_en: "MIDI Post-Editing"
summary: "音高对了还不够，力度、微时序与时值才决定它像不像演奏"
summary_en: "Correct pitches are only the start; velocity, microtiming and note length make it sound played."
level: "core"
tags: ["MIDI", "力度", "微时序", "连断"]
tags_en: ["MIDI", "velocity", "microtiming", "articulation"]
alias: ["音符编辑", "MIDI 精修", "MIDI editing"]
order: 5
links: ["[[glossary:velocity]]", "[[glossary:rubato]]", "[[glossary:legato]]"]
instances: ["atepp-001283", "abcmisc-000554", "giantmidi-004005", "musicnet-000090"]
sources:
  - https://www.ableton.com/en/manual/editing-midi/
  - https://helpcenter.celemony.com/M5/doc/melodyneAssistant5/en/M5tour_QuickStart_assistant?env=live
updated: "2026-11-28"
---

::: zh
MIDI 后期编辑是把一组演奏指令变成可用的音乐决定，不是给一段录音“补细节”。音高正确只说明事件被识别出来；速度、句法、声部关系、音色映射和控制器是否成立，仍要在 DAW 里逐项确认。保留原件，逐类修改，最后回读成音频。

## 先确认材料边界

MIDI 记录音符起止、力度、音高、弯音与控制器等事件，不包含原始声波、房间、完整音色或录音里的全部表演细节。它需要音源才能发声；同一份文件换音色、换通道或换弯音范围，结果会改变。编辑 MIDI 能改“怎样演奏”，不能自动复原“怎样录音”。

音频转 MIDI 是估计，不是提取母带。重叠和弦、滑音、鼓组、混响尾与持续噪声更容易误判；转写会丢装饰音、误判和弦，也不能从成品混音可靠拆声部。若目标是保留原录音的音色和空间，应编辑音频，或采用“原音频作参考、MIDI 作可替换控制层”的混合路线。更多导入检查见[DAW 导入检查单](../daw-import-checklist/)。

## 速度、调性与网格先对齐

先核对 BPM、拍号、首拍、片段起点与速度映射。均匀偏移通常移片段；首拍间距变化才是漂移，需 tempo map 或重转写。音乐性渐快渐慢不要拉直。调性标记不等于移调；改调还要检查音域、和声、移调乐器和弯音曲线。

网格必须服从音乐。4/4 十六分、三连音、六八拍和摇摆八分不能共用一套量化设置；滚奏、倚音和自由速度也应保留。先标出稳定声部和错位事件，再选网格，详见[生成结果的量化](../quantization-of-generated-parts/)。

## 编辑顺序与教学图

```image
{"src":"assets/images/rhythm-control.svg","alt":"MIDI 后期编辑从速度、调性与网格校准开始，经过选择性量化、力度、时值、微时序和控制器编辑，最后在 DAW 中回读验收。","alt_en":"MIDI post-editing moves from tempo, key and grid alignment through selective quantization, velocity, duration, microtiming and controller edits, ending with DAW round-trip verification.","caption":"自绘示意图：MIDI 是演奏指令而非原始录音；先修结构与句法，再修表演细节，最后回读对照。","caption_en":"Original diagram: MIDI is a performance instruction, not a raw recording; repair structure and phrasing before performance detail, then round-trip and compare.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

推荐顺序是：备份与对齐 → 修音高、和弦及声部 → 修时值与连断 → 建力度层级 → 清理弯音和控制器 → 做局部微时序 → 回读。不要先随机人性化，再量化；也不要用母带或混响掩盖音符编辑错误。

## 量化只修需要修的音

量化强度是向网格靠近的比例，不是越接近 100% 越专业。只修远离设计位置的音，骨干与成立的摇摆不动。起点量化不修时值；终点量化会改变断奏、连奏与休止。滚奏和琶音用选区，避免挤成齐击。保留 A/B，对照参考音频确认重音。

## 力度、时值与微时序各管一件事

力度范围是 0–127，但线性数值不等于线性响度，要在目标音源上听。先分三到五级：锚点、主音、经过音、和声内声部，再逐句调整。不要归一所有音，也不要把旋律高音一律加强。音区冲突先移声部或删冗余层，力度救不了错误编曲。

时值由音符起止和音源释放共同决定。短音要留足起音，长音不能盖住下一和声；同音重叠可能重新触发，也可能被忽略。延音踏板 CC64 会让声音超过 note-off，改音长时必须一起检查。先确定句尾、气口和连断，再画力度曲线。

微时序只动关键事件。底鼓、贝斯或强拍和弦作锚点；军鼓、和弦错开与旋律尾音再试几毫秒偏移。先补偿已确认的链路延迟，再保留有理由的松弛。不要给每轨加同一随机量；听感起点还受采样零点和音源影响。关系调整见[节奏控制](../rhythm-control/)。

## 弯音、控制器与声部编辑

弯音按通道影响正在发声的音。常见中心值 8192、默认范围约 ±2 半音，但须按音源确认；移调或换音色后要复查。先设范围，短弯结束回中心，换和弦前避免残留。自动曲线与手动事件叠加时只留一套意图。

CC1 调制、CC7 音量、CC11 表情、CC64 踏板和 CC10 声像按功能清理，音源专属控制器也需检查。删掉选区外的孤立事件，防止换音色后跳音量或粘踏板；宿主自动化不要与 MIDI 控制重复。

声部按音乐角色拆分，不按“每个音一个轨”。保留低音、和声骨架与旋律轮廓，处理声部交叉、重复音、错误八度和遮蔽。删内声部后复听和声；转写和弦归属不确定时，对照原录音逐小节确认。配器分工见[编曲控制](../arrangement-control/)。

## 完整案例：八小节钢琴与弦乐

教学案例《留白》为 4/4、92 BPM、C 大调。素材是一段钢琴排练录音，经音频转写得到 MIDI，目标是把铺底换成弦乐，同时保留钢琴主题。**转写稿问题**：速度标记与实际不符；第三小节把 F 误检成 F♯；全部力度为 80；和弦占满时值；踏板事件粘住；铺底与右手旋律挤在同一音区。

编辑按七步完成。第一，铺 92 BPM 参考脉冲，核对八小节首拍，统一片段起点，不逐音符拉直。第二，补 C 大调标记，对照原录音修回 F，并确认钢琴与弦乐的记谱音高。第三，分出钢琴旋律、钢琴和弦、低音和弦乐铺底；铺底只留根音、五音与上方色彩音，避开旋律音区。第四，只量化第三、六小节明显错位的装饰音，其余保留原有滚奏与轻微滞后。第五，和弦时值收至约格子的七至八成，句尾留呼吸，踏板在和声切换前释放。

第六，旋律力度先试 64–96 的短语范围，强拍与句峰较高，经过音和句尾较低；和弦 42–58，低音 70–82。数值只是该音源的起点，不跨库照搬。强拍旋律保持锚点，部分和弦听感起点晚约 6 毫秒，保留原有 10–18 毫秒滚奏。第七，确认弦乐弯音范围，只在句尾做回中心的短弯音；用低幅度 CC11 做长音表情，保留 CC64 切换，清除其他残留。

导出后用干净 DAW 会话回读，渲染钢琴、弦乐和全奏，再与转写稿及原排练音频比较。通过标准是音高与和声正确、速度一致、句尾清楚、踏板不粘、弯音不越界；不是声称复刻了原录音。

## 失败案例：修得整齐却坏了音乐

另一版把八轨全选后 100% 量化，再给所有音符加随机偏移、统一力度并整体移调。结果三连音被拉直，滚奏挤成齐击，旋律重音消失，弦乐突然变响；移调后弯音范围未重设，长音出现滑音，重新导入时踏板仍粘住。更根本的错误，是把音频转 MIDI 误当成原始分轨，继续修并不存在的录音信息。

恢复时回到只读原件，撤掉全局人性化与统一力度，按声部重建网格、时值和控制器；如果原音频的音色不可替代，就保留音频，不强行用 MIDI 替换。每次回退都记录版本与原因。

## DAW 回读与验收

把原始 MIDI、编辑 MIDI、回读 MIDI、参考音频和渲染音频分别存档。新建干净会话，从同一时间零点导入，检查 BPM、拍号、调性标记、通道、音色切换、音符数量、起止、力度、弯音范围与控制器。重点听接缝、长音释放、循环点和音源切换；再做一次 Solo 与全奏对照。

交付时附编辑记录：改了哪些小节、为何改、哪些转写不确定、哪些声音来自音源而非 MIDI。文件与工程依赖按[DAW 导入检查单](../daw-import-checklist/)复核。MIDI 通过表示控制层可编辑、回读一致，不表示它拥有原始录音的全部信息。

## 练习：做一份可复现的编辑包

选四小节、有权使用的 MIDI，或把自己的音频转成 MIDI。A 保留原稿；B 只修速度、音高、声部和时值；C 再加力度、弯音与控制器；D 最后做局部微时序。每版匹配响度、随机顺序盲听，记录锚点、句法、自然度和新问题。

交付原始文件、A–D 四份 MIDI、回读 MIDI、三条渲染音频和一张变更表。通过标准是能解释每次修改解决了什么、没有破坏什么，并能在干净会话里重现。下面的合成短句只有固定音符与等力度，用作起始参照；它不是模型输出，也没有处理前后版本，实际对照请使用自己的 A–D。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","D4","E4","G4","E4","D4","C4","G3"],"label":"固定钢琴短句参照","label_en":"Fixed piano phrase reference","hint":"浏览器合成示意；不是模型输出或处理前后对比。","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```
:::

::: en
MIDI post-editing turns performance instructions into usable musical decisions; it does not add missing detail to a recording. Correct pitches show only that events were identified. Tempo, phrasing, part relationships, sound mapping and controllers still need checking in a DAW. Preserve the original, change one problem class at a time, and round-trip the result into audio.

## 1. Identify the material first

MIDI stores note starts and ends, velocity, pitch, bend and controller events. It does not contain the original waveform, room, complete timbre or every detail of the recorded performance. A sound source is required, and changing library, channel or bend range changes the result. MIDI editing controls how something is played; it does not automatically reconstruct how it was recorded.

Audio-to-MIDI conversion is estimation, not master extraction. Monophonic lines, clear attacks and steady metre convert more reliably than overlapping chords, slides, drums, reverb tails and continuous noise. Transcription can lose ornaments, misassign chord tones and cannot reliably separate voices from a finished mix. To preserve the original tone and space, edit audio or use a hybrid route: original audio as reference, MIDI as a replaceable control layer. See the [DAW import checklist](../daw-import-checklist/).

## 2. Align tempo, key and grid

Check actual BPM, metre, first downbeat, clip start and tempo map. A constant section offset usually calls for moving the clip; increasing downbeat spacing indicates drift and needs a tempo map or fresh transcription. Do not flatten intentional acceleration. A key-signature marker is metadata, not automatic transposition. Changing key also requires checking register, harmonic function, transposing instruments and existing bend curves.

The grid must follow the music. Sixteenths in 4/4, triplets, six-eight and swung eighths need different settings; rolls, grace notes and rubato deserve protection. Mark stable parts and genuinely wrong events before choosing a grid. See [quantisation of generated parts](../quantization-of-generated-parts/).

## 3. Follow the editing order

```image
{"src":"assets/images/rhythm-control.svg","alt":"MIDI 后期编辑从速度、调性与网格校准开始，经过选择性量化、力度、时值、微时序和控制器编辑，最后在 DAW 中回读验收。","alt_en":"MIDI post-editing moves from tempo, key and grid alignment through selective quantization, velocity, duration, microtiming and controller edits, ending with DAW round-trip verification.","caption":"自绘示意图：MIDI 是演奏指令而非原始录音；先修结构与句法，再修表演细节，最后回读对照。","caption_en":"Original diagram: MIDI is a performance instruction, not a raw recording; repair structure and phrasing before performance detail, then round-trip and compare.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Use this order: back up and align → repair pitches, harmony and voices → repair duration and articulation → build velocity hierarchy → clean bends and controllers → adjust local microtiming → round-trip. Do not randomise first and quantise afterwards, or hide editing errors with mastering and reverb.

## 4. Quantise only what needs it

Quantise strength is the proportion of movement toward a grid, not a professionalism setting. Repair notes far from their intended positions while leaving convincing anchors and established swing alone. Onset quantisation does not repair duration; end quantisation changes staccato, legato and rests. Quantise a selection for rolls and arpeggios rather than collapsing the group. Keep before-and-after versions and compare accents with the reference audio.

## 5. Separate velocity, duration and microtiming

Velocity runs from 0 to 127, but linear numbers do not mean linear loudness; judge them on the target library. Build three to five levels: anchor, principal note, passing note and inner harmony. Then shape each phrase. Do not normalise everything or strengthen every high melody note. If registers collide, move or remove parts first; velocity cannot rescue wrong orchestration.

Duration depends on note ends and source release. Short notes still need an attack; long notes must not cover the next harmony. Overlapping equal pitches may retrigger or be ignored, depending on the instrument. Sustain pedal CC64 extends sound beyond note-off, so check it whenever lengths change. Establish phrase endings, breaths and articulation before drawing velocity curves.

Microtiming moves decisive events only. Use kick, bass or strong-beat chords as anchors, then try millisecond offsets on snare, chord respacing or melodic releases. Compensate confirmed routing latency before adding expressive delay. Do not give every track the same random offset; sample zero points and source attacks also affect perceived onset. For relationships between parts, see [rhythm control](../rhythm-control/).

## 6. Edit bends, controllers and voices

Pitch bend normally affects sounding notes on a channel. A common centre is 8192 with a default range near ±2 semitones, but confirm the source; recheck after transposition or a library change. Set range before bending, return short bends to centre, and prevent residual bend across a new chord. When manual events and an automation curve overlap, retain one intention.

Clean controllers by function: CC1 modulation, CC7 volume, CC11 expression and CC64 sustain; also inspect CC10 pan and source-specific controls. Remove isolated events outside the selection so a new library does not jump in volume or hold the pedal. Avoid accidentally stacking host automation with duplicate MIDI control.

Split voices by musical role, not one track per note. Preserve bass, harmonic skeleton and melodic outline while fixing crossings, duplicates, octave errors and masking. Recheck harmony after thinning inner voices. Where audio transcription leaves chord ownership uncertain, confirm bar by bar against the original recording. See [arrangement control](../arrangement-control/).

## 7. Complete case: eight bars of piano and strings

The teaching case “Room to Breathe” is eight bars of 4/4 at 92 BPM in C major. A piano rehearsal recording was transcribed to MIDI; the target is to replace the pad with strings while retaining the piano theme. **Problems in the transcription:** the tempo marker disagrees with the performance; bar three turns F into F♯; every velocity is 80; chords fill their full slots; pedal events stick; and the pad crowds the right-hand melody.

Seven stages repair it. First, place a 92 BPM reference, check eight downbeats and align the clip start without straightening every note. Second, add the C-major marker, restore F against the recording and confirm written pitch for piano and strings. Third, split piano melody, piano chords, bass and string pad; retain roots, fifths and upper colour tones in the pad while keeping clear of the melody register. Fourth, quantise only clearly wrong ornaments in bars three and six, preserving rolls and slight lag elsewhere. Fifth, shorten chords to roughly seventy to eighty percent of their slots, leave phrase-end breathing room and release pedal before harmonic changes.

Sixth, try a melody velocity span of 64–96 across the phrase, with stronger downbeats and peaks and softer passing notes and endings; use 42–58 for chords and 70–82 for bass. These are starting values for this library, not transferable presets. Keep melody downbeats anchored, place selected chord attacks about 6 ms later and preserve the original 10–18 ms roll. Seventh, confirm string bend range, use only short returns to centre at phrase ends, shape long notes with low CC11 values, retain intended CC64 changes and clear other residue.

Reimport the export into a clean DAW session, render piano, strings and full ensemble, then compare with the raw transcription and rehearsal recording. Pass criteria are correct pitches and harmony, consistent tempo, clear endings, no stuck pedal and no excessive bend—not a claim to recreate the recording.

## 8. Failure case: tidy but broken

Another version quantised all eight tracks at full strength, added random offsets to every note, normalised velocity and transposed globally. Triplets straightened, rolls collapsed into unison, melodic accents disappeared and strings jumped in level. Because bend range was not reset after transposition, long notes slid; stuck pedal remained on reimport. The deeper mistake was treating audio-to-MIDI output as original stems and trying to repair recording information that was never present.

Recovery means returning to the read-only original, removing global humanisation and normalisation, and rebuilding grid, duration and controllers by voice. If the original audio carries irreplaceable tone, keep it rather than forcing a MIDI replacement. Archive every rollback with its reason.

## 9. Round-trip and accept in the DAW

Archive original MIDI, edited MIDI, round-tripped MIDI, reference audio and rendered audio separately. Import into a clean session from one time zero and check BPM, metre, key marker, channels, program changes, note count, starts and ends, velocity, bend range and controllers. Listen especially at seams, long releases, loop points and library changes, then compare solo and full ensemble.

Deliver an edit log naming changed bars, reasons, uncertain transcription points and which sounds come from the library rather than MIDI. Verify files and session dependencies with the [DAW import checklist](../daw-import-checklist/). Passing MIDI means the control layer is editable and round-trips consistently; it does not mean it contains all information from the original recording.

## 10. Exercise: build a reproducible edit package

Choose four bars of MIDI you may use, or transcribe your own audio. A retains the original; B repairs only tempo, pitch, voices and duration; C adds velocity, bends and controllers; D finishes with local microtiming. Match loudness, randomise order and blind-listen, recording pulse, phrasing, naturalness and new problems.

Deliver the source, A–D MIDI files, round-tripped MIDI, three audio renders and a change table. Pass when you can explain what each edit solved, what it preserved and how to reproduce it in a clean session. The synthesized phrase below has fixed notes and equal velocity as a starting reference. It is not model output or a before-and-after demonstration; use your own A–D versions for the real comparison.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","D4","E4","G4","E4","D4","C4","G3"],"label":"固定钢琴短句参照","label_en":"Fixed piano phrase reference","hint":"浏览器合成示意；不是模型输出或处理前后对比。","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```
:::
