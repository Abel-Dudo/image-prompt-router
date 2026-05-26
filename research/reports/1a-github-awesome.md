# Phase 1A: GitHub Awesome 列表收集

## 调研概况

- 调研仓库数: 12（其中 8 个为生图相关 awesome / 高星 reference 仓库；另 4 个为辅助参考的 prompt-generator / styler / negative-prompt 仓库）
- 调研日期: 2026-05-26
- 调研方式：WebSearch + GitHub 搜索结果摘要 + 间接走读关联文档（GitHub raw fetch 受网络策略限制时回退到搜索片段及第三方文档摘要）
- 局限说明：本次环境无法直接 `gh` CLI 也无法直连 `github.com` / `raw.githubusercontent.com`，因此仓库内具体词条列表通过搜索片段、第三方导读、官方衍生站（comfyai.run / runcomfy.com / civitai 文章等）交叉验证；引用均给到原始仓库 URL。

## 重点仓库列表

| Repo | 估计 Star | 主题 | 关键贡献 |
|------|----------|------|---------|
| willwulfken/MidJourney-Styles-and-Keywords-Reference | ~5k+ | Midjourney 关键词参考 | 业界最早、最系统的 MJ 风格 / 关键词分类法（Artists, Camera, Lighting, Materials, Mediums, Outer_Space, Nature_and_Animals, Rainbow_of_Colors, Structural_Modification, Perspective…），按"Just_The_Style / Landscape / Portrait"三主题切片做交叉对照 |
| AINativeLab/awesome-flux-ai | ~1k+ | Flux 生态 | 资源/工具/Prompt Generator/LoRA 索引；侧重资源汇总而非词库 |
| Eris2025/awesome-flux | 中 | Flux 资源 | 同上，侧重模型与工作流 |
| YouMind-OpenLab/awesome-nano-banana-pro-prompts | 中-高 | Nano Banana Pro (Gemini 3 Pro Image) prompts | 8000+ prompts，多语言 + 截图画廊，结构强调 production brief（subject / composition / action / location / style / edit instructions） |
| devanshug2307/Awesome-AI-Image-Prompts / Awesome-Nano-Banana-Prompts | 中 | 跨模型 JSON prompts | "Copy-ready JSON" prompt 范式（subject / scene / style / lighting / composition / camera / negative），强调 JSON 化结构 |
| tiktomato/awesome-seedream-prompts | 中 | 即梦 Seedream | 220 个三语（EN/ZH/JA）prompt，T2I + I2I 风格迁移 |
| lucianosb/awesome-comfyui | ~1k+ | ComfyUI 工具索引 | 节点资源汇总；间接价值：里面引用的 PromptStylers / iTools / FluxPromptGen 是当前业界把 prompt 拆维度的最具体实现 |
| liusida/top-100-comfyui | 中 | Top100 ComfyUI repos | 每日自动化排序 ComfyUI 高星仓库，便于交叉检索 |
| FurkanGozukara/Stable-Diffusion (含 Amazing-Prompts-List-For-Stable-Diffusion.md) | ~2k+ | SDXL/Flux prompt 列表 + 教程 | Patreon 同步的高质量"成品 prompt"列表，prompt 形态偏长描述+末尾质量收尾词 |
| roblaughter/style-reference | 中 | SDXL 摄影风格 100+ 词条 | 把"摄影 style"单独抽出来当一个 LoRA 测试集，是最早的"style 词库"原型 |
| wolfden/ComfyUi_PromptStylers | 中-高 | ComfyUI Prompt Styler 节点 | 用 JSON 模板+`{prompt}` 占位符的方式做 styler，按 Subject/Lighting/Composition/Mood 等维度分子节点；行业最常被复用的"prompt 模板库"实现 |
| mikhail-bot/stable-diffusion-negative-prompts | 中 | Negative prompt 列表 | 业界最常被引的 negative prompt 字典之一 |

注：星数为研究当时检索结果概数，星数高低与"对结构惯例的信息密度"不严格正相关——例如 willwulfken 仓库星数中等却几乎是事实标准。

---

## 1. 结构维度归纳

把 8 个核心仓库 + 它们引用的官方 / 衍生指南拉通看，业界主流的 prompt 维度收敛到一个 **6-8 大块** 的 schema，命名变体不多。

