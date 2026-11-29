---
id: "tool-ai-mastering"
site: "ai"
cat: "J"
title: "自动母带服务"
title_en: "Automated Mastering Services"
summary: "上传混音换一版可发布的母带，快而稳，但混音里的问题它救不了。"
summary_en: "Upload a mix and get a releasable master: fast and consistent, but it cannot rescue a mix."
level: "core"
tags: ["母带", "响度", "交付", "服务"]
tags_en: ["mastering", "loudness", "delivery", "service"]
alias: ["AI 母带", "在线母带"]
order: 5
links: ["[[glossary:mastering]]", "[[glossary:lufs]]", "[[glossary:limiter]]"]
tool_kind: "service"
tool_vendor: "在线母带服务商"
tool_form: "服务"
tool_platforms: ["macOS", "Windows"]
tool_price: "按量"
tool_jobs: ["母带", "交付"]
tool_verified: "2026-11-29"
instances: []
sources:
  - https://www.izotope.com/community/blog/how-to-use-master-assistant-in-ozone
  - https://www.itu.int/rec/R-REC-BS.1770-5-202311-I/
updated: "2026-11-28"
example_mode: "references"
example_basis: "自动母带需检查具体服务的处理范围，再测量同一混音处理后的响度与真峰值；普通曲目播放不能证明助手改善了该混音或满足目标交付标准。"
---

::: zh
自动母带服务把一版混音变成可上传的母带：响度对齐平台习惯、整体音色更紧、峰值不越界。本页不把普通曲目播放当作证据，而是用服务文档、响度测量步骤与自绘决策图来判断它是否适合某版混音。

## 问题与适用边界
它能一次生成多个版本，分别给流媒体、Club 或视频平台；能按参考曲匹配音色，让一张 EP 里的几首歌听起来像同一批作品；能给播客、有声书或短视频做统一响度；也能在正式母带前做一版便宜的试听。平台播放时还会再做一次响度归一，把响度推到极限并不等于在平台上更响。

| 场景 | 适合度 | 需要额外核对 |
|---|---|---|
| 单曲流媒体发行 | 高 | 目标响度与真峰值 |
| 多曲 EP 统一音色 | 中 | 参考曲与曲间一致性 |
| 古典／动态大作品 | 低 | 弱段被抬起后的呼吸感 |
| 播客／有声书 | 高 | 语音频段与噪声底 |
| 需要 DDP 或分轨母带 | 视服务 | 交付项是否包含 |

## 读者前提与学习目标
前提：你有一版已定稿的混音、能测量 LUFS 与真峰值的仪表，以及一份平台交付规格。学完后你应能记录目标响度与容差；用参考曲而不是强度滑杆判断方向；在限幅后检查瞬态与低频；决定哪些作品可以全自动、哪些必须人工复核。测量方法以 ITU-R BS.1770 为准，具体服务的功能与价格以核验日文档为准，不写永久承诺。

## 可执行步骤
1. 冻结混音：先修好混音，母带阶段不重排声部。
2. 读条款：确认上传留存、商用范围、输出格式、是否含 DDP、ISRC 与分轨母带。
3. 测输入：记录混音的 LUFS、真峰值与频段问题。
4. 选目标：按平台规格设响度与真峰值上限，不用越响越好的直觉。
5. 出版本：生成流媒体、Club、视频等版本，各留一份。
6. 对照：用参考曲做盲听 A/B，检查瞬态、低频抽吸与齿音。
7. 复核：动态大的作品交给母带师复核，再导出交付。

## 图示：按任务找工具

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例
一张六首歌的 EP，先把六条混音统一到 -14 LUFS、真峰值 -1 dBTP；自动服务给出六版母带后，盲听发现两首民乐的弱段被抬起、呼吸感丢失，于是这两首改成人工复核版。流媒体版本与 Club 版本分别导出，DDP 由服务生成后核对 ISRC 写入。

