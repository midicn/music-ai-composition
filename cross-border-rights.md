---
id: "cross-border-rights"
site: "ai"
cat: "G"
title: "跨境使用与权利"
title_en: "Cross-Border Rights"
summary: "同一份授权换了地区，可能连谁收钱都说不清"
summary_en: "The same licence may not answer who gets paid across a border"
level: "core"
tags: ["跨境", "授权地域", "出口管制", "配音发行"]
tags_en: ["cross-border", "territory", "export control", "dubbing"]
alias: ["跨境授权", "全球授权", "territory rights"]
order: 165
links: ["[[glossary:sync-license]]", "[[glossary:mechanical-license]]", "[[glossary:neighboring-rights]]"]
instances: []
sources:
  - https://www.wipo.int/en/web/treaties/ip/berne/index
  - https://www.wipo.int/web-publications/rights-clearance-a-guide-for-independent-filmmakers/en/3-rights-assessed-during-clearance.html
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页讨论不同地区的音乐权利与许可，需要核对条约框架、具体使用方式及适用法律；曲目回放不能证明跨境授权、地域范围或权利已清理。"
---

::: zh
在本国写得很完整的授权，到了另一个国家，可能连「谁有权收钱」都答不上来。本页把跨境项目拆成可逐行核对的清权表和操作步骤。本页不构成法律意见；平台许可不等于著作权，也不等于不侵权，具体授权由权利人与适用法律决定。

## 问题：全球两个字解决不了什么

权利、集体管理、出口管制、配音发行是四条不同的线，不会因为合同里写了「全球」就自动打通。一条广告在本国上线没问题，换到另一个地区，可能同时缺同步许可、母带授权、当地集体管理记录和声音同意书。把「全球」当作结论，等于把四个待确认项一次性遮住。

## 读者前提与学习目标

前提：你能列出投放地区、语种、平台与使用的素材来源，并取得授权文本的快照。学完后你应能做到四件事：把四条线分开核对；按地区建清权表；识别配音与合成声音需要额外确认的项；写出待确认、阻断与已清理三种结论之一。

## 四条线与权利分层

| 变量 | 本地项目常见做法 | 跨境时要确认 | 可能的代价 |
|---|---|---|---|
| 保护范围与期限 | 按本国法判断 | 来源国、期限、是否已进入公有领域 | 重新清权 |
| 收款与集体管理 | 本地版权组织代收 | 对方国家由谁收、两边是否互惠 | 双重收费或漏收 |
| 出口与制裁 | 通常不涉及 | 软件、模型、服务是否受限 | 交付延迟或改方案 |
| 配音与发行 | 单一语种、单一平台 | 声音授权地域、字幕版本、平台分区 | 重录或重签 |

作品、录音、表演、声音形象各归各。一份同步许可可能只覆盖影音同步，不覆盖复制与发行；一份母带许可可能只覆盖特定地区。平台声称「全球可用」，也不等于每个国家的集体管理组织都收得到钱。条约框架提供底线，具体使用方式仍要按当地法律核对；本页核验日为 2026-11-28，条款可能变化，不写永久承诺。

## 可执行步骤：按地区建清权表

1. 列出全部投放地区、语种、平台与剪版版本，作为清权表的列。
2. 对每个地区逐行写作品、录音、表演、声音四类权利的来源、期限与联系人。
3. 核对来源国与保护期限，确认是否进入公有领域；不确定项写「待确认」。
4. 查当地集体管理组织是否覆盖该用途，是否与本国互惠，记录查询日期与来源。
5. 拆分配音：声音授权地域、翻译署名与改编范围、发行分区分别成行。
6. 合成声音另查原始声音来自谁，那份同意书覆盖哪些语言与地区。
7. 按服务形态核对软件、模型权重与云端处理是否受出口或制裁限制，分类交由专业机构判断。
8. 每行给出结论：已清理、待确认或阻断；任一项为否即暂停交付，参照[AI 合同清单](../contract-checklist/)。

## 图示：六项并列核验

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一条广告投放三个地区的清权表

以下为虚拟教学项目，不代表任何真实授权状态或法律结论。

| 行 | 地区 A | 地区 B | 地区 C | 结论 |
|---|---|---|---|---|
| 同步许可 | 已取得，12 个月 | 已取得，6 个月 | 待确认 | 阻断 C |
| 母带授权 | 覆盖 A | 仅覆盖 B | 未覆盖 | 阻断 C |
| 集体管理 | 本地组织覆盖 | 互惠待确认 | 无记录 | 待确认 B、C |
| 声音同意 | 单一语种 | 含配音语种 | 含合成声音 | 待确认 C |
| 平台分区 | 已列出 | 字幕版本齐 | 缺字幕版本 | 待确认 C |
| 出口限制 | 不涉及 | 不涉及 | 需专业判断 | 待确认 C |

六行里有四行在地区 C 未通过，因此不能因为合同写了「全球」就放行。清权表要留下来源、期限、联系人与核验日期，而不是只留最终文件；相关披露写法见[署名与披露](../attribution-and-disclosure/)。

## 失败案例与排查

