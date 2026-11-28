---
id: "synthetic-vocals"
site: "ai"
cat: "E"
title: "合成人声"
title_en: "Synthetic Vocals"
summary: "从试唱到发行，选对人声路线，逐句控制音高、咬字、气息并核验权利。"
summary_en: "Choose a vocal route, shape pitch, diction and breath phrase by phrase, then verify rights before release."
level: "core"
tags: ["合成人声", "歌声合成", "声音克隆", "人声制作"]
tags_en: ["synthetic vocals", "singing synthesis", "voice cloning", "vocal production"]
alias: ["合成歌声", "AI 演唱", "文本转歌声", "整曲人声", "synthetic vocals"]
order: 1
links: ["[[glossary:timbre]]", "[[instrument:voice]]", "[[glossary:vibrato]]"]
instances: ["m21-000000 | 四声部圣咏可用于设计声部进入、长音收束与和声一致性的练习，但 MIDI 播放不是合成人声", "wikifonia-000212 | 民歌曲调适合练习宽音域、乐句起伏和换气安排，不证明任何模型的发音能力", "pdmx-000013 | 民歌旋律可作为音节、重音与音符对应的草稿，不替代实际歌词试唱"]
sources: ["https://sv1.docs.dreamtonics.com/en/synthv/advanced-usage/note-properties", "https://sv1.docs.dreamtonics.com/en/synthv/basic-usage/pianoroll"]
updated: "2026-11-28"
---

::: zh
## 先定交付，再选四条路线

“让 AI 唱一句”有四种任务。**文本合成**把文字变成语音，适合旁白或语音小样；能读歌词不代表能唱。**歌声合成**接收歌词、音符或 MIDI，按声库与参数演唱，适合逐句修改。**整曲人声**同时生成歌词、旋律、编曲和人声，适合快速听方向，但逐字控制和独立导出必须实测。**声音克隆**用获准的参考声音建立音色条件或专用模型；有的做转换，有的需要训练，并非所有模型都支持，也不等于能逐字控制唱法。

先用一句话写交付：给谁听、是否商用、要成品还是干声、能否改词改调、进哪个 DAW。Demo 可用整曲路线；要改一个字的时长，优先可编辑歌声合成；要保留语气而替换音色，再考虑克隆。先排除交付、控制、文件、权利、成本和隐私不合格的候选，不按“谁最像人”排名。

