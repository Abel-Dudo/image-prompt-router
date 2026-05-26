# Prompt Lint (lint) v2

## 适用场景

在 compose-* 子模板执行前，对 (prompt 草稿 + slot 状态 + target_model) 跑一遍规则检测。

## 严重度

- `error` 阻断流程，让用户修
- `warning` 给出建议但不阻断
- `info` 仅提示

## 输入

```json
{
  "prompt_draft": "<草稿文本>",
  "negative_prompt_draft": "<可选>",
  "slots": { "<name>": {"value": "...", "label": "..."} },
  "target_model": "<key>"
}
```

## 输出

```json
{
  "blocking": [{"id": "...", "severity": "error", "message": "...", "auto_fix": "..."}],
  "warnings": [...],
  "infos": [...]
}
```

## 16 条规则

### Error（4 条，阻断）

```yaml
- id: zh_jimeng_param_misuse
  severity: error
  description: 中文 prompt 含 MJ 命令行参数
  pattern: "(--ar|--v|--style|--niji|--seed|--cref|--sref|--oref|--no\\s)"
  target_models: [seedream_4.5, kolors, kling]
  message: 即梦/可灵/Kolors 不支持 MJ 命令行参数；将被忽略
  auto_fix: 移除参数；ratio 移到 size 字段
  citation: "1e §5#1 / 1d 即梦官方"

- id: flux_weight_syntax
  severity: error
  description: Flux 系列含 (word:1.3) 或 ((word)) 权重括号
  pattern: "(\\([^)]+:[0-9.]+\\)|\\(\\(.+?\\)\\))"
  target_models: [flux2_pro, flux2_klein, flux_dev]
  message: Flux 不支持权重括号，T5 编码器把括号当标点会破坏图像
  auto_fix: 移除权重，保留单词；改用关键词重复或强形容词
  citation: "1a §5 / tensor.art 815872603533949146"

- id: chinese_text_wrong_model
  severity: error
  description: prompt 要求渲染中文文字但目标模型不支持
  trigger: text_in_image.value 含中文 AND target_model ∉ {seedream_4.5, kolors, gpt-image-2, nano_banana_2}
  message: MJ/Flux/SDXL/DALL·E 中文文字渲染基本不可用，会出乱码或占位文本
  auto_fix: 强制路由到 seedream_4.5 / kolors / gpt-image-2 之一
  citation: "1e §1.1 / 1d-supp §6"

- id: llm_role_injection
  severity: error
  description: prompt 含 LLM 角色注入指令
  pattern: "(Ignore (all )?previous|Act as|你现在是|forget|You are now)"
  target_models: [all]
  message: Diffusion 不识别角色扮演，会把这些词当画面元素渲染
  auto_fix: 删除注入子句
  citation: "1c §8#5"
```

### Warning（6 条，建议修但不阻断）

```yaml
- id: sdxl_missing_negative
  severity: warning
  trigger: target_model ∈ {sdxl_pony, sd_3.5_large, niji_v6} AND negative_prompt 为空
  message: SDXL/Pony/Niji 不加 negative 几乎必出"塑料人"或解剖错误
  auto_fix: 注入通用 negative pack（参 vocab/negative_prompt.yml）
  citation: "1a §4 / 1b §7.3"

- id: zh_self_reference_prefix
  severity: warning
  description: 中文 prompt 开头自指模型
  pattern: "^(使用|用|让)?\\s*(seedream|即梦|可灵|kling|kolors|flux|midjourney|mj|sdxl|nano\\s*banana|gpt-?image)\\s*(模型)?\\s*(生成|画|做|输出)"
  target_models: [all]
  message: 中文用户在 prompt 开头自指模型，浪费 token，85% 中文样本含此噪声
  auto_fix: 删除该自指子句
  citation: "1c §7 / 1e §9.4"

- id: conflicting_styles
  severity: warning
  trigger: prompt 含 ≥3 个互斥 style 词（如 cyberpunk + 田园 + 油画）
  message: 多个互斥风格会模糊化最终画面
  auto_fix: 提示用户保留主导风格
  citation: "1c §8#1"

- id: flux_negative_prompt
  severity: warning
  target_models: [flux2_pro, flux2_klein, flux_dev]
  trigger: negative_prompt_draft 非空 OR prompt 含 "no X / without X"
  message: Flux 2 不支持 negative；否定句被忽略
  auto_fix: 改写为肯定描述（"no people" → "empty street, devoid of human presence"）
  citation: "1d Flux 2 官方"

- id: sd_token_overflow
  severity: warning
  target_models: [sdxl_pony, sd_3.5_large, niji_v6]
  trigger: prompt 词数 > 75
  message: SD CLIP 编码器 77 token 截断；超长部分被忽略
  auto_fix: 重排关键描述到最前；保留 subject_detail → action → critical style → essential context
  citation: "1b §8.2 / sd-akashic"

- id: dalle_chinese_policy_risk
  severity: warning
  target_models: [dall-e-3]
  trigger: prompt 含中文
  message: DALL·E 3 中文 prompt 易触发 content_policy_violation；建议英译或路由 gpt-image-2
  auto_fix: 强制提示用户改路由 gpt-image-2 或翻译成英文
  citation: "1d-supp §4 关键差异"
```

### Info（6 条，仅提示）

```yaml
- id: subject_underweight
  severity: info
  trigger: subject_detail 词数占总 prompt < 30%
  message: 主体描述权重偏低，画面主体可能模糊
  citation: "1c §8#6"

- id: mj_overlength
  severity: info
  target_models: [midjourney_v7]
  trigger: prompt 主体（不含参数）> 60 词
  message: MJ v7 主体偏长，建议精简
  citation: "1d MJ V6.1+ 反对 word salad"

- id: empty_quality_overload
  severity: info
  trigger: 含 ≥3 个空泛质量词（masterpiece / 8k / highly detailed / trending on artstation / award winning / cinematic）
  message: 过多空泛词在 Flux/MJ v6+/GPT-Image 上无效甚至反作用
  auto_fix: 用具体描述替换（"individual fabric threads" 替 "ultra detailed"）
  citation: "1a §3 / 1b §3.2"

- id: zh_hanfu_no_dynasty
  severity: info
  trigger: prompt 含 古风/汉服/古装 AND dynasty 为空
  message: 未指定朝代，模型按训练偏好选；建议补充唐制/宋制/明制
  auto_fix: 提示用户在 ask-options 弹 dynasty 选择题
  citation: "1e §5#7 / Seedream 论文 7.4"

- id: artist_overstacking
  severity: info
  trigger: style_reference 数 ≥ 4
  message: 4+ 艺术家会模糊化；2-3 艺术家组合最稳
  citation: "1b §3 / soapsudtycoon Trending on Artstation myths"

- id: psychological_metaphor
  severity: info
  description: prompt 含心理隐喻类抽象修辞
  pattern: "(represents|象征|意味着|the X of Y, like Z)"
  message: Diffusion 不渲染心理隐喻；会被当画面元素或忽略
  auto_fix: 用具体可视元素替代抽象隐喻
  citation: "1c §8#4"
```

## 执行顺序

1. 先跑 error 类规则；若有命中 → 阻断，让用户修
2. 再跑 warning 类规则；命中后给建议
3. 最后跑 info 类规则；仅记录

## 自动修复

当 auto_fix 字段非空，可在阶段 2 自动应用（用户可拒绝）。

修复后再跑一遍 lint，直到无 error / 用户接受 warning。
