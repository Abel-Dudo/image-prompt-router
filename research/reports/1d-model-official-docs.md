# Phase 1D: 模型官方文档汇总

## 调研概况

- 覆盖模型数: 8 个核心生图模型 (含视频模型 Kling, 因中文场景常与即梦并提)
- 文档源: 厂商官方 (Black Forest Labs / Midjourney / Stability AI / Ideogram / OpenAI / BytePlus·Seedream / Recraft / Kling)
- 调研日期: 2026-05-26
- 兜底策略: docs.midjourney.com 与 docs.ideogram.ai 在调研环境被 Cloudflare 阻断, 通过 BFL/Recraft 暴露的 `llms.txt` markdown 镜像 + 官方搜索 snippet + 官方 mirror (squarespace) 交叉验证拿到原文短句

## 模型对比表

| 模型 | 推荐结构 | 特有参数 | 长度上限 | 中文 prompt | 文字渲染 | 负向 prompt |
|---|---|---|---|---|---|---|
| FLUX.2 [pro/max] | Subject + Action + Style + Context (词序敏感, 重点放最前) | 无命令式参数, 全自然语言 | 32K tokens (官方); 推荐 30-80 词 | 官方未明确, 中文 prompt 可用但不推荐用于关键控制 | 强, 用直引号 `"OPEN"`, 可指定字体、位置、HEX 色 | **不支持** (官方明确说明 "FLUX.2 does not support negative prompts") |
| Midjourney v7 | "短句即可" + 末尾参数 (V6.1 起不需要 word salad) | `--ar`, `--s`, `--c`, `--w`, `--no`, `--raw`, `--q`, `--seed`, `--sref`, `--sw`, `--sv`, `--cref`, `--oref`, `--ow`, `--iw`, `--exp`, `--tile`, `--draft`, `--niji` | 单行 prompt + 参数, 实测约 6000 字符 | 不原生, 官方文档全英文示例; 中文可用但效果不稳 | 中, V6 起支持 `"双引号"` 内短词 | 支持 (`--no word1,word2`, 等价 -0.5 权重); V7 不再支持 `::` 多 prompt 语法 |
| SD 3.5 (Large) | Style → Subject+Action → Composition → Lighting → Tech params | API 端 `cfg_scale`, `negative_prompt`, `aspect_ratio`, `output_format`, `seed` | CLIP 编码器 77 token (但 SD3.5 同时用 T5, 长 prompt 可达数百词) | 较弱, T5 编码器对中文有部分支持但不可靠 | 较强, 用 `"双引号"` 包文字, 短词为佳 | **官方推荐使用**, 用于精细控制颜色/内容排除 |
| DALL·E 3 (API) | 完整自然语言长描述, 主体先行 | API 字段: `quality` (standard/hd), `style` (vivid/natural), `size` (1024² / 1792×1024 / 1024×1792), `n=1` | 4000 字符 (DALL·E 2 是 1000) | 支持非英文, 但内部仍会被 GPT 改写为英文; 文字渲染只对英文/拉丁系靠谱 | 中, 短英文短语效果较好, 中日韩字符基本不可用 | 不支持参数, 通过描述说明排除项即可; 可用 `I NEED to test...DO NOT add any detail, just use it AS-IS:` 模式抑制改写 |
| Ideogram 3.0 | 完整句子 + 标点; subject + environment + style + composition + lighting | 平台端: Magic Prompt (auto/on/off), Style (Realistic/Design/General + 预设/Style Code), Negative Prompt 字段, 渲染速度档 | 自然语言, 无硬上限 | 较弱, 官方文档英文示例; 文字渲染主要支持拉丁字母 | **强项, 行业最强之一**; 用 `"双引号"` 标注要写出的字, 鼓励 "all caps" / "title case" 表述 | 平台和 API 都有独立 `negative_prompt` 字段; 但官方第一原则是"用肯定句替代否定句" |
| Seedream 4.5 / 即梦 / Dreamina | Subject + Action/Pose + Setting + Style + Tech specs (官方 BytePlus 文档为主) | API: `size`, `seed`, `guidance_scale`; 平台 UI 提供 reference 图、风格预设、画质 | 推荐 30-100 词 | **原生强支持中文与英文**, 中文长 prompt 体验最佳 | **行业最强中文文字渲染之一**, 4K 海报/字体可控, 排版与版式有专门优化 | 支持 (API `negative_prompt` 字段) |
| Recraft V3 / V4 | Subject+Action, Composition, Context, Medium, Style, Vibe, Attributes (lighting/color/texture/tech) | 平台: Style 选择 (Photorealism / Vector art / Logo / Icon / etc.), Custom Style, Color Palette, Negative prompt → "Avoid text in prompt", Artistic level | 自然语言长 prompt, 平台 / API 鼓励详细 | 文档英文; Recraft V4 有多语言 typography 改进 | **设计向最强**, 长文本 / vector logo / 矢量图标都能渲染 | 支持 `negative_prompt`; 还有 "Avoid text in prompt" 开关 |
| Kling (可灵, 视频) | Subject + Movement + Scene + Camera Language + Lighting + Atmosphere | API: 模式 Standard / Pro, 时长 5s/10s, `cfg_scale`, `negative_prompt`, 镜头控制 | 单段 prompt, 推荐 80-200 字 | **原生支持中文**, 官方中英双语文档 | 不主打 (视频模型) | 支持, 官方鼓励列出"避免出现"的元素 |

