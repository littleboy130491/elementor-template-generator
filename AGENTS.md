# AGENTS.md

## Purpose
This project generates Elementor JSON templates. Use the docs in `guides/` as the source of truth for widget names (`widgetType`) and JSON settings keys.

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

4. If user does not explicitly request addon widgets, default to Core Elementor docs first.

5. If a widget exists in multiple ecosystems, prefer Core Elementor widget when possible.

6. Avoid WooCommerce widgets unless explicitly requested.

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