## 失败案例与排查
- 低频糊、人声被埋：回到混音修，母带只能掩盖不能重排。
- 动态被压平、弱段变吵：换更保守的目标或转人工。
- 限幅后瞬态发硬、低频抽吸：降低强度，重点检查鼓组。
- 平台播放反而不响：平台会再做归一，不必推到极限。
- 发行缺 DDP 或 ISRC：下单前核对服务交付项。
- 上传素材离开本机：条款、留存与商用范围按核验日核对，不写永久承诺。

## 练习与验收标准
选一首你自己的混音，做一次自动母带并交付输入测量表、输出测量表、盲听记录与交付清单。验收标准是：混音已定稿；目标响度与真峰值写明；有参考曲对照；限幅后瞬态与低频已检查；交付项按平台规格齐全；动态作品已转人工复核。方法见 [盲听测试](../blind-listening-tests/) 与 [调用成本与配额](../ai-api-cost-map/)。
:::

::: en
An automated mastering service turns a mix into an uploadable master: loudness aligned with platform habit, tighter tone and contained peaks. This page does not treat ordinary playback as evidence; it relies on service documentation, loudness-measurement steps and an original decision diagram to judge whether the service fits a given mix.

## Problem and fit
It can produce several versions at once for streaming, club or video; match a reference so tracks on one EP sound like the same body of work; unify loudness for podcasts, audiobooks or short video; and provide a cheap preview before real mastering. Platforms apply their own loudness normalisation on playback, so pushing level to the ceiling does not make a track louder there.

| Scenario | Fit | Extra check |
|---|---|---|
| Single for streaming | High | Target loudness and true peak |
| Multi-track EP consistency | Medium | Reference and inter-track consistency |
| Classical or wide-dynamics work | Low | Breathing after quiet passages are lifted |
| Podcast or audiobook | High | Speech band and noise floor |
| DDP or stem masters needed | Service dependent | Whether deliverables are included |

## Prerequisites and learning goals
You need a finished mix, a meter that reports LUFS and true peak, and a platform delivery spec. By the end you should be able to record the target loudness and tolerance; judge direction with a reference rather than an intensity slider; inspect transients and low end after limiting; and decide which work can go fully automatic and which needs an engineer. Measurement follows ITU-R BS.1770; service features and prices follow documentation on the verification date, with no permanent promise.

## Executable steps
1. Freeze the mix: repair it first; mastering cannot rearrange parts.
2. Read the terms: check upload retention, commercial scope, output format and whether DDP, ISRC and stem masters are included.
3. Measure the input: record LUFS, true peak and frequency-band problems.
4. Set the target: choose loudness and true-peak ceiling from the platform spec, not from a louder-is-better instinct.
5. Render versions: make streaming, club and video versions and keep each one.
6. Compare: run a blind A/B against a reference, checking transients, low-frequency pumping and sibilance.
7. Review: send wide-dynamics work to an engineer before delivery.

## Diagram: locate the task before comparing tools

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case
For a six-track EP, the six mixes are first brought to -14 LUFS and -1 dBTP. After the service returns six masters, blind listening finds two folk pieces whose quiet passages were lifted and lost their breathing; those two are sent for human review. Streaming and club versions are exported separately, and the DDP generated by the service is checked for ISRC writing.

## Failure cases and troubleshooting
- Muddy lows or a buried vocal: fix the mix; mastering only masks.
- Dynamics flattened and quiet parts noisy: use a more conservative target or switch to human review.
- Hardened transients or low-frequency pumping after limiting: reduce intensity and inspect the drums.
- Quiet playback on the platform: the platform normalises again, so there is no need to hit the ceiling.
- Missing DDP or ISRC: check the service deliverables before ordering.
- Uploaded material leaves your machine: read retention and commercial terms on the verification date and make no permanent promise.

## Exercise and acceptance criteria
Take one of your mixes, run an automatic master and submit an input measurement sheet, an output measurement sheet, a blind-listening record and a delivery checklist. Pass when the mix is final, loudness and true-peak targets are written down, a reference comparison exists, transients and low end were checked after limiting, deliverables match the platform spec, and wide-dynamics work was sent for human review. See [blind listening tests](../blind-listening-tests/) and [API cost and quotas](../ai-api-cost-map/).
:::
