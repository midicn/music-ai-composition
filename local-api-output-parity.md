---
id: "local-api-output-parity"
site: "ai"
cat: "A"
title: "本地与 API 输出对照"
title_en: "Local and API Output Parity"
summary: "用同输入单变量对照，核查本地与 API 输出是否可复核。"
summary_en: "Use same-input, one-variable comparisons to check whether local and API outputs are reviewable."
level: "core"
tags: ["本地模型", "API", "对照实测", "单变量", "可复现"]
tags_en: ["local models", "API", "comparison test", "one variable", "reproducibility"]
alias: ["本地 API 对照", "输出对照", "output parity"]
order: 286
links: []
example_mode: "references"
instances: []
example_basis: "本页是流程实测条目，不用曲目试听或浏览器合成音冒充模型能力证据，改用固定输入、单变量记录、版本信息与自绘评分量表支撑结论。"
sources:
  - https://huggingface.co/docs/diffusers/en/using-diffusers/reusing_seeds
  - https://github.com/facebookresearch/audiocraft
  - https://github.com/facebookresearch/demucs
updated: "2026-11-29"
---

::: zh
## 读者前提与学习目标

本地模型和云端 API 常被当成两条可以互相替换的路线，但同一提示、同一参数在两端未必给出同一结果。这个页面教你做一件有限且可核查的事：在受控条件下比较两端的输出，并判断差异来自模型、参数、服务实现还是随机性。学完应能给出一份让别人照着就能重跑的对照记录。

前提是你已经能分别在本地和 API 各跑通一次最小任务。若还没建立统一任务单，先读[批量生成与队列](../batch-generation-queue/)和[云端与本地模型](../cloud-vs-local-models/)。本页不冒充任何模型输出，也不把浏览器合成音当作能力证据；所有易变事实按 2026-11-29 核验。

