# Phase 1E: 中文社区资源调研

## 调研概况

- 平台数：8+（即梦/Dreamina、可灵/Kling、Liblib/哩布哩布、Civitai 中文 LoRA、知乎、小红书、博客园/CSDN/腾讯云、字节官方论文/技术博客、ZHO/CATJOURNEY 创作者库）
- 覆盖资料数：30+（含官方文档 4、Seedream 论文 2、第三方教程 8、社区帖子/Liblib 模型卡 10+、平台对比 4）
- 调研日期：2026-05-26

---

## 1. 中文 prompt 写法策略

### 1.1 平台对中文支持的真实分层（最被低估的差异）

| 模型/平台 | 中文支持模式 | 实践建议 |
|-----------|-------------|----------|
| 即梦 Dreamina（Seedream 2.0/3.0/4.0/4.5） | 原生中英双语 LLM 作 text encoder + Glyph-Aligned ByT5 字符级渲染 | 写中文最优；命中文化细节比英译版更准 |
| 豆包文生图 | 同 Seedream 底模 | 同上 |
| 可灵 Kling / Kolors | Kolors 是"首个原生支持中文文本生成"的文生图模型；可同时渲染中英文 | 写中文最优；招牌、横幅、生日卡可直接写中文标语 |
| MJ / Flux / SDXL / Ideogram | 英文为主；中文必须翻译 | 必须英文；"水墨"翻成 ink wash 也常被理解为日式浮世绘 |
| Liblib 上的 SD/Flux LoRA | 底模仍是英文，触发词通常英文/拼音（`hanfu_song`、`1girl`） | 用英文写正向，再叠 LoRA 触发词 |

中文用户最常踩的坑是把所有平台当成同一种东西——拿 MJ 写好的英文 prompt 直接复制到即梦，反而失去即梦最强的"原生中文文化语义"优势。

### 1.2 纯中文 vs 中英混写

- 中文模型（即梦/可灵/Kolors/豆包）：纯中文最稳，命中文化细节最高。混写不出错但稀释权重。
- 英文模型（MJ/Flux/SDXL）：纯英文最稳。混写中文会被当无意义 token 或部分翻译。
- 专业摄影术语保留英文（`85mm lens`、`golden hour`、`bokeh`、`cinematic lighting`）是社区少有的"安全混写"——即使在即梦里效果差异极小。
- 风格代号必须英文（MJ `--style raw`、`--niji 6`、`--ar 16:9`、`--seed`、`--cref` 在即梦/可灵里完全无效）。

### 1.3 翻译质量陷阱（最容易丢失的三类信息）

1. 朝代特定服饰：「唐制襦裙」→ `Tang dynasty hanfu` 在 MJ/Flux 上常画成笼统古装，不区分唐宋明。Seedream 论文专门把"唐宋元明清"区分作为评测维度。
2. 诗意意象：「烟雨江南」→ `misty rainy Jiangnan` 在 MJ 上倾向输出日式水墨。
3. 本土地标和节庆：「故宫雪景」「中秋赏月」「敦煌飞天」→ 英文翻译普遍丢"飞天/壁画/朝代特征"。

### 1.4 即梦/可灵的"智能优化"按钮（社区盲区）

即梦输入框内置 PE / Prompt Engineering 模块（Seedream 2.0 论文 4.4 节公开）。用户输入简短中文，背后 SFT+RLHF 微调过的 LLM 会扩写成长 caption（与训练数据风格对齐），论文报告美学质量提升约 30%、image-text alignment 提升约 5%。社区里很多新手不知道这个按钮存在。

---

## 2. 本土词库

### 2.1 国风 / 古风 / 中式（约 30 条）

工笔画、水墨画、写意、重彩、青绿山水、浅绛山水、白描、泼墨、敦煌壁画、敦煌飞天、唐卡、年画、剪纸、皮影、漆器、瓷器纹样、青花瓷、缠枝纹、祥云纹、回纹、龙凤纹、缠枝莲、莲花纹、牡丹纹、国潮、新中式、扁平国潮、汉服、襦裙、马面裙、唐制、宋制、明制、旗袍、中山装、戏曲、京剧脸谱、变脸、青衣、花旦、武生

### 2.2 东方玄幻 / 武侠（约 25 条）

仙侠、修真、玄幻、武侠、江湖、剑客、侠女、剑仙、仙人、道士、和尚、灵兽、神兽、麒麟、凤凰、青龙、白虎、玄武、朱雀、九尾狐、山海经、白蛇、聊斋、西游、封神、国漫、国风国漫、剑光、御剑飞行、灵气、仙气、桃花林、修仙门派

