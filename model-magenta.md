---
id: "model-magenta"
site: "ai"
cat: "I"
title: "Magenta"
title_en: "Magenta"
summary: "研究工具箱：MIDI 与音频都能碰，产出可复现。"
summary_en: "A research toolkit for MIDI and audio, built for reproducible experiments."
level: "core"
tags: ["模型档案", "开源工具", "符号音乐", "研究"]
tags_en: ["model profile", "open tools", "symbolic music", "research"]
alias: ["Magenta", "Magenta Studio", "DDSP"]
order: 202
model_vendor: "Google Magenta"
model_form: "开源工具集"
model_input: ["MIDI", "音频", "文本"]
model_output: ["MIDI", "音频"]
model_licence: "代码以 Apache 2.0 为主，各模型与预训练权重分别标注，商用前看具体仓库"
model_verified: "2026-11-28"
links: ["[[glossary:midi-protocol]]", "[[instrument:piano]]", "[[glossary:ternary-form]]"]
instances: []
sources:
  - https://github.com/magenta/magenta
  - https://magenta.tensorflow.org/studio/
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页介绍 Magenta 代码与 Studio 工具，证据来自官方项目文档、输入输出与维护状态；普通曲库 MIDI 不是该工具的推理结果，不能用来测评插值、续写或可复现性，故用表格与自绘图而非曲目试听。"
---

::: zh
Magenta 是 Google 的研究项目，不是输入一句话出歌的产品。它给的是一组模型与工具：MusicVAE 做旋律插值与重组，Melody RNN 续写，Drums RNN 生成鼓，Performance RNN 学演奏力度，DDSP 做可微分音频合成，NSynth 做音色。本页核对官方项目文档与维护状态，不把任何现成 MIDI 当工具推理结果。

## 读者前提与学习目标

前提：你能读命令行说明，有一份可输入的 MIDI 片段，并愿意固定环境版本做对照。学完你应能做到四件事：说清工具箱与出歌产品的区别；按任务选对模型；用同一检查点与种子重跑；判断维护风险是否值得进生产。

## 定位与能力边界

【官方声明】官方项目列出上述模型与工具及其输入、输出类型。【编辑推断】每一项都小，合起来能搭出自己的生成流程；它不处理歌词，也不做人声，要唱歌得接别的模型。这个分工让它在编曲、动机发展、鼓轨变奏上顺手，在透明与可改上有优势，不是音质上的优势。

| 工具 | 输入 | 输出 | 适合 |
|---|---|---|---|
| MusicVAE | MIDI 片段 | MIDI | 插值、接续 |
| Melody RNN | 旋律 | MIDI | 续写 |
| Drums RNN | 风格或片段 | MIDI 鼓轨 | 变奏 |
| DDSP | 音频或 MIDI | 音频 | 音色迁移 |

## 输入与产出

多数工具吃 MIDI、吐 MIDI：音高、时值、力度都是显式的，改起来像改谱，不像改音频。DDSP 与 NSynth 是例外，输出音频，音色可调，但不唱词。文件小、可进版本管理，也能直接进记谱软件；产出容易进 DAW，继续编曲或做音源。要确认的问题包括各仓库的代码许可与预训练权重标注，商用前看具体仓库，不把 Apache 2.0 的代码许可自动套到权重上。

## 可执行步骤

1. 冻结环境：记录 TensorFlow 版本、Python 依赖、检查点文件与随机种子，先建一个可重跑的环境。
2. 选工具：按上表选一个模型，先跑官方最小示例，确认输入输出路径正确。
3. 建基线：用同一段 MIDI、同一检查点、同一种子跑一次，保存输出与参数。
4. 单变量对照：只改种子或只改输入片段，再跑一次，比较旋律走向、鼓密度或音色亮度。
5. 进 DAW：把 MIDI 拖进工程，分配音色并人工修力度与表情，不指望模型给演奏细节。
6. 归档复现：保存环境清单、检查点哈希、种子与输出，确认别人按记录能重跑。

## 图示：三条路线怎么选

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一次可复现的插值对照

