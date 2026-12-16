# icon风格迁移智能体｜Icon Style Transfer Agent（v4.1）

一套面向 **UI 设计师与 UI 教培场景**的**结构化英文 JSON 提示词 + AI 自主闭环校准协议**，专门解决“别人提示词出图很精致，自己换个业务一生成就翻车”的核心痛点。

> **核心理念：神形解耦（Style & Anatomy Locked, Subject Unlocked）**
> - **锁死「神」**：用全英文 `dim0` 空间结构解剖 + 8 维视觉工艺 JSON 锁死风格基因；
> - **解放「形」**：按 `# | 功能 | 形` 原子公式随目标行业自由重构造型，杜绝原图物件泄露；
> - **自主闭环迭代**：挂载原图参考 + 同一对话线程增量 JSON Diff（最多 5 轮）+ 双零上下文独立盲审 + 原图/终版并排对比交付。

---

## 一、支持的使用方式（用法 C：直接用 + 自迭代 + 轻量部署）

1. **直接复用精选风格 JSON（`presets/`）**
   - 从精选风格库挑选已验证的风格 JSON（自带完整反翻车约束词），只需替换 `subject_slot` 里的业务功能与造型即可直接生成统一精致的金刚区图标。
2. **用 Master Prompt 让 AI 自主提炼新风格（`prompts/`）**
   - 学员或设计师遇到喜欢的新参考图时，将参考图 + [`prompts/master-calibrator.en.md`](./prompts/master-calibrator.en.md) 喂给 Gemini / Antigravity 等多模态 AI，由 AI 自主完成 **解析 → 跨行业生图 → 双独立盲审 → 同对话 JSON Diff 迭代（最多 5 轮）→ 原图与终版对比交付**。
3. **让 AI 基于本仓库快速部署轻量教学工作台**
   - 仓库内已完整定义 JSON Schema（`schema/`）、核心协议（`SKILL.md`）与提示词模板（`prompts/`），可直接让 AI 读取仓库结构一键生成面向学员的静态选风格 / 填行业 / 拼装 JSON 教学网页。

---

## 二、7 步闭环自校准工作流（v4.1）

```mermaid
flowchart LR
    S1["1. 原参考图 + 跨行业目标"] --> S2["2. dim0 空间骨架 + 8维英文 JSON"]
    S2 --> S3["3. # | 功能 | 形 原子表"]
    S3 --> S4["4. 挂载原图 + 同线程 JSON 生图"]
    S4 --> S5["5. 原生全尺寸提取 + 零上下文盲审 A"]
    S5 -- "未达标且轮次 < 5" --> S6["6. 同线程 JSON Diff 补丁 / 灵活换形"]
    S6 --> S4
    S5 -- "达标或满 5 轮择优 BEST_OF_5" --> S7["7. 独立盲审 B 终验 + 原图/终版并排交付"]
```

---

## 三、`dim0` + 8 大视觉维度约束总览

所有风格 JSON 严格遵循 [`schema/style-dna-v2.schema.json`](./schema/style-dna-v2.schema.json) 的 **10 个规范顶级键**（盲审模板与补丁模板字段名 100% 同步）：

1. **`dim0_structural_anatomy`（空间骨架）**：层数结构、局部背板比例、破边幅度和底部齐平接地规则；
2. **`dim1_rendering_paradigm`（渲染范式）**：锁定 `L1`–`L6` 精确档位并明文禁用至少 3 个相邻流派（防漂移成假 3D）；
3. **`dim2_projection_and_perspective`（投影透视）**：锁定正交/微仰/等轴视角、正面平整度与挤出厚度做法（禁用局部 45° 歪斜）；
4. **`dim3_surface_and_edge_craft`（材质边缘）**：锁定哑光/颗粒/缎面质感、边缘锐度、`0px` 无描边规则与半透明控制；
5. **`dim4_lighting_and_gradient_budget`（光影预算）**：锁定主光方向、渐变对比档位、高光、内部 AO 与地面接触影；
6. **`dim5_geometric_form_grammar`（几何与 48px 下限）**：锁定圆角语言、零件简化预算与 `detail_floor_48px`（确保 48×48px 移动端不糊）；
7. **`dim6_color_architecture`（色彩架构）**：锁定调性、三阶渐变色卡（亮面/暗面/侧厚）、白平衡与跨行业自由换色策略；
8. **`dim7_canvas_and_container_spec`（画布排版与标签）**：硬锁 `grid_rows`、`grid_cols`、`total_icon_count`、`canvas_aspect_ratio` 与 `label_spec`（排版对齐原图、文案 100% 重写）；
9. **`dim8_guardrails_and_anti_leakage`（反泄露护栏）**：`source_object_blacklist` 穷举原图物件黑名单 + 禁止水印与错字乱码；
10. **`subject_slot`（动态业务造型槽）**：随目标行业自由替换的 `A` / `A + B` 原子化造型表（英文造型字段必填，中文教学备注可选）。

> 更细的字段枚举与避坑细则见 [`PLAYBOOK.md`](./PLAYBOOK.md)。

---

## 四、目录结构

```text
icon-style-transfer-agent/
├── README.md                      # 项目总览与快速上手指南
├── SKILL.md                       # AI 自主校准协议主规范（v4.1，最多 5 轮上限）
├── PLAYBOOK.md                    # 核心思路、7 步标准流程与 5 大类避坑注意事项
├── prompts/
│   ├── master-calibrator.en.md    # 一键喂给 AI 的全英文主控自迭代提示词
│   ├── blind-critic.en.md         # 零上下文 10 项客观清单独立盲审提示词
│   └── json-diff-patcher.en.md    # 同对话增量 JSON Diff + 破除像素惯性模板
├── schema/
│   ├── style-dna-v2.schema.json   # dim0 + 8 维风格基因 + 造型表 JSON Schema
│   └── critic-rubric-v2.json      # 双独立盲审 10 项客观计分与防震荡配置
├── presets/                       # 【预留】正式收录的精选风格 JSON 库
└── cases/                         # 【预留】正式收录的原图 vs 终版对比案例集
```

---

## 五、关键规则速查

- **排版、数量与标签样式 1:1 对齐原图（功能文案按新行业全量重写）**：原图是几行几列、几枚图标、是否带下方功能标签，产出图必须严格 1:1 镜像其**网格排版与文字排版样式**（绝不把 8 枚/10 枚缩水成 4 枚）；下方**功能文案则完全根据目标行业各图标的实际功能自主重写**（0% 照搬原图功能词），保证与原图并排对比时版式与体量完全一致、业务语义彻底切换。
- **语言规范**：风格工程字段（`dim0`–`dim8`、`primary_form_en`、`secondary_form_en`、Diff 补丁与护栏）一律使用精准工程英文；仅图标下方展示文案 `label_display_text` 按目标 App 界面语言填写；中文教学字段（`*_zh`）为可选备注。
- **跨行业验证**：提炼风格 JSON 时，测试方向必须与原参考图行业不同，以此验证提示词的跨行业迁移泛化力。
- **同线程增量迭代**：同一套图标严禁每轮新开对话抽卡；最多迭代 **5 次**（`max_autonomous_rounds: 5`），提前双盲审过线即停，满 5 轮自动择优 `BEST_OF_5` 交付。
- **详细避坑手册**：请完整阅读 [`PLAYBOOK.md`](./PLAYBOOK.md)（涵盖结构解剖、排版数量与功能名对齐、同对话像素惯性、换形原则、画风防漂移与盲审防钟摆 5 大类注意事项）。
