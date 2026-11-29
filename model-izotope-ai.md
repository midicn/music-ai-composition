---
id: "model-izotope-ai"
site: "ai"
cat: "I"
title: "iZotope 的 AI 助手"
title_en: "iZotope Assistants"
summary: "修复、混音与母带里的助手，把判断变成可修改的建议。"
summary_en: "Assistants inside repair, mixing and mastering that turn judgement into suggestions you can edit."
level: "core"
tags: ["模型档案", "修复", "母带", "混音", "插件"]
tags_en: ["model profile", "restoration", "mastering", "mixing", "plugin"]
alias: ["iZotope", "RX", "Ozone", "Neutron", "母带助手", "Music Rebalance"]
order: 13
model_vendor: "iZotope"
model_form: "插件"
model_input: ["音频", "分轨"]
model_output: ["音频", "母带", "分轨"]
model_licence: "买断或订阅、机器授权与离线激活、EULA 对产出的权利主张需自行核对，助手不会替你做法律判断"
model_verified: "2026-11-28"
links: ["[[glossary:mastering]]", "[[glossary:noise-floor]]", "[[glossary:limiter]]"]
instances: []
sources:
  - https://www.izotope.com/en/products/ozone
  - https://www.izotope.com/en/products/rx
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页介绍 iZotope 修复与母带助手，证据来自官方产品说明、手册与可复算的处理前后核对；普通 MIDI 没有降噪或母带前后版本，不能当作助手效果测评，故用流程图与清单而非曲目试听。"
---

::: zh
修一段底噪明显的老录音：去嗡声、去咔嗒、去混响、用频谱笔刷补掉一声咳嗽；把人声、贝斯、鼓与其他从成品里重新配比；给混音一条平衡建议当作起点；给母带一条参考曲线与响度目标；批量处理一季播客或一张专辑。本页核对官方功能说明与处理前后流程，不用现成 MIDI 冒充处理样本。

## 读者前提与学习目标

前提：你能把音频导入 DAW，知道噪声、母带和分轨各指什么，并且能保存处理前的原文件。学完你应能做到四件事：区分修复、再平衡与母带三类任务；按先修源头再做母带排序；逐项核对助手建议而不是整段接受；在交付前完成授权与离线激活验证。

## 定位与能力边界

【官方声明】官方产品说明与手册列出修复模块、混音与母带助手、再平衡以及本机处理能力。【编辑推断】助手的作用是给起点，不是替你判断；它听不出总线处理、侧链与编曲意图，对复杂工程给的建议常常不适用。本地处理意味着素材不上传，保密项目不必走云端，但助手也不会替你做法律判断。

| 任务 | 助手给什么 | 必须人工核对什么 |
|---|---|---|
| 修复老录音 | 去嗡、去咔嗒、去混响的参数 | 瞬态是否被抹平 |
| 再平衡 | 人声、贝斯、鼓的配比建议 | 分轨质量能否交付 |
| 母带 | 参考曲线与响度目标 | 动态是否被压平 |
| 批量播客 | 一致的处理链 | 每集素材差异 |

## 输入与产出

输入是音频或分轨，插件跑在 DAW 里，独立应用可以不进 DAW 直接处理文件。输出是处理后的音频、母带文件，或再平衡后的一组分轨。助手给的是参数与曲线，全部可以手改，也可以整段关掉。要确认的问题包括：买断版与订阅版的差别、升级是否另付费、一台机器能装几份、可否离线激活、EULA 对处理后的产出有没有额外主张、把结果交给客户是否受限。价格是买断加升级计划或订阅，套装覆盖多个模块，地区与教育折扣以官方页面为准。

## 可执行步骤

1. 备份原件：处理前另存原文件与工程副本，确认可回到未处理状态。
2. 定位问题：先 Solo 逐轨听，标出嗡声、咔嗒、咳嗽与过强的混响各自的位置。
3. 修源头：用频谱笔刷处理个别噪声事件，整段降噪放到最后，别先抹掉空间。
4. 做再平衡：把助手建议当起点，逐轨试听串音与分轨质量，不接受就手改或换专用分离模型。
5. 做母带：对齐参考与整体响度，对比处理前后的动态，鼓的冲击若消失就退回上一步。
6. 交付复核：合奏、单声道、不同播放系统与文件规格逐项听，并验证激活与授权状态。

