---
id: "work-audiobook"
site: "ai"
cat: "K"
title: "做一集有声书"
title_en: "Produce an Audiobook Episode"
summary: "长文本先分章，角色与气口决定听众能不能跟下去"
summary_en: "Chapter the text first; casting and breath decide whether a listener stays."
level: "core"
tags: ["有声书", "长文本", "角色", "质检"]
tags_en: ["audiobook", "long-form", "characters", "QC"]
alias: ["有声书", "有声书制作", "audiobook", "长文本朗读"]
order: 260
links: ["[[glossary:loudness-normalization]]", "[[glossary:stems]]", "[[instrument:voice]]"]
instances: []
sources:
  - https://help.acx.com/s/article/what-are-the-acx-audio-submission-requirements
  - https://help.acx.com/s/article/upload-audio-files
updated: "2026-11-28"
example_mode: "references"
example_basis: "有声书交付需按章测量编码、峰值、底噪和实际投稿准入；ACX 未经授权禁止合成朗读，普通音乐播放不能证明这些条件得到满足。"
---

::: zh
一集有声书的难点不在把字读完，而在让听众连续跟几十分钟还不累。章节、角色与气口都是可核对的工程问题。本页不提供朗读试听，而是用接收方规范、逐章测量方法和可复算的质检步骤作为证据；生成工具只用于章间过渡垫乐，不参与正文朗读。

## 问题：交付的不是一条音频

先把接收方要求问清楚，再决定分章方式、文件格式与交付清单。整集母版、章节表、发音表和质检记录另作项目归档，不混进投稿包。以 ACX 为例，音频须为 -23 至 -18 dB RMS，峰值不高于 -3 dB，底噪不高于 -60 dB RMS，每个文件只含一章或一个章节单元，首尾建议留 1–5 秒 room tone。这些是平台口径而非统一标准，换平台须重新核对。ACX 要求真人朗读，除非另获授权；引用平台要求核验日为 2026-11-28，平台条款可能变化。

## 读者前提与学习目标

前提：你能用 DAW 录音、剪辑和导出分章文件，并能读取响度与峰值测量值。学完应做到四件事：按场景切章并建立发音表；用统一响度而非逐章压限处理整本书；用一张三遍听测表逐章验收；把失败归入表演、噪声、响度、授权四类之一。

## 为什么先分词再出声

通读全文时把生僻词、人名和外来语列成发音表，并标出每个角色的音区与语速，后面才不会同一人名三种读法。旁白保持稳定，角色只做轻微音色差别，不要一个人在三个腔调之间跳。生成模型容易把章间垫乐带上人声哼唱，与旁白抢中频，所以垫乐限定为五到八秒无人声片段，长度与授权单独写进清单。

## 可执行步骤

1. 通读全文，按场景切章，建立发音表与角色表。
2. 在 Audacity、Adobe Audition 或 Descript 中录旁白；Descript 的文本编辑改口误，发音词典锁人名。
3. 用 iZotope RX 处理齿音、房间反射与底噪，修齿音不过量，避免声音发闷。
4. 用 Auphonic 或 Ozone 按整本书统一响度，不逐章各压一次限。
5. 用 Suno 或 Udio 生成五到八秒无人声垫乐，只放章与章之间。
6. 按章导出，检查首尾 room tone、文件名章节号，并逐章试听句尾气口。
7. 把章节表、发音表、授权说明与音频放进同一交付目录。

## 图示：从歌词与文字到可演唱检查

有声书与歌词类交付共享同一条原则：文字先按主题、叙事和段落拆开，再经过音节、重音、换气与实际发声检查，声音权利单独核对。

