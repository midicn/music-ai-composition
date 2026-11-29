---
id: "model-diffrhythm"
site: "ai"
cat: "I"
title: "DiffRhythm"
title_en: "DiffRhythm"
summary: "十秒出整曲，快得能当草稿机，结构要自己盯。"
summary_en: "A full song in seconds, fast enough as a sketch machine; watch the structure yourself."
level: "core"
tags: ["模型档案", "开源权重", "扩散模型", "整曲生成"]
tags_en: ["model profile", "open weights", "diffusion", "full-song generation"]
alias: ["DiffRhythm", "谛韵", "扩散整曲"]
order: 201
model_vendor: "ASLP Lab（西北工业大学）"
model_form: "本地模型"
model_input: ["歌词", "文本"]
model_output: ["音频"]
model_licence: "代码以 Apache 2.0 放出，权重与后续版本（含 DiffRhythm+）的商用范围另行标注，以仓库与模型卡为准"
model_verified: "2026-11-29"
links: ["[[glossary:diffusion]]", "[[glossary:tempo]]", "[[glossary:binary-form]]"]
instances: []
sources:
  - https://github.com/ASLP-lab/DiffRhythm
  - https://arxiv.org/abs/2503.01183
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页介绍 DiffRhythm 研究模型，证据来自官方仓库、论文与可复算的运行步骤；普通 MIDI 不是模型生成结果，不能验证整曲时长、速度或歌词对齐，故用自绘路线图与核对清单而非曲目试听。"
---

::: zh
DiffRhythm 把整首歌压进一次扩散：歌词加风格提示，十秒左右出一段四分钟上下的成品，人声与伴奏一起。本页不把任何现成 MIDI 当模型输出来测评，而是核对官方仓库与论文的版本、输入和运行条件，再给出可复算的操作与验收清单。

## 读者前提与学习目标

前提：你能读懂一段中文或英文论文摘要，能准备本地 Python 环境，并有一台能跑扩散模型的机器。学完你应能做到四件事：说清它与逐句精修工具的边界；按行整理歌词与风格提示；只改一个变量做对照；用清单判断一条候选是可用草稿还是该丢掉。

## 定位与能力边界

【官方声明】仓库与论文给出一次扩散生成整曲、歌词加风格提示、人声与伴奏同时输出；标称最长约四分四十五秒，实际长度受歌词行数与版本影响。【编辑推断】它适合短视频配乐、给客户三个方向、批量试风格，不适合抠咬字与终稿混音；要控制结构，先把每段行数写匀，再在提示里点明主副歌对比。

| 你写的 | 它常给的 | 要盯的地方 |
|---|---|---|
| 四行主歌、四行副歌 | 结构大致对，副歌会抬高 | 第二次副歌是否原样重复 |
| 一句风格描述 | 配器与情绪接近 | 低频与鼓的密度 |
| 长句、多音节词 | 咬字被压扁 | 句尾与高音区 |

## 输入与产出

输入只有两类：按行写的歌词，以及写清曲风、情绪、配器的风格提示。输出是混好的立体声，没有分轨。模型对歌词排布有自己的判断，句子太长会被压缩，段落标记也不总被照做。后续版本能做续写和局部改，但改动边界不清，常常一动就换掉整段配器；真正的混音、修音、分轨仍要回到 DAW 或别的工具。

## 可执行步骤

1. 固定歌词：每段写同样的行数，标出主歌、副歌、桥段，先不写长句。
2. 固定风格：只写一句曲风、情绪与配器，不塞进速度、调性这类精确控制词。
3. 跑一次基线：用同一份歌词和提示生成一条，保存原文件与模型版本号。
4. 单变量对照：只改歌词行数或只改风格提示，再生成一条，看段落是否照做。
5. 逐条归一：批量出歌后按整体响度对齐，不比峰值。
6. 筛草稿：按下面案例的清单判定留或丢，留下来的才进 DAW 做混音与修音。

