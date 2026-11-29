---
id: "model-musicgen"
site: "ai"
cat: "I"
title: "MusicGen"
title_en: "MusicGen"
summary: "可本地运行的音乐生成模型；旋律条件需选对应检查点，官方权重为非商业许可。"
summary_en: "Locally runnable music generation; melody conditioning requires a supported checkpoint and official weights carry a non-commercial licence."
level: "core"
tags: ["模型档案", "开放权重", "本地部署", "旋律条件"]
tags_en: ["model profile", "open weights", "local deployment", "melody conditioning"]
alias: ["MusicGen", "Meta MusicGen", "音乐生成模型"]
order: 4
model_vendor: "Meta"
model_form: "本地模型"
model_form_en: "Local model"
model_input: ["文本", "音频提示", "melody版本的旋律条件"]
model_input_en: ["Text", "Audio prompts", "Melody conditioning for the melody variant"]
model_output: ["音频"]
model_output_en: ["Audio"]
model_licence: "AudioCraft 代码为 MIT；官方 MusicGen 权重为 CC BY-NC 4.0，衍生权重另查"
model_licence_en: "AudioCraft code is MIT; official MusicGen weights are CC BY-NC 4.0; check derivatives separately"
model_verified: "2026-11-29"
links: ["[[glossary:melody]]", "[[glossary:midi-protocol]]", "[[instrument:piano]]"]
instances: ["mutopia-000059", "abcmisc-001329", "groove-000002", "oga-000005"]
sources: ["https://github.com/facebookresearch/audiocraft", "https://github.com/facebookresearch/audiocraft/blob/main/docs/MUSICGEN.md", "https://github.com/facebookresearch/audiocraft/blob/main/model_cards/MUSICGEN_MODEL_CARD.md", "https://github.com/facebookresearch/audiocraft/blob/main/LICENSE_weights", "https://github.com/facebookresearch/audiocraft/blob/main/CHANGELOG.md", "https://github.com/facebookresearch/audiocraft/blob/main/docs/MUSICGEN_STYLE.md", "https://github.com/facebookresearch/audiocraft/blob/main/model_cards/MUSICGEN_STYLE_MODEL_CARD.md", "2026-11-28 核对 Meta AudioCraft 官方文档、模型卡、权重许可与更新记录；未执行模型推理、微调、商用授权或音质实测，练习为复现协议。"]
updated: "2026-11-28"
---

::: zh
## 定位与核验边界

MusicGen 是 Meta FAIR 发布的音乐生成模型家族，不是一键出完整歌曲的平台。它把文本或旋律转成音频，适合本地器乐素材、编曲比较和生成研究；不输出可编辑 MIDI、分轨或可唱的歌词。

**核验日：2026-11-29。**规格、检查点、硬件建议和限制依据 Meta AudioCraft 官方文档与模型卡。本次未下载权重、运行推理、微调或判断商用授权，不报告音质、速度、显存实测值。练习是复现协议，不是已完成的测试；许可说明不构成法律意见。