| 主流名称 | 同义命名 / 变体 | 主流名称下面常见的子项 |
|---------|---------------|---------------------|
| **Subject** (主体) | Core Subject / Main Subject / Who-or-What | 类型、数量、姿态、年龄、服装、材质、状态 |
| **Scene / Environment** (场景) | Setting / Context / Location / Background | 室内外、地点、时段、天气、背景元素 |
| **Action / Pose** (动作) | What-is-happening / Activity | 通常和 Subject 紧绑，但 Z-Image / Nano Banana 把它独立成块 |
| **Style / Medium** (风格 / 媒介) | Artistic Style / Aesthetic / Art Direction | 摄影 / 插画 / 3D / 水彩 / 像素 / 赛博朋克… |
| **Composition / Framing** (构图) | Shot Type / Framing / POV | 远近景、视角、对称、留白、bento、editorial、rule-of-thirds |
| **Camera / Lens** (相机/镜头) | Lens / Optics / Camera Specs | 焦段、光圈、胶片、相机型号 |
| **Lighting** (光线) | Light Setup / Light Quality | 光质、光向、色温、命名灯法（chiaroscuro / rim light…） |
| **Color / Palette** (色彩) | Palette / Color Grade | LUT 命名、HEX、色温、单色化 |
| **Mood / Atmosphere** (氛围) | Tone / Genre / Emotion | 神秘 / 治愈 / 史诗 / 寒冷 / 童话… |
| **Detail / Quality** (细节/质量) | Quality Boosters / Technical Specs | 8k / hyper-detailed / sharp focus（注意：争议块，详见 §3） |
| **Artist / Reference** (艺术家/参考) | Style Reference / Director / Photographer | painting by …, in the style of …, sref-… |
| **Parameters** (模型参数) | Model Args / Tail Args | --ar / --stylize / --seed / size / model / steps |
| **Negative Prompt** (反向词) | Avoid / Exclude | 仅 SD 系 + 部分 Niji / 即梦支持；MJ 用 `--no` 替代；Flux 2 不支持 |

关键观察：

- **8 块是中位数**：willwulfken Just_The_Style 9 子页（Artists / Camera / Lighting / Materials / Mediums / Nature_and_Animals / Outer_Space / Rainbow_of_Colors / Structural_Modification）；Z-Image guide 6 块；BFL 官方 Flux 4 块（subject → environment → style → technical）；Nano Banana JSON schema 普遍 6-7 块。
- **当前 skill 的 10-slot 架构**与业界基本一致，缺少的是 **scene / environment** 与 **action / pose**——这两块在 Nano Banana / Z-Image / Flux 2 这种新一代模型上恰恰是核心。
- 把 subject 拆成 `subject_type + subject_detail`、把 style 拆成 `style_family + style_specific` 是优于业界的做法（业界一般合并），值得保留。

引用：willwulfken Style_Pages.md；BFL `prompting_unified_building`；fal.ai Flux 2 [klein] 指南；Z-Image Turbo 指南；Nano Banana Pro JSON 模式。

---

## 2. 顺序惯例

**通则**：业界共识是 **"subject first"**——越靠前的 token 注意力权重越高（CLIP / T5 都是这样）。这是 SD 时代以来的硬约束。

**SD 1.x / SDXL 时代（2022-2024）— 标签流**

```
subject, subject_detail, style, medium, artist, lighting, composition, color, [quality boosters]
```

**Midjourney v6+ / Flux 1+ / DALL·E 3 / Nano Banana / Flux 2 / Z-Image — 自然语言流**

```
[A clear sentence describing subject + action], [scene], [style], [composition + lens], [lighting], [mood] [, parameters]
```

**模型差异**：

| 模型 | 推荐顺序 | 偏好的 prompt 形态 |
|------|---------|------------------|
| MJ v6/v7 | `[image_url] [shot+angle], [subject doing action], [setting], [lighting], [color grade], [mood] --params` | 自然语言 + 末尾参数 |
| MJ v3/v4 (willwulfken 主体) | tag 流，subject + style + camera + lighting + medium 各加几个关键词 | 关键词列表 |
| SDXL / SD 1.5 | tag 流，subject 前置，权重靠前 | `(masterpiece:1.2), 1girl, ...` |
| Flux 1 / Flux 2 | subject → environment → style → technical（4 段式） | 自然语言句子，30-80 词 |
| Flux 2 [pro/max] | subject + 显式 lighting + 引号包文字 + #RRGGBB 色 + JSON for 复杂场景 | 自然语言 + 局部 JSON |
| Nano Banana Pro | "production brief" 6 块 | 自然语言段，可 JSON 包裹复杂场景 |
| Z-Image Turbo | Subject → Action → Setting → Lighting → Style → Camera | 长 prompt，无 negative |
| Niji v6 | subject + style 优先，danbooru 风 tag 化 | tag 流（动漫风） |
| 即梦 / 可灵 | 中文长句、subject + 场景 + 风格 + 光线 + 镜头 | 自然语言中文 |

