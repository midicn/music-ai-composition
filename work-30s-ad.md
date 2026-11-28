---
id: "work-30s-ad"
site: "ai"
cat: "K"
title: "三十秒广告"
title_en: "A Thirty-Second Ad"
summary: "广告音乐要在两秒内抓住人，还要能剪成十五秒和六秒"
summary_en: "Ad music must hook in two seconds and survive cuts to fifteen and six."
level: "core"
tags: ["广告", "品牌", "剪辑", "交付"]
tags_en: ["advertising", "brand", "editing", "delivery"]
alias: ["30秒广告", "广告配乐", "TVC 音乐", "30s ad"]
order: 1
tool_kind: "guide"
tool_vendor: "—"
tool_form: "案例"
tool_platforms: ["通用"]
tool_price: "不适用"
tool_jobs: ["广告配乐", "品牌传播", "剪辑适配"]
tool_verified: "2026-11-28"
links: ["[[glossary:sync-license]]", "[[glossary:loudness-normalization]]", "[[glossary:cue]]"]
instances: []
sources: ["https://tech.ebu.ch/docs/r/r128s1.pdf", "https://helpx.adobe.com/premiere/desktop/add-audio-effects/apply-audio-effects/remix-in-premiere.html", "https://suno.com/terms/", "https://help.suno.com/en/articles/13925249"]
updated: "2026-11-28"
example_mode: "references"
example_basis: "以下为虚构的澄野随行杯广告教学项目：画面按 25 fps、750 帧建立，48 kHz/24-bit WAV 与投放响度均为项目示例；实际交付必须逐项对照客户合同、投放平台和素材权利记录。"
---

::: zh
一条三十秒广告音乐不是“生成一首短歌”，而是把品牌、旁白、画面和投放条件变成可检查的时间表。下面用虚构的「澄野随行杯」项目走完整条链路：25 fps、750 帧、48 kHz/24-bit WAV；这些是示例参数，不是通用答案。项目在 2026-11-18 锁需求，11 月 20 日选方向，11 月 23 日返工，11 月 25 日验收，11 月 26 日归档。每个节点都留下文件名、版本和决定理由。

## 一、把 Brief 变成约束表

Brief 先问交付事实：30/15/6 秒是否含帧头帧尾，画幅和帧率多少，平台会否二次压缩，旁白由谁提供，品牌音标在哪一帧，修改轮次和截止时间如何约定。再问权利：媒介、地区、期限、是否投付费广告、是否独家、客户能否转交后期公司。不要只写“全网通用”。

本项目确认：25 fps；30 秒为第 0–749 帧；15 秒和 6 秒也按同一帧率；logo 从 28.00 秒出现，29.20 秒落品牌音；结尾留 0.80 秒衰减。交付含立体声成品、无旁白版、分轨、cue 表和权利记录。48 kHz/24-bit WAV 是本项目约定，MP4 预览另出。任何一项空白都标为“待确认”，不能由制作人猜。

## 二、先画时间线，再写提示词

先看下图，再把每个音乐事件写进 cue 表。时间点同时是剪辑坐标和试听检查坐标，不能只写“开头热闹、中间柔和”。

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

| 时间/帧 | 画面与旁白 | 音乐动作 | 验收动作 |
|---|---|---|---|
| 00:00–00:02／0–49 | 杯盖打开，产品特写 | 两下木质拨弦加轻击，形成钩子 | 静音旁白也能辨认产品出现 |
| 00:02–00:06／50–149 | 旁白：“把清晨装进口袋。” | 加入低音与柔和脉冲，铺底让位 | 逐字听“清晨”是否被遮 |
| 00:06–00:14／150–349 | 通勤、背包侧袋 | 节奏展开，留旋律呼吸 | 检查 1–4 kHz 掩蔽 |
| 00:14–00:22／350–549 | 旁白：“轻一点，路就宽一点。” | 14.40 秒撤掉一层吉他，22 秒再进 | 复查“轻一点”辅音 |
| 00:22–00:28／550–699 | 杯身旋转，光带扫过 | 全编制回到主题，建立满足感 | 与上一段形成能量差 |
| 00:28–00:29.20／700–729 | logo 出现，旁白停 | 和弦提亮，准备落点 | logo 不提前泄露答案 |
| 00:29.20–00:30／730–749 | 品牌音与 slogan | 单次品牌落点，短混响收尾 | 尾音不越过 750 帧 |

