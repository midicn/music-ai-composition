---
id: "mono-check-ai"
site: "ai"
cat: "D"
title: "AI 混音的单声道兼容"
title_en: "Mono Compatibility for AI Mixes"
summary: "生成素材的宽度常靠声道差异撑着，单声道一求和就露出抵消、变薄和残留。"
summary_en: "Generated width often relies on channel differences; mono summing reveals cancellation, thinning and residue."
level: "core"
tags: ["单声道", "相位", "相关性", "AI 分轨", "验收"]
tags_en: ["mono", "phase", "correlation", "AI stems", "acceptance"]
alias: ["单声道检查", "相位兼容", "折叠测试", "mono check"]
order: 141
links: ["[[glossary:phase-check]]", "[[glossary:stereo-technique]]", "[[glossary:comb-filtering]]"]
instances: ["groove-000006 | 固定鼓组可导成左右同相与反相版本，供练习低频折叠；曲库 MIDI 本身不是 AI 相位证据", "groove-000007 | 第二组固定节奏用于重复折叠测试，比较底鼓与军鼓在单声道中的稳定性", "mutopia-000818 | 声乐与钢琴材料用于练习主旋律、伴奏和折叠后可懂度；播放本身不证明生成素材兼容"]
sources: ["https://www.ableton.com/en/live-manual/12/live-audio-effect-reference/", "https://www.ableton.com/en/live-manual/11/audio-fact-sheet/"]
updated: "2026-11-28"
---

::: zh
## 先定义什么必须活下来

单声道兼容不是把整首歌变得一样宽，而是确保左右声道相加后，音乐的关键信息仍然成立。至少要保护四件事：底鼓与贝斯的低频、主唱的词义、副歌的记忆点，以及节奏组的推进。宽度、空气感和装饰音可以损失，主角不能消失。先写下这四件事，才知道切换单声道后该修哪里。

检查对象必须是实际要交付的音频。生成成品、分轨相加、预母带和最终限幅文件可能表现不同；只在 DAW 里按一下 Mono 不够。保存未处理版本，固定包含主歌、副歌、段落切换和尾音的片段，再按相同电平比较立体声与单声道。完整工序见[混 AI 分轨](../mixing-ai-stems/)，宽度设计见[声场与宽度](../stereo-and-width/)。

## 相位、极性与相关性不是一回事

相位描述两个波形在时间上的对应关系；极性描述信号是否反号。把一路信号整体反相，可以造成约 180° 的相位差，但“有相位问题”不等于“翻个极性就能修”。梳状滤波来自直达声与延迟、反射或另一份近似波形相加，某些频率被抬高，另一些被抵消。移开几毫秒可能把深坑搬到别处，并没有恢复原始声音。

相关性表把左右声道的相似程度压成一个数：+1 表示高度同相，0 表示没有稳定相关，-1 表示反相。它是平均线索，不是判决书。短暂负值可能来自镲片或宽混响；关键人声、贝斯和主题动机若持续为负，才需要优先排查。表计也会被电平与频率构成影响，所以先听消失的部位，再看数值，最后按频段或片段定位。

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"单声道兼容检查从左右声道求和与相关性观察开始，依次检查低频、人声、宽度和分轨残余，再按修复顺序处理，最后在手机、电视和耳机上验收。","alt_en":"Mono compatibility checks begin with left-right summing and correlation, then inspect low end, vocals, width and stem residue before ordered repair and phone, TV and headphone acceptance.","caption":"自绘示意图：先定位抵消来源，再按顺序修复；许可为 midicn · CC BY 4.0。","caption_en":"Original diagram: locate the cancellation source before repairing in order; licensed by midicn under CC BY 4.0.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

单声道求和会去掉侧声道信息。中侧表达中，M 约等于左右相加，S 约等于左右相减；按单声道播放时，S 不再进入结果。因此，完全由侧声道承载的钩子会消失，而主要在中声道的底鼓通常更稳。不要为了让表变绿而消灭所有侧声道，目标是保留音乐内容，同时让宽度在折叠后仍有合理退化。

## 宽度与低频要分开处理

宽度可以来自声像电平差、到达时间差和相位差。前两种在单声道下通常保留主体，第三种最容易造成抵消。AI 生成素材常把整段铺底、镲片和混响一起展开，听感宽阔，却不一定每个频率都能折叠。先用声像和配器制造左右位置，再给非关键层少量相位宽度；不要先开满扩宽器，再用单声道补救。

