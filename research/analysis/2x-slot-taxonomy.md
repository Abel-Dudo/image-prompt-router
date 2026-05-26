# Phase 2X: slot 维度差距分析

## 调研依据

| 报告 ID | 与 slot 设计直接相关的最关键发现 |
|---|---|
| **1a** GitHub Awesome（12 仓库） | §1 业界 6-8 大块 schema 收敛；§2 顺序惯例；§3 质量收尾词分裂；§4 negative 模型支持矩阵；§9 改进建议（scene/action/output_format/parameters/negative） |
| **1b** 重点仓库精读（5 仓库） | §1.2 freestylefly 任务/用途轴 12 类；§3 artist 改 trait-based；§4 constraint/避坑指南成标配；§5 camera/film stock 词库；§6 lighting 七大功能分组；§7 negative 按场景分类 |
| **1c** 社区画廊 110 条 | §3.1 摄影器材身份；§3.2 摄影师锚点替代退役画师；§3.5 取景词；§7 中文用户 85% 在 prompt 开头自指模型；§10.8 追问优先级 "光线 > 镜头 > 写实vs风格化 > 情绪 > 构图 > 主体" |
| **1d** 8 模型官方文档 | Flux2 不支持 negative；MJ 用 `--no`；SD3.5/Seedream/Recraft 推荐 negative；MJ 独有 `--ar/--s/--c/--w/--seed/--sref/--cref/--oref`；§4 negative 路由三档 |
| **1e** 中文社区 | §1.1 中文模型原生中文最佳；§1.3 翻译陷阱（朝代/诗意/地标）；§2.1-2.3 国风/古风/节庆词库；§7 节庆+二十四节气完全空白；§9.1 中文路由+朝代追问；§9.4 反误区提示 |

---

## 1. 缺失的 slot（NEW）

每条 NEW 都至少 ≥ 2 份报告交叉支撑。

| slot key | 中文名 | 优先级 | 选项来源 | 模型条件化 | 报告依据 | 理由 |
|---|---|---|---|---|---|---|
| `task_type` | 任务类型 | **P0** | vocab | 适用所有 | 1a §1 / 1b §1.2 / 1c §4 / 1e §1.4 | freestylefly 把 prompt 按"图像功能"分 12 类（UI/海报/信息图/产品/角色/建筑…），现 skill 完全缺失这一轴 |
| `target_model` | 目标模型 | **P0** | vocab | — | 1a §6 / 1d 全文 / 1c §6 / 1e §4.3 | 选模型决定 prompt 形态（tag vs natural / 是否带 negative / 中英文 / JSON），所有后续 slot 由它决定 |
| `scene` | 场景 / 环境 | **P1** | vocab + LLM | 适用所有 | 1a §1 / 1b §1.1 / 1c §3.5 / 1d Flux2 `[SUBJECT, LOCATION, …]` / 1e §7 国风地标 | Flux2/Seedream/Z-Image/MJ 模板都把 setting 当独立块；现 skill 把"场景"塞进 subject_detail 是错误压缩 |
| `action` | 动作 / 姿态 | **P1** | LLM | 适用所有 | 1a §1（Z-Image / NB Pro 独立块） / 1b §2.1 / 1c §2 / 1d Seedream / Kling 5W1H | 业界共识把 action 独立；人像/场景叙事的成败几乎都在动作描述上 |
| `negative_prompt` | 反向词 | **P1** | vocab + LLM | **仅 SD/Niji/SD3.5/Seedream/Recraft/Kling**；Flux2/DALL·E3/MJ 不显示 | 1a §4 / 1b §4/§7 / 1c §6 / 1d §4 / 1e §9.4 | SD 系不加 negative 几乎必出"塑料人/星巴克唐美女"；Flux2 必须主动告知用户 negative 无效 |
| `text_in_image` | 图中文字 | **P1** | LLM | 适用所有，模型推荐分流 | 1a §3 Flux2 引号包文字 / 1b §2.3 / 1d Ideogram/Seedream4.5 旗舰 / 1e §1.1 即梦/可灵 ~97% | 决定模型路由：英文短词→Ideogram；英文段落/vector→Recraft；中文文字→Seedream/Kolors/NB Pro |
| `aspect_ratio` | 长宽比 / 尺寸 | **P1** | vocab | 适用所有 | 1a §6 / 1b §4.2 / 1c §3 / 1d 各模型 size / 1e §2.5 | 几乎所有模型的硬参数；中文小红书/公众号/抖音/电商主图必须前置 |
| `model_parameters` | 模型参数 | **P2** | LLM + vocab | **仅 MJ v7** | 1a §6 / 1c §6 / 1d MJ v7 完整参数表 | 仅 MJ 用命令式参数，其它模型应隐藏 |
| `output_format` | 输出形态 | **P3（自动派生）** | LLM | 由 target_model 隐式决定 | 1a §6/§9.A.3 / 1b §8.4 / 1c §2 PHASE 范式 / 1d Flux2 复杂场景 JSON | 决定 tag 流 / 自然语言段 / JSON 块 / 中文段 / 分阶段 brief |
| `dynasty` | 朝代 | **P1（条件）** | vocab | **仅中文模型 + 国风/古风** | 1e §1.3 / §2.1 / §5#7 / §8#2（Seedream 论文 7.4 节 350 条 benchmark） / 1b §4.2 | 写"古风/汉服"不指定朝代→模型按训练偏好选 |
| `holiday` / `solar_term` | 节庆 / 节气 | **P1（条件）** | vocab | **仅中文模型 + poster/social_media task** | 1e §1.4 / §2.3 / §7 / §9.2 / §10 | 春节/中秋/二十四节气完全空白；中文商业场景核心 |
| `reference_image` | 参考图 | **P2（条件）** | LLM | MJ v7 / Flux2 / Seedream4.5 / Recraft / Kling | 1a §8#5 / 1d Flux2 `image_prompt` / MJ v7 `--cref/--oref/--sref` / Seedream 多图 / Recraft `style_reference_images` / 1c §6 | 当用户已有参考图时，整套 prompt 写法和路由都不一样 |

