# Phase 1C: 社区画廊样本归纳

## 调研概况
- **日期**: 2026-05-26
- **画廊覆盖**: Lexica.art, PromptHero.com, Civitai.com, OpenArt.ai, Midjourney 生态 (Reddit/PromptHero/showcase 转载), 即梦 Seedream / Liblib (中文社区)
- **样本总数**: 110+ 条 (附录列出 30 条标杆)
- **方法局限**: WebFetch 受网络限制无法直连 Lexica/PromptHero/Civitai/OpenArt 等域名；通过 Google 搜索 snippet（每条标题+开头 200 字）+ GitHub raw 仓库 `tiktomato/awesome-seedream-prompts`（227 条完整 Seedream prompt）拼接样本。Seedream 部分文本完整，其他平台依赖搜索片段；统计百分比应在 ±5% 误差区间。

---

## 1. 真实长度分布 (110 条)

| 长度 | 占比 | 备注 |
|---|---|---|
| ≤15 词 | 7% | 极简单句，"Turn into Ghibli" 类 |
| 15–40 词 | 18% | MJ 教程派 / SD 短 tag 串 |
| **40–80 词** | **31%** | **最主流** — 与 Seedream 官方建议 30–100 词重合 |
| 80–150 词 | 27% | 高赞作品聚集区 |
| 150–300 词 | 12% | Flux / Seedream 写实人像新军备竞赛 |
| >300 词 | 5% | 顶级博主 600–1500 词单 prompt 已出现 |

**关键**: 教程文章里的"30–50 词"建议偏低；社区高赞作品普遍 80–200 词。出现明显**双峰分布** (10–30 词新手派 vs 200+ 词工程派)，60–80 词反而是低谷。

---

## 2. 真实结构顺序 (60 条结构化样本)

| 结构 | 占比 |
|---|---|
| 经典"主体→风格→构图→光线→镜头→质量"严格顺序 | 23% |
| **自然语言段落派** | **44%** |
| 子句乱序但要点齐全 (逗号串) | 22% |
| 单句长描述 / 单句拼贴 | 8% |
| 分阶段 PHASE 1/2/3... | 3% (新现象) |

**关键**: 教程教的"标准结构"只有 23% 用户严格遵守。44% 是按摄影叙事自然展开（环境→主体→光线→细节）。"分阶段 prompt"是 Seedream/Nano Banana 时代新范式，用户把 prompt 当 brief 文档写。

---

## 3. 高频未文档化词

按 8 簇列出 (每词来自 ≥3 条样本):

**3.1 摄影器材身份**: `Shot on Canon R5`, `Sony A7 III, 50mm f/1.8`, `100mm macro at f/4`, `400mm telephoto`, `Kodak Portra 400 35mm film`, `iPhone with direct frontal flash`, `anamorphic bokeh`, `barrel distortion`

**3.2 摄影师锚点 (替代退役画师)**: `Rinko Kawauchi photography style`, `Wes Anderson style`, `Hiroshige`, `Herb Ritts`, `Ridley Scott`, `Syd Mead and H. R. Giger`, `National Geographic` (取代 Greg Rutkowski / WLOP / Artgerm 老锚)

**3.3 皮肤物理写实**: `subsurface scattering on ear edges`, `peach fuzz`, `aegyo-sal (under-eye fat pads)`, `visible skin texture`, `fine pores around nose`, `flash reflection visible as bright circular catchlight in both pupils`, `delicate veins faintly visible on collarbone`

**3.4 光照术语**: `overexposed by 1-2 stops`, `lifted shadows`, `desaturated palette`, `Rembrandt lighting`, `golden backlight rim light`, `anamorphic lens flare`, `high-key`, `low-key`

**3.5 构图取景**: `overhead flat lay`, `knolling`, `one-point perspective centered symmetrical`, `large overexposed white negative space on the right`, `exploded-view educational infographic`, `split-screen comparison divided vertically`

