---
id: "lab-reference-audio-ab"
site: "ai"
cat: "B"
title: "参考音频 A/B 对照"
title_en: "Reference Audio A/B Test"
summary: "固定提示与种子，只改参考音频，判断它到底改变了什么。"
summary_en: "Hold prompt and seed fixed, change only the reference audio, and measure what actually changes."
level: "core"
tags: ["实测", "参考音频", "单变量", "对照", "盲听"]
tags_en: ["lab test", "reference audio", "single variable", "A/B test", "blind listening"]
alias: ["参考音频对照", "参考音频实测", "reference audio A/B"]
order: 297
example_mode: "references"
example_basis: "本页不用曲目试听当作能力证据，而以固定的输入清单、单变量对照流程、记录字段与可复核的判定线作为核查依据。"
instances: []
links: []
sources:
  - https://help.suno.com/en/
  - https://github.com/facebookresearch/audiocraft
  - https://stability.ai/guides/stable-audio-3-prompt-guide
updated: "2026-11-29"
---

::: zh
## 前提、目标与适用边界
本页面向已经能稳定跑通一次生成、并且有一小段有权使用的参考音频的人。目标是回答一个具体问题：在提示与种子不变时，换掉参考音频会不会改变结果，改变的是哪一类特征。先读[参考音频条件控制](../reference-audio-conditioning/)了解条件输入的基本流程，再读[参考与描述](../reference-vs-description/)区分参考音频和文字描述各自的作用。本页不提供任何模型的当前能力清单，也不把合成器示意当成模型输出证据。