```image
{"src":"assets/images/api-local-pipeline.svg","alt":"MusicGen 文本或旋律条件进入本地推理节点，经过候选导出、试听筛选和版本缓存，输出音频；本地控制面记录检查点、种子、依赖与许可证据。","alt_en":"MusicGen text or melody conditions enter a local inference node, then candidate export, listening review and versioned caching produce audio; the local control plane records checkpoint, seed, dependencies and licence evidence.","caption":"自绘示意图：本地推理减少素材出机，但不自动解决权重许可、输入权利或输出交付问题。","caption_en":"Original diagram: local inference reduces off-machine transfers but does not resolve weight licensing, input rights or output delivery by itself.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 家族与检查点

MusicGen v1 由 EnCodec 音频编码器、Transformer 自回归语言模型和条件模块组成。官方文档说明，基础模型在 32 kHz EnCodec 表示上训练，使用 4 个码本、每秒 50 帧；规模分为 300M、1.5B、3.3B。码本与帧率不是可自行替换的音质承诺。

| 检查点族 | 条件 | 规模与声道 |
|---|---|---|
| `musicgen-small` / `medium` / `large` | 文本到音乐 | 300M / 1.5B / 3.3B，单声道 |
| `musicgen-melody` / `musicgen-melody-large` | 文本，或文本加旋律 | 1.5B / 3.3B，单声道 |
| `musicgen-stereo-small` / `medium` / `large` | 文本到音乐 | 对应三档规模，立体声 |
| `musicgen-stereo-melody` / `musicgen-stereo-melody-large` | 文本，或文本加旋律 | 1.5B / 3.3B，立体声 |

`facebook/` 是官方仓库命名空间，不是 API 服务商。立体声模型从单声道模型微调 20 万次更新；模型卡称训练数据、能力与限制共享。立体声不意味着分轨控制。

## 文本、旋律与音频提示

文本描述是基础条件。模型卡说明训练使用英语描述，其他语言不会同样可靠。提示写清用途、乐器、节奏、情绪、织体和排除项；一次只改一个变量。描述在世艺人的可识别声音或风格，不会由模型许可变成授权。

旋律条件必须使用 `melody` 检查点。AudioCraft 示例通过 `generate_with_chroma` 接收音频，结合旋律特征与文本；相关流程使用 Demucs 等组件处理条件音频。它不逐音符锁定和声、速度或配器，也不能假定直接上传 MIDI。

音频续写与旋律条件不是同一任务：前者沿用音频片段，后者用旋律特征引导新音乐。不要把风格迁移、旋律条件、续写混成一个控制。输入歌曲、采样或客户音频前，确认复制、处理、训练与交付权利。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["G4","A4","B4","D5","B4","A4","G4","E4"],"label":"单线条旋律条件参照","label_en":"Single-line melody-conditioning reference","hint":"听音高轮廓与句读；这是概念参照，没有把音频送入 MusicGen，也不验证旋律 adherence。","hint_en":"Hear the pitch contour and phrasing. This is a conceptual reference; no audio was submitted to MusicGen and it does not test melody adherence."}
```

## 输出、格式与时长

输出是生成音频，不是原始乐器或可修改总谱。模型卡写明公开模型不能生成逼真人声，训练数据经过人声去除。类人声结果也不是可靠歌词、同意或声音授权。

时长由生成参数控制，官方示例设置 8 秒；更新记录提供扩展生成机制。MusicGen v1 文档没有给所有检查点统一的“最长可交付秒数”，不要把演示时长写成家族硬上限。内部可用 8—30 秒片段试验，这是编辑建议。更长素材需续写、分段或拼接，并检查速度、调性、能量与接缝。

导出记录实际采样率、声道、位深和编码。32 kHz 表示不等于自动交付 32 kHz WAV；官方响度归一化也不是母带服务，仍需检查峰值、削波、尾音和项目响度。

## 硬件、安装与本地部署

官方推理要求 GPU；medium 约 1.5B 参数，建议至少 16 GB 显存。较小 GPU 可试短序列或 small，但官方没有各规模最低显存表。速度、并发和长片段占用必须实测，不能由参数量推算。

当前 README 列出 Python 3.9、PyTorch 2.1.0，并建议 ffmpeg；这是文档快照。安装前锁定 AudioCraft、Torch、驱动、Transformers 和权重 revision，先跑最短推理，再增加时长与批量。

部署需准备缓存、磁盘、依赖锁文件、离线包和回退环境。melody 可能额外加载 Demucs，单独记录缓存。共享工作站仍要管权限、日志和备份；本地推理不表示机密数据已匿名化。

## 代码许可与权重许可

AudioCraft 仓库代码采用 MIT；官方 MusicGen 权重采用 **CC BY-NC 4.0**。两套许可不能互相替代：MIT 允许的代码使用，不会把权重变成可无条件商用；能下载或离线运行，也不增加商业权利。第三方依赖、EnCodec 组件和自行训练的权重仍按各自文件核对。

CC BY-NC 4.0 的 NonCommercial 指不主要旨在或指向商业利益、金钱补偿。分享许可材料或其修改版时，需要保留署名、许可链接、免责声明提示，并注明修改；不得暗示 Meta 背书。该许可不授予专利、商标或声音肖像权，也不保证输出不侵权。

模型卡把主要用途定位为研究与理解生成能力，并提醒下游应用需进一步评估和缓解风险。内部研究、学习与非商业实验也应遵守署名和再分发条件；商业项目不能仅凭“代码开源”放行。

## 商用边界与版本差异

客户广告、付费发行、商业游戏、订阅服务和付费素材库都需优先审查权利。未取得单独商业许可或可靠法律意见前，不应把官方非商业权重用于商业交付。微调、LoRA 或新封装不会清除非商业限制；衍生检查点记录基础权重、数据、修改和许可。

