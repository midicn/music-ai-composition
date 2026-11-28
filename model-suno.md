---
id: "model-suno"
site: "ai"
cat: "I"
title: "Suno"
title_en: "Suno"
summary: "根据风格与歌词生成歌曲，Studio支持混音、分轨与部分MIDI导出"
summary_en: "Generate song candidates from style and lyrics; Studio supports mix, stem and supported MIDI exports."
level: "core"
tags: ["模型档案", "文本生成", "人声", "歌曲结构"]
tags_en: ["model profile", "text to music", "vocals", "song structure"]
alias: ["Suno", "文生歌曲", "text to song"]
order: 1
model_vendor: "Suno"
model_form: "网页服务"
model_form_en: "Web service"
model_input: ["文本", "歌词", "支持的音频素材"]
model_input_en: ["Text", "Lyrics", "Supported audio material"]
model_output: ["音频", "Studio 分轨", "分轨转 MIDI（按入口与额度）"]
model_output_en: ["Audio", "Studio stems", "Stem-to-MIDI subject to access and allowance"]
model_licence: "按所用档位、输出取得时间与当前条款核对商业使用和下载权限"
model_licence_en: "Check commercial use and permitted downloads against plan, output date and current terms"
model_verified: "2026-11-28"
links: ["[[glossary:timbre]]", "[[glossary:stems]]", "[[period:contemporary]]"]
instances: ["groove-000006", "groove-000007", "mutopia-000622", "abcmisc-001329"]
sources: ["https://help.suno.com/en/articles/13670529", "https://help.suno.com/en/articles/13925249", "https://help.suno.com/en/articles/13924801", "https://suno.com/release-notes", "https://suno.com/terms", "官方帮助、发布说明与条款于 2026-11-28 核对；操作练习为复现协议，编辑未执行账号内生成、下载或 MIDI 测试。"]
updated: "2026-11-28"
---

::: zh
## 摘要与核验边界

Suno 将歌曲生成、候选筛选和浏览器制作串成一条流程：用同一歌词比较旋律，再送入选中的候选到 Studio 做分轨、编辑或 MIDI，最后在 DAW 交付。生成成功、能够下载、允许商用、受到版权保护是四个不同问题。

**核验日：2026-11-28。**“官方声明”来自帮助中心、Release Notes 和当前 Terms；“编辑建议”为流程归纳。**编辑实测边界：**本次仅核对公开文档，未登录、生成、下载或测试分轨与 MIDI，不提供音质、准确率或额度实测结论。练习是复现协议，界面以账号显示为准；示意图不是官方界面。本文不构成法律意见。

