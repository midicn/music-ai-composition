---
id: "tool-ai-sample-gen"
site: "ai"
cat: "J"
title: "采样生成器"
title_en: "Sample Generators"
summary: "用文字或参考音生成一段可拖进采样器的素材，快，但要先问版权与可用性。"
summary_en: "Text or audio prompts produce material for the sampler quickly, but rights and usability come first."
level: "core"
tags: ["采样", "音色设计", "循环", "版权"]
tags_en: ["samples", "sound design", "loops", "rights"]
alias: ["AI 采样", "生成式采样"]
order: 7
links: ["[[glossary:sampler]]", "[[glossary:timbre]]", "[[instrument:samplers]]"]
tool_kind: "service"
tool_vendor: "生成式音频厂商"
tool_form: "服务"
tool_platforms: ["macOS", "Windows"]
tool_price: "订阅"
tool_jobs: ["声音设计", "编曲", "采样"]
tool_verified: "2026-10-30"
instances: []
sources:
  - https://stability.ai/guides/stable-audio-3-prompt-guide
  - https://kb.stability.ai/knowledge-base/stable-audio-commerical-and-usage-licensing
updated: "2026-11-28"
example_mode: "references"
example_basis: "采样生成器需要查清生成方式与采样包再分发许可，随后验证实际循环接缝；播放现成音乐不能证明模型遵守时长调性或允许素材单独出售。"
---

::: zh
采样生成器用文字或参考音产出可拖进采样器的素材，快，但要先问版权与可用性。本页以条款核对、循环接缝验证与自绘流程图作证据，不拿现成音乐播放来证明模型遵守时长调性或允许素材单独出售。

## 问题与适用边界
它能按一句描述生成鼓 loop、持续音床、转场声或打击乐 one-shot；能给已有段落补一层纹理，让编曲不那么干；能一次生成多个变体挑最顺的；能把参考音变成同气质的素材用于替换或叠加；也能给游戏与短视频快速做出可循环的短素材。

| 用途 | 适合度 | 核对项 |
|---|---|---|
| 鼓 loop | 高 | 起音力度、循环接缝 |
| 环境纹理 | 高 | 重复感、调性近似 |
| 打击乐 one-shot | 高 | 质感与瞬态 |
| 主打击乐替换 | 低 | 起音偏软、镲片偏薄 |
| 采样包再分发 | 视条款 | 是否允许单独出售 |

## 读者前提与学习目标
前提：你有采样器、能观察波形的编辑器，以及一份生成服务的当前条款。学完后你应能确认商用与再分发范围；把素材切在零交叉并确认基频；用变体、切片、变调与滤波打散重复；判断哪些层可以全生成。Stable Audio 的提示与许可说明按核验日核对，不写永久承诺。

## 可执行步骤
1. 读条款：商用、采样包再分发、训练数据来源逐项核对。
2. 写提示：说明乐器、气质、时长、速度与调性，保留生成参数。
3. 批量生成：一次出多个变体，先选方向再细挑。
4. 切接缝：在零交叉处裁切，确认首尾无咔嗒声。
5. 对调性：进采样器后确认基频，必要时变调。
6. 打散重复：切片、变调、加滤波，不原样循环。
7. 补处理：自行加混响与饱和，再进混音比较。

## 图示：按任务找工具

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 具体案例
为一段短视频生成四版两秒鼓 loop，选中最顺的一版后在零交叉处裁切并统一到 120 BPM；把其中一版切片、变调 -2 半音并加低通，与另一版交替轮替，循环八小节后重复感明显降低。素材仅用于该作品，未作为独立采样包出售。

## 失败案例与排查
- 循环越长越露同一段纹理：切片变调，或改用短 one-shot。
- 首尾咔嗒声：在零交叉处裁切并做短交叉淡化。
- 调性只是近似：进采样器后确认基频再变调。
- 鼓起音偏软、镲片偏薄：关键层改用录音或合成。
- 低频浑浊：在混音里用高通清理，不在生成端碰运气。
- 默认生成的就干净：商用与再分发许可必须按当前条款核对。

## 练习与验收标准
生成一组采样素材并交付提示记录、条款摘录、接缝截图与轮替示例。验收标准是：商用与再分发范围已核对；裁切在零交叉；基频已确认；重复感已用变体与滤波打散；关键层有替换方案；素材只用于约定范围。相关条目见 [调用成本与配额](../ai-api-cost-map/)。
:::

::: en
A sample generator produces material for the sampler from text or a reference sound quickly, but rights and usability come first. This page relies on term checks, loop-seam verification and an original diagram, not on playing existing music as proof that the model respected length or key or permits standalone resale.

## Problem and fit
A sentence can produce a drum loop, a sustained bed, a transition or a percussion one-shot; add a texture layer so an arrangement feels less bare; generate several variants and pick the one that sits; turn a reference into material of the same character for replacement or layering; and make loopable short material for games and short video.

| Use | Fit | Check |
|---|---|---|
| Drum loop | High | Attack strength, loop seam |
| Ambient texture | High | Repetition, approximate key |
| Percussion one-shot | High | Body and transient |
| Lead percussion replacement | Low | Soft attack, thin cymbals |
| Sample-pack redistribution | Terms dependent | Whether standalone sale is allowed |

## Prerequisites and learning goals
You need a sampler, an editor that shows waveforms and a current copy of the service terms. By the end you should be able to confirm commercial and redistribution scope, cut at zero crossings and confirm the fundamental, break repetition with variants, slicing, pitching and filtering, and decide which layers can be fully generated. Stable Audio prompt and licence notes are checked on the verification date, with no permanent promise.

## Executable steps
1. Read the terms: check commercial use, sample-pack redistribution and training-data sources.
2. Write the prompt: state instrument, character, length, tempo and key, and keep generation parameters.
3. Generate in batches: make several variants, choose direction before fine selection.
4. Cut the seam: trim at zero crossings and confirm no click at either end.
5. Align key: confirm the fundamental after import and pitch-shift if needed.
6. Break repetition: slice, pitch and filter rather than looping raw.
7. Add processing: apply your own reverb and saturation, then compare in the mix.

## Diagram: locate the task before comparing tools

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case
Four two-second drum loops are generated for a short video. The smoothest is cut at a zero crossing and set to 120 BPM; one variant is sliced, pitched down two semitones and low-passed, then alternated with another. After eight bars the repetition is much less noticeable. The material is used only in that work and is never sold as a standalone sample pack.

## Failure cases and troubleshooting
- Longer loops expose the same texture: slice and pitch, or use short one-shots.
- Clicks at the seam: cut at zero crossings and add a short crossfade.
- The key is only approximate: confirm the fundamental after import before pitching.
- Soft drum attacks and thin cymbals: replace key layers with recordings or synthesis.
- Cloudy lows: clean with a high-pass in the mix rather than hoping at generation time.
- Assuming generated means clear: commercial and redistribution terms must be checked against current text.

## Exercise and acceptance criteria
Generate a set of samples and submit the prompt record, a licence extract, a seam screenshot and a round-robin example. Pass when commercial and redistribution scope was checked, cuts are at zero crossings, the fundamental was confirmed, repetition was broken with variants and filtering, key layers have a replacement plan, and the material is used only within the agreed scope. See [API cost and quotas](../ai-api-cost-map/).
:::
