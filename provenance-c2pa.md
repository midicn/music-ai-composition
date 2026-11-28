---
id: "provenance-c2pa"
site: "ai"
cat: "G"
title: "来源凭证与 C2PA"
title_en: "Provenance and Content Credentials"
summary: "凭证记录谁声明文件怎样生成与修改，不证明版权或事实正确"
summary_en: "Credentials record asserted creation and edit history, not copyright ownership or factual truth"
level: "core"
tags: ["来源凭证", "C2PA", "生成标记", "元数据"]
tags_en: ["provenance", "C2PA", "content credentials", "metadata"]
alias: ["C2PA", "内容凭证", "provenance"]
order: 150
links: ["[[glossary:music-copyright]]", "[[glossary:isrc]]", "[[glossary:master-rights]]"]
instances: []
sources: ["https://spec.c2pa.org/specifications/specifications/2.5/specs/C2PA_Specification.html", "https://spec.c2pa.org/specifications/specifications/2.3/explainer/_attachments/Explainer.pdf", "https://spec.c2pa.org/specifications/specifications/2.4/music/guidance_applying_content_credential_music_assets.html", "https://spec.c2pa.org/specifications/specifications/2.4/softbinding/Decoupled.html", "https://c2pa.org/conformance/"]
updated: "2026-11-28"
example_mode: "references"
example_basis: "来源凭证依靠签名、清单与资产绑定关系验证，须区分来源记录和内容真实性；单纯播放音频不会验证凭证链或证明素材获合法授权。"
---

::: zh
一首歌经过生成、实录、混音和平台转码，最后只剩文件名时，客户无法判断哪一段由人完成，也无法确认收到的是否仍是交付的那一版。来源凭证要让过程留下可核验记录，而不是给作品盖“可信”或“已清权”的章。

## 来源凭证到底是什么

来源凭证（Content Credential）是随资产保存、可读取和验证的结构化记录。C2PA 是相应技术规范，其清单（manifest）组合声明、引用和签名。清单可嵌入文件，也可用外部 sidecar 清单配合引用。它记录“某个签名主体声明发生了什么”，不证明声明完整、准确，更不是所有权授权书。