**不建议加为独立 slot 的候选**：

- `camera`（独立于 lens）：1a/1b/1c 业界惯例 camera body + focal length 一组词，应在改名后的 `camera_specs` 内扩展 vocab。
- `color/palette`：1a §1 业界单列，但 1c 数据用户大多塞 mood/lighting/style；保留为 lighting/style_specific 子项即可。
- `quality_boosters`：1a §3 是模型特性，应在 compose-final 按 target_model 自动注入或剥离，不是独立 slot。

---

## 2. 需要修改的 slot（RENAME / RE-PRIORITIZE / RE-ORDER / RE-SOURCE）

### 2.1 RENAMED

| 当前 | 建议改名 | 理由 | 依据 |
|---|---|---|---|
| `medium` | `image_type_prefix` | 1b §8.5："`cinematic photo of` / `line art drawing of` / `concept art of` / `3d render of` 这种前 3 词决定渲染路径"；远比"medium"准确 | 1b §8.5、1a §9.A.2 |
| `artist_ref` | `style_reference`（artist 或 trait） | 1b §3.2 freestylefly "慎用大师名，建议用 trait-extraction"；1a §3 Flux2 反对 artist tag；1c §3.2 摄影师锚点替代退役画师 | 1a §8#10、1b §3、1c §3.2 |
| `lens` | `camera_specs`（相机/镜头/胶片三合一） | 1b §5、1c §3.1 业界惯例 camera body + focal + aperture + film stock 一组词 | 1b §5.1-5.4、1c §3.1 |

### 2.2 PROMOTED

| slot | 现状 | 建议 | 理由 |
|---|---|---|---|
| `lighting` | P1 | **P0**（紧跟 subject_detail）| 1c §10.8 真实数据"光线几乎决定成败"是追问首位；1b §6.3 SD 对 cinematic/golden hour/Rembrandt 响应最强 |
| `composition` | P2 | **P1** | 1a §1 业界 8 大块标配；1c §3.5 取景词高频；1d Recraft/SD3.5 模板 composition 前位 |
| `medium`（→ `image_type_prefix`） | P2 | **P0** | 渲染路径靠它锁定；前 3 词决定结果 |

