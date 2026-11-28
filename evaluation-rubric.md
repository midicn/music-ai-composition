---
id: "evaluation-rubric"
site: "ai"
cat: "H"
title: "生成结果评估量表"
title_en: "An Evaluation Rubric"
summary: "四个维度分开打分，别让总分遮住一个一分"
summary_en: "Score four dimensions separately; a total hides the one that failed"
level: "core"
tags: ["评估", "量表", "可改性", "权利"]
tags_en: ["evaluation", "rubric", "editability", "rights"]
alias: ["评估量表", "评分表", "generation rubric"]
order: 185
links: ["[[glossary:timbre]]", "[[glossary:stems]]", "[[glossary:music-copyright]]"]
instances: []
sources: ["https://www.itu.int/rec/R-REC-BS.1116-3-201502-I/en", "https://www.itu.int/rec/r-rec-bs.1534/en"]
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论分维度评价与主观听测，需要设定任务目标、对照样本和一致播放条件；普通MIDI回放不能替代真实候选的盲听记录或交付评分。"
---

::: zh
别急着给生成结果排第一。先约定这次要交付什么，再让候选在相同条件下接受检查。下面是一套可直接执行的评估实验：准备三个候选，做响度对齐和双人盲听，分别打四个维度，最后把分数变成修改单。示例数据仅用于演示，不是实际测试结果。

## 为什么总分不够

“四个三分”不是四个失败。按后表定义，三分表示达到基本要求、仍留有明确修改空间；它既不是满分，也不自动触发否决。问题在于，只看十二分，无法判断三个候选分别该改哪里。四分与两分用于中间状态，但必须附理由，不能把量表偷偷改成百分制。

更重要的是，权利缺证据、分轨无法导入，不能靠可用性的高分补偿。因此先查一票否决，再比较加权分。量表是交付筛子，不是作品排名，也不声称能预测受众喜好或商业成败。

