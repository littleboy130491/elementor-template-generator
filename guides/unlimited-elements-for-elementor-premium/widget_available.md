# Unlimited Elements for Elementor Premium - Available Widgets (Code-Validated Scope)

This plugin is dynamic: widgets are addon records loaded at runtime.

Source of truth in this repo:
- `elementor-plugins/unlimited-elements-for-elementor-premium/provider/core/unlimited_elements/elementor/elementor_widget.class.php`

## What is strictly validated from code

- Widget type pattern: `ucaddon_{alias}`
- Consolidated category widget pattern: `ucaddon_cat_{category_alias}`
- There is no fixed static list of all addon aliases in plugin PHP files alone.

## Why no canonical static list here

Unlimited Elements widgets are not hardcoded one-class-per-widget like Elementor/Pro/UAE. They are created from addon definitions (DB/library/imported addons/web library), so installed sites can have different widget inventories.

## How to enumerate available widgets on a live site

1. In exported Elementor JSON, collect `widgetType` values starting with `ucaddon_`.
2. Or query addon aliases from the plugin's addon storage in WordPress.
3. Build your LLM allowlist from those discovered values.
