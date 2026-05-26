# Phase 1D 补充: OpenAI GPT-Image 系列

> 补充 1d-model-official-docs.md, 专门覆盖 OpenAI 在 2025-2026 推出的"原生多模态生图"一代 (gpt-image-1 / 1.5 / 2 / 4o image / Sora image), 与 DALL·E 3 是完全不同的架构 ("generalist model" / "GPT for images", 而非 diffusion).
> 调研日期: 2026-05-26 (gpt-image-2 一个月前 2026-04-21 发布).

## 调研要点 TL;DR

1. **DALL·E 3 已被废弃**. OpenAI 官方 FAQ 明示 DALL·E 2 / DALL·E 3 在 **2026-05-12 全面下线**, gpt-image-2 取代它们成为 ChatGPT 与 OpenAI API 的默认生图模型.
2. **GPT-Image 一家三代** (`gpt-image-1` → `gpt-image-1.5` → `gpt-image-2`) 共享 **几乎一致的 API 形状**, 全部走 `client.images.generate()` / `client.images.edit()` 同一组端点; 区别在分辨率、定价、文字渲染范围、edit 默认行为.
3. **prompt 范式与 DALL·E 3 完全不同**: 不再自动 rewrite, 不需要 "I NEED ... DO NOT add any detail" hack, what-you-write-is-what-you-get; 推荐写"产品规格说明书"式的结构化 prompt.
4. **多语言文字渲染**: 1.5 英文 + 部分日文; **2 全面覆盖 Latin + 中/日/韩/印地/孟加拉**. 在所有 OpenAI 生图模型里, gpt-image-2 是第一个**可生产环境写中文海报**的.
5. **不存在显式 `negative_prompt` 字段**. 排除项靠自然语言写在主 prompt 里 ("no watermark", "no extra text"); 模型对否定句的服从度比 SD/Ideogram 强一档, 但仍弱于"用肯定句替代".

## 1. OpenAI 生图模型清单 (2026-05)

| 模型 ID | 发布日期 | API 端点 | 架构定位 | 仍可用 | 推荐场景 |
|---|---|---|---|---|---|
| `dall-e-2` | 2022-04 | `/v1/images/{generations,edits,variations}` | Diffusion 第一代 | **2026-05-12 下线** | 仅迁移 |
| `dall-e-3` | 2023-10 | `/v1/images/generations` (n=1) | Diffusion + GPT-4 改写 | **2026-05-12 下线** | 仅迁移 |
| `gpt-image-1` | 2025-04 | `/v1/images/{generations,edits}` | 首个原生多模态生图 | ✓ | legacy 兼容 |
| `gpt-image-1.5` (Hazel-gen) | 2025-12-16 | 同上 + `input_fidelity` | 1 的渲染+编辑升级版 | ✓ | 透明 PNG / 低成本 1024² / fidelity 可调 edit |
| `gpt-image-2` (snapshot `gpt-image-2-2026-04-21`) | 2026-04-21 | 同上 + Responses API `image_generation` 工具 | 首个 thinking 生图模型, 4K, 多语言 | ✓ **默认** | 高分辨率 / 中文海报 / 多图一致性 |
| 4o Image Generation (ChatGPT 内嵌) | 2025-03-25 | ChatGPT 内嵌, 不独立 model id | 原生多模态 (实际是 gpt-image-1 家族封装) | ✓ | 终端用户 |
| Sora Image | 视频模型副产物 | Sora API | 视频帧静态导出 | ✓ 受限 | 实务中很少单用 |
| GPT-5.x Image | Responses API `image_generation` 工具 | GPT-5 / 5.4 调用 gpt-image-2 | 不是新模型, 是组合形态 | ✓ | 对话式生图 |

**关键判断**:
- **4o Image Generation** 是产品形态, 不是独立 model id. skill 路由不应单列, 直接对应 gpt-image-1.5 / 2.
- **GPT-5.4-image-2** (OpenRouter 上的路由) 实质是 GPT-5.4 多模态 + gpt-image-2, 不是新模型.
- **Sora Image** 主打视频, skill 不应列入通用生图.

## 2. GPT-Image-1 / 1.5 / 2 详细规格 (横向)

