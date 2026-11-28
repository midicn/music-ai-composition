---
id: "stem-acceptance-sheet"
site: "ai"
cat: "H"
level: "core"
order: 204
tags: ["制作流程", "工作表"]
tags_en: ["production", "worksheet"]
alias: ["分轨验收表：先确认拿到的是什么", "Stem Acceptance Sheet"]
title: "分轨验收表：先确认拿到的是什么"
title_en: "Stem Acceptance Sheet"
summary: "核对分轨来源、共同起点、尾音、串音和可编辑范围，记录与原混音的差异。"
summary_en: "Check stem origin, alignment, tails, leakage and editability against a saved reference mix."
updated: "2026-11-28"
instances:
  - "groove-000006 | 用鼓组事件练习共同起点与逐拍对齐；MIDI 仅作节奏参照 | Drum events for common-start and beat-alignment practice; a rhythmic reference, not stem evidence"
  - "groove-000007 | 不同速度的鼓组用于比较拍点间隔，不能据此推断音频尾音 | A different-tempo drum part for comparing beat spacing, not for judging audio tails"
  - "mutopia-000622 | 声乐与钢琴声部可说明分组内容；符号谱例不证明分离质量 | Voice and piano parts illustrate grouped content; notation does not prove separation quality"
sources: ["https://docs.acestudio.ai/project/file-management/export-files", "https://help.ableton.com/hc/en-us/articles/22998838817820-Committing-Audio-in-Live"]
---

::: zh
分轨验收不是确认“每个文件能出声”，而是证明交付包能支持约定用途。先冻结参考混音、应收清单、技术规格和可编辑范围，再逐项检查。所有修复都在副本上进行，原文件、参考和记录保持只读。通过、有条件通过或退回都要有证据，不能凭文件名和印象下结论。

## 一、先写清验收边界

原工程单轨、按乐器组汇总的导出、从成品混音分离的文件，是三种不同材料。分组导出通常保留组内平衡，却未必允许继续拆声部；分离结果是烘焙音频，不等于找回原始录音、音符或演奏链路。先问清生成方式、效果状态、母线处理、用途和允许修改的范围。公开器乐版不能留可辨人声，轻叠回原曲的修饰轨则可能接受少量残留；标准必须对应交付目的。

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"分轨验收从 Solo 与串音检查开始，确认源头可用后才进入增益、平衡、空间和母带；发现问题回到原始分轨，并复核合奏、单声道与文件交付。","alt_en":"Stem acceptance begins with solo and leakage checks before gain, balance, space and mastering; failed items return to the source stems for ensemble, mono and file rechecks.","caption":"自绘流程复用图：先验收再处理，图中步骤不承诺分轨相加能复原原混音。","caption_en":"Reused original process diagram: accept stems before processing; the sequence does not promise that a stem sum reconstructs the original mix.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 二、完整收件表：数量、格式、起点与哈希

导入前先对账，不从第一条轨道开始听。数量按约定分组统计，重复版本、隐藏文件和临时导出都要标出；格式、采样率、位深和声道逐轨核对。不要逐轨归一化，也不要把无伴奏、无人声或只有效果尾音的文件当成有声部。

| 检查项 | 记录内容 | 通过条件 |
|---|---|---|
| 文件数量 | 应收数、实收数、版本与重复项 | 每组数量一致，缺项有书面替代 |
| 格式与规格 | 容器、编码、采样率、位深、声道 | 全部符合约定；转换须留副本并记录 |
| 长度与范围 | 时长、采样数、起点、结束边界 | 同一渲染范围，无不明裁剪 |
| 共同起点 | 时间零点、小节或时间码 | 全部从同一点导入，无需人工追齐 |
| 尾音 | 衰减结束、混响与延迟尾 | 保留约定尾长，无截断或爆音 |
| 内容与缺失 | Solo 实听声部、空轨、漏音 | 关键声部齐全，空轨有说明 |
| 效果状态 | 干声、湿声、压缩、母带是否 baked | 与提供方说明一致 |
| 响度与峰值 | 整体和分段 LUFS、真峰值、削波 | 不削波、有余量；成品按书面目标 |
| 文件哈希 | 参考与每个源文件的 SHA-256 | 传输前后逐文件一致 |
| 依赖与可编辑性 | 工程、速度图、插件、采样、离线打印 | 接收环境可打开，限制已列明 |

