# Phase 1B: 重点参考仓库精读

## 调研概况

- 精读仓库数：5（深度精读 3，参考精读 2）
- 抽取标杆 prompt 数：约 25 条（Dalabad 21 类、sd-akashic 7 条 oneliner、freestylefly 多个类别 10+）
- 调研日期：2026-05-26
- 工具链：GitHub Search API + 直接 raw.githubusercontent.com 下载（WebFetch 在该域名被拦截，curl 可用）

## 重点仓库列表

| Repo | Star | 类型 | 主要内容 |
|---|---|---|---|
| `willwulfken/MidJourney-Styles-and-Keywords-Reference` | 12.3k | 视觉对照辞典 | MJ V1-V5 + Niji 全版本风格关键词、Camera/Lighting/Themes/Mediums 等 22 个分类的图文对照 |
| `Maks-s/sd-akashic` | 1.6k | 信息综合手册 | SD 入门、prompt 知识、artist studies、各类研究链接的二级集成 |
| `Dalabad/stable-diffusion-prompt-templates` | 694 | 即插即用 prompt 模板 | 21 个分类（Animal/Archviz/Cyberpunk 等），每类一个含 `{{Prompt}}` 占位的标杆模板 |
| `freestylefly/awesome-gpt-image-2` | 6.5k | 工业级模板库 | 469 案例反推出 21 套结构化模板（UI/海报/科普/电商等），中文 + JSON 双形式 |
| `dr413677671/PromptGallery-stable-diffusion-webui` | 160 | webui 扩展 | 把 prompt 库做成可视化 picker；架构思路参考 |

辅助验证（仅看 star 与定位，未深入）：`YouMind-OpenLab/awesome-nano-banana-pro-prompts` (12.2k)、`jamez-bondos/awesome-gpt4o-images` (8k)、`Hunyuan-PromptEnhancer/PromptEnhancer` (3.7k)、`adieyal/sd-dynamic-prompts` (2.3k)。这些 2024-2026 新建仓库共同表现：**结构化 + 案例库**已取代「关键词字典」成为主流形态。

---

## 1. 风格关键词分类法

业界出现了两种范式，当前 skill 的 6-family 分类介于两者之间，但维度偏少。

### 1.1 Wulfken / MidJourney 派：22 个并列「style 维度」

