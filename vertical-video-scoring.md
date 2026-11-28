---
id: "vertical-video-scoring"
site: "ai"
cat: "F"
title: "竖屏视频配乐"
title_en: "Scoring Vertical Video"
summary: "竖屏先争三秒，字幕占掉下半屏，音乐只能在缝里做功"
summary_en: "Vertical video wins or loses in three seconds, captions own the lower half, and music works in the gaps."
level: "core"
tags: ["竖屏", "前奏", "字幕", "循环"]
tags_en: ["vertical video", "hook", "captions", "loops"]
alias: ["竖屏配乐", "短视频配乐", "vertical scoring"]
order: 161
links: ["[[glossary:loudness-normalization]]", "[[glossary:sync-license]]", "[[glossary:cue]]"]
instances: []
sources:
  - https://artists.youtube/resources/shorts-for-artists/
  - https://helpx.adobe.com/premiere/desktop/add-audio-effects/apply-audio-effects/remix-in-premiere.html
  - https://www.w3.org/TR/webvtt1/
updated: "2026-11-28"
example_mode: "references"
example_basis: "竖屏配乐需在实际画幅与剪辑中核对入口、转场和音乐使用方式；只播放音频看不到字幕与按钮遮挡，也不能验证平台版本的节奏适配。"
---

::: zh
竖屏视频前三秒决定划不划走，音乐没有时间做前奏。生成素材常带四到八小节引子，等主题进来人已经在看下一条。字幕占掉下半屏，平台按钮占右侧和底部，音乐只能在缝里做功。本页以实际画幅、字幕轨与投放规格为判断依据，不把音频试听当作证据：只听声音看不到遮挡，也验证不了平台版本的节奏适配。

## 问题：横屏习惯搬不过来

把横屏配乐裁成竖屏，落点和字幕全对不上。为了显得高级留长前奏，是最常见的死法。低频在手机外放几乎不存在，把钩子放在低频等于没有钩子。还有，一段音乐配所有视频，算法会把相似内容归到一起，观众也会腻。授权没理清就发布，流量越好下架时越疼。

## 读者前提与学习目标

前提：你能导出带字幕的竖屏成片，并在手机外放上试听。学完后你应能做到四件事：把最强两小节剪到开头；按字幕出现时段避让中频；做出能无缝回接的循环；按平台规格核对授权与响度。

## 机制与判断标准

竖屏的约束来自观看方式。前三秒是入口，动机或明确音色必须在第一秒出现。字幕在下半屏，平台按钮在右侧与底部，观众在读数时音乐不应在同一时刻堆密集信息。这不是视觉问题而是注意力问题：让副歌密度避开字幕段，或在字幕出现时让一点高频，比整段降音量有效。很多内容循环播放，结尾必须接回开头，渐弱在循环里就是一次掉音量。

| 检查项 | 依据 | 合格条件 |
|---|---|---|
| 入口 | 前三秒画面 | 第一秒出现动机或明确音色 |
| 字幕避让 | 字幕时间码 | 字幕段中频与高频不抢戏 |
| 循环 | 首尾接缝 | 切在拍点且尾巴干净 |
| 响度 | 平台投放规格 | 手机外放可听钩子 |
| 授权 | 商业账号与投放条款 | 覆盖实际使用场景 |

## 可执行步骤

1. 把生成素材里最好的两小节剪到最前面，或在生成时要求直接从主题开始。
2. 开头不一定响，但要有识别度：一个音色、一个节奏型或一句人声都可以。
3. 看字幕轨的时间码，在字幕密集段让出中频，或降低该段高频能量。
4. 找循环接缝，切在拍点上，把尾巴收干净，结尾不渐弱。
5. 常见长度是十五到三十秒；超过一分钟就分段，避免重复感先于内容出现。
6. 在手机外放上试听，确认钩子不靠低频存在。
7. 同一条画面准备两版音乐做对比，并按发布前清单逐项打勾。
8. 发布前核对授权覆盖商业账号与投放，并保存提示词与生成记录。

## 图示：30 秒广告配乐时间线

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例：一条二十秒竖屏的修改

一条二十秒竖屏带货视频，初版音乐有六小节前奏，钩子在第四秒才出现，字幕段中频过密。团队按清单重剪。

| 检查点 | 修改前 | 修改后 | 结果 |
|---|---|---|---|
| 前奏 | 六小节 | 剪至零 | 第一秒有动机 |
| 钩子频率 | 主要在低频 | 移到中频音色 | 手机外放可听 |
| 字幕段 | 中频密集 | 让出 4 dB | 字幕可读 |
| 结尾 | 渐弱两秒 | 拍点切回 | 循环无缝 |
| 版本 | 单版 | 两版对比 | 选出留存更高的动机 |
| 授权 | 未记录 | 商业账号条款已存 | 可投放 |

结论是竖屏配乐的成本主要在结构重剪而不是音质打磨；授权与生成记录同属交付内容。发布清单见[交付前检查](../delivery-qc/)。

## 失败案例与排查