MusicGen、MusicGen-Style、JASCO 和 AudioGen 同属 AudioCraft，但不是同一模型。MusicGen-Style 另有 1.5B 检查点，以数秒音频作风格条件，须单独读其文档；普通 MusicGen 不都支持。它同样标注代码 MIT、权重 CC BY-NC 4.0。

版本分开记：AudioCraft 1.1.0 改用 ffmpeg 读写音频，有可能要求重训的不兼容修正；1.2.0 加入立体声模型并改变压缩模型状态的加载。模型、检查点和代码版本是三件事，升级后做回归。

## API、托管与本地流水线

这里的“API”首先是 Python 库接口，不是 Meta 提供可按量付费的托管音乐服务。官方文档给出 AudioCraft 用法，也列出 Transformers 集成路线；不同实现的类名、参数与权重格式不能混抄。第三方托管平台可以使用相同名称的模型，但计费、留存、训练、商用和输出条款独立，必须另查。

本地流水线可写成：校验输入权利与格式 → 固定检查点及 revision → 设置时长、种子和采样参数 → 批量生成 → 导出候选 → 人工试听 → 保存入选音频及记录。缓存键至少包含模型、输入摘要、参数和环境版本；失败文件也要保留原因，避免下次重复踩坑。

涉及客户未发布音频时，本地路线通常更容易限制素材去向，但仍需检查共享盘、远程支持和备份。若使用托管推理，先确认输入是否留存、是否用于训练、处理地区、删除时限和商用授权。调用成功、文件可下载、允许商用仍是三个独立结论。

## 失败案例与诊断

官方模型卡列出的限制包括：不能生成逼真人声，英语描述优于其他语言，不同音乐风格与文化表现不均，有时会把结尾塌陷为静音，提示工程也可能必要。这些是官方披露的模型边界，不是本次听测结论。

教学案例可按症状处理：**结尾过早**，先保留失败样本，缩短时长并比较多个种子，再决定拼接；**旋律不像输入**，先确认选的是 melody 检查点、条件音频是否干净，再检查旋律在混音中是否被遮蔽；**配器拥挤**，减少同时出现的声部和形容词，不先加母带处理；**节奏漂移**，在 DAW 测实际速度与重拍，再切片或重做；**商业项目才想到许可**，立即停止交付，换用权利清楚的路线。每次只改一项，并记录改动前后结果。

## 替代品怎么选

| 需求 | 可比较路线 | 选择依据 |
|---|---|---|
| 本地文本或旋律生成、允许非商业研究 | MusicGen | 条件类型、检查点与 CC BY-NC 边界 |
| 本地短音频、音效与循环 | Stable Audio Open | 当前版本时长、输入方式与社区许可 |
| 完整歌曲、人声与结构化候选 | Suno、Udio 等平台 | 当前套餐、下载、分轨和商用条款 |
| 精确音符、速度、和声与可编辑工程 | DAW、MIDI 工具、真人演奏 | 符号级控制与修改成本 |
| 本地整歌或歌声研究 | YuE、DiffSinger 等 | 各自权重许可、硬件、标注与同意要求 |

替代不是按“谁音质最好”排名。先排除许可、隐私或交付形式不满足的路线，再比较控制、返工和总成本。对需要精确事件同步的影视或游戏资产，预渲染后人工编辑通常比现场整段生成更可控。

## 复现记录

每次运行保存：项目与候选 ID、日期、代码提交或包版本、完整检查点名与权重哈希或 revision、Python/Torch/驱动/Transformers 版本、硬件、精度、输入文件哈希、文本提示、旋律或音频提示、时长、批量、种子、采样参数、CFG、实际导出规格和人工修改。melody 条件另存原始条件音频、预处理方式与 Demucs 版本。

种子只是随机过程的一部分；跨硬件、精度或依赖版本不承诺逐位相同。可复现的目标是让另一人在相同环境重跑并解释差异，不是只记住一个数字。将成功与失败候选一并归档，并链接[可复现](../reproducibility/)、[版本管理](../versioning-ai-projects/)与[生成结果评估](../evaluation-rubric/)。

## 完整练习

**任务：**用非商业教学素材比较文本生成与旋律条件，不发布、不商用。