## 1. FLUX (Black Forest Labs)

### 官方推荐结构

FLUX.2 官方原文 (`docs.bfl.ml/guides/prompting_guide_flux2`):

> "Use this framework for consistent results: **Subject + Action + Style + Context**"

更细的版本 (`docs.bfl.ml/guides/prompting_unified_building`) 给出可填空的模板:

```
[SUBJECT], [LOCATION],
[STYLE], [CAMERA SETTINGS], [LIGHTING], [COLORS], [EFFECT],
[ADDITIONAL ELEMENTS]
```

并附说明: "This is a prompt-building aid, not a rule. You do not need every slot every time."

**词序原则 (官方原文)**:

> "Word order matters - FLUX.2 pays more attention to what comes first. Put your most important elements at the beginning. Priority order: Main subject → Key action → Critical style → Essential context → Secondary details"

### 特有参数

FLUX 没有命令式参数, 全靠自然语言. API 层有:
- `prompt`, `aspect_ratio`, `seed`, `prompt_upsampling`, `safety_tolerance`, `output_format` (jpeg/png), `image_prompt` (Kontext / Flex 编辑模型用)
- FLUX.1 [pro] 有 `--raw` 模式 (通过 API `raw=true`), 关闭默认美化, 适合写实

### 质量提示词推荐

FLUX 不要"质量收尾词" (8K, masterpiece, highly detailed). 官方原文:

> "Specific detail helps. Filler hurts."

推荐写法是用具体描述替代抽象形容: 不写 "professional photo", 而写 "Shot on Hasselblad X2D, 80mm lens, f/2.8, natural lighting".

### 负向 prompt

**不支持**. 原文:

> "**No negative prompts**: FLUX.2 does not support negative prompts. Focus on describing what you want, not what you don't want."

### 长度限制

- FLUX.2: 官方明示 32K tokens
- 推荐: Short 10-30 词, Medium 30-80 词 (大多数场景), Long 80-300+ 词 (复杂多主体)
- 警告: "Start short. Add only what changes the image. More words do not automatically mean better results."

### 中文支持

官方文档无中文 prompt 推荐与示例, 全英文样例. Reddit/社区反馈中文可用但精度大幅下降, 不应用于关键描述.

### 文字渲染

**FLUX.2 是当前文字渲染最好的开源系模型之一**. 官方建议:

- 用 quotation marks: `The text 'OPEN' appears in red neon letters above the door`
- 指定位置: `Add the text "By Black Forest Labs" below the main text in the middle of the book`
- 描述字形: "elegant serif typography" / "bold industrial lettering" / "handwritten script"
- 描述字号: "large headline text" / "small body copy"
- 用 HEX 色: `The logo text 'ACME' in color #FF5733`

### 常见坑

- 把所有细节都塞进一个长 prompt → 反而稀释主体, 官方反复强调 "Start short"
- 想用否定句 ("no people", "without text") → 不会生效, 会被忽略
- 期望像 SD 那样写 "8k, highly detailed" → 这类 buzz word 在 FLUX 上没效果, 浪费 token

### 图生图 / 参考图

FLUX.2 [pro/max/flex] 支持 multi-reference (1-10 张), 通过 `image_prompt` 字段; FLUX.1 Kontext [pro/max] 是专门的编辑模型 (官方建议新项目改用 FLUX.2 Flex).

### 更新动态

- FLUX.1 → FLUX.2 (2025): prompt 跟随大幅改进, 不再需要"魔法词", typography 大幅升级, 引入 32K context
- FLUX.2 [Klein 4B/9B] 推出小模型版本, 编辑能力提升

## 2. Midjourney v7 (vs v6)

### 官方推荐结构

Midjourney 官方 prompting guide 强调 V6.1 起不再需要"word salad". V6+ 用自然语言短句即可, 末尾追加参数.

参数书写规则: "Place Parameters at the End: Always put parameters after your prompt text. Watch the Spaces: Add a space between your prompt text and the dashes. No Punctuation: Don't use commas, periods, or other punctuation between parameters."

### 特有参数 (V7 完整列表)

| 参数 | 范围 | 默认 | 说明 |
|---|---|---|---|
| `--ar W:H` | 整数比 | 1:1 | 长宽比 |
| `--chaos` / `--c N` | 0-100 | 0 | 4 张结果差异度 |
| `--stylize` / `--s N` | 0-1000 | 100 | MJ 默认美学的强度 |
| `--weird` / `--w N` | 0-3000 | 0 | 怪异度 |
| `--no word1,word2` | 关键词 | — | 负向 (≈ -0.5 权重) |
| `--quality` / `--q N` | 1, 2, 4 | 1 | GPU 强度 |
| `--seed N` | 0-4294967295 | random | 固定种子 |
| `--raw` | flag | off | 关闭默认美化 |
| `--exp N` | 0-100 | 0 | V7 独有, 类似 stylize 但可叠加 |
| `--iw N` | 0-3 | 1 | 图像参考权重 |
| `--sref [URL]` | URL/random | — | 风格参考, V7 重写过 |
| `--sw N` | 0-1000 | 100 | sref 强度 |
| `--cref [URL]` | URL | — | 角色参考 |
| `--oref [URL]` | URL | — | **V7 独有的 Omni Reference** |
| `--ow N` | 1-1000 | 100 | oref 强度 |
| `--niji 6` | flag | — | Niji 动漫模型 |
| `--draft` | flag | off | V7 独有, 速度 10x |

V7 移除了 `::` multi-prompt 权重语法.

### 长度限制

无硬上限文字, 但参数解析对空格敏感.

### 中文支持

不原生; 中文 prompt 可用但精度低.

### 文字渲染

V6 起官方支持: 把字放双引号 `"OPEN"`. 短词比长句效果好, V7 大幅改进.

### V7 vs V6 关键差异

- V7 默认开启 personalization (训练偏好基于用户口味, 必须先 unlock)
- 引入 `--oref` (omni reference)
- 引入 `--exp` 和 `--draft` 模式
- `--sref` 重写, 不再泄漏主体内容到结果
- 移除 `::` multi-prompt 语法, 负向只能 `--no`

## 3. Stable Diffusion 3.5 (Stability AI)

### 官方推荐结构

来自 Stability AI 官方 SD3.5 prompt guide:

> "Style: Define the aesthetic direction... Subject and Action: prompt should be written to amplify its presence first... Composition and Framing... Lighting and Color... Technical Parameters."