```image
{"src":"assets/images/evaluation-rubric-heatmap.svg","alt":"可用性、可改性、一致性和权利四个维度分别按一分、三分、五分评估；任何一项为一分时暂停交付，并进行双人盲听。","alt_en":"Four dimensions—usability, editability, consistency and rights—are scored from one to five; any one-point score blocks delivery and triggers independent blind review.","caption":"自绘示意图：分数是筛子，不是法律意见或作品排名。","caption_en":"Original diagram: scores are a screening tool, not legal advice or a ranking of artworks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 对照的目的与边界

对照要回答的是可复核性，不是谁更好听。一个结果如果能靠输入、版本、参数和随机条件重建，它就适合进入工程流程；如果每次都要靠运气复现，再好听也不适合批量生产。量表分数是筛选工具，不是作品排名，更不是法律意见。

边界要先写清。两端模型标识可能不同，参数名也可能不同；把“看起来一样”的参数当成同一变量，是对照最常见的错误。凡是不能确认等价的项，一律记为未知，不记为相同。结论只覆盖你实测的这一次输入和这一组版本，不外推到整个产品。

## 可执行步骤：建立最小对照

第一步，固定输入。选一段你有权使用、时长不超过二十秒的素材或一个短提示，保存原始文件与哈希。两端使用同一份输入副本，不做隐式重采样或裁剪；若某端必须转换格式，把转换步骤写成可复现的操作并记录参数。

第二步，固定记录字段。每次运行至少记录任务 ID、输入哈希、模型或检查点标识、代码或接口版本、全部参数、随机种子、运行时间、输出文件路径、输出哈希和错误类别。缺字段的运行不计入对照。

第三步，先测本地端的可复现性。固定全部条件，连续跑三次，比较输出哈希和结构描述。如果本地自身都无法复现，先解决本地环境问题，不要急着和 API 比较。

第四步，再测 API 端的可复现性。用同样方式连续跑三次，确认服务端在相同请求下是否稳定。若服务端不保证完全一致，把一致性结论写成区间描述，而不是要求是或否。

第五步，只改一个变量做对照。确认两端各自稳定后，才进入正式比较。

## 输入与单变量协议

协议的核心是同输入、一次只改一个变量。把变量分成四层：输入层、约束层、模型层、随机层。每次运行只动其中一层的一项，其余全部冻住。

输入层包括提示文本、参考音频、歌词、MIDI 或和弦。约束层包括时长、段落、调性、导出格式和候选数。模型层是模型标识、检查点、代码或接口版本。随机层是种子、采样步数和温度类参数。

建议的对照矩阵是：固定种子和参数，分别用本地与 API 跑同一输入各三次；随后固定模型层，只把种子换成第二个值各跑一次；再固定种子，只把时长参数改一档各跑一次。三轮分别回答输出是否稳定、随机性影响多大、参数变化是否被两端同样响应。把模型差异和随机差异混在一轮里，就得不到可解释的结论。

## 记录字段与评分量表

记录表按列填写：任务 ID、变量层、被改的变量、其余冻结项、运行端、模型标识、版本、种子、参数、输出哈希、输出时长、结构检查、文件检查、错误类别。结构检查看段落顺序和落点是否在预期位置；文件检查看采样率、位深、声道、起点对齐与能否在另一台机器打开。

评定量表取四个维度，各按一分、三分、五分记录。可用性看是否有至少一条能进入后续流程的结果；可改性看分轨、MIDI 或事件是否可编辑；一致性看同条件下重复运行的可复核程度；权利看输入来源、输出商用、地区与披露是否有据可查。任何一项为一分就暂停交付，交双人盲听复核，不能用其他高分抵消。

分数必须附证据短句。写一致性四分，就要注明三次运行的哈希关系或结构差异；写权利三分，就要注明哪一项仍在等待书面确认。没有证据的分数不计入结论。

## 具体案例：同一提示的本地与 API

设定一个可核查的练习：一段十二秒器乐提示，要求前两秒进入主题、第八秒有一次明显落点、尾音干净、导出立体声 WAV。本地端使用你已锁版本的开放权重模型，API 端使用你账号当前可用的对应入口；两端参数只取能确认等价的那些，其余记未知。

第一轮固定种子与参数，两端各跑三次。记录三次输出哈希是否一致，并逐条听结构落点。若本地三次一致而 API 三次不一致，结论写 API 端在本次条件下未表现出可复现性，而不是写 API 更差。

第二轮只改种子，两端各跑一次。比较落点是否仍在第 24 秒对应的相对位置、尾音长度是否漂移。第三轮只改时长参数一档，看两端是否同样响应。三轮做完，你能得到一张表，明确哪些差异来自随机、哪些来自参数、哪些无法归类只能记未知。

## 失败案例与排查

失败一，把不同模型当成同一变量。表现为对照结论一会儿本地赢一会儿 API 赢。排查方法是核对两端模型标识与版本；正确做法是把模型层差异作为单独一轮，不与随机层混跑。

失败二，输入被隐式改写。表现为一端输出时长对不上，查不到原因。排查方法是比对两端实际收到的输入哈希与采样率；正确做法是把格式转换写成显式步骤并记录参数。

失败三，把浏览器合成音当证据。表现为用示意波形声称某端能输出某结构。排查方法是检查证据来源是否来自真实运行记录；正确做法是只用真实导出的文件与日志，合成器示意只能解释概念。

失败四，用平均分掩盖硬失败。表现为权利项为一分却因为可用性五分被放行。排查方法是逐维检查最低分；正确做法是任何一项一分即暂停交付。

## 练习：完成一次输出对照

选一段不超过二十秒的输入，按协议跑三轮：同种子同参数各三次、只改种子各一次、只改时长一档各一次。每轮填完整记录表，四个维度打分并附证据短句。再用另一台机器打开所有输出文件，确认文件检查结论不是本机特有。

练习中至少人为制造一次隐式格式转换，并在记录中标出它是如何被发现的。最后写一段不超过五行的结论，分别说明输出稳定性、随机影响、参数响应和无法归类的未知项。

## 通过线与验收标准

通过线是：每次运行字段齐全；每轮只改一个变量；两端各自先通过三次重复检查；四维度分数都附证据；任一项一分时明确写暂停并安排双人盲听；所有结论限定在实测的输入与版本范围；没有把合成示意或宣传材料当实测证据。达到这些，对照才算可复核。相关方法见[生成结果评估量表](../evaluation-rubric/)与[盲听测试](../blind-listening-tests/)。
:::

::: en
## Reader prerequisites and learning goals

Local models and cloud APIs are often treated as interchangeable routes, yet the same prompt and settings may not yield the same result on each. This page teaches a limited, checkable task: compare outputs under controlled conditions and decide whether a difference came from the model, the settings, the service implementation or randomness. By the end you should produce a record another person can rerun.

You must already be able to complete one minimal task on each side. If you have no shared task schema yet, read [batch generation and queues](../batch-generation-queue/) and [cloud versus local models](../cloud-vs-local-models/). This page does not impersonate any model output and does not use browser-synthesized audio as capability evidence. All volatile facts are dated 2026-11-29.

```image
{"src":"assets/images/evaluation-rubric-heatmap.svg","alt":"可用性、可改性、一致性和权利四个维度分别按一分、三分、五分评估；任何一项为一分时暂停交付，并进行双人盲听。","alt_en":"Four dimensions—usability, editability, consistency and rights—are scored from one to five; any one-point score blocks delivery and triggers independent blind review.","caption":"自绘示意图：分数是筛子，不是法律意见或作品排名。","caption_en":"Original diagram: scores are a screening tool, not legal advice or a ranking of artworks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Purpose and boundary of the comparison

The question is reviewability, not which result sounds better. A result that can be rebuilt from inputs, versions, settings and random conditions is fit for an engineering workflow; one that needs luck to reproduce is not, however pleasant it sounds. Scores are a screening tool, not a ranking of artworks and not legal advice.

Set boundaries first. Model identifiers may differ and parameter names may differ; treating parameters that merely look alike as the same variable is the most common error in a comparison. Anything you cannot confirm as equivalent is recorded as unknown, never as identical. Conclusions cover only the input and versions you tested and are not extrapolated to a whole product.

## Executable steps: build the smallest comparison

Step one, fix the input. Choose a short piece of material or a short prompt you are allowed to use, no longer than twenty seconds, and save the original file plus its hash. Both sides use the same copy with no implicit resampling or trimming; if one side requires a format conversion, write it as a reproducible operation and log its settings.

Step two, fix the record fields. Every run logs at least task ID, input hash, model or checkpoint identifier, code or API version, all settings, random seed, run time, output path, output hash and error class. A run missing a field does not count.

Step three, test local reproducibility. With everything fixed, run three times and compare output hashes and structural descriptions. If local cannot reproduce itself, fix the local environment before comparing with an API.

Step four, test API reproducibility the same way, three times. If the service does not guarantee identical results, write the consistency conclusion as a range rather than a yes or no.

Step five, change exactly one variable for the formal comparison. Only after both sides are stable on their own.

## Input and one-variable protocol

The protocol is same input, one variable at a time. Split variables into four layers: input, constraints, model and randomness. Each run changes one item in one layer and freezes everything else.

The input layer covers prompt text, reference audio, lyrics, MIDI or chords. The constraints layer covers duration, sections, key, export format and candidate count. The model layer is the model identifier, checkpoint and code or API version. The randomness layer covers seed, sampling steps and temperature-like settings.

The suggested matrix is: fixed seed and settings, three runs each side on the same input; then freeze the model layer and change only the seed for one run each; then freeze the seed and move the duration setting by one step for one run each. The three rounds answer whether output is stable, how much randomness matters and whether both sides respond the same way to a setting. Mixing model differences with random differences in one round destroys interpretability.

## Record fields and rating scale

Fill the record table in columns: task ID, variable layer, changed variable, frozen items, execution side, model identifier, version, seed, settings, output hash, output duration, structure check, file check and error class. The structure check asks whether section order and hits land where expected; the file check asks about sample rate, bit depth, channels, start alignment and whether the file opens on another machine.

Use four dimensions scored one, three or five. Usability asks whether at least one result can enter the next stage; editability asks whether stems, MIDI or events can be edited; consistency asks how reviewable repeated runs are under fixed conditions; rights asks whether input source, commercial output, territory and disclosure have evidence. Any one-point score blocks delivery and goes to independent blind review; a high score elsewhere cannot offset it.

Every score carries a short evidence note. A consistency score of four states the hash relationship or structural differences across three runs; a rights score of three states which item still awaits written confirmation. Scores without evidence do not enter the conclusion.

## Concrete case: one prompt, local and API

Use a checkable exercise: a twelve-second instrumental prompt with a theme in the first two seconds, a clear hit at second eight, a clean tail and a stereo WAV export. Use a version-pinned open-weight model locally and the corresponding entry point currently available on your account for the API; take only settings you can confirm as equivalent on both sides and mark the rest unknown.

Round one fixes seed and settings with three runs each side. Record whether the three hashes match and listen to each hit placement. If local is stable across three and API is not, write that the API showed no reproducibility under these conditions rather than that the API is worse.

Round two changes only the seed, one run each side. Check whether the hit still sits at the expected relative position and whether tail length drifts. Round three changes only the duration setting by one step and checks whether both sides respond alike. With three rounds done, a table states which differences came from randomness, which from settings and which remain unclassifiable as unknown.

## Failure cases and troubleshooting

Failure one, treating different models as one variable. Symptom: the verdict flips between local and API. Check by verifying identifiers and versions on both sides; the fix is to make the model layer its own round, never mixed with randomness.

Failure two, silently rewritten input. Symptom: one side's output duration does not match and no cause appears in logs. Check by comparing the actual input hash and sample rate received by each side; the fix is an explicit conversion step with recorded settings.

Failure three, using browser-synthesized audio as evidence. Symptom: an illustrative waveform is used to claim a structural capability. Check whether evidence comes from real run records; the fix is to use only exported files and logs, with synthesizer illustrations reserved for explaining concepts.

Failure four, averaging away a hard failure. Symptom: a rights score of one is released because usability scored five. Check the lowest score in each dimension; the fix is to block delivery whenever any dimension scores one.

## Exercise: complete one output comparison

Choose an input no longer than twenty seconds and run three rounds under the protocol: three runs each side with fixed seed and settings, one each with only the seed changed, and one each with the duration moved by one step. Fill the full record table every time, score all four dimensions with evidence notes. Open every output on another machine so the file check is not specific to yours.

During the exercise, deliberately introduce one implicit format conversion and note in the record how you detected it. Finish with a conclusion of no more than five lines covering output stability, random effects, setting response and the unknowns you could not classify.

## Pass line and acceptance criteria

Pass when every run has complete fields; each round changes one variable; both sides first pass their own three-run check; all four dimension scores carry evidence; a one-point score explicitly blocks delivery and routes to blind review; every conclusion is limited to the input and versions tested; and no synthetic illustration or promotional material is used as measured evidence. At that point the comparison is reviewable. See the [generation evaluation rubric](../evaluation-rubric/) and [blind listening tests](../blind-listening-tests/).
:::
