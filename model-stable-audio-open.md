---
id: "model-stable-audio-open"
site: "ai"
cat: "I"
title: "Stable Audio Open"
title_en: "Stable Audio Open"
summary: "开放权重的音效与循环模型，四十七秒，商用有门槛。"
summary_en: "Open-weight audio for effects and loops, forty-seven seconds, with a commercial threshold."
level: "core"
tags: ["模型档案", "开放权重", "音效", "本地部署"]
tags_en: ["model profile", "open weights", "sound design", "local deployment"]
alias: ["Stable Audio Open", "SAO", "稳定音频开放版"]
order: 207
model_vendor: "Stability AI"
model_form: "本地模型"
model_input: ["文本", "音频"]
model_output: ["音频"]
model_licence: "Stability AI 社区许可：年收入低于门槛可商用，超过需企业许可；开放权重不等于无条件开源"
model_verified: "2026-11-28"
links: ["[[glossary:sampler]]", "[[instrument:polysynth]]", "[[glossary:sample-rate]]"]
instances: []
sources: ["https://huggingface.co/stabilityai/stable-audio-open-1.0", "https://huggingface.co/stabilityai/stable-audio-open-1.0/blob/main/LICENSE.md", "https://stability.ai/news-updates/introducing-stable-audio-open", "https://stability.ai/news-updates/stable-audio-open-research-paper", "https://stability.ai/license", "https://stability.ai/news-updates/meet-stable-audio-3-the-model-family-built-for-artistic-experimentation-with-open-weight-models", "https://docs.stability.ai/stable-audio.md", "https://github.com/Stability-AI/stable-audio-tools", "Stability AI 官方资料于 2026-11-28 核对；未执行本地推理，练习为复现协议而非实测报告。"]
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页介绍 Stable Audio Open 1.0 权重，需要核对模型卡、许可与本地推理条件；普通 MIDI 不是该模型输出，不能验证时长、音质或商用权限。"
---

::: zh
## 核验边界与模型版本

Stable Audio Open 1.0 是 Stability AI 在 2024-06-05 发布的开放权重文本生音频模型，定位是音效、实地录音、鼓循环和制作素材，不是完整歌曲生成器。2024-07-22 公布的论文进一步说明架构、训练数据和评测。本页核验日为 2026-11-28，事实以官方发布稿、研究页、模型卡、许可证及官方代码仓库为准。

**核验边界：**本次核对公开文档，没有下载权重、安装环境或运行生成，因此不给出音质、速度或显存的本站实测结论。论文中的硬件数字是作者实验，练习是读者可执行的复现协议。页内 MIDI 只作听辨参照，不是 Stable Audio Open 的输出。本文不构成法律意见。

## 输入、输出与四十七秒

官方模型卡承诺的主输入是**英文文本**，推理时还可指定起始时间与总时长；输出是 **44.1kHz 立体声音频波形**，单次窗口最长 **47 秒**。模型卡没有承诺 MIDI、分轨、歌词、可编辑音符或精确速度网格。官方示例用 WAV 保存，但 WAV 只是导出容器，不代表模型交付了工程。

这里必须修正一个常见混淆：front-matter 保留“音频”输入字段，但 1.0 的官方模型卡和论文只把文本、时序列为生成条件。发布稿提到音频变体与风格转移，却不能据此认定 1.0 原生具备商业版 Stable Audio 的完整 audio-to-audio 接口。实际项目应把音频视为微调数据或外部前后处理素材；要端到端音频条件输入，先核对具体推理实现并做验收，不能直接套用 Stable Audio 3.0 API 的功能。

47 秒来自时序条件：模型在训练窗口内填满声音，较短请求的部分以静音补齐，再裁掉静音。它不是一个适合无限续写的音乐结构模型。做两分钟铺底可以分段生成、交叉淡化并重新编排，但每次拼接都要检查节奏、和声、空间尾音与接缝；把文件首尾硬接，不等于得到无缝循环。格式与条件限制的读法见[模型卡怎么读](../model-cards/)。

## 硬件与本地部署

