---
id: "model-elevenlabs-music"
site: "ai"
cat: "I"
title: "ElevenLabs 音乐与声音"
title_en: "ElevenLabs Music and Sound"
summary: "音效、配音与短音乐，接口化的声音服务。"
summary_en: "Effects, dubbing and short music from an API-shaped audio service."
level: "core"
tags: ["模型档案", "音效", "配音", "声音克隆"]
tags_en: ["model profile", "sound effects", "dubbing", "voice cloning"]
alias: ["ElevenLabs", "Eleven Music", "音效生成"]
order: 8
model_vendor: "ElevenLabs"
model_form: "网页服务"
model_input: ["文本", "参考音频", "人声"]
model_output: ["音频", "音效", "人声轨"]
model_licence: "商用范围按订阅与声音授权核对，克隆声音需取得本人同意"
model_verified: "2026-11-29"
links: ["[[glossary:sync-license]]", "[[instrument:voice]]", "[[glossary:reverb]]"]
instances: []
sources:
  - https://elevenlabs.io/docs/overview/capabilities/music
  - https://elevenlabs.io/
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页介绍 ElevenLabs 音乐与接口，证据来自官方文档、产品页与可复算的调用核对；普通曲库回放不是服务输出，不能测评实际音质、生成时长或接口行为，故用清单与自绘图而非曲目试听。"
---

::: zh
用一句描述生成音效：脚步、开门、爆炸、环境底噪；也能给视频做配音与多语种替换，或用一段短描述出十几秒的音乐垫。它是一个接口化的声音服务，音乐只是其中一项，不是主战场。本页核对官方文档与条款，不用任何现成曲库回放冒充服务输出。

## 读者前提与学习目标

前提：你能写清楚一句物件与动作的描述，有一个可提交文本和短参考音频的账号，并且知道目标素材将用在哪里。学完你应能做到四件事：写出可复用的音效描述；判断一条音效能否直接铺进时间线；克隆声音前走完授权核对；发现音乐垫开始循环时知道换工具。

## 定位与能力边界

【官方声明】文档列出按描述生成音效、配音与多语种替换、短音乐垫，以及接口调用；可用声音、语种与音效类别以官方页面为准。【编辑推断】它适合短片补效、游戏临时声音、广告配音和批量自动化；音乐停留在短垫水平，不是成段编曲工具。

| 任务 | 实际核对什么 | 什么该换工具 |
|---|---|---|
| 单一音效 | 物件与动作是否具体，尾音是否完整 | 需要可循环的长环境底噪 |
| 多语配音 | 停顿位置与画面是否对齐 | 口型必须逐句精准 |
| 短音乐垫 | 十几秒后是否开始重复 | 需要主副歌结构的整曲 |
| 批量接口 | 计量单位、余量与并发 | 额度用尽却必须连续交付 |

## 输入与产出

输入是文本；配音与克隆需要参考音频或已授权的声音。输出是音频文件，音效与人声可单独导出，音乐通常没有分轨。批量调用按字符或时长计量。要确认的问题包括：当前订阅的商用范围、克隆声音的授权与验证流程、生成音效能否作为音效库再分发、训练数据来源的官方说明。价格按订阅与用量分，具体数字与地区可用性以官方页面为准。

## 可执行步骤

1. 写描述：物件加动作加环境，例如木门在潮湿房间里缓慢打开，而不是门声。
2. 定用途：先写清这条素材进哪条时间线、要不要循环、要不要给第三方。
3. 生成两条：同一描述跑两次，保留原文件与账号套餐记录。
4. 试听核对：对齐整体响度后听尾音是否截断、环境类是否出现接缝。
5. 走授权：克隆声音前取得本人明确同意与验证，记录同意范围与日期。
6. 留余量：按字符或时长预估批量调用，额度用尽前暂停或补充，不让任务中断。

## 图示：三条歌声与声音路线