低频波长长，几毫秒的通道差就可能形成明显梳状滤波。底鼓、贝斯、低音铺底和低音返送要单独检查。低于约 120 Hz 通常适合保持居中，但分频点应按实际素材决定，不是固定公式。先关掉立体声增强与低频混响返回，再比较单声道；若仍变薄，检查导入偏移、极性和源文件本身。不要为了对齐底鼓，把不同音高的贝斯音符硬移到同一瞬态。

## 人声与 AI 分轨残余

主唱应先在中声道成立，再考虑和声与 double 的宽度。人声叠层稍有延迟就会在单声道里出现空洞、鼻音或辅音抖动；牙音、气口和词尾尤其容易暴露问题。把左右 double 分别 Solo，再一起折叠；若一条明显更稳，就降低另一条、收窄延迟或改成居中单声道。和声可以保留少量宽度，但不能盖住主唱的词义。相关方法见[叠录与和声](../vocal-doubling-and-harmony/)。

AI 分轨还有另一类风险：它们常是从成品估计的声部，不是原始录音。主唱尾音可能留在其他轨，镲片会渗进铺底，贝斯泛音可能被分到别处；不同轨还可能带不同延迟和混响残余。先比较“分轨相加”与原候选，确认缺失和偏移，再判断是相位还是分离伪影。极性翻转修不了抽吸、水声和残留；关键声部失真时应重新分离、索取导出或重生成，详见[分轨验收表](../stem-acceptance-sheet/)。

## 折叠测试要测整条链

