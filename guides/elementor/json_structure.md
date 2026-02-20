# Elementor Core - JSON Structure (Validated)

Source references:
- `elementor-plugins/elementor/includes/widgets/*.php`
- `elementor-plugins/elementor/includes/widgets/wordpress.php`

## Base node schema

```json
{
  "id": "a1b2c3d4",
  "elType": "widget",
  "widgetType": "heading",
  "settings": {},
  "elements": []
}
```

## Required keys

- `id`: unique element id string
- `elType`: `widget` for widgets, or container node type for layout nodes
- `widgetType`: exact widget slug from `get_name()`
- `settings`: flat key/value map of controls
- `elements`: child nodes (usually empty for simple widgets)

## Container / layout nodes

```json
{
  "id": "container1",
  "elType": "container",
  "settings": {
    "content_width": "full",
    "flex_direction": "column"
  },
  "elements": []
}
```

## Control-key rule (important for LLM agents)

For Elementor widgets, JSON setting keys must match control IDs from PHP:
- `add_control( 'key', ... )`
- `add_responsive_control( 'key', ... )`

Do not invent keys. Pull them from source for the specific widget file.

## Verified examples

### Heading

```json
{
  "id": "h1",
  "elType": "widget",
  "widgetType": "heading",
  "settings": {
    "title": "Heading text",
    "header_size": "h2",
    "size": "default",
    "link": { "url": "" },
    "align": "center"
  },
  "elements": []
}
```

`title`, `link`, `size`, `header_size` are defined in `elementor-plugins/elementor/includes/widgets/heading.php`.

### Button

```json
{
  "id": "btn1",
  "elType": "widget",
  "widgetType": "button",
  "settings": {
    "text": "Click me",
    "link": { "url": "https://example.com", "is_external": true },
    "size": "md",
    "align": "center"
  },
  "elements": []
}
```

### Dynamic WordPress widget

```json
{
  "id": "wp1",
  "elType": "widget",
  "widgetType": "wp-widget-recent-posts",
  "settings": {},
  "elements": []
}
```

Pattern is `wp-widget-{id_base}`.

## Common advanced keys

These are standard Elementor advanced controls and appear across many nodes:
- `_element_id`
- `_css_classes`
- `_margin`
- `_padding`
- `_z_index`
- `_element_width`
- `motion_fx_*`

Use only if that element/control exists in current plugin version.