```image
{"src":"assets/images/suno-workflow-boundary.svg","alt":"风格与歌词进入候选生成，经过试听评估后进入 Studio 分轨或 MIDI，再导入 DAW 交付；旁边列出版本、套餐、导出和条款核对项。","alt_en":"A workflow from style and lyrics to candidate generation, review, Studio stems or MIDI, DAW editing and delivery, with version, plan, export and terms checks.","caption":"自绘示意图：不是官方界面，也不构成当前功能清单。","caption_en":"Original diagram: not an official interface or a guaranteed current feature list.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 产品与模型版本

先区分三层：**Suno** 是平台，**v6 系列** 是模型，**Studio 2.0** 是制作环境。2026-09-09 的官方 v6 说明列出 v6（均衡）、v6-wild（实验）、v6-mini（轻量），单次生成上限均为 8 分钟；前两者面向 Pro、Premier，mini 面向所有套餐。资格不等于入口可见，仍需现场确认。

2026-08-13 的 Studio 2.0 介绍列有自动化、效果器、MIDI、合成器和自然语言编辑；帮助页注明面向 Premier。Release Notes 另记录 09-02 的聊天栏与 BPM 感知改进。复现时记录产品版本、模型变体、日期和套餐，不只写“最新版”。

## 输入与输出

输入包括风格描述、歌词，以及入口支持时的音频、声音或图像素材。描述具体有助于评估，但不保证逐项服从；不要提交未授权原曲、他人声音或客户机密。

输出首先是可播放歌曲。官方导出帮助列出 Full Song、Selected Time Range、Multitrack、单片段 WAV 下载和分轨转 MIDI。MIDI 记录音符等演奏信息，不含原人声、录音音色与完整混音，不能等同于可编辑工程。

## 歌曲生成操作

1. **写清任务。**规定用途、时长、曲风、情绪、配器、人声语言、结构和排除项，再单独准备歌词。
2. **锁定变量。**先验证风格与人声，再改结构或配器，避免一次改十项。
3. **选择并留证。**记录模型、可见参数和套餐，不假定历史页面永久保留。
4. **生成候选。**同一提示至少做两组，命名 A/B；保留失败结果。
5. **先听后读。**听开头、转段和结尾，再对照歌词检查错词、吞字、重音与重复。
6. **筛选而非迷信。**记录结构、旋律记忆点、人声自然度和可修改性，不以“好听”一项决定交付。

方向正确但局部有问题时，优先局部替换或进入 Studio，不反复重抽整首。修改前复制版本，写明“保留什么、只改什么”。

## Studio 分轨与 MIDI

**官方声明：**Studio 2.0 帮助的 Advanced Stem Separation 可拆出人声、鼓、贝斯、吉他、键盘、效果等对齐轨道。导出步骤为：Stems 面板提取 → 选择分轨 → Get MIDI → 导入 DAW。核验日帮助页标注消耗 10 credits，这是文档快照，不是长期价格承诺。

提取后静音原混音，逐轨 Solo 检查串音、残响和缺失，再与原曲合听。转 MIDI 优先选边界清楚的单音色分轨；密集和弦、滑音、噪声和混合效果会增加难度。转换后核对速度、调性、网格、时值和弯音，不能用“能打开”代替音乐验收。

文档有一处口径差异：Studio 2.0 介绍写 32-bit WAV 或 MP3，导出帮助写高质量 WAV。以下载菜单、文件属性和实际打开结果为准，记录采样率、位深与格式，不补写未公开规格。

## DAW 往返

往返顺序为：生成候选 → 选定版本 → Studio 分轨或导出 → DAW 导入 → 对齐修整 → 混音交付。项目文件夹须保留原混音、分轨、MIDI、歌词、提示和导出记录，不能只存 DAW 工程。

导入后先查首拍偏移与尾音、变速与 tempo map、分轨起点是否一致，再比较合成分轨与原混音。随后处理串音和相位，必要时用原混音垫底。编辑后的音频重新上传属于新的提交与生成链条，要重新记录来源和权利，不能假定权利自动“洗白”。

官方帮助称 Studio 可与现有 DAW 互补，但没有直接 DAW 同步或插件宿主集成。因此按文件交换设计，不依赖实时联动；其他工程格式须看实际菜单，不能当成默认能力。

## 收费与下载边界

**官方声明：**2026-09-03 生效的 Terms 将商业利用绑定到“通过批准渠道、按适用套餐下载额度取得输出”；未按批准渠道下载的输出不得商业利用。额度取决于套餐并可能更新，账号页面是核对入口。

本文不写死月费、积分价格或下载次数，因为它们因地区、促销和账期变化。生成 credits、MIDI 转换消耗和商用下载资格是不同计量。下载前估算最终版本数、是否重下格式、分轨是否另计。线上能播放不等于已有交付文件，更不等于适合商用。

## 许可、隐私与披露

Terms 区分免费或 Basic 与付费输出：前者限于合法的个人非商业用途，后者商业利用仍须满足条款及下载条件。不要假定升级会追溯所有旧输出；应在订阅有效期内完成最终生成与批准下载，并留存凭证。

**许可不等于版权保证。**平台许可不保证输出构成受保护作品、可登记版权或排他执行；结果还受司法辖区、人类贡献、输入素材和第三方权利影响。不要模仿可识别的在世艺术家，也不要把付费当成侵权审查通过。

Terms 纳入 Privacy Policy，并要求提交者拥有所需权利。上传歌词、声音、采样或客户音频前，确认授权、公开状态和训练条款；私密项目不等于私密处理，机密信息不应提交。交付时说明 AI 参与环节与人工修改，格式服从客户、发行方和平台规则，不把 AI 人声冒充真人录音。

## 限制与失败案例

- **歌词漂移：**副歌吞字。缩短句子、统一押韵断句，只替换问题段落。
- **结构失控：**结尾重复或桥段过长。在 brief 固定段落顺序和时长，标签不是保证。
- **分轨假干净：**Solo 像独立乐器，混合却串音。先单轨检查，再决定原混音垫底或重录。
- **MIDI 错位：**能导入但音符不对。核对速度、偏移和网格，不直接量化所有音符。
- **权利缺口：**含未授权采样或只在免费期生成。停止交付，用权利清楚的输入重做。

以上是教学故障案例，不是本次编辑实测。真实项目须记录时间、版本和文件，才能形成失败库。

## 替代方案

精确编曲用传统 DAW、合成器、采样库和真人演奏；可控旋律用本地 MIDI 生成与人工编排；短音效、器乐循环或不同授权路径可比较 Udio、ElevenLabs Music 的当前条款。干净人声、声音克隆或准确发音可考虑专业录音。选型看交付物、可编辑性、权利和成本，不比“谁更像人”。

## 完整操作练习

**任务：**为 30 秒城市骑行短片做 Demo：96 BPM、明亮合成器流行、英文女声、主歌—副歌—收尾，无鼓独奏，不模仿艺人。比较两版候选并完成一次 DAW 往返，不发布。

**歌词样例：**

```
[Verse]
Morning light across the avenue
Every road is opening anew
[Chorus]
We move fast, we feel alive
Turn the corner, come alive
[Outro]
Let the city fade behind
```

1. 建项目 `SUNO-EX-20261128`，记录套餐、下载额度、Terms 日期和模型入口。
2. 用同一歌词与风格说明生成 A/B 两组，不改其他变量；记录实际模型、参数和结果 ID。
3. 完整试听，给结构、歌词准确度、旋律、人声、可编辑性各打五分；相似性疑虑或明显错词优先标记。
4. 选一首进入 Studio 并存版本；提取分轨，至少检查人声、鼓、贝斯的 Solo 与混合。
5. 对边界最清楚的分轨尝试 Get MIDI，先确认页面 credits；导入 DAW 后修正速度、起点和错音。
6. 导出 Full Song 与 Multitrack，在 96 BPM 工程导入；留两小节预滚，裁 30 秒并淡出。
7. 归档原混音、分轨、MIDI、Demo、提示和记录。无权限或额度的步骤写“未执行”，不冒充实测。

## 验收清单与复现记录

- [ ] 已记录日期、套餐、模型变体、Studio 版本和条款版本。
- [ ] 同一 Brief 的两组候选可对应到原提示和歌词。
- [ ] 已听完全曲，并核对歌词、结构、开头与结尾。
- [ ] 分轨已分别 Solo 和混合试听，串音与尾音有处理说明。
- [ ] MIDI 已检查速度、网格、起点、音符与音高；未执行则写明原因。
- [ ] DAW 工程能重新打开，无缺失媒体，30 秒版本无爆音和意外截断。
- [ ] 下载渠道、格式、位深、采样率与额度变化有记录。
- [ ] 输入素材、AI 参与范围和人工修改已披露，权利疑问已升级给人或法务。
- [ ] 保留成功与失败记录，不把文档声明写成账号实测。

复现记录含项目 ID、Brief、歌词、模型与参数、套餐凭证、生成时间、候选编号、评分理由、Studio 操作、导出清单、DAW 版本与路径、修改人、权利检查人和未通过项。版本变化后才能判断差异来自提示、模型还是导出流程，不凭记忆归因。

## 官方来源

核验日均为 2026-11-28：[Studio 2.0 帮助](https://help.suno.com/en/articles/13670529)、[Exporting from Studio](https://help.suno.com/en/articles/13925249)、[What's new in v6](https://help.suno.com/en/articles/13924801)、[Release Notes](https://suno.com/release-notes)、[Terms of Service](https://suno.com/terms)。条款与帮助页面会更新，项目交付前应重新打开核对。

```audiolab
{"type":"instrument","gm":"Electric Guitar (clean)","synth":"plucked","phrase":["E3","G#3","B3","C#4","B3","G#3","E3","B2"],"label":"短动机参照","label_en":"Short motif reference","hint":"听这段动机的音高轮廓与重复方式；它不是 Suno 输出，也不验证模型是否记住动机。","hint_en":"Hear the contour and repetition of this motif. It is not Suno output and does not test motif retention by a model."}
```
:::

::: en
## Summary and verification boundary

Suno puts song generation, candidate selection and browser-based production in one workflow. Its practical value is not getting a finished master in one click, but comparing melodic directions from the same lyric, taking a selected candidate into Studio for stems, editing or a MIDI attempt, and finishing the project in a DAW. A successful generation, a permitted download, commercial permission and copyright protection are four separate questions.

**Verified on 2026-11-28.** “Official statements” below come from Suno Help, Release Notes and the current Terms; “editorial recommendations” are production-workflow judgments. **Editorial test boundary:** this review cross-checked public documentation on desktop. No account generation, download, stem test or MIDI test was performed, so it reports no measured audio quality, transcription accuracy or allowance usage. The exercise is a reproducibility protocol for readers, not a claimed test result. Interface labels must be checked in the reader's account. The diagram is not an official interface, and this article is not legal advice.

```image
{"src":"assets/images/suno-workflow-boundary.svg","alt":"风格与歌词进入候选生成，经过试听评估后进入 Studio 分轨或 MIDI，再导入 DAW 交付；旁边列出版本、套餐、导出和条款核对项。","alt_en":"A workflow from style and lyrics to candidate generation, review, Studio stems or MIDI, DAW editing and delivery, with version, plan, export and terms checks.","caption":"自绘示意图：不是官方界面，也不构成当前功能清单。","caption_en":"Original diagram: not an official interface or a guaranteed current feature list.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Product and model versions

Separate three layers: **Suno** is the product platform, the **v6 family** contains generation models, and **Studio 2.0** is the production environment. Suno's 2026-09-09 v6 article lists three variants: v6 for balanced expression, v6-wild for experimentation and v6-mini for lighter work. It gives all three a maximum of eight minutes per generation. The page states that v6 and v6-wild are for Pro and Premier, while v6-mini is available on all plans. Eligibility still does not prove that a particular account exposes a control.

The official Studio 2.0 introduction is dated 2026-08-13 and lists automation, effects, MIDI, a synth and natural-language editing. Its help page says Studio 2.0 is available to Premier subscribers. Release Notes also record chat performance and BPM-awareness improvements on 09-02. Because versions move, record the product version, model variant, generation date and account plan rather than writing “latest Suno.”

## Inputs and outputs

The primary inputs are a style description and lyrics. Where audio input is supported, reference audio, voice, images or other material may also be involved. Specific input makes a project easier to evaluate but does not guarantee instruction following. Do not submit an unauthorised song, another person's voice or confidential client audio as source material.

Output begins with a playable song. The official export help lists Full Song, Selected Time Range and Multitrack, plus WAV download from an individual timeline clip. It also documents MIDI generation from an extracted stem. MIDI describes notes and performance events; it does not preserve the original vocal, recorded timbre or complete mix. Treating MIDI as an editable copy of the recording overstates the deliverable.

## Full-song generation workflow

1. **Define the job.** Specify purpose, duration, style, mood, instrumentation, vocal language, structure and exclusions; prepare lyrics separately.
2. **Hold variables still.** Validate style and vocal direction first, then change structure or instrumentation. Changing ten things at once prevents diagnosis.
3. **Choose and record the model.** Save the model name, visible settings and plan. Do not assume historical pages remain available indefinitely.
4. **Generate candidates.** Make at least two groups from one prompt and label them A/B. Retain failures instead of overwriting originals.
5. **Listen, then read.** Hear the complete opening, every transition and the ending before comparing the vocal with the lyric for wrong words, swallowed syllables, stress and accidental repetition.
6. **Select, do not fetishise.** Record structure, melodic recall, vocal naturalness and editability. A single impression of “sounds good” is not a delivery decision.

If the direction works but one passage fails, try a local replacement or move into Studio rather than endlessly regenerating the whole song. Duplicate the version before each edit and state what must be preserved and what may change.

## Studio stems and MIDI

**Official statement:** the Studio 2.0 help describes Advanced Stem Separation into aligned parts such as vocals, drums, bass, guitar, keys and effects. The export help instructs users to extract stems in the Stems panel, select a stem and choose Get MIDI, producing a file for DAW import. On the verification date, that help page states that the operation costs 10 credits. This is a documentation snapshot, not a permanent price promise.

Extract stems first, mute the original mix, solo each part for bleed, tails and missing content, then compare the sum with the original. For MIDI, prefer a stem with clear single-note boundaries. Dense chords, glissandi, noise and mixed effects reduce editability. Afterwards check tempo, key, quantisation grid, note duration and pitch bend. Opening the file successfully is not musical acceptance.

The documentation also contains a discrepancy worth checking live: the Studio 2.0 introduction says exports can be 32-bit WAV or MP3, while the export help says Studio audio exports are high-quality WAV. Use the actual download menu, file properties and successful import as the final reference. Record sample rate, bit depth and format; do not invent specifications the documentation does not publish.

## DAW round trip

Use this sequence: generate candidates → select a version → extract stems or export → import into the DAW → align and repair → mix for delivery. Create a project folder that retains the original mix, stems, MIDI, lyrics, prompt and export log. Saving only the DAW session is insufficient.

After import, check four things first: downbeat offset and tails; tempo changes and the tempo map; identical stem start points; and the summed stems against the original mix. Then address bleed and phase problems, using the original mix underneath where necessary. If an edited audio file is uploaded back to Suno, it becomes a new submission and generation chain. Record its lineage and permissions again rather than assuming that re-uploading automatically clears earlier restrictions.

Official help presents Studio as complementary to an existing DAW but says it has no direct DAW sync or plugin-host integration. Design this workflow around file exchange, not real-time linking. Do not assume project-exchange formats beyond what the actual menus provide; WAV and MIDI are the documented starting points.

## Pricing and download boundaries

**Official statement:** the Terms effective 2026-09-03 tie commercial exploitation to an Output obtained through an approved channel within the download allocation for the applicable tier. Output not downloaded through an approved channel may not be commercially exploited. Allocations depend on the tier, may change, and should be checked in the account.

This article deliberately avoids fixed monthly prices, credit-pack prices and download counts because they vary by region, promotion and billing period. Do not conflate generation credits, MIDI-conversion credits and commercial download eligibility. Before downloading, estimate how many final versions are needed, whether another format must be downloaded and whether stems count separately. Online playback is not the same as possessing a deliverable file, and neither alone establishes permission for the intended commercial use.

## Licensing, privacy and disclosure

The Terms treat free or Basic output differently from paid output. Free or Basic output is limited to lawful personal, non-commercial use; commercial exploitation remains subject to the Terms and download conditions. Do not assume that upgrading later retroactively licenses every old output. The defensible workflow is to create and download the final version through an approved channel during the subscription, retaining evidence.

**Permission is not a copyright guarantee.** Commercial permission from the platform does not guarantee that an output is a protected work, registrable or exclusively enforceable. The answer also depends on jurisdiction, human creative contribution, source material and third-party rights. Do not imitate an identifiable living artist, and do not treat payment as infringement clearance.

The Terms incorporate the Privacy Policy and require submitters to hold the necessary rights. Before uploading lyrics, voices, samples or client audio, check the licence, public status and training terms. A private project is not necessarily private processing; do not submit confidential information. At delivery, state which stages used AI and which changes were made by people. Follow the disclosure format required by the client, distributor and placement platform, and never present an AI vocal as a human recording.

## Limitations and failure cases

- **Lyric drift:** verses work but the chorus swallows words. Shorten lines, regularise rhyme and phrasing, and replace only the problem section.
- **Structural drift:** the ending repeats or the bridge overstays. Fix section order and duration in the brief, then inspect the result; tags are not guarantees.
- **False isolation:** a stem sounds separate in solo but bleeds into the vocal in the mix. Solo first, then decide whether to use the original mix underneath or re-record.
- **A MIDI file without a working part:** it imports but notes sit wrong. Check tempo, offset and grid before quantising everything.
- **A rights gap:** the best take contains an unauthorised sample or was generated only on a free tier. Stop delivery and regenerate from rights-clear inputs.

These are instructional failure scenarios, not samples from an editorial test performed for this revision. They connect observable symptoms with repair actions. Real projects need dates, versions and files before they can become a useful failure library.

## Alternatives

When arrangement precision matters, use a conventional DAW, synths, sample libraries and human performers. For controllable melody or harmony, combine local MIDI generation with manual arrangement. For short effects, instrumental loops or a different licensing route, compare current offerings and terms from Udio or ElevenLabs Music. For clean vocals, voice cloning or exact pronunciation, treat Suno as one candidate source and consider professional recording. Choose by deliverable, editability, rights and cost—not by which tool sounds “more human.”

## Complete practical exercise

**Task:** create a demo for a 30-second urban-cycling product film. Use 96 BPM, bright synth-pop, an English female vocal and a verse–chorus–ending structure. No drum solo and no artist imitation. The goal is to compare two candidates and complete one DAW round trip, not to publish immediately.

**Sample lyric:**

```
[Verse]
Morning light across the avenue
Every road is opening anew
[Chorus]
We move fast, we feel alive
Turn the corner, come alive
[Outro]
Let the city fade behind
```

1. Create `SUNO-EX-20261128`. Record the plan, download allocation, current Terms date and model controls before generating.
2. Generate A/B candidate groups with the same lyric and style description, changing nothing else. Record the actual model, settings, waiting time and result IDs.
3. Listen to each complete song. Score structure, lyric accuracy, melody, vocal and editability out of five. Flag similarity concerns or wrong words even if the total is high.
4. Select one song, enter Studio and save a version. Extract stems and inspect at least vocals, drums and bass in solo and in the mix.
5. Attempt Get MIDI on the stem with the clearest boundaries after checking the credits shown in the interface. Import it into the DAW and correct tempo, start position and wrong notes.
6. Export Full Song and Multitrack. Import them into a new 96 BPM DAW session, retain at least two bars of pre-roll, cut a 30-second section and add a fade.
7. Archive the original mix, stems, MIDI, 30-second demo, prompt and records. Mark unavailable or unpermissioned steps “not executed”; never substitute another file and call it a result.

## Acceptance checklist and reproducibility record

- [ ] Date, plan, model variant, Studio version and Terms version are recorded.
- [ ] Both candidate groups map back to the exact prompt and lyric.
- [ ] The complete songs were auditioned; lyrics, structure, opening and ending were checked.
- [ ] Stems were auditioned in solo and together, with bleed and tails documented.
- [ ] MIDI tempo, grid, start, notes and pitches were checked, or the reason for skipping is recorded.
- [ ] The DAW session reopens without missing media; the 30-second version has no clicks or accidental truncation.
- [ ] Download channel, format, bit depth, sample rate and allocation changes are recorded.
- [ ] Source material, AI involvement and human edits are disclosed; rights questions are escalated.
- [ ] Successes and failures are retained; documentation claims are not rewritten as account tests.

A reproducibility record should include the project ID, brief, complete lyric, model and settings, plan and evidence, generation time, candidate IDs, scoring reasons, Studio operations, exported-file inventory, DAW version and project path, editors, rights reviewer and failed checks. When the model or plan changes, this makes it possible to distinguish prompt effects from model and export effects instead of relying on memory.

## Official sources

All were checked on 2026-11-28: [Studio 2.0 Help](https://help.suno.com/en/articles/13670529), [Exporting from Studio](https://help.suno.com/en/articles/13925249), [What's new in v6](https://help.suno.com/en/articles/13924801), [Release Notes](https://suno.com/release-notes), and [Terms of Service](https://suno.com/terms). Terms and help pages change; reopen them before delivery.

```audiolab
{"type":"instrument","gm":"Electric Guitar (clean)","synth":"plucked","phrase":["E3","G#3","B3","C#4","B3","G#3","E3","B2"],"label":"短动机参照","label_en":"Short motif reference","hint":"听这段动机的音高轮廓与重复方式；它不是 Suno 输出，也不验证模型是否记住动机。","hint_en":"Hear the contour and repetition of this motif. It is not Suno output and does not test motif retention by a model."}
```
:::
