# image-prompt-router

> 对话式生图 prompt 协作生成器（Claude Code skill）。通过结构化追问把模糊的画面想法逐步具体化，按目标模型方言（自然语言 / tag 流 / 中文 / OpenAI 结构化 / JSON）输出可直接复制的 prompt，并附中文翻译、模型推荐 top-3、lint 警告。

## 是什么

把"想画一张科技感的图"这种模糊需求，路由成"目标模型 + 22 个具体维度"的可执行 prompt：

```
用户: 我想做一张中秋海报，月饼+嫦娥+留白
   ↓
[1/22] task_type → poster_typography
[2/22] target_model → 推荐 top-3: Seedream 4.5 / GPT-Image-2 / Kolors
[3/22] image_type_prefix → 工笔插画
[4/22] subject_type → poster
   ...
[16/22] holiday → 中秋（自动识别 user_intent 关键词）
[17/22] aspect_ratio → 3:4 上部留白
   ↓
✨ 输出: 即梦原生中文 prompt + 中文文字渲染 + 月饼/嫦娥/玉兔元素 + 月光蓝+暖金色板 + 模型推荐
```

支持 17 个生图模型差异化输出：

| 模型族 | 代表 | Prompt 形态 |
|---|---|---|
| OpenAI 系 | GPT-Image-2 / 1.5 / 1 | 结构化字段（INTENT/SCENE/SUBJECT/CONSTRAINTS）|
| Black Forest Labs | Flux 2 [pro / klein] / Flux Dev | 自然语言（Subject + Action + Style + Context）|
| Midjourney | MJ v7 / Niji v6 | 短句 + `--ar/--s/--sref/--cref/--oref` 命令式参数 |
| Stability AI | SD 3.5 Large / SDXL+Pony | tag 流 + `(word:1.2)` 权重 + 独立 negative |
| 中文模型 | 即梦 4.5 / 可灵 Kolors / 豆包 | 中文长句（不翻译，直接出）|
| 文字 / 矢量 | Ideogram v3 / Recraft V4 | 自然语言 + 双引号包文字 |
| 其他 | Nano Banana 2 / Kling | JSON / 视频公式 |

## 核心设计

```
22 slot × 模型条件化 (slot_overrides) × 5 种 compose 子模板 × 16 条 lint 规则
```

- **22 slot**: 业界 6-8 大块 + 中文专属（朝代/节庆/节气/地标）+ 模型条件化（仅 SDXL 出 negative；仅 MJ 出参数；仅中文模型出 dynasty）
- **5 种 compose 模板**: tag-flow / natural / zh / openai-gpt-image / json
- **16 条 lint 规则**: 4 error / 6 warning / 6 info（如"中文模型含 MJ 参数"、"Flux 含权重括号"、"中文文字进英文模型"）
- **中文专属四件套**: dynasty.yml（10 朝代）/ holiday.yml（8 节庆）/ solar_term.yml（24 节气）/ landmark_zh.yml（15 地标）

## 仓库结构

```
.
├── README.md                          ← 你在这
├── SKILL.md                           v1 主工作流（生产中）
├── models.yml                         v1 模型矩阵
├── vocab/                             v1 词库（4 个 yml）
├── prompts/                           v1 prompt 模板
├── v2/                                v2 并行版本（22 slot + 17 模型 + 中文专属）
│   ├── SKILL.md
│   ├── DESIGN-V2.md                   完整 v1→v2 变更说明
│   ├── models.yml
│   ├── vocab/                         20 个 yml
│   └── prompts/                       9 个模板
└── research/                          调研产物归档
    ├── reports/                       6 份调研报告 (Phase 1)
    │   ├── 1a-github-awesome.md      30 仓库归纳
    │   ├── 1b-reference-repos.md     5 个高星 prompt 仓库精读
    │   ├── 1c-community-galleries.md 110+ 真实 prompt 样本
    │   ├── 1d-model-official-docs.md 8 模型官方文档
    │   ├── 1d-supp-gpt-image.md      OpenAI GPT-Image 一家三代
    │   └── 1e-chinese-sources.md     中文社区调研
    └── analysis/                      3 份综合分析 (Phase 2)
        ├── 2x-slot-taxonomy.md       slot 维度差距
        ├── 2y-value-frequency.md     16 维度词频缺口
        └── 2z-syntax-quality.md      语法与质量分析
```

## 安装

把 skill 目录拷到 Claude Code skill 目录：

```bash
git clone https://github.com/ztp559/image-prompt-router.git ~/.claude/skills/image-prompt-router
```

skill 入口默认仍指 v1（稳定版）。试用 v2 可在调用时显式引用 `v2/SKILL.md`。

## 使用

```
/image-prompt-router 我想画一张科技感的图
```

按提示选编号或自由输入。完整交互词：

| 输入 | 行为 |
|---|---|
| `1` `2` `3` … | 选编号 |
| `c <文本>` | 自由输入 |
| `s` | 跳过当前 slot |
| `d<n>` | 删除第 n 个 slot 重选 |
| `b` | 回到上一 slot |
| `m=<id>` | 切换 target_model |
| `lint` | 立即跑 lint 检查 |
| `stop` | 立即收敛输出 |
| `show` | 打印当前所有 slot 状态 |
| `?` | 解释当前 slot |

## 设计依据

调研产物在 `research/`，约 232KB / 3424 行：

- 30+ GitHub 仓库（willwulfken MJ Reference / freestylefly awesome-gpt-image-2 / Dalabad SD templates 等）
- 8 模型官方文档（BFL / MJ / Stability / OpenAI / Ideogram / Recraft / Kling）
- 110+ 真实社区 prompt 样本（Lexica / PromptHero / Civitai / 即梦）
- Seedream 论文 2.0 / 3.0（朝代评测基准）
- 中文社区生态（即梦 / 可灵 / Liblib / 知乎 / 小红书）

## v1 vs v2

| 维度 | v1 | v2 |
|---|---|---|
| Slot 数 | 10 | 22 |
| 模型数 | 9 | 17（含 GPT-Image-1/1.5/2 / DALL·E 3 deprecated）|
| Compose 模板 | 1 个 | 5 个（按目标模型方言路由）|
| 词库 | 4 yml / 74 词条 | 20 yml / 600+ 词条 |
| Lint 规则 | 0 | 16 条 |
| 中文专属 | 无 | 4 件套（朝代 / 节庆 / 节气 / 地标）|
| 模型条件化 | 无 | slot_overrides 机制 |

详细变更见 [`v2/DESIGN-V2.md`](v2/DESIGN-V2.md)。

## License

MIT

## 致谢

设计参考自社区调研：
- [willwulfken/MidJourney-Styles-and-Keywords-Reference](https://github.com/willwulfken/MidJourney-Styles-and-Keywords-Reference)
- [freestylefly/awesome-gpt-image-2](https://github.com/freestylefly/awesome-gpt-image-2)
- [Dalabad/stable-diffusion-prompt-templates](https://github.com/Dalabad/stable-diffusion-prompt-templates)
- [tiktomato/awesome-seedream-prompts](https://github.com/tiktomato/awesome-seedream-prompts)
- BFL Flux 2 / Midjourney v7 / Stability SD 3.5 / OpenAI GPT-Image / Ideogram / Recraft / 即梦 Seedream / Kolors 官方文档