## 图示：分轨混音检查流程

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：修一段两分钟老录音

一段两分钟老录音有五十赫兹嗡声、两处咳嗽和过量房间混响。先备份原文件；Solo 人声轨定位咳嗽，用频谱笔刷分别补掉两处，不用整段降噪；对嗡声用窄带处理，保留低频音乐内容；去混响只做一半，留下必要的空间感；再做整体平衡，最后给一条保守的母带曲线。处理前后按整体响度对齐后逐段复听，钢琴起音没有被抹平才交付。共记录五次处理决定与对应参数，便于回到任一步。

| 步骤 | 处理 | 核对结果 | 判定 |
|---|---|---|---|
| 备份 | 保留原文件与工程副本 | 可回退 | 通过 |
| 咳嗽 | 频谱笔刷处理两处 | 无残留杂音 | 通过 |
| 嗡声 | 五十赫兹窄带处理 | 低频音乐仍在 | 通过 |
| 去混响 | 只做一半 | 起音未变软 | 通过 |
| 母带 | 保守曲线与响度目标 | 动态未压平 | 通过 |

## 失败案例与排查

- 母带助手偏亮偏压，直接接受建议把动态压平：退回上一步，手动回调压缩与限制量，鼓的冲击优先保住。
- 去混响抹掉空间的同时抹掉瞬态，钢琴与鼓起音变软：减量处理或分频段处理，保留必要尾巴。
- 再平衡分轨质量不如专用分离模型：把它当配比参考，不当分轨工具；需要可交付分轨就换 [Demucs 系分轨模型](../model-demucs/) 加手动链。
- 助手对复杂工程建议不适用：人工核对总线处理、侧链与编曲意图，助手只给起点。
- 换机、离线现场或团队协作卡在激活：出发前在目标机器上试一遍离线激活，并记录授权状态。
- 不会听的人被建议带着走：先做处理前后盲听对照，方法见 [盲听测试](../blind-listening-tests/)。

## 练习与验收标准

选一段一分钟含噪声的录音，按上面六步完成修复、再平衡与母带，并做一次激活验证。交付原文件备份、五次以上的处理记录、一张处理前后对照表和一段结论。验收标准是：原文件可回退；个别噪声事件用笔刷而非整段降噪；去混响后瞬态仍在；母带前后动态有对比记录；合奏、单声道与文件规格已复核；授权与离线激活写明核验日 2026-11-29，不作永久承诺。做到这些，助手才是起点而不是替你做决定的人。

## 版本、许可与替代

证据口径：官方声明只取当前产品说明与手册，编辑推断只给使用建议，本页不声称已对当前版本做实测；价格、许可与隐私状态核验日 2026-11-29。买断加升级计划或订阅、机器授权与离线激活、EULA 对产出的主张都要自行核对；平台许可不等于著作权，也不等于不侵权，助手不会替你做法律判断。替代：只做语音清理换 Adobe Enhance；更细的频谱手术换 SpectraLayers；要开源、批量、可脚本化换 [Demucs 系分轨模型](../model-demucs/) 加手动处理链。相关流程见 [母带处理](../mastering-ai-generated/)。
:::

::: en
Repair an old recording with audible noise: hum, clicks, reverb, or a cough removed with a spectral brush; rebalance vocals, bass, drums and other parts from a finished mix; get a starting balance for a mix; get a reference curve and loudness target for a master; batch a season of podcasts or a whole album. This page checks official feature descriptions and before-and-after workflows, and never presents MIDI as a processed sample.

## Prerequisites and learning goals

You need to import audio into a DAW, know what noise, mastering and stems mean, and be able to keep the pre-processed original. By the end you should be able to separate repair, rebalance and mastering tasks; order work as source repair before mastering; check assistant suggestions item by item instead of accepting the whole chain; and verify licensing and offline activation before delivery.

## Position and capability boundary

[Official statement] Official product pages and manuals list restoration modules, mixing and mastering assistants, rebalancing and local processing. [Editorial inference] An assistant offers a starting point, not judgement; it cannot hear bus processing, sidechains or arrangement intent, so advice on complex sessions often misses. Local processing keeps material off the network, which suits confidential work, but the assistant does not make legal judgements for you.