折叠测试至少做三处：分轨求和处、混音总线处理前、最终导出文件。每一处都保留立体声参考，使用相同的起止点。先关闭限幅和响度补偿造成的干扰，确认 Mono 按钮没有把整体音量突然提高六分贝而制造“更好”的错觉。快速切换时先判断低频是否变薄、人声是否发空、主题是否后退，再看相关性表。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q e e q","bpm":108,"cycles":2,"label":"八拍折叠练习","label_en":"Fold-down practice anchor","hint":"用稳定节拍当锚点，在 DAW 中来回切换立体声和单声道；浏览器节奏不是相位样本。","hint_en":"Use the steady pulse as an anchor while toggling stereo and mono in the DAW; this browser rhythm is not a phase sample."}
```

再分别听左声道和右声道，寻找只在一侧存在的元素；有条件时用中侧监听检查 Side 是否承载了不可缺少的信息。把问题写成“时间点＋声部＋症状”，例如“00:18 副歌铺底变薄，相关性持续为负”。最后播放实际交付文件，而不是只相信工程状态。比较方法沿用[盲听测试](../blind-listening-tests/)。

## 修复顺序：先救内容，再收宽度

推荐顺序是：备份与验收 → 关闭新增宽度和空间效果 → 确认共同起点 → 对确认的偏移做小幅校正 → 测试极性 → 稳住低频 → 保住人声与主题 → 收窄或减少装饰层 → 重做平衡与必要动态 → 最后恢复少量宽度并检查母带。每一步都同时听立体声和单声道，副作用大于收益就撤回。

极性测试只针对同一事件的两份近似信号，并且要在完整编曲中反复确认。移时优先处理已证实的导入误差，幅度从小开始；不要把不同演奏强行对齐。宽度修复可先旁通扩宽器、缩短 Haas 延迟、降低 Side 或把关键层改为居中。单声道已经成立后，再一点点加回宽度，直到耳机有空间、折叠仍安全为止。

## 完整案例：一首生成曲的折叠返修

虚构项目《凌晨四点的高架》为 108 BPM、4/4 电子流行曲。原候选是 `REF_mix.wav`，工作版本从生成成品分离出鼓、贝斯、铺底、人声和其他五组。分离轨相加不等于原候选，所以原文件只作风格与结构参考，不追求无损重建。问题集中在 00:18 副歌和 01:06 桥段。

| 顺序 | 发现 | 动作与结果 |
|---|---|---|
| 1 验收 | 五轨同长；铺底开头多 9 ms；01:06 其他轨有可辨人声 | 保留共同零点，修正确认偏移；残留单独记录，不当作相位问题 |
| 2 关效果 | 副歌铺底挂满扩宽器，折叠后上层和弦消失 | 先旁通宽度与长混响，铺底主体恢复，立体声仅暂时变窄 |
| 3 低频 | 贝斯与底鼓在单声道发虚，贝斯整体反号后稳定改善 | 翻转贝斯极性；低频链改单声道，不继续移动不同音符 |
| 4 人声 | 左右 double 折叠后发空，词尾抖动 | 保留较稳的一路居中，另一路降约 4 dB 并缩短延迟，主唱词义恢复 |
| 5 残余 | 桥段其他轨的人声残留形成假厚度 | 局部自动化降低该轨；仍可闻则重分离，不用 EQ 掩盖 |
| 6 平衡与验收 | 手机人声被伴奏盖住，电视低频过多 | 先降铺底与低频返送，再恢复少量宽度；三种设备复听最终 WAV |

修复后，副歌不再靠侧声道撑起，贝斯在单声道保持厚度，主唱在手机和电视上可懂。副歌平均相关性由约 -0.32 回到约 +0.28，但通过标准不是这个数字，而是主题、人声和低频都在折叠后成立。若铺底只能在宽立体声里存在，就应接受它变窄或换一版生成。

## 失败样本：追着表计修，越修越空

另一位制作人看到相关性为负，就给鼓、贝斯和人声全部翻极性，又把贝斯左右复制后加 12 ms 延迟扩宽。为了让表变绿，他继续抬高底鼓、压低铺底，最后用总线限幅推响。耳机里低频轰、人声亮，单声道却几乎失去贝斯，副歌出现金属感，桥段残留更明显。

错误在于把平均相关性当成病因，对并非同一事件的声部使用极性修复，并把低频和主唱交给侧声道。正确做法是回到未处理版本，删除 Haas 扩宽，先分别检查底鼓与贝斯、主唱与 double，再处理真实偏移。若限幅已经破坏瞬态，就从预母带重导。修单声道不是把所有轨变绿，而是减少不可恢复的抵消。

## 手机、电视、耳机验收与练习

三种设备各有任务。耳机检查立体声细节、中心稳定性和折叠后的空洞；手机检查主唱、军鼓和记忆点是否还在，不拿它判断超低频；电视以中低音量检查对白式人声、中频拥挤和实际播放链路。先匹配听音音量，再比较版本；不要因为手机没有低音就把贝斯推得过响。验收时记录设备、片段、症状和结论，交付规范见[交付前检查](../delivery-qc/)。

练习选一段有权使用的 8–16 小节生成素材，完成三轮：第一轮只做折叠测试并列出抵消点；第二轮按修复顺序处理低频、人声和宽度；第三轮在三种设备上做响度匹配的随机 A/B。每轮保存 A0、B1、B2，并导出同长度立体声与单声道 WAV、时间点清单和处理记录。文末曲库材料只是制作受控版本的起点，不能代替真实 AI 分轨检查。通过标准是另一人能在手机或单声道条件下听出主唱、节奏和主题，同时耳机版本仍保留有意的宽度。
:::

::: en
## Define what must survive

Mono compatibility does not mean making every part equally narrow. It means the essential musical information still works when left and right are summed. Protect at least four things: kick and bass low end, the meaning of the lead vocal, the chorus hook and rhythmic momentum. Width, air and decoration may recede; the lead material must not disappear. Write those priorities down before deciding what to repair.

The object under test must be the audio you will actually deliver. A generated master, a stem sum, a pre-master and a limited final file can behave differently, so pressing one Mono button in the DAW is not enough. Save the untreated version, choose passages containing a verse, chorus, transition and tail, then compare stereo and mono at matched level. Follow the complete sequence in [mixing AI stems](../mixing-ai-stems/) and the width design in [stereo field and width](../stereo-and-width/).

## Phase, polarity and correlation are different

Phase describes how two waveforms correspond over time; polarity describes whether a signal is sign-inverted. Inverting one channel can create roughly a 180° phase difference, but “there is a phase problem” does not mean “flip polarity and it is fixed”. Comb filtering appears when direct sound combines with delayed, reflected or near-identical copies: some frequencies rise while others cancel. Moving by a few milliseconds may relocate the null without restoring the original sound.

A correlation meter compresses left-right similarity into one number: +1 means strongly in phase, 0 means no stable correlation and -1 means inverted. It is an average clue, not a verdict. Brief negative values may come from cymbals or wide reverb; sustained negativity on key vocals, bass or the motif deserves priority. Level and frequency balance also affect the reading, so identify what disappears by ear, inspect the value and then locate the problem by band or passage.

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"单声道兼容检查从左右声道求和与相关性观察开始，依次检查低频、人声、宽度和分轨残余，再按修复顺序处理，最后在手机、电视和耳机上验收。","alt_en":"Mono compatibility checks begin with left-right summing and correlation, then inspect low end, vocals, width and stem residue before ordered repair and phone, TV and headphone acceptance.","caption":"自绘示意图：先定位抵消来源，再按顺序修复；许可为 midicn · CC BY 4.0。","caption_en":"Original diagram: locate the cancellation source before repairing in order; licensed by midicn under CC BY 4.0.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

A mono sum removes side-channel information. In mid-side terms, M is approximately left plus right and S is approximately left minus right; S no longer enters a mono playback signal. A hook carried entirely by Side therefore disappears, while a kick concentrated in Mid usually survives. Do not erase all Side information just to turn the meter green. The goal is to preserve content while allowing width to degrade sensibly.

## Treat width and low end separately

Width can come from level-based panning, arrival-time differences and phase differences. The first two usually retain the main body in mono; the third cancels most readily. Generated material often spreads pads, cymbals and reverb across the full section, creating breadth without guaranteeing that every frequency folds safely. Build left-right position with panning and arrangement first, then add modest phase width to nonessential layers. Do not max out a widener and attempt emergency mono repair later.

Low frequencies have long wavelengths, so a channel difference of only a few milliseconds can create strong comb filtering. Test kick, bass, low pads and low-frequency returns separately. Keeping content below roughly 120 Hz centred is a useful starting point, but choose the crossover from the material rather than treating it as a fixed formula. Disable stereo enhancement and low-frequency reverb returns before comparing mono. If the part still thins, inspect import offsets, polarity and the source itself. Do not force bass notes of different pitches onto the kick’s transient merely to align them.

## Vocals and AI stem residue

The lead vocal must work in Mid before harmonies and doubles receive width. Even a small delay between vocal layers can create hollow vowels, nasal colour or unstable consonants in mono; sibilance, breaths and word endings expose it quickly. Solo the left and right doubles, then fold them together. If one side is clearly more stable, lower the other, shorten its delay or collapse the pair to centred mono. Harmonies may retain some width, but they must not obscure the lead lyric. See [doubling and harmony](../vocal-doubling-and-harmony/).

AI stems add another risk: they are often estimated from a finished mix rather than taken from original recordings. Vocal tails may remain in “other”, cymbals may leak into the pad and bass harmonics may move elsewhere. Tracks can also carry different delays and reverb residue. Compare the stem sum with the original candidate, identify missing content and offsets, then distinguish phase failure from separation artefacts. Polarity cannot repair pumping, watery texture or leakage. When an essential part is distorted, re-separate, request another export or regenerate; use the [stem acceptance sheet](../stem-acceptance-sheet/).

## Test the whole fold-down chain

Run the fold-down test in at least three places: at the stem sum, before mix-bus processing and on the final exported file. Retain a stereo reference with identical start and end points at each stage. Disable limiting and avoid confusing gain compensation with improvement; confirm that the Mono button has not simply raised the programme by six decibels. During quick toggles, judge low-end thinning, hollow vocals and a receding hook before reading correlation.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q e e q","bpm":108,"cycles":2,"label":"八拍折叠练习","label_en":"Fold-down practice anchor","hint":"用稳定节拍当锚点，在 DAW 中来回切换立体声和单声道；浏览器节奏不是相位样本。","hint_en":"Use the steady pulse as an anchor while toggling stereo and mono in the DAW; this browser rhythm is not a phase sample."}
```

