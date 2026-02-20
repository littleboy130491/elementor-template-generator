# Unlimited Elements for Elementor Premium - JSON Structure Reference

> **Plugin:** Unlimited Elements for Elementor Premium  
> **Version:** 1.5+

## Overview

Unlimited Elements uses a dynamic widget system where each widget (called "addon") has its own set of parameters. The JSON structure varies by widget type but follows Elementor's standard format.

## Basic Structure

```json
{
  "id": "ucaddon123",
  "elType": "widget",
  "widgetType": "ucaddon_{addon_name}",
  "settings": {
    // Addon-specific settings
  },
  "elements": []
}
```

## Common Settings Pattern

Most Unlimited Elements widgets follow this pattern:

```json
{
  "id": "unique_id",
  "elType": "widget",
  "widgetType": "ucaddon_widget_name",
  "settings": {
    // Content settings
    "title": "Widget Title",
    "description": "Description text",
    
    // Style settings  
    "color": "#333333",
    "typography_typography": "custom",
    "typography_font_size": {"unit": "px", "size": 16},
    
    // Advanced settings
    "_element_width": "inherit",
    "_margin": {"unit": "px", "top": "0", "right": "0", "bottom": "20", "left": "0"}
  },
  "elements": []
}
```

---

## Advanced Heading Widget

### Basic Structure
```json
{
  "id": "advhead123",
  "elType": "widget",
  "widgetType": "ucaddon_advanced_heading",
  "settings": {
    "title": "Advanced Heading",
    "subtitle": "Subtitle text",
    "heading_tag": "h2",
    "align": "center"
  },
  "elements": []
}
```

### Content Settings

```json
{
  "title": "Main Heading Text",
  "subtitle": "Subtitle text",
  "heading_tag": "h2",
  "align": "center",
  "link": {"url": "", "is_external": false, "nofollow": false}
}
```

### Style Settings

```json
{
  "title_color": "#333333",
  "subtitle_color": "#666666",
  "title_typography_typography": "custom",
  "title_typography_font_size": {"unit": "px", "size": 48},
  "subtitle_typography_font_size": {"unit": "px", "size": 18},
  "space_between": {"unit": "px", "size": 15}
}
```

---

## Before After Slider Widget

### Basic Structure
```json
{
  "id": "ba123",
  "elType": "widget",
  "widgetType": "ucaddon_before_after_slider",
  "settings": {
    "before_image": {"url": "", "id": "", "alt": ""},
    "after_image": {"url": "", "id": "", "alt": ""}
  },
  "elements": []
}
```

### Content Settings

```json
{
  "before_image": {
    "url": "https://site.com/before.jpg",
    "id": 123,
    "alt": "Before"
  },
  "after_image": {
    "url": "https://site.com/after.jpg",
    "id": 124,
    "alt": "After"
  },
  "before_label": "Before",
  "after_label": "After",
  "direction": "horizontal",
  "move_on_hover": "yes"
}
```

### Style Settings

```json
{
  "handle_color": "#ffffff",
  "handle_background": "#007bff",
  "label_color": "#ffffff",
  "label_background": "#333333",
  "border_radius": {"unit": "px", "size": 4}
}
```

---

## Advanced Accordion Widget

### Basic Structure
```json
{
  "id": "accordion123",
  "elType": "widget",
  "widgetType": "ucaddon_advanced_accordion",
  "settings": {
    "items": [...]
  },
  "elements": []
}
```

### Content Settings (Repeater)

```json
{
  "items": [
    {
      "_id": "item1",
      "title": "Accordion Item 1",
      "content": "<p>Content for item 1</p>",
      "icon": {"value": "fas fa-plus", "library": "fa-solid"},
      "active_icon": {"value": "fas fa-minus", "library": "fa-solid"}
    }
  ],
  "multiple_open": "no",
  "icon_position": "left",
  "default_active": "0"
}
```

---

## Content Toggle Widget

