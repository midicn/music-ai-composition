---
id: "mixing-ai-stems"
site: "ai"
cat: "D"
title: "混 AI 分轨"
title_en: "Mixing AI Stems"
summary: "AI 分轨先验收来源、起点与串音，再走增益、平衡、动态、空间和母带。"
summary_en: "Accept AI stems by origin, alignment and bleed before gain, balance, dynamics, space and mastering."
level: "core"
tags: ["AI 分轨", "混音顺序", "串音", "相位"]
tags_en: ["AI stems", "mix order", "bleed", "phase"]
alias: ["混分轨", "分轨混音", "mixing AI stems"]
order: 1
links: ["[[glossary:stems]]", "[[glossary:phase-check]]", "[[glossary:gain-staging]]"]
instances: []
sources: ["https://github.com/facebookresearch/demucs", "https://www.ableton.com/en/manual/managing-files-and-sets/"]
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论算法分离声部的残余与后期混音，需要查看分离机制及真实分离文件和导出设置；普通MIDI不是分离轨，不能证明串音、相位或分离后混音质量。"
---

::: zh
AI 分轨最容易造成的误判，是把“能单独播放”当成“拿到了原始录音”。实际上，它可能是原工程单轨、按声部汇总的导出，也可能是从成品混音里估算出来的分离结果。三者的可改范围、残余串音和相位关系不同。混音第一步不是推子，而是确认材料身份、共同起点和用途；先修结构与电平，再处理音色，最后才做空间与母带。

## 一、先确认拿到的是什么

索取导出说明：文件怎样产生，是否含效果或母线处理，哪些声部被合并，能否重新导出。文件名写着“vocals.wav”不构成证据。原始成品、收到的分轨和工作工程分别存档，只编辑副本。验收沿用[分轨验收表](../stem-acceptance-sheet/)，导入见[DAW 导入检查单](../daw-import-checklist/)。

| 材料类型 | 可以怎样使用 | 不能默认什么 |
|---|---|---|
| 原工程单轨 | 在缺少原始房间和演奏链的情况下调整声部 | 完全无声染、无串音，能复原全部原始参数 |
| 分组导出 | 调整组内平衡、自动化与效果 | 每组只有一种乐器，组内还能继续拆分 |
| 混音分离 | 做有限编辑、制作伴奏或替代版本 | 等于原始干声，相加能精确恢复成品 |

分离模型会估算共享频谱：主唱尾音可能留在“其他”轨，镲片可能渗进人声，贝斯泛音可能被分走。录音串音常带同一房间的延迟与衰减；算法残余更像抽吸、水声或空洞，不能用同一种门限。关键声部缺失、严重失真或残留不满足用途时，应重新分离、导出或换路线，混音无法恢复不存在的信息。

## 二、十步流程：从验收到交付

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

### 1. 分轨验收：先记录，再处理

逐轨核对格式、采样率、位深、声道、文件名、时长、开头静音和尾音，记录内容与缺陷，并按用途定门槛：公开器乐版不能容忍可辨人声，轻叠回原曲的修饰轨可能可用。原成品设为只读参考，标出不能恢复的部分。

### 2. Solo 与合听：两种听法分工

Solo 用来找伪影、漏音、削波和尾音，每次只查一两类问题。合听判断音量、遮蔽、相位和空间，最终决定都回到完整编曲。可循环“Solo 十秒定位—合听三十秒判断—再 Solo 验证”，不要因某一轨 solo 不漂亮就连续加处理。

### 3. 串音：按段落处理，不先开大门

标出时间范围和影响，例如“00:42–00:48 鼓轨人声可辨，器乐交付不通过”。轻残留可降相关轨、局部自动化或动态衰减冲突频段；严重残留优先重新分离。门限只用于确有需要的间隙，检查是否吃掉鼓边、呼吸和尾音。修后同听原曲与器乐版，确认没有用新伪影换旧问题。

### 4. 起点与相位：对齐后再谈音色

所有分轨从同一时间零点导入，保留前奏和完整尾音，不逐轨裁静音。先关闭自动伸缩，确认真有速度或偏移问题再处理，用瞬态、拍点和参考混音共同判断。底鼓与贝斯在单声道里试听；只有稳定改善时才翻极性或小幅移时，并复查立体声。极性不是万能修复，不能强行对齐不同演奏。

