---
id: "model-kunlun-tiangong"
site: "ai"
cat: "I"
title: "昆仑万维天工 SkyMusic"
title_en: "Kunlun Tiangong SkyMusic"
summary: "中文整曲的早期玩家，八十秒规格，版本与入口要看清。"
summary_en: "An early Chinese full-song model with an eighty-second format; check version and entry."
level: "core"
tags: ["模型档案", "中文歌曲", "多模态", "整曲生成"]
tags_en: ["model profile", "Chinese songs", "multimodal", "full-song generation"]
alias: ["天工", "SkyMusic", "天工 SkyMusic"]
order: 205
model_vendor: "昆仑万维"
model_form: "网页服务"
model_input: ["文本", "歌词", "参考音频"]
model_output: ["音频"]
model_licence: "生成歌曲的使用、商用与发行按天工与 Mureka 的当前条款；公测期的免费策略不代表现在的授权"
model_verified: "2026-11-29"
links: ["[[glossary:timbre]]", "[[instrument:pipa]]", "[[glossary:binary-form]]"]
instances: []
sources:
  - https://platform.mureka.ai/docs/
  - https://platform.mureka.ai/service_terms.pdf
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页介绍天工相关音乐服务，证据来自平台文档、条款与可复算的试用记录；普通 MIDI 并非服务输出，无法验证当前生成规格、编辑能力或产出使用范围，故用核对表与自绘图而非曲目试听。"
---

::: zh
天工是昆仑万维的大模型品牌，SkyMusic 是其中的音乐分支，和文本、图片、搜索放在同一个入口下。它的定位不是专业编曲工具，而是输入歌名、歌词、风格，出一首能听的中文歌。本页核对平台文档与条款，用可复算的试用记录说明规格，不把现成 MIDI 当服务输出。

## 读者前提与学习目标

前提：你能写清歌名、主题与歌词，知道目标投放平台，并能保存每次生成的原文件与入口版本。学完你应能做到四件事：说清它与其他整曲工具的边界；分别用主题和完整歌词做对照；把八十秒规格套进短视频裁切；在商用前核对当前入口与条款。

## 定位与能力边界

【官方声明】平台文档说明输入歌名、歌词与风格可生成中文歌曲，并有对应的服务条款；能力与规格按当前入口核对。【编辑推断】它适合短视频、直播与活动主题曲这类快速出成品的场景；要工程文件与分轨，它不提供。风格用标签或参考曲限定，部分版本支持方言与说唱，实际效果按句子质量波动。

| 你给的 | 它常回的 | 要盯 |
|---|---|---|
| 歌名加主题 | 自动写词，套路明显 | 副歌是否有记忆点 |
| 完整歌词 | 段落大致照做 | 长句是否被吞 |
| 参考曲 | 风格接近，音色不一定 | 是否只模仿表面 |
| 方言标记 | 发音有方言味 | 声调是否跑偏 |

## 输入与产出

可以只给主题让模型写词，也可以自带完整歌词；输出是混好的立体声，没有人声与伴奏分轨。歌词的段落会影响情绪走向：主歌压低、副歌抬高、桥段换配器，这些在宣传里是卖点，实际按句子质量波动。参考曲能定大致风格，但很难同时锁住音色与编曲。要确认的问题包括：当前入口是哪一个、可用时长与采样率、生成歌曲能否商用与发行、参考曲的版权责任、是否需要标注 AI 生成，具体以天工与 Mureka 的当前条款为准。

## 可执行步骤

1. 定入口：写全当前入口、模型版本与核验日期，老链接可能失效，不用公测期的记忆代替现状。
2. 写两组输入：一组只给歌名与主题，一组自带完整歌词，其他条件相同。
3. 各生成两条：保留原文件与标识，按整体响度对齐后逐条听副歌记忆点与长句吞字。
4. 套短视频裁切：在八十秒成品上试十五秒与三十秒切点，确认副歌位置对得上。
5. 查条款：商用、发行、参考曲责任与 AI 标注逐项核对，不从公测免费推定现在的授权。
6. 留排队时间：高峰期生成队列要等，批量出歌按最慢一轮预留时间。

## 图示：三条路线怎么选

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一条八十秒短视频主题曲

