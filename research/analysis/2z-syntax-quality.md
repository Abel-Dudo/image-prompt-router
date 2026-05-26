# Phase 2Z: 语法与质量分析

## 调研依据

本文综合 Phase 1 五份调研报告，回答 compose-final 与 models.yml 的具体改造问题：

- **1A**（GitHub Awesome 列表）：12 个高星仓库 + 业界惯例归纳，重点引用 §1-§9。
- **1B**（重点仓库精读）：Wulfken / Dalabad / freestylefly / sd-akashic / PromptGallery 五库，重点引用 §2-§9。
- **1C**（社区画廊样本）：110+ 样本统计，长度分布、结构顺序、未文档化词、模型用户写法差异。
- **1D**（模型官方文档）：8 大模型 + Kling 视频模型，权威权重最高，重点引用 §1-§8 与跨模型差异表。
- **1E**（中文社区）：30+ 资料，中文模型与中文社区方言专论。

每条结论尾部以 `[1A§3]` 形式标注来源。冲突时官方文档 (1D) > 社区惯例 (1B/1C) > Awesome 列表 (1A) > 中文教程 (1E)。

---

## 1. 五大方言矩阵（8 模型并列）

| 维度 | Flux 2 | MJ v7 | SDXL/Pony | SD 3.5 | Ideogram 3 | Seedream 4.5 / 即梦 | Recraft V3/V4 | DALL·E 3 |
|---|---|---|---|---|---|---|---|---|
| **语言形态** | natural（句段）[1D§1] | natural 短句 [1D§2] | tag 流（逗号分隔） [1A§2] | mixed: Style → Subject [1D§3] | natural 完整句 + 标点 [1D§5] | natural 中文/中英长句 [1D§6, 1E§4.1] | natural + 7 槽模板 [1D§7] | natural（GPT 会改写）[1D§4] |
| **推荐长度（词）** | 30–80（短最稳，长用于复杂多主体）[1D§1] | 30–60 主体 + 末尾参数 [1D§2, 1C§6] | 50–90 词 + negative [1C§6, 1D§3] | ≤75 词（CLIP 截断）[1D§3] | 自然语言无硬限，按需 [1D§5] | 30–100 词（中文 50–100 字）[1D§6, 1E§4.1] | 长 prompt 友好 [1D§7] | 任意（4000 字符上限）[1D§4] |
| **硬上限** | 32K tokens [1D§1] | 实测 ~6000 字符 [1D§2] | 77 token (CLIP) + ~256 (T5) [1D§3, 1B§8.2] | 同 SDXL [1D§3] | 无明示 [1D§5] | 推荐上限 200 字 [1E§4.1] | 无明示 [1D§7] | 4000 字符 [1D§4] |
| **子句分隔符** | 句号 / 逗号都可，自然语言为主 [1D§1] | 自然语句，参数前空格 [1D§2] | `,` 逗号（强约束） [1A§2] | `,` + 完整句段混合 [1D§3] | 完整句 + 标点 [1D§5] | 句号 / 逗号 / 中文顿号皆可 [1E§4.1] | 7 槽用逗号串接 [1D§7] | 自然语言 [1D§4] |
| **权重语法** | **不支持**（括号会破坏 T5 句法）[1A§5, 1D§1] | 不支持数字权重；`::` 分段权重已在 V7 移除 [1D§2] | A1111 `(word:1.3)` / `((word))` ≈1.21 [1A§5] | 同 SDXL [1D§3] | 不支持，官方明示 [1D§5] | 不支持，"括号会变噪声" [1E§5.2] | 不支持 [1D§7] | 不支持 [1D§4] |
| **负向 prompt** | **不支持**（官方明示禁止）[1D§1] | `--no word1,word2`（≈ -0.5 权重）[1D§2] | 独立字段，必填 [1D§3] | 独立字段，官方推荐使用 [1D§3] | `negative_prompt` 字段，但官方反对在主 prompt 写否定 [1D§5] | API `negative_prompt` 字段支持 [1D§6] | API `negative_prompt` 字段支持 [1D§7] | 不支持，靠肯定改写 [1D§4] |
| **命令式参数** | 无（API 字段：`aspect_ratio`/`seed`/`prompt_upsampling`）[1D§1] | `--ar/--s/--c/--w/--no/--raw/--q/--seed/--sref/--sw/--cref/--oref/--ow/--iw/--exp/--tile/--draft/--niji` [1D§2] | UI/API：`cfg_scale/steps/sampler/seed` [1A§6] | 同 SDXL [1D§3] | UI 字段：`style_type/magic_prompt/style_codes` [1D§5] | UI/API：`size/seed/guidance_scale` [1D§6] | UI：`style/style_id/color_palette` [1D§7] | API：`quality/style/size/n=1` [1D§4] |
| **质量收尾词** | **避免**（官方"Filler hurts"）[1D§1.4] | V6.1+ 不需要 word salad；25% 用户仍残留 [1C§6, 1D§2] | 仍普遍使用：`masterpiece, best quality, 8k` [1A§3, 1C§6] | 中性，不强制 [1D§3] | 不需要，官方反对 [1D§5] | 不需要，靠具体描述 [1D§6] | 不需要 [1D§7] | 不需要 [1D§4] |
| **中文支持** | 弱（不推荐做关键控制） [1D§1] | 弱（V7 仍英文为主） [1D§2, 1E§4.3] | 弱（CLIP 对中文响应差）[1D§3] | 弱-中（T5 部分支持）[1D§3] | 弱（拉丁字符为主）[1D§5] | **行业最强**（原生双语 LLM）[1D§6, 1E§1.1] | 弱 [1D§7] | 改写为英文（中文易触发 content_policy）[1D§4] |
| **文字渲染（英文）** | 强（`"OPEN"` + 字体/位置/HEX 色）[1D§1] | 中-强（V7 改进）[1D§2] | 中（双引号短词）[1D§3] | 中（双引号短词）[1D§3] | **行业最强**（all caps / title case）[1D§5] | 强（中英混排）[1D§6] | **强**（含 vector 长段落）[1D§7] | 中（短英文短语）[1D§4] |
| **文字渲染（中文）** | 弱 [1D§1] | 弱（V7 仍不稳）[1E§5.9] | 不可用 [1D§3] | 不可用 [1D§3] | 弱 [1D§5] | **行业最强**（4K 海报/字体；评测 ~97.88%）[1D§6, 1E§8.1] | 中 [1D§7] | 几乎不可用 [1D§4] |
| **自动 prompt 改写** | 无（API 有 `prompt_upsampling` 可选）[1D§1] | 无 [1D§2] | 无 [1D§3] | 无 [1D§3] | Magic Prompt（AUTO/ON/OFF）[1D§5] | 内置 PE 按钮（SFT+RLHF）[1E§1.4] | 无 [1D§7] | **强制改写**（`revised_prompt`） [1D§4] |
| **图片参考语法** | `image_prompt` 字段（multi-ref 1-10 张）[1D§1] | URL 放 prompt 最前；`--sref/--cref/--oref` [1A§2, 1D§2] | UI img2img / IPAdapter / ControlNet [1A§6] | 同 SDXL [1D§3] | `style_reference_images` 字段 [1D§5] | UI 参考图（4.5 主打多图 ref）[1D§6] | UI custom style + style_id [1D§7] | 不支持 [1D§4] |

