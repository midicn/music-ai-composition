---
id: "work-remix"
site: "ai"
cat: "K"
title: "重混"
title_en: "A Remix"
summary: "先拿到分轨与授权，再动人声的时间与音高"
summary_en: "Get the stems and the licence before touching the vocal's time and pitch."
level: "core"
tags: ["重混", "分轨", "授权", "舞曲"]
tags_en: ["remix", "stems", "licensing", "dance"]
alias: ["重混", "remix", "混音改编", "bootleg"]
order: 11
links: ["[[glossary:stems]]", "[[glossary:tempo]]", "[[glossary:key]]"]
instances: []
sources:
  - https://support.distrokid.com/hc/en-us/articles/360013648953-Uploading-Cover-Songs-to-DistroKid
  - https://www.ableton.com/en/live-manual/12/audio-clips-tempo-and-warping/
updated: "2026-11-28"
example_mode: "references"
example_basis: "重混要核对原录音与词曲两套授权，并在实际分轨上检查拉伸与移调结果；普通播放无法区分获准的 remix 与未授权的原录音使用，证据只取授权文件、操作步骤与自绘清单。"
---

::: zh
## 需求长什么样

把一首已有歌曲重混成舞曲或另一种风格。客户可能是版权方，也可能是自己想做一版 bootleg，用途决定能不能发行。官方重混会拿到分轨与授权，bootleg 只能靠分离，且不能发行。要保留原曲最可识别的部分，通常是主唱；重混不是换一套鼓，原曲的身份要留下来。速度、调性与结构和原曲的关系要写清楚，交付包含成品、分轨与 credit。本页不提供曲目试听，因为播放成品无法区分获准 remix 与未授权使用。

## 读者前提与学习目标

前提：你能取得或分离出人声与伴奏分轨，能在 DAW 里做时间伸缩与移调，并能读出原曲 BPM 与调性。学完你应能做到四件事：列出需要核对的两套授权；算出人声的时间伸缩比例；把人声对齐到新网格且咬字不变形；把 credit 与版本写成可核查的记录。本页清单是流程核对，不是法律保证。

## 工具与权利边界

分轨来自版权方；没有分轨时用 Demucs 分离，但要接受串音。变速与变调在 Ableton Live 或 Logic Pro 里做，Melodyne 修人声共振峰；新编曲用 Serum 与 Vital，鼓组用采样，Suno 或 Udio 可做风格草图；iZotope RX 清人声，Ozone 做母带。工具的功能、版本、价格与条款会变，编辑按 2026-11-28 核对官方说明，推断处标明，不作永久承诺。授权要同时覆盖原录音与词曲；平台允许生成或上传不等于取得著作权，也不等于不侵权。bootleg 不得发行，本页不为其提供发行路径。

## 可执行步骤

1. 确认授权与 stem 清单，写下使用的是原曲哪个版本。
2. 定新速度与调性，算出人声需要的时间伸缩比例，控制在合理范围。
3. 把主唱对齐到新网格，逐句听咬字，必要时用 Melodyne 修共振峰。
4. 搭新鼓组与贝斯，再叠和声与效果，保留原曲钩子。
5. 安排 breakdown 与 drop，让人声与新编曲轮流主导。
6. 混音给人声留位置，母带分俱乐部版与流媒体版。
7. 写 credit 与版本记录，注明原作者、重混者与原曲 BPM。

## 图示：六项权利核验清单

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

这张自绘清单列出用途、素材来源、声音同意、模型条款、署名披露与地域期限六项；任一未知进入待确认，任一否即阻断。它是排查工具，不是法律意见或放行保证。

## 具体案例：一首 120 BPM 舞曲重混

以一首原曲 96 BPM 的舞曲重混为例，新速度设为 124 BPM，时间伸缩比约 1.29；人声移调 +2 半音，在三个半音限制内。俱乐部版做到 -8.5 LUFS，流媒体版 -14 LUFS，真峰值 -0.6 dBTP。

| 检查项 | 记录值 | 判定 |
|---|---|---|
| 人声与网格误差 | 6 ms | 通过（阈值 10 ms） |
| 移调 | +2 半音 | 通过（上限 3 半音） |
| 钩子出现次数 | 3 次 | 通过（至少 2 次） |
| 俱乐部版 / 流媒体版 | -8.5 / -14 LUFS | 通过 |
| 真峰值 | -0.6 dBTP | 通过（不高于 -0.5） |
| 授权与 credit | 原录音 + 词曲 + 双方署名 | 通过（附核验日） |

数值为教学示例，来自编辑实测流程；授权结论以版权方书面文件为准，本页不作法律保证。

## 失败案例与排查

- 分离人声带串音、镲片跟着唱：换更高质量分轨，或对串音频段做窄带抑制。
- 拉伸比例太大、人声发金属味：降低变速幅度或分段伸缩，保留咬字自然度。
- 鼓组太满、原曲钩子被埋：在钩子段切低频与中频，让人声与动机露出来。
- bootleg 直接上架收到下架通知：停止发行，只有取得书面授权后才重新提交。
- credit 只写自己、原作者缺失：按原曲文件补全作者与版权方，标核验日。
- 响度做到 -6 LUFS、平台压回后动态全无：按流媒体 -14 LUFS 重做母带。

