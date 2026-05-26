# JSON 结构化拼装 (compose-json)

## 适用模型与场景

仅 `flux2_pro` / `flux2_klein`、`nano_banana_2`、`gpt-image-2` 真正消化 JSON。

适用场景：
- 复杂多元素 / 商业海报 / multi-panel campaign
- 排版严格（多层文本：标题 + 副标题 + 小字 + caption）
- 自动化 pipeline（Agent 调用 / prompt as code）
- 用户明确要求"给我 JSON"

## 双形态输出

由 `output_format` 控制：
- `natural`（默认）— 仅自然语言
- `json` — 仅 JSON
- `both` — 同时输出，json 用于自动化、natural 用于跨模型移植

## JSON 模板（freestylefly 工业派）

### 类型 A：Hyper-realistic Photography

```json
{
  "type": "Hyper-realistic Photography",
  "subject": {
    "description": "<主体一句话描述>",
    "details": "<材质 / 表情 / 肢体细节>",
    "wardrobe": "<服饰细节，可选>"
  },
  "setting": {
    "location": "<场景具体位置>",
    "environment": "<环境氛围描述>",
    "props": ["<道具 1>", "<道具 2>"]
  },
  "camera_specs": {
    "gear": "<机身 + 镜头>",
    "aperture": "<光圈>",
    "focal_length": "<焦段>",
    "iso": "<ISO 可选>",
    "shutter_speed": "<快门可选>"
  },
  "lighting": {
    "primary": "<主光描述>",
    "secondary": "<辅光 / 反光板 / 环境光>",
    "color_temperature": "<色温 K 值>"
  },
  "composition": "<构图法 + 视角 + 比例>",
  "color_grading": "<色彩分级风格>",
  "film_aesthetic": "<胶片仿色，如 Kodak Portra 400>",
  "mood": "<情绪关键词>",
  "negative_constraints": ["<肯定式排除>"]
}
```

### 类型 B：Multi-panel Campaign

```json
{
  "type": "Multi-panel Campaign",
  "brand": "<品牌名>",
  "panels": [
    {"panel": 1, "scene": "...", "subject": "...", "lighting": "..."},
    {"panel": 2, "scene": "...", "subject": "...", "lighting": "..."}
  ],
  "consistency_rules": {
    "color_palette": ["#HEX1", "#HEX2"],
    "typography": "<wordmark style>",
    "preserve_across_panels": ["..."]
  },
  "layout": "<2x2 grid / horizontal strip>",
  "constraints": {
    "avoid": ["..."]
  }
}
```

## 关键规则

- JSON 字段命名跟 freestylefly / BFL 业界共识对齐
- 嵌套深度 ≤ 3 层
- `negative_constraints` 用肯定式描述（"empty street" 替 "no people"）
- Flux 2 通过长 prompt 消化 JSON 字符串
- gpt-image-2 通过 Responses API + structured input 消化更稳

## 完整示例 1：Flux 2 商业海报（Hyper-realistic Photography）

```json
{
  "type": "Hyper-realistic Photography",
  "subject": {
    "description": "A premium artisan leather wallet centered on a slate stone surface",
    "details": "saddle-stitched edges visible, embossed brand monogram, supple grain texture, subtle aged patina catching light"
  },
  "setting": {
    "location": "minimalist product photography studio",
    "environment": "deep matte black backdrop fading into shadow",
    "props": ["polished slate stone tile", "single brass coin (out of focus)"]
  },
  "camera_specs": {
    "gear": "Hasselblad X2D 100C, 80mm f/2.5 lens",
    "aperture": "f/4",
    "focal_length": "80mm",
    "iso": "100"
  },
  "lighting": {
    "primary": "single large softbox 45 degrees camera-right",
    "secondary": "subtle silver reflector camera-left",
    "color_temperature": "5400K daylight clean"
  },
  "composition": "centered hero composition, top-down 30-degree angle, 3:4 vertical",
  "color_grading": "warm earth tones, deep cognac amber against cool slate grey",
  "film_aesthetic": "Kodak Portra 400 emulation, subtle film grain",
  "mood": "premium quiet luxury, craftsmanship dignity",
  "negative_constraints": [
    "clean unmarked surface, free of dust",
    "single product hero, devoid of human presence",
    "matte non-reflective backdrop"
  ]
}
```

## 完整示例 2：NB Pro 多面板 Campaign

```json
{
  "type": "Multi-panel Campaign",
  "brand": "Morni Coffee",
  "panels": [
    {
      "panel": 1,
      "scene": "sunrise at a kitchen windowsill",
      "subject": "Morni ceramic cup on the windowsill, steam rising",
      "lighting": "warm golden hour rim light from camera-left"
    },
    {
      "panel": 2,
      "scene": "an organized minimalist office desk mid-morning",
      "subject": "a hand holding the same Morni cup",
      "lighting": "natural diffused window light, 5500K"
    },
    {
      "panel": 3,
      "scene": "outdoor European cafe terrace afternoon",
      "subject": "the Morni cup on a worn wooden table",
      "lighting": "dappled sunlight through tree canopy"
    },
    {
      "panel": 4,
      "scene": "clean studio white surface",
      "subject": "Morni wordmark centered, no cup, pure brand reveal",
      "lighting": "even softbox top-down"
    }
  ],
  "consistency_rules": {
    "color_palette": ["#C8924B", "#2F4B3A", "#F5EFE6"],
    "typography": "Morni wordmark in clean modern serif, all caps",
    "preserve_across_panels": [
      "identical cup geometry and proportions",
      "identical Morni wordmark style and color",
      "warm amber + forest green palette dominance"
    ]
  },
  "layout": "2x2 grid, equal panel sizes",
  "constraints": {
    "avoid": ["no varying brand colors", "no off-brand typography", "no watermark"]
  }
}
```

## natural fallback

当 `output_format=both`，同时输出对应自然语言版本（用于 MJ/SDXL 等不消化 JSON 的模型）。