哈希只证明字节是否相同，不证明声音好听、同步正确或授权清楚。参考、收到的文件、每次重导出和最终交付各存一份清单；浮点运算或重新封装可能改变哈希，不能把哈希变化直接当作听感差异。

## 三、Solo、合听、串音与相位

Solo 每次只查一两类问题：找爆音、抽吸、空洞、漏音和截断尾音；用短循环记录时间点，不因单独听着不漂亮就加处理。合听再判断音量、遮蔽、空间和段落层次，最终决定必须回到完整编曲。可交替“Solo 十秒定位—合听三十秒判断—再 Solo 验证”。

串音按用途和时间范围记录，例如“00:42–00:48 鼓轨人声可辨，器乐交付不通过”。残留是否阻断不能只看有无，还要看是否影响关键声部、是否在静音段暴露、修后是否产生新伪影。严重残留应重新分离或更换材料，不用混响和母带掩盖。

相位先排除起点偏移与导出延迟。底鼓和贝斯在单声道中检查是否发虚；只有翻极性或小幅移时带来跨段落稳定改善才保留，并复查立体声。不要强行对齐不同演奏，也不把相关系数单独当作验收结论；关键是关键元素有没有在单声道消失。

## 四、尾音、缺失、响度与参考差异

尾音要和前奏一起写进渲染范围。所有文件从同零点保留到约定结束，不能各自裁掉开头静音；若某轨更早衰减，也应保留相同尾部容器。听最后一遍衰减、循环接点和淡出，确认没有突然截断。

缺失分三种：整个文件没有、文件在但声部不在、只剩其他轨的泄漏。前两种必须补件或重做；第三种要判断泄漏能否支持用途。响度按整曲和主歌、副歌分别测，分轨不需要被拉到同一个 LUFS；先保留相对电平和处理余量，再按接收方规格检查最终成品。

比较原混音时，先关闭新处理，用原始增益把分轨相加，并确认参考是预母带还是已母带成品。可复制参考、翻极性后与分轨总和做残差测试：它能帮助定位偏移、漏音或重复内容，但分离估计、非线性母线压缩、限幅和不同尾音都会留下残差。残差不为零不自动等于失败，却必须解释并写入限制；不能承诺无损重建。

## 五、可编辑性、权利与验收结论

可编辑性要写到具体对象：原工程能否改音符和自动化，分组轨能否拆组，分离轨能否换演唱或只做裁剪。交付工程时同时给速度图、采样路径、插件版本和离线备份；MIDI 能编辑音乐事件，却不能证明音频分离、串音或相位质量。接收方若打不开工程，就以通用音频和说明界定实际可改范围。

```rights-check
{"title":"分轨来源与交付权利核验","title_en":"Stem source and delivery rights check","description":"核对用途、地区、媒介、输入、声音、商用和披露；能播放或能下载不等于有权修改或转交。","description_en":"Check purpose, territory, media, inputs, voice, commercial use and disclosure; playback or download access does not itself grant editing or redistribution rights."}
```

| 结论 | 适用情况 | 交付动作 |
|---|---|---|
| 通过 | 硬项全过，已知非阻断缺陷已记录 | 交付文件、哈希、记录和限制 |
| 有条件通过 | 仅剩不影响约定用途的问题 | 写明条件、责任人和复核日期，未满足前不交付 |
| 退回 | 缺关键文件、打不开、严重偏移、截断或用途不容的残留 | 列出失败项与证据，要求重导出、重分离或换路线 |

权利检查只整理证据，不替代条款核验或法律意见。任何“否”“未知”或空白证据都不能被技术通过掩盖。

## 六、完整案例：六轨《夜班之后》

以下是虚拟教学案例，数值只演示记录方法，不是某工具实测。项目为 96 BPM、4/4、192 秒，约定 48 kHz/24-bit 立体声 WAV；应收鼓、贝斯、人声、和声、铺底、其他六轨，参考为 `REF_mix.wav`。48 kHz 下共同范围是 0–9,216,000 采样。

