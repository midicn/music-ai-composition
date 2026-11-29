---
id: "lab-seed-repeatability"
site: "ai"
cat: "C"
title: "种子复现实测"
title_en: "Seed Reproducibility Test"
summary: "固定种子与参数重复生成，核对差异来源，区分随机性与版本变化。"
summary_en: "Repeat generation with a fixed seed and settings, trace differences, and separate randomness from version change."
level: "core"
tags: ["种子", "可复现", "对照", "实测"]
tags_en: ["seed", "reproducibility", "controlled test", "measurement"]
alias: ["种子复现测试", "固定种子实测", "seed reproducibility test"]
order: 296
links: []
sources:
  - https://huggingface.co/docs/diffusers/en/using-diffusers/reusing_seeds
  - https://replicate.com/docs/topics/predictions/data-retention
  - https://github.com/facebookresearch/audiocraft
updated: "2026-11-29"
example_mode: "references"
example_basis: "本页用固定种子与参数的重复生成记录作证据，比较波形与文件哈希是否一致；不把合成器示意当模型输出，也不承诺跨版本结果完全相同。"
---

::: zh
## 读者前提与学习目标

同一个种子并不一定给出同一个文件。它可能调用了新的模型版本、不同的采样参数，或者前半段一致而后半段被某个隐藏条件改变。这一页是实测条目，面向能设置种子、保存参数并导出原始文件的人。读完应能设计重复生成对照，区分随机波动、参数差异与版本变化，并把结论写成有边界的陈述。目标是过程可复核，不是承诺跨版本波形完全相同。

## 本页的证据边界

本页所有结论来自你自己的重复生成记录，不来自宣传页、示意图或浏览器合成音。浏览器里实时合成的声音只解释固定种子的概念，不是模型输出，也不能证明某入口能复现结果。曲库曲目可用来练习对照流程，不能替代对你自己输入的测试。生成结果的权利与留存按服务条款单独核对，复现成功也不等于取得权利。易变功能与价格按 2026-11-29 核验日记录，过期重新核对。

