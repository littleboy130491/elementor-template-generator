# Complete Elementor JSON Template Guide

## Table of Contents
1. [Core JSON Structure](#core-json-structure)
2. [Universal Settings](#universal-settings)
   - [Style Tab Settings](#style-tab-settings)
   - [Advanced Tab Settings](#advanced-tab-settings)
3. [Widget Categories](#widget-categories)
4. [Widget JSON Templates](#widget-json-templates)
5. [How to Discover Widget Structures](#how-to-discover-widget-structures)

---

## Core JSON Structure

Every Elementor widget follows this blueprint:

```json
{
  "id": "unique_id_8chars",
  "elType": "widget",
  "widgetType": "widget_name",
  "isInner": false,
  "settings": {
    // Content settings
    // Style settings  
    // Advanced settings
  },
  "elements": []
}
```

### Core Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `id` | string | Unique 8-character identifier |
| `elType` | string | Element type: "widget", "container", "section" |
| `widgetType` | string | Widget identifier (e.g., "heading", "image", "form") |
| `isInner` | boolean | Whether element is nested inside another |
| `settings` | object | All content, style, and advanced settings |
| `elements` | array | Nested elements (for containers or complex widgets) |

---

## Universal Settings

These settings are available across most Elementor widgets and are organized into tabs in the editor.

### Style Tab Settings

#### Typography Controls

```json
{
  "typography_typography": "custom",
  "typography_font_family": "Roboto",
  "typography_font_size": {
    "unit": "px",
    "size": 16,
    "sizes": []
  },
  "typography_font_weight": "400",
  "typography_text_transform": "none",
  "typography_font_style": "normal",
  "typography_text_decoration": "none",
  "typography_line_height": {
    "unit": "em",
    "size": 1.6
  },
  "typography_letter_spacing": {
    "unit": "px",
    "size": 0
  },
  "typography_word_spacing": {
    "unit": "em",
    "size": 0
  }
}
```

**Typography Options:**
- `typography_typography`: "custom" or global style name
- `typography_font_family`: Font name (e.g., "Roboto", "Open Sans")
- `typography_font_size`: Object with unit (px, em, rem, %) and size value
- `typography_font_weight`: "100" to "900" or "normal", "bold"
- `typography_text_transform`: "none", "uppercase", "lowercase", "capitalize"
- `typography_font_style`: "normal", "italic", "oblique"
- `typography_text_decoration`: "none", "underline", "overline", "line-through"
- `typography_line_height`: Object with unit (px, em) and size
- `typography_letter_spacing`: Object with unit (px, em) and size

**Responsive Typography:**
Add device suffixes for responsive values:
```json
{
  "typography_font_size": {"unit": "px", "size": 16},
  "typography_font_size_tablet": {"unit": "px", "size": 14},
  "typography_font_size_mobile": {"unit": "px", "size": 12}
}
```

#### Color Controls

```json
{
  "title_color": "#333333",
  "description_color": "#666666",
  "background_color": "#ffffff",
  "border_color": "#dddddd"
}
```

**Color Formats:**
- Hex: "#RRGGBB" or "#RRGGBBAA" (with alpha)
- RGB/RGBA: "rgb(255, 255, 255)" or "rgba(255, 255, 255, 0.5)"
- Global: "globals/colors?id=primary" or similar

#### Background Controls

```json
{
  "background_background": "classic",
  "background_color": "#f5f5f5",
  "background_image": {
    "url": "",
    "id": "",
    "alt": ""
  },
  "background_position": "center center",
  "background_attachment": "scroll",
  "background_repeat": "no-repeat",
  "background_size": "cover",
  "background_video_link": "",
  "background_video_start": 0,
  "background_video_end": 0,
  "background_play_once": "no",
  "background_play_on_mobile": "no"
}
```

**Background Types:**
- `background_background`: "classic" (color/image), "gradient", "video", "slideshow", "none"

**Background Position:**
- Format: "vertical horizontal" (e.g., "top left", "center center", "bottom right")

**Background Size:**
- "auto", "cover", "contain", or custom with units

#### Border Controls

```json
{
  "border_border": "solid",
  "border_width": {
    "unit": "px",
    "top": "1",
    "right": "1",
    "bottom": "1",
    "left": "1",
    "isLinked": true
  },
  "border_color": "#dddddd",
  "border_radius": {
    "unit": "px",
    "top": "4",
    "right": "4",
    "bottom": "4",
    "left": "4",
    "isLinked": true
  }
}
```

**Border Types:**
- `border_border`: "none", "solid", "double", "dotted", "dashed", "groove"

**Border Properties:**
- `isLinked`: true = all sides equal, false = individual values
- Individual sides: top, right, bottom, left

#### Box Shadow

```json
{
  "box_shadow_box_shadow": {
    "horizontal": 0,
    "vertical": 4,
    "blur": 8,
    "spread": 0,
    "color": "rgba(0,0,0,0.1)"
  }
}
```

#### Text Shadow

```json
{
  "text_shadow_text_shadow": {
    "horizontal": 0,
    "vertical": 0,
    "blur": 0,
    "color": "rgba(0,0,0,0)"
  }
}
```

---

### Advanced Tab Settings

#### Layout Controls

```json
{
  "_element_width": "inherit",
  "_element_custom_width": {
    "unit": "%",
    "size": 100
  },
  "_element_vertical_align": "top",
  "_position": "relative",
  "_offset_orientation_h": "start",
  "_offset_x": {
    "unit": "px",
    "size": 0
  },
  "_offset_x_end": {
    "unit": "px",
    "size": 0
  },
  "_offset_orientation_v": "start",
  "_offset_y": {
    "unit": "px",
    "size": 0
  },
  "_offset_y_end": {
    "unit": "px",
    "size": 0
  },
  "_z_index": 0
}
```

**Position Options:**
- `_position`: "relative", "absolute", "fixed", "sticky", "static"
- `_element_width`: "inherit", "full", "inline", "initial", "custom"
- `_element_vertical_align`: "top", "center", "bottom"

#### Margin & Padding

```json
{
  "_margin": {
    "unit": "px",
    "top": "0",
    "right": "0",
    "bottom": "20",
    "left": "0",
    "isLinked": false
  },
  "_padding": {
    "unit": "px",
    "top": "20",
    "right": "20",
    "bottom": "20",
    "left": "20",
    "isLinked": true
  }
}
```

**Units:** px, em, rem, %
**isLinked**: true = all sides synchronized

#### Motion Effects

```json
{
  "_animation": "none",
  "_animation_delay": 0,
  "_animation_duration": 1000,
  "_ entrance_animation": "fadeIn",
  "_ entrance_animation_delay": 0,
  "_rotate": {
    "unit": "deg",
    "size": 0
  },
  "_rotate_x": {
    "unit": "deg",
    "size": 0
  },
  "_rotate_y": {
    "unit": "deg",
    "size": 0
  },
  "_offset_x": {
    "unit": "px",
    "size": 0
  },
  "_offset_y": {
    "unit": "px",
    "size": 0
  },
  "_scale": {
    "unit": "px",
    "size": 1
  },
  "_skew": {
    "unit": "deg",
    "size": 0
  }
}
```

**Animation Types:**
- Entrance: "fadeIn", "fadeInUp", "fadeInDown", "fadeInLeft", "fadeInRight", "zoomIn", "bounceIn", etc.
- Hover: "grow", "shrink", "pulse", "push", "pop", etc.

#### Responsive Controls

```json
{
  "hide_mobile": "",
  "hide_tablet": "",
  "hide_desktop": ""
}
```

**Values:** "hidden" to hide, empty string "" to show

#### Custom CSS

```json
{
  "_custom_css": "selector {\n    /* your custom CSS here */\n}"
}
```

Note: `selector` refers to the widget's wrapper element

#### Attributes

```json
{
  "_element_id": "my-custom-id",
  "_css_classes": "my-class another-class"
}
```

---

## Complete Widget Example with All Tabs

Here's a Heading widget showing Content, Style, and Advanced settings:

```json
{
  "id": "a1b2c3d4",
  "elType": "widget",
  "widgetType": "heading",
  "isInner": false,
  "settings": {
    "title": "Welcome to Our Website",
    "header_size": "h1",
    "align": "center",
    "link": {
      "url": "https://example.com",
      "is_external": false,
      "nofollow": false
    },
    
    "title_color": "#333333",
    "typography_typography": "custom",
    "typography_font_family": "Montserrat",
    "typography_font_size": {
      "unit": "px",
      "size": 48,
      "sizes": []
    },
    "typography_font_size_tablet": {
      "unit": "px",
      "size": 36,
      "sizes": []
    },
    "typography_font_size_mobile": {
      "unit": "px",
      "size": 28,
      "sizes": []
    },
    "typography_font_weight": "700",
    "typography_text_transform": "uppercase",
    "typography_line_height": {
      "unit": "em",
      "size": 1.2
    },
    "typography_letter_spacing": {
      "unit": "px",
      "size": 2
    },
    "text_shadow_text_shadow": {
      "horizontal": 0,
      "vertical": 2,
      "blur": 4,
      "color": "rgba(0,0,0,0.1)"
    },
    
    "_margin": {
      "unit": "px",
      "top": "0",
      "right": "0",
      "bottom": "30",
      "left": "0",
      "isLinked": false
    },
    "_padding": {
      "unit": "px",
      "top": "0",
      "right": "20",
      "bottom": "0",
      "left": "20",
      "isLinked": false
    },
    "_animation": "fadeIn",
    "_animation_delay": 200,
    "_element_width": "full",
    "_element_id": "main-heading",
    "_css_classes": "hero-title"
  },
  "elements": []
}
```

---

## How to Discover Widget Structures

### Method 1: Read Source Code (Most Accurate)

All native Elementor widgets are open source:

**Free Widgets:** `/wp-content/plugins/elementor/includes/widgets/`
- Each widget in its own PHP file (heading.php, image.php, button.php)

**Pro Widgets:** `/wp-content/plugins/elementor-pro/modules/[module]/widgets/`
- Organized by module (forms, woocommerce, theme-builder, etc.)

### Method 2: Understand Control Types

Different control types produce different JSON structures:

| Control Type | Code Example | JSON Output |
|--------------|--------------|-------------|
| TEXT | `add_control('title', ['type' => TEXT])` | `"title": "string"` |
| NUMBER | `add_control('size', ['type' => NUMBER])` | `"size": 42` |
| SELECT | `add_control('align', ['type' => SELECT])` | `"align": "center"` |
| COLOR | `add_control('color', ['type' => COLOR])` | `"color": "#ff0000"` |
| MEDIA | `add_control('image', ['type' => MEDIA])` | `"image": {"url": "...", "id": 123}` |
| DIMENSIONS | `add_control('padding', ['type' => DIMENSIONS])` | `"padding": {"unit": "px", "top": "10", ...}` |
| REPEATER | `add_control('items', ['type' => REPEATER])` | `"items": [{"title": "..."}]` |

### Method 3: Find Control IDs

In any widget's PHP file, look for:
- `$this->add_control('control_id', [...])` - First parameter is your JSON key
- `$this->add_responsive_control('width', [...])` - Creates responsive values
- `$this->add_group_control(Group_Control_Typography::get_type(), [...])` - Creates typography object

---

## Quick Reference: Common Settings Keys

### Content Settings (Most Widgets)
- `title`, `text`, `description` - Text content
- `link`, `url` - URLs and links
- `image`, `background_image` - Media objects
- `align` - Alignment (left, center, right, justify)

### Style Settings (Most Widgets)
- `*_color` - Colors (title_color, description_color, etc.)
- `typography_*` - Font properties
- `border_*` - Border styles
- `background_*` - Background properties
- `box_shadow_*` - Shadow effects
- `*_padding`, `*_margin` - Spacing

### Advanced Settings (All Widgets)
- `_margin` - External spacing
- `_padding` - Internal spacing
- `_animation` - Entrance animation
- `_element_id` - Custom ID
- `_css_classes` - Custom classes
- `_z_index` - Layer order
- `_position` - Positioning type

---

## Next Steps

See the following files for detailed widget templates:
- **`LLM_ELEMENTOR_JSON_GUIDE.md`** - **Comprehensive guide for LLM coding agents with all widgets, complete JSON templates, and examples**
- `WIDGET_TEMPLATES.md` - Complete JSON examples for 50+ widgets
- `WIDGET_INVENTORY.md` - Complete list of all widgetType names
- `EXAMPLES/` - Working template examples

---

## Quick Navigation

| Guide | Purpose |
|-------|---------|
| `ELEMENTOR_JSON_GUIDE.md` (this file) | Core concepts and universal settings |
| `LLM_ELEMENTOR_JSON_GUIDE.md` | **Complete reference for AI/LLM code generation** - all widgets, templates, and examples |