给一个短视频活动做主题曲，用同一入口生成四条。A 只给歌名与主题，自动写词套路明显，副歌没有记忆点；B 自带完整歌词，段落大致照做，但副歌第一句长句被吞；C 带参考曲，风格接近却只模仿表面；D 用方言标记，发音有方言味但声调跑偏。把 B 的副歌第一句缩短后重生成一次，得到可用版本，再在八十秒成品上取十五秒与三十秒切点，副歌位置都对上。四条原文件与两条重生成版本都保留，记录入口、版本与生成日。

| 候选 | 输入 | 结果 | 判定 |
|---|---|---|---|
| A | 歌名加主题 | 套路明显，副歌无记忆点 | 丢弃 |
| B | 完整歌词 | 段落照做，长句被吞 | 改词重生成 |
| C | 参考曲 | 风格接近，只模仿表面 | 备选 |
| D | 方言标记 | 有方言味，声调跑偏 | 丢弃 |

## 失败案例与排查

- 想做三分钟发行曲却只有八十秒：前奏、间奏、尾奏要挤，拼接或扩写时接缝的调性与人声质感容易露；要更长的整曲换 [YuE](../model-yue/) 或 [MiniMax Music](../model-minimax-music/)。
- 版迭代快、入口从独立页并到天工或 Mureka：写全入口与版本，老链接失效就重新找当前入口，不用旧记忆。
- 长句被吞、虚词丢失：把每行字数缩短，生成后逐行对词。
- 参考曲只模仿表面：把它当风格条件而不是复制许可；音色与编曲仍需人工定。
- 高峰期排队拖慢批量：按最慢一轮预留时间，不在临近交付时启动大批次。
- 公测免费被当成现在的授权：按天工与 Mureka 当前条款逐项核对，平台许可不等于著作权，也不等于不侵权。

## 练习与验收标准

选一个虚构短视频活动，按上面六步各生成四条并做一次短视频裁切。交付原文件与标识、一份入口版本记录、一张对照表和一段结论。验收标准是：入口、版本与核验日期写全；两组输入其他条件相同；每条都有副歌与长句的具体判断；十五秒与三十秒切点都验证过；商用、发行与标注按当前条款记录；价格、许可与隐私状态写明核验日 2026-11-29，不作永久承诺。做到这些，你比较的是当前规格下的真实能力，而不是公测期的印象。

## 版本、许可与替代

证据口径：官方声明只取平台文档与条款当前文字，编辑推断只给使用建议，本页不声称已对当前版本做实测；价格、许可与隐私状态核验日 2026-11-29。生成歌曲的使用、商用与发行按天工与 Mureka 当前条款，参考曲版权责任单独核对；平台许可不等于著作权，也不等于不侵权，公测期免费不代表现在的授权。替代：要更长整曲换 [YuE](../model-yue/) 或 [MiniMax Music](../model-minimax-music/)；要分轨换腾讯音乐天琴；要网页端多风格快速试听换 Suno。路线比较见 [按任务选工具](../choosing-a-tool/)。
:::

::: en
Tiangong is Kunlun's large-model brand, and SkyMusic is its music branch, sitting beside text, image and search in the same entry. It is not a professional arranging tool; it takes a title, lyrics and a style and returns a listenable Chinese song. This page checks platform documentation and terms, describes specifications through reproducible trials, and never treats existing MIDI as service output.

## Prerequisites and learning goals

You need to write a title, theme and lyric, know the target platform and keep the original file and entry version from every run. By the end you should be able to state the boundary against other full-song tools; compare a theme-only prompt with a complete lyric; fit the eighty-second format into short-video cuts; and check the current entry and terms before commercial use.

## Position and capability boundary

[Official statement] Platform documentation describes generating Chinese songs from a title, lyrics and a style, with corresponding service terms; capabilities and specifications follow the current entry. [Editorial inference] It suits short videos, livestreams and event themes that need a quick finish; it provides no project file or stems. Style comes from tags or a reference track, and some versions support dialects and rap, though results vary with the lines.

| You give | It often returns | Watch |
|---|---|---|
| Title and theme | Auto-written lyrics with familiar shapes | Whether the chorus has a hook |
| Full lyrics | Sections roughly followed | Whether long lines are swallowed |
| Reference track | Close style, uncertain timbre | Whether it copies only the surface |
| Dialect tag | Audible dialect colour | Whether tones drift |

