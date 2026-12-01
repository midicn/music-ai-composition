---
id: "sound-design-taxonomy"
site: "ai"
cat: "E"
title: "音效分类与任务单"
title_en: "Sound Design Taxonomy and Brief"
summary: "把音效需求拆成可执行的分类与任务单，先定验收再选工具。"
summary_en: "Turn sound-effect needs into an executable taxonomy and brief, fixing acceptance before choosing a tool."
level: "core"
tags: ["音效", "任务单", "分类", "验收"]
tags_en: ["sound design", "brief", "taxonomy", "acceptance"]
alias: ["音效分类", "音效任务单", "sound design brief"]
order: 291
links: []
sources:
  - https://www.ableton.com/en/live-manual/12/live-audio-effect-reference/
  - https://www.fmod.com/docs/2.04/studio/glossary.html
  - https://www.audiokinetic.com/
updated: "2026-11-29"
example_mode: "references"
example_basis: "本页给出音效分类与任务单的可执行写法，证据来自需求核对与文字任务单核查；曲库试听、浏览器合成音或模型宣传页都不能证明某类音效该由哪种工具完成。"
---

::: zh
## 读者前提与学习目标

音效不是随便找个声音塞进去。这一页面向要把音效交付给游戏、视频或广告项目的人，假设你能打开一个音频工程、听一段参考并写下文字要求。读完应能做到三件事：把一句“要个科技感界面音”拆成可分类的需求，写出含验收条件的任务单，并在生成、拟音与现成素材之间做出有理由的选择。工具名会变，分类与任务单的结构不会。

## 本页的证据边界

本页配图是流程示意，不是某个产品的界面或能力清单。任务单里的每条结论都应能回到可核查的凭据：需求方的文字确认、素材许可文本、一次真实导出或一段实测记录。宣传页说支持某类音效，只能证明入口存在，不能证明你的账号能导出、你的用途获准或结果能编辑。易变的功能与价格按 2026-11-29 核验日记录，过期重新核对。

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 五类音效任务单

把需求先分到五类，再决定做法。一是事件音，强调触发点与状态，例如脚步、开枪、按钮；二是环境层，强调长时间连续与循环接缝，例如雨声、机房底噪；三是转场与强调，强调落点与情绪，例如命中、提示、爆点；四是拟音细节，强调真实物体与动作的可信度，例如衣物摩擦、杯盘碰撞；五是符号化声音，强调可识别的设计感，例如品牌音、界面反馈。分类用于决定验收重点，不是把创作贴标签。

## 任务单的八个字段

一张可执行的任务单写八项：用途与载体、触发条件、时长与结构、声音角色、参考与排除、输入来源、交付格式、验收线。用途写清在哪个媒介与场景响起；触发条件写清由谁在什么时刻触发；时长写清最短、最长与尾音处理；声音角色写清是主角、支撑还是背景；参考与排除各写至少一条并注明权利；输入来源写清由谁提供什么；交付格式写清采样率、声道、命名；验收线写清通过与否的判断方法。缺任一项就标 unknown 并指定补写人，不靠猜。

## 可执行步骤：从需求到任务单

第一步，把需求方原话抄进用途栏，不改写。第二步，追问触发条件与播放设备，把模糊词换成可观察条件。第三步，按五类选定主类与次类，写出这条音效在段落里负责什么。第四步，填时长、尾音与循环边界，若需要循环就写明接缝要求。第五步，挑一条有权使用的参考和一条明确排除项，各自注明来源与许可。第六步，写交付格式与命名规则。第七步，写验收线并约定谁来听、在哪听、用什么标准。第八步，冻结任务单，任何改动走版本记录。

## 具体案例：三条游戏脚步任务单

虚构项目需要三种地面脚步。石板路归事件音，触发条件为角色每步落地，时长 0.18 至 0.28 秒，尾音短且不得拖尾，验收线是十次随机触发无重复感且落点抖动不超过一帧。泥地归拟音细节，强调低频吸附与鞋底黏滞，参考来自有权使用的现场录音，排除干净棚拍的清脆脚步。金属平台归符号化声音，允许设计感，但必须与界面提示音区分频段。三条都写清采样率 48 kHz、单声道、命名含地面与版本号，并各留一段失败样本供排查。

## 失败案例与排查

常见失败有三种。第一种是任务单只写形容词，例如更真实、更高级，制作方与需求方各按自己的理解交付，验收时两人各说各话；排查方法是把形容词改成可观察条件。第二种是把参考音频当复制许可证，直接照搬受保护素材，权利核验在交付前才爆发；排查方法是任务单阶段就记录来源与许可，未知即暂停。第三种是先选工具再填任务单，结果为了适配某个入口而删掉真实需求；排查方法是冻结任务单后再比较工具。出现争执时回到任务单原文，而不是重新听一遍凭感觉决定。

## 验收清单

交付前逐项打勾：八项字段齐全且无 unknown；主类与次类已定且理由写明；参考与排除各一条以上且权利清楚；触发点与时长在实际工程里对齐；交付格式在另一台设备或独立播放器打开正常；尾音与循环边界按任务单验证；验收线由约定的人按约定设备复核。任一项不通过就退回对应步骤，保留旧版本以便回退。分类方法可对照[按任务找工具](../ai-music-tool-map/)与[选型方法](../choosing-a-tool/)，评分口径见[生成结果评估量表](../evaluation-rubric/)。

## 练习与交付

