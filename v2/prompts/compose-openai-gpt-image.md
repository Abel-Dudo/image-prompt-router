# OpenAI GPT-Image 拼装 (compose-openai-gpt-image)

## 适用模型

`gpt-image-2`（默认 / 当前最强）、`gpt-image-1.5`（透明背景必用 / 低成本量产）、`gpt-image-1`（兼容 legacy）

⚠️ DALL·E 2/3 已于 2026-05-12 下线，请路由到 gpt-image-2。

## 通用规则

- ✅ 结构化字段 prompt（产品规格说明书式）
- ✅ 不会自动改写（与 DALL·E 3 关键差异）
- ✅ 中文 prompt 直接进 gpt-image-2（不需翻译；进 1/1.5 仍英译）
- ✅ 文字加引号 + ALL CAPS / 字体 / 字号 / 颜色 / 位置；难拼词 letter-by-letter
- ✅ 不存在 `negative_prompt` 字段；排除项写在主 prompt CONSTRAINTS（"no watermark"）
- ✅ 多图 edit 用 "Image 1: ... Image 2: ..." 编号
- ✅ "preserve" / "change only X" / "keep everything else the same" 锁不变量

## 官方推荐 prompt 结构（cookbook 8 原则浓缩）

```
[INTENT/MODE: ad / UI mock / infographic / photoreal / poster / character sheet]
[BACKGROUND/SCENE: 描述场景与构图整体]
[SUBJECT: 主体细节，材质 / 形状 / 纹理 / 媒介]
[KEY DETAILS: 具体可视化要素列表]
[COMPOSITION: framing + viewpoint + lighting + mood]
[TEXT IN IMAGE (if any):
  - "exact text" + typography (字体类别 / 字重 / 字号)
  - position (top-right / centered / below ...)
  - language (CJK / Latin)
]
[CONSTRAINTS:
  - preserve: identity / geometry / brand layout / 不变量
  - avoid: no watermark / no extra text / no logos
  - layout invariants: 关键布局锁定
]
[REFERENCE IMAGES (if edit):
  Image 1: ... / Image 2: ...
  How they interact: replace only X / blend / style transfer
  Keep everything else the same
]
```

## 模型分支

### gpt-image-2（默认）

- size: 6 预设 + 自定义（边长 16 倍数，长边 ≤ 3840，比例 ≤ 3:1）
- quality: low / medium / high
- n: 1–8（Thinking mode 才有多张一致性）
- 文字渲染：Latin + CJK + 印地 / 孟加拉，~95% 准确
- **不支持透明背景**

### gpt-image-1.5（透明背景必用）

- size: 1024×1024 / 1024×1536 / 1536×1024
- background: `transparent` / `opaque` / `auto`
- input_fidelity（仅 edit）: low / high
- 中文 / CJK 文字渲染弱

## 路由决策树

| 需求 | 模型 |
|---|---|
| 中文海报 / 中文 4K | gpt-image-2 |
| 中文超复杂排版 / 古风长卷 | seedream_4.5（gpt-image-2 第二档）|
| 透明 PNG 产品抠图 | **gpt-image-1.5（gpt-image-2 不支持）** |
| 4K / 印刷级 / 大幅面 | gpt-image-2（3840×2160）|
| 低成本 1024² 量产 | gpt-image-1.5 |
| 多图角色一致性 / 多面板 campaign | gpt-image-2 thinking (n=4-8) |
| 对话式生图 | gpt-image-2 (Responses API) |
| 高频 edit 锁源图 | gpt-image-1.5 + input_fidelity=high |

## 文字渲染策略

```
[TEXT IN IMAGE]
  - "OPEN 24 HOURS" in bold neon serif, all caps, centered above the diner door, color #FF3030
  - For tricky brand: spell out letter-by-letter "N-O-C-T-U-R-N-A"
  - Ensure text appears once and is perfectly legible
  - 文字必须准确显示指定的中文，禁止乱码和占位文本
```