**意外细节**：MJ v6+ 官方明确建议把 image URLs 放到 prompt **最前**（作为视觉参考）。Flux 2 推荐**复杂场景直接用 JSON 块**而不是逗号分隔。

引用：aitooldiscovery / starmorph / godofprompt / midjourneysref（MJ v6 公式）；BFL 官方 `prompting_unified_building` 与 `prompting_guide_flux2`；fal.ai Flux 2 / Z-Image guide；civitai 67（SD 关键词位置 = 注意力权重）。

---

## 3. 质量收尾词

**业界正在快速分裂成两派**：

**继续使用质量收尾词的派别**：
- SDXL / SD 1.5 / Pony / Illustrious 系：`masterpiece, best quality, highly detailed, sharp focus, 8k, ultra-realistic, trending on artstation` 仍然普遍出现。
- Niji / 动漫系：`masterpiece, best quality, absurdres` 仍是 Danbooru 派范式。
- FurkanGozukara `Amazing-Prompts-List-For-Stable-Diffusion.md` 里的 prompt 仍然末尾挂这类词。

**已经明确淘汰的派别**：
- Flux 2 / Nano Banana Pro / Z-Image / DALL·E 3 / MJ v6+：业界文章普遍说"`Masterpiece, 8k, Trending on Artstation` 这一时代结束了"（vocal.media/Z-Image 一文的标题就这么说）。
- 主因：新一代模型用大型 VLM/T5 做文本编码，更"懂"自然语言。塞 quality booster 不仅没帮助，还会污染语义（例如让模型生成 ArtStation 网页/水印）。
- BFL 官方 Flux guide 明确写："avoid quality buzzwords; describe what makes the image good instead."

**还活着但意义改变的词**：
- `cinematic`：仍广泛使用，但不再是质量词，是**风格/氛围词**。
- `8k / 4k / high resolution`：在 SDXL 仍有效，在 Flux 2 / NB Pro 没用甚至有害。
- `hyper-detailed / ultra-detailed`：在新模型里**部分起作用但不稳定**，建议替换为具体细节（"individual fabric threads visible"）。

**淘汰名单**（业界普遍标记为"老派"）：
- `trending on artstation`
- `masterpiece` （SD 系外）
- `award winning`
- `professional photography`（被建议换成具体相机/镜头/胶片）
- `4k / 8k / UHD` （仅作为参数而非 prompt 内容）
- `extremely detailed CG unity 8k wallpaper`

引用：vocal.media `Your SDXL Prompts Are Broken. Here Is How to Fix Them for Z-Image.`；blog.picassoia `Stop Writing AI Prompts Like It's 2023`；BFL `prompting_unified_building`；fal.ai Flux 2 / Z-Image / Klein 指南；civitai 23015 (Z-Image Studio)；civitai 19832 (Illustrious XL)。

---

## 4. 负向 prompt

**模型支持矩阵**：

| 模型 | 是否支持 | 形式 |
|------|---------|------|
| SD 1.5 / SDXL / Pony / Illustrious | ✅ 强支持，几乎必填 | 独立的 negative 字段 |
| ComfyUI / A1111 / Forge / SwarmUI | ✅ | 独立输入框 |
| NovelAI | ✅ | 独立输入框 |
| InvokeAI | ✅ | 独立输入框 + 内联 `[token]` |
| Midjourney v6/v7 | ⚠️ 用 `--no` 替代 | `--no text, watermark` |
| Flux 1 / Flux 2 | ❌ 官方明确"不支持"，强制 CFG=1 | BFL guide：避免使用 |
| DALL·E 3 / GPT-Image | ❌ | 不支持 |
| Z-Image Turbo | ❌ | distill 模型，无 CFG 故无 negative |
| Nano Banana Pro | ⚠️ 通过 JSON 字段 `avoid` / `negative_constraints` 软支持 | 不是真 negative，更像 instruction |
| 即梦 / 可灵 | ⚠️ 部分版本支持，但默认效果有限 | UI 选项 |

**业界通用 negative prompt 标准条目**（mikhail-bot / Animagine XL / msArray 多源汇合）：

