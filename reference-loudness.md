---
id: "reference-loudness"
site: "ai"
cat: "D"
title: "参考响度对齐"
title_en: "Matching Reference Loudness"
summary: "先对齐参考响度再听音质，把音量偏见挡在判断之外"
summary_en: "Match reference loudness before judging sound, so volume bias stays out of the decision."
level: "core"
tags: ["参考曲", "响度", "电平匹配", "比较"]
tags_en: ["reference", "loudness", "level matching", "comparison"]
alias: ["响度对齐", "参考对齐", "reference loudness"]
order: 142
links: ["[[glossary:reference-track]]", "[[glossary:lufs]]", "[[glossary:loudness-normalization]]"]
instances: ["atepp-001114 | 现场钢琴录音的 MIDI 记录，适合练习固定乐句复听并观察演奏密度差异", "groove-000000 | 短节奏循环，适合练习统一起点、重复段落与节奏层级比较", "openscore-000270 | 声乐与钢琴歌曲素材，适合练习定位人声和伴奏的主次关系", "atepp-001283 | 抒情夜曲，适合练习在长乐句中保持相同比较窗口"]
sources:
  - https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/
  - https://tech.ebu.ch/publications/r128
updated: "2026-11-28"
---

::: zh
## 先把音量偏见排除

同一首歌，更响的版本常被说成低频更厚、人声更近、细节更多。这不是错觉，而是响度偏置：听觉系统会把增加的响度借给音色、清晰度和空间感。AI 成品又往往已经压得很响，若直接与商业参考交替播放，你很可能不是在做混音判断，而是在给母带响度投票。

响度对齐要解决的只有一件事：**让比较不再由音量决定**。它不证明哪一版音质更好，也不把参考曲变成正确答案。对齐之后仍能稳定听出的差异，才值得回到编曲、平衡、音色或动态上去找原因。完整方法论见[参考曲匹配](../reference-matching/)，交付目标另见[响度目标](../loudness-targets-ai/)。