用一段八小节旋律做 MusicVAE 插值。固定检查点与输入，先以种子一生成一条基线并保存；再只把种子换成二生成第二条；最后只把输入换成另一段八小节生成第三条。对照时发现种子变化只影响细节走句，输入变化才改变整体轮廓，于是把第三条作为动机发展的起点，进 DAW 后人工补力度与乐句呼吸。三条输出、参数、检查点哈希与种子都归档，另一个人按记录能重跑同一结果。

| 运行 | 改动变量 | 结果 | 判定 |
|---|---|---|---|
| 基线 | 无，种子一 | 原始插值轮廓 | 参照 |
| 第二次 | 只换种子二 | 细节走句变化 | 备选 |
| 第三次 | 只换输入片段 | 整体轮廓变化 | 用作动机 |

## 失败案例与排查

- 安装说明与依赖版本对不上：按记录冻结 TensorFlow、Python 与检查点，不跟着最新依赖走。
- 主仓库转为只读、部分工具迁到独立仓库：从对应仓库取代码与说明，记录来源与核验日。
- 换一处依赖就跑不起来：逐项对比环境清单，恢复到最后一次成功的组合，再改一个变量。
- 输出力度、连奏与踏板缺失：把它们当演奏草稿，进 DAW 后人工补，别指望模型给表情。
- 想做人声或歌词：Magenta 不处理这些，接 [ACE Studio](../model-ace-studio/) 或其他人声模型。
- 把可复现当成音质好：优势是透明与可改；要开箱成曲换 Suno 或 [YuE](../model-yue/)，要维护更勤的符号工具考虑 ACE-Step 这类新项目。

## 练习与验收标准

选一段八小节 MIDI，按上面六步做三次运行与一次 DAW 落地。交付三次输出、一份环境与参数记录、一张对照表和一段结论。验收标准是：环境版本、检查点与种子写全；三次只改一个变量；输出可重跑；力度与乐句由人工补并记录；维护风险写明来源与核验日 2026-11-29，不作永久承诺。做到这些，你得到的是可复现的实验，而不是一次好听的偶然。

## 版本、许可与替代

证据口径：官方声明只取官方项目文档与仓库当前文字，编辑推断只给使用建议，本页不声称已对当前版本做实测；价格、许可与隐私状态核验日 2026-11-29。代码以 Apache 2.0 为主，各模型与预训练权重分别标注，商用前看具体仓库；训练 MIDI 的来源与商用范围同样按仓库说明核对，平台许可不等于著作权，也不等于不侵权。替代：要开箱出歌换 Suno 或 [YuE](../model-yue/)；要音频纹理与音效换 [Stable Audio](../model-stable-audio/)；要同样符号级但维护更勤的工具考虑 ACE-Step。相关选型见 [MIDI 生成模型](../model-midi-ai/)。
:::

::: en
Magenta is a Google research project, not a one-line-to-song product. It provides models and tools: MusicVAE for interpolation and recombination, Melody RNN for continuation, Drums RNN for drum parts, Performance RNN for performance dynamics, DDSP for differentiable audio synthesis and NSynth for timbre. This page checks official project documentation and maintenance state, and never treats existing MIDI as tool inference output.

## Prerequisites and learning goals

You need to read command-line instructions, have a MIDI fragment to feed in and be willing to freeze environment versions for comparisons. By the end you should be able to tell a toolbox from a song product; choose the right model by task; rerun with the same checkpoint and seed; and judge whether maintenance risk is acceptable in production.

## Position and capability boundary

[Official statement] The official project lists the models and tools above with their input and output types. [Editorial inference] Each piece is small, and together they let you assemble your own pipeline; Magenta does not handle lyrics or singing, which needs another model. That division makes it handy for arranging, motif development and drum variation, and strong on transparency and modifiability rather than audio quality.

| Tool | Input | Output | Good for |
|---|---|---|---|
| MusicVAE | MIDI fragment | MIDI | Interpolation, continuation |
| Melody RNN | Melody | MIDI | Continuation |
| Drums RNN | Style or fragment | MIDI drums | Variation |
| DDSP | Audio or MIDI | Audio | Timbre transfer |