### Basic Structure
```json
{
  "id": "toggle123",
  "elType": "widget",
  "widgetType": "ucaddon_content_toggle",
  "settings": {
    "label_1": "Monthly",
    "label_2": "Yearly",
    "content_type": "editor"
  },
  "elements": []
}
```

### Content Settings

```json
{
  "label_1": "First Label",
  "label_2": "Second Label",
  "content_1": "<p>First content</p>",
  "content_2": "<p>Second content</p>",
  "content_type": "editor",
  "default_state": "content1",
  "switcher_style": "round",
  "switcher_position": "center"
}
```

---

## Pricing Table Widget

### Basic Structure
```json
{
  "id": "pricing123",
  "elType": "widget",
  "widgetType": "ucaddon_pricing_table",
  "settings": {
    "title": "Basic Plan",
    "price": "29",
    "period": "/month"
  },
  "elements": []
}
```

### Content Settings

```json
{
  "title": "Plan Name",
  "subtitle": "Plan description",
  "price": "29",
  "currency": "$",
  "period": "/month",
  "features": [
    {
      "_id": "feat1",
      "text": "Feature 1",
      "icon": {"value": "fas fa-check", "library": "fa-solid"}
    }
  ],
  "button_text": "Get Started",
  "button_link": {"url": ""},
  "show_ribbon": "yes",
  "ribbon_text": "Popular",
  "ribbon_position": "top-right"
}
```

---

## Counter Widget

### Basic Structure
```json
{
  "id": "counter123",
  "elType": "widget",
  "widgetType": "ucaddon_counter",
  "settings": {
    "starting_number": 0,
    "ending_number": 1000,
    "prefix": "",
    "suffix": "+"
  },
  "elements": []
}
```

### Content Settings

```json
{
  "starting_number": 0,
  "ending_number": 1000,
  "prefix": "",
  "suffix": "+",
  "title": "Happy Customers",
  "duration": 2000,
  "thousand_separator": "yes",
  "separator_char": ","
}
```

### Style Settings

```json
{
  "number_color": "#007bff",
  "title_color": "#333333",
  "number_typography_typography": "custom",
  "number_typography_font_size": {"unit": "px", "size": 48},
  "title_typography_font_size": {"unit": "px", "size": 18}
}
```

---

## Image Hotspot Widget

### Basic Structure
```json
{
  "id": "hotspot123",
  "elType": "widget",
  "widgetType": "ucaddon_image_hotspot",
  "settings": {
    "image": {"url": "", "id": "", "alt": ""},
    "hotspots": [...]
  },
  "elements": []
}
```

### Content Settings (Repeater)

```json
{
  "image": {"url": "", "id": "", "alt": ""},
  "hotspots": [
    {
      "_id": "spot1",
      "position_x": 50,
      "position_y": 50,
      "hotspot_type": "text",
      "hotspot_text": "1",
      "hotspot_icon": {"value": "", "library": ""},
      "tooltip_content": "Tooltip text",
      "tooltip_position": "top",
      "link": {"url": ""}
    }
  ],
  "hotspot_style": "circle",
  "hotspot_color": "#007bff",
  "pulse_animation": "yes"
}
```

---

## Post Grid Widget

### Basic Structure
```json
{
  "id": "postgrid123",
  "elType": "widget",
  "widgetType": "ucaddon_post_grid",
  "settings": {
    "post_type": "post",
    "posts_per_page": 6
  },
  "elements": []
}
```

### Query Settings

```json
{
  "post_type": "post",
  "posts_per_page": 6,
  "orderby": "date",
  "order": "desc",
  "include_categories": "",
  "exclude_posts": "",
  "offset": 0,
  "ignore_sticky": "yes"
}
```

### Layout Settings