```image
{"src":"assets/images/reference-audio-conditioning.svg","alt":"参考音频先确认权利和隐私，再分析可借鉴维度，按模型要求输入，生成后比较并记录差异。","alt_en":"Reference audio is cleared for rights and privacy, analysed for transferable traits, submitted in the model's required form, then compared and archived.","caption":"自绘示意图：参考音频是条件，不是复制许可证。","caption_en":"Original diagram: reference audio is a condition, not a copying licence.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 先把问题写成可检验的假设
把“参考音频更有用”改写成可判定的句子：固定提示、固定种子、固定生成次数，只把参考音频从甲换成乙，预期某项可观察特征出现稳定差异。假设必须包含输入、变量、观察项和通过线，否则事后无法判断是参考起了作用还是随机波动。一次只检验一个假设；若同时想测参考音频和提示措辞，就拆成两轮。相关排错顺序可参照[提示排错](../prompt-debugging/)。

## 准备输入：参考音频、提示与固定项
准备两段等长、等响度、格式一致的参考音频，并记录来源、授权、采样率、时长和片段位置。提示文本、随机种子、模型标识、参数与导出格式全部冻结成清单，复制到每一轮任务。参考音频先按[参考音频条件控制](../reference-audio-conditioning/)核对权利与隐私，未获准的素材不进入对照。样本尽量短，十到二十秒足够；过长的片段会引入结构差异，掩盖你真正想看的特征。

## 单变量 A/B 协议
按甲参考生成三轮，再按乙参考生成三轮，中间不改任何其他字段；两组交替进行，避免机器负载或账号状态随时间漂移。每轮保存输出文件、任务日志和参数快照。若平台无法固定种子，就增加每组样本数并在记录中标注不可控项，结论只写“在该入口与当次条件下观察到”，不外推。盲听比较前先做等响度处理，步骤见[盲听测试](../blind-listening-tests/)。

## 记录字段与判定线
每轮记录：日期、入口与模型版本、提示、种子、参考音频标识、采样率与时长、参数、输出文件名与哈希、主观观察项。判定线写成可勾选的条件，例如“三组中有两组以上在指定特征上被独立听者一致选出，且响度差小于一 LU”。未达到就记录为“未观察到稳定差异”，不要改写成“参考无效”。评分维度可沿用[生成结果评估量表](../evaluation-rubric/)，但不要把量表分数当成权利或能力证明。

## 一次完整案例：换参考不换提示
设定一段十五秒的木吉他参考与一段同长度的电子鼓参考，提示只写“三十秒器乐，无歌词”。甲组三轮偏原声质感，乙组三轮偏电子质感，记录到速度、音色、混响尾音三个观察项。若独立听者能在去掉文件名后稳定分组，说明参考音频在该入口当次条件下对音色维度的指向有效；若分组混乱，先检查响度和文件名泄露，再决定是否增加样本。这个结论只针对该次输入与版本，见[可复现性](../reproducibility/)。

## 失败案例与排查
常见失败有四类。参考音频没被读取：导出日志里看不到参考文件标识，先查格式、时长和上传限制。结果差异来自响度而非音色：先做等响度再听。文件名或顺序泄露：去标识并随机排序后重听。提示里写了互为冲突的指令：回到[提示排错](../prompt-debugging/)逐层排查。任何一类都无法靠多生成几轮解决，先修流程再继续。

## 权利、隐私与证据边界
参考音频是条件，不是复制许可证。上传前核对素材来源、声音授权、模型条款与地区限制；客户音频优先走本地或明确不留存的路径，相关条款按核验日 2026-11-29 重新确认。声音相关参考另见[声音授权链](../voice-cloning-consent/)。本页记录的是你自己的对照结果，不能替代官方规格说明，也不能作为对他人作品的风格复刻许可。

## 练习与验收标准
选两段你有权使用的参考音频，按上面的协议各做三轮，提交一份对照记录：冻结清单、六轮文件与哈希、观察项、独立听者分组结果、判定线与结论。验收不看哪组“更好听”，而看流程是否可复核：另一个人拿同一清单能重跑并得到同方向的观察，未通过的条件被如实记录。完成后把结论写成一句带日期和版本的话，而不是永久承诺。
:::

::: en
## Prerequisites, goal and scope
This page is for readers who can already complete one generation run and hold a short, cleared reference recording. The goal is one concrete question: with prompt and seed held fixed, does swapping the reference change the result, and which observable traits change? Read [reference audio conditioning](../reference-audio-conditioning/) for the basic input flow and [reference versus description](../reference-vs-description/) for the difference between audio references and words. No current capability list is offered here, and a synthesizer sketch is never treated as model-output evidence.

```image
{"src":"assets/images/reference-audio-conditioning.svg","alt":"参考音频先确认权利和隐私，再分析可借鉴维度，按模型要求输入，生成后比较并记录差异。","alt_en":"Reference audio is cleared for rights and privacy, analysed for transferable traits, submitted in the model's required form, then compared and archived.","caption":"自绘示意图：参考音频是条件，不是复制许可证。","caption_en":"Original diagram: reference audio is a condition, not a copying licence.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Turn the question into a testable hypothesis
Rewrite "reference audio is more useful" into a decidable statement: freeze prompt, seed, model and settings, swap only reference A for reference B, and expect a stable difference in one named trait. A hypothesis must name inputs, variable, observation and pass line; otherwise hindsight cannot separate the reference from random variation. Test one hypothesis at a time. If you also want to test prompt wording, run a second round. For fault isolation see [prompt debugging](../prompt-debugging/).

## Prepare inputs: reference, prompt and frozen fields
Prepare two references of equal length, level and format, logging source, permission, sample rate, duration and clip position. Freeze prompt text, seed, model identifier, settings and export format into a checklist copied into every run. Clear each reference for rights and privacy under [reference audio conditioning](../reference-audio-conditioning/); unclear material never enters the test. Keep clips short: ten to twenty seconds is enough, because longer clips add structural differences that mask the trait you are watching.

## The single-variable A/B protocol
Generate three runs with reference A, then three with reference B, changing nothing else; alternate the two groups so machine load or account state does not drift with time. Save every output, task log and settings snapshot. If the entry point cannot fix a seed, increase the number of samples and mark the uncontrolled field in the log; then state the finding only for that entry point on that date, not in general. Level-match before blind comparison, following [blind listening tests](../blind-listening-tests/).

## Record fields and pass line
Log per run: date, entry point and model version, prompt, seed, reference identifier, sample rate and duration, settings, output file and hash, and the observation notes. Write the pass line as a checkable condition, for example "at least two of three runs are consistently picked by independent listeners on the named trait, with level difference below one LU". If the condition is not met, record "no stable difference observed" rather than rewriting it as "the reference does nothing". The [generation evaluation rubric](../evaluation-rubric/) supplies dimensions, but a rubric score is not rights or capability proof.

## Worked case: change reference, keep prompt
Take a fifteen-second acoustic-guitar reference and a fifteen-second electronic-drum reference, with a prompt that only says "thirty-second instrumental, no lyrics". Group A returns three runs leaning acoustic, group B three leaning electronic, with observations on tempo, timbre and reverb tail. If listeners can group the de-identified files consistently, the reference directed timbre under that entry point and those settings; if grouping falls apart, check level and filename leaks before adding samples. The conclusion is bound to that input and version; see [reproducibility](../reproducibility/).

## Failure cases and troubleshooting
Four failures are common. The reference was not read: the log shows no reference identifier, so check format, length and upload limits. The difference is loudness rather than timbre: level-match before listening. Names or ordering leaked: de-identify, randomise and listen again. The prompt contains conflicting instructions: return to [prompt debugging](../prompt-debugging/) and isolate layer by layer. None of these is fixed by generating more takes; repair the procedure first.

## Rights, privacy and evidence boundary
A reference is a condition, not a copying licence. Before upload, check source, voice consent, model terms and territory; route client audio through local or explicitly non-retaining paths and recheck terms on the verification date 2026-11-29. Voice-related references are covered by [voice consent chain](../voice-cloning-consent/). These records describe your own comparison; they do not replace official specifications and do not license stylistic imitation of another work.

## Exercise and acceptance criteria
Pick two references you are cleared to use, run three takes each under the protocol above, and submit one comparison record: frozen checklist, six files with hashes, observation fields, listener grouping result, pass line and conclusion. Acceptance does not depend on which set sounds better; it depends on reproducibility, so another person using the same checklist should reach the same direction of finding, with failed conditions recorded honestly. Finish by writing the conclusion as one dated, version-bound sentence rather than a permanent promise.
:::