## 图示：三条路线怎么选

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一次三方向草稿

给一条三十秒短视频配乐，写四行主歌、四行副歌和一句风格描述，固定其他项，只改风格提示跑三条。第一条配器接近但鼓太密；第二条低频足、副歌抬高，可用；第三条把长句压扁、句尾虚词丢失，丢掉。三条都按整体响度对齐后再比较，选第二条进 DAW。可复算的对照流程见 [盲听测试](../blind-listening-tests/)。

| 候选 | 改动变量 | 结果 | 判定 |
|---|---|---|---|
| A | 风格提示写流行 | 配器接近，鼓偏密 | 备选 |
| B | 风格提示写民谣加轻鼓 | 低频足，副歌抬高 | 留用 |
| C | 歌词含长句 | 咬字压扁，漏虚词 | 丢弃 |

## 失败案例与排查

- 副歌第二次原样复制，连鼓的过门都一样：把第二段副歌的歌词换行重写，并在提示里写明情绪差异。
- 长句漏句，尤其是句尾虚词：缩短每行字数，生成后再逐行对词。
- 段落标记被忽略、桥段消失：减少标记种类，只保留主歌与副歌两类，再逐段生成。
- 人声与伴奏响度不齐：批量逐条按整体响度归一，不用峰值。
- 中文声调在快句里糊：把快句拆短，或先用英文验证流程再回写中文。
- 改一处换掉整段配器：接受草稿机的边界，改动大就重跑一条，不要局部修。

## 练习与验收标准

选一段八行歌词，按上面六步各跑三条，每次只改一个变量。交付三条原文件、一份版本与参数记录、一张对照表和一段结论。验收标准是：每段行数写匀；风格提示只有一句；三次只改同一个变量；批量已按整体响度对齐；每条候选都写明留或丢的理由；结论区分官方声明与编辑推断；价格、许可与隐私状态写明核验日 2026-11-29，不作永久承诺。做到这些，你得到的是可复现的草稿流程，不是对某条成品的盲信。

## 版本、许可与替代

证据口径：【官方声明】指仓库、论文与模型卡的当前文字；【编辑推断】指由这些文字推出的使用建议本页不声称已对当前版本做实测。代码以 Apache 2.0 放出，权重与后续版本（含 DiffRhythm+）的商用范围另行标注；发行前读模型卡，不把代码许可当作权重许可。本地基础版约需 8GB 显存，配置与依赖按仓库当前说明核对，核验日 2026-11-29。替代：要更长、更稳的整曲换 [YuE](../model-yue/)；要网页端省事换 Suno；要分轨与后期换腾讯音乐天琴这类平台工具。选型先分路线再比名字，见 [模型卡怎么读](../model-cards/)。
:::

::: en
DiffRhythm compresses a whole song into one diffusion pass: lyrics plus a style prompt, and about ten seconds later a finished track of roughly four minutes with vocals and backing together. This page does not treat any existing MIDI as model output. It checks the current repository, paper and runnable conditions, then offers reproducible steps and an acceptance checklist.

## Prerequisites and learning goals

You need to read a Chinese or English abstract, prepare a local Python environment and have a machine that can run a diffusion model. By the end you should be able to state the boundary against line-by-line refinement tools; arrange lyrics by line with a one-sentence style prompt; change only one variable per comparison; and decide from a checklist whether a candidate is a usable sketch or should be discarded.

## Position and capability boundary

[Official statement] The repository and paper describe one-pass full-song generation from lyrics plus a style prompt, with vocals and backing together; the stated ceiling is about four minutes forty-five seconds, and real length depends on lyric line count and version. [Editorial inference] It suits short-video beds, three directions for a client and a quick style sweep, not precise diction or a final master. To steer form, even out the line count per section first, then state the verse-chorus contrast in the prompt.

