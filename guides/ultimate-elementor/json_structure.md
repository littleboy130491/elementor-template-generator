# Ultimate Elementor (UAE Pro) - JSON Structure Reference

> **Plugin:** Ultimate Elementor Pro  
> **Version:** 1.39+

## Table of Contents

1. [Advanced Heading Widget](#advanced-heading-widget)
2. [Dual Color Heading Widget](#dual-color-heading-widget)
3. [Fancy Heading Widget](#fancy-heading-widget)
4. [Info Box Widget](#info-box-widget)
5. [Business Hours Widget](#business-hours-widget)
6. [Countdown Widget](#countdown-widget)
7. [Before After Slider Widget](#before-after-slider-widget)
8. [FAQ Widget](#faq-widget)
9. [Price Table Widget](#price-table-widget)
10. [Price List Widget](#price-list-widget)
11. [Team Member Widget](#team-member-widget)
12. [Timeline Widget](#timeline-widget)
13. [Hotspot Widget](#hotspot-widget)
14. [Modal Popup Widget](#modal-popup-widget)
15. [Off-Canvas Widget](#off-canvas-widget)
16. [Content Toggle Widget](#content-toggle-widget)
17. [CF7 Styler Widget](#cf7-styler-widget)
18. [Login Form Widget](#login-form-widget)
19. [Posts Widget](#posts-widget)
20. [Table Widget](#table-widget)
21. [Google Map Widget](#google-map-widget)
22. [WooCommerce Widgets](#woocommerce-widgets)

---

## Advanced Heading Widget

### Basic Structure
```json
{
  "id": "advhead123",
  "elType": "widget",
  "widgetType": "uael-advanced-heading",
  "settings": {
    "presets": "preset-1",
    "heading_text": "Advanced Heading",
    "sub_heading_text": "Subheading text",
    "separator_style": "line"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `presets` | string | `preset-1` to `preset-6` | `preset-1` |
| `heading_text` | string | Main heading | "" |
| `sub_heading_text` | string | Subheading | "" |
| `separator_style` | string | `none`, `line`, `icon` | `line` |
| `separator_position` | string | `top`, `between`, `bottom` | `between` |

### Style Settings

```json
{
  "heading_tag": "h2",
  "heading_color": "#333333",
  "heading_typography_typography": "custom",
  "heading_typography_font_size": {"unit": "px", "size": 48},
  "sub_heading_color": "#666666",
  "sub_heading_typography_font_size": {"unit": "px", "size": 18},
  "separator_color": "#007bff",
  "separator_width": {"unit": "%", "size": 20},
  "separator_height": {"unit": "px", "size": 3}
}
```

---

## Dual Color Heading Widget

### Basic Structure
```json
{
  "id": "dualhead123",
  "elType": "widget",
  "widgetType": "uael-dual-color-heading",
  "settings": {
    "presets": "preset-1",
    "first_heading_text": "Dual",
    "second_heading_text": "Heading",
    "heading_tag": "h2"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Description |
|-----|------|-------------|
| `first_heading_text` | string | First part (normal color) |
| `second_heading_text` | string | Second part (highlight color) |
| `heading_tag` | string | HTML tag |
| `link` | object | URL configuration |

### Style Settings

```json
{
  "first_heading_color": "#333333",
  "second_heading_color": "#007bff",
  "typography_typography": "custom",
  "typography_font_size": {"unit": "px", "size": 48}
}
```

---

## Fancy Heading Widget

### Basic Structure
```json
{
  "id": "fancyhead123",
  "elType": "widget",
  "widgetType": "uael-fancy-heading",
  "settings": {
    "presets": "preset-1",
    "before_heading_text": "We Are",
    "fancy_heading_text": "Creative, Innovative, Professional",
    "after_heading_text": "Team"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Description |
|-----|------|-------------|
| `before_heading_text` | string | Before animated text |
| `fancy_heading_text` | string | Comma-separated animated text |
| `after_heading_text` | string | After animated text |
| `ticking_effect` | string | `typing`, `fade`, `swipe`, `flip`, `slide` |

---

## Info Box Widget

### Basic Structure
```json
{
  "id": "infobox123",
  "elType": "widget",
  "widgetType": "uael-infobox",
  "settings": {
    "presets": "preset-1",
    "heading_text": "Info Box Title",
    "description_text": "Description content here",
    "icon": {"value": "fas fa-star", "library": "fa-solid"}
  },
  "elements": []
}
```

### Content Settings

```json
{
  "icon_type": "icon",
  "icon": {"value": "fas fa-star", "library": "fa-solid"},
  "image": {"url": "", "id": "", "alt": ""},
  "heading_text": "Title",
  "description_text": "Description",
  "link": {"url": ""},
  "cta_text": "Learn More",
  "cta_type": "link"
}
```

---

## Business Hours Widget

### Basic Structure
```json
{
  "id": "business123",
  "elType": "widget",
  "widgetType": "uael-business-hours",
  "settings": {
    "presets": "preset-1",
    "business_hours": [...]
  },
  "elements": []
}
```

### Content Settings (Repeater)

```json
{
  "business_hours": [
    {
      "_id": "day1",
      "day": "Monday",
      "time": "9:00 AM - 5:00 PM",
      "highlight": "",
      "closed": ""
    }
  ],
  "title": "Business Hours",
  "description": "Come visit us"
}
```

---

## Countdown Widget

### Basic Structure
```json
{
  "id": "countdown123",
  "elType": "widget",
  "widgetType": "uael-countdown",
  "settings": {
    "presets": "preset-1",
    "timer_type": "fixed",
    "due_date": "2024-12-31 23:59"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `timer_type` | string | `fixed`, `evergreen` | `fixed` |
| `due_date` | string | YYYY-MM-DD HH:MM | "" |
| `show_days` | string | `yes`, `no` | `yes` |
| `show_hours` | string | `yes`, `no` | `yes` |
| `show_minutes` | string | `yes`, `no` | `yes` |
| `show_seconds` | string | `yes`, `no` | `yes` |
| `action_after_expire` | string | `none`, `hide`, `message`, `redirect` | `none` |
| `expire_message` | string | Message after expiry | "" |
| `redirect_link` | object | Redirect URL | {} |

---

## Before After Slider Widget

### Basic Structure
```json
{
  "id": "ba123",
  "elType": "widget",
  "widgetType": "uael-ba-slider",
  "settings": {
    "before_image": {"url": "", "id": "", "alt": ""},
    "after_image": {"url": "", "id": "", "alt": ""},
    "separator_type": "horizontal"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options |
|-----|------|---------|
| `before_image` | object | Before image |
| `after_image` | object | After image |
| `separator_type` | string | `horizontal`, `vertical` |
| `before_label` | string | Before label text |
| `after_label` | string | After label text |
| `move_on_hover` | string | `yes`, `no` |

---

## FAQ Widget

### Basic Structure
```json
{
  "id": "faq123",
  "elType": "widget",
  "widgetType": "uael-faq",
  "settings": {
    "presets": "preset-1",
    "faq_list": [...],
    "schema_support": "yes"
  },
  "elements": []
}
```

### Content Settings (Repeater)

```json
{
  "faq_list": [
    {
      "_id": "faq1",
      "question": "What is this?",
      "answer": "This is the answer."
    }
  ],
  "schema_support": "yes",
  "icon": {"value": "fas fa-plus", "library": "fa-solid"},
  "icon_active": {"value": "fas fa-minus", "library": "fa-solid"},
  "faq_layout": "accordion"
}
```

---

## Price Table Widget

### Basic Structure
```json
{
  "id": "pricetable123",
  "elType": "widget",
  "widgetType": "uael-price-table",
  "settings": {
    "presets": "preset-1",
    "heading": "Basic Plan",
    "price": "29",
    "duration": "/month"
  },
  "elements": []
}
```

### Content Settings

```json
{
  "heading": "Plan Name",
  "sub_heading": "Description",
  "price": "29",
  "duration": "/month",
  "currency_symbol": "$",
  "currency_position": "left",
  "features_list": [
    {
      "_id": "feature1",
      "item_text": "Feature 1",
      "icon": {"value": "fas fa-check", "library": "fa-solid"}
    }
  ],
  "link": {"url": ""},
  "button_text": "Get Started",
  "show_ribbon": "yes",
  "ribbon_title": "Popular",
  "ribbon_position": "right"
}
```

---

## Price List Widget

### Basic Structure
```json
{
  "id": "pricelist123",
  "elType": "widget",
  "widgetType": "uael-price-list",
  "settings": {
    "presets": "preset-1",
    "price_list": [...]
  },
  "elements": []
}
```

### Content Settings (Repeater)

```json
{
  "price_list": [
    {
      "_id": "item1",
      "title": "Product Name",
      "description": "Brief description",
      "price": "$9.99",
      "link": {"url": ""},
      "image": {"url": "", "id": "", "alt": ""}
    }
  ]
}
```

---

## Team Member Widget

### Basic Structure
```json
{
  "id": "team123",
  "elType": "widget",
  "widgetType": "uael-team-member",
  "settings": {
    "presets": "preset-1",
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
  "description": "Bio description",
  "image": {"url": "", "id": "", "alt": ""},
  "social_icons": [
    {
      "_id": "social1",
      "social_icon": {"value": "fab fa-facebook", "library": "fa-brands"},
      "link": {"url": ""}
    }
  ],
  "link": {"url": ""}
}
```

---

## Timeline Widget

### Basic Structure
```json
{
  "id": "timeline123",
  "elType": "widget",
  "widgetType": "uael-timeline",
  "settings": {
    "timeline_layout": "vertical",
    "timeline_items": [...]
  },
  "elements": []
}
```

### Content Settings (Repeater)

```json
{
  "timeline_items": [
    {
      "_id": "item1",
      "timeline_date": "2024",
      "timeline_heading": "Event Title",
      "timeline_description": "Event description",
      "timeline_image": {"url": "", "id": "", "alt": ""}
    }
  ],
  "timeline_layout": "vertical",
  "timeline_align": "center",
  "show_card_arrow": "yes"
}
```

---

## Hotspot Widget

### Basic Structure
```json
{
  "id": "hotspot123",
  "elType": "widget",
  "widgetType": "uael-hotspot",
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
      "hotspot_position": {"x": 50, "y": 50},
      "hotspot_type": "text",
      "hotspot_text": "1",
      "hotspot_icon": {"value": "", "library": ""},
      "hotspot_content": "Tooltip content",
      "hotspot_link": {"url": ""}
    }
  ]
}
```

---

## Modal Popup Widget

### Basic Structure
```json
{
  "id": "modal123",
  "elType": "widget",
  "widgetType": "uael-modal-popup",
  "settings": {
    "title": "Modal Title",
    "content_type": "content",
    "modal_content": "<p>Modal content</p>"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `title` | string | Modal title | "" |
| `content_type` | string | `content`, `template`, `video` | `content` |
| `modal_content` | string | HTML content | "" |
| `video_type` | string | `youtube`, `vimeo`, `hosted` | `youtube` |
| `video_url` | string | Video URL | "" |
| `modal_template_id` | string | Elementor template ID | "" |
| `modal_position` | string | `center`, `top`, `bottom` | `center` |
| `modal_width` | object | {size, unit} | {size: 600} |
| `overlay_color` | string | Color | "rgba(0,0,0,0.8)" |
| `animation_in` | string | Entrance animation | `fadeIn` |
| `animation_out` | string | Exit animation | `fadeOut` |

### Trigger Settings

```json
{
  "modal_trigger": "auto",
  "modal_delay": 1000,
  "modal_display_after": 1,
  "modal_close_on_overlay": "yes",
  "modal_close_on_esc": "yes"
}
```

**Trigger Types:** `auto`, `button`, `icon`, `image`, `text`, `element_id`

---

## Off-Canvas Widget

### Basic Structure
```json
{
  "id": "offcanvas123",
  "elType": "widget",
  "widgetType": "uael-offcanvas",
  "settings": {
    "title": "Off-Canvas Title",
    "content_type": "content",
    "content": "<p>Content here</p>"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options |
|-----|------|---------|
| `content_type` | string | `content`, `template`, `sidebar` |
| `content` | string | HTML content |
| `template_id` | string | Elementor template ID |
| `sidebar_id` | string | WordPress sidebar ID |
| `canvas_width` | object | {size, unit} |
| `canvas_position` | string | `left`, `right` |
| `overlay_color` | string | Color |

---

## Content Toggle Widget

### Basic Structure
```json
{
  "id": "toggle123",
  "elType": "widget",
  "widgetType": "uael-content-toggle",
  "settings": {
    "heading_1": "Monthly",
    "heading_2": "Yearly",
    "content_type_1": "content",
    "content_type_2": "content"
  },
  "elements": []
}
```

### Content Settings

```json
{
  "heading_1": "First Content",
  "heading_2": "Second Content",
  "content_type_1": "content",
  "content_1": "<p>First content</p>",
  "template_id_1": "",
  "content_type_2": "content",
  "content_2": "<p>Second content</p>",
  "template_id_2": "",
  "default_display": "content_1",
  "switcher_style": "round",
  "switcher_size": "medium"
}
```

---

## CF7 Styler Widget

### Basic Structure
```json
{
  "id": "cf7123",
  "elType": "widget",
  "widgetType": "uael-cf7-styler",
  "settings": {
    "cf7_form": "123",
    "form_title": "Contact Form"
  },
  "elements": []
}
```

### Content Settings

```json
{
  "cf7_form": "123",
  "form_title": "Form Title",
  "form_description": "Form description",
  "title_tag": "h3",
  "show_title": "yes",
  "show_description": "yes"
}
```

### Style Settings

```json
{
  "field_spacing": {"unit": "px", "size": 20},
  "field_padding": {
    "unit": "px",
    "top": "10", "right": "15", "bottom": "10", "left": "15"
  },
  "field_border_radius": {"unit": "px", "size": 4},
  "field_background_color": "#ffffff",
  "field_text_color": "#333333",
  "field_border_color": "#dddddd",
  "button_background_color": "#007bff",
  "button_text_color": "#ffffff",
  "button_hover_background_color": "#0056b3"
}
```

---

## Login Form Widget

### Basic Structure
```json
{
  "id": "login123",
  "elType": "widget",
  "widgetType": "uael-login-form",
  "settings": {
    "presets": "preset-1",
    "redirect_after_login": "",
    "redirect_url": {"url": ""}
  },
  "elements": []
}
```

### Content Settings

```json
{
  "redirect_after_login": "",
  "redirect_url": {"url": ""},
  "show_lost_password": "yes",
  "show_remember_me": "yes",
  "show_register": "",
  "register_url": {"url": ""},
  "show_labels": "yes",
  "show_icon": "",
  "separator_text": "Or",
  "social_login": "",
  "facebook_login": "",
  "google_login": ""
}
```

### Labels

```json
{
  "user_label": "Username or Email",
  "user_placeholder": "Username or Email",
  "password_label": "Password",
  "password_placeholder": "Password",
  "login_button_text": "Log In",
  "lost_password_text": "Lost your password?",
  "remember_me_text": "Remember Me"
}
```

---

## Posts Widget

### Basic Structure
```json
{
  "id": "posts123",
  "elType": "widget",
  "widgetType": "uael-posts",
  "settings": {
    "post_type": "post",
    "posts_per_page": 6,
    "posts_layout": "grid",
    "posts_skin": "classic"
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
  "include_tags": "",
  "include_authors": "",
  "exclude": "",
  "offset": 0
}
```

### Layout Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `posts_layout` | string | `grid`, `masonry`, `carousel` | `grid` |
| `posts_skin` | string | `classic`, `card`, `news`, `business`, `event`, `feed` | `classic` |
| `columns` | string | `1`, `2`, `3`, `4`, `5`, `6` | `3` |
| `columns_gap` | object | {size, unit} | {size: 30} |
| `rows_gap` | object | {size, unit} | {size: 35} |
| `masonry` | string | `yes`, `no` | `no` |
| `equal_height` | string | `yes`, `no` | `yes` |

### Content Settings

```json
{
  "show_image": "yes",
  "show_title": "yes",
  "title_tag": "h3",
  "show_meta": "yes",
  "meta_data": ["author", "date", "comments"],
  "show_excerpt": "yes",
  "excerpt_length": 25,
  "show_read_more": "yes",
  "read_more_text": "Read More",
  "show_pagination": "yes",
  "pagination_type": "numbers"
}
```

---

## Table Widget

### Basic Structure
```json
{
  "id": "table123",
  "elType": "widget",
  "widgetType": "uael-table",
  "settings": {
    "table_content": [...],
    "sortable": "yes",
    "searchable": "yes"
  },
  "elements": []
}
```

### Content Settings

```json
{
  "table_content": [
    {
      "_id": "row1",
      "row_type": "head",
      "cells": [
        {"content": "Header 1"},
        {"content": "Header 2"}
      ]
    },
    {
      "_id": "row2",
      "row_type": "row",
      "cells": [
        {"content": "Cell 1"},
        {"content": "Cell 2"}
      ]
    }
  ],
  "sortable": "yes",
  "searchable": "yes",
  "show_entries": "yes",
  "entries_count": [10, 25, 50, 100]
}
```

---

## Google Map Widget

### Basic Structure
```json
{
  "id": "map123",
  "elType": "widget",
  "widgetType": "uael-google-map",
  "settings": {
    "addresses": [...],
    "zoom": {"size": 12}
  },
  "elements": []
}
```

### Content Settings

```json
{
  "addresses": [
    {
      "_id": "loc1",
      "address": "New York, NY",
      "lat": "40.7128",
      "lng": "-74.0060",
      "marker_title": "NYC Office",
      "marker_desc": "Visit us here",
      "marker_icon": {"url": "", "id": ""}
    }
  ],
  "zoom": {"size": 12},
  "height": {"size": 400, "unit": "px"},
  "map_type": "roadmap",
  "scroll_zoom": "no"
}
```

---

## WooCommerce Widgets

### Woo Products Widget
```json
{
  "id": "wooproducts123",
  "elType": "widget",
  "widgetType": "uael-woo-products",
  "settings": {
    "layout": "grid",
    "skin": "default",
    "columns": 4,
    "products_per_page": 8,
    "source": "all"
  },
  "elements": []
}
```

### Woo Checkout Widget
```json
{
  "id": "woocheckout123",
  "elType": "widget",
  "widgetType": "uael-woo-checkout",
  "settings": {
    "layout": "two-column",
    "show_additional_info": "yes",
    "show_coupon": "yes"
  },
  "elements": []
}
```

### Woo Add to Cart Widget
```json
{
  "id": "wooadd123",
  "elType": "widget",
  "widgetType": "uael-woo-add-to-cart",
  "settings": {
    "product_id": "",
    "show_quantity": "yes",
    "show_price": "yes"
  },
  "elements": []
}
```

---

## Common Style Settings

### Typography Pattern

```json
{
  "typography_typography": "custom",
  "typography_font_family": "Roboto",
  "typography_font_size": {"unit": "px", "size": 16},
  "typography_font_weight": "400",
  "typography_line_height": {"unit": "em", "size": 1.5}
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
  "background_color": "#f5f5f5",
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
