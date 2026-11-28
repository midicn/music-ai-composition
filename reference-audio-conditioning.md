---
id: "reference-audio-conditioning"
site: "ai"
cat: "B"
title: "参考音频条件"
title_en: "Reference Audio Conditioning"
summary: "先区分旋律条件、音频变换与风格参考，再核对输入范围和参数含义。"
summary_en: "Distinguish melody conditioning, audio transformation and style reference before choosing settings."
level: "core"
tags: ["参考音频", "条件生成", "风格迁移", "控制"]
tags_en: ["reference audio", "conditioning", "style transfer", "control"]
alias: ["参考音频", "音频条件", "reference audio", "风格迁移"]
order: 7
links: ["[[glossary:timbre]]", "[[glossary:tempo]]", "[[glossary:stems]]"]
instances: []
sources: ["https://docs.stability.ai/api-reference/stable-audio/audio-to-audio.md", "https://stability.ai/guides/stable-audio-3-prompt-guide"]
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页说明实际制作流程与文件核验方法，工作表示例为虚拟教学项目；须以工具说明和自己的输出文件核对，普通MIDI或合成试听不能证明生成服务的效果。"
---

::: zh
## 先确认“参考音频”指哪条输入路径

参考音频不是所有模型都支持的统一开关。选工具时，先看当前版本实际提供的是旋律条件、音频到音频变换、风格参考，还是只接受文字。名称相似不代表输入内容、控制强度或保留范围相同；某一模型能处理音频，也不能证明另一模型具有同样能力。

| 路径 | 输入通常承担什么 | 不能直接推定 |
|---|---|---|
| 旋律条件 | 提供音高、轮廓或节奏线索，具体取决于实现 | 保留原录音的音色、编曲与混音 |
| 音频到音频 | 以现有声音为材料继续生成或变换 | 只改变指定维度，其余完全不动 |
| 风格参考 | 按产品定义提供声音方向 | 复刻某首作品或锁定全部音乐特征 |
| 仅文字生成 | 用描述表达用途、配器与结构 | 具有隐含的音频参考入口 |

先读所用版本的说明，再决定是否需要上传。若模型只支持文字或 MIDI，就改用[参考音频与文字的分工](../reference-vs-description/)中的对照方法，不把“参考”二字当成已具备的功能。

## 按图建立条件与验收顺序

