---
name: icon-style-transfer-agent
description: icon风格迁移智能体 — Autonomous structural-anatomy (dim0) + 8-dimension Style DNA extraction, reference-anchored same-thread incremental JSON Diff calibration (capped at 5 rounds max), native full-res image extraction, and Dual Sequential Zero-Context Independent Blind-Critic verification with anti-oscillation guard.
---

# icon风格迁移智能体｜Icon Style Transfer Agent (v4.1 Protocol)

## Language Policy
- **Visual engineering & Style DNA fields (`dim0`–`dim8`, `primary_form_en`, `secondary_form_en`, JSON Diff instructions, and negative guardrails)**: MUST be written strictly in **precise technical English** for maximum visual-model fidelity.
- **Target UI display text (`label_display_text`)**: Uses the target app's display language (e.g. Simplified Chinese or English) ONLY when `dim7_canvas_and_container_spec.label_spec.has_labels` is `true`; optional `*_zh` fields are for human teaching catalogs only and can be omitted from raw generation payloads.
- **User-facing summaries, reports, and teaching explanations**: Automatically match the user's conversation language (default: Simplified Chinese).

## Core Iron Laws
1. **Mandatory Structural Anatomy & Layout Parity First (`dim0_structural_anatomy`)**: Before extracting surface style, dissect BOTH the single-icon spatial skeleton (layer hierarchy, foreground-to-backdrop spatial ratio, silhouette breakout zones, bottom baseline geometry, companion prop placement) AND the **exact full-grid layout parity** (`rows × cols`, total icon count `N`, canvas aspect ratio, inter-icon spacing, AND function-label presence/typography).
2. **Exact Icon Count, Grid Layout & Label Typography Parity (100% NEW Target-Industry Copy)**:
   - **Never shrink the grid** (e.g., never output 2×2 = 4 icons when the reference is 2×4 = 8 or 2×5 = 10!). The generated grid MUST match the reference's exact `rows × cols` count, aspect ratio, and visual spacing 1:1.
   - **Label Layout Matches Reference, Copy Is 100% Newly Authored**: If the reference displays function titles beneath each icon, the generated output MUST also display function titles in the **exact same typography layout** (font weight, color, size, alignment, icon-to-label gap, and concise 2–4 char length rhythm), while the **actual wording MUST be 100% newly invented for each target-industry icon's own function (0% reuse of source-industry label words!)**. Ensure 0% garbled/misspelled characters (if native text rendering produces any typo on high-count grids, cleanly typeset crisp vector UI labels programmatically as fallback). If the reference has no labels, keep the output label-free.
3. **Reference-Anchored Generation with Strict Content-Isolation Disclaimer**: Attach the original reference image to Turn 1 as a **VISUAL STYLE, LAYOUT & STRUCTURAL ANATOMY REFERENCE ONLY**, explicitly forbidding reuse of any source-domain objects listed in `source_object_blacklist`.
4. **Same-Thread Incremental JSON Diff Calibration (NO New Chat Resets!)**: All iterative refinements for the same icon set MUST happen inside the **EXACT SAME generator conversation thread** using surgical JSON Diff patches (modifying ONLY the failing JSON keys while locking passing traits). Never reset to a new chat like gacha.
   - **Geometry Inertia Override**: If a stubborn silhouette fails to change across 2 consecutive same-thread turns, include an explicit `geometry_inertia_override` directive inside the same thread instructing the model to rebuild geometry fresh from Turn 1's reference while preserving the passing craft traits.
5. **Native Full-Resolution Direct Save**: Always extract/save the native full-resolution image directly from the generator (e.g. 2048px+ via direct download or same-origin lossless canvas extraction)—never rely on low-res cropped viewport screenshots.
6. **Max 5 Iterations Cap (`max_autonomous_rounds: 5`) + Dual Sequential Zero-Context Independent Blind Critics**:
   - **Hard Iteration Cap**: Run **at most 5 autonomous rounds (`Round 1` → `Round 5`)** to prevent diminishing returns and excessive wait times.
   - **Dual Independent Blind Verification (`Critic A` → `Critic B`)**:
     - Every round is first graded by a brand-new, zero-context **Independent Blind Critic A** using a **10-point Objective Checklist Rubric** (10 concrete verifiable criteria × 10 pts = 100%, including exact icon count, grid layout, and label parity, minimizing adversarial pendulum bias).
     - Critic A receives ONLY `[Original Reference Image]` + `[Full-Res Generated Image]` + target industry name (zero history, zero JSON, zero prompt text).
     - Whenever a round hits `PASS` (or reaches Round 5 and selects the highest-scoring `BEST_OF_5` candidate), run a second brand-new zero-context **Independent Blind Critic B** (without showing Critic A's output) for final dual confirmation.
     - **Early Stop**: Stop immediately before Round 5 as soon as BOTH Critic A and Critic B sequentially confirm `100% PASS`.
     - **Max-5 Convergence**: If Round 5 finishes without dual 100%, automatically select the **highest-scoring round (`BEST_OF_5`)**, run Critic B final audit on it, and deliver it transparently to the user with the full round-by-round score progression.
   - **Anti-Oscillation Guard**: Track flipped binary structural preferences (e.g. full card vs open air, dark anchor vs pastel lift) across rounds—never swing blindly back and forth across opposite extremes.
   - **Flexible Form Adaptation**: During rounds 1–5, freely redesign or swap any icon subject (`形`) in the `# | 功能 | 形` table if a shape inherently clashes with `dim0_structural_anatomy` or perspective rules.
7. **Mandatory Side-by-Side Final Delivery**: Always stitch a clean high-resolution **Original Reference vs Final Calibrated Native Output** comparison PNG (matching exact layout & scale for apples-to-apples comparison) alongside the final verified JSON.