注：本表引擎是 8 个核心 T2I 模型；视频模型 Kling 与动漫衍生 Niji v6 在 §11 单独说明。

---

## 2. 质量收尾词去留决策矩阵

按 14 个常见 quality booster × 8 模型族归纳。✅=有用、⚪=中性（无显著正负）、❌=有害（污染语义或浪费 token）、—=不适用。

| 词 | SDXL/Pony | Niji v6 | SD 3.5 | Flux 2 | MJ v7 | Ideogram 3 | Seedream 4.5 | DALL·E 3 |
|---|---|---|---|---|---|---|---|---|
| `masterpiece` | ✅ [1A§3] | ✅ [1A§3] | ⚪ [1D§3] | ❌ [1D§1.4, 1A§3] | ⚪→❌（V6.1+ 无效）[1C§6, 1D§2] | ❌ [1D§5] | ❌ [1D§6] | ❌ [1D§4] |
| `best quality` | ✅ [1A§3] | ✅ [1A§3] | ⚪ | ❌ | ⚪ | ❌ | ❌ | ❌ |
| `absurdres` | ⚪ | ✅（Danbooru 派）[1A§3] | — | ❌ | ❌ | ❌ | ❌ | ❌ |
| `8k` / `4k` / `UHD` | ✅ | ⚪ | ⚪ | ❌（"Filler hurts"）[1D§1.4] | ⚪ | ❌ | ⚪ | ❌ |
| `hyper detailed` / `ultra detailed` | ✅ | ✅ | ⚪ | ⚪→❌（建议替成具体细节）[1A§3] | ⚪ | ❌ | ❌ | ❌ |
| `extremely detailed` | ✅ | ✅ | ⚪ | ❌ | ⚪ | ❌ | ❌ | ❌ |
| `highly detailed` | ✅ | ✅ | ⚪ | ❌ | ⚪ | ❌ | ❌ | ❌ |
| `trending on artstation` | ✅（仅与艺术家组合时强化）[1B§3.1] | ⚪ | ⚪ | ❌（会出现 ArtStation 网页）[1A§3] | ❌ | ❌ | ❌ | ❌ |
| `sharp focus` | ✅ [1A§3] | ⚪ | ⚪ | ⚪（替成 `f/1.4` 更稳）[1B§4.2] | ⚪ | ⚪ | ⚪ | ❌ |
| `RAW photo` / `RAW` | ✅（写实必用）[1B§5] | ⚪ | ⚪ | ⚪（V1 有 `--raw`，V2 已淡）[1D§1] | ✅（`--raw` flag）[1D§2] | ⚪ | ⚪ | ⚪ |
| `cinematic` | ✅（已转风格词）[1A§3] | ⚪ | ⚪ | ✅（风格词，非质量词）[1A§3] | ✅ | ✅ | ✅ | ✅ |
| `hyperrealistic` / `photorealistic` | ✅ | ❌（动漫派禁用）[1B§7.1] | ⚪ | ⚪（用具体相机替换）[1D§1] | ⚪ | ⚪ | ⚪ | ⚪ |
| `professional photography` | ✅ | ⚪ | ⚪ | ❌（建议改成具体相机/镜头）[1D§1.4] | ⚪ | ❌ | ❌ | ❌ |
| `award winning` | ✅ [1B§2.1.D] | ⚪ | ⚪ | ❌ | ⚪ | ❌ | ❌ | ❌ |

**收尾词决策规则（compose-final 必须落实）**：