| What you write | What often comes back | What to check |
|---|---|---|
| Four verse lines, four chorus lines | Roughly right, chorus lifts | Whether the second chorus is copied |
| One style sentence | Close instrumentation and mood | Low end and drum density |
| Long lines, polysyllables | Diction flattened | Line endings and high notes |

## Input and output

Input has only two parts: lyrics written line by line, and a style prompt naming genre, mood and instrumentation. Output is a mixed stereo file with no stems. The model makes its own decisions about lyric placement, compresses long lines and does not always honour section tags. Later versions can continue or edit a section, but the edit boundary is unclear and one move can replace the whole arrangement; mixing, repair and stems still belong in a DAW or another tool.

## Executable steps

1. Fix the lyrics: give every section the same line count, mark verse, chorus and bridge, and avoid long lines at first.
2. Fix the style: one sentence of genre, mood and instrumentation only; leave out precise tempo or key commands.
3. Run a baseline: generate one track from the same lyrics and prompt, keeping the original file and model version.
4. Change one variable: alter either line count or style prompt, generate again, and see whether sections are followed.
5. Normalise each file: align by integrated loudness after a batch, never by peak.
6. Filter sketches: use the case table below to keep or discard, then move keepers into a DAW for mixing and repair.

## Diagram: choosing a route

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: three directions of sketches

For a thirty-second short-video bed, write four verse lines, four chorus lines and one style sentence, hold everything else fixed, and run three times changing only the style prompt. The first is close in instrumentation but too drum-heavy; the second has enough low end and a lifted chorus, so it is usable; the third flattens long lines and loses final particles, so it is discarded. Align all three by integrated loudness before comparing, and take the second into a DAW. A reproducible comparison flow is in [blind listening tests](../blind-listening-tests/).

| Candidate | Variable changed | Result | Verdict |
|---|---|---|---|
| A | Style prompt says pop | Close instrumentation, busy drums | Reserve |
| B | Style prompt says folk with light drums | Enough low end, chorus lifts | Keep |
| C | Lyrics contain long lines | Diction flattened, particles lost | Discard |

## Failure cases and troubleshooting

- The second chorus is copied exactly, down to the drum fill: rewrite the second chorus line breaks and state the mood difference in the prompt.
- Long lyrics lose lines, especially final particles: shorten each line and proofread against the lyric after generation.
- Section tags are ignored and the bridge disappears: reduce tag types to verse and chorus only, then generate section by section.
- Vocal and backing levels do not match: normalise each file in the batch by integrated loudness, not peak.
- Mandarin tones blur on fast lines: split fast lines, or validate the flow in English before writing Chinese back.
- One edit replaces the whole arrangement: accept the sketch-machine boundary and rerun instead of patching locally.

## Exercise and acceptance criteria

Take an eight-line lyric and run three versions through the six steps above, changing one variable each time. Submit three original files, a version and parameter record, a comparison table and a conclusion. Pass when each section has equal line count; the style prompt is one sentence; the same single variable changed across runs; the batch is aligned by integrated loudness; every candidate has a keep or discard reason; the conclusion separates official statement from editorial inference; and price, licence and privacy states carry the verification date 2026-11-28 with no permanent promise. Then you have a reproducible sketch flow, not blind trust in one file.

## Version, licence and alternatives

Evidence key: [Official statement] means the current text of the repository, paper and model card; [Editorial inference] means advice derived from that text, and this page does not claim a fresh hands-on test of the current version. Code is released under Apache 2.0, while weights and later versions including DiffRhythm+ carry separate commercial terms, so read the model card before release and do not treat the code licence as a weight licence. The base model needs about 8GB of VRAM; check configuration and dependencies against the current repository, verified on 2026-11-28. Alternatives: [YuE](../model-yue/) for longer, steadier full songs; Suno for a browser service; TME Tianqin or a similar platform for stems and post-production. Choose a route before comparing names, as in [how to read a model card](../model-cards/).
:::