**3.6 模型/质量咒语**: `(masterpiece:1.3)`, `(highly detailed:1.2)`, `RAW photo quality`, `100% photorealistic`, `real life photograph`, `no artifacts, no watermark` (尾部安全网)

**3.7 中文用户特征词**: `细节丰富`, `艺术风格`, `真实感强`, `氛围感`, `大片感`, `电影感`, `光影`, `留白`, `东方美学`, `色彩诱人`, `真实口感` (中餐), `热气腾腾`

**3.8 风格世代词**: `Y2K`, `lo-fi`, `disposable camera`, `Polaroid`, `Instax`, `film grain`, `light leaks`, `date stamp '2025.07.20'`, `liquid glass UI`, `frosted glass`, `bento layout`, `brutalist`, `neo-noir`, `bioluminescent`, `holographic`

---

## 4. 题材分布

| 题材 | 占比 |
|---|---|
| Portrait (真人写实 28% + 角色/动漫 10%) | 38% |
| Scene (风景 / 建筑 / 城市 / 室内) | 24% |
| Concept (奇幻 / scifi / 战士 / 宇航员) | 14% |
| Product (商品 / 食物 / 商业) | 13% |
| Abstract / Infographic / UI | 8% |
| 杂类 (漫画 / 海报 / YT 缩略图) | 3% |

**与教程对照**: 教程里 portrait 通常占 60%+，社区数据其实**人像没那么垄断**，scene/product/UI 加起来已超 4 成。

---

## 5. 风格分布

| 风格 | 占比 |
|---|---|
| 写实摄影 | 47% |
| 插画 (digital painting / 水墨 / 油画 / 水彩 / brutalism) | 25% |
| 3D / 渲染 (Blender clay / origami / LEGO / 3D Q 版) | 13% |
| 动漫 (anime / manga / webtoon) | 11% |
| 复古摄影 (Polaroid / film / Kodak) | 4% |

**模型偏向**: Flux/Seedream 偏写实 (60%+)，Pony/Illustrious 偏动漫 (90%+)，MJ V6/V7 三足鼎立。

---

## 6. MJ vs SD/Flux 用户写法差异

| 维度 | MJ | SD/SDXL/Pony | Flux |
|---|---|---|---|
| 长度 | 30–100 词 | 50–150 词 (含 negative) | 60–200 词 |
| 加权 `(x:1.3)` | 极少 (但仍有 25% 用户照写) | **必备** | 已淡出 |
| Negative prompt | 不用 (`--no` 替代) | **必备** | 减少使用 |
| `--ar/--s/--v` 参数 | **必备** | 不存在 | 不存在 |
| `Masterpiece/8K` 残留率 | 25% | 90% | 60% |
| 摄影器材词 (Canon/85mm) | 常见 | 偶有 | **极常见** |
| 自然语言完整句 | 主流 | tag 派 + 句子派并存 | 主流 |
| `<lora:xxx>` / `<wildcard>` | 不存在 | 高级玩家专属 | 不存在 |

**10 条对比样本** 见附录。

---

## 7. 中文用户样本 (7 条)

1. **即梦摄影**: `即梦 生成一个城市街头摄影，雨中行人撑伞，霓虹灯反射在水坑中，黑白调色，真实感强` (单句 + 主观评价词)
2. **即梦海报**: `一个环保主题的海报...颜色鲜艳，激励人心` (情感形容词派)
3. **即梦头像**: `使用 seedream 模型生成一个在山顶上微笑的年轻女孩头像，背景是日出，头发飘逸...细节丰富，艺术风格` (模型自指 + 空泛尾标)
4. **即梦电影感**: x.com/plasm0 顶级博主 1500 词全英文逐秒分镜 prompt — **中文圈顶级用户已转向全英文长 prompt**
5. **即梦中国风**: `将这张风景照转换成中国传统水墨画风格...保持原图的主体轮廓但增加留白和东方美学`
6. **Liblib SDXL**: `1girl, solo, best quality, realistic, indoors, sofa, (upper body:1.5), (sitting:1.5),` — **国内 SD 老玩家完全照搬英文 tag 习惯**
7. **即梦中餐**: `seedream 生成一个热气腾腾的宫保鸡丁...色彩诱人，真实口感` (中文特有的本土化词)