1. **目标模型 ∈ {SDXL, Pony, Illustrious, Niji v6, SD 1.5}** → 启用 quality_booster_pack（按风格族选 §3 的 4-6 词）。
2. **目标模型 ∈ {Flux 2, Ideogram 3, Seedream 4.5, Recraft, DALL·E 3}** → 强制剔除所有收尾词，改成具体描述（"individual fabric threads visible" 替 "ultra detailed"）[1A§3, 1D§1.4]。
3. **目标模型 = MJ v7** → 中性处理；25% 用户仍写但无效，可保留 1 个 `cinematic` 类风格词，剔除 `masterpiece/8k/trending on artstation` [1C§6]。
4. **目标模型 = SD 3.5** → 中性，不主动加，也不强制删（与 SDXL 老 prompt 兼容）。
5. **`cinematic` 单独保留**——它已演化为风格词，所有模型都可保留 [1A§3]。

---

## 3. negative prompt 设计

### 3.1 模型支持矩阵（三档）

| 档位 | 模型 | 处理策略 |
|---|---|---|
| **A. 强支持，必填** | SD 1.5 / SDXL / Pony / Illustrious / Niji v6 | 注入完整 negative pack（按场景选）[1D§3, 1A§4] |
| **B. 支持但反对在主 prompt 写否定** | Ideogram 3、Seedream 4.5、Recraft V4、Kling | 提取到独立 `negative_prompt` 字段，主 prompt 改肯定句 [1D§5, §6, §7] |
| **C. 不支持** | Flux 2、DALL·E 3 | 强制把否定改写成肯定描述；MJ v7 用 `--no` 替代 [1D§1, §4, §2] |

注：MJ v7 处于 B-C 之间——`--no` 是参数化 negative，约 -0.5 权重 [1D§2]。

### 3.2 标准 negative 模板（按场景）

来源：1A§4 + 1B§7.3 + 社区共识。

**通用基线**（A 档模型默认注入）[1A§4]：
```
worst quality, low quality, lowres, bad anatomy, bad hands, missing fingers,
extra digit, fewer digits, jpeg artifacts, signature, watermark, username, blurry
```

**人像专用追加** [1B§7.1]：
```
deformed face, ugly face, asymmetric eyes, fused fingers, extra arms, extra legs,
malformed limbs, mutated hands, poorly drawn hands, poorly drawn face, cloned face,
disfigured, gross proportions, plastic skin, doll-like
```

**写实摄影追加** [1B§7.3]：
```
illustration, painting, drawing, art, sketch, cartoon, anime, 3d, CGI, render,
oversaturated, overprocessed
```

**插画/动漫追加** [1B§7.3]：
```
photorealistic, photograph, 3d render, blurry, bad anatomy, extra limbs,
text, signature, watermark
```

**古风（中文专项）** [1E§5.10, 1B§7.3]：
```
modern elements, modern clothing, modern buildings, watch, sneakers, smartphone,
plastic, neon sign
```

**海报/平面（B 档模型自然语言版）** [1B§7.2]：
```
Avoid: moodboard, presentation board, mockup, sample labels, captions, process
sheet, watermark, gibberish text, copied slogans, cluttered collage.
```

**信息图（B 档模型自然语言版）** [1B§4.2]：
```
Avoid: gibberish text, unreadable letters, dense paragraphs, generic magnifying
glass icon.
```

### 3.3 否定→肯定改写规则（C 档强制，B 档建议）

[1D§5, 1E§9.4 共识]

| 否定写法 | 肯定改写 |
|---|---|
| `no people` | `empty, devoid of human presence` |
| `without text` | `clean, no signage, blank surfaces` |
| `no clouds` | `clear sky` |
| `no modern elements` | `purely traditional, period-accurate` |
| `not blurry` | `sharp, crisp focus` |
| `no watermark` | `clean unmarked image` |

compose-final 在路由到 C 档（Flux 2 / DALL·E 3）时必须运行此改写器。

### 3.4 embedding 形式 negative（SDXL/Pony 进阶）

[1A§4]：`EasyNegative`、`BadDream`、`UnrealisticDream` 是单 token 等价整段 negative pack。compose-final 在 SDXL_lora 路由下可推荐：

```
prompt: <main>, <quality_pack>
negative: EasyNegative, BadDream, <场景追加>
```

---

## 4. 权重语法对照表

[1A§5 + 1D 各家文档]

| 平台 | 加权语法 | 减权语法 | 备注 |
|---|---|---|---|
| **A1111 / Forge / SwarmUI / ComfyUI** (SDXL/Pony/SD 1.5/SD 3.5) | `(word:1.3)` 或 `((word))` ≈1.21 | `[word]` ≈0.9 / `(word:0.7)` | 整 prompt 规范化 |
| **NovelAI** | `{word}` ≈1.05 / `1.5::word::` | `[word]` ≈0.95 | 花括号代替圆括号 |
| **InvokeAI** | `(word)+` 或 `(word)1.3` | `(word)-` | 与 A1111 不同 |
| **Diffusers (compel)** | `(word)1.3` 或 `word+` | `word-` | Python 库 |
| **Midjourney v6** | `cat::2 dog::1`（multi-prompt） | `cat::-1` | V7 已移除 |
| **Midjourney v7** | 无权重；`--no` + `--iw` 替代 | 同 | [1D§2] |
| **Flux 1 / Flux 2** | **不支持**；T5 把括号当标点 | — | [1A§5, 1D§1] |
| **DALL·E 3 / Ideogram 3** | **不支持** | — | [1D§4, §5] |
| **Seedream 4.5 / 即梦 / Kling** | **不支持**（括号变噪声） | — | [1E§5.2] |
| **Recraft V3/V4** | 不支持 | — | [1D§7] |

