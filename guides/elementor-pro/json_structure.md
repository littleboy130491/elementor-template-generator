# Elementor Pro - JSON Structure (Validated)

Source references:
- `elementor-plugins/elementor-pro/modules/**/widgets/*.php`
- `elementor-plugins/elementor-pro/modules/forms/widgets/form.php`

## Base schema

```json
{
  "id": "pro1",
  "elType": "widget",
  "widgetType": "form",
  "settings": {},
  "elements": []
}
```

## Naming rules for `widgetType`

- Use exact `get_name()` return values from source.
- Theme builder widgets use `theme-*` IDs.
- WooCommerce widgets are mostly `woocommerce-*`.
- Do not convert names manually from file names.

## Form widget (verified keys)

```json
{
  "id": "form1",
  "elType": "widget",
  "widgetType": "form",
  "settings": {
    "form_name": "Contact Form",
    "form_fields": [
      {
        "_id": "name",
        "field_type": "text",
        "field_label": "Name",
        "placeholder": "Your name",
        "required": "",
        "custom_id": "name"
      },
      {
        "_id": "email",
        "field_type": "email",
        "field_label": "Email",
        "placeholder": "name@example.com",
        "required": "true",
        "custom_id": "email"
      }
    ],
    "submit_actions": ["email"],
    "button_text": "Send"
  },
  "elements": []
}
```

Verified in `form.php`: `form_name`, `form_fields`, `submit_actions`, `button_text`, `field_type`, `field_label`, `placeholder`, `required`, `custom_id`.

## Theme widget example

```json
{
  "id": "t1",
  "elType": "widget",
  "widgetType": "theme-archive-title",
  "settings": {
    "header_size": "h1",
    "align": "left"
  },
  "elements": []
}
```

`theme-archive-title` is required (not `archive-title`).

## WooCommerce widget example

```json
{
  "id": "wc1",
  "elType": "widget",
  "widgetType": "woocommerce-product-title",
  "settings": {
    "header_size": "h1",
    "align": "left"
  },
  "elements": []
}
```

## Control-key extraction workflow (for LLM agents)

1. Open widget file for target `widgetType`.
2. Extract keys from `add_control('...')`, `add_responsive_control('...')`, repeater controls.
3. Use only those keys in `settings`.
4. Keep values compatible with control type (string, number, object, repeater array).

Example command:

```powershell
rg -n "add_control\(|add_responsive_control\(" elementor-plugins/elementor-pro/modules/forms/widgets/form.php
```