```
lowres, bad anatomy, bad hands, text, error, missing fingers, extra digit,
fewer digits, cropped, worst quality, low quality, normal quality,
jpeg artifacts, signature, watermark, username, blurry, ugly,
deformed, mutated, disfigured, extra limbs, malformed limbs,
mutated hands, poorly drawn hands, poorly drawn face, distorted face,
bad proportions, gross proportions, extra arms, extra legs,
fused fingers, too many fingers, long neck, duplicate, mutilated,
mutation, body out of frame, out of focus, dehydrated, oversaturated,
glitch, low contrast, underexposed, overexposed, beginner, amateur,
distorted, weird colors
```

按主题分类：
- **解剖类**: bad anatomy, bad hands, extra fingers, fused fingers, mutated, deformed, malformed limbs
- **画质类**: lowres, blurry, jpeg artifacts, low quality, worst quality, low contrast
- **画框类**: cropped, body out of frame, signature, watermark, text
- **其它**: ugly, disfigured, oversaturated, glitch

**SDXL/Pony 演化**：业界出现了 **embedding 形式的 negative prompt**（`EasyNegative`, `BadDream`, `UnrealisticDream`），可以一个 token 顶一坨词。

**Flux 反例**：Flux 2 在 `prompting_guide_flux2` 中**明确写不要用 negative prompt**——但**承认你可以在正向 prompt 里嵌入 "without text" / "without watermark" 等指令性短语**。

**意外发现**：6DammK9/nai-anime-pure-negative-prompt 这类仓库专门做"纯 negative prompt"测试——证明 negative 在动漫模型上权重重到可以独自驱动构图，这是 SDXL/动漫领域专属现象。

引用：mikhail-bot/stable-diffusion-negative-prompts；huggingface stabilityai/stable-diffusion 讨论 7857；Animagine XL 4.0 默认 negative；BFL `prompting_guide_flux2`；6DammK9/nai-anime-pure-negative-prompt。

---

## 5. 权重语法

| 平台 | 加权语法 | 减权语法 | 备注 |
|-----|---------|---------|------|
| AUTOMATIC1111 (SD/SDXL) | `(word:1.3)` 或 `((word))` (~1.21) | `[word]` (~0.9) 或 `(word:0.7)` | 默认实现，规范化整 prompt |
| ComfyUI | `(word:1.3)` 同 A1111 | `(word:0.7)` | 内置兼容 A1111 |
| Forge / SwarmUI | 同 A1111 | 同 A1111 | A1111 fork |
| InvokeAI | `(word)+` 加权，`(word)-` 减权，或 `(word)1.3` | `(word)-` | 与 A1111 不同 |
| NovelAI | `{word}` 加权（约 1.05），`{{word}}`/`{{{{}}}}` 叠加，或 `1.5::word::` | `[word]` 减权（约 0.95） | 用花括号代替圆括号；新版支持 `::` 数值法 |
| Diffusers (compel) | `(word)1.3` 或 `word+` / `word-` | 同左 | Python 库，独立语法 |
| Midjourney | 不支持权重数字；用 `::` 做"prompt 拆段+权重"如 `cat::2 dog::1` | `cat::-1` 负权 | 完全不同的语义 |
| Flux 1 / Flux 2 | **不支持权重**（官方建议不用） | — | 自然语言模型，权重会破坏 T5/VLM 句法 |
| DALL·E 3 / Nano Banana | 不支持权重 | — | 自然语言模型 |

**几个常被混淆的细节**：
- `((word))` ≈ 1.1^2 ≈ 1.21；`(((word)))` ≈ 1.1^3 ≈ 1.33
- `[word]` 不是 negative，是 0.9 倍权重
- A1111 的权重会做整 prompt **规范化**，其他实现可能不规范化，结果不可移植
- NovelAI v3 引入 `::` 数值法，向 MJ 靠拢
- SDXL 官方扩散管线本身**没有权重概念**，所有这些语法都是 webui 层加的

**意外发现**（tensor.art 815872603533949146）：在 Flux 上加 `(word:1.3)` 不仅没用，甚至会**破坏图像质量**——因为 T5 把括号当成自然语言标点。Flux 2 / 新模型干脆放弃这套语法，改用「重复关键词」或「显式描述强度形容词」做强调。

引用：A1111 features wiki + civitai 67；NovelAI `strengthening-weakening`；aituts `novelai-anime-prompt-techniques`；genai.stackexchange answer 2/2；tensor.art 815872603533949146；huggingface diffusers `weighted_prompts.md`。

---

## 6. modifiers / 参数