```image
{"src":"assets/images/lyric-writing-for-ai.svg","alt":"合成人声从歌词、旋律或声音输入出发，经过音高、咬字、气息与一致性检查，再进入授权核对和 DAW 交付。","alt_en":"Synthetic vocals move from lyric, melody or voice input through pitch, diction, breath and consistency checks, then rights review and DAW delivery.","caption":"自绘示意图：先确定输入与控制粒度，再判断声音是否成立；示意图不是模型界面或输出。","caption_en":"Original diagram: define input and control granularity before judging the voice; this is not a model interface or model output.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 输入决定你能改什么

| 路线 | 典型输入 | 能检查什么 | 常见交付边界 |
|---|---|---|---|
| 文本合成 | 文本、语言、语速、停顿标记 | 读音、断句、语气 | 语音文件；不默认有音高轨 |
| 歌声合成 | 歌词、MIDI 或音符、声库、表达参数 | 音素、音高、时值、气口 | 工程、音频；音素编辑按版本核对 |
| 整曲人声 | 歌词、风格描述、结构、可选参考条件 | 主副歌、咬字、整体表演 | 常为混音成品；分轨与编辑能力不能默认 |
| 声音克隆或转换 | 获准的参考录音、目标旋律或歌词 | 音色相似、发音、表演迁移 | 可能是音频或专用声音；训练和控制粒度各异 |

参考旋律、参考音色和参考歌曲不是同一件事：旋律约束走向，声音约束音色，完整歌曲还可能带入节奏、编曲和空间。先确认工具接受哪种条件、输入上限、上传用途和参考者同意，再选择哼唱、MIDI 或钢琴卷帘输入。三者都要实际试唱。歌词检查从[为 AI 写词](../lyric-writing-for-ai/)开始，参考输入边界见[参考音频条件](../reference-audio-conditioning/)。

## 音高与时值：先修骨架，再唱得像人

先导入或写出旋律，确认调性、音域、速度和共同起点。主歌留余地，副歌再打开；不要为“高亢”把整首推到声库极限。每个音节对应确定音符，长音检查起音、稳定段和收束，短音检查是否被前音吞掉。输出支持音高曲线或音符属性时，再处理滑音、弯音和细微变化；不支持就改 MIDI 或重生成。

音准不是全部。把每个强拍写出语义重音，听关键词是否落在拍点；句尾是否留够尾音；下一句是否提前抢入。先纠正错音和错字，再移动少数起唱时刻，最后加颤音或力度。全曲量化、每个音都拉直、每个长音都加同样颤音，会把表演变成读谱。速度变化时先检查音节数量是否改变，再决定拉伸还是重新合成。

## 咬字与气息：按完整乐句验收

咬字的单位是词，不是屏幕上的字。中文先查多音字、轻声和声调与旋律的冲突；英文先标主重音、弱读、连读和词尾辅音。元音决定长音能否稳住，辅音决定听众能否听出词边界。不要假设每个汉字天然占一拍，也不要假设模型会自动唱完句尾。按实际读音划分音节，再分配给音符；塞不下的长句先删字或改旋律。

气息必须写在乐句里。先按正常呼吸完整唱一遍，在语义允许的位置留气口，再合成主歌加副歌的短样本。气口前不要塞满密集辅音，气口后不要突然换了一个人。若只能调参数，就分别改变气口位置、音符时值和气息强度；若没有这些控制，就重写歌词或换路线。呼吸噪声不是万能胶，过量叠加只会暴露拼接。可用[换气与句读](../breath-and-phrasing/)和[咬字清晰度](../lyric-intelligibility/)逐句记录时间戳。

## 一致性：同一声音，也要同一场演出

一致性有三层。第一层是声音身份：主歌、副歌、和声是否还是同一个人。第二层是表演状态：音色明暗、气声比例、力度和音区是否随情绪合理变化。第三层是录音条件：噪声底、空间、响度和立体声位置是否像同一次演唱。随机生成四段再拼起来，常会得到四种口音、四个音区和四个房间。

先固定可接受的声音与工程，只改变一句做测试。派生语言版本或和声时，保留相同旋律起点、速度、调性和气口，再逐段检查。拼接处至少听前后两句，必要时保留交叉淡变，不要只修接缝零点一秒。和声不是复制主唱再移调；每声部都要有独立咬字、气口和动态，叠唱时检查是否遮住主唱。

## 用硬门筛候选，而不是凭试听印象排名

下面的候选和六门结果全是虚构教学设定，不代表真实产品。六门是交付、控制、文件、权利、成本、隐私；只有全 yes 才进入评分。候选 A 假定文档、授权、预算和测试都已完成；候选 B 的逐字控制未知；候选 C 虽能保留音色，却缺少可出示的声音同意，因此不能凭相似度通过。

```model-compare
{"title":"合成人声路线筛选（虚构）","title_en":"Vocal-route screening (fictional)","description":"仅演示六门筛选。至少一个候选六门全过，其余候选保留未知或失败；请用自己的项目证据替换。","description_en":"This demonstrates six-gate screening only. At least one candidate clears every gate while others remain unknown or fail; replace every result with your own project evidence.","candidates":[{"id":"editable-singing","name":"可编辑歌声（虚构）","name_en":"Editable singing (fictional)","description":"教学设定：歌词与音符可改，工程和音频可导出，声音许可、成本和隐私均已核验。","description_en":"Teaching assumption: editable lyrics and notes, project and audio export, with voice rights, cost and privacy verified.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"yes","cost":"yes","privacy":"yes"}},{"id":"whole-song","name":"整曲人声（虚构）","name_en":"Whole-song vocal (fictional)","description":"能快速给出成品，但是否逐字遵守歌词、能否导出人声仍未知。","description_en":"Fast finished song, but word fidelity and vocal export remain unverified.","gates":{"delivery":"yes","control":"unknown","files":"unknown","rights":"yes","cost":"yes","privacy":"yes"}},{"id":"voice-conversion","name":"声音转换（虚构）","name_en":"Voice conversion (fictional)","description":"声音结果相似，但本次没有取得参考声音的书面同意。","description_en":"Similar voice result, but written permission for the reference voice is missing.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"no","cost":"yes","privacy":"yes"}}],"criteria":[{"id":"phrase-fit","label":"乐句适配","label_en":"Phrase fit","weight":2},{"id":"edit-fit","label":"返修改能力","label_en":"Revision fit","weight":2},{"id":"delivery-fit","label":"交付适配","label_en":"Delivery fit","weight":1}]}
```

进入评分后，用同一段有权使用的歌词、同一旋律和相同预算生成三次。隐藏品牌、匹配响度，按音高、咬字、气息、一致性、可改性和导出六项记录证据；任一项失败都不能被平均分盖住。模型会升级，入口、账号档位和导出权限也会变，所以结论必须带核验日期。更完整的方法见[模型横向对照](../ai-model-matrix/)。

## 授权与隐私：能生成，不等于能发布

把权利拆成五份记录：词曲、参考录音、声音本人、模型或声库许可、发布平台。克隆或转换前取得书面同意，写清用途、地区、媒介、期限、是否商用、能否修改、署名披露和撤回方式。公开视频里的声音不因容易下载就可使用；付费订阅也不自动买断输出或允许再分发。整曲模型生成的声音可能不指向某个真实歌手，但歌词、参考素材和平台条款仍需分别核对。

上传前确认录音是否含他人声音、数据保留多久、是否用于训练、谁能访问、如何删除。敏感歌词、未发布小样和客户声音优先本地或私有处理，但“本地”不自动解决许可。发行或广告还要确认客户、发行方和投放地区的披露要求。生成结果可用不等于权利清楚，来源凭证也不等于所有权。按[声音克隆的同意](../voice-cloning-consent/)、[授权 AI 输出](../licensing-ai-output/)和[平台条款](../platform-terms/)留证；不确定时暂停并咨询专业人员。

## 导出与 DAW：把“听起来不错”变成可交付

生成完成后先冻结最佳候选，再导出。若支持，保留工程或音符数据、原始候选、最终音频和无效果参考；只拿到 WAV 时，不要把它描述成可逐字编辑的工程。整曲输出只有立体声，就先确认能否接受；需要替换主唱或改和声却没有分轨，应重新规划，而不是承诺后期能无损拆出。

导入 DAW 前写明采样率、位深、声道、起点和尾音，检查文件是否带混响、响度处理或剪辑余量。所有分轨放在共同起点，先对主唱与伴奏的第一个辅音，再对句尾和下一句进入点。增益先留足余量，不靠推子掩盖爆音；然后处理音高和时间编辑，再做人声效果。合成主唱通常从轻量高切、低切和动态控制开始，是否压缩必须听咬字是否后退，不要套固定频段或阈值。

和真人对唱时，先匹配音区、响度和空间，再决定谁在前。自动化让合成声部在副歌后退、在桥段进入；窄化或加宽都要做单声道检查。最后分别听独唱、伴奏合听、耳机、小音箱和单声道，核对词尾、气口、接缝、爆音与失真。混音问题回到[混 AI 分轨](../mixing-ai-stems/)，交付文件按[DAW 导入检查单](../daw-import-checklist/)验收。

## 失败案例：先定位，再返工

- **整曲漏字或改词**：缩短到主歌加副歌，删舞台说明，逐句对照字幕；仍不遵守就换可编辑歌词路线。逐字控制不是所有模型的保证。
- **音准对但像机器人**：检查颤音是否过规律、力度是否全平、气口是否只在小节线上。先恢复动态和句尾，再考虑加细微变化。
- **高音失真**：退回舒适音区或改调，检查是否超过声库范围；不要用 EQ 修结构性破音。
- **辅音连成一片**：减少每拍音节，把长音放在稳定元音，重新划词；不要只提高人声音量。
- **拼接后换了个人**：固定声音和录音条件，逐句重出接缝，匹配气声与空间；随机候选不能直接当连续演唱。
- **和声盖住主唱**：降低和声密度与音量，移开拥挤音区，保留各自气口；必要时删掉一层。
- **克隆声音被拒或误用**：立即停止发布，保存输入、同意和输出记录，补授权或移除该声音；不要只做后期规避。
- **文件打不开或错位**：核对导出规格、起点和尾音，重新导出通用格式；后缀正确不代表内容可交付。

## 练习：完成一条可回退的人声链

做一轮四阶段练习。第一，选八句原创歌词，分别写语音、歌声合成、整曲和获准声音转换的输入与交付，标注哪些控制未知。第二，用一条四至八小节旋律制作主歌加副歌，逐句标音节、重音、音高、时值和气口，保存改词、改调、改速度三个版本。第三，只改变一个变量，例如移动句尾辅音，比较前后完整乐句，并记录失败时间戳。

第四，导出工程、音频和无效果参考，导入 DAW 后对齐，完成增益、轻量处理、单声道与播放系统检查。最后做一次双人盲听，分别判断音高、咬字、气息、一致性和可改性，再核对五份权利记录。验收标准不是“够像真人”，而是问题可定位、修改可回退、文件可打开、授权可出示。下图的节奏练习只帮助安排 syllables 与重音网格，浏览器合成声不是歌声模型输出。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q e e q q e e q","bpm":90,"label":"歌词音节与重音网格练习","label_en":"Lyric syllable and stress grid","hint":"浏览器合成节奏，用于安排音节与重音；不是歌声、模型输出或处理前后对比。","hint_en":"A browser-synthesized rhythm for planning syllables and stresses; it is not singing, model output or a processing comparison."}
```