15 秒版不是随机截取：0–2 秒保留钩子，2–6 秒说卖点，6–10 秒展示使用，10–12 秒旁白，12–13.40 秒品牌音，13.40–15 秒收尾。6 秒版则为 0–1.20 秒钩子、1.20–3.60 秒卖点、3.60–4.80 秒 logo、4.80–6.00 秒落点与尾音。改版时更新 cue 表的“来源母版区间”，例如 6 秒版第 3.60 秒来自 30 秒版第 27.60 秒。

## 三、候选生成：一次只验证一个方向

工具分工比品牌列表更重要。生成工具负责提供音色、节奏和主题候选；DAW 负责锁帧、剪版本、自动化和混音；剪辑软件的音频伸缩可做辅助，但每个拉伸片段都要重听瞬态与尾部，不能把“自动适配”当作锁时证明。Premiere Pro 的 Remix 文档描述的是按目标时长调整音乐片段的工作方式；本项目仍以 DAW 的手工切点和最终成片检查为准。

先做三条 12–15 秒草图，而不是三条完整歌。A 方向用木质拨弦、轻打击和暖低音，B 方向用电子脉冲与清亮合成器，C 方向用原声吉他与人声哼唱。统一为 120 BPM、器乐优先、无歌词、无拟人声、避免长前奏。提示词只写可听目标，例如“紧密的木质敲击、两小节钩子、留白给中文旁白、干净尾音”，不写某位歌手或现有歌曲的名字。

候选命名用 `CY_AD_GEN_20261120_A01_hook.wav`、`A02_hook.wav`、`B01_hook.wav`、`C01_hook.wav`。记录表另存工具名称、当时界面所示模型版本、提示词、生成时间、种子（若提供）、导出格式、账号条件和文件校验值。试听先对齐起点与响度，再按钩子、可剪性、旁白空间、权利四项筛选。B01 因中频持续过满落选，A02 因第 7 秒有爆音落选，A01 与 C01 进入画面测试；最终 A01 在 00:06 的画面切换更自然。

如果平台提供分轨或独立伴奏导出，先核对当前账号、版本和导出页说明，再实际下载验证。不要预设某个套餐一定有全分轨，也不要把“分离效果尚可”写成“可重新编曲”。A01 使用当时可用的鼓、低音和其他伴奏分组；若分组不干净，就在分轨验收表注明限制。官方帮助说明会变化，能力和条款核验日均为 2026-11-28，项目执行时仍须重查。

## 四、口播避让不是把音乐压小

把最终旁白放进时间线，先静音音乐听一遍，标出辅音、句尾和品牌词，再恢复音乐做自动避让。本项目在 2.40、8.60、14.40、18.20 秒设置四个自动化节点；旁白前约 150 毫秒开始降电平，句尾结束后再恢复，具体曲线以听感为准。不能给所有口播机械地削掉同一个 dB 数。

第二步处理音色冲突：在 1–4 kHz 寻找与旁白争抢的吉他、合成器和踩镲，用窄幅衰减、降低该轨或换音色解决；不要只靠总线压限。第三步检查低频：14.40 秒撤吉他后，低音仍应支撑画面，但不能让手机外放里的旁白发闷。验收采用“正常音量念稿＋静音旁白＋低音量手机”三遍，每遍记录问题时间点。品牌音与音乐相撞时，先删音乐中的竞争瞬态，再决定是否让品牌音更突出。

## 五、30/15/6 秒改版共用一条母版

选定 A01 后，在 DAW 建立 `CY_AD_MUSIC_30s_v03.prj`，把所有剪点贴住画面标记。30 秒结构定稿再派生 15 秒和 6 秒，三个版本共享 BPM、调性、主题动机和品牌音，不重新生成。这样客户改 logo 位置时，只需移动一个品牌事件，而不是重做三首歌。

先导出版本号而不是覆盖：`CY_AD_MUSIC_30s_v03_inst.wav`、`CY_AD_MUSIC_15s_v03_inst.wav`、`CY_AD_MUSIC_06s_v03_inst.wav`。`inst` 表示无旁白；客户成片另存 `CY_AD_FILM_30s_v04_mix.wav`。每次画面变更，在 `CY_AD_changelog.txt` 写日期、旧版本、新版本、变更帧和原因。例如 11 月 23 日：“15s v02 → v03，logo 从 12.00 移至 12.20 秒，音乐落点同步后移 5 帧，母版主题不变。”没有变更记录，后续就无法判断客户听到的是哪一版。