| 检查 | 发现 | 处理与结论 |
|---|---|---|
| 数量与规格 | 六轨齐全，规格一致 | 对账通过，记录版本与 SHA-256 |
| 共同起点 | 铺底晚 576 采样，即 12 ms | 对齐到共同零点；未裁前奏 |
| 尾音与缺失 | 人声尾音截断约 240 ms；关键声部无缺失 | 重新渲染完整尾音，截断项不通过 |
| 串音与 Solo | 00:42–00:48 鼓轨人声可辨 | 公开器乐版退回；轻叠用途另行评估 |
| 相位 | 底鼓与贝斯单声道发虚 | 贝斯翻极性后跨段落稳定改善，复查立体声 |
| 响度与差异 | 分轨总和峰值 -3.2 dBFS；参考成品 -1.0 dBTP | 响度差不直接判错；按预母带重做残差并记录差异 |
| 可编辑性与结论 | 只有分离音频，没有原工程 | 只能承诺有限音频编辑；修尾音后完整混音可通过，器乐版仍待重分离 |

案例的关键是分开用途：同一包文件可以支持完整混音的有限修改，却不支持“无残留人声的公开器乐版”。返工后重新测响度、计算交付哈希，并保留旧版与变更记录。

## 七、失败样本：能播不等于通过

| 失败样本 | 表面现象 | 正确判定 |
|---|---|---|
| 应收六轨，实收五轨，缺失内容混进“其他” | 每个文件都能播放 | 内容缺失，退回并重做清单 |
| 三条 44.1 kHz、三条 48 kHz | DAW 自动播放成功 | 先统一规格或记录转换，不能默认无风险 |
| 每轨都从第一个声音开始 | 单独听很整齐 | 共同零点失败，合听必然错位 |
| MP3 分轨逐轨归一化到 0 dB | 每条听起来都很响 | 不符合无损编辑交付约定，且相对平衡已破坏 |
| 分轨相加与原混音不能完全抵消 | 怀疑工具坏了 | 先查参考版本、母带和偏移；解释残差，不承诺精确复原 |

失败记录要写文件、时间点、复现步骤、影响和证据位置。“鼓轨有点问题”无法返工，“`drums_v03.wav` 在 00:42–00:48 有可辨人声，器乐用途不通过”才可以。

## 八、练习：做一份可复核的验收包

选一段有权使用、确有分轨的素材，约定一种用途。先写应收清单和硬门槛，再导入、Solo、合听、查相位、测响度并计算哈希；最后填写权利检查，与参考比较并写结论。练习输出包括收件表、缺陷表、参考与分轨总和、残差说明、交付哈希和限制清单。

通过标准：文件数量和规格可核对，所有分轨从同零点开始，尾音完整，关键声部无缺失，串音和相位不影响用途，响度符合书面规格，权利证据齐全，另一位听者能按记录复现结论。不能复原原工程或精确相消时，明确写出不可编辑范围和已知差异。