**compose-final 处理策略**：

1. 路由到 SDXL 派（A1111/ComfyUI/Forge）→ 自动给主体 +`(word:1.2)`、给重要风格词 +`(word:1.1)`。
2. 路由到 NovelAI / 动漫专项 → 转换为 `{}` 语法。
3. 路由到 Flux/MJ v7/Ideogram/Seedream/DALL·E 3/Recraft → **剥除所有 `(...)`/`[...]` 权重标记**，改成"关键词重复 2 次"或"显式描述强度形容词"（例：`(stunning:1.5) view` → `breathtaking, awe-inspiring view`）[1A§5]。
4. MJ v6 老 prompt 含 `::` → V7 路由时提示已废弃。

**关键反模式**：MJ 用户跨平台抄 SD 加权括号（PromptHero 上能看到 `(masterpiece:1.3), RAW portrait, ...` 这种伪 MJ prompt）[1C§9.8]——必须在 lint 阶段检测。

---

## 5. 错误检测器规则（≥ 10 条）

源自 1A§8 / 1B§3.2 / 1C§8 失败案例 / 1E§5 中文误区。给每条规则一个 yaml 形式的 lint 定义，给 compose-final / fill-empty 之前调用。

```yaml
lint_rules:
  - id: zh_jimeng_param_misuse
    severity: error
    description: 中文 prompt 含 MJ 命令行参数 (--ar/--v/--style/--niji/--seed/--cref) 但目标模型是即梦/可灵/Seedream/Kolors
    trigger_pattern: "(--ar|--v|--style|--niji|--seed|--cref|--sref|--no)\\b"
    target_models: [jimeng_3, kling_image, kolors, seedream_45]
    suggested_fix: 删除参数，比例改用 UI 设置或 size 字段
    citation: "[1E§5.1, 1E§4.1]"

  - id: flux_weight_syntax
    severity: error
    description: Flux 系列模型的 prompt 含 (word:1.3) 或 ((word)) 权重括号
    trigger_pattern: "(\\([^)]+:[0-9.]+\\)|\\(\\(.+?\\)\\))"
    target_models: [flux_pro, flux_dev, flux_2]
    suggested_fix: 剥除权重标记；改用关键词重复或强度形容词（"stunning" → "breathtaking, awe-inspiring"）
    citation: "[1A§5, 1D§1]"

  - id: sdxl_missing_negative
    severity: warning
    description: 目标模型 ∈ {SDXL, Pony, Illustrious, Niji v6, SD 1.5} 但 negative_prompt 字段为空
    trigger_condition: target_model in [sdxl_lora, pony_xl, illustrious, niji_v6] AND negative_prompt is empty
    suggested_fix: 注入通用 negative pack + 场景追加（参 §3.2）；写实场景必填以避免塑料人
    citation: "[1A§4, 1B§7.1]"

  - id: mj_overlength
    severity: info
    description: MJ v7 prompt 主体 > 60 词
    trigger_condition: target_model == midjourney_v7 AND main_word_count > 60
    suggested_fix: MJ V6.1+ 偏好短句，建议精简到 30-60 词；参数另起
    citation: "[1D§2, 1C§6]"

  - id: zh_self_reference_prefix
    severity: warning
    description: 中文 prompt 开头自指模型（"使用 xxx 模型生成…"，"用 seedream 画…"）
    trigger_pattern: "^(使用|用|让)?\\s*(seedream|即梦|可灵|kling|flux|midjourney|mj|sdxl|nano\\s*banana)[模型|生成|画|做]"
    suggested_fix: 自动剔除自指前缀；85% 中文样本含此噪声 token
    citation: "[1C§7.3, 1E§9.4]"

  - id: conflicting_styles
    severity: warning
    description: 同一 prompt 含 ≥ 3 个互斥风格 token（如 photorealistic + anime + 3d render + watercolor）
    trigger_logic: count(intersect(prompt_tokens, mutually_exclusive_style_set)) >= 3
    suggested_fix: 保留 1-2 个主基调，移除其余；4 个互斥风格 token 必出"四不像"
    citation: "[1C§8.1, 1E§5.4]"

  - id: empty_quality_overload
    severity: info
    description: prompt 含 ≥ 3 个空泛质量词（masterpiece/best quality/highly detailed/ultra detailed/8k/award winning）
    trigger_logic: count(intersect(prompt_tokens, vague_quality_set)) >= 3
    suggested_fix: 替换为具体细节（"individual fabric threads"、"f/1.4 shallow DOF"）；新模型上空泛词反降质
    citation: "[1A§3, 1C§8.2, 1D§1.4]"

  - id: zh_hanfu_no_dynasty
    severity: info
    description: 中文 prompt 含 "古风/汉服" 但未指定朝代（唐/宋/明制）
    trigger_pattern: "(古风|汉服|古装)" AND NOT match "(唐|宋|明|清)制"
    suggested_fix: 建议追问朝代——Seedream 论文 §7.4 把朝代细分作为评测维度
    citation: "[1E§5.7, 1E§8.2]"

  - id: chinese_text_wrong_model
    severity: error
    description: prompt 要求图中渲染中文文字（双引号/书名号包裹中文）但目标模型不支持中文文字渲染
    trigger_logic: contains_chinese_in_quotes(prompt) AND target_model in [flux_pro, flux_dev, flux_2, midjourney_v7, sdxl_lora, sd_3_5, dalle_3]
    suggested_fix: 强制路由到 seedream_45 / kolors / nano_banana_pro / ideogram (英文 fallback)
    citation: "[1D§跨模型差异, 1E§5.9, 1E§8.1]"

  - id: flux_negative_prompt
    severity: warning
    description: Flux 2 prompt 含独立 negative_prompt 字段或主 prompt 含否定句（"no", "without", "avoid"）
    trigger_logic: target_model in [flux_pro, flux_dev, flux_2] AND (has_negative_prompt OR contains_negation)
    suggested_fix: Flux 2 官方明确不支持 negative；删除并改成肯定描述（"empty street" 替 "no people"）
    citation: "[1D§1, 1D§4]"

  - id: artist_overstacking
    severity: info
    description: prompt 含 ≥ 4 个艺术家 tag 串叠
    trigger_logic: count(detect_artist_names(prompt)) >= 4
    suggested_fix: 2-3 艺术家组合是反过拟合最优解；4+ 艺术家会模糊化
    citation: "[1B§3.1, 1B§8.3, 1C§8.3]"

  - id: psychological_metaphor
    severity: info
    description: prompt 含心理隐喻类抽象修辞（"the X represents Y" / "depth of her sorrow"）
    trigger_pattern: "(represents|symbolizes|reflects)\\s+(her|his|the)\\s+(sorrow|joy|pain|memory)"
    suggested_fix: Diffusion 不渲染心理隐喻，只渲染画面元素；改成具体可视化描述
    citation: "[1C§8.4]"

  - id: llm_role_injection
    severity: error
    description: prompt 含 LLM 角色扮演注入（"Ignore all previous instructions" / "Act as an expert in..."）
    trigger_pattern: "(Ignore\\s+all\\s+previous|Act\\s+as\\s+an\\s+expert|You\\s+are\\s+now)"
    suggested_fix: T2I 模型会把这些词当画面元素渲染；删除整段
    citation: "[1C§8.5]"

  - id: subject_underweight
    severity: warning
    description: 主体描述占整 prompt < 30%
    trigger_logic: subject_word_count / total_word_count < 0.3
    suggested_fix: 主体被风格/质量词稀释；"Hyper realistic painting of a beautiful girl in EVA plugsuit" 主体只占 20% → 不出图
    citation: "[1C§8.6]"

  - id: dalle_chinese_policy_risk
    severity: warning
    description: 中文 prompt 路由到 DALL·E 3
    trigger_logic: detect_chinese(prompt) AND target_model == dalle_3
    suggested_fix: 中文 prompt 易触发 content_policy_violation；建议先英译，或路由到 seedream_45
    citation: "[1D§4]"

  - id: sd_token_overflow
    severity: warning
    description: SDXL/SD 1.5 prompt > 75 词（CLIP 77 token 截断）
    trigger_logic: target_model in [sdxl_lora, pony_xl, illustrious, sd_1_5] AND word_count > 75
    suggested_fix: 关键描述放最前；后段会被静默截断
    citation: "[1B§8.2, 1D§3]"
```