```image
{"src":"assets/images/evaluation-rubric-heatmap.svg","alt":"可用性、可改性、一致性和权利四个维度分别按一分、三分、五分评估；任何一项为一分时暂停交付，并进行双人盲听。","alt_en":"Four dimensions—usability, editability, consistency and rights—are scored from one to five; any one-point score blocks delivery and triggers independent blind review.","caption":"自绘示意图：分数是筛子，不是法律意见或作品排名。","caption_en":"Original diagram: scores are a screening tool, not legal advice or a ranking of artworks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 四维量表：先写验收条件

实验前，把 Brief 写成可检查条件，例如“三十秒、四段结构、结尾可接口播、交付 WAV 与分轨”。每个候选使用同一套条件，不因喜欢某个声音而临时加分。

| 维度 | 1 分：阻断 | 3 分：基本可用 | 5 分：直接可用 | 证据 |
|---|---|---|---|---|
| 可用性 | 结构、音准或伪影使当前用途无法使用 | 用途成立，但在约定工时内可修剪 | 无需内容修改即可进后期 | 时间点、段落、试听设备 |
| 可改性 | 必需资产缺失或无法打开 | 已交付部分必需资产，其余可补 | 必需分轨、MIDI、干声等齐全且起点一致 | 文件清单、导入截图 |
| 一致性 | 重跑不能守住固定条件 | 大体守住，偶有可定位漂移 | 重跑守住固定条件，元数据可复现 | 同提示、种子、版本与重复结果 |
| 权利 | 缺关键证据或存在未解决的用途冲突 | 证据已归档，仅余不影响当前用途的登记事项 | 来源、条款与同意材料齐全并核对用途 | 文件名、条款版本、核对日 |

权利分只评价材料完整性与已知风险，不是法律意见。若授权范围、声音同意或素材来源仍有影响当前用途的疑问，不能凭感觉给三分；应暂停交付并交由有资格的人复核。

## 一票否决：先挡住不能交付的版本

任何维度出现一分，立即停止该候选的交付比较，记录“否决—原因—补证或重做动作”。例如分轨偏移到无法对齐是一分；补出可导入分轨后，作为新版本重新评分，不把旧分数改成三分。

一票否决也适用于计分前的事实：候选与 Brief 的时长或语言根本不符、文件损坏、来源无法追溯。不要用其余维度平均掉它。通过否决只表示可以继续比较，不等于已经合格。

## 盲听流程：把偏见挡在提交之后

准备同一 Brief 的三个候选 X、Y、Z。固定工具、模型版本、提示、时长和导出格式；若比较不同提示，只允许一个变量变化。每个候选另存一次同提示、同种子的重跑结果，供一致性检查。

由不参与生成的人把文件改名，移除标题、模型名和种子标签，保留一张只有主持人掌握的映射表。两位评分人使用相同耳机或音箱、相同音量，分别试听。每人先完整听一遍，再按主持人随机指定的顺序复听；每轮后可休息，但不讨论。提交全部分数和理由后，才能揭晓映射。

盲听只约束声音判断。可改性与权利由文件检查完成，但文件同样用匿名编号，避免“大品牌候选”获得印象分。若只能一人评分，明确标注单人结果，不冒充双人复核。

## 响度对齐：比较内容，不比较音量

更响的候选常被误判为更好。听测副本用测量仪读取整段综合响度，再以纯增益对齐到同一目标；本练习可统一到 −18 LUFS，这只是实验设置，不是通用交付标准。保留原文件与原始测量值，不覆盖候选。

不要只对齐峰值，也不要对单个候选单独压缩。若增益后真峰值会削波，停止并使用带limiter的新副本，记录处理方式，让所有候选采用同样规则；无法一致处理时，降低共同目标。对齐后检查开头、结尾和削波，差异仍存在则重做，不带着响度偏差评分。

## 双人独立评分与差异讨论

每人填四维分数，并给每项一句可定位理由，例如“01:12 低音与底鼓相撞”或“分轨比全唱晚两拍”。禁止先报总分，也禁止写“感觉更好”而不指位置。

双方都提交后，逐项比较。分差达到两分、或跨越三分合格线时，重放同一对齐片段和对应文件，检查是证据不同还是尺度理解不同。仍不能一致，就采用较低分并标注“未解决”，不能靠平均掩盖。最终表保留两份原始评分、讨论结论和修改后的分数，原始记录不得删除。

## 按用途加权：权重不能救回否决项

先通过否决，再加权。客户交付示例：可用性 40%、可改性 30%、一致性 20%、权利 10%；素材库示例：15%、15%、35%、35%。权重必须在听测前写入记录，不能看到结果后调整。每个候选按“各维最终分 × 权重”求和，保留两位小数。

如果两个候选分差很小，不宣称存在统计显著差异；回到时间点理由、修改成本和交付风险做决定。换用途就换权重并另存一行结果，不覆盖上一次决策。

## 把分数转成修改单

每项扣分都要能落到动作。修改单按“阻断项→高权重低分→低成本修正”排序，写清负责人、截止时间和复测方式。一次只改一个主要变量，保留修改前副本；复测仍用同一 Brief、对齐规则和量表。

| 触发条件 | 修改单写法 | 验收 |
|---|---|---|
| 可用性 3 分 | 修剪指定段落的伪音，重新导出 | 重听该时间点及相邻十秒 |
| 可改性 3 分 | 补齐缺失分轨，统一起点与格式 | 在 DAW 新建工程实际导入 |
| 一致性 3 分 | 固定模板与元数据，再做三次重跑 | 三次均满足 Brief 的硬条件 |
| 权利 3 分 | 补齐登记文件，复核条款版本与用途 | 材料清单完整，交权利复核 |

权利项不得自行改写为“已获法律许可”。它只能写“材料已备齐”或“待专业复核”。

## 三候选练习、完整评分与归档

**练习设置。** 用同一 Brief 生成 X、Y、Z，各做一次同种子重跑；完成响度对齐、匿名和随机顺序。两位评分人独立提交后，按下面的教学假设数据演练。真实练习请替换为你的记录。

| 候选 | 评分人 | 可用性 | 可改性 | 一致性 | 权利 | 否决 |
|---|---|---|---|---|---|---|
| X | 甲 | 5 | 4 | 5 | 1 | 是 |
| X | 乙 | 4 | 4 | 5 | 1 | 是 |
| Y | 甲 | 4 | 3 | 5 | 5 | 否 |
| Y | 乙 | 4 | 4 | 4 | 5 | 否 |
| Z | 甲 | 5 | 5 | 4 | 3 | 否 |
| Z | 乙 | 4 | 5 | 4 | 4 | 否 |

**差异讨论后的最终分。** X 两人均指出关键来源证据缺失，权利维持一分，即使声音高分也否决。Y 的可改性一人给三分、一人给四分，复听后按缺少必需干声统一为三分；一致性一人给五分、一人给四分，按重跑未能稳定守住全部条件统一为四分。Z 的权利差异经清单复核统一为四分；可改性两人均给五分。

| 候选 | 最终四维分 | 客户交付加权 | 素材库加权 | 决策 |
|---|---|---|---|---|
| X | 4 / 4 / 5 / 1 | 不计算 | 不计算 | 否决，补权利证据 |
| Y | 4 / 3 / 4 / 5 | 3.80 | 4.20 | 素材库优先；客户版先补干声 |
| Z | 4.5 / 5 / 4 / 4 | 4.50 | 4.23 | 客户内部试听优先；发布前仍做权利复核 |

Y 的修改单可写：补齐干声并核对起点，预计一个工作日后重测可改性与可用性；Z 的修改单可写：核对声音同意材料覆盖本次用途，权利复核完成前不公开发布。这样，分数没有停在排行榜，而是进入了下一步工作。

**归档字段。** 保存 Brief、提示、工具与模型版本、账号方案、种子、生成日期、导出格式、原文件哈希、对齐前后响度、匿名映射、随机顺序、两份原始评分、讨论记录、最终分、权重、否决理由、修改单、权利材料与条款快照及核对日。每次修改新建版本号，旧记录只读。

**验收。** 三个候选均有可追溯文件；两份评分在揭晓前独立完成；每个低分都有时间点或文件证据；至少执行过一次否决；加权与修改单可复算。ITU-R [BS.1116-3](https://www.itu.int/rec/R-REC-BS.1116-3-201502-I/en) 讨论音频系统小损伤的主观评价，[BS.1534-3](https://www.itu.int/rec/r-rec-bs.1534/en) 讨论中等质量等级的主观评价与 MUSHRA 方法；本实验借用其对照、隐藏参照和受控听测思路，但不是这两项标准测试，也不产生其统计结论。
:::

::: en
Do not rank generated outputs yet. First define the delivery, then examine every candidate under the same conditions. The following is a runnable evaluation experiment: prepare three candidates, align loudness, conduct a two-person blind review, score four dimensions separately, and turn the scores into revision tickets. All example numbers are teaching data, not test results.

## Why a total is not enough

“Four threes” does not mean four failures. Under the table below, three means the basic requirement is met and specific revision work remains. It is neither full marks nor an automatic veto. The problem with looking only at a total of twelve is that it hides what each candidate needs. Use two and four for intermediate cases, but attach evidence; do not quietly turn the scale into a percentage.

Missing rights evidence or stems that will not import cannot be compensated by a high usability score. Check vetoes first, then compare weighted scores. This rubric is a delivery sieve, not an artwork ranking, and it does not predict audience taste or commercial success.

```image
{"src":"assets/images/evaluation-rubric-heatmap.svg","alt":"可用性、可改性、一致性和权利四个维度分别按一分、三分、五分评估；任何一项为一分时暂停交付，并进行双人盲听。","alt_en":"Four dimensions—usability, editability, consistency and rights—are scored from one to five; any one-point score blocks delivery and triggers independent blind review.","caption":"自绘示意图：分数是筛子，不是法律意见或作品排名。","caption_en":"Original diagram: scores are a screening tool, not legal advice or a ranking of artworks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Four dimensions: define acceptance first

Before listening, turn the brief into checkable requirements: “thirty seconds, four sections, an ending that leaves room for voice-over, WAV plus stems.” Apply the same requirements to every candidate. Do not award bonus points because you like its sound.

| Dimension | 1: blocking | 3: basically usable | 5: directly usable | Evidence |
|---|---|---|---|---|
| Usability | Structure, intonation or artefacts prevent the intended use | The use works after trimming within the agreed edit budget | Enters post-production without content changes | Timestamp, section, monitoring device |
| Editability | A required asset is missing or will not open | Some required assets are delivered; the rest can be supplied | Required stems, MIDI, dry vocals, etc. are complete and aligned | File list, import screenshot |
| Consistency | A rerun cannot hold the fixed requirements | Requirements mostly hold, with occasional traceable drift | Reruns hold the requirements and metadata is reproducible | Prompt, seed, version, repeated outputs |
| Rights | Key evidence is missing or an unresolved use conflict remains | Evidence is filed; only registration not affecting the current use remains | Sources, terms and consent materials are complete and checked against the use | Filenames, terms version, check date |

The rights score measures file completeness and known risks; it is not legal advice. If licence scope, voice consent or sample provenance still raises a question that affects the current use, do not give three on instinct. Pause delivery and refer the issue to a qualified reviewer.

## Vetoes: stop versions that cannot ship

A one in any dimension stops delivery comparison for that candidate. Record “veto—reason—evidence or rebuild action.” Stems that cannot be aligned earn a one. Once corrected, score the corrected file as a new version; do not rewrite the old one as a three.

Some facts trigger a veto before scoring: wrong duration or language for the brief, a corrupt file, or an untraceable source. Never average these away. Passing the veto check only means comparison may continue; it does not mean the candidate has passed.

## Blind-listening procedure

Prepare candidates X, Y and Z from the same brief. Hold the tool, model version, prompt, duration and export format constant. If you compare different prompts, allow only one variable to change. Also save one rerun of each candidate with the same prompt and seed for the consistency check.

Someone who did not generate the files renames them and removes titles, model names and seed labels. That person keeps the mapping key. Both raters use the same headphones or speakers at the same level. Each person hears every file once in full, then repeats them in a random order set by the facilitator. Breaks are allowed; discussion is not. Reveal the mapping only after all scores and reasons are submitted.

Blind listening constrains sound judgement. Editability and rights are checked through files, but those files also receive anonymous IDs so a familiar brand cannot create a halo effect. If only one person is available, label the result as single-rater; do not present it as a two-person review.

## Loudness alignment: compare content, not level

A louder candidate is often mistaken for a better one. Measure integrated loudness over each listening copy, then apply clean gain to a common target. This exercise may use −18 LUFS, but that is an experiment setting, not a universal delivery standard. Keep the originals and their original measurements; never overwrite candidates.

Do not align peaks alone or compress one candidate separately. If gain would cause true-peak clipping, stop and make limited copies, documenting the processing and applying the same rule to every candidate. If consistent processing is impossible, lower the shared target. Check starts, endings and clipping after alignment. If differences remain, redo the alignment rather than score a loudness bias.

## Independent ratings and discrepancy review

Each rater records four scores and one locatable reason per score, such as “bass and kick collide at 01:12” or “stems start two beats after the full vocal.” Do not announce totals first or write “feels better” without a location.

After both submissions, compare item by item. Replay the same aligned excerpt and inspect the corresponding files whenever scores differ by two points or cross the three-point acceptance boundary. Determine whether the gap comes from different evidence or different interpretations of the scale. If unresolved, use the lower score and mark it “unresolved”; an average must not hide the disagreement. Keep both original sheets, the discussion outcome and the final score. Never delete the originals.

## Weight by use, after vetoes

Weight only after the veto check. For client delivery, this example uses usability 40%, editability 30%, consistency 20% and rights 10%. For a library, it uses 15%, 15%, 35% and 35%. Write the weights down before listening; do not adjust them after seeing results. For each candidate, multiply each final dimension score by its weight and sum, retaining two decimals.

When scores are close, do not claim statistical significance. Return to timestamped evidence, revision cost and delivery risk. If the use changes, save a new row with new weights rather than overwriting the earlier decision.

## Turn scores into revision tickets

Every deduction must lead to an action. Order tickets as “blocker → low score with high weight → low-cost fix.” Assign an owner, deadline and retest. Change one main variable at a time, retain the pre-change copy, and retest with the same brief, alignment rule and rubric.

| Trigger | Ticket wording | Acceptance check |
|---|---|---|
| Usability at 3 | Repair the artefact at the specified passage and re-export | Replay that timestamp and ten seconds on either side |
| Editability at 3 | Supply missing stems and align their starts and formats | Import them into a new DAW session |
| Consistency at 3 | Fix the template and metadata, then run three more times | All three satisfy the brief's hard requirements |
| Rights at 3 | Complete the registration file and recheck the terms version and use | Complete the file list and send it for rights review |

Never rewrite a rights ticket as “legally cleared.” It can say “materials assembled” or “awaiting professional review,” nothing stronger.

## Three-candidate exercise, worked scoring and archive

**Setup.** Generate X, Y and Z from one brief, with one same-seed rerun each. Align loudness, anonymise the files and randomise the order. After both raters submit independently, practise with the hypothetical data below. Replace it with your own records in a real exercise.

| Candidate | Rater | Usability | Editability | Consistency | Rights | Veto |
|---|---|---|---|---|---|---|
| X | A | 5 | 4 | 5 | 1 | Yes |
| X | B | 4 | 4 | 5 | 1 | Yes |
| Y | A | 4 | 3 | 5 | 5 | No |
| Y | B | 4 | 4 | 4 | 5 | No |
| Z | A | 5 | 5 | 4 | 3 | No |
| Z | B | 4 | 5 | 4 | 4 | No |

**Final scores after discrepancy review.** Both raters identify missing key provenance evidence for X, so rights stays at one and the candidate is vetoed despite its strong sound scores. Y's editability receives three from A and four from B. After replay and inspection, both settle on three because a required dry vocal is missing. Consistency receives five from A and four from B; because the rerun did not hold every fixed condition, both settle on four. Z's rights difference is settled against the file checklist at four; both raters give editability five.

| Candidate | Final four scores | Client weighted | Library weighted | Decision |
|---|---|---|---|---|
| X | 4 / 4 / 5 / 1 | Not calculated | Not calculated | Veto; obtain rights evidence |
| Y | 4 / 3 / 4 / 5 | 3.80 | 4.20 | Library priority; add dry vocal for client use |
| Z | 4.5 / 5 / 4 / 4 | 4.50 | 4.23 | Priority for internal client listening; rights review still precedes release |

Y's ticket can read: supply the dry vocal, verify its start point, and retest editability and usability in one working day. Z's ticket can read: verify that the voice-consent materials cover this use, and do not publish until the rights review is complete. The scores now drive work rather than sit on a leaderboard.

**Archive fields.** Save the brief, prompt, tool and model version, account plan, seed, generation date, export format, original file hashes, loudness before and after alignment, anonymity key, random order, both original score sheets, discussion notes, final scores, weights, veto reasons, revision tickets, rights materials, terms snapshots and check date. Give every revision a new version number and keep earlier records read-only.

**Acceptance.** All three candidates are traceable; both ratings were independent before reveal; every low score has a timestamp or file evidence; at least one veto was exercised; and the weighting and tickets can be recalculated. ITU-R [BS.1116-3](https://www.itu.int/rec/R-REC-BS.1116-3-201502-I/en) addresses subjective assessment of small impairments in audio systems, while [BS.1534-3](https://www.itu.int/rec/r-rec-bs.1534/en) addresses intermediate quality levels and the MUSHRA method. This experiment borrows ideas such as references, hidden comparison and controlled listening, but it is neither standard test and does not produce their statistical conclusions.
:::
