# Comprehensive Elementor JSON Template Guide for LLM Coding Agents

> **Version:** Elementor 3.20+ | **Last Updated:** 2026-02-20  
> **Purpose:** Complete reference for generating Elementor templates using JSON structure

## Table of Contents

1. [Fundamental Concepts](#1-fundamental-concepts)
2. [Core JSON Structure](#2-core-json-structure)
3. [Container & Layout Structure](#3-container--layout-structure)
4. [Widget Inventory](#4-widget-inventory)
5. [Content Settings Reference](#5-content-settings-reference)
6. [Style Settings Reference](#6-style-settings-reference)
7. [Advanced Settings Reference](#7-advanced-settings-reference)
8. [Widget-Specific JSON Templates](#8-widget-specific-json-templates)
9. [Complete Page Examples](#9-complete-page-examples)
10. [Control Type Mapping](#10-control-type-mapping)

---

## 1. Fundamental Concepts

### Elementor Template Hierarchy

```
Page/Template
├── Section (elType: "section") [Legacy]
│   └── Column (elType: "column")
│       └── Widget (elType: "widget")
│
└── Container (elType: "container") [Modern - Flexbox]
    ├── Container (Nested)
    └── Widget (elType: "widget")
```

### Key Principles

1. **Every element has a unique 8-character ID** - Use alphanumeric (e.g., `a1b2c3d4`)
2. **Widget type is defined by `widgetType`** - Determines available settings
3. **Settings are flat key-value pairs** - No nested objects except specific types
4. **Responsive values use suffixes** - `_tablet`, `_mobile` for device-specific settings
5. **Group controls use prefixes** - `typography_*`, `border_*`, etc.

---

## 2. Core JSON Structure

### Element Blueprint

```json
{
  "id": "unique_id",
  "elType": "widget|container|section|column",
  "widgetType": "widget_name",
  "isInner": false,
  "settings": {
    // All content, style, and advanced settings
  },
  "elements": []
}
```

### Attribute Reference

| Attribute | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string | Yes | Unique 8-character identifier (e.g., `abc123de`) |
| `elType` | string | Yes | Element type: `widget`, `container`, `section`, `column` |
| `widgetType` | string | For widgets | Widget identifier (e.g., `heading`, `button`, `image`) |
| `isInner` | boolean | No | Whether element is nested (default: `false`) |
| `settings` | object | Yes | All configuration settings |
| `elements` | array | No | Child elements (for containers/sections) |

---

## 3. Container & Layout Structure

### Modern Container (Flexbox-based)

```json
{
  "id": "container1",
  "elType": "container",
  "isInner": false,
  "settings": {
    "flex_direction": "row",
    "flex_wrap": "wrap",
    "justify_content": "center",
    "align_items": "center",
    "gap": {
      "unit": "px",
      "size": 20,
      "sizes": []
    },
    "content_width": "boxed",
    "width": {
      "unit": "%",
      "size": 100
    },
    "min_height": {
      "unit": "px",
      "size": 0
    },
    "padding": {
      "unit": "px",
      "top": "40",
      "right": "40",
      "bottom": "40",
      "left": "40",
      "isLinked": true
    },
    "background_background": "classic",
    "background_color": "#f5f5f5"
  },
  "elements": [
    // Child widgets or nested containers
  ]
}
```

### Legacy Section Structure

```json
{
  "id": "section1",
  "elType": "section",
  "isInner": false,
  "settings": {
    "stretch_section": "section-stretched",
    "layout": "boxed",
    "content_width": {
      "unit": "px",
      "size": 1140
    },
    "gap": "no",
    "height": "min-height",
    "custom_height": {
      "unit": "px",
      "size": 600
    },
    "background_background": "classic",
    "background_color": "#ffffff"
  },
  "elements": [
    {
      "id": "column1",
      "elType": "column",
      "isInner": false,
      "settings": {
        "_column_size": 100,
        "_inline_size": null
      },
      "elements": [
        // Widgets here
      ]
    }
  ]
}
```

### Container Layout Properties

| Setting | Values | Description |
|---------|--------|-------------|
| `flex_direction` | `row`, `column`, `row-reverse`, `column-reverse` | Flex direction |
| `flex_wrap` | `nowrap`, `wrap`, `wrap-reverse` | Flex wrap behavior |
| `justify_content` | `flex-start`, `center`, `flex-end`, `space-between`, `space-around`, `space-evenly` | Horizontal alignment |
| `align_items` | `flex-start`, `center`, `flex-end`, `stretch`, `baseline` | Vertical alignment |
| `align_content` | `flex-start`, `center`, `flex-end`, `stretch`, `space-between`, `space-around`, `space-evenly` | Multi-line alignment |

---

## 4. Widget Inventory

### Basic Widgets (Free)

| Widget Type | Description | Category |
|-------------|-------------|----------|
| `heading` | Title/heading element | Basic |
| `text-editor` | Rich text content | Basic |
| `button` | Clickable button | Basic |
| `image` | Image with caption | Basic |
| `video` | Embedded video | Basic |
| `divider` | Horizontal separator | Basic |
| `spacer` | Empty space | Basic |
| `google_maps` | Google Maps embed | Basic |
| `html` | Custom HTML | Basic |
| `shortcode` | WordPress shortcode | Basic |

### General Widgets (Free)

| Widget Type | Description | Key Features |
|-------------|-------------|--------------|
| `icon` | Single icon | Library, size, color |
| `icon-box` | Icon + title + description | Position, view (default/stacked/framed) |
| `icon-list` | List with icons | Items repeater, layout |
| `image-box` | Image + title + description | Position, alignment |
| `image-carousel` | Image slider | Autoplay, navigation |
| `image-gallery` | Grid gallery | Columns, spacing |
| `social-icons` | Social media icons | Icon set, styles |
| `star-rating` | Star rating display | Score, style |
| `progress` | Progress bar | Percentage, style |
| `counter` | Animated counter | Start/end values |
| `testimonial` | Customer testimonial | Image, content, name |
| `tabs` | Tabbed content | Horizontal/vertical |
| `accordion` | Collapsible panels | Items, icons |
| `toggle` | Single toggle | Title, content |
| `alert` | Alert message | Type, dismissible |
| `rating` | Rating widget | Style, value |
| `audio` | Audio player | WordPress media |
| `menu-anchor` | Page anchor | ID for scrolling |
| `sidebar` | WordPress sidebar | Widget area |
| `read-more` | Read more link | - |

### Pro Widgets

| Widget Type | Description | Category |
|-------------|-------------|----------|
| `form` | Contact form with actions | Forms |
| `login` | Login form | Forms |
| `nav-menu` | Navigation menu | Theme |
| `mega-menu` | Mega menu | Theme |
| `search` | Search form | Theme |
| `price-table` | Pricing table | Pricing |
| `price-list` | Price list | Pricing |
| `animated-headline` | Animated text | Content |
| `call-to-action` | CTA box | Content |
| `flip-box` | Flip animation box | Content |
| `media-carousel` | Media carousel | Carousel |
| `testimonial-carousel` | Testimonial slider | Carousel |
| `reviews` | Reviews carousel | Carousel |
| `slides` | Slideshow | Carousel |
| `gallery` | Advanced gallery | Media |
| `lottie` | Lottie animation | Media |
| `countdown` | Countdown timer | Content |
| `hotspot` | Image hotspots | Content |
| `code-highlight` | Code syntax highlight | Content |
| `blockquote` | Blockquote | Content |
| `table-of-contents` | TOC | Content |
| `share-buttons` | Social sharing | Social |
| `facebook-button` | Facebook like | Social |
| `facebook-comments` | FB comments | Social |
| `facebook-embed` | FB embed | Social |
| `facebook-page` | FB page | Social |
| `paypal-button` | PayPal payment | Payments |
| `stripe-button` | Stripe payment | Payments |
| `posts` | Blog posts grid | Posts |
| `portfolio` | Portfolio grid | Posts |
| `archive-posts` | Archive posts | Theme Builder |
| `archive-title` | Archive title | Theme Builder |
| `page-title` | Page title | Theme Builder |
| `post-title` | Post title | Theme Builder |
| `post-content` | Post content | Theme Builder |
| `post-excerpt` | Post excerpt | Theme Builder |
| `post-featured-image` | Featured image | Theme Builder |
| `author-box` | Author info | Theme |
| `post-comments` | Comments | Theme |
| `post-navigation` | Post navigation | Theme |
| `post-info` | Post meta | Theme |
| `breadcrumbs` | Breadcrumbs | Theme |
| `search-form` | Search form | Theme |
| `site-logo` | Site logo | Theme Builder |
| `site-title` | Site title | Theme Builder |
| `product-title` | WC Product title | WooCommerce |
| `product-images` | WC Product gallery | WooCommerce |
| `product-price` | WC Product price | WooCommerce |
| `product-rating` | WC Product rating | WooCommerce |
| `product-add-to-cart` | WC Add to cart | WooCommerce |
| `product-stock` | WC Stock status | WooCommerce |
| `product-meta` | WC Product meta | WooCommerce |
| `product-content` | WC Description | WooCommerce |
| `product-data-tabs` | WC Tabs | WooCommerce |
| `product-related` | WC Related products | WooCommerce |
| `product-upsell` | WC Upsells | WooCommerce |
| `products` | WC Product grid | WooCommerce |
| `cart` | WC Cart | WooCommerce |
| `checkout` | WC Checkout | WooCommerce |
| `my-account` | WC My Account | WooCommerce |

---

## 5. Content Settings Reference

### Common Content Controls

#### Text Controls

```json
{
  "title": "Your Title Text",
  "description": "Description text here",
  "text": "Button text",
  "placeholder": "Placeholder text",
  "label": "Field label"
}
```

#### Link/URL Controls

```json
{
  "link": {
    "url": "https://example.com",
    "is_external": true,
    "nofollow": false,
    "custom_attributes": "target=_blank|rel=noreferrer"
  }
}
```

#### Media Controls

```json
{
  "image": {
    "url": "https://site.com/image.jpg",
    "id": 123,
    "alt": "Image alt text"
  },
  "image_size": "large",
  "image_custom_dimension": {
    "width": "800",
    "height": "600"
  }
}
```

#### Icon Controls

```json
{
  "selected_icon": {
    "value": "fas fa-star",
    "library": "fa-solid"
  },
  "icon": "fa fa-star"
}
```

**Icon Library Values:**
- `fa-solid` - Font Awesome Solid
- `fa-regular` - Font Awesome Regular
- `fa-brands` - Font Awesome Brands
- `svg` - Custom SVG upload
- `eicons` - Elementor Icons

#### Select Controls

```json
{
  "align": "center",
  "header_size": "h2",
  "size": "medium",
  "view": "stacked",
  "shape": "circle",
  "position": "top"
}
```

#### Repeater Controls (for Tabs, Accordion, etc.)

```json
{
  "tabs": [
    {
      "_id": "item1",
      "tab_title": "Tab 1",
      "tab_content": "Content for tab 1"
    },
    {
      "_id": "item2",
      "tab_title": "Tab 2",
      "tab_content": "Content for tab 2"
    }
  ]
}
```

#### Switcher/Toggle Controls

```json
{
  "show_title": "yes",
  "show_description": "",
  "hover_animation": "grow",
  "open_lightbox": "yes"
}
```

---

## 6. Style Settings Reference

### Typography Group Control

```json
{
  "typography_typography": "custom",
  "typography_font_family": "Roboto",
  "typography_font_size": {
    "unit": "px",
    "size": 16,
    "sizes": []
  },
  "typography_font_size_tablet": {
    "unit": "px",
    "size": 14
  },
  "typography_font_size_mobile": {
    "unit": "px",
    "size": 12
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

| Property | Values |
|----------|--------|
| `typography_font_weight` | `100`, `200`, `300`, `400`, `500`, `600`, `700`, `800`, `900`, `normal`, `bold` |
| `typography_text_transform` | `none`, `uppercase`, `lowercase`, `capitalize` |
| `typography_font_style` | `normal`, `italic`, `oblique` |
| `typography_text_decoration` | `none`, `underline`, `overline`, `line-through` |
| `typography_line_height.unit` | `px`, `em`, `rem`, `%`, `vw`, `vh` |

### Color Controls

```json
{
  "title_color": "#333333",
  "description_color": "#666666",
  "background_color": "#ffffff",
  "border_color": "#dddddd",
  "hover_color": "#ff0000",
  "active_color": "#00ff00"
}
```

**Color Formats:**
- Hex: `#RRGGBB` or `#RRGGBBAA` (with alpha)
- RGB/RGBA: `rgb(255, 255, 255)` or `rgba(255, 255, 255, 0.5)`
- Global: `globals/colors?id=primary`, `globals/colors?id=secondary`, `globals/colors?id=text`, `globals/colors?id=accent`

### Background Group Control

```json
{
  "background_background": "classic",
  "background_color": "#f5f5f5",
  "background_image": {
    "url": "https://site.com/bg.jpg",
    "id": 456,
    "alt": ""
  },
  "background_position": "center center",
  "background_attachment": "scroll",
  "background_repeat": "no-repeat",
  "background_size": "cover",
  "background_video_link": "https://youtube.com/watch?v=xxx",
  "background_video_start": 0,
  "background_video_end": 0,
  "background_play_once": "no",
  "background_play_on_mobile": "no"
}
```

**Background Types:**
- `classic` - Color or image
- `gradient` - CSS gradient
- `video` - Self-hosted or YouTube
- `slideshow` - Image slideshow
- `none` - No background

**Background Position Values:**
- `top left`, `top center`, `top right`
- `center left`, `center center`, `center right`
- `bottom left`, `bottom center`, `bottom right`

**Background Size Values:**
- `auto`, `cover`, `contain`
- Custom with units: `{ "unit": "px", "size": 500 }`

### Border Group Control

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
- `none`, `solid`, `double`, `dotted`, `dashed`, `groove`

**isLinked:** `true` = all sides equal, `false` = individual values

### Box Shadow

```json
{
  "box_shadow_box_shadow": {
    "horizontal": 0,
    "vertical": 4,
    "blur": 8,
    "spread": 0,
    "color": "rgba(0,0,0,0.1)"
  },
  "box_shadow_box_shadow_position": ""
}
```

### Text Shadow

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

### CSS Filters

```json
{
  "css_filters_brightness": {
    "unit": "px",
    "size": 100
  },
  "css_filters_contrast": {
    "unit": "px",
    "size": 100
  },
  "css_filters_saturation": {
    "unit": "px",
    "size": 100
  },
  "css_filters_hue": {
    "unit": "px",
    "size": 0
  }
}
```

### Dimensions (Padding/Margin)

```json
{
  "padding": {
    "unit": "px",
    "top": "20",
    "right": "20",
    "bottom": "20",
    "left": "20",
    "isLinked": true
  },
  "margin": {
    "unit": "px",
    "top": "0",
    "right": "0",
    "bottom": "20",
    "left": "0",
    "isLinked": false
  }
}
```

### Slider Controls

```json
{
  "width": {
    "unit": "%",
    "size": 100,
    "sizes": []
  },
  "height": {
    "unit": "px",
    "size": 300
  },
  "opacity": {
    "unit": "px",
    "size": 1
  }
}
```

**Common Units:** `px`, `%`, `em`, `rem`, `vw`, `vh`, `custom`

---

## 7. Advanced Settings Reference

### Layout Controls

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
- `_position`: `relative`, `absolute`, `fixed`, `sticky`, `static`
- `_element_width`: `inherit`, `full`, `inline`, `initial`, `custom`
- `_element_vertical_align`: `top`, `center`, `bottom`

### Motion Effects

```json
{
  "_animation": "fadeIn",
  "_animation_delay": 0,
  "_animation_duration": 1000,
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
- Entrance: `fadeIn`, `fadeInUp`, `fadeInDown`, `fadeInLeft`, `fadeInRight`, `zoomIn`, `bounceIn`, `slideInUp`, `slideInDown`, `slideInLeft`, `slideInRight`
- Exit: `fadeOut`, `fadeOutUp`, `fadeOutDown`, etc.
- Hover: `grow`, `shrink`, `pulse`, `push`, `pop`, `bounce`, `flash`, `rubberBand`, `shake`, `headShake`, `swing`, `tada`, `wobble`, `jello`

### Responsive Controls

```json
{
  "hide_mobile": "hidden",
  "hide_tablet": "",
  "hide_desktop": ""
}
```

**Values:** `hidden` to hide, empty string `""` to show

### Custom CSS

```json
{
  "_custom_css": "selector {\n    background: red;\n}"
}
```

Note: `selector` refers to the widget's wrapper element

### Attributes

```json
{
  "_element_id": "my-custom-id",
  "_css_classes": "my-class another-class"
}
```

---

## 8. Widget-Specific JSON Templates

### Heading Widget

```json
{
  "id": "a1b2c3d4",
  "elType": "widget",
  "widgetType": "heading",
  "settings": {
    "title": "Welcome to Our Website",
    "header_size": "h1",
    "size": "default",
    "link": {
      "url": "",
      "is_external": false,
      "nofollow": false
    },
    "align": "center",
    "title_color": "#333333",
    "typography_typography": "custom",
    "typography_font_family": "Montserrat",
    "typography_font_size": {
      "unit": "px",
      "size": 48
    },
    "typography_font_weight": "700",
    "typography_text_transform": "uppercase",
    "typography_line_height": {
      "unit": "em",
      "size": 1.2
    },
    "text_shadow_text_shadow": {
      "horizontal": 0,
      "vertical": 2,
      "blur": 4,
      "color": "rgba(0,0,0,0.1)"
    },
    "blend_mode": "",
    "_margin": {
      "unit": "px",
      "top": "0",
      "right": "0",
      "bottom": "30",
      "left": "0",
      "isLinked": false
    },
    "_animation": "fadeInDown"
  },
  "elements": []
}
```

### Button Widget

```json
{
  "id": "e5f6g7h8",
  "elType": "widget",
  "widgetType": "button",
  "settings": {
    "button_type": "info",
    "text": "Click Here",
    "link": {
      "url": "https://example.com",
      "is_external": true,
      "nofollow": false
    },
    "size": "md",
    "selected_icon": {
      "value": "fas fa-arrow-right",
      "library": "fa-solid"
    },
    "icon_align": "row",
    "icon_indent": {
      "unit": "px",
      "size": 8
    },
    "button_css_id": "cta-button",
    "align": "center",
    "typography_typography": "custom",
    "typography_font_family": "Roboto",
    "typography_font_size": {
      "unit": "px",
      "size": 16
    },
    "button_text_color": "#ffffff",
    "background_background": "classic",
    "background_color": "#007bff",
    "border_border": "solid",
    "border_width": {
      "unit": "px",
      "top": "0",
      "right": "0",
      "bottom": "0",
      "left": "0",
      "isLinked": true
    },
    "border_radius": {
      "unit": "px",
      "top": "4",
      "right": "4",
      "bottom": "4",
      "left": "4",
      "isLinked": true
    },
    "text_padding": {
      "unit": "px",
      "top": "15",
      "right": "30",
      "bottom": "15",
      "left": "30",
      "isLinked": false
    },
    "hover_color": "#ffffff",
    "button_background_hover_color": "#0056b3",
    "button_hover_border_color": "",
    "hover_animation": "grow"
  },
  "elements": []
}
```

### Image Widget

```json
{
  "id": "i9j0k1l2",
  "elType": "widget",
  "widgetType": "image",
  "settings": {
    "image": {
      "url": "https://site.com/image.jpg",
      "id": 123,
      "alt": "Description"
    },
    "image_size": "large",
    "caption_source": "custom",
    "caption": "Image caption text",
    "link_to": "custom",
    "link": {
      "url": "https://example.com",
      "is_external": false,
      "nofollow": false
    },
    "open_lightbox": "no",
    "align": "center",
    "width": {
      "unit": "%",
      "size": 100
    },
    "space": {
      "unit": "%",
      "size": 100
    },
    "height": {
      "unit": "px",
      "size": ""
    },
    "object-fit": "",
    "opacity": {
      "unit": "px",
      "size": 1
    },
    "image_border": "solid",
    "image_border_radius": {
      "unit": "px",
      "top": "8",
      "right": "8",
      "bottom": "8",
      "left": "8",
      "isLinked": true
    },
    "image_box_shadow": {
      "horizontal": 0,
      "vertical": 4,
      "blur": 8,
      "spread": 0,
      "color": "rgba(0,0,0,0.1)"
    },
    "hover_animation": "zoomIn"
  },
  "elements": []
}
```

### Icon Box Widget

```json
{
  "id": "m3n4o5p6",
  "elType": "widget",
  "widgetType": "icon-box",
  "settings": {
    "selected_icon": {
      "value": "fas fa-star",
      "library": "fa-solid"
    },
    "view": "stacked",
    "shape": "circle",
    "title_text": "Feature Title",
    "description_text": "Description of this feature goes here.",
    "link": {
      "url": "",
      "is_external": false,
      "nofollow": false
    },
    "title_size": "h3",
    "position": "block-start",
    "text_align": "center",
    "icon_space": {
      "unit": "px",
      "size": 15
    },
    "title_bottom_space": {
      "unit": "px",
      "size": 15
    },
    "primary_color": "#007bff",
    "secondary_color": "#ffffff",
    "icon_size": {
      "unit": "px",
      "size": 50
    },
    "icon_padding": {
      "unit": "px",
      "size": 20
    },
    "title_color": "#333333",
    "description_color": "#666666",
    "title_typography_font_size": {
      "unit": "px",
      "size": 20
    },
    "description_typography_font_size": {
      "unit": "px",
      "size": 16
    }
  },
  "elements": []
}
```

### Text Editor Widget

```json
{
  "id": "q7r8s9t0",
  "elType": "widget",
  "widgetType": "text-editor",
  "settings": {
    "editor": "<p>This is rich text content with <strong>formatting</strong>.</p>",
    "align": "left",
    "text_color": "#333333",
    "typography_typography": "custom",
    "typography_font_family": "Open Sans",
    "typography_font_size": {
      "unit": "px",
      "size": 16
    },
    "typography_line_height": {
      "unit": "em",
      "size": 1.8
    },
    "column_gap": {
      "unit": "px",
      "size": 0
    },
    "text_columns": "1"
  },
  "elements": []
}
```

### Tabs Widget

```json
{
  "id": "u1v2w3x4",
  "elType": "widget",
  "widgetType": "tabs",
  "settings": {
    "tabs": [
      {
        "_id": "tab1",
        "tab_title": "Tab 1",
        "tab_content": "<p>Content for tab 1</p>"
      },
      {
        "_id": "tab2",
        "tab_title": "Tab 2",
        "tab_content": "<p>Content for tab 2</p>"
      },
      {
        "_id": "tab3",
        "tab_title": "Tab 3",
        "tab_content": "<p>Content for tab 3</p>"
      }
    ],
    "type": "horizontal",
    "tabs_align_horizontal": "stretch",
    "border_width": {
      "unit": "px",
      "size": 1
    },
    "border_color": "#dddddd",
    "background_color": "#f5f5f5",
    "tab_color": "#666666",
    "tab_active_color": "#333333"
  },
  "elements": []
}
```

### Accordion Widget

```json
{
  "id": "y5z6a7b8",
  "elType": "widget",
  "widgetType": "accordion",
  "settings": {
    "tabs": [
      {
        "_id": "acc1",
        "tab_title": "Question 1?",
        "tab_content": "<p>Answer to question 1</p>"
      },
      {
        "_id": "acc2",
        "tab_title": "Question 2?",
        "tab_content": "<p>Answer to question 2</p>"
      }
    ],
    "selected_icon": {
      "value": "fas fa-plus",
      "library": "fa-solid"
    },
    "selected_active_icon": {
      "value": "fas fa-minus",
      "library": "fa-solid"
    },
    "title_html_tag": "div",
    "faq_schema": "yes",
    "icon_align": "left",
    "border_width": {
      "unit": "px",
      "size": 1
    },
    "border_color": "#dddddd",
    "title_background": "#ffffff",
    "title_color": "#333333",
    "tab_active_color": "#007bff"
  },
  "elements": []
}
```

### Icon List Widget

```json
{
  "id": "c9d0e1f2",
  "elType": "widget",
  "widgetType": "icon-list",
  "settings": {
    "icon_list": [
      {
        "_id": "item1",
        "text": "List item 1",
        "selected_icon": {
          "value": "fas fa-check",
          "library": "fa-solid"
        },
        "link": {
          "url": ""
        }
      },
      {
        "_id": "item2",
        "text": "List item 2",
        "selected_icon": {
          "value": "fas fa-check",
          "library": "fa-solid"
        },
        "link": {
          "url": ""
        }
      }
    ],
    "view": "traditional",
    "layout": "inline",
    "align": "flex-start",
    "icon_align": "center",
    "icon_color": "#007bff",
    "icon_size": {
      "unit": "px",
      "size": 14
    },
    "text_color": "#333333",
    "typography_typography": "custom",
    "typography_font_size": {
      "unit": "px",
      "size": 16
    },
    "list_item_padding": {
      "unit": "px",
      "size": 10
    }
  },
  "elements": []
}
```

### Counter Widget

```json
{
  "id": "g3h4i5j6",
  "elType": "widget",
  "widgetType": "counter",
  "settings": {
    "starting_number": 0,
    "ending_number": 1000,
    "prefix": "",
    "suffix": "+",
    "duration": 2000,
    "thousand_separator": "yes",
    "title": "Happy Customers",
    "title_color": "#333333",
    "number_color": "#007bff",
    "typography_typography": "custom",
    "typography_font_size": {
      "unit": "px",
      "size": 48
    },
    "title_typography_font_size": {
      "unit": "px",
      "size": 18
    }
  },
  "elements": []
}
```

### Progress Bar Widget

```json
{
  "id": "k7l8m9n0",
  "elType": "widget",
  "widgetType": "progress",
  "settings": {
    "title": "Skill Level",
    "progress_type": "linear",
    "percent": {
      "size": 75,
      "unit": "%"
    },
    "display_percentage": "show",
    "inner_text": "75%",
    "bar_color": "#007bff",
    "bar_bg_color": "#f0f0f0",
    "title_color": "#333333",
    "typography_typography": "custom",
    "typography_font_size": {
      "unit": "px",
      "size": 16
    },
    "bar_border_radius": {
      "unit": "px",
      "size": 2
    }
  },
  "elements": []
}
```

### Video Widget

```json
{
  "id": "o1p2q3r4",
  "elType": "widget",
  "widgetType": "video",
  "settings": {
    "video_type": "youtube",
    "youtube_url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
    "vimeo_url": "",
    "dailymotion_url": "",
    "insert_url": "",
    "controls": "yes",
    "autoplay": "no",
    "mute": "no",
    "loop": "no",
    "rel": "no",
    "modestbranding": "no",
    "image_overlay": {
      "url": "",
      "id": "",
      "alt": ""
    },
    "show_image_overlay": "no",
    "lightbox": "no",
    "aspect_ratio": "169"
  },
  "elements": []
}
```

### Divider Widget

```json
{
  "id": "s5t6u7v8",
  "elType": "widget",
  "widgetType": "divider",
  "settings": {
    "style": "solid",
    "weight": {
      "unit": "px",
      "size": 1
    },
    "color": "#dddddd",
    "width": {
      "unit": "%",
      "size": 100
    },
    "align": "center",
    "gap": {
      "unit": "px",
      "size": 15
    },
    "look": "line"
  },
  "elements": []
}
```

### Form Widget (Pro)

```json
{
  "id": "w9x0y1z2",
  "elType": "widget",
  "widgetType": "form",
  "settings": {
    "form_name": "Contact Form",
    "form_fields": [
      {
        "_id": "name",
        "field_type": "text",
        "field_label": "Name",
        "placeholder": "Your Name",
        "required": "",
        "width": "100",
        "custom_id": "name"
      },
      {
        "_id": "email",
        "field_type": "email",
        "field_label": "Email",
        "placeholder": "your@email.com",
        "required": "true",
        "width": "100",
        "custom_id": "email"
      },
      {
        "_id": "message",
        "field_type": "textarea",
        "field_label": "Message",
        "placeholder": "Your message...",
        "required": "",
        "width": "100",
        "rows": 5,
        "custom_id": "message"
      }
    ],
    "input_size": "md",
    "show_labels": "true",
    "mark_required": "",
    "button_text": "Send Message",
    "button_size": "md",
    "button_width": "100",
    "selected_button_icon": {
      "value": "",
      "library": ""
    },
    "submit_actions": ["email"],
    "email_to": "admin@example.com",
    "email_subject": "New Contact Form Submission",
    "email_from": "noreply@example.com",
    "email_name": "Contact Form",
    "email_reply_to": "[field id=\"email\"]",
    "form_validation": "",
    "custom_messages": "",
    "success_message": "Thank you! Your submission has been received!",
    "error_message": "Oops! Something went wrong.",
    "required_message": "This field is required.",
    "invalid_message": "There's something wrong. Please check your entries."
  },
  "elements": []
}
```

---

## 9. Complete Page Examples

### Landing Page Structure

```json
{
  "content": [
    {
      "id": "hero_section",
      "elType": "container",
      "isInner": false,
      "settings": {
        "flex_direction": "column",
        "justify_content": "center",
        "align_items": "center",
        "min_height": {
          "unit": "vh",
          "size": 100
        },
        "padding": {
          "unit": "px",
          "top": "80",
          "right": "40",
          "bottom": "80",
          "left": "40",
          "isLinked": false
        },
        "background_background": "classic",
        "background_color": "#f8f9fa"
      },
      "elements": [
        {
          "id": "heading1",
          "elType": "widget",
          "widgetType": "heading",
          "settings": {
            "title": "Welcome to Our Amazing Product",
            "header_size": "h1",
            "align": "center",
            "title_color": "#212529",
            "typography_typography": "custom",
            "typography_font_size": {
              "unit": "px",
              "size": 56
            },
            "typography_font_weight": "700",
            "typography_line_height": {
              "unit": "em",
              "size": 1.2
            },
            "_margin": {
              "unit": "px",
              "top": "0",
              "right": "0",
              "bottom": "20",
              "left": "0",
              "isLinked": false
            },
            "_animation": "fadeInUp"
          },
          "elements": []
        },
        {
          "id": "text1",
          "elType": "widget",
          "widgetType": "text-editor",
          "settings": {
            "editor": "<p style=\"text-align: center;\">Discover the solution that will transform your workflow and boost productivity.</p>",
            "align": "center",
            "text_color": "#6c757d",
            "typography_font_size": {
              "unit": "px",
              "size": 20
            },
            "_margin": {
              "unit": "px",
              "top": "0",
              "right": "0",
              "bottom": "30",
              "left": "0",
              "isLinked": false
            },
            "_animation": "fadeInUp",
            "_animation_delay": 200
          },
          "elements": []
        },
        {
          "id": "button1",
          "elType": "widget",
          "widgetType": "button",
          "settings": {
            "text": "Get Started Free",
            "link": {
              "url": "#signup",
              "is_external": false,
              "nofollow": false
            },
            "size": "lg",
            "align": "center",
            "button_text_color": "#ffffff",
            "background_color": "#007bff",
            "border_radius": {
              "unit": "px",
              "top": "50",
              "right": "50",
              "bottom": "50",
              "left": "50",
              "isLinked": true
            },
            "text_padding": {
              "unit": "px",
              "top": "18",
              "right": "40",
              "bottom": "18",
              "left": "40",
              "isLinked": false
            },
            "_animation": "fadeInUp",
            "_animation_delay": 400
          },
          "elements": []
        }
      ]
    },
    {
      "id": "features_section",
      "elType": "container",
      "isInner": false,
      "settings": {
        "flex_direction": "row",
        "flex_wrap": "wrap",
        "justify_content": "space-between",
        "gap": {
          "unit": "px",
          "size": 30
        },
        "padding": {
          "unit": "px",
          "top": "80",
          "right": "40",
          "bottom": "80",
          "left": "40",
          "isLinked": false
        },
        "content_width": "boxed",
        "width": {
          "unit": "px",
          "size": 1140
        }
      },
      "elements": [
        {
          "id": "feature1",
          "elType": "container",
          "isInner": true,
          "settings": {
            "flex_direction": "column",
            "align_items": "center",
            "padding": {
              "unit": "px",
              "top": "30",
              "right": "30",
              "bottom": "30",
              "left": "30",
              "isLinked": true
            },
            "background_background": "classic",
            "background_color": "#ffffff",
            "border_radius": {
              "unit": "px",
              "top": "8",
              "right": "8",
              "bottom": "8",
              "left": "8",
              "isLinked": true
            },
            "box_shadow": {
              "horizontal": 0,
              "vertical": 4,
              "blur": 20,
              "spread": 0,
              "color": "rgba(0,0,0,0.08)"
            },
            "width": {
              "unit": "%",
              "size": 30
            }
          },
          "elements": [
            {
              "id": "iconbox1",
              "elType": "widget",
              "widgetType": "icon-box",
              "settings": {
                "selected_icon": {
                  "value": "fas fa-bolt",
                  "library": "fa-solid"
                },
                "view": "stacked",
                "shape": "circle",
                "title_text": "Lightning Fast",
                "description_text": "Optimized for speed and performance to give you the best experience.",
                "text_align": "center",
                "position": "block-start",
                "primary_color": "#007bff",
                "secondary_color": "#e7f1ff",
                "title_color": "#212529",
                "description_color": "#6c757d"
              },
              "elements": []
            }
          ]
        },
        {
          "id": "feature2",
          "elType": "container",
          "isInner": true,
          "settings": {
            "flex_direction": "column",
            "align_items": "center",
            "padding": {
              "unit": "px",
              "top": "30",
              "right": "30",
              "bottom": "30",
              "left": "30",
              "isLinked": true
            },
            "background_background": "classic",
            "background_color": "#ffffff",
            "border_radius": {
              "unit": "px",
              "top": "8",
              "right": "8",
              "bottom": "8",
              "left": "8",
              "isLinked": true
            },
            "box_shadow": {
              "horizontal": 0,
              "vertical": 4,
              "blur": 20,
              "spread": 0,
              "color": "rgba(0,0,0,0.08)"
            },
            "width": {
              "unit": "%",
              "size": 30
            }
          },
          "elements": [
            {
              "id": "iconbox2",
              "elType": "widget",
              "widgetType": "icon-box",
              "settings": {
                "selected_icon": {
                  "value": "fas fa-shield-alt",
                  "library": "fa-solid"
                },
                "view": "stacked",
                "shape": "circle",
                "title_text": "Secure & Reliable",
                "description_text": "Your data is protected with enterprise-grade security measures.",
                "text_align": "center",
                "position": "block-start",
                "primary_color": "#28a745",
                "secondary_color": "#e8f5e9",
                "title_color": "#212529",
                "description_color": "#6c757d"
              },
              "elements": []
            }
          ]
        },
        {
          "id": "feature3",
          "elType": "container",
          "isInner": true,
          "settings": {
            "flex_direction": "column",
            "align_items": "center",
            "padding": {
              "unit": "px",
              "top": "30",
              "right": "30",
              "bottom": "30",
              "left": "30",
              "isLinked": true
            },
            "background_background": "classic",
            "background_color": "#ffffff",
            "border_radius": {
              "unit": "px",
              "top": "8",
              "right": "8",
              "bottom": "8",
              "left": "8",
              "isLinked": true
            },
            "box_shadow": {
              "horizontal": 0,
              "vertical": 4,
              "blur": 20,
              "spread": 0,
              "color": "rgba(0,0,0,0.08)"
            },
            "width": {
              "unit": "%",
              "size": 30
            }
          },
          "elements": [
            {
              "id": "iconbox3",
              "elType": "widget",
              "widgetType": "icon-box",
              "settings": {
                "selected_icon": {
                  "value": "fas fa-headset",
                  "library": "fa-solid"
                },
                "view": "stacked",
                "shape": "circle",
                "title_text": "24/7 Support",
                "description_text": "Our team is always here to help you with any questions or issues.",
                "text_align": "center",
                "position": "block-start",
                "primary_color": "#ffc107",
                "secondary_color": "#fff8e1",
                "title_color": "#212529",
                "description_color": "#6c757d"
              },
              "elements": []
            }
          ]
        }
      ]
    }
  ],
  "page_settings": {
    "hide_title": "yes",
    "background_background": "classic",
    "background_color": "#ffffff"
  }
}
```

---

## 10. Control Type Mapping

This section maps PHP control types to their JSON output format:

| PHP Control | JSON Output | Example |
|-------------|-------------|---------|
| `Controls_Manager::TEXT` | String | `"title": "Hello World"` |
| `Controls_Manager::TEXTAREA` | String | `"description": "Line 1\nLine 2"` |
| `Controls_Manager::NUMBER` | Number | `"count": 42` |
| `Controls_Manager::SELECT` | String | `"align": "center"` |
| `Controls_Manager::CHOOSE` | String | `"position": "top"` |
| `Controls_Manager::COLOR` | String | `"color": "#ff0000"` |
| `Controls_Manager::SWITCHER` | String (`yes`/`""`) | `"show_title": "yes"` |
| `Controls_Manager::URL` | Object | `"link": {"url": "...", "is_external": true}` |
| `Controls_Manager::MEDIA` | Object | `"image": {"url": "...", "id": 123}` |
| `Controls_Manager::ICONS` | Object | `"icon": {"value": "fas fa-star", "library": "fa-solid"}` |
| `Controls_Manager::REPEATER` | Array | `"items": [{"_id": "x1", "text": "..."}]` |
| `Controls_Manager::SLIDER` | Object | `"width": {"unit": "%", "size": 100}` |
| `Controls_Manager::DIMENSIONS` | Object | `"padding": {"unit": "px", "top": "10", "right": "10", ...}` |
| `Controls_Manager::WYSIWYG` | String (HTML) | `"content": "<p>HTML</p>"` |
| `Group_Control_Typography` | Multiple keys | `"typography_typography": "custom", "typography_font_size": {...}` |
| `Group_Control_Background` | Multiple keys | `"background_background": "classic", "background_color": "..."` |
| `Group_Control_Border` | Multiple keys | `"border_border": "solid", "border_width": {...}` |
| `Group_Control_Box_Shadow` | Object | `"box_shadow": {"horizontal": 0, ...}` |

### Responsive Control Pattern

When a control is registered with `add_responsive_control()`, it creates three versions:

```json
{
  "font_size": { "unit": "px", "size": 16 },
  "font_size_tablet": { "unit": "px", "size": 14 },
  "font_size_mobile": { "unit": "px", "size": 12 }
}
```

### Repeater Item ID Pattern

Every repeater item must have a unique `_id`:

```json
{
  "tabs": [
    {
      "_id": "item_" + generate_random_id(),
      "tab_title": "Title",
      "tab_content": "Content"
    }
  ]
}
```

---

## Quick Reference: Common Settings Keys

### Content
- `title`, `text`, `description` - Text content
- `link`, `url` - URLs
- `image` - Media object
- `align` - Alignment (`left`, `center`, `right`, `justify`)

### Style
- `*_color` - Colors (`title_color`, `background_color`, etc.)
- `typography_*` - Font properties
- `border_*` - Border styles
- `background_*` - Background properties
- `box_shadow_*` - Shadow effects
- `padding`, `margin` - Spacing (dimensions object)

### Advanced
- `_margin` - External spacing
- `_padding` - Internal spacing
- `_animation` - Entrance animation
- `_element_id` - Custom ID
- `_css_classes` - Custom classes
- `_z_index` - Layer order
- `_position` - Positioning type
- `hide_mobile`, `hide_tablet`, `hide_desktop` - Responsive visibility

---

## Tips for LLM Code Generation

1. **Always use unique 8-character IDs** for every element
2. **Include empty `elements` array** for widgets
3. **Use the correct `widgetType`** from the inventory
4. **Group related settings** logically in your output
5. **Include responsive versions** when appropriate (`_tablet`, `_mobile`)
6. **Use global colors** when applicable (`globals/colors?id=primary`)
7. **Validate all URLs** and ensure proper escaping
8. **Include default values** for critical settings
9. **Use container layout** (flexbox) for modern Elementor
10. **Test the generated JSON** for syntax validity

---

*This guide is designed to help LLM coding agents generate valid, comprehensive Elementor JSON templates programmatically.*