- 以为全球授权真的覆盖全球：按地区拆行，逐项写来源与期限。
- 以为集体管理组织之间自动互惠：索取书面覆盖说明，记录查询日期。
- 配音演员授权只写本国：补签地区、期限与媒介，并确认是否允许克隆或训练。
- 平台条款与当地法冲突：以当地要求为准重新核对，不由平台条款代替。
- 把字幕版本当作发行完成：确认平台分区与 cue sheet，参照[配乐时间表](../cue-sheet-template/)。
- 合成声音漏问来源：补查原始声音的主体与同意书范围。
- 出口管制只问文件能否寄出：按服务形态核对远程访问与本地处理是否受限。

## 练习与验收标准

选一个虚拟的广告项目，设定三个投放地区与两种语言，做一张至少六行的清权表。验收标准是：每个地区都有独立列；作品、录音、表演、声音四类权利分别出现；至少三项写明核验日期与来源；未知项写「待确认」而非空白；任一项为否时结论写「阻断」；结尾明确声明本表不构成法律保证。做到这些，你得到的是一张能交给律师继续核对的清权表，而不是一句「全球可用」。
:::

::: en
A licence that looks complete at home can arrive in another country unable to answer even who collects the money. This page splits cross-border work into a clearance table you can check row by row. It is not legal advice: platform terms are not copyright ownership and not a guarantee of non-infringement; actual rights are determined by rightsholders and applicable law.

## The problem: why "worldwide" solves nothing

Rights, collective management, export control and dubbing are four separate lines. Writing "worldwide" in a contract does not connect them. An ad that clears at home may simultaneously lack a sync licence, a master authorisation, a local collecting-society record and voice consent abroad. Treating "worldwide" as a conclusion hides four open questions at once.

## Prerequisites and learning goals

You need the territories, languages, platforms and sources of every asset, plus snapshots of the licence texts. By the end you should be able to keep the four lines separate; build a clearance table by territory; identify the extra checks for dubbing and synthetic voice; and write one of three verdicts: cleared, pending or blocked.

## Four lines and layered rights

| Variable | Common local practice | What to confirm across borders | Possible cost |
|---|---|---|---|
| Scope and term | Judged under local law | Country of origin, term, public-domain status | Clearing rights again |
| Collection and collective management | A local society collects | Who collects in the other country, whether the two societies reciprocate | Double payment or missed revenue |
| Export and sanctions | Usually not considered | Whether software, models or services are restricted | Delayed delivery or a changed plan |
| Dubbing and release | One language, one platform | Voice territory, subtitle versions, platform regions | Re-recording or re-signing |

The composition, the recording, the performance and the voice are separate. A sync licence may cover audiovisual synchronisation but not reproduction and distribution; a master licence may cover one territory only. A platform claiming global availability does not mean every national collecting society receives money. Treaties set a floor, but each use must be checked under local law. Verification date for this page is 2026-11-28; terms can change and no permanent promise is made.

## Executable steps: build a clearance table by territory

1. List all territories, languages, platforms and cutdown versions as table columns.
2. For each territory, add a row for composition, recording, performance and voice, with source, term and contact.
3. Check country of origin and protection term; mark public-domain status, writing "pending" when unsure.
4. Verify whether a local collecting society covers the use and whether it reciprocates; record the query date and source.
5. Split dubbing into voice territory, translation credit and adaptation scope, and release regions as separate rows.
6. For synthetic voice, ask whose voice is the source and which languages and regions that consent covers.
7. Check software, model weights and cloud processing against export or sanctions rules by service shape; leave classification to a specialist.
8. Mark each row cleared, pending or blocked; any "no" stops delivery, coordinated through the [AI Contract Checklist](../contract-checklist/).

## Diagram: six checks side by side

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a clearance table for three territories

The following is a fictional teaching project and does not describe any real licence status or legal conclusion.

| Row | Territory A | Territory B | Territory C | Verdict |
|---|---|---|---|---|
| Sync licence | Held, 12 months | Held, 6 months | Pending | Block C |
| Master authorisation | Covers A | Covers B only | Not covered | Block C |
| Collective management | Local society covers | Reciprocity pending | No record | Pending B, C |
| Voice consent | One language | Includes dubbing language | Includes synthetic voice | Pending C |
| Platform regions | Listed | Subtitle versions ready | Subtitle version missing | Pending C |
| Export limits | Not applicable | Not applicable | Specialist review needed | Pending C |

Four rows fail in territory C, so "worldwide" in the contract is not enough to release. Keep sources, terms, contacts and verification dates in the table, not just the final file; see [Attribution and Disclosure](../attribution-and-disclosure/).

## Failure cases and troubleshooting

- Assuming worldwide means worldwide: split by territory and write source and term for each row.
- Assuming collecting societies reciprocate automatically: request written coverage and record the query date.
- A voice actor's consent naming only one country: add territory, term and media, and confirm cloning and training terms.
- Platform terms conflicting with local law: recheck against local requirements rather than relying on the platform.
- Treating subtitle versions as a completed release: confirm platform regions and cue sheets, see the [Music Spotting Sheet](../cue-sheet-template/).
- Missing provenance for synthetic voice: check the source speaker and the scope of that consent.
- Asking only whether a file can be shipped: check remote access and local processing by service shape.

## Exercise and acceptance criteria

Take a fictional ad with three territories and two languages and build a clearance table of at least six rows. Pass when every territory has its own column; composition, recording, performance and voice each appear as a row; at least three rows carry a source and verification date; unknowns say "pending" instead of being blank; any "no" produces a "blocked" verdict; and the closing note states that the table is not legal advice. Then you have a table a lawyer can take further, not a single word called "worldwide".
:::
