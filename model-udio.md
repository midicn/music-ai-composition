---
id: "model-udio"
site: "ai"
cat: "I"
title: "Udio"
title_en: "Udio"
summary: "平台内歌曲生成与编辑；下载停用，输出仅限个人非商业使用。"
summary_en: "In-platform song creation and editing; downloads are disabled and output is limited to personal, non-commercial use."
level: "core"
tags: ["模型档案", "文本生成", "人声", "续写", "下载停用"]
tags_en: ["model profile", "text to music", "vocals", "extension", "downloads disabled"]
alias: ["Udio", "人声生成", "续写", "udio"]
order: 2
model_vendor: "Udio"
model_form: "网页服务"
model_form_en: "Web service"
model_input: ["文本", "歌词", "账号当前支持的音频素材"]
model_input_en: ["Text", "Lyrics", "Audio material supported by the current account"]
model_output: ["平台内歌曲试听", "平台内编辑版本", "音频/视频/分轨下载停用"]
model_output_en: ["In-platform song playback", "In-platform edited versions", "Audio/video/stem downloads disabled"]
model_licence: "按2025-11-12修订的过渡条款，输出仅限个人非商业用途；禁止下载，仅可按批准方式分享链接"
model_licence_en: "Under the transition terms revised 2025-11-12, output is personal and non-commercial only; downloads are prohibited and only approved link sharing is permitted"
model_verified: "2026-11-29"
links: ["[[instrument:voice]]", "[[glossary:timbre]]", "[[glossary:harmony]]"]
instances: ["mutopia-000546", "groove-000005", "groove-000007", "cyberhymnal-003336"]
sources: ["https://help.udio.com/en/articles/12683565-changes-associated-with-the-universal-music-group-umg-partnership", "https://help.udio.com/en/articles/12874375-udio-warner-music-group-wmg-partnership", "https://help.udio.com/en/articles/10715838-create-your-first-song", "https://help.udio.com/en/articles/10716221-create-a-song-with-your-own-lyrics", "https://help.udio.com/en/articles/10732667-edit-your-song-music-and-lyrics", "https://help.udio.com/en/articles/11649525-sessions-udio-s-timeline-editing-view", "https://help.udio.com/en/articles/10754328-create-music-with-your-own-audio", "https://help.udio.com/en/articles/10739134-credits-and-credit-limits", "https://help.udio.com/en/articles/10756068-model-updates", "https://help.udio.com/en/articles/10756277-udio-public-api", "https://help.udio.com/en/articles/10748731-changelog-what-s-new-with-udio", "https://www.udio.com/blog/a-new-era", "https://www.udio.com/blog/udio-warner", "https://www.udio.com/blog/introducing-v1-5", "https://www.udio.com/terms-of-service", "https://www.udio.com/privacy-policy", "官方帮助、博客、条款与隐私政策于2026-11-28核对；本次未登录账号、未生成、未下载、未测试编辑或分轨，练习为复现协议而非实测报告。"]
updated: "2026-11-28"
---

::: zh
## 摘要与核验边界

Udio 的核心价值是把风格描述、歌词和自有音频变成可试听的歌曲候选，再在平台内比较、替换和续写。但 2026 年的选型前提已经改变：**能生成、能编辑、能分享链接，不等于能导出或商用。**截至 2026-11-28，官方帮助仍写明音频、视频和分轨下载停用；当前条款只允许个人非商业使用。

**核验边界：**“官方声明”来自帮助中心、博客、Terms 和 Privacy Policy；“编辑建议”是流程归纳。本次仅核对桌面端公开文档，**没有登录、生成、下载或账号内实测**，不报告音质、速度、额度消耗或编辑成功率。无法确认的功能标为“需复核”。示意图不是官方界面，本文也不是法律意见。