**MJ 参数列表**（PaulGG-Code/Midjourney-Cheat-Sheet + docs.midjourney.com）：

| 参数 | 简写 | 取值 | 含义 |
|------|------|------|------|
| `--aspect` | `--ar` | 任意比例如 16:9, 1:1, 9:16, 4:5 | 长宽比 |
| `--stylize` | `--s` | 0-1000，默认 100 | MJ 默认美学强度 |
| `--chaos` | `--c` | 0-100 | 4 张候选图差异度 |
| `--weird` | `--w` | 0-3000 | 古怪度 |
| `--seed` | — | 0-4294967295 | 种子 |
| `--quality` | `--q` | 0.25 / 0.5 / 1 | 渲染质量 |
| `--no` | — | 任意词 | 类似 negative prompt |
| `--style` | — | raw / cute / scenic / 等 | 风格预设 |
| `--niji` | — | 4/5/6 | 切换到 Niji 模型 |
| `--v` | — | 5 / 5.2 / 6 / 6.1 / 7 | 模型版本 |
| `--tile` | — | flag | 平铺图 |
| `--repeat` | `--r` | 1-40 | 重复生成 |
| `--profile` | `--p` | 个性化 ID | 个性化设定 |

**业界文档化范式**：cheatsheet 一条一行的 markdown 表格 + 短示例。midjourneysref.com 把它做成了交互站。

**SD/SDXL/Flux 的"参数"通常不在 prompt 里**，而是 UI/CLI 选项：

| 名称 | 出现位置 | 取值 |
|------|---------|------|
| `width / height` / `size` | UI/API | 像素 |
| `steps` | UI/API | 一般 20-50 |
| `cfg_scale` / `guidance` | UI/API | 7-12（SDXL），3-5（Flux） |
| `sampler` | UI/API | DPM++ 2M Karras / Euler / Heun… |
| `seed` | UI/API | int |
| `denoising_strength` | UI/API（img2img） | 0-1 |

**Flux 2 / Nano Banana Pro 引入的新模式**：把"参数"写进 prompt 内，用 `aspect_ratio: "16:9"` 这样的伪 JSON 行——atlabs / godofprompt 把这定义为 "structured prompting"。

**意外发现**：MJ v7 的 `--p`（personalization）参数让"模型记住你的审美"——这意味着 same prompt 在不同人那里产出不同图，行业还没完全消化。

引用：docs.midjourney.com/parameter-list；PaulGG-Code/Midjourney-Cheat-Sheet；midjourneysref.com guide；runtheprompts.com Midjourney V7 cheat sheet；BFL `prompting_guide_flux2`；atlabs / miraflow（JSON prompting 范式）。

---

## 7. 风格库样本

按可复用程度从高到低：

**A. willwulfken/MidJourney-Styles-and-Keywords-Reference**
- URL: https://github.com/willwulfken/MidJourney-Styles-and-Keywords-Reference
- 规模：MJ V3 + V4 各做了一套，每套约 400-1000 词条
- 组织：三主题（Just_The_Style / Landscape / Portrait）× 9 子页
- 价值：业界最被广泛引用的"分维度词库"，每个词带样图，可以直接抄进 yml

**B. wolfden/ComfyUi_PromptStylers (含 MileHighStyler)**
- URL: https://github.com/wolfden/ComfyUi_PromptStylers
- 规模：~2000+ JSON 模板
- 组织：按子节点拆维度（Subject / Lighting / Composition / Mood / Camera / Photographer / Misc / Environment / Negative…）
- 形式：每个模板是 `"{prompt}, in style of XXX, lit by YYY"` 的占位符模板

**C. fairy-root/Flux-Prompt-Generator (基于 Aitrepreneur 词库)**
- URL: https://github.com/fairy-root/Flux-Prompt-Generator
- 规模：基于 Aitrepreneur HF Space 的 ~50+ 个 JSON 词库
- 维度：art_styles / artists / mood / lighting / lens_type / camera_angle / shot_type / clothing / hair_style / background / composition / film_genre / character / occupation 等
- 价值：维度数量是行业最丰富的

**D. roblaughter/style-reference**
- URL: https://github.com/roblaughter/style-reference
- 规模：100+ 摄影风格
- 价值：摄影方向特别好用

**E. tiktomato/awesome-seedream-prompts**
- URL: https://github.com/tiktomato/awesome-seedream-prompts
- 规模：220 个三语 prompt
- 价值：中文 prompt 范本，对即梦/可灵的中文表达很有借鉴意义

