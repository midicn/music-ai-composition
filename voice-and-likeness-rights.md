---
id: "voice-and-likeness-rights"
site: "ai"
cat: "G"
title: "声音与肖像权"
title_en: "Voice and Likeness Rights"
summary: "声音能指向具体的人，用之前先拿到能拿出来的同意"
summary_en: "A voice points to a specific person; get consent you can show before using it"
level: "core"
tags: ["声音权", "肖像", "同意", "合成"]
tags_en: ["voice rights", "likeness", "consent", "synthesis"]
alias: ["声音权", "肖像权", "voice rights"]
order: 3
links: ["[[instrument:voice]]", "[[glossary:master-rights]]", "[[glossary:music-copyright]]"]
instances: []
sources: ["https://www.copyright.gov/ai/Copyright-and-Artificial-Intelligence-Part-1-Digital-Replicas-Report.pdf", "https://elevenlabs.io/use-policy"]
updated: "2026-11-28"
example_mode: "references"
example_basis: "声音与肖像权需要确认法域、当事人许可及服务使用规则，声音像不像只是事实之一；播放克隆声音不能证明有权使用其身份或录音。"
---

::: zh
## 先把问题问对：声音指向谁

AI 复现歌手声音的技术问题往往最先出现，真正的问题是：听众会不会把声音认成某个具体的人？词曲版权、录音制作者权、表演者权和声音人格利益并不相同。买到母带不等于可以复制声线，一次演唱许可也不等于可以永久训练模型。

不同法域对声音、姓名、形象、公开权和人格利益的保护方式不同。本文只做项目预检，不是法律意见，也不保证合同、标注或来源凭证能消除风险。高价值发行、广告、政治用途和争议处理应交由有资格的顾问按地区审核。核验优先使用监管机构和平台官方资料，再回到现行法律、合同与原始证据。

