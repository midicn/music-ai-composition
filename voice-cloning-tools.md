---
id: "voice-cloning-tools"
site: "ai"
cat: "A"
title: "人声克隆工具"
title_en: "Voice Cloning Tools"
summary: "克隆声音在技术上已很成熟，真正的问题是同意与用途。"
summary_en: "Cloning a voice is technically mature; the real questions are consent and use."
level: "core"
tags: ["人声克隆", "合成人声", "同意", "权利"]
tags_en: ["voice cloning", "synthetic voice", "consent", "rights"]
alias: ["人声克隆", "声音克隆", "voice cloning", "换声"]
order: 5
links: ["[[glossary:timbre]]", "[[instrument:voice]]", "[[glossary:monitoring]]"]
instances: []
sources:
  - https://elevenlabs.io/docs/eleven-creative/voices/voice-cloning
  - https://elevenlabs.io/use-policy
updated: "2026-11-28"
example_mode: "references"
example_basis: "克隆工具应区分短样本条件生成与专门训练，并核对平台禁止用途；示范声音播放既不能证明模型经过训练，也不能证明参考录音可合法使用，本页不构成法律保证。"
---

::: zh
给一段几十秒的录音，工具就能合成出相似的声音唱歌。这项能力对配音、语言本地化和独立创作者都有实际用途，也让人担心被冒用。技术上能做不等于可以随便做。本页按声音来源、用途与书面同意给出核验步骤；平台条款不等于著作权，也不等于不侵权，具体边界请向律师核实。

## 问题：能力成熟之后

短样本条件生成与专门训练是两回事：前者用几十秒参考在推理时条件化，后者用大量录音改变模型权重。产品演示常把两者混着说，但对你而言差别很大，因为它决定你需要什么层次的授权。任何示范声音的播放都不能证明模型是否经过训练，也不能证明参考录音可以合法使用，所以本页不用试听作证据。

## 读者前提与学习目标

前提：你能区分私人草稿、商业发行与冒充他人三类用途，知道书面同意应包含什么。学完后你应能做到四件事：确认声音来源与授权主体；写出用途、期限与撤回方式；标注合成结果并保存原始录音；发现冒用时先固定证据再联系平台。

## 判断标准：三个来源三类用途

先看声音来源：自己的声音、获得书面同意的声音，还是公开人物的声音。再看用途：私人草稿、商业发行，还是冒充他人。三类用途边界完全不同。克隆质量越高，误用风险越大。平台条款通常禁止未经同意克隆他人声音，但执法依赖举报与检测，不能把平台许可当成授权证明。

| 声音来源 | 必须取得 | 可用范围 |
|---|---|---|
| 自己的声音 | 无需外部同意 | 按平台条款使用 |
| 他人书面同意 | 用途、期限、撤回方式 | 限定在同意范围内 |
| 公开人物 | 明确授权与代言规则 | 通常阻断商业使用 |
| 来源不明 | 无 | 阻断，待确认 |

## 可执行步骤

1. 确认声音来源属于哪一类，来源不明就标为阻断，不进入生成。
2. 取得书面同意，写清用途、期限、地域与撤回方式，并保存签字版本。
3. 保存原始录音与授权记录，放进项目文件夹，注明核验日期。
4. 合成结果标注为合成，避免听众误以为是真人演唱。
5. 商业项目开始前，确认平台与发行方的要求，并把条款快照存档。
6. 不用克隆声音制作政治、欺诈或色情内容。
7. 发现自己的声音被冒用，先固定证据（录屏、链接、时间），再联系平台。
8. 把授权链与用途记录随交付一起归档，权利资料见[署名与披露](../attribution-and-disclosure/)。

## 图示：工具选择决策树