### 2.3 DEMOTED

| slot | 现状 | 建议 | 理由 |
|---|---|---|---|
| `artist_ref`（→ `style_reference`） | P2 | **P3 / 仅用户主动启用** | 1a §8#10 Flux2 反对；1b §3.3 伦理回避；1c §9#3 画师从已退役→在世摄影师；1d Flux2/DALL·E3/Ideogram 默认不需要 |

### 2.4 RE-ORDER

当前顺序问题：`medium` 排第 8 位（应为前置）；`composition` 在 `lighting` 之后（反业界惯例）；缺前置关键 slot。

新顺序：

```
target_model → task_type → image_type_prefix → subject_type → subject_detail →
action → scene → lighting → composition → camera_specs →
style_family → style_specific → mood → text_in_image → aspect_ratio →
[条件] dynasty / holiday / negative_prompt / model_parameters / reference_image →
style_reference（最后，可选）
```

### 2.5 RE-SOURCE

| slot | 当前 | 建议 | 理由 |
|---|---|---|---|
| `lighting` | LLM | **vocab + LLM** | 1b §6 业界已有标准 7 功能分组词库（Rembrandt/golden hour/volumetric/rim…），LLM 现编不稳 |
| `composition` | LLM | **vocab + LLM** | 1b §5/§6 / 1c §3.5 高频词稳定 |
| `lens`（→ `camera_specs`）| LLM | **vocab + LLM** | 1b §5 film stock / camera body / focal length 都有共识表 |
| `mood` | LLM | **保持 LLM** | 1a §8#9"业界没有 Mood 统一词库" |

---

## 3. 需要拆分的 slot（SPLIT）

| 原 slot | 拆出 | 理由 | 依据 |
|---|---|---|---|
| `subject_detail` | 拆出 **`action`**（独立 slot） | subject_detail 既塞主体细分又隐含动作；业界把 action 独立 | 1a §1 / 1b §2.3 / 1c §3 / 1d Seedream/Kling |
| `lighting` | **vocab 内部分组**（时段/雕塑型/来源型/体积型），不拆 slot | lighting 一锅烩 6 子维度；但拆多 slot 会让追问轮次过长 | 1b §6.2 / 1c §3.4 / sd-akashic Stylistic Lighting Study |
| `composition` | **vocab 内部分两组**（framing × angle），不拆 slot；追问给"组合候选"（如"低角度广角"= angle.low + framing.wide）| 1a §1 framing/angle 同级；1b §6.2 / 1c §3.5 用户经常单独给一边 | 1a §1 / 1b §6.2 / 1c §3.5 |
| `style_specific` | **不拆**，vocab 加 color 子项 | 1a §1 业界 color 单列，但 1c 用户主要用 mood/style 表达色彩；1e §2.4 莫兰迪/低饱和是中文专属 | 1a §1 / 1c §3 / 1e §2.4 |

**结论**：实际只新增 1 个 SPLIT slot（`action`）。其它"虚拆"在 vocab 内部分组。

---

## 4. 需要合并的 slot（MERGED）

| 原 slot | 合并方案 | 理由 |
|---|---|---|
| `style_family` + `style_specific` | **保留两层**（不合并）| 当前两层结构优于业界（1a §1 业界一般合并）；1b §1.4 用户路径"先大类再子类"更自然 |
| `lens` + `medium` | **不合并**，重定位 | 1b §8.5 medium 真实角色是"图像类型前缀"，和 lens 是两种不同东西；改名后冲突消失 |
| `lighting` + `mood` | **不合并**，部分词条交叉 | 1b §6.2 lighting 的"强度+情绪"分组（cinematic/dramatic/moody）确实在 mood 范围；但分开能让用户明确区分"光怎么打"和"画面什么情绪" |

