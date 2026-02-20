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