### 2.3 节庆 / 节气 / 地标 / 美食（约 30 条）

节庆：春节、灯笼、福字、年画、舞龙、舞狮、财神、压岁钱、年夜饭、春联、烟花、爆竹、元宵、汤圆、清明、青团、端午、龙舟、粽子、七夕、牛郎织女、中秋、月饼、嫦娥、玉兔、桂花、重阳、腊八

二十四节气（高频做成系列海报）：立春、雨水、惊蛰、春分、清明、谷雨、立夏、小满、芒种、夏至、小暑、大暑、立秋、处暑、白露、秋分、寒露、霜降、立冬、小雪、大雪、冬至、小寒、大寒

地标：故宫、长城、天坛、颐和园、苏州园林（拙政园、留园）、西湖、鼓浪屿、丽江、徽派建筑（马头墙、白墙黛瓦）、江南水乡、北京胡同、上海弄堂、广东骑楼、福建土楼、川西藏式、布达拉宫、九寨沟

中式美食：火锅、麻辣烫、热干面、担担面、刀削面、小笼包、煎饼果子、肉夹馍、北京烤鸭、糖葫芦、月饼、汤圆、青团、粽子、年糕、春卷、点心、紫砂壶、盖碗茶

### 2.4 现代设计/生活类（社区 2024-2026 强趋势词）

新中式、侘寂风、莫兰迪色系、低饱和、奶油风、奶油色、ins 风、INS 极简、北欧风、日系小清新、胶片质感、复古港风、千禧年风、Y2K、赛博国潮、新国潮

### 2.5 社交媒体特定词

小红书封面（3:4 / 1:1）、公众号头图（2.35:1）、抖音竖版（9:16）、B 站封面（16:9）、电商主图（1:1，纯白底/木质背景）、详情页、留白、上部留白、左侧留白、文字位置

---

## 3. 本土风格族（对比英文社区缺什么）

| 中文风格族 | 子类 | 英文社区是否覆盖 |
|-----------|------|----------------|
| 国风 | 工笔 / 水墨 / 写意 / 重彩 / 青绿山水 / 白描 | 弱，常被混入 "Asian art / Chinoiserie" |
| 古风人物 | 唐制 / 宋制 / 明制 / 民国旗袍 / 戏曲 | 弱，多笼统标 `hanfu`，不区分朝代 |
| 国潮 | 红金主色 + 现代图形 + 传统纹样 | 几乎不存在对应词 |
| 新中式 | 留白 + 木质 + 莫兰迪 + 简约纹样 | 不存在对应词 |
| 仙侠/玄幻 | 修真、御剑、仙气、山海经神兽 | 弱，多被归入 generic fantasy |
| 二十四节气 | 节气海报固定题材 | 完全不存在 |
| 春节/中秋/端午 节庆视觉 | 灯笼、年画、月饼、龙舟 | 仅部分春节元素 |
| 江南水乡 / 徽派 / 胡同 | 地域建筑 | 弱，多笼统 `traditional Chinese architecture` |
| 国漫 | 哪吒/白蛇/灵笼 风格 | 几乎不存在 |
| 侘寂 / 极简 / 莫兰迪 | 小红书最高频 | 部分覆盖（`wabi-sabi`），但中文社区把它和"新中式"融合后形成自己的子风格 |

结论：中文社区不是"翻译英文风格表"，而是自下而上长出来的另一套风格分类。

---

## 4. 即梦 / 可灵 语法差异

### 4.1 即梦（Dreamina / Seedream）

- 底模架构：原生中英双语 LLM 作 text encoder + Glyph-Aligned ByT5 字符级渲染，Scaled ROPE 适配未见过的分辨率。
- 推荐长度：30–100 词（v4.5），50–100 词为佳；超过 200 字权重下降。
- 顺序权重：靠前的概念权重更大，主体放第一句。
- 支持中文文字直接出现在画面里（社区评测 Seedream 4.0 中文文字准确率约 97.88%）。可以写「招牌写"老北京炸酱面"」、「灯笼上写"福"」。
- 不支持 MJ 命令行参数（`--ar`、`--v`、`--style`、`--seed`、`--cref` 全无效）。比例通过 UI 设置。
- 支持"智能优化提示词"按钮（PE LLM 自动扩写）。

推荐结构：`[主体描述] + [环境/背景] + [光线/氛围] + [风格] + [构图/镜头] + [画质]`。