**F. YouMind-OpenLab/awesome-nano-banana-pro-prompts**
- URL: https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts
- 规模：8000+
- 价值：Nano Banana 时代结构化 prompt 的最大数据集

---

## 8. 意外发现

1. **"prompt = 关键词列表"已是上一代心智模型**。两代之间分水岭是 T5/VLM 引入时代（Flux/SD3/NB Pro/MJ v6+/Z-Image）。新模型偏好完整英文句子，关键词流在新模型上会**降低**质量。当前 skill 的 `compose-final` 如果只做逗号拼接，对 Flux 2 / Nano Banana 是反优化的。

2. **"先 subject 后 style"是几乎所有官方文档的硬约束**，但当前 skill 的 slot 顺序是 subject → style → composition → lighting → mood → medium → lens → artist。`medium` 排在 `lighting` 之后是反业界惯例的——medium 是风格的近亲，应该和 style 紧贴。

3. **negative prompt 是 SD 派专属**。Flux 2 / DALL·E 3 / Nano Banana 都不支持。当前 skill 没有 negative slot 是合理的，但收敛时如果用户选了 SDXL，需要主动追加 negative；如果选 Flux 2，要主动告诉用户 negative 无效。

4. **Flux 2 / Nano Banana Pro 推荐 JSON 块用法**——这是行业方向的硬转向。当前 skill 完全没有 JSON 输出选项。

5. **MJ v7 推荐图片 URL 放 prompt 最前**。这意味着对 MJ v7 用户，需要先问"有参考图吗"。

6. **权重语法有 5 种不可互转的方言**（A1111 / Diffusers / NovelAI / InvokeAI / MJ `::`）。当前 skill 的 `compose-final.md` 如果只支持一种，就只能服务一种社区。

7. **质量收尾词在 SD 系仍然必要，在新模型必须删除**。"是否加 quality booster"是模型特性而不是 prompt 方法，应该在 `models.yml` 里标记。

8. **风格族当前定义的 6 大类漏了关键的「editorial / brutalism / glassmorphism / scrollytelling / bento」等近年流行的 web 派风格**——这些在用户做"网页头图、产品落地页背景"时非常常见。

9. **业界没有"Mood" slot 的统一词库**——大家都靠 LLM 现编。这反而验证了当前 skill 把 mood 放 LLM 来源是对的。

10. **artist_ref 是争议块**：Flux 2 官方文档明确说"避免使用艺术家名字"；MJ 仍然强支持；SDXL 看 LoRA 里训了哪些。这个 slot 应该在选模型后再决定是否启用。

---

## 9. 对当前 skill 的具体改进建议

### A. SKILL.md

1. **增加 `scene` 与 `action` 两个 slot**（建议 P1 级别）。理由：业界 6/8 大块都把这两块独立出来；Z-Image / Nano Banana / Flux 2 都把它们当核心。建议位置：插在 `subject_detail` 之后。
2. **改 slot 顺序为业界一致**：当前是 subject_type → subject_detail → style_family → style_specific → lighting → mood → composition → medium → lens → artist_ref；建议改为 subject_type → subject_detail → action → scene → style_family → style_specific → medium → lens → composition → lighting → color/mood → artist_ref → parameters/negative。
3. **新增 `output_format` 维度**：让用户选择"我要什么输出"——逗号分隔关键词 / 自然语言段 / JSON 块。这个选择**强依赖目标模型**。
4. **`compose-final.md` 必须按模型差异化输出**：
   - 选 SDXL → 关键词流 + quality boosters + negative prompt + `(word:1.2)` 权重
   - 选 Flux 2 / Nano Banana → 自然语言 30-80 词段，无 negative，无权重，无 quality booster
   - 选 MJ v7 → 英文短句 + 末尾 `--ar/--stylize`，可选前置 image URL
   - 选 即梦/可灵 → 中文长句
5. **新增 negative prompt 处理**：仅当目标模型支持（SDXL/Pony/Niji/Animagine）时才询问；从一个标准词库勾选 + 自定义。

### B. vocab/