```image
{"src":"assets/images/evaluation-rubric-heatmap.svg","alt":"一张四维评估热图，列有可用性、可改性、一致性和权利；在参考响度对齐中，它只提示先记录测量与试听条件，再分项评价。","alt_en":"A four-dimension heatmap lists usability, editability, consistency and rights; in reference-loudness matching it prompts you to record measurement and listening conditions before judging each dimension.","caption":"复用四维评估热图作记录框：先写清响度与增益，再分项评价；图中分数不是响度测量，也不是音质排名。","caption_en":"Reused four-dimension heatmap as a record frame: log loudness and gain before separate judgements; its scores are neither loudness measurements nor sound-quality rankings.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 测量方法：先确认测的是同一段

使用支持 BS.1770 的响度表，读取**整合响度 LUFS-I**。它不是峰值表，也不是简单 RMS：测量包含频率加权、声道合并和门限处理。整曲对整曲，片段对片段；不能拿参考的整曲数值去对齐只有二十秒的副歌。开始前重置电表，让文件从真正开头完整播放到结尾，记录曲名、版本、时长、电表及标准版本。

比较时先建立整曲基线，再截取相同时间范围和相同长度的片段循环试听。若重点在副歌，可同时记录三秒短时响度，用它解释“这一段为什么更满”，但不要用短时值冒充整曲整合值。相同数值还要相同测量口径：不同电表、不同版本或不同截取范围出现 0.1—0.2 dB 差异并不奇怪。

## 纯增益：只移动整条电平

纯增益是对整段音频乘同一个系数，不改变段内动态、音色比例或瞬态相对关系。所需增益就是“目标响度减去实测响度”。参考测得 −9.0 LUFS-I，目标定为 −18.0，就衰减 9.0 dB；自己的版本测得 −15.5，就衰减 2.5 dB。一般争取落在目标 ±0.1 dB，至少使用同一电表复核一次。

纯增益也会让真峰值同量移动。参考若为 −0.2 dBTP，减 9 dB 后约 −9.2 dBTP；自己版本若为 −1.0 dBTP，减 2.5 dB 后约 −3.5 dBTP。这个过程没有限幅，也没有压缩。若方向相反、需要提升安静版本，先算增益后的真峰值；不能只看响度表就推子。

## 限幅副本：比较条件已经改变

需要提升的版本若会越过约定真峰值上限，例如 −1 dBTP，就不能把它当纯增益结果继续比较。限幅会改变鼓字头、爆发段和整体动态，此时听见的差异可能来自限制器，而不是混音。首选办法是降低共同目标，让两个版本都只需衰减，再提高监听音量；这样仍保留纯增益比较。

若工作流必须放大，就另存带限幅器的试听副本，所有候选使用同一台限幅器、相同过采样、相同阈值与上限，记录增益减少量和实际输出响度。限幅后重新测量，必要时迭代，不能假设“加 4 dB 就是 +4 LUFS”。纯增益副本与限幅副本分开命名，原始文件永不覆盖。只要处理量或触发情况不同，结论就必须注明“已受非统一处理影响”，不能冒充公平 A/B。增益结构参见[AI 分轨的增益结构](../gain-staging-ai/)。

## 参考选择：近似的尺子才有用

不要因为一首歌“听起来专业”就拿它当唯一标准。先选用途、曲风、速度、编曲密度和乐器角色接近的成品；摇滚主唱、爵士三重奏和管弦乐没有同一套低频答案。较实用的组合是一首看节奏与字头，一首看音色与主次，一首看空间与动态，但每轮仍只比较一个维度。

商业母带还带着艺人的取舍：它可能为手机播放牺牲动态，也可能为黑胶另行处理。参考的整合响度不是你的交付指令，参考的响度差也不是必须复制的动态曲线。若两者编制相差太大，听到“参考更宽”可能只是声部更多。此时换参考，比继续 EQ 更诚实。

## 盲听：把答案先藏起来

对齐以后再做匿名。文件只称 A、B，由不参与制作的人随机顺序，映射表先收起；不要看文件名、模型名或“最终版”标签。比较同一位置，先完整听一遍，再复听十到二十秒。问题要提前写定：这次问“人声是否更刺耳”，还是“我更喜欢哪版”，两者不能混。允许“听不出”，疲劳或设备变化就停。

每次记录 A/B、顺序、时间点和一句具体理由。十轮里至少八轮稳定指向同一版，可以作为本轮偏好证据，但它不是统计显著结论；多人独立判断比一个人反复十次更有说服力。揭晓后仍保留原始记录。完整测试设计见[盲听测试](../blind-listening-tests/)。

## 完整 A/B 案例：对齐后仍有可修差异

**对象。** 用一首已获准用于试听的商业参考 R，和自制候选 M，均测完整三分钟文件。R 为 −9.0 LUFS-I、−0.2 dBTP；M 为 −15.5 LUFS-I、−1.0 dBTP。共同目标 −18.0 LUFS-I。R 的试听副本减 9.0 dB，M 减 2.5 dB；复测都是 −18.0，真峰值分别约 −9.2 与 −3.5 dBTP，无处理链触发。

**试听。** 截取 01:12—01:32 的同一副歌，关闭响度归一化等自动功能，固定耳机与音量。主持人将 M 映射为 A、R 映射为 B，十轮顺序随机。听者事先只回答“哪版人声在高潮处更刺耳”。结果 A 在十轮中被选八轮，理由均指向 01:18 的“啊”字；两轮选择“听不出”。

**行动。** 揭晓后确认 A 是 M。结论不是“M 音质更好”，而是“在等响度条件下，M 的高潮人声更易产生刺耳感”。回工程只把该句人声的 2—4 kHz 共振衰减 1.5 dB，保留前后版本，重新导出。新版本仍按原目标对齐，再换映射重测；若刺耳感消失而其他维度变差，就继续定位，不能扩大处理。整个过程记录的是可复测差异，不是作品排名。

## 失败案例：限幅和标签一起制造假赢家

另一位听者把 −22.0 LUFS-I、−4.0 dBTP 的自制版提升到 −18.0，真峰值会到 0.0。他为这一版加限幅，压到 −1 dBTP 后重新归一到 −18；参考只做衰减，文件名还保留“名曲参考”。盲听前先看到标签，十轮自然全选参考，于是得出“我的鼓没有冲击力”。

这个结论不成立。首先，标签已经泄漏答案；其次，自制版的鼓字头可能正被新加的限幅器削平；最后，商业参考的鼓组本来就来自另一套录制和编配。重做时把共同目标降到 −22.0，参考减 13.0 dB，自制版保持 0 dB，两边真峰值都有余量，再提高固定监听增益。重新匿名、随机、记录，才可能继续讨论节奏或音色。若坚持使用 −18 目标，就必须让双方经过同一限幅规则，并把处理影响写进结论。

## 版权边界：能听见不等于能拿来用

参考录音常用于私人学习，不代表可以上传云端模型、提取分轨、剪进公开视频或随工程分发。下载、复制、改编和发行可能要分别授权；平台订阅也不自动授予这些权利。先保存来源、许可文本、用途和核对日期，不清楚就暂停。曲目、作曲和具体录音的权利要分开看，公有领域作品仍可能有受保护的演奏录音。边界参见[AI 输出与版权](../copyright-of-ai-output/)与[授权 AI 输出](../licensing-ai-output/)。

本页曲库素材是符号演奏练习，不是商业录音母带，也不能验证限制器前后差异。许可信息由曲库按实际记录展示，不在这里替具体曲目作结论。把参考用于公开交付前，应改为自己已获授权的录音或原始分轨。

## 记录与练习：让下一次比较可复核

一条比较记录至少包含：文件版本与校验值、来源及用途依据、测量电表、整曲或片段范围、原始 LUFS-I 与 dBTP、目标、纯增益值、限幅参数及输出复测、A/B 映射、随机顺序、时间点、原话、决定和返工结果。失败记录同样保留，它说明比较为何无效。可并入[过程记录](../documentation-of-process/)。

练习时选两首自己的导出，保持同一段十五秒，按“整曲测量—计算增益—检查真峰值—另存副本—匿名随机—写理由”做两轮。第一轮故意保留 2 dB 响度差，观察偏好；第二轮对齐到 ±0.1 dB，再看理由是否改变。下面合成短句只用于练习定位乐句与切换副本，不是模型输出，也不是响度或母带处理对比。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5","B4","G4","E4","C4"],"label":"固定乐句的复听练习","label_en":"Fixed-phrase replay exercise","hint":"浏览器合成示意；只练习回到同一乐句，不是模型输出、响度测量或处理前后对比。","hint_en":"A browser-synthesized phrase for returning to the same passage; it is not model output, a loudness measurement or a before-and-after processing comparison."}
```
:::