### 5. 增益结构：先留余量，不逐轨归一

关掉处理，用固定增益避免导入削波和插件过载，保留相对电平。先用片段增益整理异常响的短语或音符，再动推子。逐轨“归一化到 0 dB”会破坏平衡，让总线更易过载。余量由素材和插件决定；预母带峰值较低不等于动态更好。详见[增益结构](../gain-staging-ai/)。

### 6. 平衡：先删层与自动化，再均衡

按段落列主次：主歌突出人声，副歌展开节奏组，桥段该收就收。重叠声部先降一条、缩短音长、移八度或删除，不要把所有轨推亮。冲突处再做窄幅衰减，先问“谁应该在这里”，再问“哪个频段太多”。详见[平衡与遮蔽](../balance-and-masking-ai/)。

### 7. 动态：先塑造段落，再控制瞬态

用自动化建立主歌、预副歌、副歌和桥段的层次，用片段增益整理字间、击打间的差异。压缩只收拢已有动态，不能把限平的素材变活。扩展器或门限只处理明确残留；压缩从小增益衰减开始，避免吃掉起音或释放抽吸。总线处理要旁通对照，详见[动态范围取舍](../dynamic-range-decisions/)。

### 8. 空间：先听素材已有多少

先判断每轨是否自带房间、长尾或不一致的立体声扩散。需要统一时，共用发送总线，以发送量、前延迟和均衡区分远近，不给每轨挂不同大厅。混响会掩盖串音和起音，放在平衡与动态之后。最后折叠单声道，检查人声、底鼓和主题是否变薄，见[空间与混响](../reverb-and-space-ai/)与[单声道兼容](../mono-check-ai/)。

### 9. 母带：只处理已经成立的混音

打印无总线限幅、无削波的预母带，保留处理前副本。响度、真峰值和格式按接收方书面规格执行，不把流媒体数值当通用标准。限幅只处理剩余峰值；若人声压扁、低频消失或段落变平，应回混音。自动母带不能判断结构意图，详见[母带处理](../mastering-ai-generated/)和[响度目标](../loudness-targets-ai/)。

### 10. 交付：把限制一起交出去

成品、器乐版、分轨、预母带、参考混音、工程和说明分别命名。分轨保持共同起点、相同规格与完整尾音，注明是否含效果。分离或非线性母线处理使相加不等于参考时，写清差异，不承诺无损重建。逐项打开文件，核对版本、规格、响度、同步与外部依赖，再按[交付前检查](../delivery-qc/)归档。

## 三、完整案例：把一首分离曲修成可交付版本

虚构项目《夜班之后》为 96 BPM、4/4 电子独立流行曲，约定 48 kHz/24-bit WAV。六条鼓、贝斯、和声、铺底、人声和其他文件分离自成品，是处理估计而非原始录音。参考为 `REF_mix.wav`，工作副本加 `_WORK`。

| 阶段 | 发现 | 动作与结果 |
|---|---|---|
| 验收 | 六轨同长，但铺底开头多 12 毫秒静音；00:42–00:48 鼓轨有人声残留 | 保留共同零点，只修确认偏移；记录人声残留，器乐版门槛设为不可辨 |
| 合听与串音 | Solo 时镲片亮得刺耳，合听却被人声掩住；鼓空隙的人声在器乐版突出 | 不单独压亮镲片；局部降低残留并做动态衰减，仍可闻的部分写入限制说明 |
| 起点与相位 | 底鼓与贝斯合听单声道时低频发虚 | 贝斯翻极性后稳定改善，保留该设置；再检查立体声与其他低频层，不继续随意移时 |
| 增益与平衡 | 主歌铺底过满，副歌缺少冲击 | 先统一静态增益留余量，再用自动化降主歌铺底、恢复副歌节奏组，窄切实际冲突频段 |
| 动态 | 主歌与副歌同样响，人声字间差异过大 | 先写段落曲线和字间片段增益；人声压缩从小衰减开始，鼓组保留瞬态，不做重总线压缩 |
| 空间 | 人声已有长尾，铺底左右扩散不一致 | 不再叠长大混响；共用短房间发送，少量前延迟并限制低频返回，副歌减少发送 |
| 母带与交付 | 预母带无削波，示例发行约定为 -16 LUFS、真峰值不高于 -1 dBTP | 只做必要限幅与增益，复测完整文件；交付成品、器乐、对齐分轨、预母带、工程与 QC 表 |

