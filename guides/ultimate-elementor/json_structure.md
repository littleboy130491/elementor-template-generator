# Ultimate Elementor (UAE Pro) - JSON Structure (Validated)

Source references:
- `elementor-plugins/ultimate-elementor/modules/**/widgets/*.php`
- `elementor-plugins/ultimate-elementor/classes/uael-config.php`

## Base schema

```json
{
  "id": "uae1",
  "elType": "widget",
  "widgetType": "uael-advanced-heading",
  "settings": {},
  "elements": []
}
```

## Critical validation notes

- UAE widget IDs are resolved via `get_widget_slug(...)` and config mapping; use exact `uael-*` slug.
- Do not use guessed keys like `presets` or `heading_text` unless they exist in control definitions.
- For many UAE widgets, control keys are prefixed (`infobox_*`, `rbs_*`, etc.).

## Verified example: `uael-advanced-heading`

Control keys from `elementor-plugins/ultimate-elementor/modules/headings/widgets/advanced-heading.php`:
- `heading_title`
- `show_sub_heading`
- `sub_heading`
- `heading_link`
- `heading_tag`
- `heading_separator_style`
- `heading_separator_position`

```json
{
  "id": "uae-head-1",
  "elType": "widget",
  "widgetType": "uael-advanced-heading",
  "settings": {
    "heading_title": "Advanced Heading",
    "show_sub_heading": "yes",
    "sub_heading": "Sub heading",
    "heading_tag": "h2",
    "heading_separator_style": "line",
    "heading_separator_position": "middle"
  },
  "elements": []
}
```

## Verified example: `uael-infobox`

Representative keys from `elementor-plugins/ultimate-elementor/modules/infobox/widgets/infobox.php`:
- `infobox_title`
- `infobox_description`
- `uael_infobox_image_type`
- `infobox_cta_type`
- `infobox_link_text`
- `infobox_text_link`

## Verified example: `uael-content-toggle`

Representative keys from `elementor-plugins/ultimate-elementor/modules/content-toggle/widgets/content-toggle.php`:
- `rbs_section_heading_1`
- `section_content_1`
- `rbs_section_heading_2`
- `section_content_2`
- `rbs_default_switch`

## Control-key extraction workflow (recommended)

1. Resolve `widgetType` from `uael-config.php`.
2. Open corresponding `modules/.../widgets/*.php` file.
3. Collect keys from `add_control('...')` and `add_responsive_control('...')`.
4. Build `settings` using only those keys.

Example command:

```powershell
rg -n "add_control\(|add_responsive_control\(" elementor-plugins/ultimate-elementor/modules/headings/widgets/advanced-heading.php
```