```image
{"src":"assets/images/lyric-writing-for-ai.svg","alt":"歌词从主题、叙事、押韵和段落结构出发，再经过音节、重音、换气和实际演唱检查。","alt_en":"Lyrics move from theme, narrative, rhyme and form through syllable, stress, breath and sung-performance checks.","caption":"自绘示意图：歌词写作、声音权利与模型能力分开核对。","caption_en":"Original diagram: lyric writing, voice rights and model capability are separate checks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一章的三遍听测表

以第一章为例，先看静音段的底噪是否低于 -60 dB，且没有嗡声与房间反射；再看整章响度是否落在 -23 至 -18 dB RMS，连播时是否与上一章齐平；最后看峰值与发音，强调句不削波，人名与发音表一致。

| 检查项 | 通过线 | 耳朵听到的现象 | 不通过时 |
|---|---|---|---|
| 底噪 | 低于 -60 dB | 静音处无嗡声 | 重做降噪与 room tone |
| 响度 | -23 至 -18 dB RMS | 章节之间不跳 | 按整本书重新对齐 |
| 峰值 | 不高于 -3 dB | 强调句不削波 | 只削个别峰值，不压整体 |
| 首尾 | 1–5 秒 room tone | 播放不突兀 | 重新裁切首尾 |
| 角色 | 音色可辨 | 闭眼能分清谁在说 | 减小或重设音色差别 |
| 发音 | 与发音表一致 | 人名无需重听 | 回发音表重录该词 |

## 失败案例与排查

- 角色演得过满，听众先注意表演：降低音色差异，保留语义清晰度。
- 齿音修得太狠：回退 RX 处理量，保留少量齿音。
- 每章单独压限，连播一章比一章响：取消逐章限制，按整本书统一响度。
- 垫乐带人声哼唱：换无人声片段或只留纯器乐。
- 授权只写背景音乐：补签有声书商业发行与试听片段范围，或取消生成素材。

## 练习与验收标准

选一段三分钟文本，按上面七步做出两个章节，交付章节表、发音表、响度测量表与授权说明。验收标准是：文件只含一章且首尾有 room tone；底噪、响度与峰值三项都有实测值；整本书按同一目标响度对齐；人名读法与发音表一致；垫乐无人声且授权覆盖发行；平台要求按核验日重新核对。权利与许可边界见[署名与披露](../attribution-and-disclosure/)。做到这些，你交付的是能连播几十分钟的章节，而不是一条听起来不错的样带。
:::

::: en
An audiobook episode is not about finishing the words but about keeping a listener engaged for tens of minutes. Chapters, casting and breath are engineering problems that can be checked. This page offers no narration audition; its evidence is the receiving platform's specification, per-chapter measurements and reproducible QC steps. Generation is used only for inter-chapter beds, never for the body of the read.

## The problem: more than one audio file

Ask the receiving party for requirements before deciding chapter structure, file format and delivery items. A full-program master, chapter list, pronunciation sheet and QC log belong to project records, not the submission package. For ACX, audio must measure between -23 and -18 dB RMS, with peaks no higher than -3 dB and a noise floor no higher than -60 dB RMS; each file holds one chapter or section, with 1–5 seconds of room tone recommended at head and tail. These are platform-specific, not universal, and must be rechecked for another platform. ACX requires human narration unless otherwise authorised; the platform requirement was verified on 2026-11-28 and may change.

## Prerequisites and learning goals

You can record, edit and export chaptered files in a DAW and read loudness and peak meters. By the end you should be able to cut chapters at scene changes and build a pronunciation sheet; treat the whole book with one loudness target instead of limiting each chapter; run a three-pass listening check on every chapter; and classify a failure as performance, noise, loudness or rights.

## Why words come before voice

Read the whole text first and list unusual words, names and foreign terms in a pronunciation sheet, noting the register and pace of each character. Record the narration straight and give characters only a light change of timbre. Generated beds often carry a hummed vocal that fights the narrator in the midrange, so keep them instrumental and five to eight seconds long, with scope and licence stated separately.

## Executable steps

1. Read the whole text, cut chapters at scene changes, and build pronunciation and character sheets.
2. Record narration in Audacity, Adobe Audition or Descript; use text editing for fluffs and a pronunciation lexicon for names.
3. Repair sibilance, room reflection and noise floor in iZotope RX without over-de-essing.
4. Match loudness for the whole book in Auphonic or Ozone rather than limiting each chapter on its own.
5. Generate five-to-eight-second instrumental beds with Suno or Udio and place them only between chapters.
6. Export chapter by chapter, check head and tail room tone and chapter numbers in filenames, and audition phrase endings.
7. Put the chapter list, pronunciation sheet and rights note in the same delivery folder.

## Diagram: from text to a singable check

Audiobooks share a principle with lyric work: split the text by theme, narrative and form, then check syllables, stress, breath and actual vocal delivery, while voice rights stay a separate check.

```image
{"src":"assets/images/lyric-writing-for-ai.svg","alt":"歌词从主题、叙事、押韵和段落结构出发，再经过音节、重音、换气和实际演唱检查。","alt_en":"Lyrics move from theme, narrative, rhyme and form through syllable, stress, breath and sung-performance checks.","caption":"自绘示意图：歌词写作、声音权利与模型能力分开核对。","caption_en":"Original diagram: lyric writing, voice rights and model capability are separate checks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: three listening passes on one chapter

For chapter one, first check silence for a noise floor below -60 dB with no hum or room reflection; then check that loudness sits in the -23 to -18 dB RMS range and matches the previous chapter in continuous playback; finally check peaks and pronunciation, so emphatic lines do not clip and names match the sheet.

| Check | Pass line | What the ear hears | Action when it fails |
|---|---|---|---|
| Noise floor | Below -60 dB | No hum in silence | Re-do noise reduction and room tone |
| Loudness | -23 to -18 dB RMS | No jump between chapters | Re-align the whole book |
| Peaks | No higher than -3 dB | Emphatic lines do not clip | Ride individual peaks |
| Head and tail | 1–5 seconds of room tone | Playback does not lurch | Re-trim the edges |
| Characters | Distinct timbre | You can tell who speaks | Reduce or reset the timbre shift |
| Pronunciation | Matches the sheet | Names need no re-listen | Re-record the word |

## Failure cases and troubleshooting

- A character is overplayed: reduce the timbre difference and keep the words intelligible.
- Sibilance is over-repaired: back off the RX amount and keep a little natural sibilance.
- Each chapter is limited on its own and the book grows louder: remove per-chapter limiting and align the whole book.
- A bed carries a hummed vocal: use an instrumental bed or drop the generation.
- Rights cover background music only: extend the licence to commercial audiobook release and sample clips, or remove the material.

## Exercise and acceptance criteria

Take a three-minute text and produce two chapters through the seven steps. Submit the chapter list, pronunciation sheet, loudness table and rights note. Pass when each file contains one chapter with head and tail room tone; noise, loudness and peak each have measured values; the whole book shares one loudness target; names match the sheet; beds are instrumental and licensed for release; and platform requirements are rechecked against the verification date. See [attribution and disclosure](../attribution-and-disclosure/) for the rights boundary. Then you are delivering chapters that play for tens of minutes, not one pleasing sample.
:::