关键不是参数，而是顺序：先确认六条文件支持什么用途，再处理起点、串音和电平。若 00:42–00:48 的残留达不到验收线，就重做分离或放弃器乐版，不用更响的母带掩盖。

## 四、常见错误

- **把分离轨当原轨**：修房间和齿音，实际修的是算法残渣。
- **逐轨归一或裁头**：破坏相对平衡，造成偏移和空洞。
- **只听 Solo 做决定**：把合理掩住的声部推到前面，整曲越来越挤。
- **先压缩再自动化**：压缩器追着错误电平，弱段被抬、强段被压。
- **用混响盖串音**：字、起音和低频一起变糊。
- **把母带当修复**：限幅放大失真，最后仍要返工。
- **只交文件不交限制**：分组导出被误当可任意重混的原工程。

## 五、修改前后怎样检查

固定含主歌、副歌、桥段和串音点的片段。前后匹配响度、随机 A/B，避免把更响当更好；逐项旁通，不一次撤掉全部处理。

| 检查层 | 修改前记录 | 修改后必须确认 |
|---|---|---|
| 材料 | 来源、缺陷时间点、可编辑范围 | 没有新增伪影，用途门槛仍成立 |
| 时间 | 共同零点、前奏、尾音、关键瞬态 | 无漂移，器乐与成品段落一致 |
| 电平 | 峰值、相对平衡、主副歌差异 | 无削波，层次清楚且不过载 |
| 音色与动态 | 遮蔽、抽吸、平坦段、刺耳段 | 问题减少，鼓点和人声起音仍自然 |
| 空间 | 已有尾音、宽度、单声道表现 | 没有双空间，关键元素不在单声道消失 |
| 交付 | 规格、版本、文件清单、已知限制 | 实际文件全部打开，说明与文件一致 |

完整听一遍，再用普通耳机和手机复查；低频检查单声道与真峰值。每次只改一个变量，保留版本和回退点。

## 六、练习：完成一份可复核的混音包

选有权使用、含分轨或可分离的素材做三次迭代：第一轮只验收与对齐，记录缺陷；第二轮只做串音、增益和平衡；第三轮才加动态、空间与母带。每轮输出等长参考片段、处理记录和分轨相加结果，回答哪些问题来自素材、处理，哪些仍未解决。

交付成品、器乐版、共同起点分轨、预母带、工程、参考混音和说明。请另一位听者仅凭文件判断主副歌、人声可懂度和单声道关键元素，再核对说明中的限制。通过标准不是“专业”，而是决定可复现、文件可打开、已知缺陷未被藏起来。
:::

::: en
The easiest mistake with AI stems is to treat “plays on its own” as proof of an original recording. The file may be an original project track, a grouped export or an estimate separated from a finished mix. Those routes offer different editing scope, residual bleed and phase relationships. The first move is not a fader. Confirm identity, common start and intended use; repair structure and level before tone, then add space and master.

## 1. Identify what you received

Ask for an export description: which process produced the files, whether effects or bus processing are included, which parts were grouped and whether another export is possible. A filename such as `vocals.wav` is not evidence. Archive the original mix, received stems and working session separately, and edit only copies. Use the [stem acceptance sheet](../stem-acceptance-sheet/) and the [DAW import checklist](../daw-import-checklist/).

| Material | Suitable use | Never assume |
|---|---|---|
| Original project track | Adjust a part without the original room or performance chain | It is completely artefact-free or can restore every original setting |
| Grouped export | Change group balance, automation and effects | Each group contains one instrument or can be subdivided further |
| Mix separation | Limited editing, backing versions and adaptations | It is a dry original, or the stems sum exactly to the finished mix |

Separation models estimate components that share spectral content. A vocal tail may remain in “other”, cymbals may leak into the voice, and bass harmonics may be assigned elsewhere. Recorded bleed often carries one room’s delay and decay; algorithmic residue can sound pumping, watery or hollow, so the same gate is not suitable for both. If an essential part is missing, badly distorted or unusable for the brief, separate again, request another export or change route. Mixing cannot restore information that is absent.

## 2. Ten stages from acceptance to delivery

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

### 1. Accept the stems before processing