1. **`vocab/style_family.yml`** 保留现有 6 类，新增：`editorial_web` / `brutalism` / `retro_futurism` / `cinematic_film`。给每个 style_family 加 `compatible_models` 字段。
2. **`vocab/style_specific.yml`** 大量补充。来源：willwulfken Just_The_Style/Mediums.md、willwulfken Landscape/Portrait Artists、wolfden ComfyUi_PromptStylers JSON、civitai 19832 Illustrious 艺术家清单。
3. **新增 `vocab/lighting.yml`**：标准词库（butterfly / Rembrandt / chiaroscuro / golden hour / blue hour / volumetric / rim / neon / overcast / studio softbox / split / loop / broad / short）。
4. **新增 `vocab/composition.yml`**：close-up / medium shot / long shot / wide shot / over-the-shoulder / Dutch angle / low angle / high angle / bird's eye / worm's eye / rule of thirds / centered / symmetrical / leading lines / negative space / bento / editorial-grid。
5. **新增 `vocab/lens.yml`**：focal length（14/24/35/50/85/135/200mm）+ 光圈（f/1.4 - f/16）+ 胶片（Kodak Portra 400 / Cinestill 800T / Fujifilm Pro 400H）+ 相机（Hasselblad / ARRI Alexa / Leica M11）。
6. **新增 `vocab/negative_prompt.yml`**：分类 negative 词库（解剖 / 画质 / 画框 / 文本痕迹 / 解构问题）+ embedding 名（EasyNegative / BadDream）。

### C. models.yml

1. **每个模型新增字段**：
   - `prompt_form`: `tag` | `natural` | `hybrid`
   - `negative_supported`: true/false
   - `weight_syntax`: `a1111` | `novelai` | `none` | `mj_double_colon`
   - `params_in_prompt`: list of `--xxx` 或 `null`
   - `quality_boosters_helpful`: true（SDXL/Pony/Illustrious）/ false（Flux 2/NB Pro/Z-Image）
   - `max_prompt_words`: 建议长度上限
2. **新增模型**：MJ v7、Niji v6（已有）、Flux 2 Pro、Flux 2 Klein、Nano Banana Pro、Z-Image Turbo、SD 3.5 Large。
3. **slot_to_features 加权规则补充**：
   - `output_format_json: {long_prompt: 2, consistency: 2}`
   - `negative_prompt_required: {sdxl_lora: +5, niji_v6: +3, flux_pro: -5, jimeng_3: -2}`
   - `image_reference_present: {midjourney_v6: +3, flux_dev: +2}`

### D. prompts/*.md

1. **`prompts/ask-options.md`**：增加一个 hint，要求 LLM 在生成 lighting / composition / lens 选项时**优先用业界标准命名**（butterfly / Rembrandt / 35mm f/1.4 etc.），而不是模糊形容词。
2. **`prompts/compose-final.md`**：必须接收 `target_model` 参数，按 §A.4 的差异化逻辑分支。建议拆成 4 个子模板：`compose-tag-flow.md`（SDXL/Pony/Niji）、`compose-natural.md`（Flux/NB Pro/Z-Image/MJ）、`compose-json.md`（Flux 2/NB Pro 复杂场景）、`compose-zh.md`（即梦/可灵）。
3. **`prompts/fill-empty.md`**：补全空 slot 时必须感知 target_model——例如对 Flux 2 不要补 quality booster；对 SDXL 必须补 negative prompt。

### E. 新增建议

1. 加一个 `vocab/quality_boosters.yml`，明确标注每个词在哪些模型有效、在哪些模型有害——这是当前业界缺失的"可计算的弃用名单"。
2. 加一个 `vocab/compatibility_matrix.yml`，把 §5 的权重语法对照表落到 yml 里。
3. 新增 `parameters` slot（位置在最末），按 target_model 决定提供 `--ar/--stylize/--chaos` 还是 `aspect_ratio/cfg/steps/sampler`。

---

## 引用

### 仓库