```json
{
  "layout": "grid",
  "columns": 3,
  "columns_gap": {"unit": "px", "size": 30},
  "row_gap": {"unit": "px", "size": 30},
  "show_image": "yes",
  "image_size": "medium_large",
  "show_title": "yes",
  "title_tag": "h3",
  "show_excerpt": "yes",
  "excerpt_length": 20,
  "show_meta": "yes",
  "meta_data": ["date", "author"],
  "show_read_more": "yes",
  "read_more_text": "Read More"
}
```

---

## Google Maps Widget

### Basic Structure
```json
{
  "id": "map123",
  "elType": "widget",
  "widgetType": "ucaddon_google_maps",
  "settings": {
    "locations": [...],
    "zoom": 12
  },
  "elements": []
}
```

### Content Settings (Repeater)

```json
{
  "locations": [
    {
      "_id": "loc1",
      "address": "New York, NY",
      "lat": "40.7128",
      "lng": "-74.0060",
      "marker_title": "NYC Office",
      "marker_description": "Visit us here",
      "marker_icon": {"url": "", "id": ""}
    }
  ],
  "zoom": 12,
  "height": {"unit": "px", "size": 400},
  "map_type": "roadmap",
  "style": "default",
  "scroll_wheel": "yes"
}
```

---

## Team Member Widget

### Basic Structure
```json
{
  "id": "team123",
  "elType": "widget",
  "widgetType": "ucaddon_team_member",
  "settings": {
    "name": "John Doe",
    "position": "CEO",
    "image": {"url": "", "id": "", "alt": ""}
  },
  "elements": []
}
```

### Content Settings

```json
{
  "name": "Team Member Name",
  "position": "Job Title",
  "description": "Bio text",
  "image": {"url": "", "id": "", "alt": ""},
  "social_links": [
    {
      "_id": "social1",
      "social": "facebook",
      "link": {"url": ""},
      "icon": {"value": "fab fa-facebook", "library": "fa-brands"}
    }
  ],
  "link": {"url": ""}
}
```

---

## Testimonial Slider Widget

### Basic Structure
```json
{
  "id": "testimonial123",
  "elType": "widget",
  "widgetType": "ucaddon_testimonial_slider",
  "settings": {
    "testimonials": [...]
  },
  "elements": []
}
```

### Content Settings (Repeater)

```json
{
  "testimonials": [
    {
      "_id": "test1",
      "content": "Testimonial text",
      "name": "Customer Name",
      "title": "Job Title",
      "image": {"url": "", "id": "", "alt": ""},
      "rating": 5
    }
  ],
  "skin": "default",
  "slides_per_view": 1,
  "autoplay": "yes",
  "autoplay_delay": 3000,
  "loop": "yes",
  "navigation": "arrows",
  "pagination": "bullets"
}
```

---

## Product Grid (WooCommerce)

### Basic Structure
```json
{
  "id": "products123",
  "elType": "widget",
  "widgetType": "ucaddon_product_grid",
  "settings": {
    "source": "latest",
    "posts_per_page": 8
  },
  "elements": []
}
```

### Query Settings

```json
{
  "source": "latest",
  "posts_per_page": 8,
  "columns": 4,
  "columns_tablet": 2,
  "columns_mobile": 1,
  "orderby": "date",
  "order": "desc",
  "category": "",
  "tags": "",
  "featured_only": "",
  "onsale_only": ""
}
```

### Display Settings

```json
{
  "show_image": "yes",
  "image_size": "woocommerce_thumbnail",
  "show_category": "yes",
  "show_title": "yes",
  "show_price": "yes",
  "show_rating": "yes",
  "show_add_to_cart": "yes",
  "add_to_cart_text": "Add to Cart",
  "show_sale_badge": "yes",
  "sale_badge_text": "Sale!"
}
```

---

## Data Table Widget

### Basic Structure
```json
{
  "id": "table123",
  "elType": "widget",
  "widgetType": "ucaddon_data_table",
  "settings": {
    "rows": [...]
  },
  "elements": []
}
```

### Content Settings