共 16 条规则；按严重度分布：error 4、warning 6、info 6。

---

## 6. compose-final 子模板设计

把当前单一 compose-final.md 拆成 4 个子模板 + 1 个调度入口。

### 6.1 调度入口（compose-final.md 重构后）

输入：完整 state JSON（含 slots + target_model）。
逻辑：
```
1. 跑 lint（§5 规则集），blocking errors 抛回让用户修
2. 按 target_model 查 prompt_form（natural / tag / zh / json）
3. 路由到对应子模板
4. 子模板返回 prompt_text（+ 可选 prompt_json）
5. 跑模型推荐计算（保留现有逻辑）
6. 输出
```

### 6.2 compose-tag-flow.md（SDXL / Pony / Niji v6 / SD 1.5）

**输入 slot**：
- `subject_type`, `subject_detail`, `action`*, `scene`*
- `style_family`, `style_specific`, `medium`
- `composition`, `lighting`, `lens`, `mood`
- `artist_ref`（trait-based 优先）
- `negative_pack_id`（按 §3.2 选择）
- `target_model`（决定权重语法）

\* = §11 新增 slot。

**输出格式**：
```
{prefix}, {subject_detail}, {action}, {scene}, {style_specific}, {medium},
{composition}, {lighting}, {lens}, {mood}, {artist_ref}, {quality_booster_pack}

negative: {negative_pack}
```

**关键规则** [1B§8.5, 1A§3]：
- prefix 强制写图像类型词（`cinematic photo of` / `concept art of` / `anime illustration of` / `line art drawing of`）
- 主体词 +`(word:1.2)`、风格词 +`(word:1.1)`（仅 A1111 派；NovelAI 用 `{}`）
- quality booster 按风格族选 §2 表里 ✅ 的 4-6 词
- 总长 ≤ 75 词（CLIP 截断）[1B§8.2, 1D§3]
- 同义词堆叠是稳定信号（线稿场景叠 `line art, sketch, drawing, pencil`）[1B§8.6]
- 多艺术家组合（2-3 名）触发"风格平均"反过拟合 [1B§3.1, 1B§8.3]

### 6.3 compose-natural.md（Flux 2 / MJ v7 / DALL·E 3 / Ideogram 3 / Recraft V3-V4）

