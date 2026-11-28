---
id: "loudness-targets-ai"
site: "ai"
cat: "D"
title: "响度目标"
title_en: "Loudness Targets"
summary: "先对齐响度再比较，平台标准与真峰值决定你能留多少动态"
summary_en: "Match levels before comparing, and let delivery targets and true peak decide how much dynamics you can keep."
level: "core"
tags: ["响度", "真峰值", "平台标准", "归一化"]
tags_en: ["loudness", "true peak", "platform targets", "normalization"]
alias: ["响度标准", "LUFS", "loudness targets"]
order: 4
links: ["[[glossary:lufs]]", "[[glossary:true-peak]]", "[[glossary:loudness-normalization]]"]
instances:
  - atepp-001283 | 肖邦《G 大调夜曲》Op.37 No.2 的完整演奏 MIDI，可标记句法、力度与段落响度观察点；不是母带音频
  - atepp-001284 | 同一作品的另一演奏版本，用来练习按相同起点与测量范围比较版本差异
  - groove-000000 | 138 BPM 放克鼓组，247 次发音与多档力度，适合观察节奏密度和瞬态对测量的影响
  - openscore-000270 | 马勒《我有一把烧红的刀》声乐钢琴 MIDI，可比较宣叙与激动段落的能量变化；不含演唱音色
sources:
  - https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/en
  - https://tech.ebu.ch/docs/r/r128.pdf
  - https://support.spotify.com/us/artists/article/loudness-normalization/
  - https://help.apple.com/itc/videoaudioassetguide/en.lproj/static.html
  - https://podcasters.apple.com/support/893-audio-requirements
updated: "2026-11-28"
---

::: zh
两个版本一前一后播放，响的那个总显得低频更足、人声更近、细节更多。这常常只是电平偏见。AI 成品若已压缩或限幅，后续再追“更响”，平台归一化后留下的只有压扁的动态。响度目标是让文件在指定用途、测量对象和版本下可复核。

## 一、先拿到规格，再碰母带

开工前向发行方、平台或客户索取书面交付规格。至少写清用途、声道布局、测量标准、综合响度目标与容差、真峰值上限、文件格式、采样率、位深，以及按单曲还是按专辑测量。若客户没有提供数值，就记录“待确认”，不要拿流媒体经验值代替合同。规格改变时另开版本，不覆盖旧文件。

| 官方资料与适用对象 | 公布的要求或建议 | 不能怎样外推 |
|---|---|---|
| EBU R128 播送节目 | 节目响度目标 −23 LUFS，容差 ±0.5 LU；真峰值不高于 −1 dBTP | 不是流媒体歌曲的通用目标，也不规定所有音乐的动态范围 |
| Spotify 正常播放与母带建议 | 正常播放按 −14 LUFS 调整；建议真峰值低于 −1 dBTP，母带响于该目标时低于 −2 dBTP | 是播放行为与优化建议，不是所有平台、所有设备的固定验收线 |
| Apple Podcasts 订阅音频 | 建议整体响度以 −16 dB LKFS 为中心，容差 ±1 dB；真实峰值不高于 −1 dBFS | 不能套到 Apple Music 立体声歌曲，也不能套到沉浸式音乐 |
| Apple 沉浸式音乐交付 | Atmos、5.1、7.1 的综合响度不超过 −18 LKFS，真峰值不超过 −1 dBTP | 这是指定交付族的上限，不是立体声发行母带的目标 |

以上数值于 2026-11-28 核对。播放归一化、交付上限和容差建议各有适用范围，不能互换。平台还会按专辑或单曲采用不同增益策略；Spotify 官方说明，网页播放器和部分第三方设备不归一化。交付前重查官方页面并保存核对日期。

## 二、把四个读数各自归位

LUFS 是响度单位；综合响度通常标作 LUFS-I 或 LKFS，描述整段节目经计权与门限处理后的结果。ITU-R [BS.1770-5](https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/en) 规定节目响度和真峰值的测量算法，本身不替每个平台决定发行目标。EBU R128 在该测量框架上提出播送要求。

| 指标 | 回答的问题 | 使用边界 |
|---|---|---|
| 综合响度 I | 整首或整段节目平均有多响 | 从头到尾测实际导出文件；静音、门限和测量范围都会影响结果 |
| 短时响度 S | 3 秒窗口内有多响 | 观察副歌、桥段和爆发；不能替代整曲 I |
| 瞬时响度 M | 400 ms 窗口内有多响 | 定位字头、击打和局部变化；单点高不等于 I 高 |
| 响度范围 LRA | 节目内部响度分布有多宽 | 是统计描述，不是“越大越好”或独立验收线 |
| 真峰值 dBTP | 重建波形可能达到的最高峰值 | 与采样峰值不同；用于编码与后续处理余量，不描述平均响度 |

