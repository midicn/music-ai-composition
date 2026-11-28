---
id: "stem-separation-tools"
site: "ai"
cat: "A"
title: "分轨分离工具"
title_en: "Stem Separation Tools"
summary: "从混音里拆出人声、鼓、贝斯，是二次创作与学习的入口，也是残渣的来源。"
summary_en: "Pulling vocals, drums and bass out of a mix opens up rework and study, and leaves residue behind."
level: "core"
tags: ["分轨", "分离", "采样", "二次创作"]
tags_en: ["stem separation", "source separation", "sampling", "rework"]
alias: ["分轨分离", "人声分离", "拆轨", "stem separation"]
order: 3
links: ["[[glossary:stems]]", "[[glossary:timbre]]", "[[glossary:monitoring]]"]
instances: []
sources:
  - https://github.com/facebookresearch/demucs
  - https://www.izotope.com/en/products/rx.html
updated: "2026-11-28"
example_mode: "references"
example_basis: "分轨结论必须来自模型类别、可分离声部、计算条件、参数记录与对同一素材的受控试听；播放未经过该工具处理的曲目，无法证明分离质量、串音程度或输出轨数。"
---

::: zh
做无伴奏版、抽一段鼓采样、听清某首歌的贝斯线，第一反应都是找分轨工具。它能把成品混音拆成人声、鼓、贝斯与其他，但拆出来的是模型对声源的估计，不是混音师当年分开录下的那些轨。估计值与原始分轨的差别，决定了它能不能进正式交付。本页不拿某首歌的播放当证据，只用可核查的模型文档、参数记录和对同一素材的受控试听。

## 问题：分离出来的是估计，不是原分轨

用途不同，验收线就不同。学习听辨和草稿阶段，分离轨够用；做采样或正式发行，串音和残渣就是必须处理的问题。分离其实是一个欠定问题：一条立体声里有无穷多种分轨组合都能合成同样的混音，模型只能挑统计上最可能的那一种。所以它给出的是“听起来像”的人声或鼓，而不是“就是”那个人声或那支鼓。说“分离成功”之前，先定义成功是哪一种：能听清旋律、能拿来当采样，还是要经得起发行审查。播放未经该工具处理的曲目，证明不了输出轨数、串音程度或残留位置。

## 读者前提与学习目标

前提：有一段你有权处理的混音音源，一双能听中低频的监听或耳机，以及一个能显示波形与频谱的 DAW 或编辑器。学完后你应能做到五件事：说出模型类别与可分离声部的差别；对同一段音频做有记录的对照试听；识别水声、空洞感、低频残留与串音；按用途给分离轨分级并判断是否需要细化；在交付前完成权利核对。

## 原理：频谱分配与残留从哪来

源分离模型在训练中学会把混合频谱分配到不同声源。频段重叠、相位关系复杂的部分无法完美分开：人声与军鼓共用中频，贝斯与底鼓共用低频，镲片的高频容易被判给“其他”。模型把一部分能量交给了别的声源，于是人声带水声、鼓组带空洞感，贝斯轨里偶有底鼓的呼吸。分离质量取决于原始混音的复杂度、声部是否拥挤，以及模型训练素材与这段音乐的匹配程度。常见输出是二轨（人声／伴奏）与四轨（人声／鼓／贝斯／其他），部分服务支持更多声部；声部越多，单个声部的残留通常越明显。具体能力以模型发布方说明为准，实际表现必须用你自己的素材验证，并把核验日期写进记录。

## 可执行步骤

1. 定用途：先写下分离轨要做什么（听辨、采样、重混、发行），用途决定后面的验收线。
2. 查文档：记录工具名、版本、模型类别、可分离声部、输入格式与算力条件，并区分官方声明与编辑实测。
3. 备素材：选一段十到二十秒、包含人声与鼓的片段，保留原始混音作参照。
4. 跑对照：同一段用两种工具或两种设置各跑一次，文件名中性化，等电平后盲听。
5. 逐轨听：solo 每条输出，先听中频残留，再听低频串音，最后听混响尾与瞬态。
6. 细化：门限去残响，均衡补回被削频段，瞬态整形修鼓的攻击；不要指望插件把串音完全去掉。
7. 取样：采样只挑干净的短片段，别把整条分离轨直接当素材。
8. 记权利：分离不改变原录音的权利状态，用途、来源、授权与地域期限逐项登记。
9. 归档：保存原始混音、参数、输出与失败样本，版本写进文件名。

## 图示：工具选择决策