推荐顺序: **Style → Subject+Action → Composition → Lighting → Technical**.

### 特有参数

API/采样器层: `cfg_scale`, `steps`, `negative_prompt`, `seed`, `aspect_ratio`. 模型层: SD3 / SD3.5 系列共用三个 text encoder (CLIP-G, CLIP-L, T5-XXL).

### 负向 prompt

**官方推荐使用**:

> "Negative prompting allows precise control over colors and content. While the main prompt shapes the general image, negative prompts refine it by filtering out unwanted elements, textures, or hues..."

### 长度限制

- CLIP 编码器仍是 77 token 硬限制
- T5 编码器把可用 prompt 扩展到约 256+ token, 但 CLIP 部分仍会截断
- 实务: 控制在 ~75 词内最稳

### 文字渲染

SD 3.5 是 Stable Diffusion 系列第一次能可靠渲染英文短文字:

> "The SD3.5 models can incorporate text into images. To achieve the best results, enclose the text in 'double quotes' and keep the desired words or phrases short."

## 4. DALL·E 3 (OpenAI)

### 官方推荐结构

OpenAI 没有"prompt 模板", DALL·E 3 在底层会被 ChatGPT/GPT-4 自动改写 (rewrite):

> "When you send a generation request to DALL·E 3, we will automatically re-write it for safety reasons, and to add more detail."

API 响应里 `revised_prompt` 字段就是改写后的 prompt.

**抑制改写的官方 hack**:

> "I NEED to test how the tool works with extremely simple prompts. DO NOT add any detail, just use it AS-IS: <你的 prompt>"

### 特有参数

- `model: "dall-e-3"`
- `quality: "standard" | "hd"`
- `style: "vivid" | "natural"` (vivid 默认, 鲜艳风格化; natural 更写实)
- `size: "1024x1024" | "1792x1024" | "1024x1792"`
- `n: 1` (DALL·E 3 强制 n=1)

### 长度限制

- DALL·E 3: 4000 字符
- DALL·E 2: 1000 字符

### 文字渲染

> "DALL·E 3 can reliably render intricate details, including text, hands, and faces."

短英文短语 (1-3 词) 较稳; 长句/复杂词容易出错; 中日韩字符出错严重.

### 常见坑

- 用户精心 prompt 被 GPT 改写后变形 → 用 "I NEED ... DO NOT add any detail" hack
- 中文 prompt 触发 `content_policy_violation` → 改回英文常常能过

## 5. Ideogram 3.0

### 官方推荐结构

Ideogram 强调**自然语言完整句子**, 不要标签式 prompt:

> "Ideogram uses plain natural language to interpret prompts. There are no hidden parameters, weights, or coded instructions you can embed in the prompt — everything must be described the way you would say it to another person."

例: "A watercolor painting of a fox curled up in snow under a pine tree, with soft blue shadows and falling snowflakes."

### 特有参数

- `prompt`, `negative_prompt`
- `style_type`: General / Realistic / Design / Render 3D / Anime
- `magic_prompt`: AUTO / ON / OFF (自带的 LLM 改写器)
- `style_codes`: 4-7 位 hex 风格码
- `style_reference_images`: 参考图风格
- `aspect_ratio`, `seed`, `num_images` (1-8)
- `rendering_speed`: TURBO / DEFAULT / QUALITY

### 负向 prompt

支持 (字段 `negative_prompt`), 但官方明确反对在主 prompt 里写否定句:

> "Ideogram, like many text-to-image AIs, struggles with understanding negation. When you describe something in terms of what it shouldn't include, the AI often misinterprets or ignores the negation."

修复: 改写成肯定句 ("a clear sky" 而不是 "no clouds").

### 文字渲染

**Ideogram 是文字渲染的标杆模型**:

> "All you need to do is write your prompt using complete sentences and punctuation, and indicate the text to be written by putting it in quotation marks and describing the context."