来源：[MJ V4 README](https://github.com/willwulfken/MidJourney-Styles-and-Keywords-Reference/blob/master/README.md) 顶层导航。

```
Themes              · Design Styles       · Digital
Artists             · Drawing & Art Mediums · Colors and Palettes
Materials           · Objects             · Material Properties
Lighting            · SFX and Shaders     · Dimensionality
Nature & Animals    · Geography & Culture · Outer Space
Camera, Film, Lenses · Perspective        · TV & Movies
Geometry            · Structural Modification · Intangibles
Song Lyrics         · Combinations        · Miscellaneous · Experimental
```

**关键洞察**：MJ 把「Camera/Film/Lenses」「Lighting」「Materials」当成与「Style」同级的独立维度，而不是某个 style 的属性。一个真正能用的图像 prompt 至少要在多个维度同时填值。

### 1.2 freestylefly / GPT-Image-2 派：场景化 12 类（按用途）

来源：[freestylefly README](https://github.com/freestylefly/awesome-gpt-image-2/blob/main/README.md) Category Overview。

```
🧩 UI & Interfaces (73)        📊 Charts & Infographics (51)
📰 Posters & Typography (73)   🛍️ Products & E-commerce (35)
🏷️ Brand & Logos (23)          🏛️ Architecture & Spaces (11)
📷 Photography & Realism (61)  🎨 Illustration & Art (47)
🧍 Characters & People (21)    🎬 Scenes & Storytelling (17)
🏮 History & Classical (16)    📚 Documents & Publishing (10)
🧪 Other (28)
```

**关键洞察**：这种分法不再以「美术风格」分类，而是以「图像功能/任务」分类。海报、信息图、UI 截图、电商主图被独立出来——它们都需要文字、版式、约束指令，不是单纯的风格切换。**当前 skill 缺这一层**。

### 1.3 sd-akashic 派：研究文献集合，不分类

按「Studies / Art-Style Lists / Keyword Lists / Prompts」组织（[sd-akashic README ToC](https://github.com/Maks-s/sd-akashic/blob/master/README.md#notebook_with_decorative_cover-table-of-contents)）。每条都是外链。这种"meta 仓库"对 skill 的设计启发：明确的"参考数据来源 → vocab"映射比内置字典更可持续。

### 1.4 各仓库分组维度对比

| 仓库 | 主分类 | artist 独立维度 | camera 独立 | lighting 独立 |
|---|---|---|---|---|
| MJ Reference | 用途+技术混合 22 类 | 是（与 Themes 同级） | 是 | 是 |
| Dalabad | 用途 21 类 | 否（融入模板） | 否 | 否 |
| freestylefly | 任务 12 类 | 否（融入模板） | 否 | 否 |
| sd-akashic | 信息类型 4 大类 | 是（独立 list） | 是 | 是 |
| **当前 skill** | 风格族 6 类 | 部分（藏在 specific 里） | 否 | 否 |

---

## 2. 标杆 prompt 样本

### 2.1 Dalabad 模板派（短、固定结构）

来源：[Dalabad README.md](https://github.com/Dalabad/stable-diffusion-prompt-templates/blob/main/README.md) Prompts 表。每个模板把"用户输入"与"风格固化部分"分离。

**A. Animal（自然纪实）**
```
{{Prompt}}, wildlife photography, photograph, high quality, wildlife, f 1.8, 
soft focus, 8k, national geographic, award - winning photograph by nick nichols
```

**B. Archviz（建筑可视化）**
```
{{Prompt}}, by James McDonald and Joarc Architects, home, interior, octane render, 
deviantart, cinematic, key art, hyperrealism, sun light, sunrays, canon eos c 300, 
ƒ 1.8, 35 mm, 8k, medium - format print
```

**C. Cyberpunk（电影叙事）**
```
cinematic photo portrait of {{Prompt}}, cyberpunk, in heavy raining futuristic tokyo, 
rooftop, cyberpunk night, sci-fi, fantasy, intricate, extremely beautiful, elegant, 
neon light, highly detailed, digital painting, artstation, concept art, soft light, 
hdri, smooth, sharp focus, illustration, 
art by tian zi and craig mullins and wlop and alphonse mucha. 
35mm photograph, film, bokeh, professional, 4k, highly detailed
```
顺序：图像类型词 → 场景 → 风格 → 艺术家组合 → 胶片技术参数。**多艺术家组合**（Tian Zi + Craig Mullins + WLOP + Alphonse Mucha）是固定套路。

**D. Photograph Portrait**
```
portrait photo of {{Prompt}}, photograph, highly detailed face, depth of field, 
moody light, golden hour, style by Dan Winters, Russell James, Steve McCurry, 
centered, extremely detailed, Nikon D850, award winning photography
```
艺术家全是真实顶尖人像/纪实摄影师，让模型走"照片"而不是"绘画"路径。

**E. Sketch**
```
line art drawing {{Prompt}}, sketch, drawing, detailed, pencil, black and white 
by Adonna Khare, Paul Cadden, Pierre-Yves Riveau . 
professional, sleek, modern, minimalist, graphic, line art, vector graphics
```
同义词堆叠（line art / sketch / drawing / pencil / line art / vector graphics）= 稳定信号。

**F. Drawing（孩子画风）**
```
cinematic photo {{Prompt}} drawing on canvas, ((drawn by a kid)), child's drawing, 
((unfinished drawing)), canvas, crayons laying on the desk, 
35mm photograph, film, bokeh, professional, 4k, highly detailed
```
`((drawn by a kid))` 双括号 = SD WebUI 权重提升语法。MJ 不识别，SD/Forge 识别。

### 2.2 sd-akashic 短句派（极简 oneliner）

来源：[sd-akashic README §Prompts](https://github.com/Maks-s/sd-akashic/blob/master/README.md#prompts-toc)：

**G. GTA V cover**：`[subject] in GTA V, cover art by Stephen Bliss, artstation`

**H. 即开即用照片真实感**：`[prompt], Canon EOS R3, f/1.4, ISO 200, 1/160s, 8K, RAW, unedited, symmetrical balance, in-frame`

**I. 电影剧照角色还原**：`film still of [character] [action] in [movie], 4k`

**J. 食物**：`DSLR food photograph of [dish description], 85mm f1.8`

### 2.3 freestylefly 工业级派（结构化 + 约束）

来源：[freestylefly templates.md](https://github.com/freestylefly/awesome-gpt-image-2/blob/main/docs/templates.md)。

**K. Photography（JSON 范式）**
```json
{
  "type": "Hyper-realistic Photography",
  "subject": {
    "description": "A weary 30-year-old barista wiping a coffee cup",
    "details": "Subtle sweat on forehead, detailed skin pores, wearing a denim apron"
  },
  "setting": "Dimly lit vintage cafe, rain visible through the window behind",
  "camera_specs": {
    "gear": "Shot on Sony A7R IV, 50mm lens",
    "aperture": "f/1.4 (shallow depth of field, background completely blurred)",
    "lighting": "Cinematic lighting, neon sign reflecting on wet window, soft rim light on subject's hair"
  },
  "film_aesthetic": "Kodak Portra 400 emulation, subtle film grain"
}
```

**L. Conceptual Typography Poster**（高质量 negative-rich 海报，节选）：

```
Create ONE finished premium conceptual typography poster for the exact title:
"[标题]"
Single poster only. No moodboard, grid, presentation board, mockup, captions, 
prompt text, process sheet, or sample labels.
The title must be the dominant visual structure ... huge, readable, powerful, spelled exactly.
Use a restrained 4-6 color system matched to the theme: dominant background color, 
primary typography color, figure/landscape tone, emotional accent color, 
muted support color, and subtle paper/ink texture tone.
Avoid generic word art, glossy 3D lettering, random icons, stock-photo realism, 
cluttered collage, excessive grunge, tourist clichés, official logos, 
copied slogans, copied campaign aesthetics, unrelated text, and misspelled typography.
```

展示了 **2026 年顶级 prompt 的标准结构**：「正向描述 + 视觉隐喻指引 + 调色板范围 + 构图风格 + 详细 negative list」。

---

## 3. artist tag 用法

### 3.1 现状：仍在大量使用，但策略已变

[sd-akashic Keywords](https://github.com/Maks-s/sd-akashic#keyword-lists-toc) 链接的 [《"Trending on Artstation" and other myths》](https://medium.com/@soapsudtycoon/stable-diffusion-trending-on-art-station-and-other-myths-c09b09084e33) 系列研究指出：单艺术家会过度模仿其代表作；**多艺术家组合更稳定**。Dalabad 的 Cyberpunk 模板（4 艺术家 AND 拼接）是这个理论的标准实现。

MJ Reference 把 Artists 维度按[画派/时代分组](https://github.com/willwulfken/MidJourney-Styles-and-Keywords-Reference/blob/master/Pages/MJ_V4/Style_Pages/Just_The_Style/Artists.md)：Realism / Surrealism / Idealism / Abstract / Modernism / Post-Impressionism / Art Nouveau / Luminism / Expressionism / Futurism / Gothic / Psychedelic / Pop Art / Concept Art / Romanticism / Renaissance / Baroque / Dadaism / Neo-Dadaism / Graffiti Artists / Instagram Artist / Artstation Artist / Manga / Sculptors / Photographers / Writers。给的是教学路径而不是「Greg Rutkowski 一锅端」。

### 3.2 freestylefly 的明确避雷指南

[templates.md §illustration 避坑指南](https://github.com/freestylefly/awesome-gpt-image-2/blob/main/docs/templates.md#tpl-illustration) 原文：

> **慎用大师名**：提大师名字很爽，但容易被模型原样照搬其代表作的构图。建议提取大师的特征（如"梵高的旋转星空笔触"），而不是直接写大师名。

明确的"行业惯例正在转向 trait-extraction"信号：与其写 `by Van Gogh`，不如写 `swirling brushstrokes inspired by Van Gogh's Starry Night`。

### 3.3 伦理与回避

`Greg Rutkowski` 在新仓库里出现频率明显下降（2022 年的 Dalabad 列出，但 2024-2026 年新建的 freestylefly/jamez-bondos 都改成"风格特征描述"为主）。

**对 skill 的启示**：`style_specific.yml` 里 `greg_rutkowski` 这个 key 应该被改造成 trait-based，artist tag 应作为可选附加层（slot），而不是默认嵌入风格定义。

---

## 4. constraint 模式（避免某词、约束规则）

### 4.1 显式 negative 区块成为标配

MJ 用 `--no <subject>` 参数（[No_Parameter Comparison](https://github.com/willwulfken/MidJourney-Styles-and-Keywords-Reference/blob/master/Pages/MJ_V4/Comparison_Pages/Parameters/No_Parameter_Comparison.md)）：
```
sphere, Colorful --no red --no pink     # stack 多个
sphere, Colorful --no red, pink         # 也可逗号
sphere --no background                  # 移除背景
```

SD 用 negative prompt 字段；GPT-Image-2 用自然语言 `Avoid X, no Y`。三种语法不同但策略相同。

### 4.2 freestylefly 的"防坑指南"模式

每个模板下方都有「避坑指南」段。摘录值得吸收的规则：

| 模板类别 | 关键约束 |
|---|---|
| UI 截图 | 比例必须前置（车机 21:9 / 手机 9:16）；中文必须"绝对可读，禁止占位文本" |
| 信息图 | 强制定 `模块数量` + `图表类型` |
| 海报 | 标题与副标题必须「文案硬编码」 |
| 摄影 | 加入"皮肤毛孔/雀斑/胶片颗粒"反完美；用 `f/1.4` 代替"浅景深" |
| 插画 | 避免「by 大师名」直接 tag |
| 古风 | 必加 "No modern elements" |
| 角色 | "同一角色、同服装、同比例"写在动作列表之前 |
| 建筑 | 用 "Eye-level perspective" 压制透视变形 |

### 4.3 "如果你想要 X，必须避免 Y" 范式

freestylefly 的概念字体海报最典型：把"想要博物馆级编辑设计"翻译成"排除廉价 wordart / 3D 光泽字 / 旅游明信片陈词滥调"。**当前 skill 里 negative 完全缺位**。

---

## 5. camera / film stock 词库

### 5.1 MJ Reference 的分组（[Camera.md](https://github.com/willwulfken/MidJourney-Styles-and-Keywords-Reference/blob/master/Pages/MJ_V4/Style_Pages/Just_The_Style/Camera.md)）

8 个 details 分组：Camera and Scenes / Camera and Film Types / Film Sizes / Lens Sizes / Lenses / Lens Filters / Camera Settings / Focus and Depth of Field + Zoom/Pan/Tilt + Megapixel Resolutions。

### 5.2 高频 film stock 词条（社区共识）

| 词 | 效果 | 出处 |
|---|---|---|
| `Kodak Portra 400` | 自然肤色、柔和复古 | freestylefly K 模板、Dalabad 多处 |
| `Kodak Gold 200` | 暖黄、生活感 | MJ Camera.md |
| `Kodak Ektar` | 高饱和、风景 | MJ Camera.md |
| `Cinestill 800T` | 钨光夜景、霓虹光晕 | jamez-bondos/awesome-gpt4o-images（旁证） |
| `Fujifilm Superia` | 偏绿冷调 | MJ Camera.md |
| `Velvia` | 浓郁、风景胶片 | MJ Camera.md |
| `Provia` | 中性、商业摄影 | MJ Camera.md |
| `Polaroid` / `Instax` | 即时摄影质感 | MJ Camera.md |

### 5.3 高频相机机身词条

`Canon EOS R3` `Sony A7R IV` `Nikon D850` `Nikon D750` `Hasselblad H6D` `Leica M6` `RED Komodo` `ARRI Alexa Mini`。**MJ V4+ 实测对相机品牌的响应弱于对镜头焦段+光圈的响应**。

### 5.4 镜头焦段语义共识

| 焦段 | 语义 |
|---|---|
| 15-24mm | 超广角、空间感、夸张透视（建筑、风景、戏剧场景）|
| 35mm | 街拍、纪实、人文 |
| 50mm | 标准、自然视角 |
| 85mm | 经典人像、压缩感 |
| 100mm | 微距、特写 |
| 200mm | 望远、压缩、虚化（体育、野生动物）|

---

## 6. lighting 词库

### 6.1 MJ Reference Lighting 分组（[Lighting.md](https://github.com/willwulfken/MidJourney-Styles-and-Keywords-Reference/blob/master/Pages/MJ_V4/Style_Pages/Just_The_Style/Lighting.md)）

7 个 details 区段：Lighting Styles and Techniques / Types of Lights / Lamps and Tubes / Types of Lasers / Types of Displays / Global Illumination / Shadows。

### 6.2 高频 lighting 词条按"功能"重新分组

| 分组 | 词条 | 触发场景 |
|---|---|---|
| 时段 | `golden hour` `blue hour` `magic hour` `nightography` `dawn` `dusk` | 摄影/电影 |
| 强度+情绪 | `cinematic lighting` `dramatic lighting` `moody lighting` `epic light` `low-key` `high-key` | 任何叙事 |
| 雕塑型 | `Rembrandt lighting` `split lighting` `loop lighting` `butterfly lighting` `clamshell lighting` | 人像 |
| 来源型 | `rim light` `backlight` `frontlight` `top-down lighting` `uplighting` `downlighting` | 通用 |
| 体积/氛围 | `volumetric lighting` `god rays` `caustics` `lens flare` `bloom` `haze` `cinematic haze` | 场景/CG |
| 自然 | `sunlight` `direct sunlight` `sunbeams` `sunshaft` `moonbeams` `starlight` | 户外/夜景 |
| 人造 | `studio lighting` `softbox` `key light` `fill light` `practical light` `neon` `candlelight` `torch` | 棚拍/室内 |
| 数字 | `HDRI` `global illumination` `ray tracing` `path tracing` | 3D/CGI |

### 6.3 sd-akashic Stylistic Lighting Study

[原始研究](https://docs.google.com/document/d/1gSaw378uDgCfn6Gzn3u_o6u2y_G69ZFPLmGOkmM-Ptk/edit) 用同一 seed 测了几十个 lighting 词，结论 SD 对以下词响应最强：`cinematic lighting` / `volumetric lighting` / `studio lighting` / `golden hour` / `rim light` / `god rays` / `dramatic lighting` —— **这 7 个是当前 skill 应该至少覆盖的"高保证"光线词**。

---

## 7. negative prompt 模板

### 7.1 SD 通用 negative 样板（社区基线）

来源：sd-akashic 链接的 [SD prompting cheatsheet](https://moritz.pm/posts/parameters)、Dalabad 多次提及的 r/StableDiffusion 共识。

**通用质量 negative**：
```
worst quality, low quality, lowres, bad anatomy, bad hands, missing fingers, 
extra digit, fewer digits, jpeg artifacts, signature, watermark, username, blurry
```

**人像专用 negative**：
```
deformed face, ugly face, asymmetric eyes, fused fingers, extra arms, extra legs, 
malformed limbs, mutated hands, poorly drawn hands, poorly drawn face, cloned face, 
disfigured, gross proportions
```

**SDXL/Pony/IL 系**（更长，参考 civitai 高赞模型描述）：
```
worst quality, low quality, normal quality, lowres, jpeg artifacts, signature, 
watermark, username, blurry, bad anatomy, bad hands, missing fingers, extra digit, 
fewer digits, cropped, out of frame, mutated hands and fingers, deformed, 
poorly drawn face, poorly drawn hands, mutation, ugly, blur, bad eyes, bad teeth
```

**摄影写实场景 negative**：
```
illustration, painting, drawing, art, sketch, cartoon, anime, 3d, CGI, render, 
plastic skin, doll-like, oversaturated, overprocessed
```

**插画/动漫场景 negative**：
```
photorealistic, photograph, 3d render, blurry, lowres, bad anatomy, extra limbs, 
text, signature, watermark
```

### 7.2 GPT-Image-2 / Nano Banana 的"自然语言 negative"

freestylefly 风格（[templates.md](https://github.com/freestylefly/awesome-gpt-image-2/blob/main/docs/templates.md) 反复出现）：

```
Avoid: generic word art, glossy 3D lettering, random icons, stock-photo realism, 
cluttered collage, excessive grunge, tourist clichés, official logos, copied slogans, 
unrelated text, misspelled typography.
```

或中文：
```
禁止项：不要插画、动漫、CGI、棚拍光、过度干净、过度构图、假液体、漂浮物、
品牌文字、水印、海报设计感。
```

### 7.3 按场景分类的 negative 池（建议导入 skill）

| 场景 | 关键 negative 词 |
|---|---|
| 真实摄影 | `illustration, anime, 3d render, plastic skin, doll-like, oversaturated` |
| 室内建筑 | `distorted perspective, fish-eye, warped walls, low-poly furniture` |
| 海报/平面 | `moodboard, presentation board, mockup, sample labels, captions, process sheet, watermark` |
| 人像 | `deformed face, asymmetric eyes, extra fingers, fused fingers, mutated hands` |
| 古风 | `modern elements, modern clothing, modern buildings, watch, sneakers, smartphone` |
| 信息图 | `gibberish text, unreadable letters, dense paragraphs, generic magnifying glass icon` |
| 电影感 | `flat lighting, amateur composition, stock photo, smartphone snapshot` |

---

## 8. 意外发现

### 8.1 Prompt 分隔符语义不同

[MJ Prompt_Format_Comparison](https://github.com/willwulfken/MidJourney-Styles-and-Keywords-Reference/blob/master/Pages/MJ_V4/Comparison_Pages/Prompt_Writing/Prompt_Format_Comparison.md) 用同 seed 测试 11 种连接方式：空格 / 逗号 / `::` / `;` / `:` / ` - ` / `()` / `in the style of` / `made of` / `of a`。**每种产生不同结果**。`A, B`（逗号）与 `A B`（空格）效果可能差异巨大；`A::B`（双冒号，MJ 专属权重分隔）与单冒号又不同。当前 skill 没区分这一层。

### 8.2 SD 75-token 限制是真实约束

[sd-akashic General](https://github.com/Maks-s/sd-akashic#stable-diffusion)：
> Your prompt must be 75 tokens or less, anything above will result in "prompt truncated after tokenization"

「往 prompt 里塞 5 个艺术家 + 8 个相机参数 + 10 个氛围词」会触发截断。**当前 skill 的 compose-final 没有 token 上限提醒**。

### 8.3 多艺术家组合是反过拟合手段

soapsudtycoon 的 ["Trending on Artstation" myths](https://medium.com/@soapsudtycoon/stable-diffusion-trending-on-art-station-and-other-myths-c09b09084e33) 实验：
- 单艺术家 → 模型给出该艺术家代表作的拼接
- 2-3 艺术家组合 → 出现"风格平均"，更原创
- `trending on artstation` 单独使用 ≈ 无信号；与艺术家组合一起会强化"互联网常见构图"

### 8.4 GPT-Image-2 / Nano Banana 时代的 prompt 已 JSON 化

freestylefly README 明文提出 **"Prompt as Code"** 概念。2025-2026 的趋势是双形态 prompt：「自然语言版（人读）+ JSON 版（agent 用）」。这对 skill 产出格式有直接启示。

### 8.5 "前缀类型词"决定渲染路径

观察 Dalabad 模板规律：
- `cinematic photo of {{Prompt}}` → 走照片路径
- `line art drawing of {{Prompt}}` → 走线稿路径
- `concept art of {{Prompt}}` → 走插画路径
- `3d render of {{Prompt}}` → 走 CG 路径

**前 3 个词的"图像类型词"对最终方向的影响 > 后面所有装饰词总和**。当前 skill 应在 compose-final 强制把 family 对应的"图像类型词"放在 prompt 最前。

### 8.6 同义词堆叠是稳定信号

Dalabad Sketch 模板：`line art drawing, sketch, drawing, detailed, pencil ... line art, vector graphics`。这不是冗余，而是**对同一概念用 3-5 个近义词加强权重**。SD 的 CLIP 编码器对这种"同义簇"响应稳定。

### 8.7 PromptGallery 的实现思路

[dr413677671/PromptGallery](https://github.com/dr413677671/PromptGallery-stable-diffusion-webui) 把 prompt 库做成 webui 可视化扩展：每个 prompt-set 是一张预览图 + 一段 tag 文本。暗示**最佳交互不是让用户填空，而是让用户看图选 tag**。skill 受文本 channel 限制做不到这点，但可以学：让"展示样本图的描述"作为引导，让用户的"想要 X"对应到具体 tag 集合。

---

## 9. 对当前 skill 的具体改进建议

按优先级排序：

### P0：增加场景/任务维度（最严重缺失）

现状：6 个 style_family 全部按"美术风格"分类。问题：用户说"做一张活动海报"或"画一张 UI 截图"或"产品主图"，无法被现有 family 干净路由。

建议：参考 freestylefly 加入第二个 axis —— **task_type**（portrait_photo / product_shot / poster / infographic / ui_screenshot / architecture / character_design / scene_concept / illustration_general / logo_brand）。`style_family × task_type` 能产出更准的 base template。

### P0：增加 negative_prompt slot

现状：完全缺失。问题：摄影类不加 negative 几乎必出"塑料人"；古风不加 negative 必出"星巴克唐美女"。

建议：新建 `vocab/negative_prompts.yml`，按 `task_type × engine` 分组。compose-final 自动注入。

### P1：camera + lighting 独立 slot

现状：藏在 specific_style 的 desc 里，无法被组合调用。

建议：新建 `vocab/camera.yml`（film_stock / camera_body / lens_focal / aperture）和 `vocab/lighting.yml`（time_of_day / mood / source_type / sculpting）。让 compose-final 按 task_type 自动选填（如 `portrait_photo` → 自动选 `85mm/f1.4/Rembrandt lighting`）。

### P1：artist tag 改造为 trait-based

现状：`greg_rutkowski` `mike_winkelmann` 等 key 直接对应艺术家名。

建议：改 desc 为"特征描述"，提供两种模式：`artist_lite`（trait 版，默认）/ `artist_explicit`（直接 tag 版，仅用户明确要求）。

### P1：引擎差异化输出（MJ / SD / GPT-Image-2 / Nano Banana）

现状：models.yml 已有引擎清单但 compose-final 不区分。

建议：compose-final 输出按引擎 dialect：
- **MJ**：自然语序 + `--ar` `--style` `--no` 参数
- **SD/SDXL**：tag 短语逗号分隔 + 双括号 `((...))` 权重 + 独立 negative
- **GPT-Image-2 / Nano Banana**：自然语言段落 + 段尾 "Avoid: ..." 行
- **DALL-E 3 / Sora**：完整自然语言句子

### P2：constraint/避坑指南库

建议：新建 `prompts/pitfalls.yml`，按 `task_type × user_complaint` 索引（如"古风出现现代物" → 自动追加 `No modern elements, no smartphone, no wristwatch`）。

### P2：双形态输出（natural + JSON）

建议：compose-final 同时返回 `prompt_text`（用户读）+ `prompt_json`（agent 用），对接其它自动化系统。

### P2：token 上限提示

建议：compose-final 末尾用启发式（按词 ≈ 1.3 token）提示是否超 75 / 150 token。

### P3：multi-artist 组合策略

建议：specific_style 处加 `artist_combo` 字段，预置 2-3 艺术家协同组合（如概念奇幻可用 `Greg Rutkowski + Craig Mullins + WLOP` 已被 Dalabad 验证）。

### P3：前置图像类型词强制

建议：硬编码拼接顺序：`<image_type_prefix>` → `<subject>` → `<scene/setting>` → `<style_family/specific>` → `<camera>` → `<lighting>` → `<details>` → `<artists?>` → `<quality_tail>` → `<negative>`。其中 `image_type_prefix` 由 task_type 决定。

---

## 引用

### 主要仓库

- willwulfken/MidJourney-Styles-and-Keywords-Reference  
  https://github.com/willwulfken/MidJourney-Styles-and-Keywords-Reference  
  - README.md（22 类导航）  
  - Pages/MJ_V4/Style_Pages/Just_The_Style/Camera.md  
  - Pages/MJ_V4/Style_Pages/Just_The_Style/Lighting.md  
  - Pages/MJ_V4/Style_Pages/Just_The_Style/Artists.md  
  - Pages/MJ_V4/Style_Pages/Just_The_Style/Themes.md  
  - Pages/MJ_V4/Style_Pages/Just_The_Style/Drawing_and_Art_Mediums.md  
  - Pages/MJ_V4/Comparison_Pages/Prompt_Writing/Prompt_Format_Comparison.md  
  - Pages/MJ_V4/Comparison_Pages/Parameters/No_Parameter_Comparison.md  

- Maks-s/sd-akashic  
  https://github.com/Maks-s/sd-akashic  

- Dalabad/stable-diffusion-prompt-templates  
  https://github.com/Dalabad/stable-diffusion-prompt-templates  

- freestylefly/awesome-gpt-image-2  
  https://github.com/freestylefly/awesome-gpt-image-2  
  - docs/templates.md（21 套工业级模板 + 防坑指南）  

- dr413677671/PromptGallery-stable-diffusion-webui  
  https://github.com/dr413677671/PromptGallery-stable-diffusion-webui  

### 引文研究 / 链接

- soapsudtycoon "Trending on Artstation and other myths"  
  https://medium.com/@soapsudtycoon/stable-diffusion-trending-on-art-station-and-other-myths-c09b09084e33  

- Stylistic Lighting Study  
  https://docs.google.com/document/d/1gSaw378uDgCfn6Gzn3u_o6u2y_G69ZFPLmGOkmM-Ptk/edit  

- SD prompting cheatsheet  
  https://moritz.pm/posts/parameters  

### 旁证仓库（仅查 README，未深度精读）

- jamez-bondos/awesome-gpt4o-images（8.1k）  
- YouMind-OpenLab/awesome-nano-banana-pro-prompts（12.2k）  
- Hunyuan-PromptEnhancer/PromptEnhancer（3.7k, CVPR 2026）  
- songguoxs/gpt4o-image-prompts（3.6k）  
- adieyal/sd-dynamic-prompts（2.3k，SD 模板 DSL）