```image
{"src":"assets/images/choosing-a-tool.svg","alt":"先定义交付物，再检查控制、文件、权利、成本和隐私，最后才试听音质。","alt_en":"Define the deliverable, then check control, files, rights, cost and privacy before comparing sound quality.","caption":"自绘示意图：任何硬门不满足，先换路线。","caption_en":"Original diagram: change route when any hard gate fails.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一次人声轨的分离验收

给一段三十秒的流行片段做无伴奏版。工具 A 输出四轨，工具 B 同样四轨，记录版本与参数后把文件改名为 X 与 Y，按整体响度对齐。盲听十条片段：X 的人声在中频残留较少，但尾音带水声；Y 的人声更干净，却把部分镲片能量留在人声轨。逐轨 solo 发现 X 的贝斯轨有底鼓呼吸，Y 的低频更稳。结论是：若只要听清旋律，X 够用；若要拿人声做重混，选 Y 并做门限去残响。另一种情况是两种输出都在副歌出现明显空洞感，此时应回到原始混音，检查是否人声本身与镲片就严重重叠，而不是继续换工具。采样场景另算：从 Y 的人声轨里只取一句咬字清晰的短句，标注来源与版本，不把整轨当伴奏发行。

| 环节 | 记录 | 判定 |
|---|---|---|
| 用途 | 无伴奏版＋人声重混 | 需细化 |
| 素材 | 30 秒流行片段，含副歌 | 可用 |
| 对照 | 工具 A／B 同段，等电平盲听 | 成立 |
| 结果 | X 水声多、Y 镲片残留 | 选 Y |
| 权利 | 原录音授权与地域未确认 | 暂缓发行 |

## 失败案例与排查

- 人声带水声或金属味：检查模型是否把中频能量判给了其他声源；换模型或只用于听辨，不要当成品人声。
- 贝斯轨里有底鼓：低频重叠是物理限制；用高通或侧链减轻，别宣称已完全分离。
- 鼓组发空：被削的频段用均衡少量补回，过量会放大残留。
- 切到单声道就消失：检查左右相位与串音，参见[声场与宽度](../stereo-and-width/)。
- 以为分离就等于获得授权：分离不改变原录音的权利状态，参见[风格模仿](../style-mimicry/)并逐项核验。
- 换了工具就以为更好：没有同素材等电平对照，比较的只是印象；回到记录重跑。
- 采样把整轨直接拿来用：串音会跟着进你自己的作品，挑干净短片段并保留来源记录。

## 练习与验收标准

选一段你有权处理的三十秒混音，把用途定为“听清贝斯线”，用两种工具各跑一次四轨分离，交付参数记录、盲听对照表、逐轨问题清单和权利核对结论。验收标准是：写清工具版本、模型类别与可分离声部；同素材等电平对照，文件名中性；每条输出都有残留与串音的具体描述；能说明哪条够用、哪条需要细化、哪条不该用；用途、来源、授权、地域期限逐项登记，且没有把分离当授权。做到这些，你判断的就是分离质量本身，而不是工具名气。
:::

::: en
Making an instrumental, pulling a drum loop, or hearing a bass line clearly all start with a stem-separation tool. It splits a finished mix into vocals, drums, bass and other, but what comes out is the model's estimate of each source, not the separate tracks the engineer originally recorded. The gap between an estimate and an original stem decides whether the result can ship. This page uses checkable model documents, parameter records and controlled listening on the same material, never the playback of one song as evidence.

## The problem: an estimate, not the original stem

Different purposes set different acceptance lines. For ear training and drafts, a separated track is enough; for a sample or a commercial release, bleed and residue become problems you must handle. Separation is an underdetermined problem: infinitely many sets of stems can sum to the same stereo mix, and the model can only pick the statistically likeliest one. What you get is a vocal or a drum part that sounds like the source, not the source itself. Before saying a separation succeeded, define which success you mean: clear enough to follow a melody, clean enough to sample, or robust enough for release review. Playing a track that never went through the tool proves nothing about output count, bleed or residue location.

## Prerequisites and learning goals

You need a mix you are permitted to process, monitors or headphones that reveal the mid and low bands, and a DAW or editor that shows waveforms and spectra. By the end you should be able to tell a model class from its separable parts; run a documented comparison on the same audio; identify watery artefacts, hollowness, low-end residue and bleed; grade stems by intended use and decide when refinement is needed; and complete a rights check before delivery.

## How it works: spectral allocation and residue

Separation models learn to distribute a mixed spectrum among sources during training. Where bands overlap and phases interact, perfect separation is impossible: vocals and snare share the midrange, bass and kick share the low end, and cymbal highs are easily assigned to “other”. Because the model hands some energy to a different source, vocals turn watery, drums turn hollow, and the bass stem carries an occasional kick breath. Quality depends on how crowded and complex the original mix is and how well the model's training material matches the music. Common outputs are two stems (voice and accompaniment) and four (voice, drums, bass, other); some services offer more parts, and more parts usually mean more residue per part. Treat capabilities as the publisher's claim until you verify them on your own material, and record the verification date.

## Executable steps

1. Fix the purpose: write down what the stem must do (listening, sampling, remix, release); purpose sets the acceptance line.
2. Check the documents: record tool name, version, model class, separable parts, input format and compute requirements, separating official claims from editorial measurements.
3. Prepare the material: choose a ten-to-twenty-second excerpt with voice and drums, and keep the original mix as a reference.
4. Run a comparison: process the same excerpt with two tools or two settings, neutralise filenames, level-match and listen blind.
5. Listen part by part: solo each output, checking midrange residue first, low-end bleed second, and reverb tails and transients last.
6. Refine: use gating for reverb tails, EQ to restore scooped bands and transient shaping for drum attacks; do not expect a plugin to remove bleed completely.
7. Take samples: pick only clean short fragments instead of dropping a whole separated stem into your track.
8. Record rights: separation does not change the status of the original recording; log use, source, authorisation and territory.
9. Archive: keep the original mix, parameters, outputs and failed samples, with versions in the filenames.

## Diagram: the tool-selection decision

```image
{"src":"assets/images/choosing-a-tool.svg","alt":"先定义交付物，再检查控制、文件、权利、成本和隐私，最后才试听音质。","alt_en":"Define the deliverable, then check control, files, rights, cost and privacy before comparing sound quality.","caption":"自绘示意图：任何硬门不满足，先换路线。","caption_en":"Original diagram: change route when any hard gate fails.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: accepting one vocal stem

Make an instrumental from a thirty-second pop excerpt. Tool A returns four stems and tool B the same, and after recording versions and parameters you rename the files X and Y and match integrated loudness. Across ten blind excerpts, X leaves less midrange residue in the voice but has a watery tail; Y is cleaner in the voice yet leaves some cymbal energy in it. Soloing reveals kick breathing in X's bass stem, while Y's low end is steadier. The verdict: X is fine if you only want to follow the melody, while a remix should use Y with gating for the reverb tail. If both outputs show obvious hollowness in the chorus, go back to the original mix and check whether the voice and cymbals already overlap heavily, instead of switching tools again. Sampling is a separate case: take one clear phrase from Y's vocal stem, label source and version, and never release the whole stem as an accompaniment.

| Stage | Record | Verdict |
|---|---|---|
| Purpose | Instrumental plus vocal remix | Needs refinement |
| Material | 30-second pop excerpt with chorus | Usable |
| Comparison | Tools A / B, same excerpt, level-matched | Valid |
| Result | X watery, Y cymbal residue | Choose Y |
| Rights | Authorisation and territory unconfirmed | Hold release |

## Failure cases and troubleshooting

- Watery or metallic vocals: check whether the model assigned midrange energy elsewhere; switch models or use the stem only for listening, not as a finished vocal.
- Kick in the bass stem: low-frequency overlap is a physical limit; reduce it with a high-pass filter or side chaining and never claim a complete separation.
- Hollow drums: restore scooped bands gently with EQ; too much boost amplifies residue.
- It disappears in mono: check left-right phase and bleed, and see [stereo field and width](../stereo-and-width/).
- Assuming separation grants permission: it does not change the recording's rights; see [style mimicry](../style-mimicry/) and check each item.
- Assuming a new tool is better: without a level-matched comparison on the same material you are comparing impressions; return to your records and rerun.
- Sampling a whole stem: bleed follows it into your own track; pick clean short fragments and keep source records.

## Exercise and acceptance criteria

Take a thirty-second mix you are permitted to process, set the purpose to “hear the bass line clearly”, run a four-stem separation with two tools, and submit a parameter record, a blind-comparison table, a per-stem issue list and a rights conclusion. Pass when tool version, model class and separable parts are written down; the comparison uses the same material at matched level with neutral filenames; each output has a specific description of residue and bleed; you state which stem is usable, which needs refinement and which should not be used; and use, source, authorisation and territory are logged without treating separation as a licence. Then your judgement concerns separation quality, not a tool's reputation.
:::