例：`一只橘色的短毛猫，坐在木质窗台上，窗外是下雨的街道，柔和的自然光从侧面照入，水彩插画风格，细腻笔触，高清`。

### 4.2 可灵（Kling / Kolors）

- Kolors 是"首个原生支持中文文本生成"的文生图模型，可渲染生僻汉字、可同时渲染中英文。
- 官方主推 5W1H 公式（图片）：Who + What + When + Where + Why + How（构图/镜头/色调/光影/细节）。
- 视频公式：Subject + Subject Movement + Scene + (Camera Language + Lighting + Atmosphere)，camera language 与 camera motion 区分。
- 支持 16:9 / 9:16 / 1:1 三种比例；Standard / Professional 双模式。
- 不支持 MJ 命令行参数。

### 4.3 与 MJ/Flux 的核心差异

| 维度 | 即梦/可灵 | MJ / Flux |
|------|-----------|-----------|
| 中文 prompt | 原生理解 | 必须翻译 |
| 中文文字渲染 | 强 | 弱（MJ 至 V7 不能稳定渲染中文） |
| 命令行参数 | 不支持 | 必需 |
| 文化细节（朝代、节气、地标） | 强 | 通用化、易误读 |
| LoRA / 风格代码 | 即梦无；可灵有"参考图风格" | MJ 有 `--sref`/`--cref`/`--style raw`；Flux 走 LoRA |
| prompt 长度 | 50–100 词 | MJ V6+ 接受短句；Flux 推荐长描述 |
| 优化 prompt | 内置 PE 按钮 | 第三方工具 |

---

## 5. 常见误区（10 个具体反面案例）

1. 直接复制 MJ prompt 到即梦：`an ancient Chinese girl, hanfu, soft light, cinematic, ultra-detailed, --ar 3:4 --v 6 --style raw` —— `--ar/--v/--style` 全无效。
2. 把 SD 语法塞进即梦：`(masterpiece:1.4), 1girl, hanfu_song, <lora:ChineseStyle:0.7>` —— 括号权重、`1girl`、LoRA 标签全是噪音。
3. 中文翻译成英文反而失真：「烟雨江南，白墙黛瓦」→ `misty Jiangnan, white walls and black tiles` 在 MJ 倾向出日式或泛"亚洲"画面。
4. 形容词堆砌互相打架：一条 prompt 同时塞"治愈+大气+活泼+宁静+鲜艳又柔和"，AI 平均后画面变四不像。
5. "好看 / 高级 / 唯美"等无效词：没有具体语义指向。要替换为"低饱和莫兰迪 / 哑光质感 / 暖黄色调 / 散景"。
6. 写"水墨"在 MJ 出日本浮世绘：英文社区数据偏向 ukiyo-e。要换平台或加 `Chinese ink wash painting, no Japanese style`。
7. 写"汉服"不指定朝代：即梦/可灵会按训练偏好选一个朝代（多为唐/宋通用版）。要明确"唐制 / 宋制 / 明制"。
8. 画社交媒体封面忘记留白：所有元素挤中间，标题文字没法叠加。
9. 图里要中文文字却用 MJ/Flux：MJ 至 V7 中文文字仍很差。需用即梦 / 可灵 / GPT-Image / Nano Banana Pro。
10. 没用 LoRA 直接写"国风美少女"期待 Liblib 风格：那些精致国风作品几乎都依赖特定 LoRA 触发词。

---

## 6. 优秀创作者方法论（5 位）

1. **归藏（Lyson Ober 联合）**——CATJOURNEY 平台联合创始人，国内 AIGC KOL。方法论核心：与其教用户怎么写，不如直接给 1 万+ 实测高质量 prompt + 成品图配对，按"风格/艺术家/光线/镜头/材质"8 维度标签筛选。强调商业可用性而非纯炫技。
2. **ZHO-ZHO-ZHO（周南）**——ComfyUI 中文社区代表，开源大量中文化插件。方法论："节点化思维"——把 prompt 看成 ComfyUI 节点 string，强调 workflow 复用、模板共享、参数最少必要。
3. **海辛 Hai**——自媒体导向 AI 绘画教学博主，专攻"小红书出图"。方法论："先定平台再定 prompt"——做小红书就 3:4 + 上部留白；做公众号就 2.35:1 + 左侧留白。
4. **小七姐**——Prompt Engineering 教学博主。方法论："Lyra 式优化"，用元 prompt 让 LLM 把口语化需求翻译成结构化 prompt。
5. **博客园 PC修复电脑医生**——非 KOL，但产出了被广泛引用的"三层公式"：核心需求锚定 / 细节与风格强化 / 格式与场景适配，与即梦官方"主体+场景+风格+画质"完全对齐。

