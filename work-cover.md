---
id: "work-cover"
site: "ai"
cat: "K"
title: "翻唱"
title_en: "A Cover Version"
summary: "词曲许可与录音许可分开算，改歌词就变成另一件事"
summary_en: "Composition and master licences are separate; changing lyrics makes it a different job."
level: "core"
tags: ["翻唱", "授权", "人声", "编曲"]
tags_en: ["cover", "licensing", "vocals", "arrangement"]
alias: ["翻唱", "cover", "翻唱授权", "二次演唱"]
order: 6
links: ["[[glossary:melody]]", "[[glossary:key]]", "[[glossary:timbre]]"]
instances: []
sources:
  - https://support.distrokid.com/hc/en-us/articles/360013648953-Uploading-Cover-Songs-to-DistroKid
  - https://www.copyright.gov/register/pa-sr.html
updated: "2026-11-28"
example_mode: "references"
example_basis: "翻唱需要区分重录的词曲许可与引用原录音，并按发行地区和服务规则核对；播放一首翻唱不能证明歌词改写、采样或视频用途已获授权。"
---

::: zh
翻唱最容易出错的地方不是唱得像不像，而是把两笔权利当成一笔。词曲与原始录音分别授权，用 AI 合成人声还多一层声音授权。本页用权利核验、平台规则与导出验收作为证据，不拿一首成品翻唱的播放来证明授权链完整；平台条款与核验日分开记录，且不构成法律保证。

## 问题：需求里藏着两笔许可

客户要一首已有歌曲的翻唱，可能换歌手、换编曲或换语言。先分清词曲版权与原始录音版权：只用自己的伴奏与演唱，仍要为词曲取得机械许可；引用原录音的伴奏或采样，还需录音许可与声音授权。平台各有翻唱规则，商用与非商用不同，越接近原版越容易被识别。交付通常是母版、伴奏与清唱三条。

## 读者前提与学习目标

前提：你能做一版新伴奏、录或合成主唱，并能把授权文件按曲目归档。学完应做到四件事：写出词曲、录音、声音与平台四条许可的状态；在不引用原录音的前提下做新编曲；按统一规格导出三条交付物；把常见返工归入权利、改词、人声、电平四类。

## 为什么改词就变成另一件事

歌词与旋律与原曲一致时按翻唱处理，改动几个字就可能变成改编，需要另行授权。生成工具用来做新伴奏，Demucs 只用于分析原曲结构，分离出的伴奏不能当自己的成品发行。合成人声咬字含糊时先修咬字，不要靠升调掩盖，否则高音挤、修音痕迹更明显。

## 可执行步骤

1. 确认词曲授权与平台规则，写下原曲作者、出版方与发行地区。
2. 定调与速度，必要时整曲升降；用 Suno、Udio 或按原曲重编做新伴奏，保留和声骨架。
3. 用 ACE Studio、Synthesizer V 或真人录唱主唱，在 Melodyne 里修音准但不改咬字。
4. 叠和声与双轨，混音时给人声留出中频。
5. 用 iZotope RX 修噪声，工程放 Ableton Live、Logic Pro 或 REAPER。
6. 母带后分别导出成品、伴奏与清唱，整体 -14 LUFS、真峰值不高于 -1 dBTP。
7. 把词曲许可、录音许可与署名写进交付目录，平台规则按核验日复核。

## 图示：六项权利核验并列进行

翻唱先核验用途、素材来源、声音同意、模型条款、署名披露与地域期限，任一未知进入待确认，任一否即阻断；平台许可不等于著作权，也不等于不侵权。

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：三条交付物的验收表

以一首三分钟流行歌的翻唱为例，成品与原曲时长相差不超过五秒，调性与速度写进元数据，伴奏里不残留原曲录音片段，清唱与伴奏电平匹配。

| 检查项 | 通过线 | 失败现象 | 处理 |
|---|---|---|---|
| 歌词旋律 | 与原曲一致 | 改字后按改编处理 | 补改编授权或改回原词 |
| 时长 | 相差不超过 5 秒 | 结构改动未声明 | 在清单里注明重新编曲 |
| 伴奏 | 无原录音片段 | 识别出原曲采样 | 重做伴奏，不复用分离结果 |
| 响度峰值 | -14 LUFS / -1 dBTP | 过响或削波 | 重新母带 |
| 署名 | 含原曲作者 | 发行被退回 | 补齐词曲作者与出版方 |
| 许可 | 词曲与录音分别存档 | 法务卡住 | 分两条记录，不合并 |

## 失败案例与排查

- 用了原曲伴奏却没拿录音许可：重做伴奏或补录音授权，分离结果不能发行。
- 改了几个字变成改编：按改编重新授权，或恢复原词。
- 合成人声咬字含糊：先修辅音与元音过渡，不靠压缩掩盖。
- 升调后高音挤、修音明显：降回调性或换声部，减少 Melodyne 处理量。
- 平台识别后视频被静音：核对平台翻唱规则，必要时下架重传并取得授权。
- 清唱与伴奏电平不匹配：从同一工程导出并统一电平后再交付。