::: en
## Remove the volume bias first

The louder version of the same song often seems fuller below, with a closer vocal and more detail. That is loudness bias, not a tonal discovery: the hearing system credits extra level to timbre, clarity and space. AI masters may already be loud, so alternating one directly with a commercial reference can turn a mix decision into a vote for mastering level.

Loudness matching serves one purpose: **make the comparison independent of volume**. It does not prove which version has better sound quality, and it does not make the reference a correct answer. Only a difference that survives matching deserves investigation in arrangement, balance, timbre or dynamics. See [matching a reference](../reference-matching/) for the broader method and [loudness targets](../loudness-targets-ai/) for delivery decisions.

```image
{"src":"assets/images/evaluation-rubric-heatmap.svg","alt":"一张四维评估热图，列有可用性、可改性、一致性和权利；在参考响度对齐中，它只提示先记录测量与试听条件，再分项评价。","alt_en":"A four-dimension heatmap lists usability, editability, consistency and rights; in reference-loudness matching it prompts you to record measurement and listening conditions before judging each dimension.","caption":"复用四维评估热图作记录框：先写清响度与增益，再分项评价；图中分数不是响度测量，也不是音质排名。","caption_en":"Reused four-dimension heatmap as a record frame: log loudness and gain before separate judgements; its scores are neither loudness measurements nor sound-quality rankings.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Measurement: establish the same scope

Use a BS.1770-compatible meter and read **integrated loudness, LUFS-I**. This is neither a peak reading nor simple RMS: the measurement includes frequency weighting, channel combination and gating. Match whole tracks with whole tracks and excerpts with excerpts. A full-track reference value cannot be used to align a twenty-second chorus. Reset the meter, play each file from its actual start to its end, and record title, version, duration, meter and standard revision.

Establish the full-track baseline first, then cut excerpts with identical start points and lengths for looping. Short-term loudness over three seconds can help explain why a chorus feels fuller, but it is not a substitute for the integrated value. Equal numbers also need equal measurement conditions. Different meters, revisions or excerpt boundaries can reasonably differ by 0.1—0.2 dB.

## Clean gain: move the whole signal

Clean gain multiplies the entire signal by one coefficient. It preserves internal dynamics, tonal proportions and relative transient shape. The required gain is target loudness minus measured loudness. A reference at −9.0 LUFS-I moved to −18.0 needs −9.0 dB; your version at −15.5 needs −2.5 dB. Aim for the target within ±0.1 dB and verify with the same meter at least once.

Clean gain moves true peak by the same amount. A reference at −0.2 dBTP becomes approximately −9.2 dBTP after −9 dB; your version at −1.0 becomes approximately −3.5 after −2.5 dB. Neither operation needs limiting or compression. If the direction is reversed and a quiet version needs a boost, calculate its resulting true peak before touching the fader.

## Limited copies: the comparison has changed

If the required boost would exceed the agreed true-peak ceiling, say −1 dBTP, the result is no longer a clean-gain comparison. Limiting can change drum attacks, climaxes and overall dynamics, so any audible difference may come from the limiter. Prefer a lower common target that lets both versions attenuate, then raise the monitoring level. This preserves the clean-gain experiment.

If amplification is unavoidable, save separate limited listening copies. Give every candidate the same limiter, oversampling, threshold and ceiling; record gain reduction and remeasure the actual output loudness. Iterate if necessary rather than assuming that adding 4 dB produces +4 LUFS. Keep clean-gain and limited copies distinctly named and never overwrite originals. If processing amounts or triggering differ, mark the result as affected by non-uniform processing rather than presenting it as a fair A/B. See [gain staging for AI stems](../gain-staging-ai/).

## Choose a useful reference

Do not adopt one track simply because it sounds professional. Start with finished music close in purpose, genre, tempo, arrangement density and instrument roles. A rock lead vocal, jazz trio and orchestra do not share one low-end answer. A practical set uses one track for rhythm and attacks, one for timbre and hierarchy, and one for space and dynamics, while still judging only one dimension per pass.

A commercial master also carries artistic trade-offs. It may sacrifice dynamics for small speakers or receive a separate vinyl master. Its integrated loudness is not your delivery instruction, and its loudness range is not a curve you must copy. If the arrangements differ greatly, “the reference is wider” may only mean that it has more parts. Changing the reference is more honest than continuing to EQ.

## Listen blind

Anonymise after alignment. Call the files A and B, let someone outside the production randomise the order, and hide the mapping key. Do not expose filenames, model names or “final” labels. Compare the same passage: hear each version in full once, then replay ten to twenty seconds. Define the question in advance. “Which vocal is harsher?” and “Which do I prefer?” are different tests. Allow “cannot tell,” and stop for fatigue or a monitoring change.

Record A/B, order, timestamp and one specific reason for every trial. Eight consistent selections out of ten can support that session's preference, but it is not a claim of statistical significance. Independent judgements from several people are stronger than one person repeating ten listens. Keep the raw sheets after the reveal. The complete procedure is in [blind listening tests](../blind-listening-tests/).

## Worked A/B: a difference remains after matching

**Material.** Compare a commercially released reference R, authorised for this listening use, with your candidate M. Measure both complete three-minute files. R is −9.0 LUFS-I and −0.2 dBTP; M is −15.5 LUFS-I and −1.0 dBTP. The shared target is −18.0. Apply −9.0 dB to R's listening copy and −2.5 dB to M's. Both remeasure at −18.0, with true peaks near −9.2 and −3.5 dBTP respectively; no processor triggers.

**Listening.** Loop the identical chorus from 01:12 to 01:32, disable automatic normalisation, and keep headphones and monitoring level fixed. The facilitator maps M to A and R to B, then randomises ten orders. The only question is which vocal is harsher in the climax. A is selected eight times, always with a reason pointing to the “ah” at 01:18; two choices are “cannot tell.”

**Action.** Reveal that A is M. The conclusion is not “M has better sound quality,” but “under matched loudness, M's climax vocal is more likely to sound harsh.” Change only that phrase's 2—4 kHz resonance by −1.5 dB, retain the previous version and export again. Match the new export to the same target, change the mapping and retest. If harshness falls while another dimension worsens, keep investigating rather than broadening the processing. The record documents a repeatable difference, not an artwork ranking.

## Failure case: limiting and labels create a false winner

Another listener boosts a −22.0 LUFS-I, −4.0 dBTP candidate to −18.0, which would put its true peak at 0.0. They add a limiter to that version, reduce it to −1 dBTP and normalise the result back to −18. The reference is only attenuated, and its filename still says “famous reference.” After seeing the label, they choose it in all ten trials and conclude that their drums lack impact.

The conclusion is invalid. The label has already supplied the answer; the candidate's attacks may be flattened by the new limiter; and the commercial drums come from another recording and arrangement. Rebuild the test at −22.0: attenuate the reference by 13.0 dB, leave the candidate at 0 dB, and raise the fixed monitoring gain. Both versions then have true-peak margin. Anonymise, randomise and record again before discussing rhythm or timbre. If −18 remains mandatory, both versions must pass through the same limiting rule and the processing effect must appear in the conclusion.

## Copyright boundaries: audible does not mean usable

Private study with a reference recording does not automatically permit uploading it to a cloud model, extracting stems, cutting it into a public video or distributing it with a project. Downloading, copying, adaptation and release may require separate permission; a streaming subscription does not grant all of it. Save the source, licence text, intended use and verification date, and pause when uncertain. Composition, track and specific recording rights are distinct. A public-domain composition can still have a protected performance recording. See [copyright of AI output](../copyright-of-ai-output/) and [licensing AI output](../licensing-ai-output/).

The library material on this page is symbolic performance practice, not a commercial recording master, and it cannot verify limiter before-and-after differences. The library renders licence information from its records; this article does not make a licence claim for a specific track. For public delivery, switch to recordings or original stems you are authorised to use.

## Records and practice: make the next comparison reviewable

A comparison record needs file versions and checksums, source and use basis, meter, full-track or excerpt scope, original LUFS-I and dBTP, target, clean gain, limiter settings and output remeasurement, A/B mapping, randomised order, timestamps, verbatim reasons, decision and revision result. Keep failed tests too: they explain why a comparison was invalid. This can join the [process record](../documentation-of-process/).

For practice, choose two of your exports and hold a fifteen-second passage constant. Run two rounds of full-track measurement, gain calculation, true-peak check, separate copies, anonymity, randomisation and written reasons. In round one, deliberately retain a 2 dB loudness difference and observe the preference. In round two, match within ±0.1 dB and see whether the reasons change. The synthesized phrase below only practises returning to the same passage and switching copies; it is neither model output nor a loudness or mastering comparison.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5","B4","G4","E4","C4"],"label":"固定乐句的复听练习","label_en":"Fixed-phrase replay exercise","hint":"浏览器合成示意；只练习回到同一乐句，不是模型输出、响度测量或处理前后对比。","hint_en":"A browser-synthesized phrase for returning to the same passage; it is not model output, a loudness measurement or a before-and-after processing comparison."}
```
:::