选一个你熟悉的项目，挑三种不同用途的音效，各写一张完整任务单。随后交换给另一人，让他只按任务单执行，不向你追问；若他反复提问，说明字段仍有空缺。交付三张任务单、一份字段核对表和一页版本记录。通过标准是：执行者无需口头补充即可开工，验收线可被第三方独立复算，且每条参考与排除都能追溯到来源与许可。进一步把任务单接到实际层叠流程，见[拟音与合成层叠](../foley-vs-synth-layering/)与[瞬态与尾音验收](../transient-tail-acceptance/)。
:::

::: en
## Prerequisites and learning goals

A sound effect is not a sound you drop in at random. This page is for people delivering effects to game, video or advertising projects, and assumes you can open an audio session, audition a reference and write a requirement in words. By the end you should be able to split a line such as “a techy interface cue” into classified needs, write a brief with acceptance criteria, and choose between generation, foley and existing material for a stated reason. Tool names change; the taxonomy and the brief structure do not.

## Evidence boundary of this page

The diagram here is a process illustration, not a product interface or a guarantee of current features. Every conclusion in a brief should trace back to checkable evidence: written confirmation from the requester, a licence text, a real export or a measurement record. A marketing page saying it supports a sound category proves only that an entry point exists; it does not prove your account can export it, your use is permitted or the result is editable. Volatile features and prices are recorded with a verification date of 2026-11-29 and must be rechecked when that date passes.

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Five categories of sound-effect briefs

Sort a need into one of five categories before deciding how to make it. Event sounds emphasise trigger and state, such as footsteps, gunshots and buttons. Environment beds emphasise long continuous playback and loop seams, such as rain or machine-room hum. Transitions and accents emphasise hit points and emotion, such as impacts, notifications and stingers. Foley detail emphasises the credibility of real objects and actions, such as cloth movement or crockery. Symbolic sounds emphasise recognisable design, such as brand signatures and interface feedback. Categories decide the acceptance focus; they are not labels on creativity.

## Eight fields of a brief

An executable brief writes eight items: use and medium, trigger condition, duration and structure, sound role, references and exclusions, input source, delivery format, and pass line. Use states where and in what scene the sound plays. Trigger states who sets it off and at what moment. Duration states minimum, maximum and tail handling. Role states whether the sound leads, supports or sits in the background. References and exclusions each give at least one item with rights noted. Input source states who provides what. Delivery format states sample rate, channels and naming. The pass line states how a yes or no decision is made. Leave any missing item as unknown with a named owner rather than guessing.

## Executable steps from need to brief

Step one, copy the requester’s original words into the use field without rewriting. Step two, ask about triggers and playback devices, replacing vague words with observable conditions. Step three, choose a primary and a secondary category and write what the sound is responsible for in its passage. Step four, fill duration, tail and loop boundaries, and state seam requirements if it must loop. Step five, pick one authorised reference and one explicit exclusion, each with source and licence. Step six, write the delivery format and naming rule. Step seven, write the pass line and agree who listens, on what system and against what standard. Step eight, freeze the brief and route any change through a version record.

## Concrete case: three game footstep briefs

A fictional project needs three ground-footstep types. Stone belongs to event sounds: triggered on every footfall, 0.18 to 0.28 seconds, with a short tail that must not smear, and a pass line of ten random triggers without a repeat pattern and hit jitter under one frame. Mud belongs to foley detail: low-frequency absorption and sticky soles, with a reference from authorised field recording and an explicit exclusion of clean studio-recorded crisp steps. Metal platform belongs to symbolic sound: design is allowed but it must sit in a different band from interface notifications. All three specify 48 kHz, mono, names containing the ground and version number, and each keeps a failed sample for troubleshooting.

## Failure cases and troubleshooting

Three failures are common. First, a brief containing only adjectives such as more realistic or more premium leaves maker and requester delivering to different interpretations, so acceptance becomes an argument; fix it by converting adjectives into observable conditions. Second, treating reference audio as a copying licence leads to protected material being lifted and rights checks exploding before delivery; fix it by recording source and licence at brief stage and pausing on unknown. Third, choosing a tool before filling the brief deletes genuine needs to fit an entry point; fix it by freezing the brief before comparing tools. When disagreement appears, return to the brief text instead of listening once more and deciding by feeling.

## Acceptance checklist

Before delivery, tick each item: all eight fields are complete with no unknown; primary and secondary categories are set with reasons; at least one reference and one exclusion are rights-clear; trigger and duration align in the actual session; the format opens on another device or in an independent player; tail and loop boundaries follow the brief; and the pass line is rechecked by the agreed person on the agreed system. Any failure returns to the corresponding step, keeping the old version for rollback. Compare the classification method with [find a tool by task](../ai-music-tool-map/) and the [selection method](../choosing-a-tool/), and the scoring basis with the [generation evaluation rubric](../evaluation-rubric/).

## Exercise and deliverable

Pick a project you know, choose three effects with different uses and write one full brief for each. Hand them to another person who must execute them without asking you questions; repeated questions mean fields are still missing. Deliver three briefs, a field checklist and a version log. Pass when the executor can start without verbal supplements, the pass line can be recalculated independently by a third party, and every reference and exclusion can be traced to a source and licence. To connect the brief to a real layering workflow, see [foley and synthetic layering](../foley-vs-synth-layering/) and [transient and tail acceptance](../transient-tail-acceptance/).
:::
