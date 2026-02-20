# AGENTS.md

## Purpose
This project generates Elementor JSON templates. Use the docs in `guides/` as the source of truth for widget names (`widgetType`) and JSON settings keys.
When input comes from screenshot/Figma MCP, follow an intermediary step:
`design -> planning doc -> json template`

## Doc Routing Rules

1. Identify the target plugin scope first:
- Core Elementor: `guides/elementor/*`
- Elementor Pro: `guides/elementor-pro/*`
- Ultimate Elementor (UAE): `guides/ultimate-elementor/*`
- Unlimited Elements: `guides/unlimited-elements-for-elementor-premium/*`

2. For widget discovery, read:
- `widget_available.md`

3. For JSON node shape and settings keys, read:
- `json_structure.md`

4. For design interpretation (screenshot/Figma MCP) before JSON generation, read:
- `guides/design-to-docs/figma_to_elementor_doc.md`

5. For converting planning docs into Elementor JSON, read:
- `guides/design-to-docs/docs_to_elementor_json.md`

6. If user does not explicitly request addon widgets, default to Core Elementor docs first.

7. If a widget exists in multiple ecosystems, prefer Core Elementor widget when possible.

8. Avoid WooCommerce widgets unless explicitly requested.

## Output Locations

- Planning docs generated from design analysis must be saved in `docs/`.
- Elementor JSON templates must be saved in `templates/`.
- Global style or any external CSS must be saved as separate file(s) in `templates/files/`.

## Trigger Workflow (`INVOKE` / `START`)

When the user message is exactly or clearly a trigger command like `INVOKE` or `START`, follow this flow:

1. Ask for design source input:
- Request screenshot upload and/or Figma link (to be read via MCP).

2. Automatically run design-to-docs stage:
- Execute the process from `guides/design-to-docs/figma_to_elementor_doc.md`.
- Save the generated planning doc in `docs/`.

3. After planning doc is done, ask user:
- "Do you want to review the planning doc first, or continue to generate the JSON template?"

4. If user chooses continue:
- Execute `guides/design-to-docs/docs_to_elementor_json.md`.
- Save JSON to `templates/`.
- Save any global/external CSS separately in `templates/files/`.

5. Image URL rule for JSON generation:
- Default behavior: include image URLs from Figma MCP assets.
- If user explicitly says not to include images, do not include image URLs.
- If images are not attainable (e.g., screenshot-only input with no retrievable asset URL), keep image URLs empty (`\"url\": \"\"`).

6. Responsive planning requirement:
- While creating the planning doc, always include responsive behavior/styles for tablet and mobile.
- If responsive details are missing from design input, deduce sensible tablet/mobile behavior and mark it as inferred assumptions.

7. Hard requirements for planning docs (must pass before JSON step):
- Every section must include explicit `plugin_scope` (`core|pro|uae|unlimited-elements`).
- Every widget mapping row must include explicit `must_have_settings_keys`.
- Every section must include explicit tablet/mobile:
  - `container_direction`
  - `content_order`
- Every style decision must be tagged as either `global` or `local`.
- Typography and button styling must be defined as global by default, not as per-element local styling.

8. Enforcement gate:
- If any hard requirement above is missing, do not proceed to JSON generation.
- First return a “planning doc validation failed” message and list missing items.
- Then request/perform a planning doc correction pass.

## JSON Generation Conventions

- Use `container` layout structure.
- Use flexbox-based layout controls.
- Use explicit width only when necessary.
- Prefer container-level spacing and layout controls.
- Put padding on containers rather than individual child elements when possible.
- Use element-level border and border radius only where visually required.
- Use `position: absolute` only for deliberate element positioning cases.
- Add custom class or ID only when necessary for targeting or scripting.

## Styling Policy

Avoid per-element styling for global design tokens. Do not set typography/button styles on individual elements unless explicitly required.

Prefer global theme styles (Site Settings / Theme) for:
- Font family
- Font size
- Line height
- Text color
- Button typography
- Button base colors

Allowed local styling (when needed):
- Border radius
- Spacing
- Backgrounds (color, gradient, image, video)
- Background hover states

## Validation Checklist

Before finalizing JSON:
- `widgetType` exists in the selected plugin `widget_available.md`
- `settings` keys are valid for that widget per selected `json_structure.md`
- No WooCommerce widgets used unless user asked for them
- Layout uses containers/flexbox
- Typography/button global styles are not hardcoded locally unless explicitly requested