模型由自动编码器、T5 文本编码器和潜空间扩散 Transformer 组成。论文列出 DiT 约 10.57 亿参数、自动编码器 1.56 亿参数、T5-base 约 1.09 亿参数；模型卡概览标为 1B params。不要把“1B”误读成整套系统在任何 8GB 显卡上都能流畅运行。

作者报告 RTX 3090 24GB、RTX A6000 48GB、H100 80GB 上分别为每秒 8、11、20 个扩散步；扩散阶段 DiT 占约 5.9GB VRAM，解码阶段约 14.5GB。batch、精度、时长、实现和注意力方案都会改变峰值，因此采购前先跑 10 秒与 47 秒两次压力测试。以上是论文条件，不是本站保证的最低配置。

本地路线可从官方 `stable-audio-tools` 开始：接受 Hugging Face 模型条款，克隆仓库，使用 `uv sync` 安装推理依赖，再用 `run_gradio.py --pretrained-name stabilityai/stable-audio-open-1.0` 启动界面。仓库以 Python 3.10 开发，PyTorch 2.5 以上用于 Flash Attention 与 Flex Attention；也支持 Diffusers。两条实现不要混用参数。离线前须实际断网测试，并保存权重哈希、代码提交、依赖锁文件、驱动与精度设置。微调是另一档成本，论文示例使用 A6000，不能按推理显存估算训练需求。

## 提示、循环与失败案例

提示应写**声源、动作、录音距离、空间、衰减和制作特征**。例如“闭合踩镲、极短衰减、干声录音、无混响”比“高级鼓”更可验收；“木抽屉猛地关上、中低频有重量、短房间尾音”比“震撼音效”更具体。官方模型主要用英语训练，中文描述的效果不能按英语同等水平预期。

官方论文列出的明确失败包括：含 and、while、then 等连接词的多事件提示会漏掉其中一个声音；不能生成可理解语音或真实演唱；不同音乐风格与文化并不均衡；音效和实地录音强于音乐。模型卡也强调英语与非英语表现不同。实践检查还应覆盖循环接缝、削波、异常低频、单声道塌陷、响度漂移和乐器“平均化”。这些是验收项，不是每个候选都会出现的固定缺陷。

收到候选后，先检查事件是否齐全，再听首尾、峰值和单声道，最后才比较音色。鼓循环至少连续播放三遍；一次性音效检查起音是否被淡入抹掉、尾音是否被截断。发现多事件漏项时，把一个事件拆成一条提示，通常比继续堆形容词更容易定位。修复顺序见[声音设计](../sound-design-with-ai/)与[修复伪影](../fixing-artifacts/)。

## 权重许可与商用门槛

Stable Audio Open 1.0 权重采用 **Stability AI Community License**，不是 MIT，也不是无条件开源。官方研究页写明非商业使用，以及个人或组织年收入不超过 100 万美元时的商业使用；当前许可 FAQ 使用“低于 100 万美元”，并提示刚达到 100 万美元时联系 Stability AI 购买企业许可。临界点存在表述差异，项目达到门槛前应先取得书面确认，不自行选宽松解释。

门槛看个人或组织的**年度总收入，不论收入来源**，并使用当地货币等值口径。官方 FAQ 另给纯研究例外：研究本身不商用时不按收入收费；若研究结果进入产品或服务，则按商业用途判断，超过门槛可能需要企业许可。社区许可的“免费”是当前许可费口径，不是永久免费承诺；违反条款时许可可撤销，并须遵守 Acceptable Use Policy。

符合条件的使用者可在 Stability AI 与使用者之间就输出享有权利并按适用法律和 AUP 使用，但这不保证输出获得著作权保护，也不清除输入音频、商标、人物声音或第三方权利。把输出放进广告、游戏或客户交付前，先确认使用者资格、输入来源、交付地区和再分发方式；把输出打包成采样库或用于托管服务，还要逐项核对 1.0 附随许可证，不能由“能下载”推导许可。

## 代码、权重与服务条款