```image
{"src":"assets/images/ai-music-tool-map.svg","alt":"Udio 工作流从需求、歌词与音频输入进入候选生成，经过试听、局部编辑和续写，再停在平台内分享或另选可导出方案；下载、许可和隐私是每道关口。","alt_en":"A Udio workflow moves from a brief, lyrics and audio input through candidate generation, review, local editing and extension, then ends at in-platform sharing or a separate exportable route, with download, licence and privacy gates throughout.","caption":"自绘工作流：Udio 负责平台内探索；需要文件交付时，必须在生成前另找出路。","caption_en":"Original workflow: Udio supports in-platform exploration; file delivery requires a separate route chosen before generation.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 平台、模型与 2026 转折

Udio 是产品平台，不是单一开源模型。2025-11-19 的 WMG 合作帮助页称，过渡期仍提供 v1、v1.5、v1.5 Allegro，以及 Extend、Remix、Styles 等工具；这些名称是**过渡期声明**，2026 年账号中实际可见的模型、入口和套餐资格需复核。Changelog 最后更新于 2026-01-28，没有给出更新型号。

时间线必须连起来读：UMG 博客在 2025-10-29 宣布下载自当日起不可用；2026-02-17 更新的帮助页再次确认音频、视频、分轨下载停用，并列出额度调整。WMG 帮助页说当时适用 10 月 29 日过渡条款，当前 Terms 却标明 **2025-11-12 最后修订**。日期不一致，应分别核验当前条款与账号书面确认，不把旧公告当长期承诺。

UMG 与 WMG 公告描述的是下一代服务：经艺人选择参与后，制作 remix、cover 和新歌。**这是未来方向，不是 2026-11-28 已全面开放的功能清单。**具体艺人、声音、地区、发行权和收费方式均需复核。

## 输入与输出

官方创建帮助列出的主要输入是歌曲描述、歌词，以及付费账号支持时上传的自有音频。Simple 模式可由主题生成歌词；Custom 模式可粘贴歌词、用 AI 改写、查看历史并手动修改。音频上传帮助列出 Extend、Inpaint、Session、Remix、Style 五类入口，但只允许上传者拥有权利的素材，明确排除商业音乐、未授权曲目和他人的声音。

输出首先是平台内的可播放歌曲。创建帮助称每组提示生成两首，常规长度为 32 秒或 130 秒。编辑会生成新版本，而不是自动得到分轨工程。当前可确认的输出交付方式是平台链接；**本地音频、视频、WAV、MP3、分轨包和 MIDI 下载均不可作为现行能力承诺。**旧文中的 48 kHz 立体声、四轨拆分和 key control 只能作为历史规格，当前能否使用需复核。

## 歌曲生成

先把需求写成可验收的 Brief：用途、受众、时长、曲风、情绪、配器、人声语言、段落顺序和排除项。再决定用自动歌词还是 Custom 歌词。自动歌词适合探索主题，不适合需要逐字准确的客户稿；Custom 歌词应保留纯文本母版，避免只存在账号历史里。

生成时固定模型、模式、长度、提示和歌词，至少做 A/B 两组。先听开头、转段和结尾，再对照歌词检查错词、吞字、重音、重复和突然改调。每次只改变一个变量，例如只换配器。官方 Model updates 帮助称，manual mode 下相同提示、设置和种子曾可得到相同结果，但不保证永久成立；当前种子入口与复现行为需复核。

## 编辑、续写与局部重绘

**官方声明：**Edit 面向付费订阅者和试用者，可从 Library 选择歌曲，使用 Replace Section 改变情绪、乐器或风格，或使用 Edit Lyrics 修改词句。Sessions 是波形中心的时间线视图，付费可用；其中的 Styles 在文档发布时是 Pro 实验功能。Sessions 支持首尾 Extend、选区 Replace、两个 Take 比较、撤销和自动保存，扩展与替换同样消耗 credits。

编辑顺序建议为：复制原版本 → 标记问题范围 → 保留原提示 → 只写替换要求 → 比较两个 Take → 检查接缝。局部问题不要反复重抽整首。歌词改动后核对音节、重音、气口和发音；音乐改动后检查速度、调性、尾音和情绪。Inpaint 的当前入口、粒度与模型需复核，选中一段不等于能逐音符修音。

## 分轨与下载

2024-07-23 的 v1.5 博客曾官方宣布，把完整混音拆成人声、贝斯、鼓和其他四类 stem 下载。这是**历史能力**。2025-10-29 的 UMG 公告和 2026-02-17 的帮助更新已明确下载停用，因此旧教程中的“导出分轨再进 DAW”不能直接沿用。

2026-11-28 能确认的是：下载入口受限制，条款也禁止下载输出。平台内是否仍可查看或生成某种分离视图、是否对部分账号例外开放、未来新平台何时恢复导出，均**需复核**。在拿到官方允许且实际可打开的文件之前，不安排依赖 Udio 分轨的混音、发行或客户交付。也不要用录屏、抓流或绕过按钮的方式规避限制。

## 套餐与额度

官方 Credits 帮助更新于 2025-10-29：Create、Extend、Remix、Inpaint、Edit 每次生成两首；两首 32 秒歌曲消耗 2 credits，两首 130 秒歌曲消耗 4 credits，Trimming 不耗 credits。免费账号每日 10 credits，另有每月 100 credits 额度；订阅额度不结转，取消或扣款失败后回到免费额度。

UMG 变更帮助在 2026-02-17 列出 Standard 每月 2400、Pro 每月 6000 credits，Pro 可同时创建 5 组、10 首歌曲，并记录过一次性 1000 不过期 credits。文档还称单买 credits 不过期。以上是**带日期的额度快照**，不是价格承诺；月费、地区税、促销、下载资格和模型权限应在 [Udio 定价页](https://udio.com/pricing) 与账号中重新确认。试用账号仍受免费额度和每日长歌数量限制。

## 许可、隐私与披露

**官方声明：**当前 Terms 最后修订于 2025-11-12。第 1.2 条禁止下载输出，也禁止把输出发布到流媒体或用户内容平台，仅允许按书面批准分享特定链接；第 5 节禁止商业利用；第 6 节只允许个人非商业用途。第 1.1 条还允许 Udio 使用 Input Content 和 Output 训练或改进服务。**付费不等于商用授权，公开链接也不等于可下载文件。**

隐私政策生效于 2025-05-19，说明账号、使用、设备和支付数据的收集共享；档案信息保留至账号存在期间，支付数据按处理购买或订阅所需时间保留，设备/IP 数据按系统运行所需时间保留。删除、训练退出、处理区域和跨境安排需按当前政策与支持答复核验。客户未公开歌曲、他人声音和机密音频不要上传。交付时说明 AI 参与环节，不把合成人声冒充真人录音。

## 限制与失败案例

- **歌词漂移：**副歌漏词或换词。缩短乐句、统一断句，只替换问题段落。
- **结构失控：**桥段过长或副歌提前。把段落顺序和时长写进 Brief，标签仍不是保证。
- **接缝突兀：**续写后速度、调性或混响空间改变。比较边界前后各四小节，保留原版。
- **音色不稳定：**同一描述的人声差异过大。固定模式和参数，把“方向正确”与“细节失败”分开评分。
- **权利断点：**上传商业参考曲或把输出用于广告。立即停止交付，改用权利清楚的输入和可商用路线。

以上是教学故障案例，**不是本次编辑实测**。真实失败库必须附生成时间、模型、提示、歌词、版本 ID 和问题时间码，否则无法判断问题来自模型、编辑还是导出。

## 替代品

需要可下载的商业歌曲，可比较 [Suno](../model-suno/) 的当前套餐、条款与 Studio 导出；需要精确旋律、音高和逐字控制，用 [ACE Studio](../model-ace-studio/) 或传统歌声合成；需要可编辑编曲，用 DAW、合成器、采样库和真人演奏。若已合法拥有可处理的音频，再评估 [Demucs](../model-demucs/) 等离线分轨路线。器乐与音效还可比较其他模型的现行许可。选型先看交付文件、可改性、权利和隐私，再比较音色。

## 复现记录

复现记录至少包含：项目 ID、日期与地区、套餐、模型与模式、提示原文、歌词版本、长度、种子或“不可设”、候选编号、编辑范围、Take 取舍理由、credits 变化、链接可见性、Terms 日期、输入权利证明和未执行项。无法导出的项目只保存平台链接与记录，不把链接描述成归档音频。模型或条款变化后，用同一 Brief 重跑并比较差异；没有控制变量，就不归因于“模型升级”。

## 完整操作练习

**任务：**为 45 秒城市骑行短片做非商业 Demo，96 BPM、明亮合成器流行、英文女声、主歌—副歌—收尾，无艺人模仿，只在平台内试听。

1. 建项目 `UDIO-EX-20261128`，记录套餐、可见模型、额度、Terms 日期和是否允许训练使用。
2. 写四句主歌、四句副歌和两句收尾，保留韵脚与气口；用 Custom 歌词输入，另存纯文本。
3. 以相同提示、模式、长度和歌词生成 A/B 两组，记录 credits、结果 ID 和失败候选。
4. 完整试听并按结构、歌词准确度、旋律、人声、接缝五项各打五分；任何权利疑问一票暂停。
5. 选一版进入 Edit，只替换第二句歌词；再用 Sessions 在结尾 Extend 一个四小节收尾，比较两个 Take。
6. 检查 45 秒目标所需的剪辑空间；若无法导出，只记录平台链接和未执行原因，不录屏抓流。
7. 写一段可供他人复现的过程说明，列出仍需复核的模型、分轨、下载和商用权限。

## 验收清单

- [ ] 日期、套餐、模型、模式、额度与条款版本已记录。
- [ ] 提示、歌词和候选能一一对应，失败结果没有覆盖。
- [ ] 全曲已听，歌词、结构、接缝和结尾均有结论。
- [ ] 编辑只改变预定变量，原版本与两个 Take 可区分。
- [ ] 未把历史分轨、旧下载教程或未来合作功能写成现状。
- [ ] 输入素材、公开范围、训练条款和 AI 披露已检查。
- [ ] 无法导出的交付需求已转往替代路线，未绕过平台限制。

## 官方来源

核验日：2026-11-29：[UMG 变更帮助](https://help.udio.com/en/articles/12683565-changes-associated-with-the-universal-music-group-umg-partnership)、[WMG 合作帮助](https://help.udio.com/en/articles/12874375-udio-warner-music-group-wmg-partnership)、[创建歌曲](https://help.udio.com/en/articles/10715838-create-your-first-song)、[自定义歌词](https://help.udio.com/en/articles/10716221-create-a-song-with-your-own-lyrics)、[编辑](https://help.udio.com/en/articles/10732667-edit-your-song-music-and-lyrics)、[Sessions](https://help.udio.com/en/articles/11649525-sessions-udio-s-timeline-editing-view)、[音频上传](https://help.udio.com/en/articles/10754328-create-music-with-your-own-audio)、[额度](https://help.udio.com/en/articles/10739134-credits-and-credit-limits)、[模型说明](https://help.udio.com/en/articles/10756068-model-updates)、[API](https://help.udio.com/en/articles/10756277-udio-public-api)、[Changelog](https://help.udio.com/en/articles/10748731-changelog-what-s-new-with-udio)、[UMG 博客](https://www.udio.com/blog/a-new-era)、[WMG 博客](https://www.udio.com/blog/udio-warner)、[v1.5 博客](https://www.udio.com/blog/introducing-v1-5)、[Terms](https://www.udio.com/terms-of-service)、[Privacy Policy](https://www.udio.com/privacy-policy)。交付前重新核对。

```audiolab
{"type":"instrument","gm":"Pad 4 (choir)","synth":"vocal","phrase":["A3","C4","E4","A4","G4","E4","C4","B3"],"label":"人声旋律参照","label_en":"Vocal-line reference","hint":"合成合唱只呈现音符和时值，没有演唱歌词，不用于评价 Udio 的咬字、呼吸或声纹。","hint_en":"The synthetic choir presents notes and durations without sung lyrics; it does not evaluate Udio diction, breathing or voice identity."}
```
:::

::: en
## Summary and verification boundary

Udio turns style descriptions, lyrics and authorised audio into playable song candidates, then supports comparison, replacement and extension inside the platform. The selection premise changed in 2026: **generating, editing and sharing a link do not imply export or commercial permission.** As of 2026-11-28, official help still says audio, video and stem downloads are disabled, and the current terms permit only personal, non-commercial use.

**Verification boundary:** “Official statements” below come from Help Center articles, official blogs, Terms and Privacy Policy; “editorial recommendations” are production-workflow judgments. This review cross-checked public documentation on desktop. **No account login, generation, download or in-account test was performed**, so it reports no measured quality, speed, credit usage or editing success rate. Capabilities not confirmed by current material are marked “needs review.” The diagram is not an official interface, and this article is not legal advice.

```image
{"src":"assets/images/ai-music-tool-map.svg","alt":"Udio 工作流从需求、歌词与音频输入进入候选生成，经过试听、局部编辑和续写，再停在平台内分享或另选可导出方案；下载、许可和隐私是每道关口。","alt_en":"A Udio workflow moves from a brief, lyrics and audio input through candidate generation, review, local editing and extension, then ends at in-platform sharing or a separate exportable route, with download, licence and privacy gates throughout.","caption":"自绘工作流：Udio 负责平台内探索；需要文件交付时，必须在生成前另找出路。","caption_en":"Original workflow: Udio supports in-platform exploration; file delivery requires a separate route chosen before generation.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Platform, models and the 2026 transition

Udio is a product platform, not a single open model. The WMG partnership help article dated 2025-11-19 says the transition retains v1, v1.5 and v1.5 Allegro, plus tools such as Extend, Remix and Styles. Those names are **transition-period statements**; the models, controls and plan eligibility actually visible in a 2026 account need review. The Changelog was last updated on 2026-01-28 and names no newer model.

Read the chronology carefully. The UMG blog announced on 2025-10-29 that downloads would be unavailable from that day. Help updated on 2026-02-17 confirms disabled audio, video and stem downloads and records subscription-limit changes. The WMG help page refers to transition terms introduced on 29 October, whereas the current Terms say **last revised 2025-11-12**. Because those dates differ, verify the current operative text and obtain written account confirmation rather than treating an old announcement as a permanent specification.

The UMG and WMG posts describe a next-generation service for remixes, covers and new songs using artists who choose to participate. **That is a future direction, not a complete feature list already available on 2026-11-28.** Participating artists, voices, territories, distribution rights and pricing all need review.

## Inputs and outputs

The official creation help identifies a song description and lyrics as primary inputs, plus uploads of your own audio where supported for paid accounts. Simple mode can generate lyrics from a theme; Custom mode accepts pasted lyrics, AI rewriting, history and manual edits. The audio-upload help lists Extend, Inpaint, Session, Remix and Style, but requires the uploader to own the rights and explicitly excludes commercial music, unauthorised tracks and other people’s voices.

Output begins as playable in-platform songs. The creation help says each prompt produces two songs, normally 32 or 130 seconds long. Editing produces new versions, not automatically an editable stem session. The currently confirmed delivery mechanism is a platform link. **Local audio, video, WAV, MP3, stem bundles and MIDI downloads must not be presented as current capabilities.** Older references to 48 kHz stereo, four-stem separation and key control are historical specifications whose current availability needs review.

## Song generation

Turn the job into an acceptance brief first: purpose, audience, duration, style, mood, instrumentation, vocal language, section order and exclusions. Then choose generated or Custom lyrics. Generated lyrics suit thematic exploration, not scripts requiring exact wording; keep a plain-text master of Custom lyrics rather than relying only on account history.

Hold model, mode, length, prompt and lyrics constant while producing at least A/B candidate groups. Hear the complete opening, transitions and ending before checking wrong words, swallowed syllables, stress, repetition and unexpected key changes. Record the single variable changed in each iteration, such as instrumentation without also altering tempo or form. The Model updates help says manual mode with identical prompts, settings and seeds previously produced identical results, while explicitly refusing to guarantee that behaviour forever; the current seed control and reproducibility need review.

## Editing, extension and inpainting

**Official statement:** Edit is available to paid subscribers and trial users. From Library, Replace Section can change mood, instruments or style, while Edit Lyrics changes words or lines. Sessions is a waveform-centred timeline available to paid accounts; its Styles feature was documented as Pro-only experimental access. Sessions supports Extend at either end, Replace over a selection, comparison of two Takes, undo and automatic saving. Extensions and replacements consume credits like their counterparts outside Sessions.

Use this editorial order: duplicate the original → mark the problem range → retain the original prompt → specify only the replacement → compare both Takes → inspect the joins. Do not regenerate the whole song repeatedly for a local defect. After lyric edits, recheck syllables, stress, breaths and pronunciation; after musical edits, check tempo, key, tails and emotional continuity. The current Inpaint entry point, selection granularity and model need review. Selecting a region does not imply note-by-note vocal repair.

## Stems and downloads

The v1.5 blog dated 2024-07-23 officially introduced splitting a finished mix into four downloadable stems: vocals, bass, drums and everything else. That is a **historical capability**. The UMG announcement of 2025-10-29 and the help update of 2026-02-17 explicitly disabled downloads, so old “export stems, then open the DAW” tutorials cannot be carried forward unchanged.

What can be confirmed on 2026-11-28 is that download access is restricted and the terms prohibit downloading output. Whether any separated view or generation control remains inside the product, whether exceptions exist for particular accounts, and when a future platform might restore export all **need review**. Until an officially permitted file is available and opens correctly, do not plan mixing, distribution or client delivery around Udio stems. Do not circumvent restrictions through screen recording or stream capture.

## Plans and allowances

The Credits help article updated on 2025-10-29 says Create, Extend, Remix, Inpaint and Edit each produce two songs. Two 32-second songs cost 2 credits; two 130-second songs cost 4 credits; Trimming is free. Free accounts receive 10 daily credits plus an additional monthly allowance of 100. Subscription allowances do not roll over, and cancellation or failed payment returns the account to free limits.

The UMG change article updated on 2026-02-17 lists Standard at 2,400 credits per month and Pro at 6,000, with Pro able to create five groups or ten songs simultaneously; it also records a one-time grant of 1,000 non-expiring credits. The help says separately purchased credits do not expire. These are **dated allowance snapshots**, not price promises. Recheck monthly prices, regional tax, promotions, download eligibility and model access on the [Udio pricing page](https://udio.com/pricing) and in the account. Trials retain free-tier allowances and daily limits on long-song creation.

## Licensing, privacy and disclosure

**Official statement:** the current Terms were last revised on 2025-11-12. Section 1.2 prohibits downloading output and publishing it on streaming or user-content platforms, while permitting only approved links to certain output. Section 5 prohibits commercial exploitation; Section 6 limits output to personal, non-commercial purposes. Section 1.1 also allows Udio to use Input Content and Output to train or improve the service. **Payment is not a commercial licence, and a public link is not a downloadable file.**

The Privacy Policy, effective 2025-05-19, describes collection and sharing of account, usage, device and payment data. Profile information is retained while the account exists; payment data is retained as needed to process a purchase or subscription; device/IP data is retained as needed to keep systems working effectively. Specific deletion, training opt-out, processing regions and cross-border arrangements require checking against the current policy and a written support response. Do not upload unreleased client songs, another person’s voice or confidential audio. Disclose the AI contribution honestly and never present a synthetic vocal as a human recording.

## Limitations and failure cases

- **Lyric drift:** a chorus loses or changes words. Shorten phrases, regularise line breaks and replace only the affected section.
- **Structural drift:** the bridge overstays or the chorus arrives early. Put section order and duration in the brief, while remembering that labels are not guarantees.
- **Abrupt joins:** continuation changes tempo, key or reverb space. Compare at least four bars on each side and retain the original.
- **Unstable timbre:** the same description yields very different voices. Hold mode and parameters constant, separating “right direction” from “failed detail.”
- **Rights gap:** a commercial reference is uploaded or output is used in an advertisement. Stop delivery and switch to cleared inputs and a commercially permitted route.

These are teaching scenarios, **not editorial tests from this review**. A real failure log needs generation time, model, prompt, lyrics, version ID and problem timestamp; otherwise the cause cannot be assigned to the model, the edit or the export path.

## Alternatives

For downloadable commercial songs, compare the current plans, terms and Studio exports of [Suno](../model-suno/). For precise melody, pitch and word-level control, use [ACE Studio](../model-ace-studio/) or conventional singing synthesis. For editable arrangement, use a DAW, synthesizers, sample libraries and human performers. If you already own audio you may lawfully process, evaluate an offline separation route such as [Demucs](../model-demucs/). Other models may suit instrumental or sound-effect work under their current licences. Compare deliverable files, editability, rights and privacy before timbre.

## Reproducibility record

A reproducibility record should include project ID, date and region, plan, model and mode, exact prompt, lyric version, length, seed or “not available,” candidate IDs, edited range, the reason for choosing either Take, credit changes, link visibility, Terms date, input-rights evidence and unexecuted steps. For a project that cannot be exported, retain the platform link and records without describing the link as archived audio. After a model or terms change, rerun the same brief and compare differences; without controlled variables, do not attribute the result to a “model upgrade.”

## Complete exercise

**Task:** create a non-commercial 45-second city-cycling Demo at 96 BPM: bright synth-pop, English female vocal, verse–chorus–outro, no artist imitation, in-platform playback only.

1. Create `UDIO-EX-20261128` and record plan, visible model, allowance, Terms date and training-use conditions.
2. Write four verse lines, four chorus lines and two outro lines with deliberate rhyme and breaths. Enter them as Custom lyrics and save a plain-text copy.
3. Generate A/B groups with the same prompt, mode, length and lyrics; record credits, result IDs and failed candidates.
4. Listen all the way through and score structure, lyric accuracy, melody, vocal and joins out of five. Any unresolved rights question blocks acceptance.
5. Select one version and use Edit to replace only the second lyric line. Then use Sessions to Extend a four-bar outro and compare both Takes.
6. Check whether the result leaves enough room for a 45-second cut. If export is unavailable, record the link and the unexecuted step rather than capturing the stream.
7. Write a process note another person could follow, listing the model, stem, download and commercial permissions that still need review.

## Acceptance checklist

- [ ] Date, plan, model, mode, allowance and terms version are recorded.
- [ ] Prompts, lyrics and candidates correspond one-to-one; failures were not overwritten.
- [ ] The complete song was heard, with conclusions on lyrics, form, joins and ending.
- [ ] Editing changed only the intended variables; original and both Takes remain distinguishable.
- [ ] Historical stems, old download tutorials and future partnership features are not written as current facts.
- [ ] Input rights, visibility, training terms and AI disclosure were checked.
- [ ] File-delivery requirements moved to an alternative route without bypassing platform restrictions.

## Official sources

All checked on 2026-11-28: [UMG change help](https://help.udio.com/en/articles/12683565-changes-associated-with-the-universal-music-group-umg-partnership), [WMG partnership help](https://help.udio.com/en/articles/12874375-udio-warner-music-group-wmg-partnership), [Create Your First Song](https://help.udio.com/en/articles/10715838-create-your-first-song), [Custom lyrics](https://help.udio.com/en/articles/10716221-create-a-song-with-your-own-lyrics), [Editing](https://help.udio.com/en/articles/10732667-edit-your-song-music-and-lyrics), [Sessions](https://help.udio.com/en/articles/11649525-sessions-udio-s-timeline-editing-view), [Audio upload](https://help.udio.com/en/articles/10754328-create-music-with-your-own-audio), [Credits](https://help.udio.com/en/articles/10739134-credits-and-credit-limits), [Model updates](https://help.udio.com/en/articles/10756068-model-updates), [Public API](https://help.udio.com/en/articles/10756277-udio-public-api), [Changelog](https://help.udio.com/en/articles/10748731-changelog-what-s-new-with-udio), [UMG blog](https://www.udio.com/blog/a-new-era), [WMG blog](https://www.udio.com/blog/udio-warner), [v1.5 blog](https://www.udio.com/blog/introducing-v1-5), [Terms](https://www.udio.com/terms-of-service) and [Privacy Policy](https://www.udio.com/privacy-policy). Recheck them before delivery.

```audiolab
{"type":"instrument","gm":"Pad 4 (choir)","synth":"vocal","phrase":["A3","C4","E4","A4","G4","E4","C4","B3"],"label":"人声旋律参照","label_en":"Vocal-line reference","hint":"合成合唱只呈现音符和时值，没有演唱歌词，不用于评价 Udio 的咬字、呼吸或声纹。","hint_en":"The synthetic choir presents notes and durations without sung lyrics; it does not evaluate Udio diction, breathing or voice identity."}
```
:::
