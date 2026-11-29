---
id: "lab-prompt-one-variable"
site: "ai"
cat: "B"
title: "提示词单变量对照"
title_en: "Prompt One-variable Test"
summary: "同输入一次只改一个提示变量，靠记录而非感觉判断改动是否有效。"
summary_en: "Change one prompt variable per run from the same input and judge the effect by records, not intuition."
level: "core"
tags: ["提示词", "单变量", "对照", "实测"]
tags_en: ["prompt", "one variable", "controlled test", "measurement"]
alias: ["提示词单变量测试", "提示对照实验", "one variable prompt test"]
order: 295
links: []
sources:
  - https://huggingface.co/docs/diffusers/en/using-diffusers/reusing_seeds
  - https://help.suno.com/en/
  - https://stability.ai/guides/stable-audio-3-prompt-guide
updated: "2026-11-29"
example_mode: "references"
example_basis: "本页用同输入一次只改一个变量的对照流程作证据，记录提示版本、种子与结果差异；不冒充模型输出，浏览器合成与示意音不构成模型能力证据。"
---

::: zh
## 读者前提与学习目标

改提示词最常见的问题是同时改好几处，结果好了却不知道是哪处起作用，坏了也不知道该退哪一步。这一页是实测条目，面向已经能调用一个生成入口、能保存每次输入与输出的人。读完应能固定除一个变量以外的全部条件，设计对照轮次，记录可复核的字段，并按事先写好的判定规则判断这次改动是否有效。目标是让提示修改可追溯，不是证明某个提示词模板万能。

## 本页的证据边界

本页所有结论来自你自己的对照记录，不来自宣传页、示例截图或浏览器合成音。浏览器里实时合成的声音只解释流程，不是模型输出，也不能证明某入口具备某项能力。示例提示里的方括号是变量标记，不是跨模型通用语法；某入口是否支持某种写法要按当前文档核验。输出的权利与商用范围按使用条款单独核对，提示写得再好也不等于取得权利。易变功能与价格按 2026-11-29 核验日记录，过期重新核对。

