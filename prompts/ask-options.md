# 动态选项生成 (ask-options)

## 适用场景
当某个 slot 的"选项来源"是 `LLM` 时（即 lighting / mood / composition / medium / lens / artist_ref），
你需要基于已填 slot 现场生成 4-5 个贴合上下文的选项。

## 输入
- 当前要问的 slot 名称
- 已填 slot 的 value/label（特别关注 subject_type / subject_detail / style_family / style_specific）
- user_intent

## 输出格式（直接展示给用户）

```
[<n>/10] <slot 中文名>  (P<priority>, <必填|推荐|增强>)

<一句话铺垫，把已填的关键 slot 串起来，让用户感觉你在跟着他思路走>

  [1] <选项中文标签>      <一句话 desc，10-20 字>
  [2] ...
  [3] ...
  [4] ...
  [5] ...

输入数字 / c <自定义> / s 跳过 / d<n> 删除已填 / stop 现在出 prompt
```

## 选项设计原则

1. **彼此正交**：5 个选项要覆盖不同方向，不要 4 个都偏暖色调。
2. **基于上下文收窄**：
   - 如果 style_family=anime_2d，光线选项就不该是"35mm 胶片光"，而是"赛璐璐厚涂高光"。
   - 如果 subject_type=portrait，构图选项就该有"特写/半身/全身/背影"。
3. **第一个选项是最稳妥的主流选择**，最后一个可以略冒险。
4. **标签短，描述短**：标签 2-6 字，描述 10-20 字。
5. **如果 slot 类型本身限定（如 lens 必须是镜头参数），不要跑题**。

## 各 slot 的方向提示

### lighting（光线）
- 自然光（晨/午/夕/夜）、人造光（霓虹/电影灯/聚光）、特殊光（逆光/伦勃朗/丁达尔）
- 与 mood 互不重叠：lighting 是物理的，mood 是情绪的

### mood（氛围）
- 阴郁、温馨、史诗、诡异、空灵、孤独、欢快…
- 如果用户已选偏夜的 lighting，mood 选项偏"冷"

### composition（构图）
- 镜头距离（特写/中景/远景）、视角（俯视/仰视/平视/dutch angle）、构图法（三分/对称/中心/留白）
- 主体是 portrait → 偏向"距离+视角"；scene → 偏向"构图法+视野"

### medium（媒介/质感）
- 胶片颗粒、油画笔触、水彩晕染、CGI 高光、铅笔速写、印刷网点、丝网印…
- 与 style_family 强相关，要顺着风格出

### lens（镜头/景深）
- 仅当 style_family=photorealistic 或 cgi_3d 才推荐问
- 焦段（24mm 广角/50mm 标头/85mm 人像/200mm 长焦/微距）
- 景深（浅景深/深景深）、移轴、鱼眼

### artist_ref（艺术家/作品参考）
- 5 个推荐参考人/作品名（Annie Leibovitz / Roger Deakins / Greg Rutkowski / 宫崎骏 / Beeple…）
- 必须 + "[6] 不参考特定艺术家" 兜底（避免侵权和洗稿争议）

## 示例

输入状态：
```
slots: {
  subject_type:   {value: "scene", label: "未来场景"},
  subject_detail: {value: "cyberpunk_city", label: "赛博朋克霓虹都市"},
  style_family:   {value: "photorealistic", label: "写实摄影"}
}
要问的 slot: lighting
```

输出：
```
[5/10] 光线 (P1, 推荐)

赛博朋克都市 + 写实摄影，光线最容易出片：

  [1] 紫粉霓虹+雨地反光    最经典，街湿水洼倒影
  [2] 冷蓝主光+暖霓虹点缀  电影感分层光
  [3] 全息投影自发光主导   人物身上有屏幕投影
  [4] 雾气朦胧低能见度     《银翼杀手 2049》黄沙雾
  [5] 顶光高对比+阴影      漫画式硬阴影质感

输入数字 / c <自定义> / s 跳过 / d2 删主体 / stop 现在出 prompt
```
