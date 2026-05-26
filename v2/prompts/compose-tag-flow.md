# 标签流拼装 (compose-tag-flow)

## 适用模型

`sdxl_pony`、`niji_v6`、`sd_3.5_large`、SD 1.5

CLIP encoder（77 token 截断），需逗号分隔的标签流 + 独立 negative_prompt 字段 + A1111 权重语法。

## 输入 slot

```
target_model（决定权重语法/词序）
image_type_prefix
subject_type, subject_detail, action, scene
style_family, style_specific, medium
composition, lighting, camera_specs, mood
style_reference, dynasty
quality_booster_pack（按风格族自动选）
negative_prompt
```

## 输出格式

```
[image_type_prefix], [subject_detail (with weight)], [action], [scene],
[style_family / style_specific (with weight)], [(masterpiece:1.2), (best quality:1.1)],
[medium], [camera_specs / lens], [lighting], [composition], [mood],
[(focus_word:1.3) optional], [style_reference optional], [trending on artstation optional]

negative: [负向词 pack 全部] + [EasyNegative (SDXL embedding 可选)]
```

## 关键规则

### image_type_prefix（必补）

- 写实 → `cinematic photo of` / `RAW photo of`
- 概念 → `concept art of`
- 二次元 → `anime illustration of`
- 线稿 → `line art drawing of`

### 权重语法分支

| 引擎 | 加权 | 减权 |
|---|---|---|
| A1111 / ComfyUI / Forge / SwarmUI（SDXL/Pony/Illustrious/SD 1.5/SD 3.5）| `(word:1.3)` 或 `((word))` ≈1.21 | `[word]` ≈0.9 / `(word:0.7)` |
| NovelAI（动漫专项）| `{word}` ≈1.05 / `1.5::word::` | `[word]` ≈0.95 |
| InvokeAI | `(word)+` 或 `(word)1.3` | `(word)-` |

### 主体加权策略

- 主体词 `(word:1.2)` — 强化主语
- 风格词 `(word:1.1)` — 中度强化
- focus_word `(word:1.3)` — 仅当用户特别强调

### quality_booster_pack（按风格族）

| style_family | booster |
|---|---|
| photorealistic（SDXL/SD 1.5）| `(masterpiece:1.2), (best quality:1.1), highly detailed, sharp focus, RAW photo, 8k` |
| anime_2d（Niji v6 / Pony）| `masterpiece, best quality, absurdres, anime style, cel-shaded, vibrant colors` |
| concept_illustration | `(masterpiece:1.2), trending on artstation, intricate details, concept art` |
| artistic_painterly | `masterpiece, painterly brush strokes, oil on canvas` |

### negative_prompt（必填）

按场景选 pack（参 fill-empty.md 分支 C）。SDXL 进阶可用 embedding：`EasyNegative, BadDream, UnrealisticDream`。

### 同义词堆叠（稳定信号）

- 线稿：`line art, sketch, drawing, pencil`
- 写实：`photograph, realistic, photorealistic, real photo`
- 油画：`oil painting, painterly, brush strokes, canvas texture`

### 多艺术家组合（反过拟合）

2-3 名艺术家组合（style_reference）触发风格平均，避免单一作者过拟合。
- 例：`by Greg Rutkowski and Alphonse Mucha and Brian Froud`
- 4+ 艺术家会模糊化，不推荐

### 长度控制

- 主流：≤ 75 词（CLIP 77 token 截断）
- 关键描述放最前
- 超限按 `subject_detail → action → critical style → essential context` 优先级保留

### dynasty 注入（古风专项）

| dynasty | 风格词 |
|---|---|
| tang | `Tang dynasty hanfu, ruqun, peony embroidery, full sleeve` |
| song | `Song dynasty hanfu, beizi, plain elegant, pleated skirt` |
| ming | `Ming dynasty hanfu, mamian skirt, stand collar, plate buttons` |

## 完整示例 1：SDXL/Pony 写实人像

输入：
```json
{
  "subject_type": "portrait",
  "subject_detail": "young Asian woman in red qipao",
  "action": "sitting elegantly",
  "scene": "old Shanghai art deco interior",
  "style_family": "photorealistic",
  "style_specific": "wong_kar_wai_film_noir",
  "medium": "35mm film photography",
  "camera_specs": "85mm portrait, f/1.4 shallow DoF",
  "lighting": "warm tungsten side light, mahjong lamp glow",
  "composition": "medium close-up, eye-level, rule of thirds",
  "mood": "nostalgic, mysterious",
  "style_reference": ["Christopher Doyle", "Annie Leibovitz"],
  "target_model": "sdxl_pony"
}
```

输出 prompt：
```
cinematic photo of (a young Asian woman in red qipao:1.2), sitting elegantly, in old Shanghai art deco interior, (Wong Kar-wai film noir style:1.1), 35mm film photography, 85mm portrait f/1.4 shallow depth of field, warm tungsten side light with mahjong lamp glow, medium close-up eye-level rule of thirds, nostalgic mysterious mood, by Christopher Doyle and Annie Leibovitz, (masterpiece:1.2), (best quality:1.1), RAW photo, highly detailed, sharp focus, 8k

negative: EasyNegative, BadDream, worst quality, low quality, lowres, bad anatomy, bad hands, missing fingers, extra digit, jpeg artifacts, signature, watermark, blurry, deformed face, asymmetric eyes, fused fingers, plastic skin, doll-like, illustration, painting, cartoon, anime, 3d render, oversaturated
```

## 完整示例 2：Niji v6 二次元

输入：
```json
{
  "subject_detail": "1girl, magical girl, twin pigtails, school uniform",
  "action": "casting spell",
  "scene": "cherry blossom garden",
  "style_family": "anime_2d",
  "style_specific": "shaft_studio_kyoani_blend",
  "medium": "cel-shaded animation",
  "lighting": "golden hour rim light, dappled sakura petal light",
  "composition": "low angle, dynamic pose, sakura petals foreground",
  "mood": "dreamy, energetic",
  "target_model": "niji_v6"
}
```

输出 prompt：
```
anime illustration of (1girl, magical girl, twin pigtails, school uniform:1.2), casting spell, in cherry blossom garden, (Shaft Studio + KyoAni style blend:1.1), cel-shaded animation, golden hour rim light dappled sakura petal light, low angle dynamic pose with sakura petals foreground, dreamy energetic mood, masterpiece, best quality, absurdres, anime style, vibrant colors, clean linework

negative: photorealistic, photograph, 3d render, realistic, blurry, bad anatomy, extra limbs, text, signature, watermark, low quality, worst quality, lowres
```