```image
{"src":"assets/images/vocaloid-family-map.svg","alt":"语音驱动克隆、歌声库角色和通用文本到歌声三列分别比较输入、可控性、署名、风险与适用场景，底部提示混用路线也要分别记录授权。","alt_en":"Speech-driven cloning, voicebank characters and general text-to-singing are compared by input, control, credit, risk and fit, with a note to record rights for every route used.","caption":"自绘示意图：先看输入是什么，再决定用哪条歌声路线。","caption_en":"Original diagram: identify the input before choosing a voice-synthesis route.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：给一分钟短片补一批音效

一个一分钟短片需要脚步、开门、爆炸和房间底噪四类音效。每类写一句具体描述，各生成两条，按整体响度对齐后试听。脚步两条都可用；开门的一条尾音被切，铺在有画面延续的位置会听到断口，换另一条；爆炸可用；房间底噪循环时听到接缝，改从长素材中截取而非直接循环。四条素材各记录描述、套餐、生成日和授权状态，再导出进 DAW。

| 素材 | 描述要点 | 结果 | 判定 |
|---|---|---|---|
| 脚步 | 碎石路、匀速、由远及近 | 两条可用 | 留用 |
| 开门 | 木门、潮湿房间、缓慢 | 一条尾音截断 | 换另一条 |
| 爆炸 | 远处、低频为主、短混响 | 可用 | 留用 |
| 房间底噪 | 空房间、空调、低电平 | 循环有接缝 | 改截取 |

## 失败案例与排查

- 音乐超过十几秒开始重复，写主歌副歌也没结构：要求一分钟以上找出循环点，需要成段音乐就换 Stable Audio。
- 音效尾音被截、循环听到接缝：换一条生成，或把素材铺在不需要延续的位置，不靠淡入淡出硬补。
- 配音情绪与口型错位、长句停顿与画面错开：手动切分，或在写稿阶段缩短长句。
- 克隆声音未经授权：技术上做得出也不能用，这是条款问题；停用时记录并删除相关素材。
- 小语种与方言带口音、专业术语读错：把术语写成同音替代表，或改由母语者录制。
- 额度用尽请求被拒：批量任务预留余量，按字符与时长分别估算，不要只算成功请求。

## 练习与验收标准

选一条三十秒短片，写四类音效的具体描述，每类生成两条，按上面六步完成筛选与授权核对。交付八条原文件、一份描述与套餐记录、一张对照表和一段结论。验收标准是：描述含物件与动作；每条素材写明用途与是否循环；试听前已对齐整体响度；尾音与接缝逐条判断；克隆声音有同意范围与日期；计量余量写明估算方法；价格、商用范围与隐私状态写明核验日 2026-11-29，不作永久承诺。做到这些，你比较的是素材是否可用，而不是对服务名的印象。

## 版本、许可与替代

证据口径：本页的官方声明只取官方文档与产品页当前文字，编辑推断只给使用建议，不声称已对当前版本做实测；版本、价格、许可与隐私状态核验日 2026-11-29。平台许可不等于著作权，也不等于不侵权；生成音效能否作为音效库再分发，必须按订阅条款单独核对。替代：要成段音乐换 [Stable Audio](../model-stable-audio/)；要逐字控制唱法的人声换 [ACE Studio](../model-ace-studio/)；要按硬门比较路线见 [模型卡怎么读](../model-cards/)。本工具适合声音素材要快、要能批量的活。
:::

::: en
Generate a sound effect from one description: footsteps, a door, an explosion, room tone. It also dubs video into other languages and produces short musical beds from a brief. It is an API-shaped audio service where music is one item, not the main event. This page checks official documentation and terms, and never presents library playback as service output.

## Prerequisites and learning goals

You need to write a concrete object-plus-action description, hold an account that accepts text and a short reference clip, and know where the material will be used. By the end you should be able to write reusable effect descriptions; judge whether an effect drops straight onto a timeline; complete the consent check before cloning a voice; and recognise when a musical bed starts looping and switch tools.

## Position and capability boundary

[Official statement] The documentation lists generation from descriptions, dubbing with multilingual replacement, short musical beds and API calls; available voices, languages and effect categories follow the official pages. [Editorial inference] It suits filling effects into a short film, temp sound for a game, ad voiceover and automated batches; music stays at the level of short beds and is not a full arranging tool.

| Task | What to check in practice | When to change tools |
|---|---|---|
| Single effect | Whether object and action are specific, whether the tail is intact | You need a long loopable bed |
| Multilingual dub | Whether pauses align with picture | Lip sync must match every line |
| Short musical bed | Whether it repeats after a dozen seconds | You need a verse-chorus song |
| Batch API | Billing unit, headroom and concurrency | Quota runs out mid-delivery |

## Input and output

Input is text; dubbing and cloning need reference audio or a consented voice. Output is audio files, with effects and voice exportable separately and music usually without stems. Batch calls are metered by characters or duration. Questions to confirm include the commercial scope of your subscription, the consent and verification flow for cloned voices, whether generated effects may be redistributed as a library, and the official statement on training data. Pricing is by subscription and usage; figures and regional availability follow the official pages.

## Executable steps

1. Write the description: object plus action plus environment, such as a wooden door opening slowly in a damp room, not simply door sound.
2. Fix the use: state which timeline the asset enters, whether it loops and whether a third party receives it.
3. Generate two takes: run the same description twice and keep original files and plan records.
4. Audition: align integrated loudness, then check for a cut tail or a seam in ambience.
5. Clear rights: obtain explicit consent and verification before cloning, recording scope and date.
6. Keep headroom: estimate batch calls by characters and duration, and pause or top up before quota is exhausted.

## Diagram: three voice routes

```image
{"src":"assets/images/vocaloid-family-map.svg","alt":"语音驱动克隆、歌声库角色和通用文本到歌声三列分别比较输入、可控性、署名、风险与适用场景，底部提示混用路线也要分别记录授权。","alt_en":"Speech-driven cloning, voicebank characters and general text-to-singing are compared by input, control, credit, risk and fit, with a note to record rights for every route used.","caption":"自绘示意图：先看输入是什么，再决定用哪条歌声路线。","caption_en":"Original diagram: identify the input before choosing a voice-synthesis route.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: effects for a one-minute short film

A one-minute short film needs footsteps, a door, an explosion and room tone. Write one concrete description per category, generate two takes each, align by integrated loudness and audition. Both footstep takes work; one door take has a cut tail and would break on a continuing shot, so use the other; the explosion works; the room tone clicks when looped, so cut a longer passage instead of looping. Record description, plan, generation date and rights state for every asset before exporting into a DAW.

| Asset | Description focus | Result | Verdict |
|---|---|---|---|
| Footsteps | Gravel, steady pace, approaching | Both usable | Keep |
| Door | Wooden, damp room, slow | One tail cut | Use the other |
| Explosion | Distant, low-heavy, short reverb | Usable | Keep |
| Room tone | Empty room, air conditioning, low level | Loop seam | Cut a passage |

## Failure cases and troubleshooting

- Music repeats after a dozen seconds and verse-chorus prompts do not create structure: request over a minute to find the loop point, and switch to Stable Audio for longer music.
- Effect tails are cut and loops click: generate another take or place the asset where continuation is unnecessary; do not patch with fades.
- Dubbed emotion and lip sync drift, and long-line pauses miss the picture: cut manually or shorten lines at the script stage.
- A cloned voice lacks consent: technically possible is not usable; this is a terms question, so stop and remove related material.
- Minority languages and dialects carry accents and technical terms are misread: write a homophone substitute or use a native speaker.
- Quota rejection: leave headroom for batches, estimate by characters and duration separately, and do not count only successful calls.

## Exercise and acceptance criteria

Take a thirty-second short film, write concrete descriptions for four effect categories, generate two takes each, and complete filtering and consent checks through the six steps. Submit eight original files, a description and plan record, a comparison table and a conclusion. Pass when descriptions contain object and action; every asset states its use and loop status; loudness is aligned before listening; tails and seams are judged take by take; cloned voices carry consent scope and date; headroom estimation is written down; and price, commercial scope and privacy state carry the verification date 2026-11-28 with no permanent promise. Then you are judging whether an asset works, not the reputation of a service name.

## Version, licence and alternatives

Evidence key: official statements here are limited to current official documentation and product pages, editorial inferences are advice only, and no fresh hands-on test of the current version is claimed; price, licence and privacy states were verified on 2026-11-28. A platform licence is not copyright ownership and not a guarantee of non-infringement; redistribution of generated effects as a library must be checked against the subscription terms separately. Alternatives: [Stable Audio](../model-stable-audio/) for longer music; [ACE Studio](../model-ace-studio/) for syllable-level vocal control; and [how to read a model card](../model-cards/) for a gate-based route comparison. This tool fits work where sound assets must be fast and batchable.
:::