<div data-instances></div>
:::

::: en
## Define the deliverable before choosing one of four routes

“Make AI sing” covers four jobs. **Text synthesis** turns writing into speech for narration or spoken demos; reading lyrics does not imply singing. **Singing synthesis** accepts lyrics, notes or MIDI and performs them with a voice and parameters, making line-by-line revision practical. **Whole-song vocals** generate lyrics, melody, arrangement and voice together for quick direction-setting, but word control and separate export must be tested. **Voice cloning** uses an authorised reference voice as a timbre condition or to train a dedicated voice. Some entries convert timbre, others require training: not every model supports cloning, and similarity does not imply word-level control.

Write the deliverable first: audience, commercial status, master or dry vocal, word and key editing, and DAW destination. A demo may suit whole-song generation; retiming one syllable favours editable singing synthesis; replacing timbre while retaining delivery points to cloning. Eliminate candidates that fail delivery, control, files, rights, cost or privacy instead of ranking by “most human”.

```image
{"src":"assets/images/lyric-writing-for-ai.svg","alt":"合成人声从歌词、旋律或声音输入出发，经过音高、咬字、气息与一致性检查，再进入授权核对和 DAW 交付。","alt_en":"Synthetic vocals move from lyric, melody or voice input through pitch, diction, breath and consistency checks, then rights review and DAW delivery.","caption":"自绘示意图：先确定输入与控制粒度，再判断声音是否成立；示意图不是模型界面或输出。","caption_en":"Original diagram: define input and control granularity before judging the voice; this is not a model interface or model output.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Inputs determine what remains editable

| Route | Typical input | What to check | Delivery boundary |
|---|---|---|---|
| Text synthesis | Text, language, rate, pause markers | Pronunciation, phrasing, tone | Speech file; no pitch track by default |
| Singing synthesis | Lyrics, MIDI or notes, voice, expression parameters | Phonemes, pitch, duration, breaths | Project and audio; phoneme editing depends on version |
| Whole-song vocals | Lyrics, style, form, optional reference conditions | Sections, diction, overall performance | Often a finished mix; stems and editing are not guaranteed |
| Voice cloning or conversion | Authorised reference recording, target melody or lyrics | Similarity, pronunciation, performance transfer | Audio or a dedicated voice; training and control differ |

Reference melody, timbre and song are different conditions: melody constrains contour, voice constrains timbre, and a complete song may transfer rhythm, arrangement and space. Confirm accepted conditions, input limits, permitted upload use and speaker consent before choosing humming, MIDI or piano-roll input. All three still need a sung test. Begin with [Writing Lyrics for AI](../lyric-writing-for-ai/) and [Reference Audio Conditioning](../reference-audio-conditioning/).

## Pitch and duration: repair the skeleton before adding humanity

Import or write the melody, then confirm key, range, tempo and common origin. Leave room in the verse and open up in the chorus; do not push the song to the voice’s limit for intensity. Map every syllable to a definite note. Inspect attack, sustain and release on long notes and swallowed syllables on short ones. If pitch curves or note properties exist, refine slides, bends and small movements; otherwise edit MIDI or regenerate.

Accurate pitch is not a complete performance. Mark semantic stress on strong beats, hear whether keywords land there, allow full releases, and check that the next phrase does not enter early. Correct wrong notes and wrong words first, move a few entry points second, and add vibrato or dynamics last. Quantising everything, flattening every note and applying identical vibrato to every sustain turns singing into sight-reading. When tempo changes, first check whether syllable density changes; only then choose stretching or resynthesis.

## Diction and breath: accept complete phrases

The unit of diction is the word, not the character displayed on screen. In Mandarin, check polyphonic characters, neutral tone and conflicts between tone and melody. In English, mark primary stress, weak forms, liaison and final consonants. Vowels determine whether a sustain stays stable; consonants reveal word boundaries. Do not assume one character naturally occupies one beat or that a model will finish the final syllable. Divide the spoken lyric into syllables, assign them to notes, and delete words or rewrite melody when a line cannot fit.

Breath belongs inside the phrase. Sing the whole line with natural breathing, place a pause where meaning allows, then synthesise a short verse-and-chorus sample. Avoid dense consonants immediately before a breath and a sudden change of person immediately after it. Where parameters exist, change breath position, note duration and breath intensity separately. Where they do not, rewrite the lyric or change route. Added breath noise is not universal glue; too much exposes the edit. Record timestamps with [Breath and Phrasing](../breath-and-phrasing/) and [Lyric Intelligibility](../lyric-intelligibility/).

## Consistency: one voice must still give one performance

Consistency has three layers. Voice identity asks whether verse, chorus and harmony still sound like the same person. Performance state asks whether brightness, breathiness, dynamics and register change coherently with the song. Recording condition asks whether noise floor, space, loudness and stereo position suggest one session. Stitching four random generations often produces four accents, four registers and four rooms.

Fix one acceptable voice and project before changing a single line. When deriving language versions or harmonies, retain melody origin, tempo, key and breath plan, then inspect every section. At each splice, hear at least two surrounding phrases and keep a crossfade when useful. Harmony is not a transposed copy of the lead: each part needs independent diction, breath and dynamics, and stacked vocals must not obscure the lead.

## Screen with hard gates, not a listening leaderboard

Every candidate and gate result below is fictional teaching material, not a claim about a real product. The six gates are delivery, control, files, rights, cost and privacy; only six yes answers reach scoring. Candidate A assumes documentation, permission, budget and testing are complete. Candidate B has unknown word control and export. Candidate C produces a similar voice but lacks written permission for the reference speaker, so similarity cannot make it pass.

```model-compare
{"title":"合成人声路线筛选（虚构）","title_en":"Vocal-route screening (fictional)","description":"仅演示六门筛选。至少一个候选六门全过，其余候选保留未知或失败；请用自己的项目证据替换。","description_en":"This demonstrates six-gate screening only. At least one candidate clears every gate while others remain unknown or fail; replace every result with your own project evidence.","candidates":[{"id":"editable-singing","name":"可编辑歌声（虚构）","name_en":"Editable singing (fictional)","description":"教学设定：歌词与音符可改，工程和音频可导出，声音许可、成本和隐私均已核验。","description_en":"Teaching assumption: editable lyrics and notes, project and audio export, with voice rights, cost and privacy verified.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"yes","cost":"yes","privacy":"yes"}},{"id":"whole-song","name":"整曲人声（虚构）","name_en":"Whole-song vocal (fictional)","description":"能快速给出成品，但是否逐字遵守歌词、能否导出人声仍未知。","description_en":"Fast finished song, but word fidelity and vocal export remain unverified.","gates":{"delivery":"yes","control":"unknown","files":"unknown","rights":"yes","cost":"yes","privacy":"yes"}},{"id":"voice-conversion","name":"声音转换（虚构）","name_en":"Voice conversion (fictional)","description":"声音结果相似，但本次没有取得参考声音的书面同意。","description_en":"Similar voice result, but written permission for the reference voice is missing.","gates":{"delivery":"yes","control":"yes","files":"yes","rights":"no","cost":"yes","privacy":"yes"}}],"criteria":[{"id":"phrase-fit","label":"乐句适配","label_en":"Phrase fit","weight":2},{"id":"edit-fit","label":"返修改能力","label_en":"Revision fit","weight":2},{"id":"delivery-fit","label":"交付适配","label_en":"Delivery fit","weight":1}]}
```

After screening, generate three times from the same authorised lyric, melody and budget. Hide brands and match loudness. Record evidence for pitch, diction, breath, consistency, editability and export; an average must not conceal a failed dimension. Models, entry points, account tiers and export permissions change, so date every conclusion. See the [Model Comparison Matrix](../ai-model-matrix/) for the full method.

## Rights and privacy: generation is not permission to publish

Keep five separate records: composition and lyrics, reference recording, the person behind the voice, model or voicebank licence, and publishing platform. Before cloning or conversion, obtain written consent covering purpose, territory, media, term, commercial use, modification, credit and disclosure, and withdrawal. A voice in a public video is not free to download and reuse. A paid subscription does not automatically buy out output or permit redistribution. Even when a whole-song voice resembles no identifiable singer, lyrics, references and platform terms still need review.

Before upload, check other voices, retention, training use, access and deletion. Prefer local or private processing for sensitive lyrics, unreleased demos and client voices, while remembering that local inference does not settle licensing. Confirm disclosure with the client, distributor and target territory. Usable output does not mean clear rights, and provenance does not establish ownership. Retain evidence under [Voice Cloning Consent](../voice-cloning-consent/), [Licensing AI Output](../licensing-ai-output/) and [Platform Terms](../platform-terms/); pause uncertainty and consult a professional.

## Export and DAW: turn a good listen into a deliverable

Freeze the best candidate before exporting. Where supported, retain the project or note data, original candidates, final audio and an unaffected reference. If all you have is WAV, do not describe it as a word-editable project. When a whole-song export is stereo only, confirm that this is acceptable. If the lead or harmony must be replaced but no stems exist, replan rather than promising lossless separation later.

Before DAW import, record sample rate, bit depth, channels, origin and tail. Check for printed reverb, loudness processing or edit margin. Place all stems at a common origin, align the first lead consonant with accompaniment, then inspect releases and next entries. Leave headroom instead of hiding clipping with faders. Edit pitch and time before vocal effects. For a synthetic lead, start with restrained high- and low-pass filtering and dynamic control; decide on compression by listening for lost diction, not by applying fixed frequencies or thresholds.

Beside a real singer, match register, loudness and space before deciding who sits in front. Automate the synthetic part back in the chorus or into the bridge. Check narrowing and widening in mono. Finally audition solo, with accompaniment, on headphones, small speakers and mono, checking word endings, breaths, splices, clipping and distortion. Return mix faults to [Mixing AI Stems](../mixing-ai-stems/) and verify files with the [DAW Import Checklist](../daw-import-checklist/).

## Failure cases: locate the fault before reworking

- **Words omitted or rewritten**: reduce to verse plus chorus, remove stage directions and compare every line with captions. If fidelity still fails, switch to editable lyrics; word control is not universal.
- **In tune but robotic**: inspect regular vibrato, flat dynamics and breaths pinned to barlines. Restore movement and releases before adding subtle variation.
- **Distorted high notes**: return to a comfortable register or change key and check the voice’s range. EQ cannot repair structural break-up.
- **Consonants smeared together**: reduce syllables per beat, sustain stable vowels and redraw word boundaries. Raising vocal level is not a fix.
- **A different person after each splice**: fix voice and recording conditions, regenerate around the join, and match breathiness and space. Random takes are not a continuous performance.
- **Harmony masks the lead**: reduce density and level, leave the crowded register and preserve independent breaths; delete a layer if necessary.
- **A cloned voice is rejected or misused**: stop publication immediately, retain inputs, consent and outputs, then obtain permission or remove the voice. Post-processing alone is not a remedy.
- **Files fail to open or align**: verify export settings, origin and tails, then re-export a common format. A correct extension does not prove a deliverable.

## Exercise: build a reversible vocal chain

Run four stages. First, choose eight original lyric lines and write the input and deliverable for speech, singing synthesis, whole-song generation and authorised voice conversion, marking unknown controls. Second, use a four-to-eight-bar melody for verse plus chorus. Mark syllables, stress, pitch, duration and breath line by line, then save versions with changed words, key and tempo. Third, change one variable at a time—for example, move a final consonant—and compare complete phrases while logging failure timestamps.

Fourth, export project, audio and unaffected reference, align them in the DAW, then complete gain staging, light processing, mono and playback checks. Finish with two independent listeners judging pitch, diction, breath, consistency and editability before reviewing the five rights records. Acceptance is not “human enough”: faults must be locatable, revisions reversible, files openable and permissions producible. The rhythm exercise below plans syllable and stress placement only; its browser-synthesized sound is not singing or model output.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q e e q q e e q","bpm":90,"label":"歌词音节与重音网格练习","label_en":"Lyric syllable and stress grid","hint":"浏览器合成节奏，用于安排音节与重音；不是歌声、模型输出或处理前后对比。","hint_en":"A browser-synthesized rhythm for planning syllables and stresses; it is not singing, model output or a processing comparison."}
```

<div data-instances></div>
:::
