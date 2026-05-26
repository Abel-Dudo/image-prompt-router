# 拼装最终 prompt (compose-final)

## 流程

1. 读取完整状态 JSON。
2. 按下方"子句顺序"组装英文 prompt。
3. 中文翻译（保留西文专有名词）。
4. 计算模型推荐（读 `models.yml`，按特征匹配）。
5. 写入 `final` 字段，stage 设为 `done`。
6. 输出给用户。

## 英文 prompt 子句顺序

经验上对所有主流生图模型（Flux/MJ/SD/即梦）都比较稳的顺序：

```
[subject_detail clause]              主体描述（5-15 词，含名词+形容词）
, [style_family + style_specific]    风格定位
, [composition]                      构图与视角
, [lighting]                         光线
, [mood]                             氛围词
, [medium]                           媒介质感
, [lens]                             镜头参数（仅 photoreal/cgi）
, [artist_ref]                       艺术家参考（仅当用户明确填）
, [画质收尾词]                        如 "high detail, 8k, masterpiece"
```

注意：
- 用 `,` 分隔，所有词转英文。
- 主体描述务必具体（不要只写"a city"，而是"a cyberpunk neon-lit metropolis at night"）。
- 不要重复词（写实+8k 已经覆盖了"realistic"，就别再加 "realistic"）。
- 总长度控制在 50-120 词，超过 150 词会拖累跟随。

## 画质收尾词（按风格族）

| style_family | 收尾词 |
|---|---|
| photorealistic | high detail, 8k, sharp focus |
| concept_illustration | trending on artstation, intricate details |
| anime_2d | clean linework, vibrant colors |
| cgi_3d | octane render, subsurface scattering, 8k |
| artistic_painterly | masterpiece, painterly brush strokes |
| graphic_design | clean composition, vector style |

## 中文翻译策略

- 主流名词照译（"赛博朋克霓虹大都市"），西文专有名词保留（"Blade Runner 2049 风"）。
- 摄影术语用中文常见说法（"浅景深"而非"shallow depth of field"）。
- 加上简洁的视觉解释，让用户能 "看见" prompt。

## 模型推荐计算

1. 初始化需求向量（所有特征 = 0）。
2. 遍历 `slot_to_features` 规则，根据已填 slot 的 value 累加特征分。
3. 对每个模型，计算 `score = Σ(需求向量 × 模型向量)`。
4. 取 top-3 输出，附一句话理由（说明该模型在哪两个维度最匹配）。

理由模板：
```
★★★★★ <model.label>     最适合：<top2 特征的中文翻译>
```

特征中文翻译表：
- photoreal → 写实质感
- artistic → 艺术风格
- chinese_lang → 中文语义
- long_prompt → 长描述稳定
- consistency → 复杂场景一致性
- text_render → 文字渲染
- anime_2d → 二次元风格
- lora_control → LoRA 精细控制

## 最终输出格式

```
✨ Prompt 已生成

📝 English Prompt:
<英文 prompt 整段，单行>

🀄 中文翻译：
<中文意译，保留西文专有名词>

🎯 推荐模型 (按匹配度):
  ★★★★★  <model 1>      <一句话理由>
  ★★★★    <model 2>      <一句话理由>
  ★★★     <model 3>      <一句话理由>

🗂  本次填充：
  [1] 题材类型: <label> (<source>)
  [2] 主体: <label> (<source>)
  ...

📂 状态文件: <cwd>/.image-prompt-router/<session-id>.json

继续？(new 重开 / refine 精修 / done 结束)
```

## 示例最终 prompt

```
A cyberpunk neon-lit metropolis at night, photorealistic in the style of
Blade Runner 2049, low-angle wide shot with rule of thirds composition,
purple and pink neon signs reflecting on rain-slicked streets, cinematic
moody atmosphere, shot on 35mm film, 24mm wide angle with shallow depth
of field, high detail, 8k, sharp focus
```