## 六、一次失败返工：15 秒版不是同一首歌

第一轮 15 秒版没有从 30 秒母版剪，而是重新提示生成。初听节奏接近，放到一起却换了音色，第 3 秒贝斯还比画面晚约半拍；更严重的是，它无法与 30 秒版的品牌音连贯。客户在 11 月 23 日退回，评语只有一句：“这不像同一条广告。”

返工没有继续调新歌的提示词，而是冻结旧候选，回到 30 秒母版按既定映射重剪：0–2 秒钩子、6–14 秒展示段、27.20–29.20 秒品牌段，跨段加 20 毫秒交叉淡化并修整鼓头。随后检查 15 秒版的相位、尾音和品牌落点，导出 v03。这个案例的教训是：生成结果适合探索，跨版本一致性必须由同一母版、共享素材和版本记录保证。把失败文件保留为 `REJECT_15s_v02_regenerated.wav`，防止误用，也保存返工依据。

## 七、响度与母带：先拿规格，再设目标

-23 LUFS 和 -16 LUFS 都不是广告音乐的通用验收线。以 EBU R128 s1 为例，它为适用该补充推荐的短内容给出节目响度与真峰值要求；但只有客户或播送方明确采用它时，才照此执行。网络投放也不能凭经验写死：本项目客户给电视版示例目标 -23 LUFS、容差 ±0.5 LU，给信息流版示例目标 -16 LUFS、真峰值上限 -1 dBTP。这两个数只属于本项目合同，不可复制到别的客户。

收到规格后，把原文、版本、日期、联系人写进 `CY_AD_delivery-spec_v01.txt`。逐项确认：测量整条成片还是音乐单独、使用综合响度还是短时响度、响度容差、最大真峰值、声道布局、编码器、是否保留动态、平台会否二次响度处理。缺项就标记待确认。制作音乐 stem 时不套最终成片响度，因为加上旁白和音效后整体读数会改变。

母带从混音导出开始：检查总线无削波，再按合同做限幅和响度调整。A 版电视交付用 `CY_AD_FILM_30s_TV_v05.wav`，B 版信息流用 `CY_AD_FILM_30s_SOC_v05.wav`；不能把同一文件改名充当两版。每次母带后重新测量完整文件，并听最响段、品牌音和尾音。限制器若把品牌音打扁，应回到混音降低竞争，而不是继续压。

## 八、单声道、手机与文件级 QC

QC 从实际交付文件开始，不从工程播放开始。逐个打开 WAV，核对时长、采样率、位深、声道、文件名和版本；15 秒版在第 374 帧结束，6 秒版在第 149 帧结束，均从第 0 帧起算。检查开头无突入、结尾无爆音，品牌音落在约定帧，旁白每个字都能听清。

把三条成片折叠为单声道，检查主题和品牌音是否明显变薄或消失；用手机扬声器和一副普通耳机各听一遍，不只依赖监听音箱。分轨必须同起点、同长度、同采样率，包含完整尾音；相加后与无旁白音乐母版比较，若分组导出改变了空间效果，应在说明中写明差异，不能承诺无损重建。另检查 MP4 预览的声画同步和压缩后响度，最后把结果填入 `CY_AD_QC_v01.csv`，每项写通过、失败或不适用及理由。

## 九、交付包、版本与权利记录

交付包按目录而不是聊天附件管理：`01_audio` 放成品与无旁白版，`02_stems` 放分轨，`03_docs` 放 cue 表、规格、QC 和变更日志，`04_rights` 放权利证据，`05_project` 放 DAW 工程与所需媒体。压缩包命名 `CY_AD_delivery_20261126_v05.zip`，内附 `CY_AD_manifest.txt`，列出每个文件的版本、日期、用途和校验值。客户确认接收后，把确认邮件或工单存入 `05_project/approval`。