官方 `stable-audio-tools` **代码采用 MIT**，模型权重采用社区许可，两者必须分开记录。MIT 允许在遵守代码许可及第三方依赖许可的前提下使用、修改和分发代码；它不会把权重改成 MIT，也不会取消权重许可中的收入、用途和分发条件。LoRA、微调权重及其输出同样要追溯基础模型许可，不能只贴一个新文件名。

再分发权重、出售微调、提供多租户生成服务，以及用模型或输出训练其他模型，都应查阅 1.0 的 `LICENSE.md` 与 AUP，必要时进入企业合同。当前官网关于 LoRA 与“基础模型”的 FAQ 针对 Core Models，不能未经核对就套到 1.0。归档时至少保存模型卡、下载日期的许可快照、权重哈希和项目用途备忘录；条款变化后重新评估，而不是沿用旧项目的一句“开源可商用”。

## 云 API、3.0 与本地路线

| 路线 | 已核验定位 | 不能混同的地方 |
|---|---|---|
| Stable Audio Open 1.0 | 本地开放权重，文本生成，44.1kHz 立体声，最长 47 秒 | 不是完整歌曲服务；音频输入、分轨和编辑不能按商业版推定 |
| Stable Audio 3.0 Small SFX / Small / Medium | 开放权重；官方发布稿列出 Small 2 分钟、Medium 最长 6 分 20 秒，支持 LoRA 与音频编辑 | 仍受相应社区或企业许可约束，不是无条件 MIT |
| Stable Audio 3.0 Large / 官方服务 | Large 经 Stability AI API 提供，企业可自托管；API 文档描述约 6 分钟、44.1kHz 立体声，以及音频到音频、局部重绘和续写 | 账号额度、价格、数据处理和商用条件按服务条款核对，不继承本地权重权利 |

官方当前文档还介绍 Stable Audio 3.0 的网页应用与插件测试版。试用、积分或套餐可能变化，“现在能免费试”不等于永久免费，也不等于输出可无条件商用。另有一条 Stable Audio Open Small 的 11 秒路线，它不是本页 1.0，也不是 Stable Audio 3.0 Small，选型时必须写全名称。

本地路线没有每次生成的云端服务费，但有硬件、电力、存储、维护和备份成本；素材可留在本机，适合保密项目与批量试验。云 API 省去模型运维，却引入上传、区域、保留政策、排队、配额和供应商锁定。先画数据流，再按同一交付周期比较总成本，不要只比较单次生成价格。决策框架见[云端与本地模型](../cloud-vs-local-models/)。

