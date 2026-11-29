---
id: "lab-vocal-intelligibility"
site: "ai"
cat: "E"
title: "人声清晰度实测"
title_en: "Vocal Intelligibility Test"
summary: "去标识、等响度后让独立听者转写歌词，定位听不清的原因。"
summary_en: "Level-match and de-identify takes, then ask independent listeners to transcribe lyrics and locate failures."
level: "core"
tags: ["实测", "人声", "清晰度", "盲听", "转写"]
tags_en: ["lab test", "vocals", "intelligibility", "blind listening", "transcription"]
alias: ["人声清晰度实测", "歌词听清测试", "vocal intelligibility"]
order: 301
example_mode: "references"
example_basis: "本页不用曲目试听当作能力证据，而以歌词文本、独立转写记录、单变量音轨对照与可复核的通过线作为核查依据。"
instances: []
links: []
sources:
  - https://www.itu.int/rec/R-REC-BS.1116-3-201502-I/en
  - https://help.suno.com/en/
  - https://github.com/facebookresearch/demucs
updated: "2026-11-29"
---

::: zh
## 前提、目标与适用边界
本页面向要判断 AI 人声能否被听清的人。目标是检验一件可测的事：在相同伴奏、相同响度和去标识条件下，听者能否准确转写歌词，错误集中在哪些词。先读[歌词清晰度](../lyric-intelligibility/)了解影响因素，再用[发音检查表](../vocal-pronunciation-checksheet/)做逐词标注。本页不提供任何模型的当前演唱能力清单，也不把合成器人声示意当模型输出证据。