---

## 7. 本土题材覆盖建议（添加到 vocab/subject_detail.yml）

- 节庆系列（建议新建 `holiday`）：春节、元宵、清明、端午、七夕、中秋、重阳、腊八，每节配核心元素（灯笼、青团、龙舟、月饼等）。
- 二十四节气（建议新建 `solar_term`）：完整 24 项。
- 地标 / 建筑（扩充）：故宫、长城、天坛、颐和园、雍和宫、布达拉宫、苏州园林、徽派建筑、江南水乡、北京胡同、上海弄堂、福建土楼、川西藏式、丽江古城、平遥古城。
- 中式美食（扩充）：火锅、烤鸭、小笼包、肉夹馍、煎饼果子、糖葫芦、月饼、汤圆、粽子、青团等。
- 神兽 / 民俗（建议新建 `mythical_creature` 与 `folklore`）：麒麟、凤凰、青龙、白虎、玄武、朱雀、九尾狐、貔貅；山海经神怪、白蛇、聊斋、西游、封神。
- 戏曲 / 传统服饰（扩充 `clothing` / 新建 `opera`）：京剧脸谱、变脸、青衣、花旦、武生；汉服（唐/宋/明制）、马面裙、襦裙、旗袍、中山装。
- 国画技法（建议新建 `chinese_painting_technique`）：工笔、写意、水墨（泼/破/积）、青绿山水、浅绛山水、白描、勾勒、皴法。

---

## 8. 意外发现

1. 即梦/可灵的中文文字渲染准确率超 95%（社区评测 Seedream 4.0 ~97.88%），而 MJ V6/V7 仍不能稳定渲染中文——"画面里要有中文招牌/对联/横幅"是国产模型的硬优势，路由层应主动识别。
2. 朝代细分是 Seedream 评测基准（论文 7.4 节明确"古代中国不能用单一符号代表"，构建 350 条 benchmark）——写"古风/汉服"必须指定朝代。
3. PE / 智能优化按钮实际上是独立微调的 LLM（论文 4.4 节披露 SFT + RLHF）——教用户写 100 字 prompt 不如教他们点"优化"按钮一次。
4. Liblib 上中文 LoRA 触发词其实多为英文/拼音（`hanfu_song`、`zhiyu_moke`、`Wrapped_chest_slim_fitting_dress`），社区有"中文写正向 + 英文写 LoRA 触发词"的混合范式。
5. Kolors 是开源的（Apache 2.0 + 商用条款），可自托管 ComfyUI 部署。
6. 三层公式与可灵 5W1H 殊途同归，结构等价，说明中文社区已自发收敛到一套与官方一致的写法。
7. 即梦/可灵 prompt 文档至今没出 LoRA / 风格代码体系（不在 prompt 文本里编码风格 ID）——风格代号是不可移植的。
8. 小红书封面是中文社区第一大场景，所有教程必有"小红书封面"案例，默认 3:4 + 上部留白用于标题。英文社区几乎不出现此用例。
9. 中文社区在 2024-2026 把"侘寂 / 莫兰迪 / 新中式"绑成一组（日本美学 + 意大利画家 + 中国传统），合并为"低饱和、留白、原木色 + 少量传统纹样"的同一种视觉。这是英文社区不会有的杂交。
10. CATJOURNEY、wonderful-prompts 等中文 prompt 库比 PromptHero 等国际站更早开始按"营销节点"组织内容（春节/中秋/双十一/618）——中文商业语境驱动。

---

## 9. 对当前 skill 的具体改进建议

### 9.1 中文 prompt 处理流程

- 加一层"语言侦测 + 模型路由建议"：识别中文输入 → 优先推荐即梦/可灵/Kolors/GPT-Image/Nano Banana Pro，提示"中文模型可直接读懂中文，不必翻译"。识别中文 + 要求图里有中文文字 → 强制路由到即梦/可灵/Kolors/Nano Banana Pro。
- 用户写"古风/汉服/中秋"等模糊本土词时，主动在 ask-options 里补一道选择题（朝代？节气？营销节点？）。
- 不要把所有中文 prompt 自动翻译成英文再生成——这会破坏即梦/可灵的原生优势。仅在路由到 MJ/Flux/SDXL 时才翻译，且保留专业摄影术语英文化。
- prompt 长度建议分模型给：即梦/可灵 → 50–100 字；MJ → 短句即可；Flux → 长描述；SDXL → 标签化堆叠。

