# 动态选项追问 (ask-options) v2

## 适用场景

22-slot 收集流程中，按优先级遍历每个未填 slot，向用户展示选项。本模板按"选项来源策略"分三类处理：

1. **vocab**（静态词库）— 直接读 `vocab/<slot>.yml`，最多展示 5 个匹配项 + 兜底"自定义"
2. **LLM**（动态生成）— 基于已填 slot 现场推理 4-5 个上下文相关选项
3. **hybrid**（词库优先 + LLM 补充）— 词库无强匹配时，由 LLM 补 2-3 个，标注 source

## 22 slot 索引（v2 全集）

```
P0 必填: target_model, task_type, image_type_prefix, subject_type, subject_detail, lighting
P1 推荐: action, scene, composition, style_family, style_specific, mood,
         text_in_image, aspect_ratio
P2 增强: camera_specs, model_parameters (条件), reference_image (条件)
P3 条件: negative_prompt (条件), dynasty (条件), holiday (条件),
         style_reference (用户主动), output_format (自动派生)
```

## 输入 schema

```json
{
  "current_slot": "<slot 名称>",
  "filled_slots": { "<name>": {"value": "...", "label": "...", "source": "..."} },
  "user_intent": "<原始需求>",
  "target_model": "<已确认或推测>"
}
```

## 输出格式（直接展示给用户）

```
[<n>/<active_total>] <slot 中文名>  (P<priority>, <必填|推荐|增强|条件>)

<一句话铺垫，把已填的关键 slot 串起来>

  [1] <选项中文标签>      <一句话 desc 10-20 字>
  [2] ...
  [3] ...
  [4] ...
  [5] ...

输入数字 / c <自定义> / s 跳过 / d<n> 删除已填 / m=<id> 换模型 / lint / stop
```

## 条件型 slot 跳过规则

| Slot | 跳过条件 |
|---|---|
| `negative_prompt` | `target_model ∈ {flux2_pro, flux2_klein, dalle_3, gpt-image-2, gpt-image-1.5, gpt-image-1}` 自动跳过 |
| `dynasty` | `subject_detail` 不含 古风/汉服/武侠/仙侠 时跳过 |
| `holiday` | `task_type ≠ poster_typography/social_cover` 跳过；user_intent 无节庆关键词跳过 |
| `solar_term` | task_type=poster + user_intent 含节气关键词时启用 |
| `camera_specs` | `style_family ∉ {photorealistic, cinematic_film, cgi_3d}` 跳过 |
| `text_in_image` | 用户未提及"文字/招牌/标语" 时跳过 |
| `reference_image` | 用户未提供 URL/路径 跳过 |
| `model_parameters` | target_model ≠ midjourney_v7/niji_v6 跳过 |
| `style_reference` | 默认 P3 跳过；用户主动 `style ref` 启用 |
| `output_format` | target_model ∉ {flux2_pro, gpt-image-2, nano_banana_2} 跳过 |

## 模型条件化追问话术

当 `target_model` 已确定，追问要带模型偏好提示：

| target_model | 追问 lighting/camera 时的话术 |
|---|---|
| `flux2_pro` | "Flux 2 反对填充质量词，偏好具体相机参数。请选具体焦段：" |
| `midjourney_v7` | "MJ v7 主体短句优先，参数稍后另起。这一栏选氛围导向：" |
| `sdxl_pony` | "SDXL 标签流，每个标签 1-3 词。选典型质感词：" |
| `seedream_4.5` | "即梦原生中文，可写'散景/胶片质感'。选最贴合的中文质感词：" |
| `gpt-image-2` | "GPT-Image-2 推荐结构化字段。选构图意图（ad/poster/UI mock）：" |

## 自动建议 default_lighting / default_aspect_ratio

当 `task_type` 已知，先给一个建议默认值（来自 task_type.yml 的 default_* 字段），让用户接受或覆盖：

```
[8/16] 比例 (P1)

任务=小红书封面 (social_cover)，建议 3:4 上部留白（标题位）。

  [1] 3:4 上部留白         小红书封面默认（推荐）
  [2] 1:1 正方形           小红书首图备选
  [3] 9:16 全屏竖版        抖音/Reels 通用
  [4] 16:9 横版            B 站/YouTube
  [5] 自定义比例

输入数字 / c <自定义> / s 跳过
```

## LLM 动态生成 prompt 模板（4-5 选项）

当 slot.source = LLM 时：

```
You are generating 4-5 contextually relevant options for slot "{slot_name}".

Filled context:
- subject_type: {subject_type.label}
- subject_detail: {subject_detail.label}
- style_family: {style_family.label}
- style_specific: {style_specific.label}
- target_model: {target_model}
- user_intent: "{user_intent}"

Generate 4-5 options for "{slot_name}" satisfying:
1. Mutually orthogonal
2. Context-narrowed (e.g., anime_2d → no "35mm film grain")
3. First option = safest mainstream; last = slightly bold
4. Each option: 2-6 char label + 10-20 char desc
5. Respect target_model dialect (Flux → no quality boosters; MJ v7 → short)
6. If slot is restricted (e.g., camera_specs must be camera params), stay on-topic
7. **优先采用业界标准命名**（butterfly / Rembrandt / 35mm f/1.4），不要让 LLM 现编模糊形容词

Output JSON: [{"label": "...", "desc": "...", "value": "..."}, ...]
```

## 完整示例：模型已确定为 Flux 2，追问 lighting

输入：
```json
{
  "current_slot": "lighting",
  "filled_slots": {
    "subject_type": {"value": "scene", "label": "未来场景"},
    "subject_detail": {"value": "cyberpunk_city", "label": "赛博朋克霓虹都市"},
    "style_family": {"value": "photorealistic", "label": "写实摄影"},
    "target_model": {"value": "flux2_pro", "label": "Flux 2 [pro]"}
  }
}
```

输出：
```
[5/22] 光线 (P0, 必填)

赛博朋克 + 写实 + Flux 2，光线推荐用具体描述（Flux 偏爱物理光线词）：

  [1] 紫粉霓虹反射湿地    经典《银翼杀手》场面光
  [2] 冷蓝主光+暖点缀     电影感分层光
  [3] 全息投影自发光      角色身上有屏幕投影
  [4] 黄沙雾气低能见度    《2049》风格雾光
  [5] 顶光高对比硬阴影    漫画式硬光

输入数字 / c <自定义> / s 跳过 / d2 删主体 / stop 现在出 prompt
```