综合响度相同，节目听感仍可完全不同：一首歌副歌只比主歌高一点，另一首则有明显收放。短时与综合读数要一起看，LRA 只作辅助。低 LRA 可能来自创作本身，也可能来自过度压缩；不能仅凭一个数值判断音乐“有动态”。

```image
{"src":"assets/images/evaluation-rubric-heatmap.svg","alt":"响度目标验收热图把综合响度、短时响度、真峰值、响度范围和书面交付规格分别检查，任何硬性上限未通过都不能用其他项目抵消。","alt_en":"A loudness-target acceptance heatmap checks integrated, short-term and true-peak readings, loudness range and the written delivery specification separately; a failed hard ceiling cannot be offset elsewhere.","caption":"自绘示意图：先确认测量对象，再对照目标、容差与真峰值上限，数值不是通用排名。","caption_en":"Original diagram: confirm what is being measured, then compare target, tolerance and true-peak ceiling; the readings are not a universal ranking.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 三、测量对象决定数字含义

先给被测文件建立身份：AI 原始成品、分离分轨、预母带、正式母带，还是带旁白的完整节目，不能混用。对分轨分别测 LUFS 不能说明合奏响度；对母带测 I 也不能证明人声清楚。测量正式交付文件时，重置电表，包含完整前奏、尾音和约定的静音，不要在选中段落上测完却标为整曲。

比较两版时统一测量仪、算法、声道处理、起止范围和版本标签。记录原值后，用纯增益把试听副本对齐到共同 I，误差不超过 0.1 dB。若增益使真峰值超限，就降低共同试听目标，不分别加不同限幅。对齐后按盲听或随机顺序比较低频、字头、层次和失真。

## 四、AI 素材先做接受检查

AI 音频常见的起点问题不是“不够响”，而是已经过处理。检查是否有内部限幅、削波、响度归一化、采样率转换、直流偏移和截断尾音；导出服务若会改变音频，要记录其版本和设置。先保留原始候选，所有修复在副本中进行。已经削波的波形不能靠再归一化恢复，继续压缩只会放大损伤。

分轨还要确认共同零点、长度、格式与串音。不要逐轨拉到 0 dB，也不要为追求各轨 LUFS 相等而破坏平衡。先修结构、编辑和平衡，再做动态处理。详见[混 AI 分轨](../mixing-ai-stems/)、[增益结构](../gain-staging-ai/)与[参考响度对齐](../reference-loudness/)。

## 五、动态范围先由段落决定

动态不是某个压缩比，而是主歌、预副歌、副歌、桥段之间的能量关系，也是字与字、击打与击打之间的起伏。先用自动化和片段增益建立句法，再处理少数确实失控的瞬态。若原素材已经压平，压缩器不能把消失的呼吸和冲击重新变活；有时应重生成、重混或接受该版本不适合当前用途。

判断处理是否值得，要比较对齐后的版本：鼓边是否变软，人声辅字是否连在一起，副歌是否只是更吵而不是更有层次。真峰值余量不足时，先检查异常击打、低频堆积和母线过载，不要立刻把整首推入重限幅。动态取舍的完整方法见[动态范围取舍](../dynamic-range-decisions/)。

## 六、母带只完成最后一段路

打印无削波、无母线限幅的预母带并归档。根据当前规格设置增益和真峰值控制，先达到可接受的整体关系，再决定是否需要限幅。若插件提供 4 倍过采样，可用于减少真峰值检测与限制的遗漏，但仍须在最终导出文件上复测；过采样不是自动合格的保证。

不能把限幅器增益衰减当作质量指标。持续大幅衰减可能意味着推子、编配或动态处理需要返回混音。响度达标也不代表人声靠前、低频清楚或空间自然。自动母带服务只承担其实际执行的链条，结构意图、呼吸与版本规格由制作人确认，见[母带处理](../mastering-ai-generated/)。

## 七、每个用途保留独立版本

流媒体单曲、专辑曲目、器乐版、播客、播送、影视 cue 和短剪版的规格与测量边界因用途而异。不要从已限幅的流媒体母带反推“更安全”的播送版；从预母带或分轨重做。专辑要保留有意的曲目间相对关系，并按接收方要求检查专辑与单曲模式。

命名包含项目、版本、用途、日期和规格版本，例如 `song_v03_streaming_20261128.wav`。每版记录源文件、处理链、目标与容差、峰值上限、实测 I、最大 dBTP、LRA、测量工具及版本。替换文件新建版本号，旧版只读，避免文件与 QC 表不符。

## 八、验收是一组硬门，不是一条 LUFS 线

| 验收门 | 通过证据 | 失败后的动作 |
|---|---|---|
| 规格完整 | 用途、对象、算法、目标、容差、峰值上限和格式均已确认 | 暂停母带，向接收方索取书面规格 |
| 文件身份 | 哈希、版本号、时长、声道和起止范围可追溯 | 重新导出并更新清单，不沿用旧报告 |
| 综合响度 | 完整文件实测值落在约定目标与容差内 | 调整增益后重测；必要时回混音，不盲目加限幅 |
| 真峰值 | 最终文件最大 dBTP 不超过约定上限 | 检查过采样限制、导出与编码；修源头峰值后重测 |
| 段落与可懂度 | 对齐盲听记录指出字头、副歌、桥段和尾音均成立 | 回到自动化、编辑或压缩，不只追数字 |
| 多版本一致 | 成品、器乐、分轨与说明的名称、同步和规格相符 | 重建交付包并逐项打开复核 |

QC 报告绑定实际交付文件，而不是 DAW 里的预览。除了无损母带，按接收方要求检查代表性有损编码是否出现削波、刺耳或明显动态变化；不要把转码试听文件当正式母带。最后在监听音箱、普通耳机和手机扬声器上复查，单声道检查另行记录。交付流程见[交付前检查](../delivery-qc/)。

## 九、练习：完成三版响度实验

选三首有权使用的真实作品或自己的三段完整导出，至少包含一个安静段落和一个能量高峰。为每首建立测量表：完整 I、峰值短时 S、LRA、最大采样峰值和最大 dBTP。先在不改音频的情况下，把三份试听副本的 I 对齐，再比较段落轮廓与瞬态；写下“更响”之外的具体差异。

然后只改变一个变量制作第二版：可以调整段落自动化、减少母线压缩，或更换真峰值限制方式。保留第一版与预母带，按同一规格导出并复测。第三版改用另一用途的书面规格，例如播送或播客，检查它为何不能由第一版简单增益得到。最后交付三份 QC 记录、处理链和文件哈希，说明每版保留或放弃了什么动态。

下面的浏览器合成短句只用于标记力度与段落关注点，不产生 LUFS 读数，也不是 AI 模型输出或母带前后对比。真正的响度实验必须使用你的实际音频文件。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5","G4","E4","C4","G3"],"label":"力度与段落关注点练习（非响度测量）","label_en":"Accent and section-focus exercise (not loudness measurement)","hint":"浏览器合成示意；请把弱拍与强拍作为观察标记，不能据此判断 LUFS 或限幅效果。","hint_en":"A browser-synthesized prompt for marking accents and sections; it cannot establish LUFS or limiter behaviour."}
```