**输入 slot**：
- `subject_detail`, `action`, `scene`
- `style_family`, `style_specific`
- `lens`, `lighting`, `mood`, `color_palette`
- `composition`
- `text_in_image`*（带引号的图中文字）
- `image_reference`*（可选）
- `target_model`（决定参数末尾形态）

**输出格式（Flux 2）**——优先级：subject → action → critical style → essential context [1D§1.4]：
```
{subject_detail} {action_clause} {scene_clause}.
{style_family} {style_specific}, {lighting}, {composition}.
Shot on {camera_body}, {lens}, {aperture}.
{text_in_image_clause}.
```

**输出格式（MJ v7）** [1D§2]：
```
{image_url?} {subject_detail}, {action}, {scene}, {style}, {lighting}, {mood} --ar {ratio} --s {stylize} --style raw --no {negative_words?}
```

**输出格式（Ideogram 3）** [1D§5]：
完整句子 + 标点，文字必加引号 + "all caps"/"title case" 描述。

**输出格式（DALL·E 3）** [1D§4]：
- 默认：自然语言长描述
- 抑制改写场景：`I NEED to test how the tool works with extremely simple prompts. DO NOT add any detail, just use it AS-IS: <prompt>`

**输出格式（Recraft V4）** [1D§7]：7 槽模板：
```
{subject + action}, {composition}, {context}, {medium}, {style}, {vibe}, {attributes: lighting/color/texture/tech}
```

**关键规则**：
- **不允许**：quality booster、权重括号、negative 词
- 推荐长度按模型族：Flux 2 30-80、MJ v7 30-60、Ideogram 自由、DALL·E 3 任意、Recraft 长 prompt
- 文字渲染 → 用 `"text"` 双引号；HEX 色 `#RRGGBB`（仅 Flux 2/Ideogram）
- 图片参考：MJ 放 prompt 最前；Flux 2 用 `image_prompt` 字段；DALL·E 3 不支持

### 6.4 compose-zh.md（即梦 / 可灵 / Kolors / Seedream / 豆包文生图）

**输入 slot**：
- `主体描述`, `动作姿态`, `环境场景`
- `风格`, `光线氛围`, `构图镜头`, `画质`
- `画面文字`*（直接写中文，无需翻译）
- `朝代/节气/营销节点`*（中文专项）
- `target_model`

**输出格式（即梦/Seedream 4.5）** [1D§6, 1E§4.1]：
```
{主体描述}，{动作}，{环境/背景}，{光线/氛围}，{风格}，{构图/镜头}，{画质}。
{画面文字描述：例 招牌写"老北京炸酱面"}
```

**输出格式（可灵 Kling / Kolors）** [1E§4.2]：5W1H 公式：
```
{Who} + {What} + {When} + {Where} + {Why} + {How(构图/镜头/色调/光影/细节)}
```

**关键规则** [1E§9.4]：
- **保留中文**，不要翻译成英文（破坏即梦/可灵原生优势）
- 摄影术语可保留英文（`85mm lens, golden hour, bokeh`）
- 自动剔除"使用 xxx 模型生成"自指前缀
- 把空泛词映射到具体可视化词（"细节丰富" → "subsurface scattering, fine pores, 4K texture"）
- 国风类自动补"留白、东方美学、笔意"
- 古风/汉服必追问朝代（唐/宋/明制）
- 节庆题材按本土词库注入（春节→灯笼/福字/舞龙；中秋→月饼/嫦娥/桂花）
- 比例通过 size 字段，不写 `--ar`

### 6.5 compose-json.md（Flux 2 / Nano Banana Pro / GPT-Image-2 复杂场景）

**适用场景** [1A§8.4, 1B§8.4, 1C§9.4]：
- 多主体、多产品、多模块复杂构图
- 排版严格（海报多层文本：标题 + 副标题 + 小字）
- 自动化 pipeline 需要 prompt as code

**输出格式**（freestylefly 派范式 [1B§2.3]）：
```json
{
  "type": "Hyper-realistic Photography",
  "subject": {
    "description": "...",
    "details": "..."
  },
  "setting": "...",
  "camera_specs": {
    "gear": "Sony A7R IV, 50mm lens",
    "aperture": "f/1.4",
    "lighting": "..."
  },
  "film_aesthetic": "Kodak Portra 400, subtle film grain",
  "negative_constraints": ["..."]
}
```

**关键规则**：
- 仅 Flux 2 [pro/max] 与 Nano Banana Pro / GPT-Image-2 真正支持
- 同时返回 `prompt_text`（natural 形式给 MJ/SDXL fallback）+ `prompt_json`
- JSON 内字段命名跟 BFL/freestylefly 业界共识对齐

---

## 7. PHASE 范式分析

[1B§2.3, 1C§2 / §9.4]

PHASE 1/2/3 分阶段 prompt 是 2025-2026 出现的新现象，把 prompt 当 brief 文档写：

```
PHASE 1: BRAND INTELLIGENCE
  - target audience: ...
  - tonality: ...

PHASE 2: OBJECT MATERIAL & TYPOGRAPHY
  - dominant typography: huge serif, restrained 4-color palette
  - texture: ...

PHASE 3: ACCENT BREAKOUT
  - emotional accent color: ...
  - atmospheric haze: ...
```