```image
{"src":"assets/images/lyric-writing-for-ai.svg","alt":"声音使用从可识别性、同意、用途、披露到证据形成检查链；任何一项未知都暂停发布。","alt_en":"A voice-use chain runs from identifiability and consent through purpose, disclosure and evidence; any unknown pauses release.","caption":"自绘示意图：技术相似度不是授权，先确认指向谁，再确认每一次用途。","caption_en":"Original diagram: technical similarity is not permission; identify the person, then clear each use.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可识别性：像不像不是唯一标准

可识别性不只看音色相似度。口音、咬字、呼吸、颤音、常用语汇、演唱习惯，加上姓名、头像、作品名、封面和宣传文案，都可能让受众把合成声音与真人联系起来。即使声音只说“像某类歌手”，只要项目名称、艺人账号或广告语境完成指向，仍可能产生冒认风险。

把判断写成事实：记录参考了谁的哪些特征、是否使用真人录音、是否出现艺人姓名或肖像，以及普通听众会如何理解。无法判断就按未知处理，删除指向性名称并换用通用音色。公开人物、戏仿、评论和风格学习不自动豁免；边界取决于用途、语境与当地规则，参见[风格模仿](../style-mimicry/)。

## 克隆与模仿：先取得明确同意

克隆、模仿、声音转换、歌声合成和“致敬式”翻唱，都可能涉及声音与形象。不要用“只是风格”“只改了一点”回避同意。优先让声音本人直接授权；经纪人、公司或遗产管理人签字时，还要核验其代理权限和可处分的权利。

同意应分层。第一层允许录制、上传和生成特定声音模型；第二层允许把生成结果用于指定项目；第三层允许发布、广告、转授权或继续训练。每层分别写清，不能默认第一层覆盖后两层。若使用别人提供的录音，还要同时确认录音、表演者和声音本人的许可，客户口头保证不能替代原始文件。更细的拆分见[声音克隆的同意](../voice-cloning-consent/)。

## 同意书要点：把“可以”变成可执行边界

一份可核验的同意书至少写清以下内容：

- **主体与权限**：双方身份、声音指向的人、肖像使用范围、监护人、代理人或遗产管理人的权限证明。
- **声音与素材**：允许使用的原始录音、语言、音域、音色特征、可否修音、变调、拼接和训练模型。
- **用途与排除项**：具体作品、广告、新闻、教育、游戏、社交短视频等；明确禁止冒充、诈骗、色情、政治宣传或其他敏感用途。
- **范围**：媒介、平台、地区、期限、独家与转授权，以及项目结束后模型和素材如何删除或保留。
- **报酬**：一次性费用、版税、分成基数、报表与审计、税费、退款和额外用途计价。
- **署名与披露**：署名位置、合成说明、平台标签、元数据与字幕；披露不能替代授权。
- **撤回与终止**：通知方式、生效时间、下架期限、已发行实体和广告如何处理、费用结算。
- **证据与签署**：双方可读的语言、签署日期、录音版本、附件、电子签名和存放位置。

除非双方理解并逐项确认，不要接受“永久、全球、任何用途、可任意转授权”的模板。新增地区、延长广告期、换发行平台或用于另一首歌，都要重新检查范围。

```rights-check
{"title":"声音与肖像使用检查","title_en":"Voice and likeness use check","description":"逐项核对用途、地区、媒介、输入、声音同意、商用和披露；否为阻断，未知或缺少证据都暂停发布。","description_en":"Check purpose, territory, media, inputs, voice consent, commercial use and disclosure. No blocks release; unknown or missing evidence pauses it."}
```

## 报酬、署名与披露：三件事分别做

报酬决定交易是否公平，署名决定身份如何被记录，披露决定受众是否被误导，三者不能互相替代。写清固定费、版税或分成的计算口径，尤其要区分声音授权费、录音使用费、表演费和模型使用费。不要只写“合理报酬”，也不要把一次买断默认成永久买断。

署名应指向真实贡献者：声音提供者、演唱者、词曲作者、制作人和合成操作者。披露说明哪里使用了 AI 或声音转换，程度按合同、发行方和平台规则执行；广告、新闻、教育和高仿真内容通常需更醒目的说明。标注“AI 合成”不能洗白未获同意的克隆，艺人姓名也不能被用作免费背书。操作细则见[署名与披露](../attribution-and-disclosure/)和[元数据与署名](../metadata-and-credits/)。

## 未成年人、已故艺人与跨境使用

未成年人不能只靠口头点头。先确认当地关于年龄、监护同意和儿童数据的要求，再由监护人签署，并限制录音保存、模型训练、公开画像和定向广告。监护人签字不能绕过平台年龄规则或数据保护义务。

已故艺人的声音、姓名和形象可能由遗产、继承人、经纪机构或法定期限管理，不能假设去世就可自由使用。先确认权利主体、授权链和适用地区，再谈致敬或商业复刻。

跨境项目分三层看：团队和服务器在哪里，声音数据传到哪里，成品在哪些地区发行。声音人格利益、隐私、数据跨境和平台条款是不同问题；一地同意不自动覆盖另一地。把发行地、投放地和数据处理地列入权利表，必要时分别许可。参见[跨境使用与权利](../cross-border-rights/)。

## 平台条款：上传权不等于发布权

工具允许上传声音，只说明账户能使用某项功能，不说明你拥有声音权利或输出可商用、发行。逐版核对克隆资格、商用套餐、广告与政治内容限制、冒充禁令、披露、输出许可、删除和申诉。保存条款版本、链接或快照、查看日期和账户套餐。

平台要求声音本人完成账户内验证时，不要把验证借给同事或客户；输出被下架时，先核对平台理由与原始同意，再决定申诉、修改或删除。平台许可、第三方权利和版权可保护性应分开判断；参见[平台条款](../platform-terms/)与[AI 输出与版权](../copyright-of-ai-output/)。

## 证据链：先留证，再发布

证据不是一张来源标签，而是一条能复核的链。保存原始录音及哈希、声音提供者身份核验、签署版同意书、代理权限、合同、付款记录、模型与版本、提示和参数、生成日期、操作人、输出哈希、修改记录、披露文案、发布链接、平台回执和撤回记录。敏感声纹、身份证件和私人联系方式限制访问，不进入公开仓库。

来源凭证可以记录编辑与生成过程，却不证明所有权或同意；水印、检测分数和“AI 生成”标签也不是权利证明。参见[来源凭证与 C2PA](../provenance-c2pa/)与[过程记录](../documentation-of-process/)。发现冒用后，先截屏、录音、保存链接与时间戳，再核对许可并联系平台或权利人；不要先公开争吵或覆盖原始文件。

## 案例：同一段声音，三种不同结论

**案例一，买下母带却想克隆。** 制作人取得录音授权并剪了广告，随后生成“同歌手声线”的新口播。录音授权没有覆盖克隆和新广告语境；应暂停，另取本人同意，或改用不指向真人的通用配音。

**案例二，标了“致敬”的 AI 翻唱。** 视频写明“致敬”，封面却使用艺人姓名和形象，声音复现其标志性咬字。“致敬”不自动构成戏仿，也不能消除代言误认。应删除误导性包装，评估当地例外，必要时换声音或取得许可。

**案例三，授权到期后继续投放。** 配音演员只同意声音用于一款游戏两年、两个地区。发行商却转去制作另一地区的手机广告，且原协议禁止转授权。文件已生成也不代表新用途获准；应重新签约、约定报酬并更新披露。

## 练习：给一个声音项目做权利核验

选一个真实或虚构项目，例如“为独立游戏制作一段 AI 主题曲，并在短视频平台投放广告”。完成五步：

1. 写清声音指向谁、使用了哪些录音、是否复现口音或演唱习惯，以及普通听众会如何理解。
2. 做一张权利表，分别列词曲、录音、表演、声音、肖像、平台输出和披露义务。
3. 起草一页同意书，至少包含用途、媒介、地区、期限、撤回、报酬、署名、转授权和模型删除。
4. 保存一条证据链，并运行上方的权利检查；任何“否”都阻断，任何“未知”都补证。
5. 写一版披露文案和一份停止发布说明，说明缺什么、谁负责、何时复核。

验收标准不是“听起来能用”，而是权利可追溯到主体、使用落在约定范围内、撤回可执行、受众不会误认成真人表态。达不到就换路线；发布前仍有争议，先暂停。这里不提供法律保证，具体项目应回到官方监管资料、平台现行条款和专业意见。

::: en
## Start with the right question: who does the voice point to?

Recreating a singer's voice with AI makes the technical problem obvious, but the decisive question is different: will listeners attribute the voice to a specific person? Composition copyright, recording rights, performer rights and interests in voice or likeness are not interchangeable. Buying a master recording does not buy the singer's vocal identity. Permission for one performance does not automatically permit permanent voice-model training.

Protection for voice, name, image, publicity and personality differs across jurisdictions. This article is a project-screening method, not legal advice, and it does not guarantee that a label, contract or provenance record eliminates risk. High-value releases, advertising, political uses and disputes require review by qualified advisers in the relevant jurisdictions. Begin with official regulators and platform materials, then check current law, contracts and original evidence.

```image
{"src":"assets/images/lyric-writing-for-ai.svg","alt":"声音使用从可识别性、同意、用途、披露到证据形成检查链；任何一项未知都暂停发布。","alt_en":"A voice-use chain runs from identifiability and consent through purpose, disclosure and evidence; any unknown pauses release.","caption":"自绘示意图：技术相似度不是授权，先确认指向谁，再确认每一次用途。","caption_en":"Original diagram: technical similarity is not permission; identify the person, then clear each use.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Identifiability: resemblance is not the only test

Identifiability is not a timbre score. Accent, articulation, breathing, vibrato, vocabulary, performance habits, the artist's name, portrait, title, cover and promotional copy can all connect synthetic audio to a real person. Even a direction such as “like a singer in this genre” may become identifying when the project name, artist account or advertising context supplies the link.

Record facts instead of writing “it does not sound like them.” Note whose features were referenced, whether real recordings were used, whether names or portraits appear, and how an ordinary listener might understand the package. Treat uncertainty as unknown, remove identifying names, switch to generic timbre descriptions and review again. Public figures, parody, criticism and style learning are not automatic exemptions. The boundary depends on use, context and local rules; see [Style Mimicry](../style-mimicry/).

## Cloning and imitation: obtain explicit consent

Cloning, imitation, voice conversion, singing synthesis and “tribute” covers can all involve voice and likeness. Do not use “only a style” or “slightly changed” to avoid consent. Prefer direct permission from the person whose voice is used. When an agent, company or estate signs, verify the representative's authority and which rights they can grant.

Consent should be layered. The first layer covers recording, uploading and creating a specified voice model. The second covers using generated output in a specified project. The third covers publication, advertising, sublicensing or further training. Write each layer separately; the first does not imply the others. If someone else supplies the recording, also clear the recording, performance and individual's voice interests. A client's oral assurance is not a substitute for source documents. See [Consent for Voice Cloning](../voice-cloning-consent/) for a fuller breakdown.

## Consent terms: turn “yes” into enforceable boundaries

A verifiable consent record should address at least these points:

- **Parties and authority**: identities, the person identified by the voice, likeness scope, and proof of guardian, agent or estate authority.
- **Voice and source material**: approved recordings, languages, range, timbre features, editing, pitch shifting, splicing and model training.
- **Uses and exclusions**: named works, advertising, news, education, games and short video; express bans on impersonation, fraud, sexual content, political messaging or other sensitive uses.
- **Scope**: media, platforms, territory, term, exclusivity, post-production transfer, sublicensing, and deletion or retention of models and source files after the project.
- **Payment**: fixed fees, royalties, revenue base, reporting cycle, audit rights, taxes, refunds and pricing for additional uses.
- **Credit and disclosure**: credit placement, synthetic-voice wording, platform labels, metadata and captions. Disclosure does not replace permission.
- **Withdrawal and termination**: notice method, effective date, takedown deadline, treatment of released physical copies and live ads, and final payment.
- **Evidence and execution**: a language both sides read, signature date, recording version, attachments, electronic signature and evidence location.

Do not accept “perpetual, worldwide, any use, freely sublicensable” boilerplate unless both sides understand and confirm every element. New territories, longer ad flights, new distribution platforms or another song trigger a fresh scope review.

```rights-check
{"title":"声音与肖像使用检查","title_en":"Voice and likeness use check","description":"逐项核对用途、地区、媒介、输入、声音同意、商用和披露；否为阻断，未知或缺少证据都暂停发布。","description_en":"Check purpose, territory, media, inputs, voice consent, commercial use and disclosure. No blocks release; unknown or missing evidence pauses it."}
```

## Payment, credit and disclosure: handle them separately

Payment concerns a fair transaction, credit records who contributed, and disclosure tells the audience what was synthesized. None substitutes for another. Define fixed fees, royalties or revenue shares, and separate voice-consent fees from recording, performance and model-use fees. Avoid “reasonable compensation” without a formula, and never treat a one-time buyout as perpetual by default.

Credit should identify real contributors: voice provider, performer, songwriter, producer and synthesis operator. Disclosure explains where AI or voice conversion was used. Follow the contract, distributor and platform requirements; advertising, news, education and high-fidelity output often require more prominent notice. An “AI-generated” label cannot legitimize an unconsented clone, and an artist's name must not become a free endorsement. See [Attribution and Disclosure](../attribution-and-disclosure/) and [Metadata and Credits](../metadata-and-credits/).

## Minors, deceased artists and cross-border use

A minor's oral assent is insufficient. Check local rules on age, guardian consent and children's data, obtain the guardian's signature, and restrict recording retention, model training, public profiles and targeted advertising. Guardian consent does not bypass platform age rules or data-protection duties.

A deceased artist's voice, name and image may be managed by an estate, heirs, representatives or a statutory post-mortem regime. Do not assume that death makes them free to use. Confirm the rightsholder, chain of title and jurisdiction before discussing tributes, documentaries or commercial recreations.

For cross-border work, ask at least three questions: where are the team and servers, where does voice data travel, and where will the finished work be released? Voice and likeness interests, privacy, data transfer and platform terms are separate issues. Consent in one place does not automatically cover another. List target release and advertising territories alongside processing locations, and obtain separate permissions where needed. See [Cross-Border Use and Rights](../cross-border-rights/).

## Platform terms: upload permission is not publication permission

A tool's ability to accept a voice proves only that an account can use a feature. It does not prove ownership, commercial permission or release clearance. Check each version for cloning eligibility, commercial plans, advertising and political-content limits, impersonation bans, disclosure duties, output licences, deletion mechanisms and appeals. Save the terms title, version, link or snapshot, review date and account plan.

If a platform requires the voice owner to complete in-account verification, do not lend that verification to colleagues or clients. If output is removed, first compare the platform reason with the original consent, then decide whether to appeal, revise or delete. Keep platform permission, third-party rights and copyright protectability separate; see [Platform Terms](../platform-terms/) and [Copyright of AI Output](../copyright-of-ai-output/).

## Evidence: preserve the chain before release

Evidence is not one provenance label. Keep original recordings and hashes, identity checks, signed consent, representative authority, contracts, payment records, model and version, prompts and parameters, generation dates, operator, output hashes, edit history, disclosure copy, publication links, platform receipts and withdrawal records. Restrict access to sensitive voiceprints, identity documents and private contact details; do not place them in public repositories.

A provenance credential may record creation and editing, but it does not prove ownership or consent. Watermarks, detection scores and “AI-generated” labels are not rights evidence either. See [Provenance Credentials and C2PA](../provenance-c2pa/) and [Process Documentation](../documentation-of-process/). If misuse appears, capture screenshots, audio, links and timestamps, then check permissions and contact the platform or rightsholder. Do not argue publicly first or overwrite original files.

## Cases: three outcomes for similar voice material

**Case 1: the master is licensed, but the voice is not.** A producer licenses a recording, cuts an advertisement, then asks a tool to create new narration “with the same singer's voice.” The recording licence does not cover cloning or the new advertising context. Stop generation, obtain the person's consent, or use a generic voice that does not identify the artist.

**Case 2: an AI cover labelled “tribute.”** The title says “tribute,” but the cover uses the singer's name and portrait while the audio reproduces a signature vocal habit. “Tribute” is not automatically parody and does not remove commercial-endorsement confusion. Remove misleading packaging, assess local exceptions and change the voice or obtain permission where necessary.

**Case 3: use continues after expiry.** A voice actor permits a voice for one game, for two years in two territories. The publisher reuses the model in a mobile advertisement in another territory, although sublicensing was prohibited. Even though the files exist, the new use exceeds scope. Renew the agreement, agree compensation and update disclosure rather than relying on the old contract.

## Exercise: run a rights check for one voice project

Choose a real or fictional project, such as “make an AI theme song for an indie game and advertise it on short-video platforms.” Complete five steps:

1. State who the voice points to, which recordings were used, whether accent or performance habits are reproduced, and how an ordinary listener will understand the result.
2. Build a rights table for composition, recording, performance, voice, likeness, platform output and disclosure.
3. Draft a one-page consent covering use, media, territory, term, withdrawal, payment, credit, sublicensing and model deletion.
4. Preserve an evidence chain and run the rights check above. Every “no” blocks; every “unknown” needs evidence.
5. Write disclosure copy and a stop-release note stating what is missing, who owns the next action and when review occurs.

Pass when each right traces to a person, each use sits within scope, withdrawal has an executable route and listeners will not mistake synthetic material for the real person's statement. If those conditions fail, change route and pause while a dispute remains. This is not a legal guarantee; return to official regulatory materials, current platform terms and qualified professional advice for the actual project.
:::