## Input and output

Most tools take MIDI and return MIDI: pitch, duration and velocity stay explicit, so editing feels like editing a score rather than audio. DDSP and NSynth are the exceptions, returning audio with adjustable timbre but no words. Files are small, fit version control and open in notation software; output drops into a DAW for further arranging or as a sound source. Questions to check include each repository's code licence and pretrained-weight labelling; read the repository before commercial use and do not automatically apply Apache 2.0 code terms to weights.

## Executable steps

1. Freeze the environment: record TensorFlow version, Python dependencies, checkpoint file and random seed, and build a rerunnable setup first.
2. Choose a tool: pick one model from the table and run the official minimal example to confirm input and output paths.
3. Build a baseline: run once with the same MIDI, checkpoint and seed, saving output and parameters.
4. Change one variable: change only the seed or only the input fragment, run again, and compare melodic direction, drum density or timbral brightness.
5. Move to a DAW: drag the MIDI into a session, assign sounds and repair velocity and phrasing by hand rather than expecting performance detail.
6. Archive for reproduction: save the environment list, checkpoint hash, seed and output, and confirm another person can rerun from the record.

## Diagram: choosing a route

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a reproducible interpolation comparison

Use an eight-bar melody for MusicVAE interpolation. With checkpoint and input fixed, run once with seed one and save it as a baseline; then change only the seed to two; then change only the input to another eight bars. The comparison shows the seed changes detail only while the input changes the overall contour, so take the third as a motif-development start and add velocity and phrasing by hand in a DAW. Archive all three outputs, parameters, checkpoint hash and seeds so another person can reproduce the same result from the record.

| Run | Variable changed | Result | Verdict |
|---|---|---|---|
| Baseline | None, seed one | Original interpolation contour | Reference |
| Second | Seed two only | Detail changes | Reserve |
| Third | Input fragment only | Overall contour changes | Motif source |

## Failure cases and troubleshooting

- Install notes disagree with dependency versions: freeze TensorFlow, Python and the checkpoint from the record instead of following the newest dependency.
- The main repository is read-only and some tools moved: take code and notes from the corresponding repositories and record source and date.
- One dependency change breaks the run: compare the environment list item by item, restore the last working combination, then change one variable.
- Velocity, legato and pedalling are missing: treat output as a performance draft and repair it in a DAW instead of expecting expression.
- You need vocals or lyrics: Magenta does not handle them; use [ACE Studio](../model-ace-studio/) or another vocal model.
- Reproducibility is mistaken for sound quality: the advantage is transparency and modifiability; for ready-made songs use Suno or [YuE](../model-yue/), and for more actively maintained symbolic tools consider newer projects such as ACE-Step.

## Exercise and acceptance criteria

Take an eight-bar MIDI and run three versions through the six steps plus one DAW handoff. Submit three outputs, an environment and parameter record, a comparison table and a conclusion. Pass when environment versions, checkpoint and seed are written in full; only one variable changed per run; outputs can be rerun; velocity and phrasing were repaired and recorded; and maintenance risk carries source and verification date 2026-11-28 with no permanent promise. Then you have a reproducible experiment, not one lucky good-sounding take.

## Version, licence and alternatives

Evidence key: official statements here are limited to official project documentation and current repository text, editorial inferences are advice only, and no fresh hands-on test of the current version is claimed; price, licence and privacy states were verified on 2026-11-28. Code is mostly Apache 2.0 and models and pretrained weights are labelled separately, so read the repository before commercial use; the source and commercial scope of training MIDI also follow repository notes, and a platform licence is not copyright ownership and not a guarantee of non-infringement. Alternatives: Suno or [YuE](../model-yue/) for ready-made songs; [Stable Audio](../model-stable-audio/) for textures and effects; newer symbolic projects such as ACE-Step for more active maintenance. See also [symbolic MIDI generation](../model-midi-ai/).
:::