```image
{"src":"assets/images/choosing-a-tool.svg","alt":"先定义交付物，再检查控制、文件、权利、成本和隐私，最后才试听音质。","alt_en":"Define the deliverable, then check control, files, rights, cost and privacy before comparing sound quality.","caption":"自绘示意图：任何硬门不满足，先换路线。","caption_en":"Original diagram: change route when any hard gate fails.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一次本地化配音的授权链

一支团队要把有声书本地化到另一种语言，使用 narrator 的短样本做条件生成。团队把授权链逐项存档。

| 环节 | 记录 | 结果 |
|---|---|---|
| 声音来源 | 签约 narrator 本人 | 有授权主体 |
| 书面同意 | 含用途、期限、撤回方式 | 通过 |
| 原始录音 | 项目文件夹留存 | 可追溯 |
| 用途 | 有声书商业发行 | 在同意范围内 |
| 标注 | 片尾注明合成 | 听众不误认 |
| 平台条款 | 快照存于当日 | 禁止用途已核对 |

结论是工具可用且风险可控；若换成公开人物的录音，同一流程会因缺少授权而阻断。声音路线差异见[歌声合成路线](../model-ace-studio/)。

## 失败案例与排查

- 把短样本条件生成说成"已获授权"：区分推理条件化与专门训练，重新核授权。
- 口头同意不留证：补签书面文件，写清用途、期限与撤回方式。
- 合成结果不标注：在片尾或元数据注明合成，避免误导听众。
- 商业用途超出同意范围：停止发行，重新取得授权或换声音。
- 平台条款只看演示页：保存条款快照并核对禁止用途。
- 发现冒用却未固定证据：先录屏与记录链接、时间，再联系平台。

## 练习与验收标准

为一个虚构的本地化项目写出完整授权链：声音来源、书面同意、原始录音、用途、标注方式与平台快照。交付授权文件、用途说明与一张阻断/放行表。验收标准是：来源类别明确；书面同意含用途、期限与撤回方式；原始录音已存档；用途在同意范围内；合成结果有标注；平台禁止用途已逐条核对；至少一项因来源不明被阻断。做到这些，你得到的是可追溯的授权判断，而不是一句"技术上没问题"。
:::

::: en
Give a tool thirty seconds of speech and it can sing in a similar voice. The capability has real uses in dubbing, localisation and independent production, and it raises fears of impersonation. Being technically possible is not the same as being permissible. This page gives a verification workflow based on voice source, use and written consent; platform terms are not copyright ownership and not a guarantee of non-infringement, so confirm specifics with a lawyer.

## The problem: after the capability matures

Short-sample conditional generation and dedicated training are different things: the first conditions inference on seconds of reference audio, while the second changes model weights with many recordings. Product demos blur the two, but the distinction matters to you because it decides what level of authorisation you need. Playing a demo voice proves neither that a model was trained nor that the reference recording may lawfully be used, so this page uses no audition as evidence.

## Prerequisites and learning goals

You need to distinguish private drafts, commercial release and impersonation, and to know what written consent should contain. By the end you should be able to identify the voice source and authorising party; write use, term and withdrawal terms; label synthetic results and retain the original recording; and preserve evidence before contacting a platform about impersonation.

## Acceptance criteria: three sources, three uses

Start with the source: your own voice, a voice with written consent, or a public figure's voice. Then the use: private draft, commercial release or impersonation. The three have very different boundaries. The better the clone, the greater the misuse risk. Platform terms generally forbid cloning another person's voice without consent, but enforcement depends on reports and detection, so platform permission is not proof of authorisation.

| Source | Required | Allowed scope |
|---|---|---|
| Your own voice | No external consent | Per platform terms |
| Written consent from another | Use, term, withdrawal | Within the consented scope |
| Public figure | Explicit licence and endorsement rules | Usually blocked commercially |
| Unknown source | None | Blocked, pending confirmation |

## Executable steps

1. Identify which source category the voice belongs to; block anything unknown before generation.
2. Obtain written consent naming use, term, territory and withdrawal, and keep the signed version.
3. Retain the original recording and permission record in the project folder with a verification date.
4. Label the synthetic result so listeners are not misled into thinking it is a real performance.
5. Before commercial use, confirm platform and distributor requirements and archive a terms snapshot.
6. Never use cloned voices for political, fraudulent or sexual content.
7. If your voice is impersonated, preserve evidence (screenshots, links, timestamps) before contacting the platform.
8. Archive the consent chain and use record with delivery; see [attribution and disclosure](../attribution-and-disclosure/).

## Diagram: the tool-choice decision tree

```image
{"src":"assets/images/choosing-a-tool.svg","alt":"先定义交付物，再检查控制、文件、权利、成本和隐私，最后才试听音质。","alt_en":"Define the deliverable, then check control, files, rights, cost and privacy before comparing sound quality.","caption":"自绘示意图：任何硬门不满足，先换路线。","caption_en":"Original diagram: change route when any hard gate fails.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a consent chain for localisation

A team localised an audiobook into another language using a narrator's short sample for conditional generation. It archived the consent chain item by item.

| Link | Record | Result |
|---|---|---|
| Voice source | Contracted narrator | Authorising party identified |
| Written consent | Use, term, withdrawal | Pass |
| Original recording | Kept in project folder | Traceable |
| Use | Commercial audiobook release | Within consent scope |
| Labelling | Synthetic noted in credits | Listeners not misled |
| Platform terms | Snapshot saved that day | Prohibited uses checked |

The tool was usable and the risk contained; substituting a public figure's recording would block the same workflow for lack of authorisation. Voice-route differences are covered in [the ACE Studio card](../model-ace-studio/).

## Failure cases and troubleshooting

- Conditional generation presented as authorised: separate inference conditioning from dedicated training and recheck consent.
- Verbal consent left untraced: obtain a signed document naming use, term and withdrawal.
- Synthetic result unlabelled: note it in credits or metadata so listeners are not misled.
- Commercial use beyond the consent scope: stop release and obtain new authorisation or change voice.
- Platform terms read only on a demo page: save a terms snapshot and check prohibited uses.
- Impersonation reported without evidence: capture screenshots, links and timestamps before contacting the platform.

## Exercise and acceptance criteria

Write a complete consent chain for a fictional localisation project: voice source, written consent, original recording, use, labelling and platform snapshot. Submit the consent file, use statement and a block/release table. Pass when the source category is explicit; written consent names use, term and withdrawal; the original recording is archived; use stays within consent; the synthetic result is labelled; prohibited uses were checked item by item; and at least one item is blocked for an unknown source. Then you have a traceable authorisation judgement rather than a confident claim that it works technically.
:::