## 十、回到可核验的资料

测量算法与交付要求分层核对：ITU-R BS.1770-5 负责测量，EBU R128 负责播送目标，Spotify 帮助页说明其播放与母带建议，Apple 的素材指南与播客规范分别约束不同交付族。正文没有把其中任何一个数字写成所有音乐的通用目标。引用时记录标准版本、页面标题和核对日；平台更新后重新验证，不沿用旧截图或二手汇总。
:::

::: en
Play two versions in sequence and the louder one seems to have fuller low end, a closer vocal and more detail. Often that is level bias, not improvement. An AI export may already be compressed, limited or normalised. If every later decision chases “louder”, platform normalisation can remove the extra level while leaving the flattened dynamics behind. A loudness target is not about pushing a number onto a line: it makes a file verifiable for a stated use, measurement object and version.

## 1. Get the specification before mastering

Request a written delivery specification from the distributor, platform or client. Record the use, channel layout, measurement standard, integrated target and tolerance, true-peak ceiling, file format, sample rate, bit depth, and whether the object is a track or an album. When the client supplies no number, record “pending confirmation” rather than substituting a streaming convention. Open a new version whenever the specification changes; never overwrite the old file.

| Official source and scope | Published requirement or guidance | Do not generalise it into |
|---|---|---|
| EBU R128 broadcast programmes | Programme target −23 LUFS with ±0.5 LU tolerance; maximum true peak −1 dBTP | A universal streaming-song target or a mandated dynamic range for every genre |
| Spotify normal playback and mastering guidance | Normal playback adjusts to −14 LUFS; true peak below −1 dBTP is advised, and below −2 dBTP when the master is louder than that target | A fixed acceptance ceiling for every platform, device or delivery |
| Apple Podcasts subscriber audio | Approximately −16 dB LKFS with ±1 dB tolerance is advised; true peak no higher than −1 dBFS | An Apple Music stereo-song rule or an immersive-music rule |
| Apple immersive music delivery | Atmos, 5.1 and 7.1 integrated loudness no higher than −18 LKFS, with true peak no higher than −1 dBTP | A stereo release-master target; these are maxima for specified delivery families |