**结论**：没有 slot 真正需要合并。

---

## 5. 需要删除/降级的 slot（REMOVED / DEMOTED）

| slot | 处理 | 理由 |
|---|---|---|
| `artist_ref` | **不删，重命名 `style_reference` + P2 → P3 + 仅用户主动** | 1a §8#10 Flux2 反对；1b §3.2 freestylefly 避坑；1c §9#3 画师锚点转向"在世摄影师"；1d 多家默认不需要 |
| 其它 | 无 | 现有 9 个其它 slot 都有保留价值 |

---

## 6. 模型条件化策略

### 6.1 三级 slot 分类

- **核心 slot（all_models）**：task_type / image_type_prefix / subject_type / subject_detail / action / scene / lighting / composition / camera_specs / style_family / style_specific / mood / aspect_ratio / text_in_image。
- **条件 slot（model-specific）**：由 target_model 决定。
- **可选 slot（user-opt-in）**：默认不问（reference_image / style_reference）。

### 6.2 条件 slot 决策表

| 条件 slot | 启用条件 | 关闭条件 | 依据 |
|---|---|---|---|
| `negative_prompt` | SDXL/Pony/Illustrious/Niji/SD3.5/Seedream4.5/Recraft V4/Kling | Flux2/DALL·E3/MJ v7（用 `--no`）| 1a §4 / 1d 对比表 |
| `model_parameters` | MJ v7 / v6 | 其它所有模型 | 1a §6 / 1d MJ |
| `dynasty` | 中文模型 **AND** subject/style 命中"古风/汉服/中国传统" | 其它 | 1e §1.3 / §5#7 / §8#2 |
| `holiday` / `solar_term` | 中文模型 **AND** task_type ∈ {poster, social_media} **AND** scene 命中节庆 | 其它 | 1e §1.4 / §2.3 / §7 |
| `text_in_image` 中文子选项 | 中文友好模型 | — | 1d §3 / 1e §1.1 |
| `style_reference` (artist) | MJ v7 / SDXL / Pony / Illustrious | Flux2 / DALL·E3 / Ideogram | 1a §8#10 / 1b §3.3 |

### 6.3 target_model 必须 P0

target_model 决定：(1) 后续 slot 集合；(2) 每个 slot 的 vocab；(3) compose-final 拼装范式；(4) 是否翻译；(5) quality booster 注入或剔除。

替代方案：用户没主动选时，先问 task_type，根据 task_type + 用户语言推荐 top-3 模型让用户选。

### 6.4 SKILL.md slot_priorities 应改为多版本

`models.yml` 给每个模型配 `slot_overrides`：

```yaml
midjourney_v7:
  slot_overrides:
    add: [model_parameters, reference_image]
    remove: [negative_prompt]
flux2_pro:
  slot_overrides:
    remove: [negative_prompt, model_parameters]
seedream_4.5:
  slot_overrides:
    add: [dynasty, holiday]
    remove: [model_parameters, style_reference]
sdxl_pony:
  slot_overrides:
    add: [negative_prompt]
    remove: [model_parameters]
```

---

## 7. 完整修订后的 slot 列表

