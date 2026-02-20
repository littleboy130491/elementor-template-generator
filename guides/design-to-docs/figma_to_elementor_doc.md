# Figma/Screenshot -> Elementor Planning Doc (Intermediary Step)

## Goal
Convert visual input (Figma MCP data and/or screenshots) into a structured planning document that makes JSON generation deterministic.

This step is mandatory before generating Elementor JSON:
- `design -> planning doc (this step) -> json template`

## Inputs
- Figma MCP node/frame info (sizes, hierarchy, spacing, fills, radii, text content)
- Screenshot(s) when MCP data is partial
- Project conventions from `AGENTS.md`
- Widget and JSON references from `guides/*`

## Output Contract
Produce a planning doc with these sections (in this exact order):
1. `Design Summary`
2. `Page Structure`
3. `Section/Container Blueprint`
4. `Widget Mapping`
5. `Styling Plan`
6. `Global vs Local Style Decisions`
7. `Responsive Behavior`
8. `Open Questions / Assumptions`

Do not output Elementor JSON in this step.
Save this generated planning doc in the `docs/` directory.
Responsive behavior for tablet and mobile must always be included in the planning doc.
Each section must declare `plugin_scope`.
Each widget mapping must declare `must_have_settings_keys`.
Each section blueprint must explicitly define tablet/mobile `container_direction` and content `order`.
Each style decision must be labeled `global` or `local`.
Typography and button styles must be recorded as global decisions by default.

## Rules for Interpreting Design

1. Structure first
- Identify top-level sections from visual blocks.
- Use containers and flexbox for all layout decisions.
- Use nested containers for grouped components.
- Use explicit width only when required by design.

2. Widget selection
- For each visual component, choose one widget type from `widget_available.md`.
- Prefer Core Elementor widgets when possible.
- Use Pro/UAE/Unlimited Elements only when required.
- Avoid WooCommerce widgets unless explicitly required.

3. Style discipline
- Keep typography and button system styles global when possible.
- Do not hardcode global font size/family/line-height/text color per element unless required.
- Prefer container-level spacing (padding/gap/margins strategy).
- Use local styling mainly for border radius, spacing adjustments, and backgrounds.
- Use absolute positioning only for intentional overlay/positioned elements.

4. Traceability
- Every section and widget in the plan must include:
  - visual source reference (frame/node/screenshot area)
  - chosen Elementor container/widget
  - reason for that mapping

5. Responsive deduction rule
- Always define tablet and mobile behavior (layout, spacing, sizing, order/stacking).
- If the design source does not provide responsive specs, infer sensible values and record them in `Open Questions / Assumptions` as inferred decisions.

## Planning Doc Template

Use this template:

```md
# Design to Elementor Planning Doc

## 1) Design Summary
- Page type:
- Visual pattern:
- Primary sections detected:

## 2) Page Structure
- Section 1: [name/purpose]
- Section 2: [name/purpose]
- Section 3: [name/purpose]
  - plugin_scope: core|pro|uae|unlimited-elements

## 3) Section/Container Blueprint
- Section: [name]
  - plugin_scope: core|pro|uae|unlimited-elements
  - Container direction: row|column
  - Tablet container direction:
  - Mobile container direction:
  - Tablet content order:
  - Mobile content order:
  - Nesting plan:
  - Width strategy:
  - Spacing strategy (container-first):
  - Positioning notes:

## 4) Widget Mapping
- Visual element: [source]
  - Widget: `widgetType`
  - Plugin scope: core|pro|uae|unlimited-elements
  - Content fields needed:
  - must_have_settings_keys:
  - Why this widget:

## 5) Styling Plan
- global styles:
  - [style token/decision]
- local styles:
  - [style decision + where applied]
- Backgrounds:
- Borders / radius:
- Shadows / overlays:
- Local exceptions:

## 6) Global vs Local Style Decisions
- Global (theme-level):
  - typography
  - button system
  - global text colors
- Local (element/container-level):
  - radius
  - spacing tweaks
  - section/component backgrounds

## 7) Responsive Behavior
- Breakpoints strategy:
- Stack/order changes:
- Width changes:
- Visibility changes:

## 8) Open Questions / Assumptions
- Questions for missing design data:
- Assumptions used:
```

## Quality Checklist
Before handing off to JSON generation, verify:
- Containers/flexbox are used throughout layout plan.
- Each mapped widget exists in the selected plugin `widget_available.md`.
- No WooCommerce widget is used unless requested.
- Typography/button system is marked global by default.
- Any local style override has a clear reason.
- Assumptions are explicitly listed.
- Every section has explicit `plugin_scope`.
- Every widget includes `must_have_settings_keys`.
- Every section has explicit tablet/mobile container direction and order.
- Every style decision is tagged as `global` or `local`.
- Typography/button styling is defined globally (unless explicitly required as local override).

## Enforcement (Do Not Skip)
- If any checklist item fails, the planning doc is invalid.
- Do not continue to JSON generation.
- Regenerate/fix the planning doc first and re-run checklist.