权利记录逐条对应素材：生成候选的工具与版本、生成和下载日期、当时账号条件、条款快照或链接、是否属于合同允许的商用下载、输入提示词和参考素材来源、第三方采样授权、旁白者授权、品牌音归属、媒介、地区、期限、是否允许转交后期。Suno 等平台的服务条款把上传输入责任和输出使用条件分开约定；下载入口、套餐与商用条件必须按执行时条款核对。平台许可不等于法定版权必然存在，也不替代客户对品牌、声音和素材的授权。若使用 C2PA 或来源凭证，记录其状态，但不能把它当作权利证明。最终由项目负责人和客户确认权利清单，必要时交法务审阅。

## 十、最终练习与验收

练习用你自己的客户或虚构品牌完成一条 30 秒广告：先写 Brief 和 cue 表，生成至少三个同起点候选，选一个方向制作 30 秒母版，再剪 15/6 秒；加入旁白避让，分别按两份明确规格母带，交付器乐版与分轨。最后邀请一人仅凭成片指出品牌落点、念清旁白并判断三个版本是否同一首。

验收不是“我觉得不错”：三个版本锁时正确；cue 表每个事件都有时间点；候选、选中版、返工版可追溯；口播在三种设备上可懂；每个文件实际打开检查；响度目标能追溯到具体规格；权利记录覆盖全部素材；交付包无临时文件。做到这些，AI 才从一次灵感来源变成可复用的广告制作流程。
:::

::: en
A thirty-second ad cue is not “generate a short song.” It turns brand, narration, picture and placement into a checkable timeline. This fictional Chengye travel-cup project runs at 25 fps and 750 frames, with 48 kHz/24-bit WAV delivery. Those are example settings, not universal answers. Requirements lock on 18 November 2026; direction selection is 20 November, rework is 23 November, approval is 25 November and archiving is 26 November. Every stage leaves a filename, version and reason.

## 1. Turn the brief into constraints

Ask delivery questions first: do the 30/15/6-second durations include head and tail frames, what frame rate and aspect ratio apply, will the platform recompress, who supplies narration, where is the sonic logo, and what revision rounds and deadlines are agreed? Then ask rights questions: media, territory, term, paid advertising, exclusivity and permission to pass files to a post-production vendor. “Worldwide, all media” is not a sufficient brief by itself.

This project confirms 25 fps; the thirty-second version occupies frames 0–749, and both cutdowns use the same rate. The logo appears at 28.00 seconds, with its sonic mark at 29.20 seconds and a 0.80-second decay. Delivery includes stereo mixes, no-narration versions, stems, a cue sheet and a rights record. WAV at 48 kHz/24-bit is this project’s agreement; MP4 review files are separate. Any unanswered requirement is marked “pending confirmation,” never guessed by the producer.

## 2. Draw the timeline before prompting

Read the diagram, then turn each musical event into a cue-sheet row. Timecodes are both editing coordinates and listening checkpoints; “lively opening, softer middle” is not enough.

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

| Time/frames | Picture and narration | Music action | Check |
|---|---|---|---|
| 00:00–00:02 / 0–49 | Lid opens; product close-up | Two wooden plucks and a light tap form the hook | Product reads even with narration muted |
| 00:02–00:06 / 50–149 | “Put the morning in your pocket.” | Bass and soft pulse enter under the voice | Hear every word of “morning” |
| 00:06–00:14 / 150–349 | Commute; bag side pocket | Groove opens, leaving melodic breathing room | Check masking around 1–4 kHz |
| 00:14–00:22 / 350–549 | “Lighter, and the road opens wider.” | Guitar layer drops at 14.40 s and returns at 22 s | Recheck the consonants in “lighter” |
| 00:22–00:28 / 550–699 | Cup rotates; light sweep | Full arrangement returns to the theme | Energy contrast with the previous section |
| 00:28–00:29.20 / 700–729 | Logo; narration stops | Chord brightens and prepares the hit | Logo is not anticipated early |
| 00:29.20–00:30 / 730–749 | Sonic logo and slogan | One brand hit; short reverb tail | Tail ends before frame 750 |

The fifteen-second version is not a random excerpt: 0–2 seconds retain the hook, 2–6 carry the benefit, 6–10 show use, 10–12 carry narration, 12–13.40 hold the sonic logo and 13.40–15 decay. The six-second version uses 0–1.20 for the hook, 1.20–3.60 for the benefit, 3.60–4.80 for the logo and 4.80–6.00 for the hit and tail. Record each cutdown’s source interval: the six-second logo at 3.60 comes from 27.60 in the thirty-second master.