| # | key | 中文名 | 优先级 | 选项来源 | 模型条件化 | 与原 skill 差异 | 关键依据 |
|---|---|---|---|---|---|---|---|
| 1 | `target_model` | 目标模型 | **P0** | vocab | 适用所有 | **NEW** | 1d 全文 / 1e §9.1 |
| 2 | `task_type` | 任务类型 | **P0** | vocab | 适用所有 | **NEW** | 1b §1.2 |
| 3 | `image_type_prefix` | 图像类型前缀 | **P0** | vocab | 适用所有 | **RENAMED + PROMOTED**（原 `medium`，P2→P0） | 1b §8.5 / 1a §9.A.2 |
| 4 | `subject_type` | 题材大类 | P0 | vocab | 适用所有 | SAME | — |
| 5 | `subject_detail` | 主体细节 | P0 | vocab + LLM | 适用所有 | **SPLIT**（拆出 action） | 1b §2.3 / 1d Seedream |
| 6 | `action` | 动作 / 姿态 | **P1** | LLM | 抽象/产品/UI 题材可跳过 | **NEW**（从 subject_detail 拆出） | 1a §1 / 1b §2.3 / 1d Seedream / 1e Kling 5W1H |
| 7 | `scene` | 场景 / 环境 | **P1** | vocab + LLM | task_type=logo/icon 可跳过 | **NEW** | 1a §1 / 1d Flux2 / 1e §7 |
| 8 | `lighting` | 光线 | **P0**（升级） | **vocab + LLM**（升级）| 适用所有 | **PROMOTED + RE-SOURCE**（P1→P0；LLM→vocab+LLM）| 1c §10.8 / 1b §6 |
| 9 | `composition` | 构图 / 取景 | **P1**（升级） | **vocab + LLM**（升级）| 适用所有 | **PROMOTED + RE-SOURCE**（P2→P1）| 1a §1 / 1b §6.2 / 1c §3.5 |
| 10 | `camera_specs` | 镜头/相机/胶片 | P2 | **vocab + LLM**（升级）| 仅 image_type_prefix 走"摄影"路径 | **RENAMED + RE-SOURCE**（原 `lens`）| 1b §5 / 1c §3.1 |
| 11 | `style_family` | 风格族（含中文新族 国潮/新中式/侘寂 + editorial_web/brutalism/retro_futurism）| P1 | vocab | 适用所有 | **SAME（vocab 大量扩展）** | 1a §9.B.1 / 1e §3 |
| 12 | `style_specific` | 具体风格 | P1 | vocab | 适用所有 | **SAME（vocab 扩展）** | 1a §7 / 1e §2 |
| 13 | `mood` | 氛围 / 情绪 | P1 | LLM | 适用所有 | SAME | 1a §8#9 |
| 14 | `text_in_image` | 图中文字 | **P1** | LLM | 中文文字选项仅在中文模型出现 | **NEW** | 1d / 1e §1.1 |
| 15 | `aspect_ratio` | 长宽比 / 尺寸 | **P1** | vocab | 适用所有 | **NEW** | 1b §4.2 / 1c §3 / 1e §2.5 |
| 16 | `dynasty` | 朝代 | **P1（条件）** | vocab | **仅中文模型 + 国风/古风** | **NEW（条件）** | 1e §1.3/§5/§8 |
| 17 | `holiday` | 节庆 / 节气 | **P1（条件）** | vocab | **仅中文模型 + 营销/海报/social_media** | **NEW（条件）** | 1e §1.4/§2.3/§7/§9.2 |
| 18 | `negative_prompt` | 反向词 | **P1（条件）** | vocab + LLM | **仅 SD/Seedream/Recraft/Kling/Niji** | **NEW（条件）** | 1a §4 / 1b §7 / 1d §4 |
| 19 | `model_parameters` | 模型命令式参数 | **P2（条件）** | vocab | **仅 MJ v7/v6** | **NEW（条件）** | 1a §6 / 1d MJ |
| 20 | `reference_image` | 参考图 | **P2（条件）** | LLM | MJ v7 / Flux2 / Seedream4.5 / Recraft / Kling | **NEW（条件）** | 1a §8#5 / 1d 各家 |
| 21 | `style_reference` | 风格参考（trait > artist）| **P3（用户主动）** | LLM + vocab | MJ v7 / SDXL / Pony / Illustrious 默认提供；Flux2/DALL·E3/Ideogram 默认隐藏 | **RENAMED + DEMOTED**（原 `artist_ref`，P2→P3）| 1a §8#10 / 1b §3 / 1c §3.2 |
| 22 | `output_format` | 输出形态 | P3（自动） | LLM | 由 target_model 隐式决定 | **NEW（自动派生）** | 1a §8#1 / 1b §8.4 |

**总数**：22 slot（实际会话根据 model 条件化通常呈现 14-18 个）。

### 7.1 默认会话形态（英文 Flux2 用户）