```image
{"src":"assets/images/when-not-to-use-ai.svg","alt":"六项决策条件中特别标出需要可验证来源：合同、审计和原始素材应回到证据链，来源凭证只提供其中一环。","alt_en":"A six-gate decision diagram highlights verifiable provenance: contracts, audits and source material belong in an evidence chain, with credentials providing only one link.","caption":"复用自绘示意图：来源凭证回答“谁声明了什么”，不证明版权或事实正确。","caption_en":"Reused original diagram: credentials show who asserted what; they do not prove copyright or factual truth.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 把 C2PA 拆开看

| 组成 | 在音乐交付里看什么 | 不能据此推出什么 |
|---|---|---|
| 断言 assertion | 创建、编辑、混音、转码等动作；工具、时间、来源类型 | 操作一定完整，或每个字段都由设备实测 |
| 声明 claim | 引用了哪些断言，采用哪个清单版本 | 作品归属或商业许可 |
| 签名 claim signature | 哪个签名主体确认了这份声明 | 签名主体就是作者、版权人或权利代理人 |
| 哈希与内容绑定 | 当前内容或指定部分是否仍对应清单 | 内容好听、原创或合法 |
| 素材 ingredient | 输入分轨、采样、人声、前代文件及其凭证 | 素材已获授权，或所有训练数据均合法 |
| 元数据 metadata | 曲名、创作者、ISRC、版权行、提示等描述 | 元数据本身不可伪造 |

哈希像文件的数字指纹：内容变了，重算结果通常会变。签名则用私钥保护声明，验证者用证书和公钥检查它是否由对应主体签署。两者作用不同，不能只看到一长串哈希就宣称来源已核验。签名还要结合可信时间戳、证书链、信任列表、有效期与撤销状态判断；普通自签名清单可以校验“未被改动”，却未必能回答“你是谁、为什么信你”。

元数据描述内容，C2PA 包装可验证来源。ISRC 标识一次录音，不是所有权证书；新混音、新剪辑通常要重新判断身份，不能沿用旧号制造连续性。

## 生成记录应写到什么粒度

音乐凭证不必复制整个工程，但要定位关键决策。官方音乐指南建议分别记录动作、`digitalSourceType` 和素材：动作说做了什么，来源类型说明如何完成，素材说明用了什么。纯生成可用 `trainedAlgorithmicMedia`，实录可用 `digitalCapture`，人工混音与生成式改写不能共用一个“AI 辅助”标签。C2PA 2.4 的 AI 披露断言可记录模型与人工监督，但不能替代动作和素材记录。

实操上，至少保存工具及版本、模型标识、生成时间、提示摘要、种子或任务编号、候选到选中版本的关系、人工修改时间点和导出规格。提示可能含客户机密或个人信息，公开凭证应放脱敏摘要，完整记录留在受控归档。只改第 42 秒的人声时，应标出时间范围，而不是暗示整首都是 AI 生成。方法可接[过程记录](../documentation-of-process/)和[版本管理](../versioning-ai-projects/)。

## 水印是另一条找回路线

水印把标识藏进内容，可能听不见，也可能直接听见；它不是 C2PA 清单。硬绑定直接联系内容与清单；软绑定用水印或指纹，在清单被剥离后从仓库找回候选清单。找回后仍要验证签名和内容绑定，不能把“检测到水印”当成“历史为真”。

音频水印要实测转码、重采样、响度处理、裁剪、叠混与短片段检测，并记录误报、漏报和多家算法叠加的行为。没有仓库、没有注册关系或平台不支持检测时，软绑定不会自动发挥作用。水印供应商声明“抗删除”也不是永久保证，应把检测报告和适用条件一起归档。

## 验证通过，边界仍然存在

验证要分清三件事：结构有效，表示清单和断言符合规范；签名有效，表示声明未改动且签名可校验；签名者可信，还要看证书、信任锚、时间与撤销信息。三者不能合并成“内容真实”。

一张签名有效的生成音乐凭证，不能证明它没有模仿受保护作品、训练素材合法、输出享有版权，也不能证明歌词中的事实为真。反过来，没有凭证可能是工具不支持、平台剥离或历史文件太旧，不能直接判定为假。可复现也不等于可验证：相同提示和种子未必得到相同波形，随机数、模型版本和服务环境都可能改变结果。

## 收到文件后的七步检查

1. **保全原件。** 保留原始下载、交付邮件或工单、文件名、大小和接收时间；在副本上检查，不先转码。
2. **记录校验环境。** 写下验证工具、版本、规范版本、信任列表和检查日期，避免只截一个绿色图标。
3. **定位活动清单。** 确认工具实际支持该音频容器；找不到清单时，区分不支持、未嵌入、已剥离和无法解析。
4. **逐层验证。** 查看结构、声明签名、哈希绑定、时间戳、证书链和撤销结果，保存完整报告而非只看总结。
5. **沿素材回溯。** 核对生成分轨、实录人声、采样和前代混音的引用；外部素材不可访问时，明确标记“仅见前次验证声明”。
6. **对照独立记录。** 将动作时间、工具版本和人工修改与工程日志、合同、许可、同意书及交付清单交叉核对。
7. **写结论与缺口。** 分开记录“已验证”“未验证”“不支持”和“失败”，由负责人决定补证、重导出或暂停使用。

## 删除、脱敏与篡改不是同一件事

正常编辑应由支持 C2PA 的工具生成新清单，引用上一版并记录修改；原签名不会替新内容背书。若直接改音频而不更新绑定，内容哈希会失配。移除整份清单可能让验证器找不到凭证，却不会抹掉交付方留存的副本；用另一份签名清单替换时，必须检查签名者和素材链，不能只看页面显示的名称。

出于隐私删除某些断言是规范支持的脱敏操作，会留下可见的删除标记。但“可脱敏”不等于“可悄悄改写”：检查者仍应判断删了什么、是否影响当前用途。录音被裁剪、重录或重新演唱属于新版本，应保存新文件和新记录，不能覆盖原始证据。

## 平台支持与长期归档

“某个平台支持 C2PA”必须拆成四问：支持哪些格式、保留还是重建清单、向用户显示什么、下载副本能否继续验证。上传页的 AI 标签、平台检测结果和文件内凭证是三套不同信号；录屏、重新上传和部分转码可能使它们分离。采购或交付前，用同一原始文件走一遍上传、处理、下载、再验证的小样测试，并保存结果。

归档采用双层保存：原始音频与嵌入或 sidecar 清单不动；另存验证报告、导出清单、哈希清单、工具版本、信任信息和权利证据。按[归档格式](../archive-formats/)保留工程与开放格式副本，为仓库和软绑定标识安排维护人。每年恢复样本，检查可读性、外部引用、签名状态和证书撤销信息；旧报告要重新验证，不能永久沿用当年的绿色状态。

## 案例：AI 伴奏加实录主唱

制作人用生成器做伴奏，再录入主唱，最后在 DAW 混音。理想记录不是一行“AI 生成歌曲”，而是三条相互引用的记录：伴奏清单注明生成工具与模型，人声清单注明实录，成品清单把它们作为素材并记录人工混音、母带和导出。这样客户能定位生成只涉及伴奏，也能看到后续处理者。

```rights-check
{"title":"来源凭证与权利交叉检查","title_en":"Provenance and rights cross-check","description":"分别核对词曲、录音母带、人声同意、采样许可、训练与输入素材、平台条款及披露范围；凭证通过不能替代权利证据。","description_en":"Check composition, master, voice consent, samples, training and input material, platform terms and disclosure separately; a valid credential does not replace rights evidence."}
```

假设成品签名有效，但伴奏生成服务的商用条款尚未核验，主唱同意只覆盖试唱。此时技术结论可以是“清单及内容绑定有效”，权利结论仍是“不得按原计划发行”。补签授权、取得同意或更换素材后，应生成新版本并保留旧版。若平台下载版丢了清单，则回到交付原件和归档报告核查，而不是凭平台标签补写历史。

## 练习：给一首歌做证据卡

选一首自己完成的 30–60 秒作品，画出生成、实录、编辑、导出四个节点，每节点写清输入、工具版本、输出文件和责任人。再制作一张验证卡：检查对象与哈希、验证工具及日期、活动清单标识、签名者、绑定结果、素材缺口、权利证据和最终结论。卡片只写实际检查到的内容，未知项写“待确认”。

做三个对照：原文件、只改一个音频事件而未更新清单的副本、由支持工具正常导出的新版。比较验证结果并解释差异；能指出“哪里失败”和“失败证明不了什么”，才算真正读懂凭证。最后按[署名与披露](../attribution-and-disclosure/)写两句对外说明，确保技术记录、平台标签与人类可读披露彼此一致。
:::

::: en
A song may pass through generation, live recording, mixing, mastering and platform transcoding before it reaches a client as little more than a filename. Nobody can then tell which layer was made by a person, which passage was generated, or whether the received file is the one the producer delivered. Provenance credentials address whether that history can leave checkable records. They do not stamp a work “trustworthy” or “cleared.”

## What a provenance credential is

A Content Credential is a structured record stored with a digital asset that software can read and validate. C2PA is the technical specification behind that record; a C2PA manifest combines assertions, references and a signature. A manifest may be embedded in a file or supplied as an external sidecar with a reference. It records what a signing party asserts happened. It does not automatically establish that the assertions are complete or accurate, and it is not an authorisation from a copyright owner.

```image
{"src":"assets/images/when-not-to-use-ai.svg","alt":"A six-gate decision diagram highlights verifiable provenance: contracts, audits and source material belong in an evidence chain, with credentials providing only one link.","alt_en":"A six-gate decision diagram highlights verifiable provenance: contracts, audits and source material belong in an evidence chain, with credentials providing only one link.","caption":"Reused original diagram: credentials show who asserted what; they do not prove copyright or factual truth.","caption_en":"Reused original diagram: credentials show who asserted what; they do not prove copyright or factual truth.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Take a C2PA manifest apart

| Component | What to inspect in a music delivery | What it does not establish |
|---|---|---|
| Assertion | Creation, editing, mixing and transcoding actions; tool, time and source type | A complete history, or device measurement of every field |
| Claim | Which assertions are referenced and which manifest version is used | Authorship, ownership or commercial permission |
| Claim signature | Which signing party confirmed the claim | That the signer is the author, owner or rights agent |
| Hash and content binding | Whether content, or a specified region, still corresponds to the manifest | Quality, originality or legality |
| Ingredient | Input stem, sample, vocal, predecessor file and its credential | That material is licensed, or all training data is lawful |
| Metadata | Title, creator, ISRC, copyright line, prompt and other descriptions | That metadata cannot be forged |

A hash acts like a digital fingerprint: changing content normally changes the result when it is recomputed. A signature protects a claim with a private key; a validator uses a certificate and public key to check the corresponding signer. These are different functions. A long hash alone is not proof of verified provenance. Signature assessment also involves trusted timestamps, certificate chains, trust lists, validity periods and revocation. A self-signed manifest may show that a record has not changed without answering “who is this, and why should I trust them?”

Metadata describes content; C2PA packages verifiable provenance around it. An ISRC identifies a recording, not ownership. A new mix or edit generally needs its own identity decision; reusing an old code does not manufacture continuity.

## Record generation at the right granularity

A music credential need not duplicate an entire session, but it should locate consequential decisions. Official C2PA music guidance separates actions, `digitalSourceType` and ingredients: actions say what happened, source type says how an action was performed, and ingredients identify the material used. Generative output may use `trainedAlgorithmicMedia`, a live recording may use `digitalCapture`, and manual mixing must not be collapsed into the same “AI-assisted” label as generative replacement. The C2PA 2.4 AI disclosure assertion can also describe the model and human oversight, but it complements rather than replaces action and ingredient records.

In practice, preserve at least the tool and version, model identifier, generation time, prompt summary, seed or job ID, candidate-to-selection mapping, human edit locations and export specifications. Prompts may contain client secrets or personal information: put a redacted summary in a public credential and keep the full record in controlled storage. If only the vocal at second 42 was replaced, identify that time range instead of implying that the whole song was generated. Connect this practice to [process documentation](../documentation-of-process/) and [version management](../versioning-ai-projects/).

## Watermarking is a separate recovery route

A watermark embeds an identifier in content. It may be inaudible or intentionally audible; it is not the C2PA manifest itself. A hard binding directly links content to a manifest. A soft binding uses a watermark or content fingerprint to help find a candidate manifest in a repository after embedded metadata has been stripped. The recovered record still needs signature and content-binding checks. Detecting a watermark is not equivalent to validating an entire history.

Test audio watermarking through transcoding, resampling, loudness processing, trimming, mixing and short-excerpt detection. Record false positives, false negatives and behaviour when several algorithms are combined. Without a repository, a registered association or compatible detection software, a soft binding will not recover anything by itself. A vendor's “removal-resistant” claim is not a permanent guarantee; archive the detection report and its operating conditions alongside it.

## What validation leaves unresolved

At minimum, distinguish three results. Structural validity means the manifest and assertions conform to the specification. Signature validity means the claim is unchanged and its signature can be checked. Signer trust additionally depends on the certificate, trust anchor, timing and revocation status. Do not merge all three into “the content is true.”

A validly signed credential for generated music cannot prove that the output avoids protected works, that its training material was lawful, that copyright subsists in it, or that factual claims in its lyrics are true. Conversely, an absent credential may reflect unsupported software, platform stripping or an older file; it is not proof of fabrication. Reproducibility is different again: identical prompts and seeds need not produce identical waveforms because randomness, model versions and service environments can differ.

## Seven checks after receiving a file

1. **Preserve the original.** Keep the downloaded file, delivery message or ticket, filename, size and receipt time. Work on a copy and do not transcode first.
2. **Record the environment.** Note validator name and version, specification version, trust list and check date. Do not save only a green icon.
3. **Locate the active manifest.** Confirm that the tool supports the audio container. If none appears, distinguish unsupported format, absent embedding, stripping and parse failure.
4. **Validate layer by layer.** Inspect structure, claim signature, hash binding, timestamp, certificate chain and revocation. Save the full report, not merely its summary.
5. **Follow ingredients.** Check references to generated stems, live vocals, samples and predecessor mixes. If external material is unavailable, mark “prior validation asserted; full chain not inspected.”
6. **Cross-check independent records.** Compare action times, tool versions and manual edits with session logs, contracts, licences, consents and the delivery manifest.
7. **State findings and gaps.** Separate “validated,” “not validated,” “unsupported” and “failed.” A responsible person then decides whether to obtain evidence, re-export or pause use.

## Removal, redaction and tampering differ

A legitimate edit should use a C2PA-capable tool to produce a new manifest referencing the previous version and recording the change. The old signature does not endorse new content. Editing audio directly without updating the binding causes a content-hash mismatch. Removing the whole manifest may leave a validator with no credential, but it does not erase copies retained by the deliverer. If another signed manifest is substituted, inspect its signer and ingredient chain rather than trusting the displayed name alone.

The specification permits selected assertions to be redacted for privacy and leaves visible markers of that removal. Redaction is not permission for silent rewriting: assess what disappeared and whether it matters to the intended use. A trimmed, re-recorded or newly performed recording is a new version. Preserve a new file and record instead of overwriting the original evidence.

## Platform support and long-term archiving

“This platform supports C2PA” needs four follow-up questions: which formats, whether manifests are preserved or rebuilt, what users see, and whether downloaded copies remain verifiable. An upload-page AI label, a platform detection result and an in-file credential are three different signals. Screen recording, re-uploading and some transcodes can separate them. Before procurement or delivery, run one original file through upload, processing, download and revalidation; keep the results.

Archive in two layers. Keep original audio with its embedded or sidecar manifest untouched; separately store validation reports, exported manifests, checksum lists, tool versions, trust information and rights evidence. Use [archive formats](../archive-formats/) to retain sessions and open-format copies, and assign maintenance responsibility for repositories and soft-binding identifiers. Restore a sample annually to check readability, external references, signature status and certificate revocation. Revalidate old reports rather than treating a past green result as permanent.

## Case study: an AI backing track with a live lead vocal

A producer generates a backing track, records a lead vocal and mixes both in a DAW. The ideal record is not one line saying “AI-generated song.” It is three linked records: the backing-track manifest names the generation tool and model, the vocal manifest identifies the live recording, and the final manifest references both as ingredients while recording manual mixing, mastering and export. The client can then locate generation in the backing track and see who handled later stages.

```rights-check
{"title":"Provenance and rights cross-check","title_en":"Provenance and rights cross-check","description":"Check composition, master, voice consent, samples, training and input material, platform terms and disclosure separately; a valid credential does not replace rights evidence.","description_en":"Check composition, master, voice consent, samples, training and input material, platform terms and disclosure separately; a valid credential does not replace rights evidence."}
```

Suppose the final signature and content binding validate, but the backing-track service's commercial terms have not been checked and the singer consented only to a demo. The technical finding may be “manifest and content binding valid”; the rights finding remains “do not release under the planned terms.” After licensing, consent or replacement, create a new version and retain the old one. If a platform download has lost its manifest, return to the delivered original and archived report instead of reconstructing history from a platform label.

## Exercise: build an evidence card

Choose a 30–60-second work of your own and map four nodes: generation, recording, editing and export. At each node, identify the input, tool version, output file and responsible person. Then make a validation card covering the checked object and hash, validator and date, active-manifest identifier, signer, binding result, ingredient gaps, rights evidence and final decision. Record only what you actually inspected; mark unknowns pending.

Prepare three comparisons: the original, a copy with one audio event changed but no updated manifest, and a new version exported through a capable tool. Compare validation results and explain the differences. You have understood credentials only when you can identify where a check fails and what that failure cannot prove. Finish with two sentences of public disclosure following [attribution and disclosure](../attribution-and-disclosure/), keeping the technical record, platform label and human-readable statement consistent.
:::