最后用下面的浏览器合成八拍建立共同时间参照。它不是生成服务输出，也不能证明真实分轨的同步、串音或相位；这些仍必须用实际音频验收。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":96,"label":"共同起点与八拍练习","label_en":"Common-start and eight-beat exercise","hint":"浏览器合成八拍，只作时间参照，不证明真实分轨的同步或质量。","hint_en":"Eight browser-synthesized beats provide a timing reference only; they do not prove real-stem alignment or quality."}
```
:::

::: en
Stem acceptance is not proof that every file makes sound. It establishes whether the package supports the agreed use. Freeze the reference mix, expected file list, technical specification and editable scope before checking anything. Repair copies only; keep originals, references and records read-only. Every pass, conditional pass or rejection needs evidence rather than a filename or an impression.

## 1. Define the acceptance boundary

Original project tracks, grouped exports and files separated from a finished mix are different materials. A grouped export may preserve internal balance without permitting further subdivision. Separated output is rendered audio, not a recovered original recording, score or performance chain. Record how it was produced, which effects and bus processing remain, the intended use and permitted edits. A public instrumental cannot contain intelligible vocals, while a subtle layer returned quietly to the original mix may tolerate some residue. The threshold belongs to the delivery purpose.

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"分轨验收从 Solo 与串音检查开始，确认源头可用后才进入增益、平衡、空间和母带；发现问题回到原始分轨，并复核合奏、单声道与文件交付。","alt_en":"Stem acceptance begins with solo and leakage checks before gain, balance, space and mastering; failed items return to the source stems for ensemble, mono and file rechecks.","caption":"自绘流程复用图：先验收再处理，图中步骤不承诺分轨相加能复原原混音。","caption_en":"Reused original process diagram: accept stems before processing; the sequence does not promise that a stem sum reconstructs the original mix.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 2. Complete receipt table: count, format, origin and hashes

Reconcile the delivery before auditioning track one. Count each agreed group, identifying duplicate versions, hidden files and temporary exports. Check format, sample rate, bit depth and channels file by file. Do not normalize each stem, and do not mistake an empty file, an effects-only return or a file without its named part for usable content.

| Check | Record | Pass condition |
|---|---|---|
| File count | Expected, received, versions and duplicates | Each group reconciles; replacements are documented |
| Format and specification | Container, codec, sample rate, bit depth and channels | Meets the brief; conversions keep a copy and a log |
| Length and range | Duration, sample count, origin and end boundary | One render range with no unexplained trimming |
| Common origin | Time zero, bar or timecode | Every file imports at the same point without manual alignment |
| Tails | Decay, reverb and delay endings | Agreed tail retained with no truncation or clicks |
| Content and omissions | Audible part in solo, empty files and missing parts | Essential parts present; empty files explained |
| Effect status | Dry or wet audio and baked compression or mastering | Matches the supplier's description |
| Loudness and peaks | Whole-file and section LUFS, true peak and clipping | No clipping, headroom retained; master meets the written target |
| File hashes | SHA-256 for the reference and every source file | Exact match before and after transfer |
| Dependencies and editability | Session, tempo map, plug-ins, samples and offline print | Opens at the destination; limitations listed |

A hash proves byte identity, not sound quality, alignment or permission. Keep manifests for the reference, received files, each re-export and final delivery. Floating-point changes or rewrapping can alter a hash; that alone does not establish an audible difference.

## 3. Solo, full mix, leakage and phase

Use solo for one or two questions at a time: clicks, pumping, hollow sound, missing audio and truncated tails. Loop briefly and log timecodes; do not add processing merely because a part sounds unimpressive alone. Return to the full arrangement for level, masking, space and section hierarchy. A useful loop is “ten seconds solo to locate, thirty seconds in context to judge, then solo to verify”.

Log leakage by use and time range, such as “intelligible vocal in drums at 00:42–00:48; fails instrumental delivery”. Presence alone does not decide acceptance. Ask whether it affects an essential part, appears in gaps or creates new artefacts when repaired. Severe residue requires another separation or different material; reverb and mastering cannot conceal it honestly.

Rule out origin offsets and export latency before phase work. Check kick and bass in mono for hollow low end. Keep a polarity flip or small timing move only when it improves several passages consistently, then recheck stereo. Do not force unlike performances into alignment or treat a correlation number as the verdict. The decisive question is whether key elements disappear in mono.

## 4. Tails, omissions, loudness and reference differences

Put the ending in the render specification along with the pre-roll. Import every file from one zero and retain the agreed ending; never trim leading silence independently. When a part decays earlier, keep the same tail container. Listen through the final decay, loop join and fade for abrupt cuts.

An omission takes three forms: a missing file, a file without its named part, or only residue of that part elsewhere. The first two need replacement or rework; the third needs a use-specific decision. Measure loudness across the whole song and across verse and chorus. Stems do not need the same LUFS. Preserve relative levels and processing headroom, then assess the final master against the recipient's written specification.

For comparison, bypass new processing and sum stems at their original gains. Establish whether the reference is a pre-master or a mastered release. A residual test can duplicate the reference, invert its polarity and sum it against the stems to locate offsets, omissions or duplicate content. Separation estimates, nonlinear bus compression, limiting and different tails all leave residue. A non-zero residual is not automatically a failure, but it must be explained and delivered as a limitation. Never promise lossless reconstruction.

## 5. Editability, rights and the verdict

Define editability precisely: can the original session change notes and automation, can a grouped export be subdivided, or is a separated file limited to trimming? With a session, deliver the tempo map, sample locations, plug-in versions and an offline backup. MIDI permits event editing but proves nothing about audio separation, leakage or phase. If the recipient cannot open the session, the portable audio and notes define the real editing scope.

```rights-check
{"title":"分轨来源与交付权利核验","title_en":"Stem source and delivery rights check","description":"核对用途、地区、媒介、输入、声音、商用和披露；能播放或能下载不等于有权修改或转交。","description_en":"Check purpose, territory, media, inputs, voice, commercial use and disclosure; playback or download access does not itself grant editing or redistribution rights."}
```

| Verdict | When it applies | Delivery action |
|---|---|---|
| Pass | Every hard check passes; non-blocking defects are documented | Deliver files, hashes, records and limitations |
| Conditional pass | Only issues outside the agreed use remain | Name conditions, owner and review date; withhold delivery until met |
| Reject | Essential files missing, unreadable files, severe offsets, truncation or use-incompatible residue | Cite failed checks and evidence; request re-export, re-separation or another route |

The rights tool organises evidence; it is not legal advice or a substitute for checking terms. A no, unknown or blank evidence field cannot be hidden by a technical pass.

## 6. Complete case: six stems for After the Night Shift

This fictional teaching case demonstrates record-keeping, not measured tool performance. The project is 96 BPM, 4/4 and 192 seconds, specified as 48 kHz/24-bit stereo WAV. Six files are expected: drums, bass, vocal, harmony, pad and other. The reference is `REF_mix.wav`. At 48 kHz, the common range is samples 0–9,216,000.

| Check | Finding | Action and verdict |
|---|---|---|
| Count and specification | All six files present with matching specifications | Receipt passes; log versions and SHA-256 |
| Common origin | Pad begins 576 samples, or 12 ms, late | Align to common zero without trimming the pre-roll |
| Tail and omissions | Vocal tail is cut by about 240 ms; no essential part is missing | Re-render the full tail; truncation fails |
| Leakage and solo | Intelligible vocal in drums at 00:42–00:48 | Reject the public instrumental; assess subtle-layer use separately |
| Phase | Kick and bass sound hollow in mono | Bass polarity flip gives consistent improvement across passages; recheck stereo |
| Loudness and difference | Stem sum peaks at -3.2 dBFS; reference master at -1.0 dBTP | Level difference alone is not an error; compare with the pre-master and log residue |
| Editability and verdict | Separated audio only, with no original session | Promise limited audio editing only; full mix can pass after the tail repair, instrumental still needs re-separation |

The case separates uses. One package may support limited changes to the complete mix while failing an instrumental release that permits no intelligible voice. After rework, remeasure loudness, hash the delivery and retain both the old version and change log.

## 7. Failure samples: playable is not acceptable

| Failure sample | Surface result | Correct judgement |
|---|---|---|
| Six expected, five received, with missing content hidden in “other” | Every file plays | Missing content: reject and rebuild the manifest |
| Three files at 44.1 kHz and three at 48 kHz | The DAW plays everything | Standardise or log conversion; automatic playback proves nothing |
| Every stem begins at its first sound | Each solo feels tidy | Common origin fails; the combined arrangement will be misaligned |
| MP3 stems each normalised to 0 dB | Every stem sounds loud | Fails a lossless editing delivery and destroys relative balance |
| Stems do not null exactly against the reference | Suspected tool failure | Check reference version, mastering and offsets first; explain residue without promising exact recovery |

A useful failure record names the file, timecode, reproduction steps, impact and evidence location. “The drums have a problem” cannot drive rework. “`drums_v03.wav` contains intelligible vocals at 00:42–00:48 and fails instrumental use” can.

## 8. Exercise: build a reviewable acceptance package

Choose authorised material that genuinely contains stems and define one use. Write the expected list and hard thresholds, then import, solo, listen in context, check phase, measure loudness and hash files. Complete the rights check, compare with the reference and state a verdict. Submit the receipt table, defect log, reference and stem sum, residual note, delivery hashes and limitations.

Pass when counts and specifications reconcile, every stem shares one origin, tails are complete, essential parts are present, leakage and phase do not defeat the use, loudness meets the written specification, rights evidence is complete and another listener can reproduce the conclusion from the records. Where the original session or an exact null cannot be recovered, state the non-editable scope and known differences explicitly.

Finally, use the eight browser-synthesized beats below as a common timing reference. They are not generated-service output and cannot prove real-stem alignment, leakage or phase. Those require acceptance tests on the actual audio.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":96,"label":"共同起点与八拍练习","label_en":"Common-start and eight-beat exercise","hint":"浏览器合成八拍，只作时间参照，不证明真实分轨的同步或质量。","hint_en":"Eight browser-synthesized beats provide a timing reference only; they do not prove real-stem alignment or quality."}
```
:::