1. 建立 `MUSICGEN-EX-20261128`，记录权重许可、代码版本、硬件与依赖；先完成 8 秒冒烟测试。
2. 固定英文提示：“gentle solo piano and warm string pad, slow tempo, spacious, instrumental”，分别用可取得的 `musicgen-small` 与 `musicgen-melody` 各生成两组，记录种子与参数。若只有 melody 检查点，则保持模型不变，只比较有、无旋律条件。
3. 用自有无权利争议的短旋律制作条件音频，保留原文件与处理记录；各生成四个 8 秒候选，不把次数当作质量结论。
4. 完整试听，按文本相关性、旋律可辨识度、结构、结尾和伪影分别记录；至少一次盲听，匹配电平，不用总分掩盖失败维度。
5. 选一个候选导入 DAW，检查实际速度、调性、峰值、尾音与单声道；尝试 30 秒拼接，记录每个接缝的处理。
6. 归档原始 WAV、DAW 工程、输入、参数、评分和失败样本；在冻结环境重跑一次，比较差异来源。

验收标准是记录完整、候选可对应、失败可解释、工程可重新打开、权利用途不越界。未运行的步骤写“未执行”，不把文档能力冒充实测结果。
:::

::: en
## Scope and verification boundary

MusicGen is a music-generation model family from Meta FAIR, not a one-click finished-song platform. It turns text or melody into audio, making it useful for local instrumental sketches, arrangement comparisons and controllable-generation research. It does not return editable MIDI, a stem project or reliably singable lyrics; those remain human production tasks.

**Verified on 2026-11-28.** Specifications, checkpoints, hardware guidance and limitations come from Meta AudioCraft's official documentation and model card; deployment steps are editorial synthesis. No weights were downloaded, inference or fine-tuning run, and no commercial legal opinion or audio-quality test performed. The exercise is a reproducibility protocol, not a completed test. Licensing notes are not legal advice.

```image
{"src":"assets/images/api-local-pipeline.svg","alt":"MusicGen 文本或旋律条件进入本地推理节点，经过候选导出、试听筛选和版本缓存，输出音频；本地控制面记录检查点、种子、依赖与许可证据。","alt_en":"MusicGen text or melody conditions enter a local inference node, then candidate export, listening review and versioned caching produce audio; the local control plane records checkpoint, seed, dependencies and licence evidence.","caption":"自绘示意图：本地推理减少素材出机，但不自动解决权重许可、输入权利或输出交付问题。","caption_en":"Original diagram: local inference reduces off-machine transfers but does not resolve weight licensing, input rights or output delivery by itself.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Family and checkpoints

MusicGen v1 combines an EnCodec audio tokenizer, an autoregressive Transformer language model and conditioning components. The official documentation describes a 32 kHz EnCodec representation with four codebooks sampled at 50 frames per second, in 300M, 1.5B and 3.3B parameter sizes. Codebooks and frame rate are architecture facts, not interchangeable quality controls.

| Checkpoint family | Conditioning | Size and channels |
|---|---|---|
| `musicgen-small` / `medium` / `large` | Text to music | 300M / 1.5B / 3.3B, mono |
| `musicgen-melody` / `musicgen-melody-large` | Text, or text plus melody | 1.5B / 3.3B, mono |
| `musicgen-stereo-small` / `medium` / `large` | Text to music | Matching three sizes, stereo |
| `musicgen-stereo-melody` / `musicgen-stereo-melody-large` | Text, or text plus melody | 1.5B / 3.3B, stereo |

The `facebook/` prefix is the official repository namespace, not an API provider. Stereo models were fine-tuned from mono models for 200,000 updates; the model card says training data, capabilities and limitations are shared with the base models. Stereo describes the output format, not independent stem control.

## Text, melody and audio prompts

Text is the base condition. The model card says training descriptions were English and other languages will not perform as well. Specify purpose, instruments, rhythm, mood, texture and exclusions; change one variable at a time. Naming an identifiable living artist does not turn their voice or style into licensed material.

Melody conditioning requires a `melody` checkpoint. The AudioCraft example uses `generate_with_chroma` to receive audio and combine extracted melodic features with text; the associated pipeline uses components such as Demucs. It guides generation through extracted melody information rather than locking every note, chord, tempo or instrument. Do not assume direct MIDI upload is a universal input.

Audio continuation also exists, but it is a different task: it extends an existing audio excerpt rather than guiding new music with melody features. Whole-song style transfer, melody conditioning and continuation should not be collapsed into one control. Clear copying, processing, training and delivery rights before submitting songs, samples or client audio.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["G4","A4","B4","D5","B4","A4","G4","E4"],"label":"单线条旋律条件参照","label_en":"Single-line melody-conditioning reference","hint":"听音高轮廓与句读；这是概念参照，没有把音频送入 MusicGen，也不验证旋律 adherence。","hint_en":"Hear the pitch contour and phrasing. This is a conceptual reference; no audio was submitted to MusicGen and it does not test melody adherence."}
```

