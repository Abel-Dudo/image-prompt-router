# image-prompt-router V2 设计文档

> 调研日期：2026-05-26
> 版本：v2.0（与 v1 并行；skill 入口仍指向 v1，验收期后切换）

## TL;DR

v1 的 10 slot 升级为 22 slot；最关键的三处变化：

1. 引入 `target_model + task_type + image_type_prefix` 三个 P0 前置 slot，由 target_model 决定后续 slot 集合（slot_overrides 机制）
2. 把单一 compose-final.md 拆成 5 个 compose 子模板（tag-flow / natural / zh / openai-gpt-image / json），按目标模型 prompt_form 路由
3. 新增 16 条 lint 规则、中文专属四件套（dynasty / holiday / solar_term / landmark_zh）、20 个 vocab 文件，并把 models.yml 的模型从 9 个扩到 17 个、score 字段从 8 个扩到 10 个 + 14 个新特征字段

## 1. 调研依据

| 报告 | 关键章节 |
|---|---|
| `research/reports/1a-github-awesome.md` | §1 业界 6-8 大块 schema / §2 顺序惯例 / §3 质量收尾词分裂 / §4 negative 模型支持 / §5 权重语法 / §6 命令式参数 |
| `research/reports/1b-reference-repos.md` | §1.2 freestylefly 12 任务类型 / §3 artist trait-based / §5 camera/film stock / §6 lighting 7 功能分组 / §7 negative 按场景 / §8.5 image_type_prefix |
| `research/reports/1c-community-galleries.md` | §3.1 摄影器材 / §3.2 摄影师锚点 / §3.4 lighting / §3.5 取景词 / §6 用户写法差异 / §10.8 追问优先级 |
| `research/reports/1d-model-official-docs.md` | 8 模型对比表 / §1-§8 各模型详 |
| `research/reports/1d-supp-gpt-image.md` | OpenAI GPT-Image 一家三代 / DALL·E 3 弃用 / §2.1 8 条 prompting 原则 |
| `research/reports/1e-chinese-sources.md` | §1.1 中文模型分层 / §1.3 翻译陷阱 / §2 本土词库 / §7 节庆+节气 / §8 Seedream 论文 |
| `research/analysis/2x-slot-taxonomy.md` | §1 缺失 slot / §6 模型条件化 / §7 完整 22 slot 表 |
| `research/analysis/2y-value-frequency.md` | §1-§16 16 个 slot 的 top-N 高频值 / §17 优先级 / §18 重命名 / §19 中文专属词库结构 |
| `research/analysis/2z-syntax-quality.md` | §1 五大方言矩阵 / §2 quality booster 决策 / §3 negative 设计 / §5 16 条 lint / §6 compose 子模板 / §11 models.yml 字段 |

## 2. v1 → v2 Slot Diff

| # | v1 slot | v2 slot | 变化 | 来源 |
|---|---|---|---|---|
| 1 | (无) | `target_model` | NEW（P0，决定路由） | 2x §1, §6.3 |
| 2 | (无) | `task_type` | NEW（P0，freestylefly 12 类） | 2x §1, 2y §12 |
| 3 | `medium` | `image_type_prefix` | RENAMED + PROMOTED（P2→P0） | 2x §2.1 |
| 4 | `subject_type` | `subject_type` | SAME（vocab 扩展 8 项） | 2y §1 |
| 5 | `subject_detail` | `subject_detail` | SPLIT（拆出 action） | 2x §3 |
| 6 | (无) | `action` | NEW（P1，从 subject_detail 拆出） | 2x §1 |
| 7 | (无) | `scene` | NEW（P1） | 2x §1 |
| 8 | `lighting` | `lighting` | PROMOTED（P1→P0）+ RE-SOURCE | 2x §2.2 |
| 9 | `composition` | `composition` | PROMOTED（P2→P1）+ RE-SOURCE | 2x §2.2 |
| 10 | `lens` | `camera_specs` | RENAMED + RE-SOURCE | 2x §2.1 |
| 11 | `style_family` | `style_family` | SAME（vocab 扩 6 项） | 2y §3 |
| 12 | `style_specific` | `style_specific` | SAME（vocab 扩 16 项） | 2y §4 |
| 13 | `mood` | `mood` | SAME（vocab 新增） | 2y §6 |
| 14 | (无) | `text_in_image` | NEW（P1） | 2x §1 |
| 15 | (无) | `aspect_ratio` | NEW（P1） | 2x §1 |
| 16 | (无) | `dynasty` | NEW（P1 条件） | 2x §1, 1e §1.3 |
| 17 | (无) | `holiday` | NEW（P1 条件） | 2x §1, 1e §2.3 |
| 18 | (无) | `negative_prompt` | NEW（P1 条件） | 2x §1, 2z §3 |
| 19 | (无) | `model_parameters` | NEW（P2 条件） | 2x §1 |
| 20 | (无) | `reference_image` | NEW（P2 条件） | 2x §1 |
| 21 | `artist_ref` | `style_reference` | RENAMED + DEMOTED（P2→P3） | 2x §2.1 |
| 22 | (无) | `output_format` | NEW（P3 自动派生） | 2x §1 |

