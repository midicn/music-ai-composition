---
id: "model-tme-tianqin"
site: "ai"
cat: "I"
title: "腾讯音乐天琴"
title_en: "TME Tianqin"
summary: "平台里的工具链：分轨、分析、修音与曲谱，不是一键整曲。"
summary_en: "A toolchain inside a music platform: stems, analysis, repair and scores, not one-click songs."
level: "core"
tags: ["模型档案", "中文歌曲", "分轨", "平台工具"]
tags_en: ["model profile", "Chinese songs", "stems", "platform tools"]
alias: ["天琴", "天琴实验室", "TME Studio"]
order: 203
model_vendor: "腾讯音乐娱乐（天琴实验室）"
model_form: "网页服务"
model_input: ["音频", "文本"]
model_output: ["分轨", "音频"]
model_licence: "上传素材、产出与商用范围按腾讯音乐相关产品条款；账号类型与授权范围需逐项确认"
model_verified: "2026-11-29"
links: ["[[glossary:stems]]", "[[instrument:erhu]]", "[[glossary:sample-rate]]"]
instances: []
sources:
  - https://y.qq.com/tme_studio/index.html
  - https://ir-tc.tencentmusic.com/image/2023%20ESG%E5%A0%B1%E5%91%8A.pdf
updated: "2026-11-28"
example_mode: "references"
example_basis: "本页介绍腾讯音乐天琴工具链，应核对官方入口和公司公开说明中的功能范围；普通MIDI不是平台分离、分析或修音输出，不能验证当前工具效果或导出能力。"
---

::: zh
## 读者前提与学习目标

前提：你手上有一首有权上传处理的成品音频，能打开多轨工程并检查导出文件；不需要会训练模型。学完后你应该能把分轨、MIR 分析、辅助写词与智能曲谱当成四条独立工具来验收，说出各自的误差来源，核对账号与导出限制，并在上传前判断素材权利是否允许处理。本页把官方声明、编辑实测与编辑推断分开写：功能范围来自官方入口与公开说明，验收步骤是可复算的操作，替代路线是推断，均按核验日 2026-11-29 记录，账号权限与格式不写成永久承诺。

## 一条平台里的工具链

天琴是腾讯音乐的音视频技术团队，能力散在 TME Studio、QQ 音乐等产品里，不是单一模型。它接的活很具体：把一首成品拆成人声、鼓、贝斯、吉他、钢琴；分析 BPM、调性、和弦与副歌位置；给作词找押韵；把音频转成吉他谱。整曲生成不是它的主线，别拿它当 Suno 用。天琴实验室另有听歌识曲、智能修音、音频超分与母带处理，这些能力分散在不同入口。

输入是音频，输出是分轨、分析数据或曲谱。分离的颗粒度按乐器分，不是按演奏段落分；鼓轨里军鼓与镲片仍会互相带。MIR 给的是估算值，调性与和弦在转调、离调段常出错，BPM 在半拍与双拍之间也可能判反。辅助写词给的是候选词，不是成句；智能曲谱给的是吉他谱，不是总谱。

| 工具 | 产出 | 适用 |
|---|---|---|
| 音乐分离 | 人声、鼓、贝斯、吉他、钢琴 | 重混、采样、伴奏 |
| MIR 计算 | BPM、调性、和弦、副歌位置 | 编曲参考、检索 |
| 辅助写词 | 押韵词与候选句 | 填词起步 |
| 智能曲谱 | 吉他谱 | 弹唱、教学 |

## 可执行步骤

1. 查权利：确认上传素材允许处理与留存，平台曲库里的歌不等于可以随便上传。
2. 定工具：按需求选分离、MIR、写词或曲谱，不把一条工具的输出当另一条的输入承诺。
3. 上传样本：用同一段音频，记录账号类型、档位与处理时间。
4. 验分轨：逐轨打开，检查军鼓与镲片互带、人声空间残渣、尾音是否被削。
5. 验分析：用已知曲子核对 BPM、调性与副歌位置，记录转调段的错误。
6. 验曲谱：对照原曲检查吉他谱的把位与节奏，不把吉他谱当总谱。
7. 导出归档：核对格式、采样率与命名，导入 DAW 后复开一次，参见[交付前检查](../delivery-qc/)。

## 图示：四条工具怎么分工

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一首中文流行的分离与分析

上传一首中文流行歌，先做音乐分离：人声轨带混响残渣，鼓轨里军鼓与镲片互带，贝斯与钢琴较干净，于是保留贝斯与钢琴，人声与鼓另做手修。再做 MIR 计算：副歌位置与手工标记一致，但桥段转调后调性判错，BPM 被判成半拍，于是分析值只作检索线索，不作编曲依据。最后导出的分轨采样率不可选，命名需自己在 DAW 里重排。

| 检查项 | 记录值 | 判定 |
|---|---|---|
| 人声轨 | 带空间残渣 | 需手修 |
| 鼓轨 | 军鼓与镲片互带 | 需手修 |
| 贝斯与钢琴 | 较干净 | 可用 |
| 副歌位置 | 与手工标记一致 | 可用 |
| 转调后调性 | 判错 | 只作线索 |
| BPM | 判成半拍 | 只作线索 |

## 失败案例与排查

