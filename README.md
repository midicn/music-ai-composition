# midicn · AI 做音乐

这是 [AI 做音乐](https://ai.midicn.com/) 的双语内容真源；网站产物位于 [midicn/ai](https://github.com/midicn/ai)。

用 AI 把一首曲子做出来 —— 工具选型、提示词到成品、可控性、交付与合规；不讲声音原理（→ 音频），不讲乐理（→ 乐理）。

每条内容使用 Markdown 与 YAML 元数据，同一文件内以 `::: zh` 和 `::: en` 编写中英两版。
`instances` 指向曲库中的真实曲目，`[[类型:ID]]` 由实体注册表解析为站内或跨站链接。

- `_home.json`：首页导航配置。

首页配置属于构建输入，与正文一起维护。作者笔记和进度文件不属于公开内容。

原创文字依 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权；曲目、引用及其他第三方素材保留各自许可。

## 视觉内容标准

每篇公开文章至少配一张有教学作用的图，不能为了凑图放装饰图片。真实图片、图表和演示图都服务于一个明确问题：让读者更容易理解概念、完成操作或判断结果。

素材优先级如下：

1. **可免费商用的强相关真实图片**：优先 Wikimedia Commons 的 CC0／公有领域／CC BY 素材，以及 Unsplash、Pexels 等许可明确允许商用的素材。
2. **自绘 SVG、流程图、对照表和截图式示意图**：当真实图片不能准确解释流程、参数或界面时使用。
3. **明确标注的生成示意图**：只用于补充情境或演示，不得冒充真实产品界面、真实模型输出或真实用户照片。

硬性要求：

- 不使用许可证不明、仅限编辑使用、禁止商用或无法追溯来源的图片。
- 不热链第三方图片；素材保存到本站资产目录，并记录来源、作者、许可证、署名要求、修改内容和核验日期。
- 所有图片有中英文 alt text 与图注；生成图和示意图必须在图注中标明。
- 产品截图只用于必要的识别与说明，遵守平台条款，不暗示官方合作或背书；拿不准时改为自绘流程图。
- 音频类文章优先使用真实授权的前后对比、波形图或流程证据；不能用浏览器合成音冒充模型输出。
- 图片按用途压缩为 WebP／AVIF，SVG 保持可缩放；写明宽高，首屏外懒加载，避免为配图牺牲移动端性能。

素材台账统一写入 `_visual-manifest.json`。缺少商用许可、来源或署名信息的素材不得进入构建。

正文使用 `image` 围栏引用 `content/` 内的本地资产；构建器会按内容哈希复制到站点 `assets/content/ai/`，不会热链第三方图片。

```image
{"src":"assets/images/example.svg","alt":"中文替代文本","alt_en":"English alt text","caption":"中文图注","caption_en":"English caption","credit":"作者 · 许可证","credit_en":"Author · licence","width":1200,"height":720,"loading":"lazy"}
```

`_visual-manifest.json` 至少记录 `src`、`kind`、`author`、`license`、`commercial_use`、`verified_on`、双语 alt 与图注；真实图片还必须记录 `source_url`。

互动提示词使用 `prompt-builder` 围栏，组件只在浏览器本地组合文本，可复制或下载，不调用模型、不上传输入。

```prompt-builder
{"title":"提示词构建器","title_en":"Prompt builder","description":"填写音乐目标并生成可复制提示。","description_en":"Describe the musical target and assemble a copyable prompt."}
```

其他本地实验围栏：

- `model-compare`：六项硬门筛选候选，再按自定义标准评分并导出报告。
- `cost-calculator`：分别计算金额与积分，列出返工和最大成本瓶颈。
- `rights-check`：逐项记录是、否、未知与证据，输出阻断项和待补材料。

这些组件都不发送网络请求，不替代实际条款核验或法律意见。