## Output, format and duration

The output is generated audio, not original instruments, performers or an editable score. The official model card says the public models cannot generate realistic vocals and training data was processed to remove vocals. Vocal-like material in a result is not evidence of reliable lyrics, consent or voice permission.

Duration is set through generation parameters; the official API example requests eight seconds, and the AudioCraft changelog includes an extended-generation mechanism. The MusicGen v1 documentation does not state one universal maximum deliverable length for every checkpoint, so do not turn a demo duration into a family-wide hard limit. Internal experiments can use 8–30-second clips as an editorial recommendation. Longer material requires continuation, segmentation or stitching, with tempo, key, energy and seams checked section by section.

Record actual sample rate, channels, bit depth and codec on export. A 32 kHz representation in architecture documentation does not mean every export wrapper automatically delivers 32 kHz WAV. The loudness-normalisation strategy in the official example is not a mastering service; peaks, clipping, tails and project loudness still require review.

## Hardware, installation and local deployment

Official inference guidance requires a GPU and recommends at least 16 GB of memory for the roughly 1.5B-parameter medium model. Smaller GPUs can attempt short sequences or the small model, but there is no official minimum-VRAM table for every size, so do not invent precise thresholds. Speed, concurrency and long-clip memory use must be measured on the target hardware rather than inferred from parameter count.

The current repository README lists Python 3.9, PyTorch 2.1.0 and recommends ffmpeg. This is a documentation snapshot, not a permanent compatibility table. Before installation, pin the AudioCraft version, Torch, driver, Transformers version and weight revision; run the shortest inference test before increasing duration or batch size.

Local deployment needs a model cache, disk headroom, dependency lockfile, offline package and fallback environment. Melody workflows may load Demucs separately, so record its cache location too. Shared workstations still need account permissions, logs and backup controls. Running locally identifies the inference location; it does not automatically anonymise confidential data.

## Code and weight licences

AudioCraft repository code uses MIT; official MusicGen weights use **CC BY-NC 4.0**. The licences are not interchangeable: MIT permissions for code do not make weights unconditionally commercial, and downloading or running offline adds no commercial right. Third-party dependencies, EnCodec components and self-trained weights must be checked under their own files.

Under CC BY-NC 4.0, NonCommercial means not primarily intended for or directed towards commercial advantage or monetary compensation. When sharing licensed material or modifications, retain attribution, the licence link and warranty-disclaimer notice, and indicate changes; do not imply Meta endorsement. The licence does not grant patent, trademark or voice-likeness rights and does not guarantee non-infringing output.

The model card positions research and understanding generative ability as primary uses and calls for further risk evaluation and mitigation in downstream applications. Internal research, learning and non-commercial experiments still carry attribution and redistribution conditions; “open-source code” is not clearance for a commercial project.

## Commercial boundaries and version differences

Client advertising, paid releases, commercial games, subscription services and paid sample libraries all require priority rights review. Without separate commercial permission or reliable legal advice, official non-commercial weights should not enter commercial delivery. Fine-tuning, LoRA or a new wrapper does not automatically remove the original non-commercial restriction; derivative checkpoints must record base weights, data, modifications and applicable licences.

MusicGen, MusicGen-Style, JASCO and AudioGen belong to the AudioCraft project but are different models. MusicGen-Style has a separate 1.5B checkpoint and conditions on a few seconds of audio for style; its documentation and model card must be read independently. Style conditioning is not a universal MusicGen feature. It also labels code MIT and weights CC BY-NC 4.0.

Software versions are another layer: AudioCraft 1.1.0 moved audio reading and writing to ffmpeg and included backward-incompatible conditioning fixes that could require retraining. Version 1.2.0 added stereo models and changed how compression-model state is loaded from checkpoints. Model version, checkpoint version and code version are three distinct records. Regression-test after upgrades rather than forcing an old configuration to run.

## APIs, hosting and local pipelines

“API” here primarily means a Python library interface, not a metered hosted music service from Meta. Official documentation covers AudioCraft usage and a Transformers integration route; class names, parameters and weight formats cannot be mixed between implementations. Third-party hosts may offer the same model name, but pricing, retention, training, commercial use and output terms are separate.

