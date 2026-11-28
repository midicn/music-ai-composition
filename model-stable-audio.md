---
id: "model-stable-audio"
site: "ai"
cat: "I"
title: "Stable Audio"
title_en: "Stable Audio"
summary: "涵盖音乐、音效与编辑的模型系列；输入、时长和部署方式按具体版本核对。"
summary_en: "A family for music, effects and editing; verify input, duration and deployment for the specific version."
level: "core"
tags: ["模型档案", "文本生成", "器乐", "音效"]
tags_en: ["model profile", "text to music", "instrumental", "sound design"]
alias: ["Stable Audio", "稳定音频", "器乐生成"]
order: 3
model_vendor: "Stability AI"
model_form: "网页、API及可下载权重（按模型）"
model_form_en: "Web, API and downloadable weights depending on model"
model_input: ["文本", "支持版本的音频条件与编辑素材"]
model_input_en: ["Text", "Audio conditioning and editing material for supported variants"]
model_output: ["音频（时长及编辑功能按版本）"]
model_output_en: ["Audio with version-specific duration and editing features"]
model_licence: "托管服务、开放权重和企业合同分别核对许可；以具体模型和入口为准"
model_licence_en: "Check hosted-service, open-weight and enterprise terms separately for the exact model and interface"
model_verified: "2026-11-02"
links: ["[[glossary:sampler]]", "[[instrument:polysynth]]", "[[glossary:reverb]]"]
instances:
  - atepp-000001 | 作为固定织体参照，检查生成段落的低频与编制是否贴合同一素材。
  - atepp-000002 | 用来对照结构完整性，逐段比对关键音符是否保留、结尾是否需补剪。
  - atepp-000003 | 放进实际工程检验首尾衔接与响度，避免把生成时长当作无缝循环。
sources:
  - https://stability.ai/stable-audio
  - https://stability.ai/
updated: "2026-11-28"
---

::: zh
## 读者前提与学习目标

前提：你能打开官网或具体模型入口并读到条款，能导出音频并检查文件属性；不需要先跑通生成。学完后你应该能分清系列中不同代际与用途的模型，按具体版本核对输入、时长与编辑功能，用固定织体参照检查结构、音色与结尾，并把本地维护与在线服务的成本分别比较。本页把官方声明、编辑实测与编辑推断分开写：版本与功能来自官方页面，导出验收是可复算的操作，选型建议是推断，均按核验日 2026-11-02 记录，不写永久承诺。

## 具体的产出

Stable Audio 是包含不同代际与用途的模型和服务系列，不能把早期短片段模型的限制套到整个系列。截至 2026-11-02，官网介绍 Stable Audio 3.0，列出最长六分钟的完整曲目生成，以及片段修改、重做和延长等编辑用途。实际可用功能须对应具体模型与使用入口。

输入和输出按具体模型、网页或 API 文档核对：文本生成、音频条件和编辑不是每个版本都相同。需要固定时长、立体声、分轨或可编辑音符时，先做一次导出试验并检查文件属性。生成段落可用，不等于首尾已无缝或符合目标画面的节奏。

## 可执行步骤

1. 定任务：写明要完整曲目、音效还是局部修改，选相应模型并记录版本与核验日。
2. 查条款：托管服务、开放权重与企业合同分别核对许可，不拿系列名代替许可判断。
3. 备参照：固定一条参考素材和目标时长，保存原文与参数。
4. 做导出试验：核对格式、采样率、立体声、分轨或可编辑音符是否真的可用。
5. 查结构：逐段比对关键音符和段落是否保留，结尾是否需要补剪。
6. 查循环：把首尾接起来听，不因生成时长合适就假定无缝。
7. 核成本：先验证下载与交付格式，再比较本地维护与在线服务。

## 图示：选型先分路线

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一次编辑与导出验收

目标是三十秒器乐床，先用一条固定织体作参照，按目标时长生成一版。结构检查发现第三段少了一个关键音，结尾拖尾需要补剪，于是用片段重做功能只改第三段，而不是整曲重跑。导出试验显示当前入口提供立体声和指定格式，但没有可编辑音符，于是把该交付项标为不满足，改由人工补谱。循环测试把首尾接起来听，发现接缝有轻微咔哒声，另做两秒交叉淡化。下面这条合成织体只用于描述编制与密度，不是 Stable Audio 的输出或稳定度测试。

| 检查项 | 记录值 | 判定 |
|---|---|---|
| 关键音符 | 第三段缺一个 | 需重做 |
| 结尾 | 拖尾需补剪 | 需修 |
| 导出 | 立体声，无可编辑音符 | 部分不满足 |
| 循环接缝 | 轻微咔哒声 | 加淡化 |
| 目标时长 | 三十秒 | 成立 |

```audiolab
{"type":"instrument","gm":"Pad 2 (warm)","synth":"bowed","phrase":["D3","A3","F4","E4","D4","A3"],"label":"持续织体参照","label_en":"Sustained-texture reference","hint":"这段合成织体可用于描述编制与密度，不是 Stable Audio 的输出或稳定度测试。","hint_en":"Use this synthesized texture to describe instrumentation and density; it is not Stable Audio output or a stability test."}
```

## 失败案例与排查