Make a manifest and check format, sample rate, bit depth, channels, filename, duration, leading silence and tails on every file. Record what is actually audible and which defects matter for the use. A public instrumental cannot contain intelligible vocals; a subtle layer quietly returned to the original mix may be acceptable. Keep the reference mix read-only and identify what cannot be recovered.

### 2. Divide solo and full-mix listening

Solo finds artefacts, leakage, clipping and truncated tails; check one or two issues at a time. The full mix decides level, masking, phase and space, so every final decision returns to the complete arrangement. Use a loop of “ten seconds solo to locate, thirty seconds in context to judge, solo again to verify”. Do not keep processing a part merely because it sounds unimpressive alone.

### 3. Treat bleed locally, not with a large gate first

Mark time and impact: “intelligible vocal residue in drums at 00:42–00:48; fails instrumental delivery”. Reduce the relevant track, automate locally or attenuate the conflicting band dynamically when residue is light. Re-separate when it is severe. Gate only confirmed gaps and listen for lost edge, breath and decay. Check both the original and instrumental afterwards so a new artefact has not replaced the old one.

### 4. Align starts before judging tone

Import every stem from the same time zero. Retain the agreed pre-roll and full tails; do not trim silence independently. Disable automatic warping first and change it only when a real tempo or offset problem is confirmed. Judge alignment with transients, beats and the reference together. Sum kick and bass in mono, then flip polarity or nudge timing only when the improvement is consistent. Recheck stereo afterwards. Polarity is not universal phase repair and cannot align different performances.

### 5. Set gain without normalizing each stem

Bypass processing and use fixed gain to prevent import clipping and processor overload while preserving relative stem levels. Clean exceptional phrases or notes with clip gain before moving faders. Normalizing every file to 0 dB destroys balance and pushes the bus towards overload. Headroom depends on the material and processors; lower pre-master peaks alone do not prove better dynamics. See [gain staging](../gain-staging-ai/).

### 6. Balance with arrangement and automation before EQ

List priorities by section: voice leads the verse, rhythm can open in the chorus, and the bridge may withdraw. When parts overlap, lower one, shorten it, move it an octave or delete it before brightening everything. Then make narrow cuts at real conflicts. Ask “who belongs here?” before “which frequency is excessive?” The full method is in [balance and masking](../balance-and-masking-ai/).

### 7. Shape dynamics before controlling transients

Write volume automation for verse, pre-chorus, chorus and bridge, then use clip gain for word-to-word and hit-to-hit differences. Compression gathers existing movement; it cannot revive material already flattened by limiting. Use expansion or gating only for identified residue, and start compression with small gain reduction so attacks survive and releases do not pump. Bypass bus processing during comparison. See [dynamic range decisions](../dynamic-range-decisions/).

### 8. Add space after the dry balance works

Identify existing rooms, long tails and inconsistent stereo spread before adding reverb. When a common space is needed, prefer shared sends, using send level, pre-delay and EQ to set depth rather than a different hall on every track. Reverb hides bleed and softens attacks, so it follows balance and dynamics. Fold to mono and check whether voice, kick and motif become thinner. See [space and reverb](../reverb-and-space-ai/) and [mono compatibility](../mono-check-ai/).

### 9. Master only an established mix

Print a pre-master without bus limiting or clipping and retain an unprocessed copy. Follow the recipient’s written loudness, true-peak and format requirements; one streaming value is not a standard for every project. Limit only remaining peaks. If the voice flattens, low end disappears or sections lose contrast, return to the mix. Automated mastering cannot judge structural intent. See [mastering generated material](../mastering-ai-generated/) and [loudness targets](../loudness-targets-ai/).

### 10. Deliver the limitations with the files

Name the master, instrumental, stems, pre-master, reference mix, session and notes separately. Stems share origin, format and complete tails, with effects status documented. When separation or nonlinear bus processing prevents an exact reconstruction, state the difference rather than promising a lossless sum. Open every actual export, verify version, format, loudness, sync and external dependencies, then archive using [delivery QC](../delivery-qc/).

## 3. Complete case: from separated mix to deliverable package

The fictional project *After the Night Shift* is a 96 BPM, 4/4 electronic indie-pop song delivered as 48 kHz/24-bit WAV. Six files were separated from the finished mix: drums, bass, harmony, pad, vocal and other. They are processing estimates, not original recordings. The reference is `REF_mix.wav`, and working copies carry `_WORK`.