```image
{"src":"assets/images/reference-audio-conditioning.svg","alt":"参考音频先确认权利和隐私，再分析可借鉴维度，按模型要求输入，生成后比较并记录差异。","alt_en":"Reference audio is cleared for rights and privacy, analysed for transferable traits, submitted in the model's required form, then compared and archived.","caption":"自绘示意图：参考音频是条件，不是复制许可证。","caption_en":"Original diagram: reference audio is a condition, not a copying licence.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

正确顺序是：明确制作需求，确认素材可以上传，拆出可借鉴维度，检查输入限制，再做小批量对照。不要先找一段“听起来很像”的商业录音上传，再期待生成结果自然清权。图中每一步都要留下可核对记录，后一步才有意义。

## 让文字与音频各司其职

文字适合写清模型没有直接提供的任务信息：用途、目标时长、速度、调性、段落顺序、主奏与伴奏关系、人声有无、必须避让的空间，以及明确的排除项。写“八小节主歌后进入四小节副歌，主奏为短促电钢琴，副歌加入低音与轻鼓”，比“高级、丰富、有电影感”更容易验收。速度与结构仍是制作要求，不是模型必然服从的保证。

音频适合表达难以用词语说清的声音关系，例如拨弦的起音、鼓组的松紧、人声的气息或空间质感。但条件音频也会同时带入旋律、节奏、和声与录音缺陷。想借鉴质感时，优先选取自己录制、权利清楚且干扰较少的片段；想保留旋律时，先确认入口是否真以旋律为条件。文字与音频冲突时，以当前工具文档和实际输出为准，不靠增加形容词掩盖冲突。

## 权利与隐私是上传前的硬门禁

**参考不等于复制许可。** 能下载、能试听、AI 生成过，都不代表你有权把录音送入某个服务，更不代表输出可以商用。使用前分别核对录音版权、词曲权利、表演者同意、采样许可，以及服务条款对上传、训练、留存和输出商业使用的规定。只持有文件或购买过某个套餐，不等于取得全部权利；公开网络上的录音也不能自行推定授权。

自己录制同样要检查：合作乐手是否同意此次用途，旋律或采样是否来自第三方，是否包含可识别人声、私人谈话、地址、客户未公开素材或其他敏感信息。无法确认时停止上传，改用原创短句、合成测试音或有权处理的素材。还需确认上传后的保留期限、删除方式、处理地区与第三方共享规则，详见[数据驻留与隐私](../ai-data-residency/)和[平台条款](../platform-terms/)。输出生成后仍要审查是否出现可识别旋律、独特录音或不当名人指向；需要披露或授权时按[风格模仿](../style-mimicry/)和[署名与披露](../attribution-and-disclosure/)处理。

## 只借鉴能描述、能验收的维度

把“像参考”拆成独立维度，才能判断生成器究竟学到了什么。建议每次只选两到三个：旋律轮廓与句法、节奏重音与律动、配器密度、音色起音与衰减、和声倾向、段落能量、空间与混音、制作质感。参考中的噪声、削波、过宽声场和失控低频不应作为目标；将音量对齐后再判断，避免把更响误认为更好。

建立一张小表，每行写“参考中的证据—希望保留的行为—验收方法”。例如“底鼓与贝斯同步”对应播放时检查重拍是否对齐，“主奏起音柔和”对应比较瞬态是否刺耳。涉及在世艺人名称、独特声音模仿或明确作品复刻时，先回到权利与伦理边界，不把技术可控性当成许可。可借鉴的是创作手法与一般声音特征，不是复制某个可识别录音的许可证。

## 先核对模型输入限制，再生成

逐项记录当前入口支持的格式、采样率、位深、声道数、最短与最长时长、文件大小、是否允许批量，以及是否自动截断、重采样、归一化或单声道化。参考片段从哪一秒开始、保留多长、如何导出，都要写入记录。没有适用于所有模型的“三秒最好”或“三十秒最像”规则；片段应足以呈现目标特征，又符合任务与接口限制。

参数名和方向也不能跨产品照搬。所谓强度可能控制变换幅度、条件服从度或其他内部行为；数值增大未必总是更像参考。先查文档，再用小范围测试确认听感方向。若入口没有强度控制，就不虚构参数，改用不同输入片段或移除音频做对照。Stability 的 audio-to-audio 文档可作为核验入口之一，但本文不把其中参数、时长或能力推广到所有模型。

## 用固定变量做单变量 A/B

以同一份有权使用的素材和同一份文字需求做实验。A 组保持当前设置，B 组只改一个变量，例如参考强度、参考片段起点，或“有参考／无参考”。两组固定模型与版本、文字全文、目标时长、种子（若提供）、素材预处理、输出格式和后期电平；不要同时换文字、调性与配器。

每组至少生成三条，命名为 A1–A3、B1–B3，随机排序并匹配响度后盲听。分别评分旋律、节奏、音色、结构、伪影和任务适配，不用“整体更像”一个总分代替。至少两次独立判断得到一致方向，才记录该变量的效果；没有稳定差异就写“未证实”。同种子也不保证跨版本逐波形复现，重复实验用于观察趋势，详见[迭代修改](../iterative-refinement/)与[可复现](../reproducibility/)。

## 四类失败案例与下一步

- **只换颜色，旋律照搬**：参考带入了不想要的旋律。缩短或更换片段，只保留目标质感；若仍复刻，移除音频条件，用文字描述重新生成。
- **音色接近，节奏全错**：把音色与律动混成一个目标。先保留一个维度，另一个交给明确的节奏描述、MIDI 或后期编辑。
- **强度越高越糟**：参数方向与预期相反，或强条件压过文字。回到低强度基线，按已验证方向小步调整，不继续叠加参数。
- **文件能播放但不可交付**：出现截断、爆音、长静音、突兀循环或权利疑点。先检查原始输出与导出规格，再按[评估生成结果](../evaluating-generations/)决定修复、重生成或弃用。

失败记录写成“症状—唯一改动—结果—下一步”，不写“这版更有高级感”。如果某一维度反复失控，就把该维度交给可编辑的 DAW、MIDI 或真人演奏，不把全部制作押在条件生成上。

## 记录、归档与练习

每个候选保存输入文件及其校验值、来源与许可证据位置、参考起止时间、预处理步骤、完整文字、模型显示名与版本、全部参数、日期、随机种子和原始输出。再保存评分表、失败原因、最终选择与后期修改。许可证据按权限单独存放，不把敏感合同或个人数据塞进公开交付包；上传素材的保留与删除也要按约定执行。普通 MIDI 回放或合成试听不能证明某个生成服务的效果，归档必须包含真实输入与输出。更完整的方法见[过程记录](../documentation-of-process/)。

练习：选一个支持音频条件的当前工具，用自己录制的短句做有参考与无参考两组实验，每组三条。保持其他变量不变，随机盲听并按六个维度评分。通过标准是留下六条原始输出、完整参数、至少一个失败修复记录和权利核对结论；能说明哪项变化有效、哪项未证实。若工具不支持音频条件，改用文字或 MIDI 完成同样的对照，并明确记录这条能力边界。
:::

::: en
## Identify which input path you actually have

Reference audio is not a universal switch supported by every model. Check whether the current version offers melody conditioning, audio-to-audio transformation, style reference, or text only. Similar labels do not establish identical inputs, controls, or preservation scope. One model accepting audio says nothing about another model's capabilities.

| Path | What the input usually supplies | What you cannot assume |
|---|---|---|
| Melody conditioning | Pitch, contour, or rhythmic cues, depending on implementation | Preservation of the original timbre, arrangement, and mix |
| Audio-to-audio | Existing sound used as material for continuation or transformation | That only one dimension changes while everything else stays fixed |
| Style reference | A direction defined by the product | Replication of a recording or locking of every musical trait |
| Text-only generation | Description of purpose, instrumentation, and form | An implicit reference-audio input |

Read the documentation for the version in front of you. If the model accepts only text or MIDI, use the comparison method in [Reference Audio vs Description](../reference-vs-description/) instead of treating the word “reference” as proof of a feature.

## Follow the diagram's order of operations

```image
{"src":"assets/images/reference-audio-conditioning.svg","alt":"参考音频先确认权利和隐私，再分析可借鉴维度，按模型要求输入，生成后比较并记录差异。","alt_en":"Reference audio is cleared for rights and privacy, analysed for transferable traits, submitted in the model's required form, then compared and archived.","caption":"自绘示意图：参考音频是条件，不是复制许可证。","caption_en":"Original diagram: reference audio is a condition, not a copying licence.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

The working order is: define the brief, confirm permission to upload, isolate transferable traits, check input constraints, and only then run a small comparison. Do not upload a commercial recording because it “sounds right” and expect generation to clear the rights. Each stage needs a checkable record before the next stage is meaningful.

## Divide the work between words and audio

Text is suited to task information the model does not receive directly: purpose, target duration, tempo, key, section order, lead-versus-accompaniment roles, vocals, space to leave for dialogue, and concrete exclusions. “Eight-bar verse into a four-bar chorus, short muted electric-piano lead, bass and light drums entering in the chorus” is easier to verify than “premium, rich, cinematic.” Tempo and form remain production requirements, not guarantees of model compliance.

Audio can express relationships that are hard to put into words: plucked attack, drum looseness, vocal breath, or spatial character. Conditioning also brings along melody, rhythm, harmony, and recording flaws. When borrowing texture, prefer a self-recorded, rights-clear fragment with little unwanted musical information. When preserving melody, first verify that the input actually conditions on melody. If text and audio conflict, follow the tool's documentation and the rendered output, not a pile of extra adjectives.

## Treat rights and privacy as hard upload gates

**A reference is not a copying licence.** Downloadability, auditionability, or previous AI processing does not establish permission to submit a recording to a service, nor does it clear the output for commercial use. Check recording copyright, composition rights, performer consent, sample licences, and the service terms covering upload, training, retention, and commercial output. Possessing a file or paying for a plan is not the same as holding every right; public availability does not imply consent.

Self-recorded material needs checks too. Did collaborating musicians consent to this use? Does the melody or a sample come from someone else? Does the file contain identifiable voices, private conversations, addresses, unpublished client material, or other sensitive information? If you cannot establish clearance, stop the upload and use an original phrase, synthetic test tone, or another authorised source. Confirm retention periods, deletion procedures, processing regions, and third-party sharing through [Data Residency and Privacy](../ai-data-residency/) and [Platform Terms](../platform-terms/). After generation, review the output for recognisable melodies, distinctive recorded material, or inappropriate celebrity implication. Follow [Style Mimicry](../style-mimicry/) and [Attribution and Disclosure](../attribution-and-disclosure/) where disclosure or permission is needed.

## Borrow only traits you can describe and test

Replace “sounds like the reference” with independent dimensions: melodic contour and phrasing, rhythmic accent and groove, arrangement density, attack and decay, harmonic tendency, section energy, space and reverb, or production texture. Select only two or three per experiment. Noise, clipping, excessive width, and uncontrolled bass in the reference are not targets. Match loudness before comparing so that “better” does not merely mean “louder.”

For each trait, write “evidence in the reference—behaviour to retain—acceptance test.” “Kick and bass lock together” becomes a check on downbeat alignment; “soft lead attack” becomes a check for harsh transients. If the task involves a living artist's name, distinctive voice imitation, or explicit replication of a work, return to the rights and ethics boundary first. Technical control is not permission. Borrow creative methods and general sound characteristics, not a licence to duplicate an identifiable recording.

## Check model input limits before generating

Record supported formats, sample rates, bit depths, channel counts, minimum and maximum duration, file size, and batch limits for the current entry point. Check whether it truncates, resamples, normalises, or downmixes automatically. Record the reference start time, retained duration, and export method. There is no universal “three seconds is best” or “thirty seconds sounds closest” rule; use enough material to demonstrate the target trait while respecting the task and interface.

Parameter names and directions do not travel between products. A “strength” control might govern transformation amount, conditioning adherence, or another internal behaviour; a higher number does not necessarily sound more like the reference. Consult the documentation, then establish the audible direction with a small test. If no strength control exists, do not invent one; compare different input segments or remove the audio instead. Stability's audio-to-audio documentation is one verification starting point, but this article does not extend its parameters, durations, or capabilities to every model.

## Run a fixed-variable, single-variable A/B test

Use one authorised input and one written brief. Group A keeps the current settings; group B changes one variable only, such as reference strength, input start point, or reference versus no reference. Hold model and version, complete text, target duration, seed where available, input preprocessing, output format, and post-processing level constant. Do not change the wording, key, and instrumentation together.

Generate at least three candidates per group, labelled A1–A3 and B1–B3. Randomise order, match loudness, and blind-listen. Score melody, rhythm, timbre, form, artefacts, and brief fit separately instead of using one overall similarity score. Record an effect only when at least two independent judgements agree on its direction; otherwise write “not confirmed.” The same seed does not guarantee sample-identical reproduction across versions. Repetition reveals trends rather than promising deterministic output; see [Iterative Refinement](../iterative-refinement/) and [Reproducibility](../reproducibility/).

## Four failure cases and what to do next

- **New colour, same melody:** the reference imported an unwanted tune. Shorten or replace the fragment to retain texture only; if replication continues, remove audio conditioning and regenerate from text.
- **Right timbre, wrong rhythm:** timbre and groove became one target. Keep one dimension and move the other into an explicit rhythm description, MIDI, or later editing.
- **More strength makes it worse:** the parameter runs opposite to expectation, or strong conditioning overwhelms the text. Return to the low-strength baseline and adjust in small, verified steps instead of stacking controls.
- **Playable but undeliverable:** truncation, clipping, long silence, abrupt loops, or rights doubts remain. Inspect the raw output and export specification, then use [Evaluating Generations](../evaluating-generations/) to decide whether to repair, regenerate, or discard it.

Write failures as “symptom—single change—result—next step,” not “this feels more premium.” If one dimension stays uncontrollable, move it to an editable DAW, MIDI, or human performance rather than staking the whole production on conditioning.

## Log, archive, and practise

For every candidate, save the input and checksum, source and permission-evidence location, reference in/out points, preprocessing, complete text, displayed model name and version, all settings, date, seed, and raw output. Add the score sheet, failure reason, final selection, and later edits. Store permission evidence with appropriate access controls rather than placing contracts or personal data in a public delivery folder; follow agreed retention and deletion rules for uploaded material. MIDI playback or a synthesizer audition cannot prove how a generation service behaved, so the archive must contain the real input and output. See [Documentation of Process](../documentation-of-process/) for the fuller method.

Exercise: choose a current tool that supports audio conditioning and run reference versus no-reference groups with three generations each using a short self-recorded phrase. Keep every other variable fixed, randomise the files, blind-listen, and score six dimensions. Pass criteria are six raw outputs, complete settings, at least one documented repair, and a rights review. Explain which change helped and which remained unconfirmed. If the tool does not support audio conditioning, run the same comparison with text or MIDI and record that capability boundary explicitly.
:::
