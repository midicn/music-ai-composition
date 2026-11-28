---
id: "model-demucs"
site: "ai"
cat: "I"
title: "Demucs 系分轨模型"
title_en: "Demucs-Family Stem Separation"
summary: "开源分轨模型，离线批量拆出人声、鼓、贝斯与其他。"
summary_en: "An open-source separation family that splits vocals, drums, bass and other offline, in batches."
level: "core"
tags: ["模型档案", "分轨", "开源", "离线", "源分离"]
tags_en: ["model profile", "stem separation", "open source", "offline", "source separation"]
alias: ["Demucs", "开源分轨", "本地分轨", "htdemucs", "source separation model"]
order: 11
model_vendor: "Meta（Facebook Research）"
model_form: "本地模型"
model_input: ["混音音频"]
model_output: ["分轨"]
model_licence: "代码许可与预训练权重许可要分开核对，训练素材的授权范围以官方仓库与数据集说明为准"
model_verified: "2026-10-30"
links: ["[[glossary:stems]]", "[[glossary:phase]]", "[[instrument:drum-kit]]"]
instances: []
sources:
  - https://github.com/facebookresearch/demucs
  - https://arxiv.org/abs/2111.03600
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页介绍 Demucs 源分离项目，需核对官方代码、研究论文与版本功能；固定曲目试听或浏览器合成音没有经过模型分离，不能证明分离速度、声部质量或残余特征，因此以可核查仓库、操作步骤与自绘图为依据。"
---

::: zh
把一个文件夹里的混音批量拆成人声、鼓、贝斯与其他；给老歌做无伴奏草稿；从伴奏里截一段鼓或贝斯做采样；在没有网络的机器上处理不能上传的母带。它是离线工具，不是一键交付的成品。

## 能替你做完什么

适合三类工作：为翻唱或采样准备草稿分轨；为训练别的模型准备对照素材；在保密或不可上传的条件下处理母带。不适合直接交付给客户当最终分轨，因为残渣、串音与对齐问题仍需人工修。本页不用曲目试听或合成音作证据：固定播放没有经过模型分离，无法证明速度、声部质量或残余特征；依据只取官方仓库、研究论文、可复算步骤与自绘图。

## 读者前提与学习目标

前提：你能运行命令行或 Python 脚本，有一台可运行模型的机器，并能把分轨导入 DAW 做对齐检查。学完后你应能做到：分别核对代码许可与权重许可；批量分离并记录权重版本；发现低频串音与毫秒级偏移；在叠加回原轨前先做对齐。

## 喂什么，拿什么

输入是混音音频文件，输出是每条分轨一个 wav，采样率与位深可设。模型内部会把音频重采样到自己的处理率再回到原率，长文件要留意起始对齐与延迟。命令行与 Python 接口都能调用，目录可以整批跑；有显卡时快，只有 CPU 时慢，但能跑完。本页把信息分三类：官方声明指当前仓库与论文写明的内容；编辑实测指在自己的素材上实际跑通的步骤；编辑推断指基于流程经验的判断。核验日为 2026-10-30，权重版本、许可与性能都可能变动。

## 图示：分轨混音检查流程

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 最好用的地方与具体案例

完全离线，素材不出本机；可批量、可脚本化，结果与权重绑定，同一份输入重复跑能对齐；人声与伴奏的分离在同级开源方案里稳定，够做草稿与采样；不按分钟计费，成本是电与时间。以一张十首歌的专辑为例：先整批跑一遍，抽查人声轨有无水声、贝斯轨有无被人声污染；发现低频被削薄时，不要用均衡硬补，而是回到权重版本与对齐步骤；确认无误后再进入混音，流程见[分轨级编辑](../stem-level-editing/)。

| 检查点 | 观察 | 处理 |
|---|---|---|
| 人声轨 | 混响重时带水声 | 标记不可用段落，改用原混音 |
| 贝斯与底鼓 | 低频被削薄或互串 | 回原始分轨重做，不用均衡硬补 |
| 叠加回原轨 | 毫秒级偏移导致相位抵消 | 先对齐再比较 |
| 权重版本 | 换权重后结果差异明显 | 工程里记录所用权重 |

## 会翻车的地方

- 残渣：混响重、失真大、现场录音的素材，人声轨会带水声，伴奏轨会留人声影子。
- 低频：贝斯与底鼓共用频段，分离后低频常被削薄，或两条轨互相串。
- 鼓：镲片与军鼓的瞬态被抹圆，踩镲的金属感摊成一片噪声。
- 对齐：内部重采样带来毫秒级偏移，把分轨叠加回原轨会相位抵消，比较之前必须先对齐。
- 资源：长曲目吃显存，CPU 上跑一整张专辑要等很久，批量任务的排队要自己安排。
- 权重差异：不同权重的结果差别明显，换权重等于换工具，工程里要记下用了哪一版权重。

## 收费、授权与替代品