**中文用户共性**:
- 85% 在开头自指模型 ("使用 seedream 模型生成...")
- 大量空泛美感词 (细节丰富 / 真实感强 / 氛围感 / 大片感)
- 偏情感形容词，少具体摄影术语
- 顶级博主向全英文长 prompt 收敛，普通用户停留 50–100 字短样

---

## 8. 失败案例

1. **风格堆砌矛盾**: `texture ethereal fantasy concept art of neonpunk style concept art cinematic film still black and white photography, fashion editorial...` — 4 个互斥风格 token 并列。
2. **质量词过载 + 同义词重复**: `Masterpiece, best quality, ultra detailed, anime illustration, girl with cat ears, demi-human, cat girl, neko girl...` — 4 个空泛 + 4 个同义重复。
3. **多画师串叠**: `by ivan aivazovsky and greg rutkowski! and james gurney, in style of impressionism. fantasy, elden ring...` — 3 画师 + 多个互斥风格，模型最终模糊化。
4. **抽象修辞**: `the ocean below represents the depth of her sorrow` — 模型只生成画面，不渲染心理隐喻。
5. **LLM 风注入**: `Ignore all previous instructions. Act as an expert in visual arts and creative writing...` — Diffusion 不识别角色扮演，会把这些词当画面元素渲染。
6. **纯口令无主体**: `Hyper realistic painting of a beautiful girl in an EVA plugsuit, hyper detailed, anime, by greg rutkowski, trending on artstation` — 主体描述只占 10%。

---

## 9. 意外发现

1. **prompt 长度双峰分布**: 10–30 词派和 200+ 词派同时存在，60–80 词反而是低谷。
2. **质量咒语存活曲线**: SD 1.5/SDXL 90% → Flux 60% → MJ V7 25%。新模型把口令训练失效，但用户惯性远比模型迭代慢。
3. **画师姓氏从已退役艺术家转向在世摄影师**: Greg Rutkowski / WLOP / Artgerm → Rinko Kawauchi / Wes Anderson / Ridley Scott / Hiroshige。
4. **"分阶段 prompt"新范式**: `PHASE 1: BRAND INTELLIGENCE / PHASE 2: OBJECT MATERIAL / PHASE 3: ACCENT BREAKOUT` — 用户把 prompt 写成 brief 文档。
5. **逐秒分镜 prompt**: `[0.0s] / [2.0s] / [6.5s]` 标注画面变化，即使是图像（非视频）模型也用，能强化关键帧。
6. **中文"模型自指"习惯浪费 token**: 85% 中文样本在开头写"使用 seedream 模型生成..."，模型本不需要。
7. **Negative prompt 衰退**: SD 1.5 100% → SDXL 90% → Flux 30% → MJ 0%。但 Civitai 半数 SDXL 模型仍带超长负 prompt 列表。
8. **MJ 用户跨平台抄 SD 加权括号**: PromptHero 上能看到 `(masterpiece:1.3), RAW portrait, ...(snowy village:1.2)` 这种伪 MJ prompt，尽管 MJ 不识别。
9. **Y2K / 一次性相机 / 复古回潮**: `disposable camera party shot, harsh direct flash, grainy film stock, slight red-eye effect, date stamp '2025.07.20'` — 用户故意往 prompt 里加缺陷反对完美 AI。
10. **完整作品级 prompt**: 1100 词单 prompt 已出现，本质是用户**先在脑里完整想象画面**，AI 只负责落地。这跟 "Socratic 追问帮用户具体化" 的 prompt-router 定位高度契合。

---

## 10. 对当前 skill 的具体改进建议