- 用早期短片段限制概括整个系列：按具体模型与入口核对时长和编辑功能。
- 把生成段落当可交付：首尾未必无缝，也不一定符合目标画面的节奏，逐项听检。
- 把某次金属声或低频量当恒定特性：一次结果不代表整个产品的属性，按版本记录。
- 把系列名当许可：开源权重、托管服务与企业合同条件不同，以具体模型和入口为准。
- 权利状态不清：核对输入材料权利、输出再分发与当前账号能力；平台许可不等于著作权，也不等于不侵权。
- 把生成时长当无缝循环：另验首尾衔接与响度，再决定是否加淡化或补剪。

## 练习与验收标准

用三段 C1 曲目各做一次导出与编辑验收，交付版本记录、导出属性表、结构比对表、循环接缝记录与许可核对表。验收标准是：写明具体模型、入口、版本与核验日；三组实例各有具体检查理由；导出格式、采样率与允许输出逐项核对；关键音符和段落逐段比对；首尾接缝单独试听；许可按具体模型与入口记录；结论只针对当前版本，不写成整个系列的永久属性。做到这些，你比较的是能进工程的素材，而不是系列名称带来的预期。
:::

::: en
## Prerequisites and learning goals

You can open the official site or a specific model entry and read its terms, and you can export audio and inspect file properties; you do not need to have run generation first. By the end you should be able to tell generations and uses apart within the family, check input, duration and editing features for the exact version, use a fixed-texture reference to inspect structure, timbre and ending, and compare local maintenance with hosted cost separately. Official claims, editorial tests and editorial inferences are written separately: versions and features come from official pages, export checks are reproducible operations, and selection advice is an inference, all dated 2026-11-02 with no permanent commitments.

## Concrete output

Stable Audio covers models and services from different generations and for different uses; early short-clip limitations do not describe the entire family. Checked on 2026-11-02, the official Stable Audio 3.0 page lists full tracks up to six minutes and segment modification, reworking and extension. Match capabilities to the specific model and interface being used.

Check inputs and outputs against the specific model, web interface or API documentation: text generation, audio conditioning and editing differ by version. Test export and file properties before relying on duration, stereo, stems or editable notes. A usable generated passage does not imply seamless looping or suitable picture timing.

## Executable steps

1. Set the task: full track, sound effect or local edit, then pick the model and record version and verification date.
2. Check terms: hosted service, open weights and enterprise agreements separately, and do not let a family name stand in for a permission check.
3. Prepare a reference: fix one reference clip and target duration and keep the original text and parameters.
4. Run an export test: check whether format, sample rate, stereo, stems or editable notes are genuinely available.
5. Check structure: compare important notes and sections segment by segment and see whether the ending needs editing.
6. Check looping: join the tail to the head and do not assume seamlessness from a suitable duration.
7. Check cost: verify downloads and delivery formats before comparing local maintenance with hosted cost.

## Diagram: choose a route first

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: one edit and export acceptance

The target is a thirty-second instrumental bed, generated to that duration against a fixed texture reference. The structure check finds one missing note in section three and a tail that needs trimming, so the rework feature changes only section three instead of regenerating the whole track. The export test shows stereo and the requested format but no editable notes, so that delivery item is marked unmet and the part is notated by hand. The loop test reveals a slight click at the seam, corrected with a two-second crossfade. The synthesized texture below only describes instrumentation and density; it is not Stable Audio output or a stability test.

| Check | Recorded value | Verdict |
|---|---|---|
| Important notes | One missing in section three | Needs rework |
| Ending | Tail needs trimming | Needs repair |
| Export | Stereo, no editable notes | Partly unmet |
| Loop seam | Slight click | Add crossfade |
| Target duration | Thirty seconds | Valid |

```audiolab
{"type":"instrument","gm":"Pad 2 (warm)","synth":"bowed","phrase":["D3","A3","F4","E4","D4","A3"],"label":"Sustained-texture reference","label_en":"Sustained-texture reference","hint":"Use this synthesized texture to describe instrumentation and density; it is not Stable Audio output or a stability test.","hint_en":"Use this synthesized texture to describe instrumentation and density; it is not Stable Audio output or a stability test."}
```

## Failure cases and troubleshooting

- Early short-clip limits used for the whole family: check duration and editing features per model and entry.
- Generated passage mistaken for delivery: endings may not be seamless or timed to picture, so listen item by item.
- Metallic tone or bass level in one result treated as a constant property: one result does not describe the product, so record it by version.
- Family name mistaken for a licence: open weights, hosted services and enterprise agreements differ; use the exact model and interface.
- Rights status unclear: check input material rights, output redistribution and current account capability; a platform licence is not copyright and does not establish non-infringement.
- Generation duration mistaken for seamless looping: test the seam and loudness separately before deciding on a fade or trim.

## Exercise and acceptance criteria

Run one export and edit acceptance on each of the three C1 tracks. Submit version records, export-property tables, structure comparisons, seam logs and licence checks. Pass when the exact model, entry, version and verification date are written down; each of the three instances has a concrete reason; format, sample rate and allowed outputs are checked item by item; important notes and sections are compared segment by segment; the seam is auditioned separately; licences are recorded for the exact model and entry; and the conclusion applies only to the current version rather than as a permanent property of the whole family. Then you are comparing material that can enter a session, not expectations carried by a family name.
:::