| Stage | Finding | Action and result |
|---|---|---|
| Acceptance | All six files match in length, but the pad has 12 ms extra leading silence; drums contain vocal residue at 00:42–00:48 | Keep the common zero, correct only confirmed offsets and record the residue; the instrumental must contain no intelligible voice |
| Context and bleed | Solo cymbals sound harsh but are masked in the mix; vocal residue stands out in instrumental gaps | Do not compress the cymbals in isolation; reduce residue locally and dynamically attenuate it, documenting what remains |
| Start and phase | Kick and bass sound hollow when summed in mono | Flipping bass polarity gives a stable improvement; retain it, check stereo and other low layers, and stop arbitrary nudging |
| Gain and balance | The verse pad is full while the chorus lacks impact | Set static gain with headroom, automate the verse pad down, restore chorus rhythm and cut only confirmed conflicts |
| Dynamics | Verse and chorus are equally loud; vocal word levels vary excessively | Write section curves and word-level clip gain first; use light vocal compression, preserve drum attacks and avoid heavy bus compression |
| Space | The vocal has a long tail and the pad spreads inconsistently | Add no second long hall; share a short room send with modest pre-delay and filtered low-frequency return, reducing it in the chorus |
| Master and delivery | The pre-master does not clip; the fictional release specification is -16 LUFS and no higher than -1 dBTP | Apply only necessary gain and limiting, remeasure the complete export and deliver master, instrumental, aligned stems, pre-master, session and QC sheet |

The value lies in the order, not the settings. First establish what six separated files can support; then resolve the start, bleed and level questions that affect every later judgement. If residue at 00:42–00:48 cannot meet the instrumental threshold, repeat separation or abandon that version. A louder master will not hide the failure.

## 4. Common mistakes

- **Treating separation as original tracks**: repairing rooms and sibilance as though the residue were the original source.
- **Normalizing or trimming every stem independently**: destroying relative balance and creating offsets and hollow sums.
- **Deciding in solo**: pushing parts that were appropriately masked until the full arrangement becomes crowded.
- **Compressing before automation**: making the compressor chase wrong levels, lifting weak passages and pressing strong ones.
- **Hiding bleed with reverb**: trading an obvious residue for blurred words, attacks and low end.
- **Using mastering as repair**: letting limiting magnify existing distortion and forcing another mix revision.
- **Delivering files without limitations**: inviting the recipient to mistake grouped estimates for freely remixable originals.

## 5. Check before and after

Choose fixed reference passages containing a verse, chorus, bridge and one bleed problem. Level-match before-and-after playback, randomize the A/B order and bypass one stage at a time rather than removing everything.

| Layer | Record before | Confirm after |
|---|---|---|
| Material | Origin, defect timecodes and editable scope | No new artefacts; the use-specific threshold still passes |
| Time | Common zero, pre-roll, tails and key transients | No drift; instrumental and full-mix sections agree |
| Level | Peaks, relative balance and section contrast | No clipping; hierarchy is clear without overload |
| Tone and dynamics | Masking, pumping, flat passages and harshness | Problems reduce while drum and vocal attacks stay natural |
| Space | Existing tails, width and mono behaviour | No double space; key elements survive mono |
| Delivery | Specification, versions, manifest and known limits | Every actual file opens and the notes match it |

Listen once on the monitoring setup, then on ordinary headphones and a phone speaker. Check low end in mono and inspect true peaks. Change one variable at a time and retain versions and rollback points.

## 6. Exercise: build a reviewable mix package

Choose material you are authorised to use that genuinely contains stems or can be separated from a mix. Complete three passes. Pass one covers acceptance and alignment only, logging every defect. Pass two covers bleed, gain and balance. Pass three adds dynamics, space and mastering. Export equal-length reference passages, a processing log and the stem sum after each pass, then answer: which problems came from the material, which from processing and which remain?

Deliver a master, instrumental, common-start stems, pre-master, session, reference mix and notes. Ask another listener to judge section contrast, vocal intelligibility and key-element survival in mono using only the files, then check the documented limitations. Passing does not mean “sounds professional”. It means every decision is repeatable, every file opens and no known defect is hidden.
:::
