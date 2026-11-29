---
id: "work-jingle"
site: "ai"
cat: "K"
title: "品牌音效"
title_en: "A Brand Sonic Logo"
summary: "三到五秒要能记住，还要在手机外放上站得住"
summary_en: "Three to five seconds must be memorable and still work on a phone speaker."
level: "core"
tags: ["品牌", "音效", "广告歌", "买断"]
tags_en: ["brand", "sonic logo", "jingle", "buyout"]
alias: ["品牌音效", "声音标识", "sonic logo", "广告歌"]
order: 9
tool_kind: "guide"
tool_vendor: "—"
tool_form: "案例"
tool_platforms: ["通用"]
tool_price: "不适用"
tool_jobs: ["品牌声音", "广告歌", "音频标识"]
tool_verified: "2026-10-30"
links: ["[[glossary:timbre]]", "[[glossary:loudness-normalization]]", "[[glossary:true-peak]]"]
instances:
  - oga-000000 | 短小清楚的游戏主题，适合练习三到五秒动机如何一眼听出轮廓。
  - oga-000001 | 旋律线朴素，便于对照品牌名放在重拍时是否仍能被听清。
  - oga-000002 | 密度适中的段落，可用来检查小喇叭上中频是否站得住。
sources:
  - https://www.ableton.com/en/live-manual/12/live-audio-effect-reference/
  - https://tech.ebu.ch/publications/r128
updated: "2026-11-28"
---

::: zh
一条三到五秒的声音标识，要在手机外放上还能听出旋律轮廓；十五秒与三十秒的广告歌版本也要从同一个动机长出来。品牌音效最容易翻车的不是创意，而是动机太复杂、品牌名被和声盖住、授权只覆盖一种媒介。本页把短标识与广告歌当作两件交付，分开验收。

## 需求长什么样

交付通常包含一条三到五秒的声音标识、十五秒与三十秒广告歌版本，以及无人声版与纯音乐版。使用场景可能是电视、广播、App 启动与客服等待音。品牌名必须听清，旋律要能哼出来；手机外放几乎没有低频，混音要按小喇叭检查。客户通常要求买断，授权覆盖所有媒介与地区，声音标识和广告歌可以分开验收。

## 读者前提与学习目标

前提：你能写出三到五个音的动机，并知道目标投放媒介与响度口径。学完后你应能做到四件事：把品牌形容词转成禁用词与核心音型；在同起点同电平下比较三个方向；把短动机扩展成十五秒与三十秒而不失一致性；在小喇叭、笔记本与电视上分别验收。

## 工具与权利边界

方向阶段可以生成几条短动机，品牌名用合成演唱或真人演唱；工程、修音与母带在制作环境完成。分离工具只用于取伴奏，不用来重建原始分轨。授权要写明买断、媒介、地区与期限；平台条款不等于著作权转让书，本文清单不构成法律保证。品牌角色或标志的使用范围也要单列，不能从声音许可里推断。

## 可执行步骤

1. 写下品牌三个形容词与禁用词，定三到五个音的核心动机。
2. 做三个五秒方向，统一起点与电平，先不看名字盲听。
3. 选中一个方向，扩展成十五秒与三十秒：动机、展开、回到动机。
4. 把品牌名放在重拍，检查辅音是否被和声盖住。
5. 导出无人声版与纯音乐版，从同一工程出，不逐版重做。
6. 手机、笔记本、电视各听一遍，按媒介分别母带。
7. 交付时附授权说明，写清买断范围、媒介与地区。

## 图示：先定切点与规格

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：从四音动机到三种时长

品牌三个形容词是明快、可靠、亲和，禁用词是沉重与戏剧化。核心动机定为 C4、G4、A4、C5，四个音在五秒内出现两次。三个方向同起点同电平盲听后选第二个；扩展到十五秒时先出现动机，中段加打击，结尾回到动机；三十秒版把中段重复一次，不换旋律。品牌名落在重拍，辅音单独检查。手机外放能听出四音轮廓，300 Hz 到 3 kHz 有足够能量。网络版按 -16 LUFS、广播版按 -23 LUFS，真峰值不高于 -1 dBTP；三个时长与伴奏版从同一工程导出。授权写明买断、全媒介与全球范围。

下面这段是浏览器实时合成的短句练习，只用于感受音区与音色轮廓，不是模型输出，也不是品牌成品的前后对比；实际发音与声库质量必须用真实渲染检查。

```audiolab
{"type":"instrument","gm":"Brass Section","synth":"brass","phrase":["C4","G4","A4","C5"],"label":"音色与短句练习","label_en":"Timbre and phrase exercise","hint":"浏览器合成示意；不是模型输出或处理前后对比。","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```

## 失败案例与排查

- 动机太复杂，五秒记不住：减到三到五个音，去掉装饰与转调。
- 品牌名被和声盖住：把人声置于重拍，检查辅音，必要时减掉同频区和声。
- 低频做太多，手机外放只剩噗噗声：把能量移到中频，并在小喇叭上复听。
- 三个版本像三首歌：从同一工程派生，共享动机与调性。
- 授权只覆盖电视，App 启动音要另签：交付前核对买断范围、媒介与地区。
- 棚里好听，客户手机上一团：用手机外放作为验收路径，而不是最后才补测。