Next listen to left and right separately to find elements that exist on one side only. When available, use mid-side monitoring to check whether Side carries indispensable information. Log each issue as “timecode + part + symptom”, for example “00:18 chorus pad thins; correlation remains negative”. Finally play the actual delivery file rather than trusting the session state. Use the comparison method in [blind listening tests](../blind-listening-tests/).

## Repair in order: save content before width

Use this order: back up and accept → bypass added width and space → confirm the common start → correct confirmed offsets by small amounts → test polarity → stabilise low end → protect vocal and motif → narrow or reduce decorative layers → redo balance and necessary dynamics → restore a little width and inspect mastering. Listen in stereo and mono after every step, and undo any change whose side effects outweigh its benefit.

Polarity tests belong to two near-identical copies of the same event and must be confirmed repeatedly in the full arrangement. Use timing moves first for proven import errors, starting with small adjustments; do not force different performances into alignment. Repair width by bypassing the widener, shortening Haas delays, reducing Side or centring an essential layer. Only after mono works should width return, little by little, until headphones feel spacious while the fold-down remains safe.

## Complete case: revising one generated song

The fictional project *Four A.M. on the Overpass* is a 108 BPM, 4/4 electronic pop song. The original candidate is `REF_mix.wav`; the working version separates the generated master into five groups: drums, bass, pad, vocal and other. Their sum does not equal the candidate, so the original is a structural and stylistic reference rather than a lossless reconstruction target. Problems cluster at 00:18 in the chorus and 01:06 in the bridge.