These figures were checked on 2026-11-28. Their scopes differ: playback normalisation, delivery maxima and tolerance-based recommendations are not interchangeable. Album and track modes can also apply different gain strategies. Spotify additionally states that its web player and some third-party devices do not use loudness normalisation. Save the current official page and verification date before delivery instead of relying on a remembered number.

## 2. Give each reading its own job

LUFS is a loudness unit. Integrated loudness, commonly labelled LUFS-I or LKFS, describes the gated, weighted result across the programme. ITU-R [BS.1770-5](https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/en) specifies algorithms for programme loudness and true-peak measurement; it does not assign a release target for each platform. EBU R128 builds its broadcast requirements on that measurement framework.

| Reading | Question answered | Boundary |
|---|---|---|
| Integrated I | How loud is the programme as a whole? | Measure the actual export end to end; silence, gating and range change the result |
| Short-term S | How loud is the 3-second window? | Useful for choruses, bridges and bursts; not a substitute for whole-track I |
| Momentary M | How loud is the 400 ms window? | Locates attacks and local changes; a high point does not imply high I |
| Loudness range LRA | How widely is loudness distributed within the programme? | A statistic, not a “higher is better” score or standalone acceptance line |
| True peak dBTP | How high can the reconstructed waveform peak? | Different from sample peak; concerns encoding and processing headroom, not average loudness |

Two programmes with the same integrated value can feel completely different. One chorus may barely rise above its verse; another may open and close dramatically. Read short-term and integrated values together, using LRA as supporting evidence. Low LRA may be an artistic choice or the result of excessive compression; the number alone cannot establish musical dynamics.