## 练习与验收标准

为一个虚构品牌写三个形容词与三条禁用词，做一条四音动机的五秒标识，再派生十五秒版。验收标准是标识为三到五秒整，广告歌为十五秒整；品牌名在首尾各出现一次并能被听写复述；手机外放能听出旋律轮廓；网络版 -16 LUFS、广播版 -23 LUFS，真峰值不高于 -1 dBTP；所有版本从同一工程导出；授权写明买断、媒介、地区与期限；无人声版与纯音乐版齐全。把自检记录随包交付，任何一项需要你口头解释才算通过，都说明验收还没完成。
:::

::: en
A three-to-five-second sonic logo has to keep its melodic outline on a phone speaker, and the fifteen- and thirty-second jingles must grow from the same motif. The usual failure is not a lack of ideas: the motif is too busy, the brand name is buried in harmony, or the licence covers only one medium. This page treats the logo and the jingle as two deliverables with separate acceptance.

## What the brief looks like

Deliverables usually include a three-to-five-second sonic logo, fifteen- and thirty-second jingles, plus a no-voice and an instrumental version. Uses may include television, radio, an app launch and a hold line. The brand name has to be intelligible and the melody hummable; a phone speaker has almost no low end, so the mix is checked on a small driver. Clients usually want a buyout covering all media and territories. The logo and the jingle can be accepted separately.

## Prerequisites and learning goals

You can write a motif of three to five notes and you know the intended media and loudness targets. By the end you should be able to turn brand adjectives into forbidden words and a core shape; compare three directions at one start and level; expand a short motif to fifteen and thirty seconds without losing identity; and accept the result on a phone, a laptop and a television.

## Tools and rights boundaries

Short motifs can be generated; the brand name can be sung by a synthesised or real voice; editing, repair and mastering belong in a production session. Separation tools belong on references, not on reconstructing your own stems. The licence must state buyout, media, territory and term. Platform terms are not a copyright assignment, and this checklist is not legal advice. Use of a brand character or mark needs its own scope; it cannot be inferred from an audio licence.

## Executable steps

1. Write three brand adjectives and the words to avoid, then set a core motif of three to five notes.
2. Make three directions of five seconds each at one start and level, and listen without seeing the names.
3. Extend the chosen motif to fifteen and thirty seconds: motif, development, return.
4. Put the brand name on a strong beat and check that consonants survive the harmony.
5. Export no-voice and instrumental versions from the same session; do not remake each length.
6. Listen on a phone, a laptop and a television, then master separately per medium.
7. Ship with a rights note stating buyout scope, media and territory.

## Diagram: set edit points and specs first

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: four notes into three lengths

The brand adjectives are bright, reliable and friendly; heavy and theatrical are forbidden. The motif is C4, G4, A4, C5, stated twice in five seconds. Three directions are compared blind at one start and level, and the second is chosen. The fifteen-second version states the motif, adds percussion, then returns to it; the thirty-second version repeats the middle once without changing melody. The brand name lands on a strong beat and its consonants are checked separately. The outline survives a phone speaker with enough energy between 300 Hz and 3 kHz. Online is -16 LUFS, broadcast -23 LUFS, true peak no higher than -1 dBTP; all lengths and the backing come from one session. The licence states buyout for all media and worldwide use.

The following phrase is generated in the browser for a timbre and register exercise. It is not model output and not a before-and-after comparison of a brand asset; pronunciation and voicebank quality must be checked in a real render.

```audiolab
{"type":"instrument","gm":"Brass Section","synth":"brass","phrase":["C4","G4","A4","C5"],"label":"Timbre and phrase exercise","label_en":"Timbre and phrase exercise","hint":"A browser-synthesized exercise, not model output or a processing comparison.","hint_en":"A browser-synthesized exercise, not model output or a processing comparison."}
```

## Failure cases and troubleshooting

- The motif is too busy to remember in five seconds: reduce it to three or five notes and remove ornaments and key changes.
- The brand name is buried in harmony: place it on a strong beat, check consonants and clear the competing mid-range parts.
- Too much low end leaves only thumps on a phone: move energy into the mid-range and re-check on a small driver.
- The three versions sound like different songs: derive them from one session with a shared motif and key.
- The licence covers television only: confirm buyout scope, media and territory before delivery, including app launch.
- It sounds good in the studio and turns to mush on a phone: make the phone speaker an acceptance path, not an afterthought.

## Exercise and acceptance criteria

For a fictional brand, write three adjectives and three forbidden words, then make a five-second logo from a four-note motif and a fifteen-second cut. Pass when the logo runs exactly three to five seconds and the jingle exactly fifteen; the brand name appears at the start and end and survives dictation; the outline is audible on a phone speaker; online is -16 LUFS and broadcast -23 LUFS with true peak no higher than -1 dBTP; all versions come from one session; the licence states buyout, media, territory and term; and no-voice and instrumental versions are included. Submit the self-check with the package. If any result needs your verbal explanation to count as passing, acceptance is not complete.
:::