```image
{"src":"assets/images/blind-listening-protocol.svg","alt":"盲听流程依次经过等电平样本、去标识随机排序、独立打分、揭盲核对和归档，旁边标出响度差、文件名泄露和自评三种常见失效。","alt_en":"A blind-listening flow moves through level-matched samples, de-identification, random ordering, independent scoring, unblinding and archiving, with three common failures marked.","caption":"自绘示意图：先去掉名字和预期，再讨论哪一条更好。","caption_en":"Original diagram: remove names and expectations before judging which take is better.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 清晰度要怎么定义
把“听得清”拆成两个可记录指标：逐词转写正确率，以及需要重复播放才能确定的词数。只用“好听”“清楚”这类形容词无法复核。测试前选定语言、口音与歌词文本，必要时把伴奏单独提供，让人声与伴奏分别评估。方法可参考[盲听测试](../blind-listening-tests/)的等电平与去标识步骤；评测维度见[生成结果评估量表](../evaluation-rubric/)。一次只测一个条件，避免把口音与音质混在一起。

## 准备样本与固定项
准备同一段歌词的多个候选、原始歌词文本、伴奏与纯人声版本。冻结清单包含音轨组合、响度对齐目标、播放设备、试听次数、听者语言背景与是否允许重复播放。伴奏分离可用[分轨分离工具](../stem-separation-tools/)的方法，但记录工具版本并说明分离后的伪影可能影响判断。母语者审听安排见[口音与语言](../accent-and-language/)；声音相关授权见[声音授权链](../voice-cloning-consent/)。

## 单变量协议：只改一个因素
第一轮固定伴奏与响度，只比较不同候选的人声；第二轮只把音轨组合改成纯人声，其余条件不变。若还想测伴奏掩蔽，就另起第三轮，只改伴奏电平。每轮把样本去标识、随机排序，听者独立转写，不互相讨论，也不看候选来源。先对齐响度再做转写，因为响度差会被误当成清晰度差。分轨层次的处理见[合成人声](../synthetic-vocals/)。一次只改一个因素，结论才能指向那个因素。

## 记录字段与通过线
每条记录包含样本标识、歌词文本、听者编号与语言背景、试听次数、转写结果、错误词位置与类型。通过线写成条件，例如“至少三位独立听者在同一条件下逐词转写正确率达到项目约定比例，且需要重复播放的词不超过约定数量”。阈值由项目规格决定，不在本页固定。揭盲前先冻结记录，揭盲后只核对来源，不修改转写。量表分数是筛子，不是法律意见或作品排名。

## 具体案例：同歌词两种演唱
一段中文副歌有两个候选，音轨、响度与顺序都对齐后交给三位母语者转写。甲候选错误集中在两个连续辅音，乙候选错误分散且与伴奏鼓点重合。第二轮只换成纯人声，乙候选错误明显减少，说明问题主要是伴奏掩蔽而非咬字。若不做这层对照，很容易把伴奏问题归咎于模型演唱。结论只针对该歌词、该语言与当次版本，核验日写 2026-11-29。

## 失败案例与排查
常见失败包括响度未对齐、文件名泄露来源、让制作人本人给自己候选打分、听者互相讨论后趋于一致、以及用非母语者判断细微辅音。逐项回到冻结清单，一次只恢复一个变量。分离伴奏若带来金属声伪影，会额外干扰转写，要在记录中标注。不要为了通过测试而反复重听同一段并逐字纠正；那测的是记忆，不是清晰度。

## 声音权利与证据边界
转写正确率说明可懂度，不说明声音授权、歌词版权或输出商用权利。使用真人声音做参考或克隆前，按核验日 2026-11-29 核对主体、范围、用途与撤回方式，见[声音授权链](../voice-cloning-consent/)。本页结果来自你自己的听测，是流程证据，不是某模型演唱能力的普遍结论，也不能替代正式的语言审校。

## 练习与验收标准
选一段有权使用的歌词和两个候选，按协议完成两轮转写测试，第二轮只改一个变量。提交歌词文本、去标识样本、听者记录、错误清单与结论。验收要求：至少三位独立听者按同一清单完成转写；响度对齐与随机顺序可复验；结论写成带日期、语言与版本的一句话。做到这些，人声清晰度才从主观印象变成可复核的交付证据。
:::

::: en
## Prerequisites, goal and scope
This page is for readers deciding whether AI vocals can be understood. The goal is a measurable question: under the same accompaniment, matched level and de-identified condition, can listeners transcribe the lyrics accurately, and which words fail? Read [lyric intelligibility](../lyric-intelligibility/) for contributing factors and use the [pronunciation checklist](../vocal-pronunciation-checksheet/) for word-level annotation. No current vocal capability list is offered here, and a synthesized vocal sketch is never model-output evidence.

```image
{"src":"assets/images/blind-listening-protocol.svg","alt":"盲听流程依次经过等电平样本、去标识随机排序、独立打分、揭盲核对和归档，旁边标出响度差、文件名泄露和自评三种常见失效。","alt_en":"A blind-listening flow moves through level-matched samples, de-identification, random ordering, independent scoring, unblinding and archiving, with three common failures marked.","caption":"自绘示意图：先去掉名字和预期，再讨论哪一条更好。","caption_en":"Original diagram: remove names and expectations before judging which take is better.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Defining intelligibility
Split "clear enough" into two recordable measures: word-by-word transcription accuracy, and the number of words that need a second play to resolve. Adjectives such as "nice" or "clear" cannot be reviewed. Before testing, fix language, accent and lyric text, and where useful supply the accompaniment separately so voice and backing can be assessed apart. Follow the level-matching and de-identification steps in [blind listening tests](../blind-listening-tests/); dimensions come from the [generation evaluation rubric](../evaluation-rubric/). Test one condition at a time so accent is not mixed with audio quality.

## Prepare samples and frozen fields
Prepare several candidates of the same lyric, the original lyric text, the backing and a vocal-only version. Freeze a checklist with stem combination, loudness target, playback device, number of listens, listener language background and whether repeats are allowed. Backing separation can follow [stem separation tools](../stem-separation-tools/), but record the tool version and note that separation artefacts may affect judgement. For native-speaker review see [accent and language](../accent-and-language/); for voice permission see [voice consent chain](../voice-cloning-consent/).

## One-variable protocol: change one factor
In round one, fix accompaniment and level and compare vocal candidates only; in round two, change only the stem combination to vocal-only and keep everything else. If masking is also of interest, add a third round that changes only accompaniment level. In every round, de-identify and randomise samples; listeners transcribe independently, do not discuss and do not see candidate origins. Level-match before transcription because loudness difference is easily mistaken for clarity. For stem-level treatment see [synthetic vocals](../synthetic-vocals/). One factor at a time lets the conclusion point at that factor.

## Record fields and pass line
Each record holds sample identifier, lyric text, listener number and language background, number of listens, transcription, error word positions and error types. Write the pass line as a condition, for example "at least three independent listeners reach the project's transcription accuracy under the same condition, with no more than the agreed number of words needing a repeat". The threshold comes from the project specification, not from this page. Freeze records before unblinding; after unblinding, only check origins and never edit transcripts. A rubric is a screening tool, not legal advice or a ranking of artworks.

## Worked case: same lyric, two deliveries
A Chinese chorus has two candidates. With stems, level and order aligned, three native speakers transcribe them. Candidate A fails on two consecutive consonants; candidate B fails in scattered words that coincide with drum hits. In round two, only the vocal-only stem is used, and candidate B's errors drop markedly, pointing to accompaniment masking rather than diction. Without that comparison, the drum problem would be blamed on model singing. The finding applies only to that lyric, language and version, dated 2026-11-29.

## Failure cases and troubleshooting
Common failures include unmatched levels, leaked filenames, the producer scoring their own candidate, listeners converging after discussion, and non-native listeners judging fine consonants. Return to the frozen checklist and restore one variable at a time. If separation adds metallic artefacts, note them because they add extra transcription noise. Do not replay the same line repeatedly and correct it word by word to pass the test; that measures memory, not clarity.

## Voice rights and evidence boundary
Transcription accuracy describes intelligibility, not voice consent, lyric copyright or commercial rights. Before using a real voice as reference or for cloning, check subject, scope, use and withdrawal on verification date 2026-11-29, following [voice consent chain](../voice-cloning-consent/). Results here come from your own listening test: process evidence, not a general claim about a model's singing, and not a replacement for formal language review.

## Exercise and acceptance criteria
Pick a cleared lyric and two candidates, run two transcription rounds under the protocol, changing one variable in round two. Submit the lyric text, de-identified samples, listener records, error list and conclusion. Acceptance requires at least three independent listeners working from the same checklist, verifiable level matching and random order, and a conclusion written as one dated sentence with language and version. Only then is vocal clarity a reviewable delivery record.
:::