```image
{"src":"assets/images/prompt-debugging.svg","alt":"提示排错按输入、约束、模型、随机四层排查，先检查输入有效性，再排查约束冲突，随后核对模型能力，最后用固定随机条件做对照。","alt_en":"Prompt debugging proceeds through input, constraints, model and randomness: validate inputs, resolve conflicting instructions, check model capability and run controlled comparisons.","caption":"自绘示意图：逐层定位问题，记录模型版本与参数，避免凭感觉反复修改。","caption_en":"Original diagram: isolate faults layer by layer and record model versions and parameters instead of revising by intuition.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 输入与变量

固定输入写清七件事：生成入口与账号档位、模型或检查点标识、使用地区、提示全文、非提示参数、随机种子、以及导出格式。变量只从提示内部挑一个维度，例如乐器数量、段落顺序、人声有无、速度数值或排除项；每次只动这一处，措辞长度尽量不变。若入口支持固定种子，就固定它；若不支持，就把同一提示重复三次取一致项，并把随机性写进记录。基线记为 A0，第一轮改动记为 B1，第二轮从 A0 另起记为 B2，不允许在 B1 上叠加第二个变量后当成新变量证据。

## 记录字段

每次运行至少记十一项：运行编号、模型与版本、账号档位与地区、提示全文与改动位置、非提示参数、种子值、运行时间、输出文件校验值、结构是否符合预期、音质或可改性问题、以及权利或条款备注。结构字段写可观察事实，例如是否出现桥段、是否在第二十秒落点，不写“更好听”。音质问题写具体位置，例如第二节人声破音。权利备注记下核验过的条款链接与日期。记录表与音频一起归档，别人应能只凭记录表重跑。

## 可执行步骤

第一步，写清本次要回答的问题，例如“把铺底从两个减到一个是否能减少掩蔽”，只保留一个变量。第二步，建立基线 A0，按固定条件生成两到三次，确认结果波动范围。第三步，改第一个变量的一个档位得到 B1，其余文字、参数、种子完全相同。第四步，按同样条件生成 B1 两到三次，与 A0 做随机对照，隐藏版本名。第五步，先按结构字段判断，再看音质字段，最后才看整体偏好。第六步，回到 A0 另起 B2，测试第二个变量，不在 B1 上叠加。第七步，按判定规则写下有效、无效或不确定，并给出下一轮建议。第八步，归档提示版本、记录表与全部输出文件。

## 具体案例：铺底数量是否减少掩蔽

虚构项目有一段 30 秒器乐，基线提示写两个铺底层加鼓与贝斯，问题是在中段听不清主音。问题被写成一句：把铺底从两层减到一层，是否能减少掩蔽。A0 用原提示、固定种子与固定参数生成三次，三次都在第 12 至 18 秒出现主音后退。B1 只把提示里的铺底数量从两层改为一层，其余措辞、参数与种子不动，同样生成三次；三次中主音后退都不明显。随机对照请两名听者指出主音更清楚的版本，两人都能指出 B1。结论写“本入口在本设置下，减少一层铺底与改善主音可懂度相关”，不写“少铺底一定更好”，也不把结果外推到其他模型。

## 失败案例与排查

第一种失败是同一轮里改了乐器、速度和排除项三处，结果变化无法归因；排查方法是回到 A0，只重做其中一处。第二种是种子不同却当成单变量对照，结果差异其实来自随机；排查方法是固定种子，或对 A0 与 B1 各重复三次并只看稳定差异。第三种是看到一次好结果就写下结论，把随机波动当效果；排查方法是要求多次同向才判有效，否则记不确定。第四种是把输出当成可用的商用素材而不核对条款；排查方法是权利字段独立填写，未知即暂停。第五种是把浏览器合成示意当模型输出证据；排查方法是只用真实导出做记录。

## 通过线与验收

判定规则在实验前写死：结构项在三次运行中至少三次同向；听感项由两名不知道版本名的听者在随机对照中至少两人指向同一版本；权利与条款字段无 unknown。三项同时满足才记有效；结构同向但听感不一致记不确定，需要增加轮次；任一权利项 unknown 则暂停使用，不进入交付。验收时核对模型标识、账号档位、种子与提示版本是否逐字一致，输出校验值是否对应记录表。评分口径见[生成结果评估量表](../evaluation-rubric/)，模型版本核对见[模型卡怎么读](../model-cards/)。

## 练习与交付

选一个你常用的生成入口，写一个只含一个变量的对照问题。建立 A0，做 B1 与 B2 两轮，各重复三次，填完整记录表，并请两名听者做随机对照。交付问题说明、提示版本清单、记录表、全部输出与一页结论。通过标准是：他人能凭记录表重跑并得到同向结果，结论限定在本入口与本次设置，权利字段无空缺。若要把随机性本身作为变量研究，可接着做[种子复现实测](../lab-seed-repeatability/)。
:::

::: en
## Prerequisites and learning goals

The usual failure in prompt editing is changing several things at once, so a better result cannot be attributed and a worse one cannot be rolled back. This is a measurement entry for readers who can already call a generation entry point and save every input and output. By the end you should be able to hold all conditions except one fixed, design comparison rounds, record checkable fields and decide against a rule written in advance whether the change worked. The goal is traceable prompt revision, not a universal template.

## Evidence boundary of this page

Every conclusion here comes from your own comparison record, not from a marketing page, an example screenshot or browser-synthesised sound. Sound synthesised in the browser illustrates the procedure only; it is not model output and cannot prove an entry point has a capability. Brackets in example prompts are variable markers, not universal model syntax; whether an entry point supports a notation must be checked in its current documentation. Output rights and commercial scope are checked separately under the terms of use; a well-written prompt does not confer rights. Volatile features and prices are recorded with a verification date of 2026-11-29 and must be rechecked when that date passes.

```image
{"src":"assets/images/prompt-debugging.svg","alt":"提示排错按输入、约束、模型、随机四层排查，先检查输入有效性，再排查约束冲突，随后核对模型能力，最后用固定随机条件做对照。","alt_en":"Prompt debugging proceeds through input, constraints, model and randomness: validate inputs, resolve conflicting instructions, check model capability and run controlled comparisons.","caption":"自绘示意图：逐层定位问题，记录模型版本与参数，避免凭感觉反复修改。","caption_en":"Original diagram: isolate faults layer by layer and record model versions and parameters instead of revising by intuition.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Input and variable

The fixed input records seven things: entry point and account tier, model or checkpoint identifier, territory, full prompt text, non-prompt settings, random seed, and export format. Choose the variable from one dimension inside the prompt only, such as instrument count, section order, vocal presence, a tempo value or an exclusion; change only that item and keep wording length roughly stable. If the entry point allows a fixed seed, fix it; if not, repeat the same prompt three times and keep the consistent items, recording randomness as a condition. Label the baseline A0, the first change B1 and a second change from A0 as B2; never stack a second variable on B1 and call it a new variable test.

## Fields to record

Each run records at least eleven items: run number, model and version, account tier and territory, full prompt and the changed location, non-prompt settings, seed value, run time, output checksum, whether structure matched the brief, quality or editability issues, and rights or terms notes. Write structure facts as observations, such as whether a bridge appears or whether a hit lands at second twenty, never as “sounds better”. Write quality issues with a location, such as vocal distortion in section two. Rights notes record the checked terms link and date. Archive the record table with the audio so another person can rerun from the table alone.

## Executable steps

Step one, write the question this test answers, such as “does reducing pads from two to one reduce masking”, keeping one variable. Step two, build baseline A0 and generate two or three times under fixed conditions to learn the fluctuation range. Step three, change one step of one variable to produce B1 with wording, settings and seed otherwise identical. Step four, generate B1 two or three times under the same conditions and compare with A0 in random order with names hidden. Step five, judge structure fields first, quality fields second and overall preference last. Step six, return to A0 for B2 rather than stacking on B1. Step seven, write effective, ineffective or uncertain under the decision rule and suggest a next round. Step eight, archive prompt versions, the record table and all outputs.

## Concrete case: does pad count reduce masking

A fictional project has a 30-second instrumental with a baseline prompt of two pad layers plus drums and bass, and the problem that the lead disappears in the middle. The question is written as one sentence: does reducing pads from two to one reduce masking. A0 uses the original prompt, fixed seed and fixed settings for three runs; all three show the lead receding between seconds 12 and 18. B1 changes only the pad count from two to one, leaving all other wording, settings and seed untouched, for three runs; none shows the same receding. Two listeners in a randomised comparison both point to B1 as the clearer lead. The conclusion is written as “in this entry point and these settings, reducing one pad layer correlated with improved lead intelligibility”, not “fewer pads are always better”, and it is not extended to other models.

## Failure cases and troubleshooting

First, changing instruments, tempo and exclusions in one round so the result cannot be attributed; fix it by returning to A0 and redoing one item at a time. Second, comparing different seeds as if they were a one-variable test when the difference came from randomness; fix it by fixing the seed or repeating A0 and B1 three times each and keeping only stable differences. Third, declaring a result after one good run and mistaking fluctuation for effect; fix it by requiring several runs in the same direction or recording uncertain. Fourth, treating output as commercially usable without checking terms; fix it by filling the rights field separately and pausing on unknown. Fifth, treating a browser-synthesised illustration as model output evidence; fix it by recording only real exports.

## Pass line and acceptance

Write the decision rule before the experiment: a structural item points the same way in at least three of three runs; a listening item is chosen by both of two listeners who do not know version names in a randomised comparison; and the rights and terms field contains no unknown. Only when all three hold is the result marked effective; structure agreeing but listening disagreeing is uncertain and needs more rounds; any rights unknown pauses the output and blocks delivery. At acceptance, check that model identifier, account tier, seed and prompt version match character by character and that output checksums map to the record table. See the [generation evaluation rubric](../evaluation-rubric/) for scoring and [how to read a model card](../model-cards/) for version checks.

## Exercise and deliverable

Pick a generation entry point you know and write one comparison question containing a single variable. Build A0, run B1 and B2, repeating each three times, fill the complete record table and ask two listeners to run a randomised comparison. Deliver the question, prompt version list, record table, all outputs and a one-page conclusion. Pass when another person can rerun from the record table and obtain the same direction of result, the conclusion is limited to this entry point and these settings, and the rights field has no blanks. To study randomness itself as the variable, continue with the [seed reproducibility test](../lab-seed-repeatability/).
:::