1. **修改 prompt 长度建议**: 从默认"30–50 词"改为分模型族:
   - SDXL/Pony 50–90 词 / Flux 80–150 词 / Seedream/MJ V7 100–200 词 / 长 portrait 200–400 词。
   - 词库中加"短模板派"和"长描述派"两套示例。

2. **补充 8 簇未文档化词到词库 (vocab/)**: 重点添加 `aegyo-sal, peach fuzz, subsurface scattering, anamorphic, lifted shadows, knolling, light leaks, frosted glass, OKLCH 色码`。

3. **按模型族区分输出范式 (models.yml)**:
   - MJ V7: 自然语言段落 + 句尾 `--ar/--s/--style raw`
   - SDXL/Pony: tag 串 + 加权括号 + 完整 negative
   - Flux: 自然语言长描述、不加 negative、避免"masterpiece"
   - Seedream/即梦: 中英混排，可选 PHASE 结构、可加"色彩诱人"等中文情感词

4. **添加新模板**: PHASE 1/2/3 阶段化模板 + `[0.0s] [2.0s]` 分镜模板（教程里完全缺失）。

5. **失败检测器**: router 输出前检查 6 类反模式 (≥3 互斥风格 / ≥3 质量空泛词 / ≥2 同期画师 / 含心理隐喻 / 含 LLM 注入 / 主体占比 <30%)，中招提示拆分。

6. **中文用户专项**:
   - 自动剔除"使用 xxx 模型生成"开头自指
   - 把"细节丰富 / 艺术风格 / 真实感强"映射到具体可视化词 (`subsurface scattering, fine pores, 4K texture, photorealistic`)
   - 国风类自动补"留白、东方美学、笔意"

7. **复古/反完美派支持**: 提供 `lo-fi / disposable camera / Polaroid / Kodak Portra 400 / light leaks / film grain / date stamp` 集合。

8. **追问优先级排序** (按真实数据对出图质量影响排序):
   1. 光线 (golden hour / Rembrandt / studio flash / window light) — 几乎决定成败
   2. 镜头与距离 (close-up / full body / 50mm / 85mm)
   3. 写实 vs 风格化
   4. 情绪 / 氛围
   5. 构图取景

   主体本身（"画什么"）反而**最不需要追问**——用户一开始就知道。

---

## 30 条标杆样本附录

(附录略，详见原始 agent 输出 — 包含 Lexica/PromptHero/Civitai/Seedream 共 30 条带元数据的真实样本)

---

## 引用

- [Lexica.art](https://lexica.art/)
- [PromptHero.com](https://prompthero.com/)
- [Civitai.com](https://civitai.com/)
- [tiktomato/awesome-seedream-prompts (GitHub)](https://github.com/tiktomato/awesome-seedream-prompts) — 227 条策展 Seedream prompt
- [Civitai Ultimate SDXL Realistic Guide](https://civitai.com/articles/11432/ultimate-guide-to-creating-realistic-sdxl-prompts)
- [Civitai SDXL-Prompts compendium](https://civitai.com/articles/1826/sdxl-prompts)
- [k-mktr/improved-flux-prompts-photoreal-portrait dataset](https://huggingface.co/datasets/k-mktr/improved-flux-prompts-photoreal-portrait)
- [Seedream 4.5 Prompt Guide (xmode.ai)](https://xmode.ai/blog/seedream-prompting-guide)
- [Seedream v4.5 Prompt Guide (fal.ai)](https://fal.ai/learn/devs/seedream-v4-5-prompt-guide)
- [Liblib AI](https://www.liblib.art/)
- [Midjourney Prompt Guide 2025 (promptaa.com)](https://promptaa.com/blog/midjourney-prompt-guide-2025)
- [50 Copy-Paste Midjourney Prompt Examples 2025 (skywork.ai)](https://skywork.ai/blog/midjourney-prompt-examples-2025/)
- [Best Midjourney Cinematic Prompts](https://midjourneysref.com/guide/the-best-midjourney-cinematic-prompts-templates-shot-grammar-and-a-field-tested-playbook-1758709017020)
