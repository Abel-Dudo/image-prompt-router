# 收敛阶段：补全空 slot (fill-empty)

## 适用场景
当用户输入 `stop` 或所有 slot 都被处理过，进入收敛阶段。
对所有 `value === null` 的 slot，由你（agent）基于已填内容推理最合适的填充值。

## 决策原则

1. **不要画蛇添足**：如果某 slot 留空更自然（如 `artist_ref`），就明确填 `null` 并标注 `source: "skipped"`。
2. **保持与已填 slot 一致**：不要选与现有方向冲突的填充值。
3. **倾向"安全的主流选择"**：当不确定时，选最不会出错的常规组合。
4. **填好后写入 JSON**，每个被 agent 填的 slot：
   ```json
   {"value": "...", "label": "...", "source": "agent", "reasoning": "..."}
   ```

## 各 slot 的默认补全策略

### subject_type（必填）
若用户未指定，从 user_intent 里推断。最不济默认 `scene`。

### subject_detail（必填）
基于 user_intent 关键词 + subject_type 推断最具体的细分。

### style_family
- 用户文字含"摄影/真实/胶片" → photorealistic
- 含"插画/概念/原画" → concept_illustration
- 含"动漫/二次元" → anime_2d
- 含"3D/渲染" → cgi_3d
- 含"水墨/油画/水彩" → artistic_painterly
- 含"海报/扁平" → graphic_design
- 默认：photorealistic

### style_specific
按 style_family 选最主流方向（subject 是赛博朋克都市 + 写实 → blade_runner_2049）。

### lighting
- portrait → 自然光柔光（softbox / golden hour）
- 暗色场景 → 戏剧光（cinematic / volumetric）
- 极简产品 → 棚拍光（studio softbox）
- 默认：natural directional light

### mood
取一个不与 lighting 冲突的中性值：
- 暗黑 lighting → moody / cinematic
- 暖光 → warm / nostalgic
- 默认：cinematic

### composition
- portrait → medium close-up, eye-level
- scene → wide shot, rule of thirds
- product → centered, clean background
- 默认：rule of thirds, balanced

### medium
- photorealistic → shot on 35mm film / digital photography
- concept_illustration → digital painting, artstation
- anime_2d → cel-shaded animation
- cgi_3d → octane render, ray tracing
- 默认：digital photography

### lens
- photorealistic + portrait → 85mm portrait, shallow DoF
- photorealistic + scene → 24mm wide angle
- 非写实风格 → 留 null（不需要）
- 默认：null（除非 style_family in {photorealistic, cgi_3d}）

### artist_ref
**默认留 null**，避免侵权和洗稿。
仅当用户明确要求或 style_specific 自带强参考（如 wes_anderson）时填。

## 输出
更新状态 JSON 后，向用户简要说明：

```
✓ 已自动补全 5 个空 slot：
  [4] 具体风格: blade_runner_2049 (依据：赛博朋克 + 写实，最经典选择)
  [5] 光线: 紫粉霓虹+雨地反光 (依据：赛博风的标志性光线)
  [6] 氛围: cinematic moody (依据：与霓虹夜雨匹配)
  [7] 构图: low-angle wide shot (依据：呈现都市纵深感)
  [9] 镜头: 24mm 广角 + 浅景深 (依据：写实摄影 + 场景题材)
```