## 完整示例 1：中文科普海报（雪豹）

模型：`gpt-image-2`，size=`1024x1536`，quality=`high`

```
[INTENT/MODE: poster, 高级科普风格]
[BACKGROUND/SCENE: 9:16 竖版，纯白背景，留白克制，Apple keynote 风格]
[SUBJECT: 雪豹，超清写实棚拍质感，占画面 50-60%]
[KEY DETAILS:
  - 真实棚拍光线，雪豹眼神锐利
  - 灰白底纹与岩石融为一体的保护色
  - 4K 棚拍质感，毛发分缕清晰
]
[COMPOSITION: 主体居中略下移，顶部 30% 留白置主标题，底部 25% 留四列信息栏]
[TEXT IN IMAGE:
  顶部主标题（中文）: 「雪豹 · 高山的隐者」large bold serif
  副标题: 海拔 3000 米以上的孤独猎手
  英文: Snow Leopard (Panthera uncia)
  底部四列: 极强爬坡 / 保护色 / 夜行猎手 / VU 易危
  文字必须准确显示指定的中文，禁止乱码
]
[CONSTRAINTS:
  - preserve: 4 列等宽对齐
  - avoid: no watermark, no stock photo logos
]
```

## 完整示例 2：写实人像（cookbook 渔夫）

模型：`gpt-image-2`，quality=`high`

```
[INTENT/MODE: photoreal candid documentary]
[BACKGROUND/SCENE: small fishing boat at coastal dawn, calm misty waters, rocky coastline in soft background blur]
[SUBJECT: an elderly sailor, weathered skin with visible wrinkles, pores, sun texture, a few faded traditional sailor tattoos on forearms]
[KEY DETAILS:
  - 35mm film photograph aesthetic
  - subtle film grain, natural color balance
  - shallow depth of field
]
[COMPOSITION: medium close-up at eye level, 50mm lens, f/2.8, soft coastal daylight, rule of thirds with subject left-third]
[CONSTRAINTS:
  - The image should feel honest and unposed
  - avoid: no glamorization, no heavy retouching, no plastic skin, no extra text, no watermark
  - preserve: authenticity of weathered features
]
```

## 完整示例 3：多面板 Campaign

模型：`gpt-image-2`，n=4，quality=`medium`

```
[INTENT/MODE: 4-panel social campaign for a coffee brand named "Morni"]
[BACKGROUND/SCENE: 4 distinct panels showing the brand journey across moments]
[SUBJECT: A consistent ceramic coffee cup with the "Morni" wordmark across all panels]
[KEY DETAILS:
  Panel 1: Sunrise scene with a Morni cup on a windowsill
  Panel 2: A hand holding the cup at an office desk
  Panel 3: Outdoor cafe scene with the cup on a wooden table
  Panel 4: Morni logo centered on clean white background
]
[COMPOSITION: 2x2 grid, equal panel sizes, consistent warm amber + forest green palette]
[CONSTRAINTS:
  - preserve: identical cup geometry, identical wordmark, consistent palette
  - avoid: no varying brand colors, no off-brand typography, no watermark
]
```

## 完整示例 4：透明 PNG 产品图（仅 gpt-image-1.5）

模型：`gpt-image-1.5`，background=`transparent`，output_format=`png`

```
[INTENT/MODE: product cutout for e-commerce]
[REFERENCE IMAGES: Image 1: input product photo]
[SUBJECT: the product from Image 1]
[KEY DETAILS:
  - transparent background (RGBA PNG)
  - crisp silhouette, no halos / no fringing
  - preserve product geometry and label legibility exactly
]
[CONSTRAINTS:
  - do not restyle the product; only remove background and lightly polish
  - avoid: no halos, no edge fringing, no extra elements
]
```

注：`background="transparent"` 必须在 API 参数设定。gpt-image-2 不能完成此任务，必须降级 1.5。
