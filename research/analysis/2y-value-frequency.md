# Phase 2Y: 词频缺口分析

> 范围：基于 Phase 1 的 5 份报告（1a/1b/1c/1d/1e），对 16 个 slot 维度逐一列出业界 top-20 高频值，并比对 4 个 vocab/*.yml 词库的覆盖度。

## 调研依据

- **1a** GitHub awesome：willwulfken MJ Reference / Dalabad / freestylefly / wolfden PromptStylers / fairy-root Flux-Prompt-Generator / mikhail-bot SD-negative
- **1b** 重点精读：willwulfken（22 并列 style 维度）/ Dalabad（21 模板）/ freestylefly（21 任务模板）/ sd-akashic
- **1c** 社区画廊（110+ 条）：Lexica / PromptHero / Civitai / Seedream 227 / 即梦 / Liblib
- **1d** 官方文档：BFL Flux 2 / MJ v7 / SD 3.5 / DALL·E 3 / Ideogram 3 / Seedream 4.5 / Recraft / Kling
- **1e** 中文社区：Seedream 论文 2.0/3.0 / Kolors / Liblib / 三层公式 / 24 节气

## 总览统计

| slot | 当前词库 | top-20 命中 | 缺失 | 缺失率 |
|---|---|---|---|---|
| subject_type | 5 | 9/20 | 11 | 55% |
| subject_detail | 33 | 11/20 | 9 | 45% |
| style_family | 6 | 6/12 | 6 | 50% |
| style_specific | 30 | 14/30 | 16 | 53% |
| lighting | 0 | 0/30 | 30 | 100% |
| mood | 0 | 0/20 | 20 | 100% |
| composition | 0 | 0/25 | 25 | 100% |
| medium | 0 | 0/20 | 20 | 100% |
| lens | 0 | 0/20 | 20 | 100% |
| artist_ref | 0 | 4/20 | 16 | 80% |
| negative_prompt | 0 | 0/50 | 50 | 100% |
| task_type | 0 | 0/12 | 12 | 100% |
| dynasty | 0 | 0/9 | 9 | 100% |
| holiday | 0 | 0/8 | 8 | 100% |
| solar_term | 0 | 0/24 | 24 | 100% |
| landmark_zh | 0 | 0/15 | 15 | 100% |

**总结**：4 个已存 slot 覆盖率约 50%；其余 12 个 slot **完全空白**。

---

## 1. subject_type — 题材大类

业界从两条 axis 给题材：(a) 美术品类（人/景/物） (b) 任务功能（freestylefly 12 类）。当前词库只覆盖 (a)。

```yaml
- value: portrait              # ✅ 已在词库 (subject_type.yml: portrait); rank 1
  evidence: 1c §4 portrait 38%; 1b §1.2 Characters & People 21
- value: scene                 # ✅ 已在词库; rank 2
  evidence: 1c §4 scene 24%
- value: product               # ✅ 已在词库; rank 3
  evidence: 1c §4 product 13%; 1b §1.2 Products & E-commerce 35
- value: poster                # ❌ 缺失（被合并进 concept，但海报需文字+品牌色独立约束）; rank 4
  evidence: 1b §1.2 Posters & Typography 73; 1e §2.5 小红书+公众号
- value: infographic           # ❌ 缺失; rank 5
  evidence: 1b §1.2 Charts & Infographics 51; 1c §3.5
- value: ui_screenshot         # ❌ 缺失; rank 6
  evidence: 1b §1.2 UI & Interfaces 73; 1c §3.8 liquid glass UI
- value: logo_brand            # ❌ 缺失; rank 7
  evidence: 1b §1.2 Brand & Logos 23; 1d Recraft V4 vector_native
- value: concept_narrative     # ✅ 已在词库 (concept); rank 8
- value: abstract              # ✅ 已在词库; rank 9
  evidence: 1c §4 Abstract 8%
- value: architecture_spaces   # ❌ 缺失（仅藏在 scene/cozy_interior）; rank 10
  evidence: 1b §1.2 Architecture & Spaces 11; Dalabad Archviz
- value: character_design      # ⚠️ 词库有但叫 'fantasy_character'（subject_detail），应升 type 级; rank 11
  evidence: 1b §1.2 与 portrait 分两类
- value: history_classical     # ❌ 缺失（中文第一大题材）; rank 12
  evidence: 1b §1.2 History & Classical 16; 1e §2.1
- value: food_culinary         # ❌ 缺失; rank 13
  evidence: sd-akashic §J; 1e §2.3
- value: fashion_apparel       # ❌ 缺失; rank 14
  evidence: fairy-root clothing 维度; Dalabad fashion editorial
- value: wildlife_nature       # ❌ 缺失（合并进 scene/natural_landscape）; rank 15
  evidence: Dalabad Animal; MJ Reference Nature_and_Animals
- value: vehicle_transport     # ❌ 缺失; rank 16
- value: still_life            # ⚠️ 词库藏在 product 子项，应升 type 级; rank 17
- value: document_publication  # ❌ 缺失; rank 18
  evidence: 1b §1.2 Documents & Publishing 10
- value: illustration_general  # ❌ 缺失（混入 concept）; rank 19
  evidence: 1b §1.2 Illustration & Art 47
- value: stylized_artwork      # ✅ 通过 abstract 部分覆盖; rank 20
```

## 2. subject_detail — 题材细分（按组）

### 2.1 portrait 组（已 7 个，缺以下重要项）

```yaml
- celebrity_likeness        # ❌; 1c §3.2 Wes Anderson/Ridley Scott 风
- headshot_corporate        # ❌; 1c §4 portrait 28%
- couple_group              # ❌; 1c §3 高频
- lifestyle_candid          # ❌; 1c §3.8 Y2K disposable camera
- ancient_chinese_character # ❌（中文第一题材）; 1e §2.1/§5#7 古风按朝代细分
```

### 2.2 scene 组（已 8 个，缺以下）

```yaml
- modern_city_streetscape   # ❌（不是 cyberpunk_city）; 1c §3.2 街拍 35mm
- interior_modern           # ⚠️ cozy_interior 仅覆盖温馨；缺 modern/minimal
- fantasy_landscape         # ❌; 1a/1c concept 14%
- underwater_scene          # ❌; MJ Reference Nature_and_Animals
- weather_dramatic          # ❌; 1c §3.4 storm/fog/thunderstorm
```

### 2.3 product 组（缺商业摄影主流）

```yaml
- ecommerce_main_image      # ❌; 1b §1.2; 1e §2.5 电商主图
- food_photography          # ❌; sd-akashic §J; 1e §2.3
- cosmetics_skincare        # ❌; 1e §2.5 小红书第一商业品类
- fashion_flatlay           # ❌; 1c §3.5 overhead flat lay/knolling
```

### 2.4 concept / abstract（基本质量合格）

仅缺 `data_visualization`（1b §1.2 Charts 51）

## 3. style_family — 风格族

```yaml
- photorealistic         # ✅; rank 1; 1c §5 47%
- concept_illustration   # ✅; rank 2
- anime_2d               # ✅; rank 3; 1c §5 11%
- cgi_3d                 # ✅; rank 4; 1c §5 13%
- artistic_painterly     # ✅; rank 5
- graphic_design         # ✅; rank 6
- editorial_web          # ❌; rank 7; 1a §8#8 + 1c §3.5 editorial-grid/scrollytelling/bento
- cinematic_film         # ⚠️ 词库藏在 photorealistic 子项 cinematic 应升 family; rank 8
  evidence: 1b §2.1 Cyberpunk; 1c §3.4
- retro_futurism         # ❌; rank 9; 1c §3.8 vaporwave/Y2K/lo-fi
- chinese_traditional    # ❌（中文第一风格族）; rank 10; 1e §2.1/§3
- stylized_render        # ❌（混入 cgi_3d）; rank 11; 1c §5 origami/LEGO/Q版
- infographic_diagrammatic # ❌; rank 12; 1b §1.2 Charts 51
```

## 4. style_specific — 具体风格

### 4.1 photorealistic 子组（已 7 个）

```yaml
- national_geographic        # ✅ (nat_geo)
- fashion_editorial_vogue    # ✅
- wedding_photography        # ❌; 1c §4
- kodak_portra_lookbook      # ⚠️ film_grain_70s 接近，应单独命名 Kodak Portra（业界标杆）; 1b §5.2 + 1c §3.1
- cinestill_800t_neon        # ❌; 1b §5.2; 1c §3.1 anamorphic bokeh
- disposable_camera_y2k      # ❌; 1c §3.8 直闪+light leaks+date stamp
- polaroid_instax            # ❌; MJ Camera.md
- iphone_flash_party         # ❌（最年轻摄影风格）; 1c §3.1
```

### 4.2 concept_illustration 子组（已 6 个）

```yaml
- neonpunk_synthwave         # ❌; 1c §8
- atompunk_50s_scifi         # ❌
- biopunk_organic_tech       # ❌
```

### 4.3 anime_2d 子组（已 6 个）

```yaml
- webtoon_korean             # ❌; 1c §5
- danbooru_anime_xl          # ❌（业界 anime SD 派标杆）; 1a §3 Niji/Animagine; 1c §6 SD/Pony 必带
```

### 4.4 cgi_3d 子组（已 6 个）

```yaml
- blender_clay_render        # ✅ (clay_render)
- origami_paper_craft        # ❌; 1c §5
- lego_minifigure            # ❌; 1c §5
```

### 4.5 artistic_painterly 子组

```yaml
- chinese_gongbi             # ❌（中文国画必备）; 1e §2.1+§7
- qinglv_shanshui            # ❌; 1e §2.1
- dunhuang_mural             # ❌; 1e §2.1
- thangka_tibetan            # ❌; 1e §2.1
- art_nouveau_mucha          # ✅ (art_nouveau)
- chinese_ink                # ⚠️ 词库 chinese_ink 在 MJ 易出日式 ukiyo-e；应改 desc 加 'no Japanese style'; 1e §5#6
```

### 4.6 graphic_design 子组

```yaml
- bento_grid_modular         # ❌; 1a §A.1; 1c §3.8
- glassmorphism_liquid       # ❌; 1c §3.8 liquid glass UI/frosted glass
- neo_brutalism_web          # ⚠️ 词库 brutalist 应明确 web 派
- morandi_low_saturation     # ❌（中文第一色彩流派）; 1e §2.4+§8#9
- wabi_sabi_neo_chinese      # ❌; 1e §2.4
```

## 5. lighting — 光线（top-30，全部 ❌ 缺失）

来源：1a §A.B.3 + 1b §6（MJ Reference Lighting + sd-akashic Stylistic Lighting Study 7 强响应词）+ 1c §3.4。

### 5.1 时段类（rank 1-5）
- `golden_hour` (1) — 1b §6.3 sd-akashic 7 强响应词；1c §3.4
- `blue_hour` (2)
- `magic_hour` (3)
- `overcast_diffuse` (4)
- `midday_harsh_sun` (5)

### 5.2 雕塑型 / 人像（rank 6-11）
- `rembrandt_lighting` (6) — 1b §6.2 雕塑型分组首位；1c §3.4 高频
- `split_lighting` (7)
- `loop_lighting` (8)
- `butterfly_lighting` (9)
- `clamshell_lighting` (10)
- `broad_short_lighting` (11)

### 5.3 来源 / 方向（rank 12-15）
- `rim_light` (12) — 1b §6.3 sd-akashic 7 强响应词；1c §3.4 golden backlight rim light
- `backlight` (13)
- `side_light` (14)
- `top_down_lighting` (15)

### 5.4 体积 / 氛围（rank 16-20）
- `volumetric_lighting` (16) — 1b §6.3 sd-akashic 7 强响应词第二
- `god_rays` (17)
- `anamorphic_lens_flare` (18) — 1c §3.4
- `haze_atmosphere` (19)
- `caustics` (20)

### 5.5 自然 / 人造（rank 21-27）
- `studio_softbox` (21)
- `neon_practical` (22) — 1a/1c
- `candle_torch` (23)
- `moonlight` (24)
- `high_key` (25) — 1c §3.4
- `low_key` (26) — 1c §3.4
- `chiaroscuro` (27)

### 5.6 数字 / 后处理（rank 28-30）
- `hdri_global_illumination` (28)
- `ray_tracing` (29)
- `lifted_shadows_overexposed` (30) — 1c §3.4 overexposed by 1-2 stops, lifted shadows, desaturated palette

## 6. mood — 氛围（top-20，全部 ❌）

业界无统一词库（1a §8#9）。从 1b/1c 高频形容词归纳：
1. cinematic_dramatic / 2. moody_melancholic / 3. ethereal_dreamlike / 4. epic_grand / 5. cozy_warm / 6. mysterious_eerie / 7. playful_whimsical / 8. minimalist_serene（1e 奶油风/侘寂）/ 9. nostalgic_retro（1c Y2K/lo-fi）/ 10. energetic_dynamic / 11. romantic_soft（1c 婚纱）/ 12. hopeful_uplifting（1e 国漫）/ 13. dark_brooding / 14. futuristic_optimistic（solarpunk）/ 15. chill_lofi / 16. tense_thriller（cyberpunk）/ 17. sublime_awe / 18. humorous_quirky / 19. tranquil_meditative（1e 国风留白）/ 20. festive_celebratory（1e 节庆）

## 7. composition — 构图（top-25，全部 ❌）

来源：1a §B.4 + 1b §6.1 MJ Camera.md + 1c §3.5。

**framing**: 1.extreme_close_up / 2.close_up / 3.medium_shot / 4.cowboy_shot / 5.full_body / 6.long_shot / 7.wide_shot / 8.establishing_shot / 9.extreme_long_shot

**angle**: 10.eye_level（1b §4.2 古风建议）/ 11.low_angle / 12.high_angle / 13.birds_eye / 14.worms_eye / 15.dutch_angle / 16.over_shoulder / 17.pov_first_person / 18.overhead_flat_lay（1c §3.5）

**法则**: 19.rule_of_thirds / 20.centered_symmetrical（1c §3.5）/ 21.leading_lines / 22.negative_space（1c §3.5 large overexposed white）/ 23.frame_within_frame / 24.knolling（1c §3.5）/ 25.split_screen（1c §3.5）

## 8. medium — 媒介质感（top-20，全部 ❌）

当前藏在 style_specific.desc 里，无法独立组合。

1.oil_painting / 2.watercolor / 3.ink_wash_chinese（1e 必须区分中/日）/ 4.pencil_sketch（1b Dalabad Sketch）/ 5.charcoal_drawing / 6.digital_painting / 7.vector_illustration（1d Recraft V4）/ 8.pixel_art / 9.collage_mixed_media / 10.linocut_woodcut / 11.gouache / 12.acrylic_paint / 13.pastel / 14.papercraft_origami（1c §5）/ 15.felt_textile / 16.claymation / 17.stained_glass / 18.etching_engraving / 19.screen_print_riso / 20.3d_render_octane

来源：1a MJ Drawing_and_Art_Mediums + 1b §1.1 wulfken 22 维度。

## 9. lens — 镜头（top-20，全部 ❌）

### 9.1 focal_length（1b §5.4）
1.14mm_ultra_wide / 2.24mm_wide / 3.35mm_street（街拍纪实）/ 4.50mm_standard / 5.85mm_portrait（经典人像）/ 6.100mm_macro / 7.200mm_telephoto

### 9.2 aperture
8.f1.4_shallow_dof（1b §5 freestylefly K）/ 9.f2.8_subject_separation / 10.f8_landscape / 11.f16_deep_focus

### 9.3 film_stock（1b §5.2 + 1c §3.1）
12.kodak_portra_400（rank 1 业界）/ 13.kodak_gold_200 / 14.cinestill_800t / 15.fujifilm_pro_400h / 16.kodak_ektar_100 / 17.ilford_hp5_bw

### 9.4 camera_body（1c §3.1；§1d 警告 MJ V4+ 对相机型号响应弱）
18.canon_eos_r5 / 19.sony_a7r_iv / 20.hasselblad_x2d（1d Flux 官方示例）

补充：nikon_d850 / leica_m6_film / arri_alexa_mini / iphone_native（1c §3.1 直闪派对）

## 10. artist_ref — 艺术家参考（top-20）

业界**强争议**：Flux 2 官方反对（1d）；freestylefly 建议 trait-based（1b §3.2）；风向已转向"在世摄影师 + 退役画师退出"（1c §3.2）。

### 10.1 在世摄影师（默认推荐）
1.rinko_kawauchi（1c §3.2）/ 2.wes_anderson_director / 3.ridley_scott_director / 4.herb_ritts / 5.national_geographic_house_style（1b Dalabad）/ 6.nick_nichols_wildlife / 7.steve_mccurry / 8.dan_winters / 9.russell_james / 10.tim_walker / 11.annie_leibovitz / 12.gregory_crewdson

### 10.2 退役画师（争议块，可选 explicit）
13.greg_rutkowski — ⚠️ 词库 style_specific.greg_rutkowski 已存但应迁出且改 trait-based "epic fantasy oil painting"（1b §3.3 / 1c §3.2）
14.alphonse_mucha（1b Cyberpunk 模板）
15.wlop_chinese_illustrator
16.craig_mullins（1b 多艺术家组合）
17.moebius_jean_giraud — ✅ 已在 style_specific.moebius
18.syd_mead_concept（1c §3.2）
19.h_r_giger（1c §3.2）
20.hiroshige_japanese（1c §3.2）

当前词库间接覆盖 4 个（greg_rutkowski / mike_winkelmann / moebius / 隐含 Mucha）。

## 11. negative_prompt — 业界标准词条（按 8 场景分组，全部 ❌）

仅 SD/SDXL/Pony/Niji/Animagine/Recraft/Seedream/Kling 支持；Flux 2/DALL·E 3 不支持；MJ 用 `--no` 替代。

来源：1a §4 + 1b §7.3 + 1c §3.6。

**11.1 解剖类**: bad_anatomy / bad_hands / missing_fingers / extra_digit / fewer_digits / fused_fingers / mutated_hands / malformed_limbs / extra_limbs / deformed_face / asymmetric_eyes / cloned_face / gross_proportions

**11.2 画质类**: lowres / low_quality / worst_quality / blurry / jpeg_artifacts / out_of_focus / pixelated

**11.3 画框 / 痕迹**: watermark / signature / text / username / cropped / body_out_of_frame

**11.4 人像专用**: plastic_skin / doll_like / oversaturated_skin / ugly_face / distorted_face

**11.5 古风专用**（1b §4.2 + 1e §5）: modern_elements / modern_clothing / smartphone / wristwatch / sneakers / modern_buildings

**11.6 海报 / 平面**（1b §4.2）: moodboard / presentation_board / mockup / sample_labels / captions / process_sheet / gibberish_text / unreadable_letters

**11.7 摄影写实**（1b §7.3）: illustration / painting / cartoon / anime / 3d_render / cgi

**11.8 SD embedding 形态**（1a §4）: EasyNegative / BadDream / UnrealisticDream

约 50+ 标准词条入库。

## 12. task_type — 任务类型（NEW，全部 ❌）

来源：freestylefly 12 类（1b §1.2）。

```yaml
- portrait_photo        # rank 1
- product_shot          # rank 2
- poster_typography     # rank 3
- infographic           # rank 4
- ui_screenshot         # rank 5
- architecture_render   # rank 6
- character_design      # rank 7
- scene_concept         # rank 8
- illustration_general  # rank 9
- logo_brand            # rank 10
- anime_artwork         # rank 11
- social_cover          # rank 12（小红书/公众号/抖音，1e §2.5）
```

建议每个 task_type 自带 `default_lighting / default_composition / default_aspect_ratio / required_negative` anchor 字段。

## 13. dynasty — 朝代（中文专属 NEW，全部 ❌）

来源：1e §1.3 + §2.1 + §5；Seedream 论文 7.4 节明确朝代细分是评测基准。

1.tang_dynasty 唐 / 2.song_dynasty 宋 / 3.ming_dynasty 明 / 4.qing_dynasty 清 / 5.republic_era 民国（旗袍）/ 6.tang_song_yuan_ming_qing_generic 通用古风 / 7.han_dynasty 汉 / 8.three_kingdoms 三国 / 9.qin_dynasty 秦

建议附加字段：`representative_clothing / architecture_style / painting_technique / palette`。

## 14. holiday — 中国节庆（NEW，全部 ❌）

来源：1e §2.3 + §7。

1.chunjie 春节（灯笼/福字/年画/舞龙/红包）/ 2.yuanxiao 元宵（汤圆/灯）/ 3.qingming 清明（青团/扫墓）/ 4.duanwu 端午（粽子/龙舟）/ 5.qixi 七夕（牛郎织女）/ 6.zhongqiu 中秋（月饼/嫦娥/玉兔/桂花）/ 7.chongyang 重阳（菊花）/ 8.laba 腊八（粥）

建议附加：`core_elements / typical_color_palette / typical_aspect_ratio / food`。

## 15. solar_term — 二十四节气（NEW，完整 24 项，全部 ❌）

来源：1e §2.3 + §7（节气海报是中文营销固定题材）。

**春**: 立春 / 雨水 / 惊蛰 / 春分 / 清明 / 谷雨
**夏**: 立夏 / 小满 / 芒种 / 夏至 / 小暑 / 大暑
**秋**: 立秋 / 处暑 / 白露 / 秋分 / 寒露 / 霜降
**冬**: 立冬 / 小雪 / 大雪 / 冬至 / 小寒 / 大寒

建议附加：`season / motif / weather / food`。

## 16. landmark_zh — 中国地标（NEW，全部 ❌）

来源：1e §2.3 地标。

1.故宫 forbidden_city / 2.长城 great_wall / 3.天坛 tiantan / 4.颐和园 summer_palace / 5.布达拉宫 potala_palace / 6.苏州园林 suzhou_garden / 7.西湖 west_lake / 8.江南水乡 jiangnan_water_town / 9.徽派建筑 huizhou_architecture（马头墙/白墙黛瓦）/ 10.北京胡同 beijing_hutong / 11.上海弄堂 shanghai_lilong / 12.福建土楼 fujian_tulou / 13.丽江古城 lijiang_old_town / 14.平遥古城 pingyao / 15.川西藏式 chengdu_western_tibet

---

## 17. 缺失值汇总（按优先级）

### P0 必补（缺失影响主流场景）

1. **vocab/lighting.yml** — 30 个标准光线词。任何摄影/写实生图都依赖。
2. **vocab/composition.yml** — 25 个 framing + angle + 法则。1c §10 用户追问优先级第 2。
3. **vocab/lens.yml** — focal_length + aperture + film_stock + camera_body 共 25 条。
4. **vocab/task_type.yml** — 12 个任务类型。当前无法路由"做海报/UI/信息图"诉求。
5. **vocab/negative_prompt.yml** — 50+ 标准词条，按 8 个场景分组。SDXL/Pony/Niji/Seedream 必备。
6. **vocab/medium.yml** — 20 个媒介词独立成 slot。

### P1 应补（缺失影响 30%+ 用户）

7. **subject_type 扩展** — 补：poster / infographic / ui_screenshot / logo_brand / architecture / illustration_general / food_culinary / fashion_apparel（8 项）。
8. **style_family 扩展** — 补：editorial_web / cinematic_film / chinese_traditional / retro_futurism / stylized_render / infographic_diagrammatic（6 项）。
9. **vocab/mood.yml** — 20 项业界共识氛围词。
10. **vocab/artist_ref.yml** — 20 项分两组（在世摄影师 + 历史画师），提供 trait-based 描述。
11. **中文专属四件套**: dynasty.yml（10 条）/ holiday.yml（8 条）/ solar_term.yml（24 项）/ landmark_zh.yml（15 条）。

### P2 选补

12. **subject_detail 扩展** — 朝代细分人物 / 电商主图 / 美食摄影 / fashion flatlay / 数据可视化。
13. **style_specific 扩展** — Kodak Portra / Cinestill 800T / disposable camera / iPhone flash / origami / LEGO / 工笔 / 青绿山水 / 敦煌 / 唐卡 / bento / glassmorphism / 莫兰迪 / 侘寂（约 15 条）。
14. **vocab/quality_boosters.yml** — 标注每词在哪些模型有效/有害（SDXL 有效 / Flux 2 有害）。
15. **vocab/compatibility_matrix.yml** — 5 种权重语法对照（A1111/NovelAI/InvokeAI/Diffusers/MJ ::）。

---

## 18. 待重命名 / 重组（已在词库但形态不对）

| 当前位置 | key | 问题 | 建议改造 |
|---|---|---|---|
| style_specific.photorealistic | `cinematic` | cinematic 是独立 family，混淆"摄影写实"与"电影感" | 升为 `style_family.cinematic_film`；photorealistic 下保留 `documentary_realism` |
| style_specific.concept_illustration | `greg_rutkowski` | 业界已退（1b §3.3） | 改 `epic_fantasy_oil`，desc 改 trait 描述 |
| style_specific.concept_illustration | `mike_winkelmann` (Beeple) | 同上风险 | 改 `dystopian_megastructure_3d` |
| style_specific.graphic_design | `brutalist` | 与建筑学 brutalism 混淆 | 改 `web_brutalism`，新增 `brutalist_architecture` |
| subject_detail.scene | `cyberpunk_city` | 应跨 family 共用 | 拆为 `urban_cyberpunk_night`，挂 scene + cinematic_film |
| subject_detail.product | `still_life` | 是 type 级题材 | 升为 `subject_type.still_life`，product 下保留 `commercial_still_life` |
| subject_type | `concept` | 把"海报+电影海报+杂志封面"全合并 | 拆出 poster / cover_art / narrative_concept |
| style_specific.artistic_painterly | `chinese_ink` | MJ 易出 ukiyo-e（1e §5#6） | desc 加 'no Japanese style'；新增 `gongbi` `qinglv_shanshui` `dunhuang_mural` |
| style_specific.anime_2d | `ghibli` | 已对 | 新增兄弟项 `webtoon_korean` 与 `danbooru_anime_xl` |

---

## 19. 中文专属词库设计建议

### 19.1 vocab/dynasty.yml 结构

```yaml
options:
  - key: tang_dynasty
    label: 唐
    period: "618-907"
    representative_clothing: [唐制襦裙, 圆领袍, 披帛]
    architecture_style: [大明宫, 斗拱, 鸱吻]
    painting_technique: [重彩工笔, 金碧山水]
    keywords_zh: [唐, 唐制, 大唐]
    keywords_en: [Tang dynasty, Tang style hanfu]
    palette: [朱红, 石绿, 金, 月白]

  - key: song_dynasty
    label: 宋
    period: "960-1279"
    representative_clothing: [褙子, 宋制汉服, 抹胸]
    architecture_style: [营造法式, 歇山顶, 白墙黛瓦]
    painting_technique: [工笔, 院体画, 水墨写意]
    keywords_zh: [宋, 宋制]
    palette: [天青, 月白, 黛, 茶色]

  # 明 / 清 / 民国 / 汉 / 三国 / 秦 / 战国（同结构）
```

### 19.2 vocab/holiday.yml 结构

```yaml
options:
  - key: chunjie_spring_festival
    label: 春节
    date: "农历正月初一"
    core_elements: [灯笼, 福字, 春联, 红包, 鞭炮, 烟花, 年画, 舞龙, 舞狮, 财神]
    typical_color_palette: [中国红, 金色]
    typical_aspect_ratio: [3:4 (小红书), 9:16 (抖音), 2.35:1 (公众号)]
    food: [年夜饭, 饺子, 年糕]
    keywords_en: [Chinese New Year, Spring Festival, lunar new year]

  - key: zhongqiu_mid_autumn
    label: 中秋
    core_elements: [月饼, 嫦娥, 玉兔, 桂花, 满月, 灯笼]
    typical_color_palette: [深蓝, 金黄, 桂花色]
    keywords_en: [Mid-Autumn Festival, mooncake]
```

### 19.3 vocab/solar_term.yml 结构

```yaml
options:
  - key: lichun
    label: 立春
    season: spring
    motif: [迎春花, 新芽, 春耕]
    weather: 微暖
    food: [春饼, 萝卜]
  - key: jingzhe
    label: 惊蛰
    season: spring
    motif: [惊雷, 蛰虫醒, 桃花]
    weather: 春雷
  # 完整 24 项
```

### 19.4 vocab/landmark_zh.yml 结构

```yaml
options:
  - key: forbidden_city
    label: 故宫
    location: 北京
    architecture_features: [红墙黄瓦, 太和殿, 角楼, 琉璃瓦]
    typical_palette: [紫禁红, 琉璃黄, 朱漆]
    common_subjects: [雪景故宫, 故宫角楼, 太和殿夕阳]
    keywords_en: [Forbidden City, Beijing Imperial Palace]
```

### 19.5 跨 slot 路由建议

- 用户输入 "古风/汉服" → ask-options 必弹 dynasty 选择题（默认推荐唐）
- 用户输入节气名（如 "谷雨"） → 自动注入 solar_term 对应 motif + palette
- 用户输入节庆名 → 自动注入 holiday core_elements + typical_aspect_ratio
- 用户输入地标名 → 注入 landmark_zh architecture_features + typical_palette
- 模型路由：dynasty / holiday / solar_term / landmark_zh 任一字段非空 → 优先推 即梦 4.5 / Seedream / Kolors

---

## 20. 引用

### 调研报告
- /home/abel/.claude/skills/image-prompt-router/research/reports/1a-github-awesome.md
- /home/abel/.claude/skills/image-prompt-router/research/reports/1b-reference-repos.md
- /home/abel/.claude/skills/image-prompt-router/research/reports/1c-community-galleries.md
- /home/abel/.claude/skills/image-prompt-router/research/reports/1d-model-official-docs.md
- /home/abel/.claude/skills/image-prompt-router/research/reports/1e-chinese-sources.md

### 当前词库
- /home/abel/.claude/skills/image-prompt-router/vocab/subject_type.yml
- /home/abel/.claude/skills/image-prompt-router/vocab/subject_detail.yml
- /home/abel/.claude/skills/image-prompt-router/vocab/style_family.yml
- /home/abel/.claude/skills/image-prompt-router/vocab/style_specific.yml

### 关键二级引用
- willwulfken/MidJourney-Styles-and-Keywords-Reference（22 维度分类法）
- freestylefly/awesome-gpt-image-2（12 任务类型 + 21 工业级模板）
- Dalabad/stable-diffusion-prompt-templates（21 即插即用）
- BFL Flux 2 Prompting Guide（Subject + Action + Style + Context）
- Seedream 2.0/3.0 论文（朝代评测 + Glyph-Aligned ByT5）
- Kling 5W1H 公式
- sd-akashic Stylistic Lighting Study（7 强响应词）