```
P0 (4): target_model → task_type → image_type_prefix → subject_type
P0 (1): subject_detail
P0 (1): lighting
P1 (5): action → scene → composition → style_family → style_specific
P1 (3): mood → text_in_image → aspect_ratio
P2 (1): camera_specs（条件）
[skip] negative / dynasty / holiday / model_parameters / reference_image / style_reference
```

约 12-14 轮可收敛。

### 7.2 中文国风海报场景

```
P0 (4): target_model=Seedream4.5 → task_type=poster → image_type_prefix=插画 → subject_type=人物
P0 (1): subject_detail（汉服仕女）
P0 (1): lighting
P1 (8): action → scene → composition → style_family=国风 → style_specific=工笔 →
        mood → text_in_image → aspect_ratio=3:4小红书
P1 (2 conditional): dynasty=宋制 → holiday=中秋
```

约 14-16 轮。

---

## 8. 决策依据汇总

### 8.1 5/5 报告全部支撑（最高置信度）

- **加 `target_model`**：1a 全篇 / 1b 引擎差异化 / 1c §6 / 1d 全文 / 1e §9.3
- **删 `artist_ref` 默认追问 / 改 `style_reference` 降 P3**：1a §8#10 / 1b §3.1-3.3 / 1c §3.2 / 1d 多家 / 1e §1.3

### 8.2 4/5 报告支撑（高置信度）

- **加 `task_type`**：1a §1 / 1b §1.2 / 1c §4 / 1e §1.4（仅 1d 不涉及）
- **加 `scene`**：1a §1 / 1b §1.1 / 1c §2 / 1d Flux2/Seedream/Kling 模板
- **加 `aspect_ratio`**：1a §6 / 1b §4.2 / 1c §3 / 1d 各模型 size / 1e §2.5
- **`lighting` 升 P0**：1a §1 / 1b §6 / 1c §10.8 / 1d Flux2/SD3.5
- **`medium` 改 `image_type_prefix` 升 P0**：1a §9.A.2 / 1b §8.5 / 1c §9 / 1d Recraft/Flux2
- **加 `text_in_image`**：1a §3 / 1b §2.3 / 1d §3 / 1e §1.1

### 8.3 3/5 报告支撑（中置信度）

- **加 `action`**：1a §1 / 1b §2.3 / 1d Seedream/Kling
- **加 `negative_prompt`（条件）**：1a §4 / 1b §4/§7 / 1c §6 / 1d §4
- **`composition` 升 P1**：1a §1 / 1b §6 / 1c §3.5 / 1d Recraft/SD3.5
- **加 `model_parameters`（条件，仅 MJ）**：1a §6 / 1c §6 / 1d MJ

### 8.4 2/5 报告支撑（中低置信度，但条件性强）

- **加 `dynasty` / `holiday`（仅中文）**：1e §1.3-§7 核心 / 1c §7 旁证
- **加 `reference_image`（条件）**：1a §8#5 / 1d 多家
- **`lens` 改 `camera_specs`**：1b §5 / 1c §3.1

### 8.5 1/5 报告支撑（低置信度，建议 backlog）

- **加 `output_format` 显式问**：1b §8.4。建议作为派生项（target_model 自动决定），不显式追问
- **`color_palette` 拆为独立 slot**：1a §1。建议先在 vocab 内扩展
- **`framing` × `angle` 拆开 `composition`**：1a §1。建议在 vocab 内分组

---

## 9. 一句话结论

把 10-slot 升级到 22-slot，核心扩展是引入 **`target_model` + `task_type` + `image_type_prefix`** 三个前置 P0（决定路由），新增 P1 自然块 **`action / scene / lighting (升级) / text_in_image / aspect_ratio`**（业界 6-8 大块拼齐），并把 **`negative_prompt / model_parameters / dynasty / holiday / reference_image / style_reference`** 全部做成模型条件化 slot，避免 Flux2 用户被问 negative 这种无效问题。最重要的两个改名重定位：`medium` → `image_type_prefix` 升 P0；`artist_ref` → `style_reference` 降 P3。