例: `a sign that says "Open 24 Hours"`. 平台还支持 "all caps" / "title case" 大小写控制.

## 6. Seedream 4.5 / 即梦 / Dreamina (ByteDance)

### 官方推荐结构

ByteDance Seed 与 BytePlus ModelArk 文档:

> Subject (主体) + Action/Pose (动作/姿态) + Setting (场景) + Style (风格) + Technical specs (镜头/光线/色彩等)

中文版: **主体 + 动作 + 场景 + 风格 + 技术细节**, 推荐自然语言完整句, 非标签式.

Dreamina 4 条原则:
1. Tailor your prompt for detailed case uses
2. Make a clear structure for your textual prompts
3. Avoid ambiguous words
4. Reference prompts of other works

### 特有参数

- `model: "doubao-seedream-4.0" | "doubao-seedream-4.5" | "doubao-seedream-5.0-lite"`
- `prompt`, `negative_prompt`, `size`, `seed`, `guidance_scale`
- `image` (参考图, 多图 reference 是 4.5 主打)

### 中文支持

**Seedream 系列是当前中文 prompt 友好度最高的主流模型之一**, 官方文档同时提供中英双语示例.

### 文字渲染

**4K 文字渲染是 Seedream 4.5 的旗舰特性**:

> "Seedream 4.5 ... further enhances the typography and dense text rendering capabilities."

支持: 海报标题 + 副标题 + 小字三层文本; 中文/英文混排; 指定字体风格.

## 7. Recraft V3 / V4 / V4.1

### 官方推荐结构

Recraft 把 prompt 拆成"核心原则" + "艺术原则"两层, 完整模板:

```
[SUBJECT + ACTION], [COMPOSITION], [CONTEXT], [MEDIUM], [STYLE], [VIBE], [ATTRIBUTES: lighting, color, texture, technical details]
```

### 特有参数

- `prompt`, `negative_prompt`, `style`, `style_id` (custom style)
- `model: recraftv3 | recraftv4`
- `style` 取值: `realistic_image`, `digital_illustration`, `vector_illustration`, `icon`, `logo_raster`

### 文字渲染

**Recraft 在 logo / vector / 长文本渲染上是行业标杆**:
- 长英文段落能完整渲染
- 矢量 SVG 输出 (vector_illustration / icon / logo_raster style)
- 自定义字体 / 品牌色锁定

## 8. Kling (可灵, 视频)

### 官方推荐结构

> "Prompt = Subject (Subject Description) + Subject Movement + Scene (Scene Description) + (Camera Language + Lighting + Atmosphere)"

### 特有参数

- 模式: Standard / Professional / Pro / Master
- 时长: 5s / 10s (3.0 起延长到 15s)
- `cfg_scale`, `negative_prompt`, `seed`
- 摄像机控制: zoom_in / zoom_out / pan_left / pan_right / tilt_up / tilt_down / dolly / tracking
- I2V (Image-to-Video), 首尾帧, Lip-sync, Motion Brush

## 跨模型差异总结

### 关键差异表

| 维度 | FLUX | MJ v7 | SD 3.5 | DALL·E 3 | Ideogram 3 | Seedream 4.5 | Recraft V4 | Kling |
|---|---|---|---|---|---|---|---|---|
| 命令式参数 | ✗ | ✓ (`--ar` 等) | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| 负向 prompt | ✗ | `--no` | ✓ 推荐 | ✗ | ✓ 字段 | ✓ | ✓ | ✓ |
| 中文 prompt 原生 | ✗ | ✗ | 部分 | 改写 | ✗ | **✓ 旗舰** | ✗ | **✓ 旗舰** |
| 中文文字渲染 | 弱 | 弱 | 弱 | 几乎不可用 | 弱 | **强** | 中 | 不主打 |
| 英文文字渲染 | 强 | 中-强 (V7) | 中 | 中 | **强** | 强 | **强 (含 vector)** | 弱 |
| 长 prompt 友好 | ✓ (32K) | 中 | CLIP 77 截断 | ✓ (4000 字符) | ✓ | 30-100 词 | ✓ | 80-200 字 |
| 自动改写 prompt | ✗ | ✗ | ✗ | **✓ 强制** | Magic Prompt | ✗ | ✗ | ✗ |
| 主推应用 | 写实 + typography | 艺术风 | 开源生态 | 通用 | typography / logo | 中文海报 / 字体 | logo / vector | 视频生成 |