- https://github.com/willwulfken/MidJourney-Styles-and-Keywords-Reference
- https://github.com/willwulfken/MidJourney-Styles-and-Keywords-Reference/blob/main/Pages/Style_Pages.md
- https://github.com/willwulfken/MidJourney-Styles-and-Keywords-Reference/blob/main/Pages/MJ_V4/Style_Pages/Just_The_Style/Artists.md
- https://github.com/willwulfken/MidJourney-Styles-and-Keywords-Reference/blob/main/Pages/MJ_V3/Style_Pages/Just_The_Style/Lighting.md
- https://github.com/willwulfken/MidJourney-Styles-and-Keywords-Reference/blob/main/Pages/MJ_V3/Style_Pages/Just_The_Style/Camera.md
- https://github.com/AINativeLab/awesome-flux-ai
- https://github.com/Eris2025/awesome-flux
- https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts
- https://github.com/devanshug2307/Awesome-AI-Image-Prompts
- https://github.com/devanshug2307/Awesome-Nano-Banana-Prompts
- https://github.com/tiktomato/awesome-seedream-prompts
- https://github.com/lucianosb/awesome-comfyui
- https://github.com/liusida/top-100-comfyui
- https://github.com/FurkanGozukara/Stable-Diffusion
- https://github.com/FurkanGozukara/Stable-Diffusion/blob/main/Amazing-Prompts-List-For-Stable-Diffusion.md
- https://github.com/roblaughter/style-reference
- https://github.com/wolfden/ComfyUi_PromptStylers
- https://github.com/mikhail-bot/stable-diffusion-negative-prompts
- https://github.com/fairy-root/Flux-Prompt-Generator
- https://github.com/dfghsdh/ComfyUI_FluxPromptGen
- https://github.com/PaulGG-Code/Midjourney-Cheat-Sheet
- https://github.com/3ee-Games/prompts
- https://github.com/PR0CK0/StableDiffusionEndToEndGuide
- https://github.com/doanbactam/awesome-stable-diffusion
- https://github.com/yuyan124/awesome-stable-diffusion-prompts
- https://github.com/anonytu/stable-diffusion-prompts
- https://github.com/Dalabad/stable-diffusion-prompt-templates
- https://github.com/6DammK9/nai-anime-pure-negative-prompt
- https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/features
- https://github.com/huggingface/diffusers/blob/main/docs/source/en/using-diffusers/weighted_prompts.md

### 官方/权威文档

- https://docs.midjourney.com/docs/parameter-list
- https://docs.bfl.ai/guides/prompting_unified_building
- https://docs.bfl.ai/guides/prompting_summary
- https://docs.bfl.ai/guides/prompting_unified_reference
- https://docs.bfl.ai/guides/prompting_unified_style
- https://docs.bfl.ai/guides/prompting_guide_flux2
- https://docs.us.bfl.ai/guides/prompting_unified_basics
- https://docs.novelai.net/en/image/strengthening-weakening
- https://stability-ai.squarespace.com/learning-hub/stable-diffusion-3-5-prompt-guide

### 第三方指南（用于交叉验证）

- https://stable-diffusion-art.com/prompt-guide/
- https://civitai.com/articles/67/prompting-in-stable-diffusion
- https://civitai.com/articles/19832/the-ultimate-illustrious-xl-prompting-guidebook-contain-artists-list
- https://civitai.com/articles/23015/z-image-studio
- https://civitai.com/articles/2517/stable-diffusion-prompt-ultimate-beginners-guide-october-2023
- https://www.tensor.art/articles/816872603533949146
- https://genai.stackexchange.com/a/2/1103
- https://aituts.com/novelai-anime-prompt-techniques/
- https://fal.ai/learn/devs/z-image-turbo-prompt-guide
- https://fal.ai/learn/devs/flux-2-klein-prompt-guide
- https://fal.ai/learn/devs/flux-2-prompt-guide
- https://fal.ai/learn/devs/flux-2-max-prompt-guide
- https://fal.ai/learn/devs/flux-2-turbo-prompt-guide
- https://www.aitooldiscovery.com/guides/midjourney-prompts
- https://blog.starmorph.com/blog/midjourney-AI-tutorial-for-beginners
- https://godofprompt.ai/blog/midjourney-prompt-formula-a-quick-guide/
- https://midjourneysref.com/guide/the-best-midjourney-cinematic-prompts-templates-shot-grammar-and-a-field-tested-playbook-1758709017020
- https://midjourneysref.com/guide/Midjourney-Parameter-list-and-Examples-A-Comprehensive-Cheat-Sheet
- https://www.atlabs.ai/blog/nano-banana-pro-json-prompting-guide-master-structured-ai-image-generation
- https://www.godofprompt.ai/blog/write-json-prompts-for-gemini-nano-banana
- https://miraflow.ai/blog/nano-banana-json-prompting-2026
- https://nanobanana.io/prompt-guide
- https://comfyai.run/documentation/FluxPromptGenerator
- https://comfyai.run/documentation/SDXLPromptStylerbySubject
- https://www.runcomfy.com/comfyui-nodes/ComfyUi_PromptStylers
- https://comfy.icu/extension/wolfden__ComfyUi_PromptStylers
- https://comfy.icu/extension/fairy-root__Flux-Prompt-Generator
- https://vocal.media/art/your-sdxl-prompts-are-broken-here-is-how-to-fix-them-for-z-image
- https://blog.picassoia.com/stop-writing-ai-prompts-like-its-2023
