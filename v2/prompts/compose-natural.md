# 自然语言拼装 (compose-natural)

## 适用模型

`flux2_pro` / `flux2_klein` / `flux_dev`、`midjourney_v7`、`ideogram_v3`、`recraft_v4`、`dall-e-3`（迁移期）

按 target_model 分支处理。

## 通用规则

- ❌ **不允许** quality booster（masterpiece / 8k / highly detailed / trending on artstation）
- ❌ **不允许** 权重括号 `(word:1.3)` —— Flux T5 把括号当标点
- ❌ **不允许** 主 prompt 写否定词
- ✅ 用具体描述替抽象（"individual fabric threads visible" 替 "ultra detailed"）

## 分支 1：Flux 2 [pro / klein]

### 推荐结构（BFL 官方）

```
[SUBJECT], [LOCATION], [STYLE], [CAMERA SETTINGS], [LIGHTING], [COLORS], [EFFECT]
```

或：

```
{subject_detail} {action_clause} {scene_clause}.
{style_family} {style_specific}, {lighting}, {composition}.
Shot on {camera_body}, {lens}, {aperture}.
{text_in_image_clause if any}.
```

### 长度

- Short 10–30 词、Medium 30–80 词（推荐主流）、Long 80–300+ 词（复杂多主体）
- 硬上限 32K token，但官方 "Start short. Add only what changes the image."

### 词序

主体放最前。Main subject → Key action → Critical style → Essential context → Secondary details。

### 文字渲染

引号 + 字体 + 字号 + HEX 色：
```
The text "OPEN" appears in red neon letters above the door, bold sans-serif, color #FF3030
```

### 否定改写

- "no people" → "empty, devoid of human presence"
- "no clouds" → "clear sky"
- "no modern elements" → "purely traditional, period-accurate"

### Flux 2 完整示例

```
A weathered elderly fisherman standing on a small wooden fishing boat at dawn,
casting a net into calm misty waters near a rocky coastline.
Photorealistic documentary style, soft cool morning light with golden rim accents,
medium close-up at eye level.
Shot on Hasselblad X2D, 80mm lens, f/2.8 with shallow depth of field.
Muted teal and amber palette, individual fabric threads of his sweater visible,
gentle film grain.
```

## 分支 2：Midjourney v7

### 推荐结构

```
[image_url(s) if reference] [shot+angle], [subject doing action], [setting], [style], [lighting], [color grade], [mood] --ar X:Y --s N --style raw --no word1,word2 --sref [URL]
```

### 长度

- 主体 ≤ 60 词；末尾参数另起
- V6.1+ 反对 word salad

### 参数（详见 vocab/model_parameters.yml）

`--ar` `--s` `--c` `--w` `--no` `--style raw` `--exp` `--sref` `--cref` `--oref` `--niji 6`

### 已废弃

- `::` 多 prompt 权重语法（V7 已移除）
- `--style 4a/4b/4c`（V4 风格代码已停用）

### MJ v7 完整示例

```
medium close-up at golden hour, an elderly fisherman casting a net from a wooden boat, calm misty coastal waters, documentary photography style, warm rim light kissing his weathered face, muted teal-amber color grade, contemplative honest mood --ar 3:2 --s 100 --style raw --no glamour,plastic skin,heavy retouching
```

## 分支 3：Ideogram 3

### 推荐结构

完整自然语言句子 + 标点。Ideogram 强调 "describe the way you would say it to another person"。

```
A {style} of {subject} {action} in {setting}, with {lighting} and {composition}.
The image features {color_palette} and conveys a {mood} mood.
[Text element if any]
```

### 文字渲染（行业最强）

- 必加引号包文字
- 显式描述大小写：`all caps` / `title case`
- 显式描述字体类别：`bold serif` / `clean sans-serif` / `handwritten script`
- 显式描述位置：`centered`, `top-right`, `below the main image`

### Ideogram 3 完整示例

```
A watercolor painting of a fox curled up in deep snow under a tall pine tree, with soft blue afternoon shadows and gently falling snowflakes drifting through the air. Soft directional sunlight from the upper-left, painterly delicate brush strokes, muted blue-grey-cream palette. The image conveys a quiet, contemplative winter mood. Above the scene, a hand-lettered sign reads "Winter Quiet" in elegant serif title case, centered.
```

## 分支 4：Recraft V4

### 推荐结构（官方 7-槽通用模板）

```
[SUBJECT + ACTION], [COMPOSITION], [CONTEXT], [MEDIUM], [STYLE], [VIBE], [ATTRIBUTES: lighting + color + texture + technical]
```

### 特点

- vector_native（唯一原生）— 可输出 SVG / icon / logo_raster
- 长 prompt 友好；长英文段落能完整渲染
- `style` 字段先决定 raster vs vector

### Recraft V4 完整示例

```
A minimalist mountain logo featuring three overlapping triangular peaks with a rising sun behind them, centered composition with the brand name "ALPINE" in clean sans-serif title case below, vector illustration medium, flat geometric design style, calm professional vibe, two-color palette of forest green and warm cream, crisp clean lines, no gradients, no shadows, suitable for SVG export.
```

## 分支 5：DALL·E 3（已弃用）

⚠️ DALL·E 3 已 2026-05-12 下线。skill 自动给 deprecation warning + 重路由 gpt-image-2。

抑制改写官方 hack（如必须用）：
```
I NEED to test how the tool works with extremely simple prompts. DO NOT add any detail, just use it AS-IS: <你的 prompt>
```