总计：v1 10 slot → v2 22 slot；NEW 12、RENAMED 3、PROMOTED 2、DEMOTED 1、SPLIT 1、SAME 4。

## 3. v1 → v2 Vocab Diff

### 3.1 新增 16 个 yml

| 文件 | 条目数 |
|---|---|
| `target_model.yml` | 17 |
| `task_type.yml` | 12 |
| `image_type_prefix.yml` | 12 |
| `lighting.yml` | 30（6 功能分组）|
| `composition.yml` | 25（framing × angle × 法则）|
| `camera_specs.yml` | 25+（focal × aperture × film × camera）|
| `mood.yml` | 20 |
| `text_in_image.yml` | 7 模板 |
| `aspect_ratio.yml` | 10 |
| `negative_prompt.yml` | 50+（8 场景）|
| `style_reference.yml` | 20（trait + explicit）|
| `dynasty.yml` | 10 |
| `holiday.yml` | 8 |
| `solar_term.yml` | 24 |
| `landmark_zh.yml` | 15 |
| `model_parameters.yml` | MJ v7 完整参数 |

### 3.2 扩展现有 4 个 yml

| 文件 | v1 → v2 | 主要新增 |
|---|---|---|
| `subject_type.yml` | 5 → 13 | poster / infographic / ui_screenshot / logo_brand / architecture_spaces / illustration_general / food_culinary / fashion_apparel |
| `subject_detail.yml` | 33 → ~50 | 中文古风 / 现代场景 / 商业题材 |
| `style_family.yml` | 6 → 12 | editorial_web / cinematic_film / chinese_traditional / retro_futurism / stylized_render / infographic_diagrammatic |
| `style_specific.yml` | 30 → ~50 | Kodak Portra / Cinestill / disposable Y2K / 工笔 / 青绿山水 / 敦煌 / 唐卡 / 莫兰迪 / 侘寂 / origami / LEGO 等 |

### 3.3 重命名 / 重组

| 当前 | v2 改造 |
|---|---|
| style_specific.cinematic | 升 `style_family.cinematic_film`，photoreal 子项保留 `documentary_realism` |
| greg_rutkowski | 改 `epic_fantasy_oil`，desc 改 trait-based |
| mike_winkelmann | 改 `dystopian_megastructure_3d` |
| brutalist | 改 `web_brutalism`；新增 `brutalist_architecture` |
| chinese_ink | desc 加 `no Japanese ukiyo-e style` |

## 4. v1 → v2 Prompts Diff

### 4.1 compose-final.md 拆 5 个子模板

| v1 | v2 |
|---|---|
| `compose-final.md` 单一拼装 | `compose-final.md` 路由调度 |
| — | `compose-tag-flow.md`（SDXL/Pony/Niji/SD 3.5）|
| — | `compose-natural.md`（Flux 2/MJ v7/Ideogram/Recraft/DALL·E 3）|
| — | `compose-zh.md`（即梦/可灵/Kolors）|
| — | `compose-openai-gpt-image.md`（GPT-Image-1/1.5/2）|
| — | `compose-json.md`（NB Pro/Flux 2 复杂场景）|

### 4.2 新增

| 文件 | 用途 |
|---|---|
| `lint.md` | 16 条 lint 规则 |
| `translate.md` | 中→英翻译 + 否定→肯定改写 |

## 5. v1 → v2 models.yml Diff

### 5.1 新增 14 个特征字段

每个模型新增：`released / deprecated / retired_date / default / medium / vendor / prompt_form / negative_supported / weight_syntax / quality_boosters_helpful / max_prompt_words / hard_token_limit / params_in_prompt / slot_overrides`。

scores 拆 `text_render` → `chinese_text_render` + `english_text_render`；新增 `vector_native` / `transparent_bg` / `rewrite_risk`；删除 `lora_control`。

### 5.2 新增 11 个模型（v1 9 → v2 17）

新增：gpt-image-2 / gpt-image-1.5 / gpt-image-1 / flux2_pro / flux2_klein / seedream_4.5 / kolors / ideogram_v3 / recraft_v4 / nano_banana_2 / kling

### 5.3 DALL·E 3 标 deprecated

