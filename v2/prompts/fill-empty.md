# 收敛阶段：补全空 slot (fill-empty) v2

## 触发条件

用户输入 `stop` 或所有 active slot 都被处理过。对每个 `value === null` 的 slot，agent 基于已填内容 + target_model 推理填充值。

## 补全输出 schema

```json
{
  "value": "...",
  "label": "...",
  "source": "agent",
  "reasoning": "<一句话依据>"
}
```

## 通用决策原则

1. **不要画蛇添足**：某些 slot 留空更自然 → 标注 `source: "skipped_by_model"` + reasoning
2. **保持一致性**：填充值不与已填 slot 冲突（暖光 lighting + 冰冷 mood = 矛盾）
3. **target_model 优先**：默认安全选 → 模型差异化（见下方分支）
4. **可视化具体词替代空泛词**："细节丰富" → "individual fabric threads visible"

## 模型族差异化补全（最关键升级）

### 分支 A：Flux 2 系列

- ❌ 不补 quality booster（masterpiece / 8k / highly detailed）— 官方 "Filler hurts"
- ❌ 不补 negative_prompt — 官方明示不支持
- ❌ 否定句改写为肯定（"no people" → "empty street, devoid of human presence"）
- ✅ 补具体相机/镜头参数替代抽象（"professional photo" → "Shot on Hasselblad X2D, 80mm, f/2.8"）
- ✅ medium 偏物理材质词
- ✅ 主体放最前，词序敏感
- 默认 soft_word_limit: 80

### 分支 B：Midjourney v7

- ⚪ quality booster 中性（保留 1 个 `cinematic`，删 `masterpiece/8k/trending on artstation`）
- ✅ 末尾参数补全：`--ar` 必补；`--s 100`（默认）；`--style raw` 仅写实推荐
- ✅ negative_prompt 转为 `--no word1,word2`
- ❌ 不补 `::` 多 prompt 语法（V7 已移除）
- 主体软上限 60 词

### 分支 C：SDXL/Pony/Niji v6/SD 3.5

- ✅ **必补** negative_prompt（按场景选 pack）：
  - 通用基线：`worst quality, low quality, lowres, bad anatomy, bad hands, missing fingers, extra digit, fewer digits, jpeg artifacts, signature, watermark, username, blurry`
  - 写实人像追加：`deformed face, asymmetric eyes, fused fingers, plastic skin`
  - 二次元追加（Niji）：`photorealistic, photograph, 3d render, blurry, bad anatomy`
  - 古风追加：`modern elements, modern clothing, watch, sneakers, smartphone, neon sign`
- ✅ 补 quality booster：SDXL/Pony 用 `(masterpiece:1.2), (best quality:1.1), highly detailed`；Niji v6 用 `masterpiece, best quality, absurdres, anime style`
- ✅ 主体词加权重 `(word:1.2)`、风格词 `(word:1.1)`
- ✅ image_type_prefix 必补：`cinematic photo of` / `anime illustration of` / `concept art of`
- 控制总长 ≤ 75 词

### 分支 D：Seedream 4.5 / 即梦 / 可灵 Kolors / 豆包

- ❌ **不翻译为英文**（破坏原生中文优势）
- ❌ 不补 MJ 参数（`--ar` 等无效）
- ❌ 不补 `(word:1.4)` 权重 / `<lora:>` LoRA 标签
- ✅ 摄影术语保留英文（`85mm lens, golden hour, bokeh`）
- ✅ 中文长句 50–100 字
- ✅ 国风类自动补"留白、东方美学、笔意"
- ✅ 自动剔除"使用 xxx 模型生成"自指前缀
- ✅ 把空泛词替换：「细节丰富」→「subsurface scattering, fine pores, 4K texture」

### 分支 E：GPT-Image-2 / GPT-Image-1.5

- ✅ 结构化字段补全（INTENT/MODE / BACKGROUND / SUBJECT / KEY DETAILS / COMPOSITION / TEXT / CONSTRAINTS）
- ✅ 中文 prompt 直接保留（gpt-image-2 原生支持中文）；进 1.5 仍建议英译
- ✅ negative 转自然语言："no watermark, no extra text" 写在 CONSTRAINTS
- ✅ 文字渲染：双引号 + 字体 + 字号 + 位置
- ✅ 透明背景 → 强制路由 1.5

### 分支 F：Ideogram 3 / Recraft V4

- ✅ 完整自然语言句子 + 标点
- ✅ 文字加引号 + 大小写描述
- ✅ negative_prompt 转独立字段，主 prompt 改肯定句
- ❌ 不补 quality booster
- Recraft 7 槽：subject+action / composition / context / medium / style / vibe / attributes

## 中文专项补全

### dynasty
若 `subject_detail` 含古风/汉服 但 `dynasty` 留空：
- 默认 `value: "generic_ancient_chinese"`、`label: "通用古风"`
- reasoning: "未指定朝代，按训练数据偏好选通用古风兜底"
- 提示用户："建议补充唐制/宋制/明制以提升细节准确度"

### holiday
若 `task_type === poster_typography` 但 `holiday` 留空：
- 从 user_intent 关键词推断（春节/灯笼/福 → 春节；月饼/嫦娥 → 中秋）
- 命中：写入 + reasoning：「关键词"月饼"自动推断为中秋」
- 没命中：null + reasoning: "未识别节日"

### solar_term
按 user_intent 关键词推断（雪花/腊梅 → 大雪；芒种/麦穗 → 芒种）

## 标准 slot 默认补全

| slot | 默认 |
|---|---|
| subject_type | 从 user_intent 推断；最不济 `scene` |
| subject_detail | user_intent 关键词 + subject_type |
| style_family | 摄影/真实→photorealistic；插画/概念→concept_illustration；动漫→anime_2d；3D→cgi_3d；水墨/油画→artistic_painterly；海报/扁平→graphic_design；默认 photorealistic |
| style_specific | 按 style_family 选最主流方向 |
| lighting | portrait→softbox/golden hour；暗色场景→cinematic/volumetric；产品→studio softbox；默认 natural directional light |
| mood | 暗 lighting→moody/cinematic；暖光→warm/nostalgic；默认 cinematic |
| composition | portrait→medium close-up, eye-level；scene→wide shot, rule of thirds；product→centered, clean BG；默认 rule of thirds |
| medium / image_type_prefix | photorealistic→cinematic photo of；concept_illustration→concept art of；anime_2d→anime artwork of；cgi_3d→3d render of |
| camera_specs | photoreal+portrait→85mm shallow DoF；photoreal+scene→24mm wide angle；其他→null |
| aspect_ratio | 按 task_type 表 |
| style_reference | 默认 null（避免侵权） |

## 输出格式

```
✓ 已自动补全 7 个空 slot：

  [4] image_type_prefix: cinematic photo of (写实+赛博，前 3 词锁定渲染路径)
  [5] 光线: 紫粉霓虹+雨地反光 (赛博风的标志性光线)
  [6] 氛围: cinematic moody (与霓虹夜雨匹配)
  [7] 构图: low-angle wide shot (呈现都市纵深感)
  [9] 镜头: 24mm 广角 + 浅景深 (写实摄影 + 场景题材)
  [12] negative: skipped_by_model (Flux 2 不支持 negative_prompt)
```