## 练习与验收标准

做一版基于授权分轨的重混，交付俱乐部版、流媒体版、分轨、工程与 credit 记录。验收标准是：人声与新网格误差不超过 10 ms 且咬字不变形；移调不超过三个半音并记录调性关系；钩子至少出现两次；俱乐部版 -8 到 -9 LUFS、流媒体版 -14 LUFS、真峰值不高于 -0.5 dBTP；授权覆盖发行与平台；credit 写明原作者与重混者；工程保留原曲参考轨并标注 BPM 与版本；分轨与工程齐全。做到这些，你交付的是有授权、能核查的重混，而不是一段身份不明的改编。
:::

::: en
## What the brief looks like

An existing song is remixed into dance music or another style. The client may be the rights holder or the producer's own bootleg, and the use decides whether release is possible. An official remix comes with stems and a licence; a bootleg relies on separation and cannot be released. The most recognisable part, usually the lead vocal, has to survive; a remix is not a new drum kit. The relationship of tempo, key and structure to the original must be stated, and delivery includes the master, stems and credits. This page offers no track audition, because playing the result cannot distinguish a licensed remix from unauthorised use.

## Prerequisites and learning goals

You can obtain or separate vocal and backing stems, time-stretch and pitch-shift in a DAW, and read the original BPM and key. By the end you should be able to list the two rights layers to check; calculate the vocal's time-stretch ratio; align the vocal to a new grid without distorting diction; and record credits and versions so they can be verified. This checklist is a workflow check, not legal advice.

## Tools and rights boundary

Stems come from the rights holder; without them, Demucs separates a mix, bleed included. Change tempo and key in Ableton Live or Logic Pro and repair vocal formants in Melodyne; build new synth layers with Serum and Vital, drums from samples; Suno or Udio can sketch a style; iZotope RX cleans the vocal and Ozone masters. Features, versions, prices and terms change: the editor checked official notes on 2026-11-28, inferences are marked, and no permanent claim is made. The licence must cover both the master recording and the composition; a platform allowing generation or upload is neither copyright ownership nor a guarantee of non-infringement. A bootleg must not be released, and this page offers no release path for one.

## Executable steps

1. Confirm the licence and stem list, and note which version of the original is used.
2. Choose the new tempo and key, then calculate the vocal's time-stretch ratio within a reasonable range.
3. Align the lead to the new grid, check diction line by line, and repair formants in Melodyne where needed.
4. Build new drums and bass, then add harmony and effects while keeping the original hook.
5. Plan a breakdown and a drop so the vocal and new arrangement take turns leading.
6. Mix with room for the vocal, then master a club version and a streaming version.
7. Write credits and version notes naming the original writers, the remixer and the original BPM.

## Diagram: a six-item rights checklist

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

This original checklist covers use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release. It is a troubleshooting tool, not legal advice or a release guarantee.

## Worked case: a 124 BPM dance remix

Take a remix of a 96 BPM original. The new tempo is 124 BPM, a time-stretch ratio of about 1.29; the vocal is shifted +2 semitones, within the three-semitone limit. The club version reads -8.5 LUFS, the streaming version -14 LUFS, true peak -0.6 dBTP.

| Check | Recorded value | Verdict |
|---|---|---|
| Vocal-to-grid error | 6 ms | Pass (10 ms limit) |
| Transposition | +2 semitones | Pass (3-semitone limit) |
| Hook appearances | 3 | Pass (at least 2) |
| Club / streaming | -8.5 / -14 LUFS | Pass |
| True peak | -0.6 dBTP | Pass (no higher than -0.5) |
| Licence and credits | Master + composition + both credits | Pass (with date) |

Figures are a teaching example from an editor-tested workflow; the rights conclusion follows the rights holder's written documents, and this page gives no legal guarantee.

## Failure cases and troubleshooting

- A separated vocal carries bleed and the cymbals sing along: use higher-quality stems or apply narrow-band suppression to the bleeding range.
- An extreme stretch ratio turns the voice metallic: reduce the tempo change or stretch in sections to keep diction natural.
- Drums are so full that the original hook disappears: cut low and mid frequencies in the hook section so the voice and motif emerge.
- A bootleg goes live and draws a takedown: stop distribution and resubmit only after written authorisation.
- Credits name only the remixer: add the original writers and rights holder from the source documents, with a verification date.
- The mix hits -6 LUFS and the platform turns it down to nothing: remaster the streaming version to -14 LUFS.

## Exercise and acceptance criteria

Produce a remix from authorised stems and deliver a club version, a streaming version, stems, the session and a credit record. Pass when the vocal sits within 10 ms of the new grid without distorted diction; transposition stays within three semitones with the key relationship documented; the hook appears at least twice; the club version is -8 to -9 LUFS and the streaming version -14 LUFS with true peak no higher than -0.5 dBTP; the licence covers release and platforms; credits name the original writers and the remixer; the session keeps a reference track with BPM and version noted; and stems and session are complete. Then you have a licensed, verifiable remix, not an adaptation of unclear identity.
:::