### 9.2 vocab 扩充优先级

1. 第一优先（缺失最严重）：节庆 + 二十四节气（题材完全空白）。
2. 第二优先：朝代细分汉服 / 国画技法 / 国潮（当前可能只有笼统"hanfu / Chinese style"）。
3. 第三优先：地标、神兽、戏曲、中式美食。
4. 第四优先：新中式 / 侘寂 / 莫兰迪三合一现代风格族。

### 9.3 路由表（建议补充到 models.yml）

| 用户语言 | 用户需求 | 推荐模型 | 备注 |
|---------|---------|---------|------|
| 中文 | 通用文生图 | 即梦 4.5 / 可灵 / 豆包 | 原生中文 |
| 中文 | 国风/古风/朝代细节 | 即梦 4.5 | 论文披露朝代评测最强 |
| 中文 | 画面要中文文字 | 即梦 4.5 / Kolors / Nano Banana Pro | MJ/Flux 不可用 |
| 中文 | 营销海报（节庆/节气） | 即梦 / 豆包 | 训练数据本土化 |
| 中文 | 国漫/二次元 | Liblib + 国漫 LoRA / Kolors | 需 LoRA |
| 中文（写实摄影） | 人像/产品 | 即梦 / Flux Pro | Flux 摄影质感更强 |
| 英文 | 通用 | MJ V7 / Flux Pro | 标准路径 |
| 英文（要中文文字） | 海报/招牌 | 即梦 / Nano Banana Pro | 无视语言偏好 |

### 9.4 反误区提示（建议加到 fill-empty.md / compose-final.md）

最终 prompt 出现以下模式时给出明确警告：
- `--ar / --v / --style / --niji / --seed / --cref` 出现且目标模型是即梦/可灵 → 提示删除。
- `(xxx:1.4)`、`<lora:xxx:0.7>`、`1girl`、`masterpiece` 出现且目标模型是即梦/可灵 → 提示这是 SD 语法。
- 中文用户写「古风/汉服」未指定朝代 → 提示"建议补充唐制/宋制/明制"。
- 同时包含 3 个以上互斥氛围词（治愈+大气+活泼）→ 提示保留一个主基调。
- 用户要画面里有中文文字但路由到 MJ/Flux → 强制提醒该模型中文文字渲染不稳定。

---

## 引用