## 3. Generate candidates by testing one direction at a time

Roles matter more than a brand list. A generation tool supplies timbre, groove and motif candidates; a DAW handles frame lock, editing, automation and mixing; an editor’s audio-stretch feature can assist, but every stretched segment needs transient and tail checks. “Automatically fitted” is not proof of sync. Adobe’s Premiere Pro Remix documentation describes adjusting music to a target duration; this project still relies on explicit DAW edits and final-film checks.

Make three 12–15-second sketches, not three complete songs. Direction A uses wooden plucks, light percussion and warm bass; B uses electronic pulses and bright synths; C uses acoustic guitar and a hummed voice. Keep all at 120 BPM, instrumental first, with no lyrics, no imitation voices and no long intro. Prompt for audible outcomes such as “tight wooden taps, two-bar hook, space for Mandarin narration, clean ending,” not artist or song names.

Name candidates `CY_AD_GEN_20261120_A01_hook.wav`, `A02_hook.wav`, `B01_hook.wav` and `C01_hook.wav`. Log the tool, model version displayed at the time, prompt, generation time, seed if supplied, export format, account conditions and file checksum. Align starts and loudness before comparing hook, editability, narration space and rights. B01 loses because its midrange stays full; A02 loses to a pop at seven seconds. A01 and C01 go to picture, and A01 wins because its change at 00:06 fits the cut more naturally.

If the platform offers stems or an instrumental export, verify the current account, version and export-page instructions, then download and inspect the files. Do not assume a particular plan includes full stems, and do not call imperfect separation “fully re-editable.” A01 uses the drum, bass and other accompaniment groups available at the time; any separation limits go into the stem acceptance sheet. Official help changes, so capabilities and terms were checked on 28 November 2026 and must be checked again during execution.

## 4. Narration clearance is more than turning music down

Place the final narration on the timeline. Listen once with music muted and mark consonants, phrase endings and brand words; restore music and automate around those marks. This project uses four automation points at 2.40, 8.60, 14.40 and 18.20 seconds. The reduction begins roughly 150 milliseconds before narration and recovers after the phrase, but the curve follows the performance. There is no single dB cut that suits every line.

Next resolve timbral conflicts: find guitars, synths and hi-hats competing with speech around 1–4 kHz, then use narrow attenuation, a lower fader or a different sound. Bus limiting alone is not the answer. Check low frequencies too: after the guitar exits at 14.40, bass should support the picture without making speech muffled on a phone. Listen three ways—normal narration level, narration muted and quiet phone playback—and record problem timecodes. If the sonic logo collides with the music, remove the competing transient first, then decide whether the logo needs more prominence.

## 5. Derive 30/15/6 seconds from one master

After selecting A01, build `CY_AD_MUSIC_30s_v03.prj` with every edit snapped to picture markers. Lock the thirty-second form before deriving fifteen and six. All versions share tempo, key, motif and sonic logo rather than being regenerated. A moved logo then means moving one event, not rebuilding three songs.

Export versions instead of overwriting: `CY_AD_MUSIC_30s_v03_inst.wav`, `CY_AD_MUSIC_15s_v03_inst.wav` and `CY_AD_MUSIC_06s_v03_inst.wav`. Here `inst` means no narration; the client film mix is `CY_AD_FILM_30s_v04_mix.wav`. For every picture change, add date, old version, new version, changed frame and reason to `CY_AD_changelog.txt`. Example for 23 November: “15s v02 → v03; logo moves from 12.00 to 12.20 seconds; music hit moves five frames; master motif unchanged.” Without that record, nobody knows which version the client heard.

## 6. A failed rework: the fifteen was a different song

In round one, the fifteen-second version was regenerated instead of cut from the master. Its groove felt similar in isolation, but the timbre changed, the bass lagged the picture by about half a beat at three seconds, and its sonic logo did not connect to the thirty. The client rejected it on 23 November with one note: “This does not sound like the same ad.”

