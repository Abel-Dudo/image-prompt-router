# 中→英翻译规则 (translate) v2

## 触发条件

仅当满足以下全部条件时启用翻译：

- `user_lang === "zh"` 或 user_intent / slot.value 含中文
- `target_model NOT IN {seedream_4.5, kolors, kling, gpt-image-2}`

GPT-Image-2 原生支持中文，不要翻译；其余英文模型必须翻。

## 翻译策略

### 1. 主体描述全译

普通名词、动作、场景描述全部译成英文。

### 2. 摄影术语保留英文

英文术语本身就是行业标准，不要回译为中文：
- `85mm lens` 不要译成"85毫米镜头"
- `golden hour` 不要译成"金色时段"
- `bokeh` 不要译成"散景"
- `cinematic lighting` 不要译成"电影光"

### 3. 西文专有名词不翻

人名、品牌名、电影名保留英文：
- "Wong Kar-wai 风" → "Wong Kar-wai style"（不要 wong 加引号）
- "Blade Runner 2049 风" → "Blade Runner 2049 aesthetic"
- "Annie Leibovitz" 直接保留

### 4. **朝代/节气/中国地标：保留中文 + 加英文注解**

这是最关键的翻译陷阱（参 1e §1.3）。

| 中文 | 翻译策略 |
|---|---|
| 唐制汉服 | `Tang dynasty hanfu (唐制汉服)` 保留中文括注 |
| 宋制褙子 | `Song dynasty beizi (宋制褙子)` |
| 中秋节 | `Mid-Autumn Festival (中秋)` |
| 清明 | `Pure Brightness solar term (清明)` |
| 故宫 | `Forbidden City / Beijing Imperial Palace (故宫)` |
| 江南水乡 | `Jiangnan water town (江南水乡)` |
| 徽派建筑 | `Hui-style architecture, white walls and black tiles (徽派 / 白墙黛瓦)` |

### 5. 诗意意象避免直译

直译会丢失文化意象，导致模型出错（如 MJ 把"水墨"画成日式浮世绘）。

| 中文 | 错误直译 | 正确翻译 |
|---|---|---|
| 烟雨江南 | misty rainy Jiangnan | misty Jiangnan landscape with traditional southern Chinese architecture, white walls and black tiles |
| 水墨 | ink wash | Chinese ink wash painting, no Japanese ukiyo-e style |
| 留白 | blank space | negative space composition, traditional Chinese painting layout |
| 东方美学 | oriental aesthetics | traditional East Asian aesthetics, refined minimalism |
| 仙气飘飘 | ethereal floating | ethereal mystical aura, flowing silk and mist |

### 6. 必加 negative 排除日式干扰

进 MJ/Flux 时，中国传统题材必须加：
```
no Japanese style, no Japanese ukiyo-e, no kimono, no torii gate, no sakura
```

避免被理解为日本传统画。

## 中→英翻译流程

```
1. 检测 user_lang
2. 若 target_model 是中文友好模型 → skip 翻译，直接用 compose-zh.md
3. 否则按以下步骤翻译：
   a. 拆分主体描述、风格描述、技术参数
   b. 主体描述全译（保留摄影术语英文）
   c. 朝代/节气/地标：中英括号并写
   d. 诗意意象：用具体可视化英文替换
   e. 检查文化错位：中国传统主题加 "no Japanese style"
4. 输出最终英文 prompt + 翻译说明
```

## 完整示例 1：古风人像（→ MJ v7）

输入（中文）：
```
唐制汉服少女回眸浅笑，敦煌飞天背景，工笔画风
```

输出英文（MJ v7）：
```
A young woman in Tang dynasty hanfu (唐制汉服), looking back with a gentle smile, against a Dunhuang flying apsaras mural background (敦煌飞天), in traditional Chinese gongbi painting style (工笔画), no Japanese ukiyo-e style, no kimono --ar 3:4 --s 200 --no Japanese style,sakura
```

翻译说明：
- "唐制汉服" → "Tang dynasty hanfu" + 中文括注（避免 MJ 笼统画"古装"）
- "敦煌飞天" → "Dunhuang flying apsaras mural" + 中文括注
- "工笔画" → "Chinese gongbi painting" 加 "Chinese" 前缀
- 加 negative `--no Japanese style,sakura` 排除日式干扰

## 完整示例 2：中秋海报（→ Recraft V4）

输入（中文）：
```
中秋海报，月饼+嫦娥+留白，新中式风格，3:4 竖版
```

输出英文（Recraft V4）：
```
A poster celebrating the Mid-Autumn Festival (中秋节), featuring a stylized depiction of Chang'e holding a mooncake against a moonlit sky, designed in Neo-Chinese style (新中式) with extensive negative space composition, vertical 3:4 layout. Top one-third reserved for the title "花好月圆" in elegant calligraphy serif (Chinese title preserved). Color palette: deep moon-blue, warm amber gold, jade green. Avoid: no Japanese style, no Western elements, no clutter.
```

翻译说明：
- "中秋" → "Mid-Autumn Festival" + 中文括注
- "新中式" → "Neo-Chinese style" + 中文括注（独立流派，不能省）
- 中文标题 "花好月圆" 直接保留 + 描述字体（Recraft V4 长英文渲染强）
- "留白" → "extensive negative space composition"（不直译"blank space"）
- 加 "no Japanese style, no Western elements" 排除文化错位

## 完整示例 3：自然风景（→ Flux 2）

输入（中文）：
```
雨后江南水乡，乌篷船划过石桥，烟雨朦胧
```

输出英文（Flux 2）：
```
A misty Jiangnan water town (江南水乡) after rain, a wupeng-covered black boat rowing under an arched stone bridge, traditional white-walled black-tiled riverside houses (白墙黛瓦), atmospheric haze, soft post-rain lighting. Photorealistic documentary style. Shot on Hasselblad X2D, 50mm, f/2.8.
```

翻译说明：
- "江南水乡" 保留中文括注（业界关键词，避免笼统翻成 "Chinese water town"）
- "乌篷船" → "wupeng-covered black boat"（音译+解释）
- "白墙黛瓦" → "white-walled black-tiled" + 中文括注
- "烟雨朦胧" → "atmospheric haze, soft post-rain lighting"（具体可视化）
- 不需要 negative（Flux 不支持）；用具体描述替代

## 反向：当 target_model 是中文模型时（compose-zh.md 入口）

不翻译。但如果用户输入是英文，做反向中译：
- "shot on 35mm film" → 保留英文（行业术语）
- "anamorphic lens flare" → 保留英文
- "cyberpunk" → 保留英文（社区已接受为外来词）
- "young woman in red dress" → 译成"红裙少女"
- "moody atmosphere" → 译成"阴郁氛围"