A local pipeline can be structured as: validate input rights and format → pin checkpoint and revision → set duration, seed and sampling parameters → batch generation → export candidates → human listening → archive selected audio and records. A cache key should include model, input digest, parameters and environment version. Preserve failed files and their causes to avoid repeating the same dead end.

Local processing can make off-machine transfer easier to restrict, but shared drives, remote support and backups still need review. For hosted inference, first confirm input retention, training use, processing region, deletion deadlines and commercial permission. A successful call, a downloadable file and commercial clearance remain three independent conclusions.

## Failure cases and diagnosis

Official model-card limitations include inability to generate realistic vocals, better performance with English descriptions than other languages, uneven performance across styles and cultures, endings that sometimes collapse into silence, and the possible need for prompt engineering. These are disclosed model boundaries, not measurements from this review.

Teaching cases can be handled by symptom. **Premature ending:** retain the failure, shorten duration, compare seeds, then decide whether to stitch. **Weak melody match:** confirm a melody checkpoint and clean condition audio, then check whether accompaniment masks the line. **Crowded orchestration:** remove simultaneous parts and adjectives before adding mastering. **Tempo drift:** measure actual tempo and downbeats in a DAW before slicing or regenerating. **Licence discovered only after commercial work starts:** stop delivery and switch to a cleared route. Change one factor at a time and retain before-and-after results.

## Choosing alternatives

| Need | Routes to compare | Decision basis |
|---|---|---|
| Local text or melody generation for non-commercial research | MusicGen | Conditioning, checkpoints and CC BY-NC boundary |
| Local short audio, effects and loops | Stable Audio Open | Current-version duration, inputs and community licence |
| Complete songs, vocals and structured candidates | Platforms such as Suno and Udio | Current plans, downloads, stems and commercial terms |
| Exact notes, tempo, harmony and editable projects | DAW, MIDI tools and live performers | Symbolic control and revision cost |
| Local full-song or singing research | YuE, DiffSinger and others | Weight licences, hardware, labels and consent |

Alternatives are not ranked by who sounds best. Eliminate routes that fail licensing, privacy or delivery requirements, then compare control, rework and total cost. For film or game assets requiring precise event synchronisation, pre-rendering and human editing are usually more controllable than live full-clip generation.

## Reproduction record

For each run, save project and candidate IDs, date, code commit or package version, full checkpoint name and weight hash or revision, Python/Torch/driver/Transformers versions, hardware, precision, input file hashes, text prompt, melody or audio prompt, duration, batch size, seed, sampling parameters, CFG, actual export specifications and human edits. For melody conditioning, also retain the original condition audio, preprocessing method and Demucs version.

A seed is only one part of a random process; bit-identical output across hardware, precision or dependency versions is not promised. The goal is to let another person rerun in the same environment and explain differences, not remember one number. Archive successful and failed candidates together and link [reproducibility](../reproducibility/), [version management](../versioning-ai-projects/) and the [evaluation rubric](../evaluation-rubric/).

## Complete exercise

**Task:** compare text generation with melody conditioning using non-commercial teaching material; do not publish or use commercially.

1. Create `MUSICGEN-EX-20261128` and record weight licensing, code version, hardware and dependencies. Complete an eight-second smoke test first.
2. Fix the English prompt: “gentle solo piano and warm string pad, slow tempo, spacious, instrumental”. Generate two groups with corresponding available small and melody checkpoints, recording seed and parameters. If only a melody checkpoint is available, hold the model fixed and compare with versus without melody conditioning.
3. Prepare condition audio from a short melody you have the rights to use, retaining the original and processing record. Generate four eight-second candidates per condition; the count is not a quality conclusion.
4. Listen to each complete clip and separately record text relevance, melody recognisability, structure, ending and artefacts. Include at least one level-matched blind review; do not let a total score hide a failed dimension.
5. Import one candidate into a DAW and check actual tempo, key, peaks, tails and mono compatibility. Attempt a 30-second stitch and document each seam.
6. Archive original WAVs, the DAW project, inputs, parameters, scores and failures. Rerun once in the frozen environment and compare sources of difference.

Acceptance means complete records, traceable candidates, explainable failures, a reopenable project and no rights-purpose overreach. Mark unperformed steps “not executed”; never present documented capability as a measured result.
:::