- 前三秒没有识别点：把最强两小节剪到开头，不靠渐入铺垫。
- 字幕读不清：在字幕时间码段让出中频或高频，不要整段降音量。
- 循环处有停顿：找拍点接缝并收干净尾巴，删除渐弱。
- 手机外放听不到钩子：把钩子从中低频移到中频音色上。
- 同一音乐配所有视频：为不同内容准备两版以上，避免重复感。
- 授权范围不清就投放：先核对商业账号与投放条款，再发布。

## 练习与验收标准

选一条二十秒竖屏画面，导出带字幕的成片，做一版音乐并准备两版对比，交付发布清单与授权记录。验收标准是：第一秒出现动机或明确音色；前奏已剪掉或本来没有；字幕段有避让记录；结尾能无缝接回开头；手机外放能听到钩子；授权覆盖商业账号与投放；提示词与生成记录已留存；同画面有两版音乐。做到这些，你的配乐才在竖屏的真实条件下成立，而不是只在耳机里好听。
:::

::: en
A vertical video wins or loses in three seconds, so the music has no room for an intro. Generated material often arrives with four or eight bars of setup, and by the time the theme appears the viewer is elsewhere. Captions own the lower half and platform buttons claim the right edge and the bottom, so music works in the gaps. This page judges against the actual frame, the caption track and placement specifications, and uses no audition as evidence: listening alone cannot show occlusion or verify rhythmic fit in a platform version.

## The problem: landscape habits do not survive the crop

Cropping a landscape score into a vertical frame leaves hit points and captions misaligned. Keeping a long intro for polish is the most common way to lose viewers. Phone speakers reproduce almost no low end, so a hook placed there is no hook at all. One track serving every video lets recommendation systems group similar content and tires viewers. Posting before the licence is clear hurts most when a video does well.

## Prerequisites and learning goals

You need to export a vertical cut with captions and audition it on a phone speaker. By the end you should be able to cut the strongest two bars to the front; duck midrange where captions appear; build a seamless loop; and check licence and loudness against the platform spec.

## Mechanism and acceptance criteria

Vertical constraints come from how the content is watched. The first three seconds are the entry, so a motif or a clear timbre must appear within the first second. Captions sit in the lower half and buttons on the right edge and bottom; while a viewer reads, music should not stack dense information at the same moment. This is a problem of attention rather than vision: keep the chorus sparse where captions appear or yield a little high end, which works better than turning the whole track down. Much content replays, so the end must lead back to the start, and a fade in a loop is simply a drop in level.

| Check | Basis | Pass condition |
|---|---|---|
| Entry | First three seconds of picture | Motif or clear timbre in first second |
| Caption ducking | Caption timecode | Midrange and top do not compete |
| Loop | Seam between end and start | Cut on the beat with a clean tail |
| Loudness | Platform placement spec | Hook audible on a phone speaker |
| Licence | Commercial account and placement terms | Covers the actual use |

## Executable steps

1. Cut the best two bars of generated material to the front, or ask the tool to begin on the theme.
2. The start does not have to be loud, but it must be identifiable: a timbre, a rhythm or a single voice.
3. Read the caption timecode and yield midrange or reduce high-end energy where captions are dense.
4. Find the loop seam, cut on the beat and clean the tail; never fade out.
5. Fifteen to thirty seconds is a common length; past a minute, use sections so repetition does not arrive before the content.
6. Audition on a phone speaker and confirm the hook does not depend on low end.
7. Prepare two music versions for the same footage and tick through the pre-post checklist.
8. Before posting, confirm the licence covers a commercial account and placement, and keep the prompt and generation record.

## Diagram: the thirty-second cue timeline

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: revising a twenty-second vertical

A twenty-second vertical ad had six bars of intro and a hook arriving at four seconds, with dense midrange under captions. The team recut against the checklist.

| Check | Before | After | Result |
|---|---|---|---|
| Intro | Six bars | Cut to zero | Motif in first second |
| Hook band | Mostly low end | Moved to midrange timbre | Audible on phone |
| Caption section | Dense midrange | Ducked 4 dB | Captions readable |
| Ending | Two-second fade | Cut back on beat | Seamless loop |
| Versions | One | Two compared | Better-retained motif chosen |
| Licence | Not recorded | Commercial terms saved | Ready to post |

The cost of vertical scoring is structural recutting rather than polish; the licence and generation record are part of delivery. See the [delivery checklist](../delivery-qc/).

## Failure cases and troubleshooting

- No identity in the first three seconds: cut the strongest two bars to the front instead of relying on a fade-in.
- Captions unreadable: yield midrange or high end at caption timecodes instead of lowering the whole track.
- A pause at the loop: find the seam on a beat, clean the tail and delete the fade.
- Hook inaudible on a phone: move it from low midrange to a midrange timbre.
- One track for every video: prepare two or more versions to avoid repetition.
- Unclear licence before posting: verify commercial account and placement terms first.

## Exercise and acceptance criteria

Choose twenty seconds of vertical footage, export a cut with captions, score one version and prepare two for comparison, then submit the pre-post checklist and licence record. Pass when a motif or clear timbre appears in the first second; the intro is cut or was never there; caption ducking is recorded; the end joins the opening seamlessly; the hook is audible on a phone speaker; the licence covers commercial account and placement; the prompt and generation record are kept; and two music versions exist for the same footage. Then your score works under real vertical conditions, not only in headphones.
:::
