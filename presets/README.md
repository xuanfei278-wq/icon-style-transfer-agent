# Presets｜精选风格 JSON 库（预留目录）

本目录用于存放经老师确认收录、并通过 v4.1 闭环测试的**高复用金刚区风格 DNA JSON 预设**。

## 收录标准
1. 文件命名采用英文短横线风格：`<style-slug>.json`（例如 `grainy-matte-0deg.json`）。
2. 必须完整符合 [`../schema/style-dna-v2.schema.json`](../schema/style-dna-v2.schema.json) 规范，包含 `dim0_structural_anatomy`、8 维视觉基因与完备的 `dim8_guardrails_and_anti_leakage`（反翻车护栏）。
3. 必须经过至少一次**跨行业迁移验证**，且对应原图与终版对比图已同步归档至 `../cases/`。