| Order | Finding | Action and result |
|---|---|---|
| 1 Acceptance | Five equal-length tracks; pad has 9 ms extra leading silence; intelligible vocal residue in “other” at 01:06 | Keep the common zero, correct the confirmed offset and log the residue separately rather than calling it phase |
| 2 Bypass effects | Chorus pad runs a full widener; upper chord tones vanish in mono | Bypass width and long reverb first; the pad body returns while stereo temporarily narrows |
| 3 Low end | Kick and bass sound hollow in mono; inverting bass gives a stable improvement | Flip bass polarity and make the low-frequency chain mono; stop moving notes of different pitches |
| 4 Vocal | Left-right doubles sound hollow when folded and word endings flutter | Keep the stronger side centred, lower the other by about 4 dB and shorten its delay; lead meaning returns |
| 5 Residue | Vocal residue in “other” creates false body in the bridge | Automate that track down locally; re-separate if still intelligible instead of hiding it with EQ |
| 6 Balance and acceptance | Phone vocal is masked and TV has excessive low end | Lower pad and low-frequency returns before restoring modest width; recheck the final WAV on all three devices |

After repair, the chorus no longer depends on Side, bass retains weight in mono and the lead vocal remains intelligible on phone and TV. Average chorus correlation moves from about -0.32 to about +0.28, but that number is not the pass criterion. The criterion is that motif, vocal and low end all survive folding. If a pad exists only in wide stereo, accept a narrower result or choose another generation.

## Failure case: chasing the meter into emptiness

Another producer sees negative correlation and flips polarity on drums, bass and vocal, then copies bass to both channels with a 12 ms delay to widen it. To turn the meter greener, the kick rises, the pad falls and bus limiting raises loudness. Headphones sound full and bright, yet mono almost loses the bass, the chorus turns metallic and bridge residue becomes more obvious.

The mistakes are treating an average reading as the cause, applying polarity repair to parts that are not copies of one event, and assigning low end and lead vocal to Side. Return to the untreated version, remove Haas widening, then test kick against bass and lead against double separately before addressing confirmed offsets. If limiting has damaged transients, export again from the pre-master. Mono repair is not about making every track green; it is about reducing unrecoverable cancellation.

## Phone, TV, headphone acceptance and exercise

Each device has a job. Headphones reveal stereo detail, centre stability and hollow fold-downs; a phone checks whether lead vocal, snare and hook survive without judging sub-bass; a TV at modest volume checks speech-like vocal clarity, midrange congestion and the real playback chain. Match listening level before comparing versions. Do not over-compensate for a phone’s missing low end by making the bass excessively loud. Record device, passage, symptom and decision, and follow [delivery QC](../delivery-qc/).

Choose 8–16 bars of authorised generated material and complete three passes. Pass one performs the fold-down test and lists cancellation points. Pass two repairs low end, vocal and width in order. Pass three runs loudness-matched randomised A/B checks on three devices. Save A0, B1 and B2 after each pass, then export equal-length stereo and mono WAV files, a timecoded issue list and a processing log. The catalogue tracks below are only starting material for controlled versions; they cannot replace testing real AI stems. Pass when another listener can identify vocal, rhythm and motif on a phone or in mono while the headphone version retains intentional width.
:::