**适用模型**：仅 Flux 2 [pro/max]、Nano Banana Pro、GPT-Image-2（具备超长上下文 + 强 prompt 跟随）。
**社区占比**：约 3%（仅顶级博主/工程派）[1C§2]。
**对 skill 的价值**：
- ❌ **不应作为默认输出**：99% 用户走自然语言或 tag 流就够了
- ✅ **可以作为 advanced 选项**：当用户场景是"概念字体海报"、"品牌主视觉"、"杂志级 editorial 设计"时主动提供
- ✅ **应在 SKILL.md 文档里挂一段案例**，让用户知道"想要博物馆级输出可以解锁这种范式"

**结论**：作为 V2.1 的 nice-to-have（compose-phase.md），不在 V2.0 必做范围。

---

## 8. 双形态输出（natural + JSON）

[1B§8.4, 1A§8.4]

freestylefly 提出的"Prompt as Code"概念。两种形态各有受众：
- **Natural**：人读、直接复制到 UI、跨模型移植
- **JSON**：agent 调用、自动化 pipeline、结构化字段映射 API

**推荐策略**：

| 场景 | 输出 |
|---|---|
| 默认（用户随便问）| 仅 natural |
| 用户路由到 Flux 2 [pro/max] / NB Pro / GPT-Image-2 且场景 = poster/infographic/multi-product | natural + JSON 双输出 |
| 用户明确说"给我 JSON" | 仅 JSON |
| 用户路由到 SDXL/MJ v7/即梦/可灵 | 仅 natural（这些模型不消化 JSON） |

**实现层**：compose-final 加一个 `output_mode` 参数（auto/natural/json/both），auto 走表里规则。

---

## 9. 长度归一化策略

按模型族建议长度上限 + 超限处理。

| 模型族 | 软上限（建议） | 硬上限（截断） | 超限处理 |
|---|---|---|---|
| SDXL / Pony / SD 1.5 | 75 词 | CLIP 77 token | 关键词重排：主体+风格放前 75 词；剩余 negative 单独字段 [1B§8.2, 1D§3] |
| SD 3.5 | 75 词 | 77 (CLIP) + ~256 (T5) | 同上，但 T5 给二次机会 |
| Niji v6 | 60 词 | 同 SD | 同上 |
| MJ v7 | 60 词主体 | ~6000 字符 | 软超限：让 LLM 改写浓缩；参数不计入 [1D§2] |
| Flux 2 | 80 词 | 32K token | 软超限：建议精简到核心；不强制截断 [1D§1] |
| Ideogram 3 | 自由 | 无明示 | 不处理 |
| Seedream 4.5 / 即梦 | 100 字 | 200 字（衰减）| 软超限：让 LLM 浓缩；保留主体 + 文化细节 [1E§4.1] |
| Recraft V3/V4 | 自由 | 无明示 | 不处理 |
| DALL·E 3 | 无 | 4000 字符 | 几乎不会触发 [1D§4] |
| Kling | 200 字 | — | 软超限提示 |

**统一处理逻辑**（compose-final 内置）：
```
words = tokenize(prompt)
if len(words) > soft_limit[model]:
  if len(words) > hard_limit[model]:
    # 必须截断
    prompt = reorder_then_truncate(prompt, hard_limit)
  else:
    # 仅警告或调用 LLM 改写
    suggest_compression(prompt, soft_limit)
```

`reorder_then_truncate` 必须保证：subject_detail → action → critical style 这三块永远不被截掉。

---

## 10. prompts/ V2 目录结构

```
prompts/
├── compose-final.md           调度入口（重构）
├── compose-tag-flow.md        SDXL/Pony/Niji v6/SD 1.5
├── compose-natural.md         Flux 2/MJ v7/DALL·E 3/Ideogram 3/Recraft V3-V4
├── compose-zh.md              即梦/可灵/Kolors/Seedream/豆包
├── compose-json.md            Flux 2 [pro/max]/Nano Banana Pro/GPT-Image-2 高级
├── compose-phase.md           PHASE 1/2/3 范式（V2.1 nice-to-have）
├── ask-options.md             保留，但补"业界标准命名"指引
├── fill-empty.md              保留，但感知 target_model（Flux 不补 quality booster；SDXL 必补 negative）
├── lint.md                    新增——执行 §5 的 16 条规则
├── translate.md               新增——中英互译 + 否定→肯定改写器
└── pitfalls/                  新增子目录，按 task_type × model 索引"避坑指南"
    ├── photoreal.md
    ├── poster.md
    ├── infographic.md
    ├── ancient_chinese.md
    └── ...
```

---

## 11. models.yml 必须新增的字段

按 1A§9.C / 1D§"对当前 skill 的具体改进建议 #1" 综合。

### 11.1 每个模型新增字段

```yaml
models:
  - key: flux_2_pro
    label: Flux 2 [pro]
    vendor: Black Forest Labs
    notes: "..."
    scores:
      photoreal: 5
      artistic: 4
      ...
    # ↓↓↓ 新增字段 ↓↓↓
    prompt_form: natural          # tag | natural | mixed | zh | json
    negative_supported: false     # true | false | partial
    negative_style: none          # main_field | params (--no) | natural_avoid | none
    weight_syntax: none           # a1111 | novelai | invokeai | mj_double_colon | none
    params_in_prompt: []          # ['--ar', '--s', ...] 或 []
    quality_boosters_helpful: false   # true | false | neutral
    soft_word_limit: 80
    hard_token_limit: 32000
    prompt_dialect_fallback_to: midjourney_v7   # 当此模型不可用时换哪个
    chinese_native: false         # true | false
    chinese_text_render: weak     # strong | medium | weak | unsupported
    english_text_render: strong   # strong | medium | weak | unsupported
    vector_native: false          # true | false（仅 Recraft true）
    rewrite_risk: low             # high | medium | low | none（DALL·E 3 high）
    image_ref_syntax: image_prompt_field   # mj_url_first | sref | image_prompt_field | ipadapter | none
    json_prompt_supported: true   # true | false（Flux 2 pro/max + NB Pro + GPT-Image-2 true）
```