```image
{"src":"assets/images/evaluation-rubric-heatmap.svg","alt":"响度目标验收热图把综合响度、短时响度、真峰值、响度范围和书面交付规格分别检查，任何硬性上限未通过都不能用其他项目抵消。","alt_en":"A loudness-target acceptance heatmap checks integrated, short-term and true-peak readings, loudness range and the written delivery specification separately; a failed hard ceiling cannot be offset elsewhere.","caption":"自绘示意图：先确认测量对象，再对照目标、容差与真峰值上限，数值不是通用排名。","caption_en":"Original diagram: confirm what is being measured, then compare target, tolerance and true-peak ceiling; the readings are not a universal ranking.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 3. The measurement object defines the number

Identify the file first: raw AI output, separated stems, pre-master, release master or a complete programme with voice-over. Their readings are not interchangeable. Measuring each stem separately does not describe the ensemble; measuring the master does not prove vocal clarity. For a formal delivery file, reset the meter and include the complete intro, tail and agreed silence. Never label a selected-passage measurement as whole-track integrated loudness.

For comparisons, use one meter, algorithm, channel treatment, range and version label. Record original values, then apply clean gain to listening copies to match integrated loudness within 0.1 dB. If that gain would breach the true-peak ceiling, lower the shared listening target instead of applying different limiters to each version. After matching, compare low end, attacks, section contrast and distortion in a blind or randomised order.

## 4. Accept AI material before adjusting it

The usual starting problem with AI audio is not insufficient loudness but processing that has already happened. Check for limiting, clipping, loudness normalisation, sample-rate conversion, DC offset and truncated tails. If an export service modifies audio, record its version and settings. Preserve the original candidate and repair only copies. Normalising an already clipped waveform cannot restore it; further compression only magnifies the damage.

For stems, also verify common time zero, length, format and bleed. Do not pull every stem to 0 dB or equalise their LUFS readings at the expense of balance. Repair structure, editing and balance before dynamics processing. See [mixing AI stems](../mixing-ai-stems/), [gain staging](../gain-staging-ai/) and [matching reference loudness](../reference-loudness/).

## 5. Let sections determine dynamic range

Dynamics are not one compression ratio. They include the energy relationship between verse, pre-chorus, chorus and bridge, as well as changes between words and hits. Establish phrasing with automation and clip gain first, then treat the few genuinely uncontrolled transients. If the source is already flat, compression cannot restore missing breath and impact. Regenerate, remix or accept that the version does not suit the use.

Judge whether processing earns its place by comparing level-matched versions. Have drum edges softened, consonants merged, or choruses become merely busier rather than more layered? When true-peak headroom is short, inspect exceptional hits, low-end accumulation and bus overload before driving the whole track into heavy limiting. The full decision framework is in [dynamic range decisions](../dynamic-range-decisions/).

## 6. Mastering is the final part of the path

Print and archive a pre-master without clipping or bus limiting. Set gain and true-peak control from the current specification, establish an acceptable overall relationship, then decide whether limiting is necessary. A four-times oversampled limiter mode can reduce missed peaks between samples, but compliance must still be verified on the final export. Oversampling is not an automatic pass.

Limiter gain reduction is not a quality score. Sustained heavy reduction can send the work back to faders, arrangement or earlier dynamics. Meeting loudness says nothing by itself about vocal position, low-end clarity or natural space. An automated mastering service performs only its actual chain; the producer remains responsible for structure, breath and version requirements. See [mastering generated material](../mastering-ai-generated/).

## 7. Keep a separate version for each use

Streaming singles, album tracks, instrumentals, no-vocal versions, podcasts, broadcasts, film cues and cutdowns may need different specifications and measurement boundaries. Do not derive a supposedly safer broadcast version backwards from a limited streaming master; work from the pre-master or suitable stems. Preserve intentional relationships across an album while checking both album and track modes as the recipient requires.

Names should include project, version, use, date and specification version, for example `song_v03_streaming_20261128.wav`. Record source file, processing chain, target I, tolerance, true-peak ceiling, measured I, maximum dBTP, LRA, meter and meter version. Replacement files receive new version numbers; earlier versions stay read-only so clients never receive an export that disagrees with its QC sheet.

## 8. Acceptance is a set of hard gates, not one LUFS line

| Gate | Passing evidence | Action after failure |
|---|---|---|
| Complete specification | Use, object, algorithm, target, tolerance, ceiling and format are confirmed | Pause mastering and request a written specification |
| File identity | Hash, version, duration, channels and measurement range are traceable | Re-export and update the manifest; never reuse an old report |
| Integrated loudness | Whole-file reading falls within the agreed target and tolerance | Adjust gain and remeasure; return to the mix when necessary rather than blindly adding limiting |
| True peak | Final maximum dBTP does not exceed the agreed ceiling | Inspect oversampled limiting, export and encoding; repair source peaks and retest |
| Sections and intelligibility | Level-matched review documents attacks, choruses, bridges and tails | Return to automation, editing or compression instead of chasing only the number |
| Version agreement | Master, instrumental, stems and notes agree on names, sync and specification | Rebuild the package and open every item for verification |

Bind the QC report to the delivered file, not a DAW preview. When required, inspect a representative lossy encode for clipping, harshness and obvious dynamic change; never deliver that audition encode as the master. Recheck on monitors, ordinary headphones and a phone speaker, recording mono compatibility separately. See [delivery QC](../delivery-qc/).

## 9. Exercise: run a three-version loudness experiment

Choose three real works you are authorised to use, or three complete exports of your own, each containing a quiet passage and an energy peak. Build a measurement table for each: integrated loudness, peak short-term loudness, LRA, maximum sample peak and maximum dBTP. First align listening copies by integrated loudness without changing the audio, then compare section contours and transients. Write specific differences beyond “louder”.

Create a second version by changing only one variable: section automation, bus compression or the true-peak limiting method. Keep version one and the pre-master, export to the same specification and remeasure. For version three, adopt another written use specification, such as broadcast or podcast, and explain why simple gain from version one is insufficient. Deliver three QC records, processing chains and file hashes, stating what dynamics each version preserved or surrendered.

The browser-synthesized phrase below is only a prompt for noticing accents and sections. It produces no LUFS reading and is neither AI model output nor a before-and-after mastering comparison. A real loudness experiment must use your actual audio files.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5","G4","E4","C4","G3"],"label":"力度与段落关注点练习（非响度测量）","label_en":"Accent and section-focus exercise (not loudness measurement)","hint":"浏览器合成示意；请把弱拍与强拍作为观察标记，不能据此判断 LUFS 或限幅效果。","hint_en":"A browser-synthesized prompt for marking accents and sections; it cannot establish LUFS or limiter behaviour."}
```

## 10. Return to verifiable sources

Keep measurement and delivery requirements separate. ITU-R BS.1770-5 defines measurement, EBU R128 defines broadcast targets, Spotify’s help page explains its playback and mastering guidance, and Apple’s asset guide and podcast specification govern different delivery families. None of their numbers is presented here as a universal goal for all music. Record standard version, page title and verification date when citing them; recheck platform changes rather than reusing an old screenshot or secondary summary.
:::