```json
{
  "rows": [
    {
      "_id": "row1",
      "row_type": "head",
      "cells": [
        {"content": "Column 1"},
        {"content": "Column 2"}
      ]
    },
    {
      "_id": "row2",
      "row_type": "row",
      "cells": [
        {"content": "Data 1"},
        {"content": "Data 2"}
      ]
    }
  ],
  "sortable": "yes",
  "searchable": "yes",
  "pagination": "yes",
  "items_per_page": 10
}
```

---

## Common Style Patterns

### Typography Pattern

```json
{
  "typography_typography": "custom",
  "typography_font_family": "Roboto",
  "typography_font_size": {"unit": "px", "size": 16},
  "typography_font_weight": "400",
  "typography_line_height": {"unit": "em", "size": 1.5},
  "typography_letter_spacing": {"unit": "px", "size": 0}
}
```

### Spacing Pattern

```json
{
  "padding": {
    "unit": "px",
    "top": "20", "right": "20", "bottom": "20", "left": "20",
    "isLinked": true
  },
  "margin": {
    "unit": "px",
    "top": "0", "right": "0", "bottom": "20", "left": "0",
    "isLinked": false
  }
}
```

### Border Pattern

```json
{
  "border_border": "solid",
  "border_width": {
    "unit": "px",
    "top": "1", "right": "1", "bottom": "1", "left": "1",
    "isLinked": true
  },
  "border_radius": {
    "unit": "px",
    "top": "4", "right": "4", "bottom": "4", "left": "4",
    "isLinked": true
  },
  "border_color": "#dddddd"
}
```

### Background Pattern

```json
{
  "background_background": "classic",
  "background_color": "#ffffff",
  "background_image": {"url": "", "id": "", "alt": ""},
  "background_position": "center center",
  "background_repeat": "no-repeat",
  "background_size": "cover"
}
```

### Box Shadow Pattern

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

---

## Dynamic Data Integration

### Using Dynamic Tags

```json
{
  "title": "[uc_dynamic tag=\"post_title\"]",
  "content": "[uc_dynamic tag="post_content" limit=100]",
  "image": "[uc_dynamic tag=\"post_thumbnail\" size=\"medium\"]"
}
```

### ACF Integration

```json
{
  "custom_field": "[uc_dynamic tag=\"acf\" field=\"custom_field_name\"]"
}
```

### WooCommerce Dynamic

```json
{
  "price": "[uc_dynamic tag=\"wc_price\"]",
  "sale_price": "[uc_dynamic tag=\"wc_sale_price\"]",
  "regular_price": "[uc_dynamic tag=\"wc_regular_price\"]",
  "sku": "[uc_dynamic tag=\"wc_sku\"]",
  "stock_status": "[uc_dynamic tag=\"wc_stock_status\"]"
}
```

---

## Responsive Settings

Unlimited Elements widgets support responsive controls:

```json
{
  "columns": 4,
  "columns_tablet": 2,
  "columns_mobile": 1,
  
  "font_size": {"unit": "px", "size": 48},
  "font_size_tablet": {"unit": "px", "size": 36},
  "font_size_mobile": {"unit": "px", "size": 24},
  
  "hide_on_mobile": "",
  "hide_on_tablet": "",
  "hide_on_desktop": ""
}
```

---

## Animation Settings

```json
{
  "entrance_animation": "fadeInUp",
  "animation_duration": 1000,
  "animation_delay": 0,
  "hover_animation": "grow",
  "hover_transition": 300
}
```

---

## Notes

1. **Dynamic Widget System:** Unlimited Elements widgets are stored in the database and registered dynamically
2. **Widget Builder:** Custom widgets can be created with unique parameter sets
3. **Web Library:** Additional widgets can be imported from the web library
4. **Template Engine:** Supports Twig templating for complex layouts
5. **Parameter Types:** Supports various parameter types (text, textarea, image, repeater, select, etc.)
6. **Conditions:** Widget visibility can be controlled using display conditions