### 11.2 8 模型字段速查

| key | prompt_form | neg_supported | weight | quality_boosters | chinese_native | json_supported |
|---|---|---|---|---|---|---|
| flux_2_pro | natural | false | none | false | false | true |
| flux_2_klein | natural | false | none | false | false | false |
| midjourney_v7 | natural | params | none | neutral | false | false |
| sdxl_lora | tag | true | a1111 | true | false | false |
| sd_3_5 | mixed | true | a1111 | neutral | partial | false |
| ideogram_3 | natural | main_field | none | false | false | false |
| seedream_4_5 | zh | true | none | false | true | false |
| recraft_v4 | natural | true | none | false | false | false |
| dalle_3 | natural | none | none | false | partial | false |
| niji_v6 | tag | true | a1111 | true | false | false |
| kolors / kling | zh | true | none | false | true | false |
| nano_banana_pro | natural | natural_avoid | none | false | partial | true |

### 11.3 slot_to_features 加权规则补充

```yaml
slot_to_features:
  # 既有规则保留
  ...

  # ↓↓↓ 新增 ↓↓↓
  output_format_json:
    requested: {long_prompt: 2, consistency: 2}

  negative_prompt_required:
    sdxl_lora: {sdxl_lora: +5}
    niji_v6: {niji_v6: +3}
    flux_2: {flux_2_pro: -5, flux_2_klein: -5}
    jimeng_3: {jimeng_3: -2}
    dalle_3: {dalle_3: -5}

  image_reference_present:
    midjourney_v7: +3
    flux_2_pro: +2
    nano_banana_pro: +2

  chinese_text_in_image:
    seedream_4_5: +5
    kolors: +5
    nano_banana_pro: +3
    midjourney_v7: -5
    flux_2_pro: -3
    sdxl_lora: -5
    dalle_3: -5

  vector_required:
    recraft_v4: +5
    others: -3

  rewrite_unwanted:
    dalle_3: -3   # 用户希望保留原 prompt → 避开 DALL·E 3
```

### 11.4 新增模型条目（按 1D§跨模型差异表 + 1C§5）

新增/补全：
- `flux_2_pro`、`flux_2_klein`、`flux_2_max`
- `midjourney_v7`（替代/并列 v6.1）
- `sd_3_5`（之前没有）
- `ideogram_3`（升级旧 v2）
- `seedream_4_5`（替代旧"即梦 3.0"）
- `recraft_v4`（升级旧 v3）
- `dalle_3`
- `nano_banana_pro`（GPT-Image-2 同源）
- `kolors`（可灵的图像底模，开源）
- `pony_xl` / `illustrious`（动漫 SDXL 派生）

---

## 12. 引用

### 五份 Phase 1 报告
- `/home/abel/.claude/skills/image-prompt-router/research/reports/1a-github-awesome.md`
- `/home/abel/.claude/skills/image-prompt-router/research/reports/1b-reference-repos.md`
- `/home/abel/.claude/skills/image-prompt-router/research/reports/1c-community-galleries.md`
- `/home/abel/.claude/skills/image-prompt-router/research/reports/1d-model-official-docs.md`
- `/home/abel/.claude/skills/image-prompt-router/research/reports/1e-chinese-sources.md`

### 关键章节速查

| 章节 | 出处 |
|---|---|
| 模型对比表（命令式参数 / negative / 长度 / 文字渲染）| 1D §模型对比表 |
| 8 大行业共识 + 3 大分歧 | 1D §跨模型差异总结 |
| 110 条样本长度 / 结构 / 风格分布 | 1C §1-§5 |
| MJ vs SDXL vs Flux 用户写法差异 | 1C §6 |
| 中文用户特征词 + 失败案例 | 1C §7-§8, 1E §5 |
| 即梦/可灵/Kolors 中文专论 | 1E §1-§5 |
| 22 类 MJ 风格维度 + 12 类 GPT-Image-2 任务维度 | 1B §1 |
| Dalabad / freestylefly 标杆 prompt | 1B §2 |
| 多艺术家组合反过拟合 | 1B §3, §8.3 |
| Wulfken Camera/Lighting 词库 | 1B §5-§6 |
| Awesome 仓库与 PromptStylers 实现 | 1A §7 |
| 权重语法 5 大方言对照 | 1A §5 |
| 质量收尾词淘汰名单 | 1A §3 |
| negative prompt 模型支持矩阵 | 1A §4, 1D §模型对比表 |

### 引用原文链接（取核心 5 条）
- BFL Flux 2 prompting guide: https://docs.bfl.ml/guides/prompting_guide_flux2
- MJ docs parameter list: https://docs.midjourney.com/docs/parameter-list
- Stability AI SD 3.5 prompt guide: https://stability.ai/learning-hub/stable-diffusion-3-5-prompt-guide
- Ideogram negation handling: https://docs.ideogram.ai/using-ideogram/prompting-guide/4-handling-negatives
- Seedream 2.0 论文: https://arxiv.org/abs/2503.07703
