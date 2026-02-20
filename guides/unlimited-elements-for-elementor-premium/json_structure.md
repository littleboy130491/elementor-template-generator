# Unlimited Elements for Elementor Premium - JSON Structure (Code-Validated)

Source references:
- `elementor-plugins/unlimited-elements-for-elementor-premium/provider/core/unlimited_elements/elementor/elementor_widget.class.php`

## Base schema

```json
{
  "id": "ue1",
  "elType": "widget",
  "widgetType": "ucaddon_example_alias",
  "settings": {},
  "elements": []
}
```

## Naming rules (validated from code)

- Normal addon widget: `ucaddon_{alias}`
- Consolidated category widget: `ucaddon_cat_{category_alias}`

These come from `UniteCreatorElementorWidget::get_name()`.

## Settings rules

- `settings` keys are addon-specific and dynamic.
- There is no single static key map for all UE widgets in code.
- Keys are generated from addon param definitions at runtime.

## Safe workflow for LLM agents

1. Resolve target `widgetType` (must start with `ucaddon_` or `ucaddon_cat_`).
2. Discover actual keys from existing exported JSON that already uses that widget.
3. Reuse those exact keys when generating new nodes.
4. Keep unknown keys out; UE silently ignores/strips invalid keys in many cases.

## Example (pattern only)

```json
{
  "id": "ue-hero-1",
  "elType": "widget",
  "widgetType": "ucaddon_advanced_heading",
  "settings": {
    "title": "Hero Title",
    "subtitle": "Sub title"
  },
  "elements": []
}
```

The exact setting keys above are illustrative only; validate against your installed addon definition before use.
