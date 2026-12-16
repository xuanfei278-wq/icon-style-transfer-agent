# Same-Thread Incremental JSON Diff Patch Template (v4.1)

> **Rule**: Never start a new chat for iterative rounds (`Round 2` to `Round 5`) of the same icon set. Paste this surgical JSON Diff directly into the **same generator conversation thread** so passing craft/color traits stay locked while failing dimensions are surgically repaired.
> **Schema Consistency**: Every key inside `json_diff_patches` strictly matches the canonical keys in `schema/style-dna-v2.schema.json` (`dim0_structural_anatomy`, `dim1_rendering_paradigm` .. `dim8_guardrails_and_anti_leakage`, and `subject_slot`).

---

```json
{
  "round": 2,
  "max_autonomous_rounds": 5,
  "mode": "same_thread_incremental_json_diff_patch",
  "previous_blind_critic_score": "<PREVIOUS_SCORE>",
  "anti_oscillation_lock": [
    "LOCK passing traits from the previous round (do NOT invert previously stabilized container or color settings)."
  ],
  "geometry_inertia_override": "OPTIONAL (Enable ONLY if a stubborn silhouette failed to change across 2 consecutive same-thread turns): Do NOT trace the frozen pixel silhouette of the previous turn for the specified broken object(s). Rebuild their geometry fresh against the Turn 1 attached reference while preserving all passing material and lighting traits.",
  "visual_reference_rule": "Re-align ONLY the failing dimensions below against the ORIGINAL ATTACHED REFERENCE IMAGE from Turn 1. Keep 0% source-domain object or label-copy reuse, EXACT reference grid layout (rows x cols) & icon count (N), exact label typography layout with 100% NEW target-industry function names (zero garbled characters), and pure solid background.",
  "json_diff_patches": {
    "dim0_structural_anatomy": {
      "REMOVE_COMPLETELY": [
        "<Specific structural defect detected by Blind Critic, e.g. floating mid-air rear backdrop / protruding bottom tray / thin horizontal baseline stroke>"
      ],
      "PATCH": "<Exact surgical fix for spatial skeleton, width ratio, breakout, and flush bottom grounding>"
    },
    "dim1_rendering_paradigm": {
      "REMOVE_COMPLETELY": [
        "<Specific paradigm drift, e.g. glossy 3D plastic C4D look / flat 2D drift / cross-icon style split>"
      ],
      "PATCH": "<Exact rendering spectrum alignment fix>"
    },
    "dim2_projection_and_perspective": {
      "PATCH": "<Fix any conflicting tilt, e.g. replace 45-degree rotated object with strict front-facing elevation>"
    },
    "dim3_surface_and_edge_craft": {
      "PATCH": "<Fix matte/grain/satin finish, 0px lineless rule, edge sharpness, or translucency>"
    },
    "dim4_lighting_and_gradient_budget": {
      "PATCH": "<Fix light direction, highlight softness, internal AO, or floor contact shadow>"
    },
    "dim5_geometric_form_grammar": {
      "PATCH": "<Fix corner-radius language, simplification budget, or detail_floor_48px readability>"
    },
    "dim6_color_architecture": {
      "PATCH": "<Fix luminance floor, dark-hole accents, saturation balance, or white-on-white edge separation>"
    },
    "dim7_canvas_and_container_spec": {
      "PATCH": "<Fix grid_rows / grid_cols / total_icon_count / aspect ratio / label_spec typography or spelling>"
    },
    "dim8_guardrails_and_anti_leakage": {
      "UNCHANGED_OR_ADD_BLACKLIST": "100% pure solid flat background matching reference, EXACT reference rows x cols layout & icon count (N), zero watermarks, zero garbled text, zero source-domain objects"
    },
    "subject_slot": {
      "flexible_form_swap_if_needed": [
        {
          "index": 1,
          "action": "PATCH | REPLACE_COMPLETELY",
          "reason": "<Why the old form clashed with reference anatomy/perspective/palette>",
          "primary_form_en": "<Cleaner concrete primary geometric form in English>",
          "secondary_form_en": "<Optional single secondary accent in English>",
          "label_display_text": "<Target UI label text if label_spec.has_labels is true>"
        }
      ]
    }
  }
}
```