要确认的问题：代码许可与预训练权重许可是否一致？训练用的公开数据集是否允许商用？分离后的分轨仍受原录音版权约束，这一点有没有写进交付说明？拿分轨去训练自己的模型是否被允许？价格：软件本身免费，成本是显卡与时间；他人搭好的托管版本按订阅或按量，以官方页面为准。平台允许运行模型不等于获得素材权利，也不构成法律保证；争议请咨询专业人士。替代：LALAL.AI 不想装环境时；UVR 一类带界面工具想试多种模型时；iZotope RX 要在 DAW 里边分离边修时。

## 练习与验收标准

取一条自己的混音，批量分离一次，交付原混音、四条分轨、一份对齐检查记录和一份结论。验收标准是：代码许可与权重许可分别记录并标核验日；权重版本写入工程；人声、贝斯、底鼓与镲片逐项听检；叠加回原轨前完成对齐；低频问题回原始分轨而不是用均衡硬补；官方声明、编辑实测与编辑推断分开写；交付说明写明分轨仍受原录音版权约束。做到这些，开源分轨才是可用的草稿工具，而不是被误当成成品。

:::

::: en
Batch-separate a folder of mixes into vocals, drums, bass and other; make an instrumental draft of an old song; cut a usable drum or bass fragment for sampling; process a master that may not leave the machine. It is an offline tool, not a one-click finished deliverable.

## What it finishes for you

It suits three kinds of work: preparing draft stems for covers or samples; preparing reference material for training another model; and processing masters under confidentiality or no-upload conditions. It does not suit direct delivery to a client as final stems, because residue, bleed and alignment still need human repair. This page uses no track audition or synthetic sound as evidence: a fixed playback has not gone through model separation and cannot prove speed, stem quality or residual artefacts. The evidence is limited to the official repository, the research paper, reproducible steps and an original diagram.

## Prerequisites and learning goals

You need to run a command line or Python script, have a machine that can run the model, and be able to import stems into a DAW for alignment checks. By the end you should be able to check the code licence and weight licence separately; batch-separate and record the weight version; identify low-end bleed and millisecond offsets; and align stems before summing them against the original.

## What goes in, what comes out

You input mixed audio files and get one wav per stem, with sample rate and bit depth set by you. Internally the model resamples to its own working rate and back, so on long files watch the start alignment and latency. Both a command line and a Python interface exist, and whole directories can be processed; a GPU is fast, a CPU is slow but finishes. This page separates three kinds of information: official statements are what the current repository and paper say; editorial tests are steps actually run on your own material; editorial inference is a judgement based on workflow experience. The verification date is 2026-10-30; weight versions, licences and performance may all change.

## Diagram: the stem-mixing review flow

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Where it shines: a worked case

It is fully offline, so material stays on the machine; it is batchable and scriptable, with results tied to a weight set; vocal and backing separation is steady among open-source options, enough for drafts and sampling; and there is no per-minute billing, only electricity and time. Take a ten-track album: run the whole batch, then spot-check the vocal stem for watery artefacts and the bass stem for vocal contamination. When low end thins, do not patch it with EQ; return to the weight version and alignment step. Only after that checks out should mixing begin; see [stem-level editing](../stem-level-editing/).

| Check point | Observation | Action |
|---|---|---|
| Vocal stem | Watery artefacts with heavy reverb | Mark unusable passages and use the original mix |
| Bass and kick | Low end thinned or bleeding between stems | Return to source stems, do not force it with EQ |
| Summed against original | Millisecond offsets cause phase cancellation | Align before comparing |
| Weight version | Results differ noticeably after a swap | Record the weight set in the session |

## Where it falls over

- Residue: with heavy reverb, distortion or live recordings, the vocal stem turns watery and the backing keeps a vocal shadow.
- Low end: bass and kick share a band, so low end thins after separation or the two stems bleed into each other.
- Drums: cymbal and snare transients round off, and hi-hat metal smears into noise.
- Alignment: internal resampling shifts timing by milliseconds, so summing stems against the original cancels in phase unless you align first.
- Resources: long pieces eat video memory, and a whole album on CPU takes a long wait; batching is your own scheduling problem.
- Weight drift: results differ noticeably between weight sets, so swapping weights is swapping tools; record which set a project used.

## Cost, licence, alternatives

Questions to check: do the code licence and the pretrained weight licence agree? Does the public training dataset permit commercial use? Separated stems remain bound by the copyright of the original recording, so is that stated in your delivery notes? Is training your own model on the stems allowed? Price: the software is free and the cost is hardware and time; hosted versions run by others are billed per subscription or per use, as stated on their official pages. Platform permission to run a model is not a right to the material and is no legal guarantee; refer disputes to a qualified professional. Alternatives: LALAL.AI when you do not want to install anything; a GUI tool in the UVR family when you want to try many models; iZotope RX when separation and repair should happen in the DAW.

## Exercise and acceptance criteria

Take one of your mixes, run one batch separation, and submit the original mix, four stems, an alignment record and a conclusion. Pass when the code licence and weight licence are recorded separately with a verification date; the weight version is written into the session; vocals, bass, kick and cymbals are each auditioned; alignment is completed before summing against the original; low-end problems return to source stems rather than being forced with EQ; official statements, editorial tests and editorial inference are separated; and the delivery note states that stems remain bound by the original recording's copyright. Then open-source separation is a usable drafting tool rather than a mistaken finished product.
:::