- 把 MIR 估算当事实：调性与和弦在转调、离调段常错，BPM 可能判反，只作检索线索。
- 把吉他谱当总谱：智能曲谱给的是吉他谱，不是总谱，也不覆盖其余声部。
- 把歌词候选当成品：辅助写词给押韵词与候选句，成句仍需自己写。
- 把公开曲库当可处理素材：上传歌曲涉及版权，公开不等于授权；平台许可不等于著作权，也不等于不侵权。
- 导出不可控：采样率与位深不一定能选，批量处理按档位，先核对再排产。
- 跨产品丢工程：分离在 TME Studio，发行在另一个入口，工程文件不跟人走，导入 DAW 前先确认格式与命名。

## 练习与验收标准

选一首有权上传的中文歌，按上面七步做一次分离与 MIR 验收，交付逐轨检查表、分析对照表、导出属性表与权利确认记录。验收标准是：上传前权利已确认；分轨逐轨打开并记录互带与残渣；分析值用已知曲子核对并标出转调错误；曲谱不冒充总谱；导出格式、采样率与命名逐项记录；导入 DAW 后复开成功；账号类型与授权范围按当前条款和核验日记录。做到这些，你拿到的是可用的素材，而不是被平台格式困住的死文件。
:::

::: en
## Prerequisites and learning goals

You have a finished audio file you are allowed to upload and process, can open a multitrack session and inspect exported files, and do not need to train models. By the end you should be able to treat separation, MIR analysis, lyric assistance and smart score as four independent tools, name each one's error sources, check account and export limits, and decide before uploading whether the material's rights allow processing. Official claims, editorial tests and editorial inferences are written separately: functions come from official entries and public statements, the checks are reproducible operations, and alternatives are inferences, all dated 2026-10-31. Account permissions and formats are not permanent commitments.

## A toolchain inside a platform

Tianqin is Tencent Music's audio and video technology team, and its capabilities are spread across TME Studio, QQ Music and other products rather than packaged as one model. The jobs are concrete: split a finished track into vocals, drums, bass, guitar and piano; estimate BPM, key, chords and chorus positions; suggest rhymes for lyric writing; turn audio into a guitar score. Whole-song generation is not the main line, so do not treat it as Suno. The lab also works on music recognition, vocal repair, audio upscaling and mastering, each at a different entry point.

Input is audio; output is stems, analysis data or a score. Separation works by instrument, not by performed section, and snare and cymbals still bleed into each other in the drum stem. MIR returns estimates: key and chords often fail at modulations and borrowed harmony, and BPM can be halved or doubled. Lyric assistance offers candidate rhymes, not finished lines; the smart score is a guitar part, not a full score.

| Tool | Output | Use |
|---|---|---|
| Music separation | Vocals, drums, bass, guitar, piano | Remix, sampling, backing |
| MIR analysis | BPM, key, chords, chorus positions | Arrangement reference, search |
| Lyric assistance | Rhymes and candidate lines | Starting a lyric |
| Smart score | Guitar tab | Strumming, teaching |

## Executable steps

1. Check rights: confirm the material may be uploaded, processed and retained; a track in a platform library is not automatically clearable.
2. Set the tool: choose separation, MIR, lyrics or score by need, and do not treat one tool's output as another's promised input.
3. Upload a sample: use the same audio and record account type, tier and processing time.
4. Verify stems: open every track and check snare-cymbal bleed, vocal space residue and cut tails.
5. Verify analysis: check BPM, key and chorus positions against a known song and record modulation errors.
6. Verify the score: compare tab positions and rhythm with the original, and do not mistake tab for a full score.
7. Export and archive: check format, sample rate and naming, then reopen the files in a DAW; see the [delivery checklist](../delivery-qc/).

## Diagram: how the four tools divide work

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: separation and analysis of a Chinese pop song

Upload a Chinese pop song and run separation first: the vocal keeps reverb residue, snare and cymbals bleed in the drum stem, while bass and piano are relatively clean, so keep bass and piano and repair vocal and drum by hand. Then run MIR: the chorus position matches the manual mark, but the key is wrong after the bridge modulation and BPM is halved, so analysis values serve only as search clues. The exported stems have a fixed sample rate and need renaming in the DAW.

| Check | Recorded value | Verdict |
|---|---|---|
| Vocal stem | Space residue | Needs repair |
| Drum stem | Snare and cymbal bleed | Needs repair |
| Bass and piano | Relatively clean | Usable |
| Chorus position | Matches manual mark | Usable |
| Key after modulation | Wrong | Clue only |
| BPM | Halved | Clue only |

## Failure cases and troubleshooting

- MIR estimates mistaken for facts: key and chords often fail at modulations and borrowed harmony, and BPM can be reversed, so treat them as search clues.
- Guitar tab mistaken for a full score: the smart score is a guitar part and does not cover the other instruments.
- Lyric candidates mistaken for finished lines: assistance gives rhymes and candidate lines, and the lines are still yours to write.
- A public library mistaken for processable material: uploaded songs carry rights, and public is not the same as licensed; a platform licence is not copyright and does not establish non-infringement.
- Export not controllable: sample rate and bit depth may not be selectable and batch work depends on tier, so check before scheduling.
- Project lost across products: separation happens in TME Studio and release elsewhere, and the project file does not travel, so confirm formats and naming before importing into a DAW.

## Exercise and acceptance criteria

Choose a Chinese song you are allowed to upload and run one separation and MIR check through the seven steps. Submit a per-stem checklist, an analysis comparison, an export-properties table and a rights-confirmation record. Pass when rights were confirmed before upload; every stem was opened with bleed and residue recorded; analysis values were checked against a known song with modulation errors marked; tab is not passed off as a full score; format, sample rate and naming are recorded; the files reopen in a DAW; and account type and permissions follow current terms with a verification date. Then you hold usable material rather than a dead file trapped by platform formats.
:::