| 维度 | gpt-image-1 | gpt-image-1.5 | gpt-image-2 |
|---|---|---|---|
| `size` | `1024x1024` / `1024x1536` / `1536x1024` / `auto` | 同 (3 固定) | 6 预设: `1024x768` / `1024x1024` / `1024x1536` / `1920x1080` / `2560x1440` / `3840x2160` + 自定义 (边长 16 倍数, 长边 ≤3840, 比例 ≤3:1, 像素 ∈ [655 360, 8 294 400]) |
| `quality` | `low` / `medium` / `high` / `auto` | 同 | `low` / `medium` / `high` |
| `n` | 1-10 | 1-10 | **1-8** (Thinking mode 才有多张一致性) |
| `output_format` | `png` / `jpeg` / `webp` | 同 | 同 |
| `output_compression` | 0-100 (仅 jpeg/webp) | 同 | 同 |
| `background` | `transparent` / `opaque` / `auto` | 同 | **不暴露; 不支持透明** |
| `moderation` | `low` / `auto` | 同 | 同 |
| `input_fidelity` (仅 edit) | 不支持 | `low` / `high` | **不暴露; 始终 high** |
| `style` (DALL·E 3 用) | **不支持** | 不支持 | 不支持 |
| 自动 prompt 改写 | **不会** (与 DALL·E 3 关键差异) | 不会 | 不会; Thinking 模式自审重画 |
| 多张参考图 | edit 端点支持 | 同 | 同, 始终 high fidelity |
| Mask (inpainting) | 支持 | 同 | 同 |
| Streaming | ✓ | ✓ | ✓ |
| 知识截止 | 2024 | 2025-12 | 2025-12 |
| Image Arena Elo | — | 1264 (#1 直到 2026-04) | **1337 (#1 by +242)** |

### 2.1 prompt 结构 (官方 cookbook 推荐, 1.5 + 2 共用)

OpenAI cookbook `image-gen-1.5-prompting_guide.ipynb` 给出的 8 条核心原则:

1. **Structure + goal**: background/scene → subject → key details → constraints. 同时声明意图 ("ad", "UI mock", "infographic") 设定"模式"和精度档.
2. **Specificity + quality cues**: 具体材质、形状、纹理、媒介; 用 lens/aperture/lighting 替代 "8K/ultra-detailed" 等废词.
3. **Latency vs fidelity**: 默认从 `quality="low"` 起, 不够再 high.
4. **Composition**: framing + viewpoint + lighting/mood; layout 重要时显式写 ("logo top-right").
5. **Constraints — 区分变与不变**: 显式 `"no watermark"` / `"preserve identity/geometry/layout/brand"`; edit 时 `"change only X"` + `"keep everything else the same"`, 每次迭代再写一遍 invariants 防漂移.
6. **Text in images**: 用 quotes 或 ALL CAPS, 显式字体/字号/颜色/位置; 难拼写的品牌名 letter-by-letter 拼出来.
7. **Multi-image inputs**: 用 `Image 1: ... Image 2: ...` 编号 + 描述关系 ("apply Image 2's style to Image 1").
8. **Iterate, don't overload**: 干净 base prompt + single-change 细调; 关键细节漂移时再写一遍.

### 2.2 特有参数详解

- **`size`**: 1/1.5 三个固定值; 2 六预设 + 自定义. 官方 prompting guide 标注 **>2560×1440 为 experimental**.
- **`quality`**: 三档. low **不是草图档**, social/UI 已够; medium 社媒主力; high print-ready. 1024² 一张 gpt-image-2 low ~$0.006, medium ~$0.053, high ~$0.211; 4K high ~$0.401.
- **`background`** (仅 1/1.5): `transparent` 输出 RGBA PNG, `opaque` / `auto`. **gpt-image-2 取消透明背景**, 业务需要透明 PNG 必须留 1.5.
- **`output_compression`**: 0-100, 仅 jpeg/webp 生效, PNG 无效.
- **`moderation`**: `auto` / `low`; low 较宽松但需业务侧承担合规审查.
- **`input_fidelity`** (仅 1.5 edit): high 紧贴源图 (~3050 input image tokens/张 1024² 参考); low 给模型重绘自由 (~135 tokens). **gpt-image-2 始终 high**, edit pipeline 比 1.5 贵 ~22 倍 input image tokens.

### 2.3 长度 / 中文 / 文字渲染 / negative

- **prompt 长度**: 官方无硬上限 (按 input text token 计费, gpt-image-2 $5/M). 经验甜点 100-400 词结构化 prompt; 比 DALL·E 3 的 4000 字符宽松得多.
- **中文 prompt**: 1/1.5 接受但渲染中文不稳; **gpt-image-2 是 OpenAI 第一个官方文档明示支持中文文字渲染的模型**, fal.ai 实测中/日/韩多语言海报清晰可读 (略弱于 Seedream 4.5 但已生产可用). skill 路由: 中文 prompt 直接进 gpt-image-2 不需翻译; 进 1/1.5 仍建议翻成英文.
- **文字渲染**: 官方原文 "Put literal text in **quotes** or **ALL CAPS** and specify typography details... For tricky words, spell them out letter-by-letter". 1 比 DALL·E 3 强一档 (Latin 短语稳); 1.5 Latin + 部分日文; **2 Latin + CJK + 印地/孟加拉等非 Latin**. 第三方测评 ~95% 准确 (DALL·E 3 / SDXL ~60%). 已知坑: 即使 2 也可能在长品牌名出错 (fal.ai 测试 "NOCTURNA Rx" → "NOCTURNA Px"), 关键品牌仍需人工审核.
- **negative prompt**: **三代都不暴露独立 `negative_prompt` 字段**. 这是与 SD / Ideogram / Seedream 关键差异. 官方推荐在主 prompt 写 `"No watermark"` / `"Do not change the background"`. 模型服从度**比 DALL·E 3 / FLUX 高很多** (它本身是 GPT 系语义), 但仍弱于"用肯定句替代否定句". 经验: 真正不能出现的元素, 用"显式列出对面" (不写 "no people", 写 "empty street").

### 2.4 参考图 / image-to-image / inpainting

| 能力 | gpt-image-1 | gpt-image-1.5 | gpt-image-2 |
|---|---|---|---|
| `images.generate()` | ✓ | ✓ | ✓ |
| `images.edit()` 单图 | ✓ | ✓ | ✓ |
| 多张参考图 (列表) | ✓ | ✓ | ✓ |
| `mask` 局部 inpainting | ✓ | ✓ | ✓ |
| 风格迁移 | edit + reference | ✓ | ✓ |
| 角色一致性 (跨页) | 弱 | 中 | **强 (Thinking mode 一次出 8 张)** |
| `input_fidelity` 控制 | ✗ | low/high | 始终 high |

**多图引用规范** (官方推荐):
```python
client.images.edit(
    model="gpt-image-1.5",
    image=[open("woman.png","rb"), open("jacket.png","rb"), open("boots.png","rb")],
    prompt="""Image 1: subject. Image 2: jacket. Image 3: boots.
    Replace only her clothing with Image 2 + Image 3, keeping her identity, pose, and background unchanged.""",
)
```

## 3. 标杆 prompt 样本 (7 条, 含 cookbook 原案例)

### 3.1 信息图 / Infographic
```
Create a detailed infographic of the functioning and flow of an automatic coffee machine like a Jura.
From bean basket, to grinding, to scale, water tank, boiler, etc.
I'd like to understand technically and visually the flow.
```
模型 `gpt-image-1.5`, `quality="high"` (密集排版必须 high).

### 3.2 写实人像 / Photorealism
```
Create a photorealistic candid photograph of an elderly sailor standing on a small fishing boat.
He has weathered skin with visible wrinkles, pores, and sun texture, and a few faded traditional sailor tattoos.
Shot like a 35mm film photograph, medium close-up at eye level, using a 50mm lens.
Soft coastal daylight, shallow depth of field, subtle film grain, natural color balance.
The image should feel honest and unposed. No glamorization, no heavy retouching.
```
关键: 摄影语言替代 "highly detailed"; "unposed", "no heavy retouching" 抑制 AI 过度精修.

### 3.3 营销文案海报 / Billboard
```
Create a realistic billboard mockup of the shampoo on a highway scene during sunset.
Billboard text (EXACT, verbatim, no extra characters): "Fresh and clean"
Typography: bold sans-serif, high contrast, centered, clean kerning.
Ensure text appears once and is perfectly legible.
No watermarks, no logos.
```
关键: 文字加引号 + `(EXACT, verbatim, no extra characters)` 强约束 + "appears once" 防重复.

### 3.4 多图合成 / Multi-image composite
```
Place the dog from the second image into the setting of image 1, right next to the woman,
use the same style of lighting, composition and background. Do not change anything else.
```
关键: 用 "first/second" 引用图序; "Do not change anything else" 必写.

### 3.5 多面板品牌 Campaign (gpt-image-2 thinking)
```
A 4-panel social campaign for a coffee brand named "Morni".
Panel 1: Sunrise with a Morni cup.
Panel 2: Hand holding the cup in an office.
Panel 3: Outdoor cafe scene.
Panel 4: Morni logo on clean white.
Maintain consistent warm amber and forest green brand palette across all panels.
```
模型 `gpt-image-2`, `n=4`, `quality="medium"`. 一次出 4 张品牌一致 — 1.5 做不到.

### 3.6 中文海报 (gpt-image-2 多语言强项)
```
设计一张 9:16 竖版高级科普海报, 主题为「雪豹 Snow Leopard」.
背景纯白; 主体雪豹超清写实, 占画面 50-60%, 真实棚拍光.
顶部大标题 (中文): 「雪豹 · 高山的隐者」
副标题: 海拔 3000 米以上的孤独猎手
英文: Snow Leopard (Panthera uncia)
分布: 中国西部 / 喜马拉雅 / 中亚高原
底部四列信息栏 (细线 icon + 小标题 + 1-2 行说明):
栏目 1: 极强爬坡 — 能从静止跃起 6 米
栏目 2: 保护色 — 灰白底纹与岩石融为一体
栏目 3: 夜行猎手 — 以岩羊与牦牛幼仔为主
栏目 4: 濒危等级 — VU 易危
底部居中小灰字: 「在最高的雪线上, 孤独是它的领地。」
排版克制, Apple keynote 风格, 留白充足, 文字必须准确显示指定的中文.
```
关键: 中文 prompt 直接进 gpt-image-2; 文字结构化 ("栏目 1...4"); 显式约束「文字必须准确显示指定的中文」.

### 3.7 透明 PNG 产品图 (仅 gpt-image-1.5)
```
Extract the product from the input image.
Output: transparent background (RGBA PNG), crisp silhouette, no halos/fringing.
Preserve product geometry and label legibility exactly.
Optional: subtle, realistic contact shadow in the alpha (no hard cut line).
Do not restyle the product; only remove background and lightly polish.
```
模型 `gpt-image-1.5`, `background="transparent"`, `output_format="png"`, edit 端点. **gpt-image-2 不能做这个**.

## 4. 与 DALL·E 3 的关键差异

| 维度 | DALL·E 3 | gpt-image-1/1.5/2 |
|---|---|---|
| 架构 | Diffusion + GPT-4 改写器 | 原生多模态 ("GPT for images") |
| **prompt 改写** | **强制自动改写**, `revised_prompt` 返回, 需 hack 抑制 | **不改写**; 1:1 执行 |
| `style` 参数 | `vivid` / `natural` | 不存在 |
| `quality` 参数 | `standard` / `hd` | `low` / `medium` / `high` |
| `size` | 三种固定 (1024² / 1792×1024 / 1024×1792) | 1: 三种 / 2: 六预设 + 自定义到 3840×2160 |
| `n` | **强制 = 1** | 1-10 (1/1.5) / 1-8 (2) |
| prompt 长度 | 4000 字符硬限 | 无明示硬限 (按 token 计费) |
| edit / inpainting / 多图 | **不支持** | 全支持 |
| 透明背景 | 不支持 | 1/1.5 支持; **2 不支持** (回退) |
| negative prompt | 不支持 | 不支持 (用主 prompt 描述) |
| 中文 prompt | 接受但内部翻英; 可能 `content_policy_violation` | 接受; **2 推荐直用中文** |
| 中文文字渲染 | 几乎不可用 | 1/1.5 弱; **2 生产可用** |
| 英文文字渲染 | 中等 | 1 起就强; **2 行业 top tier (~95%)** |
| Multi-turn 对话式生图 | 不支持 | Responses API 支持 |
| 状态 | **2026-05-12 下线** | 当前默认 |

**对 skill 路由的实际影响**:
- 中文文字渲染 → gpt-image-2 是 OpenAI 系唯一答案.
- 透明背景产品图 → 必须 gpt-image-1.5 (2 不能做).
- 4K 海报 → 必须 gpt-image-2 (1.5 最高 1536).
- 修图 → DALL·E 3 不能做; gpt-image-1.5/2 edit 端点.

## 5. 模型推荐矩阵入参 (建议加入 `models.yml`)

每个特征 1-5 分 (除非另注).

### gpt-image-2 (默认 / 当前最强)
| 特征 | 分数 | 理由 |
|---|---|---|
| photoreal | 5 | Image Arena Elo 1337 #1 |
| artistic | 5 | 编辑级 / 印刷级 |
| chinese_lang | **5** | 第一个原生中文友好的 OpenAI 生图 |
| chinese_text_render | **4** | 生产可用 (略弱于 Seedream 4.5) |
| english_text_render | **5** | ~95% 准确; UI/menu/billboard |
| long_prompt | 5 | 无明示限 |
| consistency | **5** | Thinking mode 一次出 8 张角色一致 |
| vector_native | 1 | 仍非 vector |
| negative_supported | 3 | thinking 自审让服从度比 1.5 更好 |
| prompt_form | natural / structured | 推荐结构化 |
| weight_syntax | 0 | 无 |
| quality_boosters_helpful | 1 | 同 |
| max_prompt_words | ~800-1500 | 复杂需求可写更长 |
| rewrite_risk | 0 | 不改写 |
| transparent_bg | **0** | 不支持 (回退) |
| max_resolution | **5 (4K 原生)** | 3840×2160 (>2560×1440 experimental) |
| reasoning_in_image | **5 (唯一)** | Thinking mode: web search + 自审 + 多面板 |
| brand_logo_accuracy | 2 | 已知坑: 复杂品牌名仍出错 |
| knowledge_cutoff | 2025-12 | 2026 后事件需 thinking + web search |

### gpt-image-1.5 (透明背景 / fidelity 可调)
| 特征 | 分数 | 理由 |
|---|---|---|
| photoreal | 4 | 实测人像/产品级 |
| artistic | 4 | 涂鸦/插画/水彩过关 |
| chinese_lang | 4 | 接受 |
| chinese_text_render | 2 | 部分日文 OK, 中文仍不稳 |
| english_text_render | 5 | 行业 top tier |
| long_prompt | 5 | 无明示限 |
| consistency | 4 | edit + input_fidelity=high |
| vector_native | 1 | 仍非原生 |
| negative_supported | 2 | 仅 prompt 内 |
| prompt_form | natural | 同 |
| weight_syntax | 0 | 无 |
| quality_boosters_helpful | 1 | 反对填充词 |
| max_prompt_words | ~600 | 同 |
| rewrite_risk | 0 | 不改写 |
| transparent_bg | **5 (OpenAI 系唯一)** | 仅 1.5 支持 |
| input_fidelity_toggle | **5 (OpenAI 系唯一)** | low/high |

### 路由决策树建议

```
中文海报 / 中文 4K               → gpt-image-2 (OpenAI 系唯一)
中文超复杂排版/古风长卷          → Seedream 4.5 / 即梦 (gpt-image-2 第二档)
透明 PNG 产品抠图                → gpt-image-1.5 (gpt-image-2 不支持)
4K / 印刷级 / 大幅面             → gpt-image-2
低成本 1024² 量产                → gpt-image-1.5 ($0.133 vs 2 的 $0.211)
edit + 高保真锁源图              → gpt-image-1.5 (input_fidelity=high)
edit + 低成本快速重绘            → gpt-image-1.5 (input_fidelity=low) → 2 不能省
多图角色一致性 / 多面板 campaign → gpt-image-2 thinking (n=8)
对话式生图 (聊着改图)            → gpt-image-2 via Responses API
LOGO / vector / SVG              → Recraft V4 (OpenAI 系全都不原生)
还在调 dall-e-3 的代码           → 2026-05-12 前迁移到 gpt-image-2
```

## 6. 横向对比 (与即梦 / Flux 2 / NB Pro / Ideogram / MJ v8)

### Top-1 / Top-3 矩阵

| 场景 | Top-1 | Top-2 | Top-3 |
|---|---|---|---|
| 整体提示词遵循 + 通用质量 | gpt-image-2 (1337) | gpt-image-1.5 (1264) | NB 2 / FLUX.2 |
| 英文文字渲染 (UI/menu/billboard) | **gpt-image-2** | Ideogram 3 | Recraft V4 |
| 中文文字渲染 (海报/排版) | Seedream 4.5 / 即梦 | **gpt-image-2** | Kling (视频) |
| 多语言混排 (中英日韩) | **gpt-image-2** | Seedream 4.5 | (其他掉档) |
| 多面板角色一致性 | **gpt-image-2 (thinking)** | MJ v8 (`--cref`/`--oref`) | gpt-image-1.5 |
| 写实人像 / 摄影感 | gpt-image-2 | MJ v8 | FLUX.2 [pro] |
| 艺术 / 编辑插画 / 美学 | MJ v8 | FLUX.2 | gpt-image-2 |
| vector / logo / SVG | **Recraft V4 (唯一原生)** | Ideogram 3 | FLUX.2 |
| 透明 PNG 产品图 | **gpt-image-1.5** | Seedream 4.5 | FLUX.2 Flex |
| 4K / 印刷级原生分辨率 | **gpt-image-2 (3840×2160)** | FLUX.2 max | MJ v8 |
| 中文 prompt 直接友好 | Seedream 4.5 / 即梦 | **gpt-image-2** | Kling |
| 低成本量产 (1024² 高画质) | NB 2 ($0.02) | gpt-image-1.5 ($0.13) | gpt-image-2 ($0.21) |
| 超长复杂 prompt (>1000 词) | FLUX.2 (32K) | gpt-image-2 | gpt-image-1.5 |
| negative prompt (字段化) | SD 3.5 | Seedream 4.5 | Recraft V4 |
| 对话式生图 (multi-turn) | **gpt-image-2 (Responses API)** | gpt-image-1.5 | (其他不原生) |

### gpt-image-2 在哪些场景是 top-1
1. 混合多语言文字海报 / UI — Latin + CJK + 印度系一站到位.
2. 多面板品牌一致性 campaign — Thinking `n=8`.
3. 对话式生图 / iterative edit — Responses API + 不改写 + edit 默认 high fidelity.
4. 4K 原生 / 印刷级 — 3840×2160 不需外部 upscaler.
5. 写实人像 + Image Arena Elo 第一.
6. OpenAI 生态对接成本最低.

### gpt-image-2 已知短板 (skill 路由防雷)
1. **不支持透明背景** → 必须路由到 1.5.
2. **品牌 logo 像素级准确** → "NOCTURNA Rx → Px" 类错误, 关键品牌仍需人工审核或 Recraft.
3. **edit 工作流贵** → 始终 high fidelity, reference 图永远按 high token 计费; 高频 edit pipeline 应路由 1.5 + `input_fidelity="low"` 省 ~22 倍.
4. **2026 后事件知识** → 截止 2025-12; 新事件需 Thinking + web search.
5. **Thinking mode 延迟** → 15-30s; 实时场景走 Instant.
6. **架构不透明** → 不公开是 diffusion 还是 autoregressive, 无法 fine-tune / 自部署.

## 7. 对当前 skill 的具体改进建议

### 7.1 `models.yml` 新增条目

```yaml
gpt-image-2:
  vendor: openai
  endpoint: /v1/images/generations
  released: 2026-04-21
  default: true
  features:
    photoreal: 5
    artistic: 5
    chinese_lang: 5
    chinese_text_render: 4
    english_text_render: 5
    long_prompt: 5
    consistency: 5
    vector_native: 1
    negative_supported: 3
    prompt_form: natural
    weight_syntax: 0
    quality_boosters_helpful: 1
    max_prompt_words: 1500
    rewrite_risk: 0
    transparent_bg: 0
    max_resolution: "3840x2160"
    reasoning_in_image: 1
  pricing_per_image:
    "1024x1024_high": 0.211
    "1024x1024_medium": 0.053
    "1024x1024_low": 0.006
    "3840x2160_high": 0.401

gpt-image-1.5:
  released: 2025-12-16
  features:
    photoreal: 4
    chinese_text_render: 2
    english_text_render: 5
    transparent_bg: 1   # OpenAI 系唯一
    input_fidelity_toggle: 1
    rewrite_risk: 0
    max_resolution: "1536x1024"

dall-e-3:
  released: 2023-10
  retired: 2026-05-12
  default: false
  deprecation_target: gpt-image-2
```

### 7.2 路由层新规则
1. **DALL·E 3 自动迁移**: 2026-05-12 前对 `dall-e-3` 请求给 deprecation warning + 自动重路由 gpt-image-2.
2. **透明 PNG 拦截**: prompt 含"透明背景"/"transparent"/"PNG 抠图", **不要**路由 gpt-image-2, 必须 1.5 + `background="transparent"`.
3. **4K / 印刷需求**: 关键词 ≥2K / 4K / 印刷 / billboard, 直接 gpt-image-2.
4. **多面板一致性**: "4 panels" / "comic" / "campaign series" / "consistent character across" → gpt-image-2 thinking (`n=4-8`).
5. **OpenAI 系内部分流**: 默认 gpt-image-2; 成本敏感 (社媒缩略图) 降级 1.5 medium.

### 7.3 prompt 模板差异化
`prompts/openai-gpt-image.md` 必须独立 (不能复用 DALL·E 3 模板, 因为 D3 会改写, 用结构化模板反而更乱):
```
[INTENT/MODE: ad / UI mock / infographic / photoreal / poster]
[BACKGROUND/SCENE: ...]
[SUBJECT: ...]
[KEY DETAILS: ...]
[COMPOSITION: framing + viewpoint + lighting + mood]
[TEXT IN IMAGE: "exact text" + typography + position]
[CONSTRAINTS:
  - preserve: ...
  - avoid: no watermark / no extra text / no logos
  - layout invariants: ...
]
[REFERENCE IMAGES (if edit):
  Image 1: ... / Image 2: ... / How they interact: ...
]
```

### 7.4 文字渲染策略表 (含中文, 更新主报告)
1. **英文短词**: Ideogram 3 ≥ gpt-image-2 > FLUX.2 > MJ v8 > Recraft > SD 3.5
2. **英文长段落 / vector**: Recraft V4 > gpt-image-2 > FLUX.2 > Ideogram
3. **中文文字 (海报 / 排版)**: Seedream 4.5 / 即梦 > **gpt-image-2 (新加)** > Kling (视频)
4. **多语言混排 (中英日韩)**: **gpt-image-2 (新加, 最强)** > Seedream 4.5 > (其他基本不可用)
5. **logo / 矢量**: Recraft (唯一原生) > gpt-image-2 > FLUX.2 > Ideogram

## 8. freestylefly/awesome-gpt-image-2 仓库观察

469 案例分布: UI 73 / 海报 73 / 写实摄影 61 / 信息图 51 / 插画 47 / 产品 35 / 其他 129. 21 套工业模板.

**社区与官方互证的 gpt-image-2 特性**:
1. **JSON 进阶模板 + 自然语言模板并行**: 给 Agent 写自动化时, JSON 结构化 prompt 比纯自然段落更稳.
2. **强制中文锁定**: 中文海报 prompt 必须显式写 `"文字必须准确显示指定的中文, 禁止乱码和占位文本"`, 否则偶发乱码.
3. **避免模糊指令**: 社区"防坑指南"反复强调 "明确平台 + 比例 + 布局".

**社区补充实战 tips**:
- 9:16 竖版海报在 1024×1536 + custom 1536×2304 都稳.
- "Apple keynote 风格" 中国设计师社区高频复用, gpt-image-2 响应良好.
- 多卡片网格 (2×3 / 3×3) 一次出图无需后期拼贴.

## 9. 引用

### OpenAI 官方
- https://platform.openai.com/docs/guides/tools-image-generation
- https://developers.openai.com/api/docs/guides/image-generation
- https://developers.openai.com/cookbook/examples/multimodal/image-gen-models-prompting-guide
- https://developers.openai.com/cookbook/examples/multimodal/image-gen-1.5-prompting_guide/
- https://cookbook.openai.com/examples/generate_images_with_gpt_image
- https://openai.com/index/image-generation-api/
- https://openai.com/index/introducing-4o-image-generation/
- https://help.openai.com/en/articles/8555480-dall-e-3-api

### gpt-image-2 评测
- https://buildfastwithai.com/blogs/chatgpt-images-2-0-gpt-image-2-2026
- https://fal.ai/learn/tools/gpt-image-2-vs-gpt-image-1-5
- https://hazelgen.org/
- https://neurohive.io/en/news/chatgpt-images-2-0-openai-launches-image-generation-model-with-reasoning-2k-resolution-and-multilingual-text/

### 社区
- https://github.com/freestylefly/awesome-gpt-image-2
- https://artificialanalysis.ai/image/leaderboard/text-to-image
- https://apidog.com/blog/gpt-image-vs-seedream-comparison-2026/
- https://education.civitai.com/civitais-guide-to-gpt-image-1/

### 学术
- https://arxiv.org/abs/2504.05979 — An Empirical Study of GPT-4o Image Generation Capabilities