字节官方 / Seedream 论文：
- [Seedream 2.0 论文 (arXiv 2503.07703)](https://arxiv.org/abs/2503.07703)
- [Seedream 3.0 Technical Report (arXiv 2504.11346)](https://arxiv.org/abs/2504.11346)
- [Seedream 2.0 HTML 全文](https://arxiv.org/html/2503.07703)
- [字节 Doubao Seedream 团队官方页](https://team.doubao.com/tech/seedream)

即梦/可灵/Kolors 官方：
- [Kling AI Prompt Teaching（5W1H）](https://klingai.com/quickstart/ai-image-prompt-formula)
- [Kling Text-to-Video Prompt Guide](https://kling-ai.com/quickstart/text-to-video-prompt-guide)
- [Kling 文字渲染（Kolors）](https://kling-ai.com/quickstart/how-to-generate-text-in-images)
- [Kwai-Kolors/Kolors GitHub](https://github.com/Kwai-Kolors/Kolors)
- [Kwai-Kolors/Kolors HuggingFace](https://huggingface.co/Kwai-Kolors/Kolors)
- [Dreamina image/video generator](https://dreamina.capcut.com/)
- [Dreamina prompt tutorial](https://dreamina.capcut.com/resource/text-to-image-prompts)
- [simonjiang99/dreamina-cli](https://github.com/simonjiang99/dreamina-cli)
- [Dreamina 3.1 on Replicate](https://replicate.com/bytedance/dreamina-3.1)

第三方 Seedream 指南：
- [Seedream v4.5 Prompt Guide（fal.ai）](https://fal.ai/learn/devs/seedream-v4-5-prompt-guide)
- [Ultimate Seedream Prompting Guide（atlabs.ai）](https://www.atlabs.ai/blog/master-seedream-4o-prompting-guide)
- [Seedream 5.0 Prompting Guide（Medium / 0xmega）](https://medium.com/@0xmega/the-complete-seedream-5-0-prompting-guide-50-prompts-that-actually-work-0e0f09bc8ab2)
- [tiktomato/awesome-seedream-prompts](https://github.com/tiktomato/awesome-seedream-prompts)
- [Dreamina（promptomania）](https://promptomania.com/models/bytedance/dreamina)
- [Dreamina 3.1（pixeldojo）](https://pixeldojo.ai/guides/dreamina)

Liblib / Civitai 中文 LoRA：
- [Liblib.art 平台首页](https://www.liblib.art/us/About-Liblibai)
- [Liblib vs Civitai for Chinese creators](https://flowith.io/blog/liblib-art-2026-vs-civitai-chinese-creators-localized-lora)
- [Liblib: China's Creative AI Commons](https://flowith.io/blog/liblib-china-creative-ai-commons-largest-chinese-model-community)
- [Why Chinese Digital Artists Choose Liblib](https://flowith.io/blog/why-chinese-digital-artists-choosing-liblib-cultural-authenticity)
- [Chinese Indie Game Studios Using Liblib](https://flowith.io/blog/how-chinese-indie-game-studios-use-liblib-localized-character-art)
- [花想容/Chinese style/古风 Lora（Civitai）](https://civitai.com/models/89348)
- [侠女/Chinese swordswoman/国风 LORA（Civitai）](https://civitai.com/models/88828)
- [Lah Hanfu Tang Dynasty SDXL（Civitai）](https://civitai.com/models/138513/lah-hanfu-tang-or-tang-dynasty-or-sdxl)
- [hanfu Tang LoRA SD1.x（Civitai）](https://civitai.com/models/44395/hanfu-tang)
- [Hanfu Song Style Lora（Civitai）](https://civitai.com/models/47916/hanfu-song)
- [Liblib API 接口（alphasnow/liblib）](https://github.com/alphasnow/liblib)

中文社区教程：
- [文生图提示词模板大全：2026](https://www.cnblogs.com/pcdoctor/p/20034621)
- [AI 文生图三层公式](https://www.cnblogs.com/pcdoctor/p/20022893)
- [AI 绘画提示词终极指南（万能公式）](https://www.cnblogs.com/codecreator/articles/18904830)
- [AI 绘画提示词进阶指南（咒语宝典）](https://www.cnblogs.com/developerdream/articles/18908925)
- [一文搞懂 SD 提示词](https://www.cnblogs.com/datascientist1/articles/18907914)
- [AI 绘画负面提示词](https://www.cnblogs.com/qcy-blog/p/18191388)
- [小红书拆解提示词](https://www.cnblogs.com/grsai/p/19316523)
- [SD 关键词分享（腾讯云）](https://cloud.tencent.com.cn/developer/article/2144061)
- [谷歌 nano banana 提示词模板（51CTO）](https://www.51cto.com/aigc/7501.html)

中文 prompt 社区库与工具：
- [CATJOURNEY 评价（归藏 + Lyson Ober）](https://aixzd.com/catjourney)
- [ZHO-ZHO-ZHO/ZHO-nano-banana-Creation](https://github.com/ZHO-ZHO-ZHO/ZHO-nano-banana-Creation)
- [ZHO-ZHO-ZHO/ComfyUI-ZHO-Chinese](https://github.com/ZHO-ZHO-ZHO/ComfyUI-ZHO-Chinese)
- [langgptai/wonderful-prompts](https://github.com/langgptai/wonderful-prompts)
- [linshenkx/prompt-optimizer](https://github.com/linshenkx/prompt-optimizer)
- [yunwei37/Prompt-Engineering-Guide-zh-CN](https://github.com/yunwei37/Prompt-Engineering-Guide-zh-CN)
- [studyzy/sd-prompt-translator](https://github.com/studyzy/sd-prompt-translator)
- [rockbenben/img-prompt（5000+ prompts，18 lang）](https://github.com/rockbenben/img-prompt)
- [Awesome-AIGC-Tutorials（鲁班 agi）](https://github.com/luban-agi/Awesome-AIGC-Tutorials/blob/main/README_zh.md)
- [Taiyi Stable Diffusion XL 3.5B（IDEA-CCNL，中国双语开源）](https://huggingface.co/IDEA-CCNL/Taiyi-Stable-Diffusion-XL-3.5B)

MJ 中文教学（对照组）：
- [Midjourney 中文指南](https://zh-midjourney.com/guide.html)
- [藏师傅 Midjourney 宝藏提示词](https://quaily.com/op7418/p/cang-shifu-midjourney-treasure-prompts-and-style-codes-sharing)
