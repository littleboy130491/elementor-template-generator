# Planning Doc -> Elementor JSON Template Instructions

## Goal
Convert the intermediary planning document into valid Elementor JSON.

Flow:
- `design -> planning doc -> json template (this step)`

## Required Inputs
- Planning doc produced from `guides/design-to-docs/figma_to_elementor_doc.md`
- `AGENTS.md` conventions
- Plugin guide files:
  - `guides/{scope}/widget_available.md`
  - `guides/{scope}/json_structure.md`

Planning doc must contain (hard requirements):
- section-level `plugin_scope`
- widget-level `must_have_settings_keys`
- section-level tablet/mobile `container_direction` and `content_order`
- style decisions tagged as `global` or `local`

## Output Contract
Return:
1. Final Elementor JSON template (single JSON object/array as requested)
2. Short validation summary:
  - plugin scope used
  - widget types used
  - assumptions made

Save outputs to:
- JSON template file: `templates/`
- Any global style/external CSS: separate file(s) in `templates/files/`

## Conversion Rules

1. Build tree first
- Create top-level containers from `Page Structure`.
- Apply nested containers from `Section/Container Blueprint`.
- Set `elType`, `settings`, `elements` in valid Elementor hierarchy.
- Respect per-section `plugin_scope` declared in the planning doc.

2. Map visual blocks to widgets
- For each `Widget Mapping` item, assign `widgetType` from `widget_available.md`.
- Use only widgets explicitly present in the selected plugin scope.
- Avoid WooCommerce widgets unless explicitly requested.
- Use `must_have_settings_keys` from planning doc as required minimum settings in JSON.

3. Populate settings safely
- Use keys from `json_structure.md` (or source-validated keys in guides).
- Do not invent settings keys.
- Keep setting value shapes valid (string/object/repeater).

4. Enforce project conventions
- Prefer containers + flexbox layout.
- Use width only when necessary.
- Prefer container-level spacing.
- Avoid local typography/button system styling unless explicitly requested.
- Add custom class/id only when needed.
- Use absolute positioning only when clearly required by design.
- Do not serialize global typography/button tokens as local per-element styling unless explicitly required.

5. Global vs local style policy
- Keep typography and button system styles global.
- Keep local styles focused on:
  - border radius
  - spacing adjustments
  - backgrounds (color/image/video/hover)

6. Responsive behavior
- Apply tablet/mobile overrides only where planning doc specifies differences.
- Avoid unnecessary responsive overrides.
- If planning doc has no explicit responsive specs, generate inferred tablet/mobile overrides from layout intent and list these as assumptions in the validation summary.
- Apply section-level tablet/mobile `container_direction` and `order` exactly when provided in planning doc.

## ID and Structure Rules
- Every node must include:
  - `id` (unique string)
  - `elType`
  - `settings` (object)
  - `elements` (array; empty for leaf widgets)
- Widget nodes must include `widgetType`.
- Keep IDs unique across entire template.

## Suggested Build Sequence
1. Create empty container skeleton per section.
2. Insert widget nodes in correct containers.
3. Fill content settings.
4. Fill allowed local styles.
5. Add responsive overrides.
6. Final validation pass.

## Validation Checklist
Before returning JSON, verify:
- JSON is syntactically valid.
- All widget types exist in chosen `widget_available.md`.
- All settings keys are valid for each widget per `json_structure.md`.
- No WooCommerce widget unless explicitly requested.
- Uses container/flexbox structure.
- Typography/button global styles are not hardcoded locally unless requested.
- No duplicate IDs.
- Every JSON section respects declared `plugin_scope` from planning doc.
- Every mapped widget includes its `must_have_settings_keys`.
- Tablet/mobile container direction and order are implemented per section plan.
- Styles marked `global` in planning doc are not serialized as local element overrides unless explicitly required.

## Enforcement Gate (Mandatory)
- If planning doc misses any hard requirement, stop and return:
  - `Planning doc validation failed`
  - list of missing/invalid fields
- Do not generate JSON until planning doc is corrected.

## Error Handling
If planning doc is incomplete:
- Keep structure deterministic.
- Add minimal assumptions.
- List all assumptions explicitly in validation summary.
- Do not guess unsupported widget types or unknown setting keys.

## Minimal Response Template

~~~md
## Elementor JSON
~~~json
{ ... }
~~~

## Validation Summary
- Scope:
- Widget types:
- Assumptions:
~~~

## Reference Example
- `guides/design-to-docs/example_planning_to_json.md`