```image
{"src":"assets/images/cloud-local-boundary.svg","alt":"Stable Audio Open 本地开放权重与 Stable Audio 云服务按数据去向、硬件、成本、版本和许可逐项比较；开放权重不等于无条件商用。","alt_en":"Stable Audio Open local open weights and Stable Audio cloud services are compared by data destination, hardware, cost, version and licence; open weights do not mean unconditional commercial use.","caption":"自绘示意图：Stable Audio Open 1.0 走本地开放权重路线，Stable Audio 3.0 云 API 与商业服务另按具体模型和账号条款核对。","caption_en":"Original diagram: Stable Audio Open 1.0 follows a local open-weight route, while Stable Audio 3.0 cloud APIs and commercial services require separate model and account checks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 复现记录与验收

复现的目标是过程可追溯，不是承诺跨硬件逐位相同。若采用 Diffusers 示例，可先固定 10 秒、200 步、种子 0、每提示 3 个波形；论文的参考推理设置则是 100 步、引导系数 7、DPM-Solver++。它们是两套官方示例，不可混为同一实验，也不应用步数多少直接判断质量。

| 记录项 | 练习设定或填写要求 |
|---|---|
| 模型 | `stabilityai/stable-audio-open-1.0`，记录权重文件 SHA-256 |
| 实现 | Diffusers 或 stable-audio-tools，二选一；记录版本、提交与依赖锁文件 |
| 硬件 | GPU 型号、显存、驱动、PyTorch、CUDA、精度与 batch |
| 条件 | 完整英文提示、负向提示、起始与总时长、种子、步数、引导系数、采样器 |
| 输出 | 原始 WAV、导出规格、响度或峰值、单声道检查、文件 SHA-256 |
| 编辑 | 裁静音、淡入淡出、拼接、均衡和响度处理分别记录 |
| 许可 | 使用者收入口径、输入权利、许可快照日期、商业用途与复核人 |

每次只改变一个变量。第一轮用同一提示比较三个种子；第二轮只改时长；第三轮把多事件提示拆开。候选按事件完整性、音色适用、接缝、技术健康和权利五项分别打 1–5 分，不用总分掩盖失败项。权利未知即停止交付。结果表必须写“未运行”或真实数据，不能把练习设定伪装成实测。

## 替代品与练习

需要更长、更完整的本地音乐生成，可比较 Stable Audio 3.0 Small 或 Medium；需要音乐动机与旋律条件，可看支持该检查点的 MusicGen，但官方权重另有 CC BY-NC 许可；需要严格可商用且可编辑的声音，实录、合成器和经确认许可的采样库仍更可控。需要云端音频到音频、续写或批量服务，再评估 Stable Audio 3.0 Large 或相应商业产品，不把本页 47 秒限制套到它们身上。

练习用两条提示各生成 3 个候选：`Closed hi-hat, fast decay, dry studio, no room reverb` 与 `Wooden drawer slams shut, heavy low-mid body, short room tail`。先评估事件与起音，再裁尾、做循环、检查单声道。最后加入 `Drawer slams, keys jingle and footsteps`，记录是否漏事件。
:::

::: en
## Verification boundary and model version

Stable Audio Open 1.0 is Stability AI's open-weight text-to-audio release from 2024-06-05. It targets sound effects, field recordings, drum loops and production material rather than complete songs. The research paper published on 2024-07-22 documents its architecture, training data and evaluation. This profile was verified on 2026-11-28 against the official announcement, research page, model card, licences and code repository.

**Verification boundary:** public documentation was reviewed, but no weights were downloaded, environment installed or audio generated. Hardware figures below are the authors' results, not measurements from this site. Exercises are reproducibility protocols. The MIDI examples are references, not model outputs. This article is not legal advice.

## Inputs, outputs and forty-seven seconds

The official model card promises **English text** as the primary input, with start time and total duration available at inference. Output is a **44.1kHz stereo audio waveform**, with a maximum generation window of **47 seconds**. It does not promise MIDI, stems, lyrics, editable notes or an exact tempo grid. Official examples save WAV files, but WAV is an export container, not an editable project.

One distinction matters: the front-matter retains “audio” in the input field, but the 1.0 model card and paper list text and timing as generation conditions. The announcement mentions audio variations and style transfer; that does not establish that 1.0 natively provides the full audio-to-audio interface of commercial Stable Audio. Treat audio as fine-tuning data or external pre/post-processing material unless a particular inference implementation has been checked and tested end to end. Do not import Stable Audio 3.0 API capabilities into this model by assumption.

The 47-second limit comes from timing conditioning. The model fills a trained window; shorter requests are padded with silence and then trimmed. It is not an endlessly extensible song-form model. A two-minute bed can be assembled from generated sections with crossfades and arrangement, but every join needs checks for rhythm, harmony, spatial tails and seams. Hard-concatenating a file does not make it loop seamlessly. See [how to read a model card](../model-cards/) for the underlying format and conditioning limits.

## Hardware and local deployment

The system combines an autoencoder, a T5 text encoder and a latent diffusion Transformer. The paper lists approximately 1.057 billion parameters for the DiT, 156 million for the autoencoder and 109 million for T5-base; the model-card overview labels the model 1B params. “1B” does not mean the complete system runs comfortably on every 8GB GPU.

The authors report 8, 11 and 20 diffusion steps per second on RTX 3090 24GB, RTX A6000 48GB and H100 80GB respectively. The DiT uses about 5.9GB VRAM during diffusion, while decoding reaches about 14.5GB. Batch size, precision, duration, implementation and attention options change peak usage, so test both 10-second and 47-second jobs before buying hardware. These are paper conditions, not a guaranteed minimum configuration from this site.

For a local route, start with official `stable-audio-tools`: accept the Hugging Face model terms, clone the repository, install inference dependencies with `uv sync`, then launch `run_gradio.py --pretrained-name stabilityai/stable-audio-open-1.0`. The repository is developed with Python 3.10; PyTorch 2.5 or later is required for Flash Attention and Flex Attention support. Diffusers is another supported implementation. Do not mix parameters between them. Before relying on offline operation, disconnect the network and test. Preserve the weight hash, code commit, dependency lock, driver and precision. Fine-tuning is a separate cost class: the paper's examples use A6000 GPUs, so inference VRAM cannot estimate training requirements.

## Prompting, loops and failure cases

Write the **source, action, microphone distance, space, decay and production character**. “Closed hi-hat, very fast decay, dry studio recording, no reverb” is more testable than “premium drums”; “wooden drawer slammed shut, heavy low-mid body, short room tail” is more useful than “impactful effect”. The model was trained mainly on English descriptions, so Chinese prompts should not be assumed to perform equivalently.

The paper identifies specific failures: multi-event prompts containing connectors such as and, while and then can lose one sound; intelligible speech and realistic singing are not generated; music styles and cultures are not represented equally; sound effects and field recordings work better than music. The model card also warns about English versus other languages. Acceptance should additionally check loop seams, clipping, excessive low end, mono collapse, loudness drift and instruments averaged into a generic timbre. These are checks, not defects guaranteed in every candidate.

Review event completeness first, then boundaries, peaks and mono compatibility, and only then compare timbre. Play a drum loop at least three times. For a one-shot, check whether a fade softened the attack or cut the tail. When a multi-event prompt loses an element, split it into single-event prompts instead of adding more adjectives. Related workflows are in [AI sound design](../sound-design-with-ai/) and [fixing artifacts](../fixing-artifacts/).

## Weight licence and commercial threshold

Stable Audio Open 1.0 weights use the **Stability AI Community License**, not MIT and not an unconditional open-source grant. The official research page describes non-commercial use and commercial use by individuals or organisations with up to $1M in annual revenue. The current licence FAQ says “under $1M” and tells organisations that have just reached $1M to contact Stability AI for an Enterprise License. Because the boundary wording differs, obtain written confirmation before reaching the threshold rather than choosing the looser reading.

The threshold concerns **total annual revenue regardless of source**, using the local-currency equivalent. The FAQ also gives a research-only exception: research that is not itself commercial does not require payment regardless of revenue. If the research enters a product or service, commercial-use rules apply and an Enterprise License may be required above the threshold. “Free” describes the current licence fee, not a permanent free-use promise. The licence can be revoked for breach, and the Acceptable Use Policy also applies.

Eligible users own outputs as between themselves and Stability AI and may use them subject to applicable law and the AUP. That does not guarantee copyright protection or clear input audio, trademarks, voices or other third-party rights. Before using output in advertising, games or client delivery, confirm user eligibility, input provenance, territory and redistribution. Packaging output as a sample library or operating a hosted service requires a clause-by-clause check of the 1.0 licence; downloadability is not permission.

## Code, weights and service terms

Official `stable-audio-tools` **code is MIT-licensed**, while model weights use the Community License. Record them separately. MIT permits use, modification and distribution of code subject to its terms and third-party dependency licences; it does not relicense the weights or remove their revenue, use and distribution conditions. LoRAs, fine-tuned weights and their outputs remain traceable to the base-model licence.

Redistributing weights, selling fine-tunes, providing multi-tenant generation, or training other models on a model or its output requires review of the 1.0 `LICENSE.md` and AUP, and potentially an enterprise agreement. Current website FAQs about LoRAs and foundational models address Core Models; do not apply them to 1.0 without checking. Archive the model card, a dated licence snapshot, weight hash and project-use memo. Reassess when terms change instead of carrying forward an old “open source means commercial use” note.

## Cloud API, 3.0 and the local route

| Route | Verified position | Do not conflate |
|---|---|---|
| Stable Audio Open 1.0 | Local open weights, text generation, 44.1kHz stereo, up to 47 seconds | Not a full-song service; do not assume commercial audio input, stems or editing |
| Stable Audio 3.0 Small SFX / Small / Medium | Open weights; the announcement lists two minutes for Small and up to 6:20 for Medium, with LoRA and audio editing | Community or enterprise licence conditions still apply; not unconditional MIT |
| Stable Audio 3.0 Large / official services | Large through the Stability AI API, with enterprise self-hosting; API documentation describes about six minutes, 44.1kHz stereo, audio-to-audio, inpainting and continuation | Allowance, pricing, data handling and commercial terms follow the service, not local-weight rights |

Current official documentation also describes Stable Audio 3.0 web-app and plugin betas. Trials, credits and plans change. A free trial today is neither permanent free access nor unconditional commercial permission. Stable Audio Open Small is a separate 11-second route, not this 1.0 model and not Stable Audio 3.0 Small; use full names when selecting a model.

Local generation avoids per-generation cloud service fees but incurs hardware, electricity, storage, maintenance and backup costs. Keeping material on a workstation suits confidential projects and batch experiments. Cloud APIs remove model operations but add upload, region, retention, queue, quota and lock-in questions. Map the data flow first, then compare total cost over one delivery cycle rather than comparing only a per-generation price. See [cloud versus local models](../cloud-vs-local-models/).

```image
{"src":"assets/images/cloud-local-boundary.svg","alt":"Stable Audio Open local open weights and Stable Audio cloud services are compared by data destination, hardware, cost, version and licence; open weights do not mean unconditional commercial use.","alt_en":"Stable Audio Open local open weights and Stable Audio cloud services are compared by data destination, hardware, cost, version and licence; open weights do not mean unconditional commercial use.","caption":"Original diagram: Stable Audio Open 1.0 follows a local open-weight route, while Stable Audio 3.0 cloud APIs and commercial services require separate model and account checks.","caption_en":"Original diagram: Stable Audio Open 1.0 follows a local open-weight route, while Stable Audio 3.0 cloud APIs and commercial services require separate model and account checks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reproducibility record and acceptance

Reproducibility means a traceable process, not bit-identical output across hardware. The Diffusers example can be fixed at 10 seconds, 200 steps, seed 0 and three waveforms per prompt. The paper's reference inference uses 100 steps, guidance scale 7 and DPM-Solver++. These are two official examples, not one experiment; step count alone is not a quality ranking.

| Record | Exercise setting or required evidence |
|---|---|
| Model | `stabilityai/stable-audio-open-1.0`; record the weight file's SHA-256 |
| Implementation | Choose Diffusers or stable-audio-tools; record version, commit and dependency lock |
| Hardware | GPU, VRAM, driver, PyTorch, CUDA, precision and batch size |
| Conditioning | Full English prompt, negative prompt, start and duration, seed, steps, guidance, sampler |
| Output | Original WAV, export properties, loudness or peak, mono check and file SHA-256 |
| Editing | Record silence trimming, fades, assembly, EQ and loudness processing separately |
| Licence | Revenue basis, input rights, dated licence snapshot, commercial purpose and reviewer |

Change one variable at a time. Compare three seeds from one prompt, then change only duration, then split a multi-event prompt. Score candidates separately for event completeness, timbral fit, seams, technical health and rights on a 1–5 scale; do not let a total hide a failed dimension. Unknown rights block delivery. Record “not run” or actual results, never present exercise settings as measurements.

## Alternatives and exercise

For longer, more complete local music, compare Stable Audio 3.0 Small or Medium. For melodic conditioning, inspect MusicGen checkpoints that support it, noting the separate CC BY-NC licence on official weights. When strict commercial usability and editability matter, recordings, synthesizers and verified sample libraries remain more controllable. For cloud audio-to-audio, continuation or high-volume service, evaluate Stable Audio 3.0 Large or the relevant commercial product without applying this profile's 47-second limit to it.

Generate three candidates for each of two prompts: `Closed hi-hat, fast decay, dry studio, no room reverb` and `Wooden drawer slams shut, heavy low-mid body, short room tail`. Assess events and attacks, trim tails, build loops and check mono. Then try `Drawer slams, keys jingle and footsteps` and record omitted events.
:::