retired_date 2026-05-12，自动推 gpt-image-2。

### 5.4 引入 slot_overrides 机制

每个模型 `slot_overrides.add` / `remove` 决定 active_slots（参 2x §6.4）。

## 6. 模型条件化机制

```
1. 用户选 task_type (P0 第一问)
2. agent 按 task_type + user_lang 推荐 top-3 target_model
3. 用户选 target_model (P0 第二问)
4. Read models.yml 取 model.slot_overrides
5. 22 默认 slot 集 + add - remove → active_slots
6. 阶段 1 只问 active_slots 中未填的项
7. 用户中途换 m=<id> → 重算 active_slots
```

## 7. 输出范式分流

| 模板 | 适用模型 | 形态 |
|---|---|---|
| `compose-tag-flow.md` | SDXL/Pony/Illustrious/Niji v6/SD 1.5 | 逗号分隔 tag 流 + 独立 negative + (word:1.2) 权重 |
| `compose-natural.md` | Flux 2/MJ v7/Ideogram v3/Recraft V4/DALL·E 3 | 自然语言句段，按模型微调 |
| `compose-zh.md` | 即梦/可灵/Kolors/Seedream/豆包 | 中文 5W1H 段落 |
| `compose-openai-gpt-image.md` | GPT-Image-1/1.5/2 | 结构化字段（INTENT/SCENE/SUBJECT/CONSTRAINTS）|
| `compose-json.md` | NB Pro/Flux 2 多元素 | JSON 模板 + natural fallback |

## 8. lint 规则（16 条）

| id | severity |
|---|---|
| zh_jimeng_param_misuse | error |
| flux_weight_syntax | error |
| chinese_text_wrong_model | error |
| llm_role_injection | error |
| sdxl_missing_negative | warning |
| zh_self_reference_prefix | warning |
| conflicting_styles | warning |
| flux_negative_prompt | warning |
| sd_token_overflow | warning |
| dalle_chinese_policy_risk | warning |
| subject_underweight | warning |
| mj_overlength | info |
| empty_quality_overload | info |
| zh_hanfu_no_dynasty | info |
| artist_overstacking | info |
| psychological_metaphor | info |

详细规则见 `prompts/lint.md`。

## 9. 中文专属支持

### 9.1 词库

- `dynasty.yml`：10 朝代，含 `representative_clothing / architecture_style / painting_technique / palette`
- `holiday.yml`：8 节庆，含 `core_elements / typical_color_palette / typical_aspect_ratio / food`
- `solar_term.yml`：完整 24 节气
- `landmark_zh.yml`：15 地标

### 9.2 路由策略

- 用户输入"古风/汉服" → ask-options 必弹 dynasty 选择题，默认推唐
- 节气/节庆 → 自动注入 motif + palette
- dynasty / holiday / solar_term / landmark_zh 任一非空 → 优先推 Seedream 4.5 / Kolors / GPT-Image-2

## 10. 迁移策略

### 10.1 v2 与 v1 并行

- v1 文件保持原位
- v2 文件落到 `v2/` 子目录
- skill 入口（`SKILL.md` frontmatter）默认仍指 v1

### 10.2 验收期建议

1. 第 1 周：v2/SKILL.md 跑 5 个标杆 case（写实人像 / 海报中文 / SDXL 动漫 / Flux 2 写真 / Recraft logo）
2. 第 2 周：跑全 17 模型 × 5 task_type 矩阵，验证 slot_overrides
3. 第 3 周：跑 16 条 lint 命中/误报率
4. 第 4 周：邀请 5+ 用户实测

### 10.3 切换步骤

- v2/ 内容上提到根目录，覆盖 v1
- v1 备份到 `archive/v1-2026-04/`
- skill 元数据切到新版

## 11. Backlog（v2 未做、留给 v3）

| 项目 | 原因 |
|---|---|
| `compose-phase.md` PHASE 范式 | 仅 ~3% 顶级用户场景 |
| `vocab/compatibility_matrix.yml` 权重语法转换器 | v2 lint 已覆盖剥除，自动转换是优化 |
| `vocab/quality_boosters.yml` 矩阵化 | v2 在 fill-empty.md 内手写规则 |
| Sora Image / 视频副产物 | 用例稀疏 |
| GPT-5.4-image-2 / Gemini 3 Pro Image | 厂商 API 形态尚未稳定 |
| 自动 prompt 改写 / image-to-prompt 反推 | 需独立 skill |
| `prompts/pitfalls/` 完整化 | v2 仅做核心 4-5 篇 |
| 飞书图文工作流集成 | 跨 skill 编排 |
| 成本估算与 batch 路由 | pricing 字段位已留 |