```image
{"src":"assets/images/generation-review-flow.svg","alt":"候选从候选池进入盲听初筛，再写明拒绝理由并做单变量复测，通过四项证据线后归档。","alt_en":"Candidates move from a pool to blind screening, written rejection reasons and single-variable retests, then pass a four-part evidence gate before archiving.","caption":"自绘示意图：评审记录要留下理由和版本，而不只留下最终文件。","caption_en":"Original diagram: keep reasons and versions in review records, not only the final file.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 输入与变量

固定输入写清八件事：生成入口与账号档位、模型或检查点标识、代码或接口版本、使用地区、提示全文、非提示参数、种子值、以及导出格式与后处理设置。变量只从这八项里选一个：测随机性就固定其余七项，把种子设为不同值；测复现性就全部固定，只重复运行；测版本影响就固定其他条件，只换模型标识。三种测试分开做，不能把换版本得到的差异写成随机性。若入口不暴露种子字段，就如实记录不支持，并改为重复三次统计一致项，不伪造种子值。

## 记录字段

每次运行至少记十二项：运行编号、时间、模型与检查点、接口或代码版本、账号档位、地区、提示全文、非提示参数、种子值、输出文件校验值、与前一次的可听差异描述、以及条款或留存备注。校验值用原始导出文件计算，不用转码后的文件。可听差异写具体位置，例如第三秒出现额外镲片，不写“感觉不一样”。条款备注记下留存与删除设置、核验链接与日期。记录表、原始文件与对照说明一起归档，别人应能只凭记录表重跑。

## 可执行步骤

第一步，写清本轮要回答的问题，例如“同一模型同一参数同一 seed 是否得到同一文件”。第二步，冻结输入清单，把八项固定条件逐项抄进记录表。第三步，按固定条件连续生成三次，每次导出原始文件并计算校验值。第四步，比较三次的校验值：一致则记为可复现，不一致则继续听差异位置。第五步，只改种子值再做三次，比较是否出现可听变化，用于估计随机波动。第六步，只改模型标识再做三次，用于区分版本影响；若标识不可选就记录无法测试。第七步，按判定规则写下结论与边界，明确它只适用于本入口、本版本与本设置。第八步，归档记录表、原始文件与结论。

## 具体案例：三次同种子与三次异种子

虚构项目使用某开放权重入口，问题写为“固定全部条件下同一 seed 是否给出同一文件”。第一轮固定提示、参数、种子 2048 与导出设置，连续生成三次，三个文件校验值完全相同，听感也一致，记为在当前版本下可复现。第二轮只把种子改为 2049、2050、2051，各生成一次，三段在第三段旋律走向上明显不同，说明随机波动主要落在旋律与装饰层。第三轮换检查点标识，仍用种子 2048，得到一个校验值不同且尾音更长的文件，差异来自版本而非随机。结论写成三句带边界的陈述，并注明核验日 2026-11-29；不写“这个模型永远可复现”，也不把第三轮的差异归给种子。

## 失败案例与排查

第一种失败是把不同 seeds 当成复现测试，看到文件不同就断言入口不可复现；排查方法是先固定全部条件再重复。第二种是只比较转码后的 MP3，编码差异掩盖了原始文件是否一致；排查方法是对原始导出计算校验值。第三种是中途换了参数却没记录，把参数差异当随机；排查方法是每次运行前逐项核对输入清单。第四种是拿浏览器合成音或曲库曲目当模型输出证据；排查方法是只用真实导出做对照。第五种是把某一版本的结论永久化，入口升级后仍然沿用；排查方法是每次核验都重新记录模型标识与日期。

## 通过线与验收

判定规则在实验前写死：同条件三次运行的校验值一致，记为文件级可复现；若校验值不同但三名听者在随机对照中无法稳定区分，记为听感可复现但文件不一致，并附差异位置；若可稳定区分，记为不可复现并列出变化维度。种子对照与版本对照各自单独成表，不能混算。任何条款或留存项 unknown 都暂停使用，不进入交付。验收时核对输入清单逐字一致、校验值对应原始文件、结论写明入口与版本边界。评分口径见[生成结果评估量表](../evaluation-rubric/)，对照方法见[提示词单变量对照](../lab-prompt-one-variable/)。

## 练习与交付

选一个允许设置种子的入口，写清本轮问题，冻结八项输入，做同种子三次、异种子三次与版本对照三次。每次导出原始文件并计算校验值，记录可听差异位置。交付输入清单、记录表、原始文件与一页带边界的结论。通过标准是：他人能凭记录表重跑并得到同类结果，随机与版本差异被分开陈述，结论限定在本入口、本版本与核验日。若不修改提示而只研究重复稳定性，本页已完成最小闭环。
:::

::: en
## Prerequisites and learning goals

The same seed does not always produce the same file. It may call a newer model version, different sampling settings, or a hidden condition that changes the second half while the first stays identical. This is a measurement entry for readers who can set a seed, save settings and export raw files. By the end you should be able to design repeat-generation comparisons, separate random fluctuation from parameter and version changes, and write conclusions with clear boundaries. The goal is a reviewable process, not a promise of identical waveforms across versions.

## Evidence boundary of this page

Every conclusion here comes from your own repeat-generation record, not from a marketing page, a diagram or browser-synthesised sound. Sound synthesised in the browser only illustrates the idea of a fixed seed; it is not model output and cannot prove an entry point reproduces results. Library tracks can practise comparison but cannot replace tests of your own input. Output rights and retention are checked separately under the terms of use; successful reproduction does not confer rights. Volatile features and prices are recorded with a verification date of 2026-11-29 and must be rechecked when that date passes.

```image
{"src":"assets/images/generation-review-flow.svg","alt":"候选从候选池进入盲听初筛，再写明拒绝理由并做单变量复测，通过四项证据线后归档。","alt_en":"Candidates move from a pool to blind screening, written rejection reasons and single-variable retests, then pass a four-part evidence gate before archiving.","caption":"自绘示意图：评审记录要留下理由和版本，而不只留下最终文件。","caption_en":"Original diagram: keep reasons and versions in review records, not only the final file.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Input and variable

The fixed input records eight things: entry point and account tier, model or checkpoint identifier, code or API version, territory, full prompt, non-prompt settings, seed value, and export format with post-processing. Choose exactly one variable from those eight: to test randomness hold the other seven fixed and vary the seed; to test reproducibility hold everything fixed and repeat; to test version impact hold everything else fixed and change only the model identifier. Keep the three tests separate and never write a version difference as randomness. If the entry point exposes no seed field, record that honestly and instead repeat three times and keep consistent items without inventing a seed value.

## Fields to record

Each run records at least twelve items: run number, time, model and checkpoint, API or code version, account tier, territory, full prompt, non-prompt settings, seed value, output checksum, description of audible difference from the previous run, and terms or retention notes. Compute checksums on raw exports, not transcoded files. Write audible differences with a location, such as an extra cymbal at second three, never “sounds different”. Terms notes record retention and deletion settings, the checked link and the date. Archive the record table, raw files and comparison notes together so another person can rerun from the table alone.

## Executable steps

Step one, write the question this round answers, such as “does the same model with the same settings and seed produce the same file”. Step two, freeze the input list and copy all eight fixed conditions into the record table. Step three, generate three times under fixed conditions, exporting raw files and computing checksums each time. Step four, compare the three checksums: identical means reproducible; if they differ, continue to locate audible differences. Step five, change only the seed value for three more runs to estimate random fluctuation. Step six, change only the model identifier for three more runs to separate version impact; if the identifier cannot be changed, record that the test was not possible. Step seven, write the conclusion and its boundary under the decision rule, limited to this entry point, version and settings. Step eight, archive the record table, raw files and conclusion.

## Concrete case: three same-seed and three different-seed runs

A fictional project uses an open-weight entry point, and the question is written as “with everything fixed does the same seed give the same file”. Round one fixes prompt, settings, seed 2048 and export settings for three consecutive runs; all three checksums are identical and the audio matches, recorded as reproducible at the current version. Round two changes only the seed to 2049, 2050 and 2051 for one run each; the three differ clearly in the third-phrase melody, showing that random fluctuation lands mainly in melody and decoration. Round three changes the checkpoint identifier while keeping seed 2048, producing a different checksum and a longer tail; the difference comes from the version, not the seed. The conclusion is written as three bounded statements with a verification date of 2026-11-29, not “this model is always reproducible”, and the third-round difference is not attributed to the seed.

## Failure cases and troubleshooting

First, treating different seeds as a reproducibility test and declaring the entry point unreproducible when files differ; fix it by fixing all conditions before repeating. Second, comparing only transcoded MP3 files so encoding differences hide whether raw exports match; fix it by computing checksums on raw exports. Third, changing a setting mid-run without recording it and blaming randomness; fix it by checking the input list before every run. Fourth, treating browser-synthesised sound or a library track as model output evidence; fix it by comparing only real exports. Fifth, making a version’s conclusion permanent and reusing it after an upgrade; fix it by recording model identifier and date at every check.

## Pass line and acceptance

Write the decision rule before the experiment: three runs under identical conditions with the same checksum are marked file-level reproducible; if checksums differ but three listeners cannot reliably distinguish them in a randomised comparison, mark perceptually reproducible but file-inconsistent and attach difference locations; if they can reliably distinguish them, mark not reproducible and list the changing dimensions. Seed and version comparisons get their own tables and are never pooled. Any terms or retention unknown pauses the output and blocks delivery. At acceptance, check that the input list matches character by character, checksums map to raw files and the conclusion states entry point and version boundaries. See the [generation evaluation rubric](../evaluation-rubric/) for scoring and the [prompt one-variable test](../lab-prompt-one-variable/) for comparison method.

## Exercise and deliverable

Pick an entry point that allows a seed, write this round’s question, freeze the eight inputs and run three same-seed, three different-seed and three version-comparison generations. Export raw files and compute checksums each time, recording audible difference locations. Deliver the input list, record table, raw files and a one-page bounded conclusion. Pass when another person can rerun from the record table and obtain the same category of result, randomness and version differences are stated separately, and the conclusion is limited to this entry point, version and verification date. If the prompt is left untouched and only repeat stability is studied, this page completes the smallest useful loop.
:::