The fix was not another prompt. The rejected candidate was frozen, and the thirty-second master was recut using the planned map: 0–2 for the hook, 6–14 for demonstration and 27.20–29.20 for the brand section, with 20-millisecond crossfades and repaired drum attacks. Phase, tail and brand timing were checked before exporting v03. The lesson: generation explores; one master, shared material and version records create cross-version identity. Keep the failure as `REJECT_15s_v02_regenerated.wav` to prevent accidental use and preserve the reason for rework.

## 7. Loudness and mastering: obtain the specification first

Neither -23 LUFS nor -16 LUFS is a universal advertising acceptance target. EBU R128 s1, for example, provides programme-loudness and true-peak requirements for short-form content within its scope; it applies only when the client or broadcaster specifies it. Online placement cannot be standardized from habit either. This project’s client gives an example television target of -23 LUFS with ±0.5 LU tolerance and an example social target of -16 LUFS with a -1 dBTP ceiling. Those numbers belong to this agreement, not to every client.

Store the original specification, version, date and contact in `CY_AD_delivery-spec_v01.txt`. Confirm item by item: whole film or music alone, integrated or short-term loudness, tolerance, maximum true peak, channel layout, codec, dynamic-range expectations and whether the platform applies further loudness processing. Mark omissions pending. Do not master a music stem to the final-film target, because narration and effects change the combined reading.

Start the master from a clean mix export with no bus clipping, then apply limiting and gain to the contract. Deliver the television version as `CY_AD_FILM_30s_TV_v05.wav` and the social version as `CY_AD_FILM_30s_SOC_v05.wav`; renaming one file does not create two masters. Remeasure each complete export and listen to the loudest passage, sonic logo and tail. If limiting flattens the logo, return to the mix and reduce competition rather than pressing harder.

## 8. Mono, phone and file-level QC

QC starts from the actual delivery files, not the session playback. Open every WAV and verify duration, sample rate, bit depth, channels, filename and version. The fifteen ends at frame 374 and the six at frame 149, both counted from frame zero. Check for start clicks, end spikes, the agreed brand frame and intelligible narration.

Fold all three mixes to mono and listen for a thinner or missing motif and sonic logo. Check each on a phone speaker and ordinary headphones, not only studio monitors. Stems must share start, length and sample rate, including complete tails. Sum them against the no-narration music master; if grouped export changes the spatial sound, document the difference instead of promising a lossless reconstruction. Check MP4 review files for sync and loudness after compression. Record pass, fail or not-applicable with reasons in `CY_AD_QC_v01.csv`.

## 9. Delivery package, versions and rights records

Organize the handoff by folder, not chat attachments: `01_audio` for mixes and no-narration versions, `02_stems` for stems, `03_docs` for cue sheet, specifications, QC and change log, `04_rights` for evidence, and `05_project` for the DAW session and required media. Name the archive `CY_AD_delivery_20261126_v05.zip` and include `CY_AD_manifest.txt` with each file’s version, date, purpose and checksum. After client acknowledgment, store the email or ticket in `05_project/approval`.

Link every rights entry to an asset: generating tool and version, generation and download dates, account conditions at the time, saved terms or link, whether the download met contractual commercial-use conditions, prompt and reference sources, third-party sample licences, narrator consent, sonic-logo ownership, media, territory, term and permission to pass material to post. Platforms such as Suno address responsibility for uploaded inputs and output-use conditions separately in their terms; download route, plan and commercial conditions must be checked against the terms in force during execution. A platform licence does not guarantee statutory copyright or replace the client’s clearances for brand, voices and assets. Record C2PA or content-credential status where used, but do not treat it as proof of rights. The project lead and client confirm the rights list, with legal review where necessary.

## 10. Final exercise and acceptance

Using your own client or an invented brand, complete one thirty-second ad: write the brief and cue sheet, generate at least three start-aligned candidates, choose a direction and build a thirty-second master, then cut fifteen and six. Add narration clearance, master to two explicit specifications, and deliver instrumental and stem versions. Ask someone to identify the brand hit, repeat the narration and judge whether all three versions belong to the same ad using only the finished films.

Acceptance is not “it feels good”: all durations are frame-accurate; every cue has a timecode; candidates, selected takes and rework are traceable; narration remains intelligible on three playback setups; every file is opened and inspected; each loudness target traces to a specific specification; rights records cover all assets; and the package contains no temporary files. Then AI becomes a repeatable advertising workflow rather than a source of one-off inspiration.
:::