| Task | What the assistant gives | What you must check |
|---|---|---|
| Restore old recording | Hum, click and de-reverb settings | Whether transients were flattened |
| Rebalance | Vocal, bass and drum ratios | Whether stem quality can be delivered |
| Mastering | Reference curve and loudness target | Whether dynamics were squashed |
| Batch podcasts | A consistent processing chain | Differences between episodes |

## Input and output

You input audio or stems, running as a plug-in inside a DAW, or as a standalone application on files without a DAW. The output is processed audio, a master file, or a set of rebalanced stems. Assistants produce parameters and curves that can all be edited by hand or switched off. Questions to check include perpetual versus subscription licences, whether upgrades are charged separately, how many machines are covered, whether offline activation is possible, whether the EULA claims anything over processed output, and whether delivery to clients is limited. Pricing is a purchase plus an upgrade plan or a subscription, with bundles covering several modules; regional and educational pricing follows the official pages.

## Executable steps

1. Back up the original: save the source file and a session copy so you can return to the untreated state.
2. Locate the problem: solo each track and mark hum, clicks, coughs and excessive room reverb with time positions.
3. Repair the source: use the spectral brush on individual events and leave broadband denoising to last, without wiping space first.
4. Rebalance: treat the suggestion as a starting point, audition bleed and stem quality track by track, and edit or switch to a dedicated separator if needed.
5. Master: match the reference and integrated loudness, compare dynamics before and after, and step back if drum impact disappears.
6. Verify delivery: check ensemble, mono, playback systems and file specs, and confirm activation and licence state.

## Diagram: stem mixing check flow

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: restoring a two-minute old recording

A two-minute old recording has fifty-hertz hum, two coughs and too much room reverb. Back up the original; solo the vocal track and brush out the two coughs individually rather than denoising the whole file; treat the hum with a narrow band while keeping musical low end; cut de-reverb by half to preserve necessary space; then balance and apply a conservative master curve. Align before and after by integrated loudness and review section by section, delivering only when piano attacks are still intact. Record five processing decisions with their parameters so any step can be revisited.

| Step | Processing | Check | Verdict |
|---|---|---|---|
| Backup | Keep original file and session copy | Reversible | Pass |
| Coughs | Brush two events | No residue | Pass |
| Hum | Fifty-hertz narrow band | Musical low end kept | Pass |
| De-reverb | Half amount | Attacks intact | Pass |
| Master | Conservative curve and target | Dynamics intact | Pass |

## Failure cases and troubleshooting

- Master suggestions lean bright and compressed, flattening dynamics: step back and pull back compression and limiting manually, preserving drum impact first.
- De-reverb removes transients with the space, softening piano and drum attacks: process less or by frequency band and keep necessary tails.
- Rebalance stem quality is below dedicated separators: use it as a ratio reference, not a stem tool; for deliverable stems switch to [Demucs separation models](../model-demucs/) plus a manual chain.
- Advice misses complex sessions: check bus processing, sidechains and arrangement intent by hand; the assistant only gives a start.
- Activation stalls on a new machine, an offline show or team work: test offline activation on the target machine before travelling and record licence state.
- A listener without training is led by suggestions: run a blind before-and-after check as in [blind listening tests](../blind-listening-tests/).

## Exercise and acceptance criteria

Take a one-minute noisy recording and complete repair, rebalance and mastering through the six steps, plus one activation check. Submit the original backup, at least five processing records, a before-and-after table and a conclusion. Pass when the original is reversible; individual events were brushed rather than broadly denoised; transients survive de-reverb; dynamics are documented before and after mastering; ensemble, mono and file specs were checked; and licence and offline activation carry the verification date 2026-11-28 with no permanent promise. Then the assistant is a starting point rather than a decision maker.

## Version, licence and alternatives

Evidence key: official statements here are limited to current product pages and manuals, editorial inferences are advice only, and no fresh hands-on test of the current version is claimed; price, licence and privacy states were verified on 2026-11-28. Purchase plus upgrade plan or subscription, machine licensing and offline activation, and any EULA claim over output must all be checked yourself; a platform licence is not copyright ownership and not a guarantee of non-infringement, and the assistant will not make that legal judgement. Alternatives: Adobe Enhance for speech cleanup only; SpectraLayers for finer spectral surgery; [Demucs separation models](../model-demucs/) plus a manual chain for open, batchable, scriptable work. Related workflow: [AI mastering](../mastering-ai-generated/).
:::