## 练习与验收标准

选一首自己有权分析的歌，做出成品、伴奏与清唱三条，并写出四条许可状态。验收标准是：词曲与录音许可分开记录；歌词旋律未改或已按改编取得授权；伴奏无原录音片段；三条文件从同一工程导出且电平匹配；时长、调性、速度与响度都有实测值；署名含原曲作者；平台规则注明核验日且不作法律保证。权利清单用法见[署名与披露](../attribution-and-disclosure/)。做到这些，你交付的是权利链清楚的翻唱，而不是一段可能下架的音频。
:::

::: en
A cover usually fails not on how closely it imitates the original but on treating two separate rights as one. Composition and master recording are licensed separately, and a synthesized vocal adds a voice-rights layer. The evidence here is rights verification, platform rules and export acceptance, not playback of a finished cover to prove the chain is complete. Platform terms and their verification date are recorded separately and are not legal advice.

## The problem: two licences inside the brief

A client wants a cover of an existing song, perhaps with another singer, arrangement or language. Separate the composition from the original recording first. Even with your own backing and vocal, the composition still needs a mechanical licence; using the original backing or a sample adds a master licence and voice consent. Platforms have their own cover rules, and commercial use differs from personal use. The closer the result sits to the original, the more likely it is to be recognised. Delivery is usually a master, a backing and an a cappella.

## Prerequisites and learning goals

You can build a new backing, record or synthesize a lead vocal, and file licence documents by title. By the end you should be able to list the status of composition, master, voice and platform permissions; arrange without quoting the original recording; export three deliverables to one specification; and classify rework into rights, lyric change, vocal and level.

## Why changed lyrics are a different job

Lyrics and melody that match the original are treated as a cover; changing a few words may make it a derivative work needing separate permission. Generation tools build the new backing, while Demucs is only for studying structure, since a separated backing cannot be released as your own. If synthesized diction is mushy, fix the diction before reaching for a key change, which only tightens the top notes and makes tuning audible.

## Executable steps

1. Confirm the composition licence and platform rules, and note writers, publisher and territory.
2. Settle key and tempo, transpose if needed, and build a new backing with Suno, Udio or a re-arrangement that keeps the harmonic frame.
3. Record or synthesize the lead with ACE Studio, Synthesizer V or a real voice, and correct pitch in Melodyne without changing diction.
4. Add harmonies and doubles, and mix with room for the voice in the midrange.
5. Repair noise in iZotope RX and keep the session in Ableton Live, Logic Pro or REAPER.
6. Master once, then export the full mix, backing and a cappella at -14 LUFS with true peak no higher than -1 dBTP.
7. File composition and master licences with credits in the delivery folder, and recheck platform rules against the verification date.

## Diagram: six rights checks run together

A cover checks use, source, voice consent, model terms, credit and territory side by side; any unknown waits and any no blocks release. Platform terms are not copyright ownership and not a guarantee of non-infringement.

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: acceptance for three deliverables

For a three-minute pop cover, the finished track stays within five seconds of the original length, key and tempo sit in the metadata, the backing carries no fragment of the original recording, and the a cappella matches the backing in level.

| Check | Pass line | Failure sign | Action |
|---|---|---|---|
| Lyric and melody | Match the original | Changed words treated as derivative | Obtain derivative permission or restore the words |
| Duration | Within 5 seconds | Unstated structural rework | Mark the re-arrangement in the sheet |
| Backing | No original recording | Original sample detected | Rebuild without the separated stem |
| Loudness and peak | -14 LUFS / -1 dBTP | Too hot or clipping | Re-master |
| Credits | Name original writers | Distribution rejected | Add writers and publisher |
| Licences | Composition and master filed apart | Legal hold | Record two lines, never one |

## Failure cases and troubleshooting

- The original backing is used without a master licence: rebuild it or obtain permission; a separated stem cannot be released.
- A few words changed and the work became derivative: obtain derivative permission or restore the original lyric.
- Synthesized diction is mushy: repair consonant and vowel transitions instead of hiding them under compression.
- A key lift tightens the top and exposes tuning: drop the key or revoice the part and reduce Melodyne work.
- The platform recognises the song and mutes the video: recheck cover rules, then take down and re-upload only with permission.
- A cappella and backing are mismatched: export from one session and align levels before delivery.

## Exercise and acceptance criteria

Choose a song you can analyse, produce a full mix, backing and a cappella, and write the status of four permissions. Pass when composition and master licences are recorded separately; lyrics and melody are unchanged or derivative permission exists; the backing has no original recording; all three files come from one session with matched levels; duration, key, tempo and loudness are measured; credits name the writers; and platform rules carry a verification date with no legal guarantee. See [attribution and disclosure](../attribution-and-disclosure/) for how to use the checklist. Then you are delivering a cover with a clear rights chain, not audio that may be taken down.
:::