### 三大行业共识 (8 家中至少 5 家明确)

1. **不要堆抽象质量词**: FLUX, MJ V6+, SD 3.5, Ideogram, Seedream, Recraft 都明确反对 "8K, masterpiece, highly detailed" 类填充.
2. **用具体技术参数替代抽象形容**: 镜头型号、镜头焦段、光线类型、构图视角.
3. **否定要用肯定改写**: Ideogram, FLUX, DALL·E 3 都警告 "negation is misinterpreted".

### 三大分歧

1. **是否需要负向 prompt**: SD 派系 / Ideogram / Seedream / Recraft / Kling 都支持; FLUX / DALL·E 3 反对在主 prompt 内用否定.
2. **prompt 长度策略**: FLUX / DALL·E 3 / Recraft 推崇长描述; Seedream / Kling / MJ 强调中等长度 (30-200 词); SD 3.5 受 CLIP 77 token 限制最严格.
3. **是否需要参数语法**: 只有 Midjourney 大量使用 `--xxx` 命令式参数.

## 对当前 skill 的具体改进建议

### 1. `models.yml` 特征分校准 (基于官方文档)

| 模型 | 维度 | 应校准为 | 依据 |
|---|---|---|---|
| Midjourney v7 | text_rendering | 中-强 (V7 大幅提升) | 官方 Text Generation 页 |
| Midjourney v7 | natural_language | **高** | V6.1 起反对 word salad |
| FLUX.2 | negative_prompt | **0/false 必需明示** | 官方明确禁止 |
| FLUX.2 | text_rendering | **行业 top tier** | 官方独立 typography 章节 |
| Seedream 4.5 | chinese_native | **行业第一档** | 官方中英双语 + 中文海报示例 |
| Seedream 4.5 | typography_chinese | **行业第一档** | 4.5 官方明示"4K dense text" |
| Ideogram | typography_english | **保持高**, 但加注: 仅限拉丁字符 | 官方 Text and Typography 页 |
| DALL·E 3 | rewrite_risk = 1 | **加新维度** | 官方明示自动改写 |
| Recraft V4 | vector_native = 1 | **加新维度** | 唯一原生支持 SVG/vector 输出 |
| SD 3.5 | hard_token_limit = 77 | **加新维度** | 官方 model card |

### 2. `prompts/` 模板按模型差异化

- **FLUX 模板**: 删掉 negative; 加 `[SUBJECT, LOCATION, STYLE, CAMERA, LIGHTING, COLORS, EFFECT]` 顺序提示
- **MJ v7 模板**: 自然语句 + 末尾参数槽位 (`--ar`, `--s`, `--sref`); 提醒 V7 无 `::` 语法
- **SD 3.5 模板**: Style 优先 + 强烈支持 negative prompt; 标注"控制在 75 词以内"
- **DALL·E 3 模板**: 鼓励长描述; 提供 "I NEED ... DO NOT add any detail" 抑制改写选项
- **Ideogram 模板**: 句子式; 文字必加引号 + "all caps"/"title case" 描述
- **Seedream 模板**: 中文友好版本; 海报多层文本结构 (主标题/副标题/小字)
- **Recraft 模板**: style 字段先决定 raster vs vector; universal template 7 槽
- **Kling 模板**: 镜头语言放最前 (第一句); 一段一种 camera move

### 3. 文字渲染分组路由

skill 在路由"图中要写字"的需求时, 应优先级排序:

1. **英文/拉丁短词**: Ideogram > FLUX.2 > MJ v7 > Recraft > SD 3.5 > DALL·E 3
2. **英文长段落 / vector**: Recraft > FLUX.2 > Ideogram > 其他
3. **中文文字**: Seedream 4.5 / 即梦 远超其他; 第二档 Kling (但仅视频); 其他基本不可用
4. **logo / 矢量**: Recraft (唯一原生 vector); FLUX.2 / Ideogram 可生成像 vector 风格的 raster

### 4. negative_prompt 路由逻辑

应区分三档:
- **不支持 (FLUX, DALL·E 3, MJ-no-prompt)**: skill 必须把否定改写成肯定
- **支持但反对在主 prompt 中用否定 (Ideogram)**: 提取到 `negative_prompt` 字段, 主 prompt 改肯定句
- **官方推荐使用 (SD 3.5, Seedream, Recraft, Kling)**: 直接放 `negative_prompt` 字段

### 5. 中文输入路由

- 用户中文 prompt → 直接进 Seedream / 即梦 / Kling, 不翻译
- 用户中文 prompt → 进 FLUX / MJ / SDXL / Ideogram / Recraft / DALL·E 3 时, **必须先翻译成英文**
- DALL·E 3 中文 prompt 还要警惕 `content_policy_violation`, 翻译成英文反而更稳

### 6. 长度归一化

- SD 3.5 / SDXL: 控制 ≤ 75 词
- MJ v7: 主体 ≤ 60 词, 参数另起
- DALL·E 3: ≤ 4000 字符 (一般写不到)
- FLUX.2: 推荐 30-80 词 (尽管允许 32K)
- 其他: ≤ 200 词

## 引用

### Black Forest Labs / FLUX
- https://docs.bfl.ml/guides/prompting_guide_flux2
- https://docs.bfl.ml/guides/prompting_unified_building
- https://docs.bfl.ml/guides/prompting_unified_basics

### Midjourney
- https://docs.midjourney.com/docs/parameter-list
- https://docs.midjourney.com/docs/explore-prompting
- https://docs.midjourney.com/docs/text-generation
- https://updates.midjourney.com/v7-alpha/

### Stability AI / SD 3.5
- https://stability.ai/learning-hub/stable-diffusion-3-5-prompt-guide
- https://stability.ai/news/introducing-stable-diffusion-3-5
- https://huggingface.co/stabilityai/stable-diffusion-3.5-large

### OpenAI / DALL·E 3
- https://openai.com/index/dall-e-3/
- https://help.openai.com/en/articles/8555480-dall-e-3-api
- https://developers.openai.com/cookbook/articles/what_is_new_with_dalle_3/

### Ideogram
- https://docs.ideogram.ai/using-ideogram/prompting-guide
- https://docs.ideogram.ai/using-ideogram/prompting-guide/3-prompt-structure
- https://docs.ideogram.ai/using-ideogram/prompting-guide/4-handling-negatives
- https://docs.ideogram.ai/using-ideogram/prompting-tips/text-and-typography
- https://developer.ideogram.ai/api-reference/api-reference/generate-v3

### Seedream / 即梦 / Dreamina
- https://seed.bytedance.com/en/seedream4_5
- https://docs.byteplus.com/en/docs/ModelArk/1829186
- https://docs.byteplus.com/zh-CN/docs/ModelArk/1829186
- https://dreamina.capcut.com/resource/text-to-image-prompts

### Recraft
- https://www.recraft.ai/docs/best-practices/prompting-and-image-generation
- https://www.recraft.ai/docs/prompt-engineering-guide/introduction
- https://www.recraft.ai/docs/prompt-engineering-guide/prompt-templates/universal
- https://www.recraft.ai/docs/recraft-models/recraft-V3
- https://www.recraft.ai/docs/recraft-models/recraft-v4-1

### Kling (可灵)
- https://klingai.com/blog/kling-ai-prompt-guide
- https://kling-ai.com/quickstart/text-to-video-prompt-guide
- https://kling-ai.com/quickstart/how-to-choose-video-mode