## Input and output

You can give only a theme and let the model write words, or bring a complete lyric; output is a mixed stereo file without vocal and backing stems. Lyric sections steer the emotional arc: verses lower, choruses lift, bridges change instrumentation. That is the stated selling point, though results vary with the lines. A reference track fixes a broad style, rarely timbre and arrangement at once. Questions to confirm include the current entry, available duration and sample rate, whether songs may be used commercially and released, responsibility for reference-track rights, and whether AI disclosure is required; the current Tiangong and Mureka terms are the authority.

## Executable steps

1. Fix the entry: record the current entry, model version and verification date; old links may fail and beta memory is not current state.
2. Write two input sets: one with only title and theme, one with a complete lyric, all other conditions equal.
3. Generate two each: keep originals and identifiers, align by integrated loudness, then check the chorus hook and swallowed long lines.
4. Fit short-video cuts: try fifteen- and thirty-second cuts on the eighty-second result and confirm the chorus lands correctly.
5. Check terms: verify commercial use, release, reference-track responsibility and AI disclosure item by item; do not infer current rights from free beta access.
6. Allow queue time: peak-hour queues add waiting, so reserve time for the slowest batch before delivery.

## Diagram: choosing a route

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: an eighty-second event theme

For a fictional short-video event, generate four candidates in one entry. A has only a title and theme, so the auto-written lyric is formulaic and the chorus has no hook; B brings a complete lyric with sections roughly followed, but the first chorus line is swallowed; C uses a reference track and copies only the surface style; D uses a dialect tag, with dialect colour but drifting tones. Shorten B's first chorus line and regenerate once to get a usable version, then cut fifteen and thirty seconds from the eighty-second file with the chorus landing correctly in both. Keep all four originals and the two regenerated versions, recording entry, version and generation date.

| Candidate | Input | Result | Verdict |
|---|---|---|---|
| A | Title and theme | Formulaic, no chorus hook | Discard |
| B | Complete lyric | Sections followed, line swallowed | Rewrite and regenerate |
| C | Reference track | Close style, surface only | Reserve |
| D | Dialect tag | Dialect colour, tones drift | Discard |

## Failure cases and troubleshooting

- A three-minute release is squeezed into eighty seconds: intro, interlude and outro crowd each other, and stitched joins expose key and vocal timbre; for longer songs use [YuE](../model-yue/) or [MiniMax Music](../model-minimax-music/).
- Versions move fast and entries shift from a standalone page into Tiangong or Mureka: record entry and version in full, and find the current entry when old links fail.
- Long lines are swallowed and particles lost: shorten each line and proofread after generation.
- A reference track copies only the surface: treat it as a style condition, not a copying licence; timbre and arrangement still need human decisions.
- Peak queues slow batches: reserve time for the slowest round and avoid starting large batches near delivery.
- Free beta is read as current rights: check Tiangong and Mureka terms item by item; a platform licence is not copyright ownership and not a guarantee of non-infringement.

## Exercise and acceptance criteria

Take a fictional short-video event and generate four candidates through the six steps plus one short-video cut. Submit originals with identifiers, an entry-version record, a comparison table and a conclusion. Pass when entry, version and verification date are written in full; the two input sets differ only in the intended variable; every candidate has a concrete chorus and long-line judgement; both fifteen- and thirty-second cuts were verified; commercial use, release and disclosure follow current terms; and price, licence and privacy states carry the verification date 2026-11-28 with no permanent promise. Then you are judging real capability under current specifications, not a beta-era impression.

## Version, licence and alternatives

Evidence key: official statements here are limited to current platform documentation and terms, editorial inferences are advice only, and no fresh hands-on test of the current version is claimed; price, licence and privacy states were verified on 2026-11-28. Use, commercial release and distribution of generated songs follow current Tiangong and Mureka terms, and reference-track responsibility is checked separately; a platform licence is not copyright ownership and not a guarantee of non-infringement, and free beta access does not describe current rights. Alternatives: [YuE](../model-yue/) or [MiniMax Music](../model-minimax-music/) for longer songs; TME Tianqin for stems; Suno for quick browser auditions. Route comparison: [choose by task](../choosing-a-tool/).
:::
