# Elementor Core - JSON Structure Reference

> **Plugin:** Elementor (Core/Free)  
> **Version:** 3.20+

## Table of Contents

1. [Heading Widget](#heading-widget)
2. [Text Editor Widget](#text-editor-widget)
3. [Button Widget](#button-widget)
4. [Image Widget](#image-widget)
5. [Video Widget](#video-widget)
6. [Divider Widget](#divider-widget)
7. [Spacer Widget](#spacer-widget)
8. [Icon Widget](#icon-widget)
9. [Icon Box Widget](#icon-box-widget)
10. [Icon List Widget](#icon-list-widget)
11. [Image Box Widget](#image-box-widget)
12. [Image Carousel Widget](#image-carousel-widget)
13. [Image Gallery Widget](#image-gallery-widget)
14. [Social Icons Widget](#social-icons-widget)
15. [Rating Widget](#rating-widget)
16. [Progress Widget](#progress-widget)
17. [Counter Widget](#counter-widget)
18. [Testimonial Widget](#testimonial-widget)
19. [Tabs Widget](#tabs-widget)
20. [Accordion Widget](#accordion-widget)
21. [Toggle Widget](#toggle-widget)
22. [Alert Widget](#alert-widget)
23. [HTML Widget](#html-widget)
24. [Google Maps Widget](#google-maps-widget)
25. [Container Element](#container-element)

---

## Heading Widget

### Basic Structure
```json
{
  "id": "heading123",
  "elType": "widget",
  "widgetType": "heading",
  "settings": {
    "title": "Your Heading Text",
    "header_size": "h2",
    "size": "default",
    "link": {
      "url": "",
      "is_external": false,
      "nofollow": false
    },
    "align": "center"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `title` | string | - | "Add Your Heading Text Here" |
| `header_size` | string | `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `div`, `span`, `p` | `h2` |
| `size` | string | `default`, `small`, `medium`, `large`, `xl`, `xxl` | `default` |
| `link` | object | {url, is_external, nofollow} | {} |
| `align` | string | `left`, `center`, `right`, `justify` | - |

### Style Settings

```json
{
  "title_color": "#333333",
  "typography_typography": "custom",
  "typography_font_family": "Roboto",
  "typography_font_size": {"unit": "px", "size": 48},
  "typography_font_weight": "700",
  "typography_text_transform": "none",
  "typography_font_style": "normal",
  "typography_text_decoration": "none",
  "typography_line_height": {"unit": "em", "size": 1.2},
  "typography_letter_spacing": {"unit": "px", "size": 0},
  "text_shadow_text_shadow": {
    "horizontal": 0,
    "vertical": 2,
    "blur": 4,
    "color": "rgba(0,0,0,0.1)"
  },
  "blend_mode": "",
  "title_hover_color": "#007bff",
  "title_hover_color_transition_duration": {"unit": "s", "size": 0.3}
}
```

---

## Text Editor Widget

### Basic Structure
```json
{
  "id": "text123",
  "elType": "widget",
  "widgetType": "text-editor",
  "settings": {
    "editor": "<p>Your content here</p>",
    "align": "left",
    "text_color": "#333333",
    "typography_typography": "custom"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Description |
|-----|------|-------------|
| `editor` | string (HTML) | Rich text content |
| `align` | string | Text alignment |
| `text_columns` | string | Number of columns (`1`, `2`, `3`, `4`) |
| `column_gap` | object | Gap between columns |

### Style Settings

```json
{
  "text_color": "#333333",
  "typography_typography": "custom",
  "typography_font_family": "Open Sans",
  "typography_font_size": {"unit": "px", "size": 16},
  "typography_font_weight": "400",
  "typography_line_height": {"unit": "em", "size": 1.8},
  "text_shadow_text_shadow": {...},
  "drop_cap": "yes"
}
```

---

## Button Widget

### Basic Structure
```json
{
  "id": "button123",
  "elType": "widget",
  "widgetType": "button",
  "settings": {
    "button_type": "",
    "text": "Click Here",
    "link": {
      "url": "https://example.com",
      "is_external": true,
      "nofollow": false
    },
    "size": "sm",
    "selected_icon": {
      "value": "fas fa-arrow-right",
      "library": "fa-solid"
    },
    "icon_align": "row",
    "button_css_id": ""
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `button_type` | string | ``, `info`, `success`, `warning`, `danger` | `` |
| `text` | string | - | "Click here" |
| `link` | object | URL configuration | {} |
| `size` | string | `xs`, `sm`, `md`, `lg`, `xl` | `sm` |
| `selected_icon` | object | {value, library} | {} |
| `icon_align` | string | `row`, `row-reverse` | `row` |
| `icon_indent` | object | Gap size | {unit: "px", size: 0} |
| `button_css_id` | string | Custom ID | "" |

### Style Settings (Normal)

```json
{
  "align": "center",
  "typography_typography": "custom",
  "button_text_color": "#ffffff",
  "background_background": "classic",
  "background_color": "#007bff",
  "button_box_shadow": {
    "horizontal": 0,
    "vertical": 4,
    "blur": 8,
    "spread": 0,
    "color": "rgba(0,0,0,0.1)"
  }
}
```

### Style Settings (Hover)

```json
{
  "hover_color": "#ffffff",
  "button_background_hover": "classic",
  "button_background_hover_color": "#0056b3",
  "button_hover_border_color": "",
  "button_hover_box_shadow": {...},
  "button_hover_transition_duration": {"unit": "s", "size": 0.3},
  "hover_animation": "grow"
}
```

### Border Settings

```json
{
  "border_border": "solid",
  "border_width": {
    "unit": "px",
    "top": "0", "right": "0", "bottom": "0", "left": "0",
    "isLinked": true
  },
  "border_radius": {
    "unit": "px",
    "top": "4", "right": "4", "bottom": "4", "left": "4",
    "isLinked": true
  },
  "text_padding": {
    "unit": "px",
    "top": "15", "right": "30", "bottom": "15", "left": "30",
    "isLinked": false
  }
}
```

---

## Image Widget

### Basic Structure
```json
{
  "id": "image123",
  "elType": "widget",
  "widgetType": "image",
  "settings": {
    "image": {
      "url": "https://site.com/image.jpg",
      "id": 123,
      "alt": "Alt text"
    },
    "image_size": "large",
    "caption_source": "none",
    "link_to": "none",
    "align": "center"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `image` | object | {url, id, alt} | Placeholder |
| `image_size` | string | `thumbnail`, `medium`, `large`, `full` | `large` |
| `caption_source` | string | `none`, `attachment`, `custom` | `none` |
| `caption` | string | Custom caption text | "" |
| `link_to` | string | `none`, `file`, `custom` | `none` |
| `link` | object | URL (when link_to=custom) | {} |
| `open_lightbox` | string | `default`, `yes`, `no` | `default` |

### Style Settings

```json
{
  "align": "center",
  "width": {"unit": "%", "size": 100},
  "space": {"unit": "%", "size": 100},
  "height": {"unit": "px", "size": ""},
  "object-fit": "",
  "object-position": "center center",
  "opacity": {"unit": "px", "size": 1},
  "css_filters": {
    "brightness": {"unit": "px", "size": 100},
    "contrast": {"unit": "px", "size": 100},
    "saturation": {"unit": "px", "size": 100},
    "hue": {"unit": "px", "size": 0}
  },
  "hover_animation": "zoomIn"
}
```

### Hover Effects

```json
{
  "opacity_hover": {"unit": "px", "size": 1},
  "css_filters_hover": {...},
  "background_hover_transition": {"unit": "s", "size": 0.3}
}
```

### Image Border

```json
{
  "image_border": "solid",
  "image_border_width": {
    "unit": "px",
    "top": "0", "right": "0", "bottom": "0", "left": "0",
    "isLinked": true
  },
  "image_border_radius": {
    "unit": "px",
    "top": "0", "right": "0", "bottom": "0", "left": "0",
    "isLinked": true
  },
  "image_box_shadow": {
    "horizontal": 0,
    "vertical": 0,
    "blur": 0,
    "spread": 0,
    "color": ""
  }
}
```

### Caption Style

```json
{
  "caption_align": "center",
  "text_color": "#666666",
  "caption_background_color": "",
  "caption_typography_typography": "custom",
  "caption_space": {"unit": "px", "size": 10}
}
```

---

## Video Widget

### Basic Structure
```json
{
  "id": "video123",
  "elType": "widget",
  "widgetType": "video",
  "settings": {
    "video_type": "youtube",
    "youtube_url": "https://www.youtube.com/watch?v=xxxxx",
    "controls": "yes",
    "autoplay": "no",
    "mute": "no",
    "loop": "no"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `video_type` | string | `youtube`, `vimeo`, `dailymotion`, `hosted` | `youtube` |
| `youtube_url` | string | YouTube video URL | "" |
| `vimeo_url` | string | Vimeo video URL | "" |
| `dailymotion_url` | string | Dailymotion video URL | "" |
| `insert_url` | string | Self-hosted video URL | "" |
| `controls` | string | `yes`, `no` | `yes` |
| `autoplay` | string | `yes`, `no` | `no` |
| `mute` | string | `yes`, `no` | `no` |
| `loop` | string | `yes`, `no` | `no` |
| `rel` | string | `yes`, `no` | `no` |
| `modestbranding` | string | `yes`, `no` | `no` |
| `image_overlay` | object | {url, id, alt} | {} |
| `show_image_overlay` | string | `yes`, `no` | `no` |
| `lightbox` | string | `yes`, `no` | `no` |
| `aspect_ratio` | string | `169`, `219`, `43`, `32`, `11`, `916` | `169` |

---

## Divider Widget

### Basic Structure
```json
{
  "id": "divider123",
  "elType": "widget",
  "widgetType": "divider",
  "settings": {
    "style": "solid",
    "weight": {"unit": "px", "size": 1},
    "color": "#dddddd",
    "width": {"unit": "%", "size": 100},
    "align": "center",
    "gap": {"unit": "px", "size": 15}
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `style` | string | `solid`, `double`, `dotted`, `dashed` | `solid` |
| `look` | string | `line`, `divider_text`, `divider_icon` | `line` |
| `text` | string | Divider text | "" |
| `icon` | object | Icon for divider | {} |

### Style Settings

```json
{
  "weight": {"unit": "px", "size": 1},
  "color": "#dddddd",
  "width": {"unit": "%", "size": 100},
  "align": "center",
  "gap": {"unit": "px", "size": 15}
}
```

---

## Spacer Widget

### Basic Structure
```json
{
  "id": "spacer123",
  "elType": "widget",
  "widgetType": "spacer",
  "settings": {
    "space": {"unit": "px", "size": 50}
  },
  "elements": []
}
```

### Settings

| Key | Type | Description |
|-----|------|-------------|
| `space` | object | {unit, size} - Height of spacer |
| `space_tablet` | object | Tablet responsive value |
| `space_mobile` | object | Mobile responsive value |

---

## Icon Widget

### Basic Structure
```json
{
  "id": "icon123",
  "elType": "widget",
  "widgetType": "icon",
  "settings": {
    "selected_icon": {
      "value": "fas fa-star",
      "library": "fa-solid"
    },
    "view": "default",
    "shape": "circle",
    "link": {"url": "", "is_external": false, "nofollow": false}
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `selected_icon` | object | {value, library} | `{"value":"fas fa-star","library":"fa-solid"}` |
| `view` | string | `default`, `stacked`, `framed` | `default` |
| `shape` | string | `circle`, `square`, `rounded` | `circle` |
| `link` | object | URL configuration | {} |

### Style Settings

```json
{
  "align": "center",
  "primary_color": "#007bff",
  "secondary_color": "#ffffff",
  "icon_size": {"unit": "px", "size": 50},
  "icon_padding": {"unit": "px", "size": 20},
  "rotate": {"unit": "deg", "size": 0},
  "border_width": {
    "unit": "px",
    "top": "2", "right": "2", "bottom": "2", "left": "2",
    "isLinked": true
  },
  "border_radius": {
    "unit": "%",
    "top": "50", "right": "50", "bottom": "50", "left": "50",
    "isLinked": true
  },
  "hover_primary_color": "#0056b3",
  "hover_secondary_color": "#ffffff",
  "hover_animation": "pulse"
}
```

---

## Icon Box Widget

### Basic Structure
```json
{
  "id": "iconbox123",
  "elType": "widget",
  "widgetType": "icon-box",
  "settings": {
    "selected_icon": {
      "value": "fas fa-star",
      "library": "fa-solid"
    },
    "view": "default",
    "shape": "circle",
    "title_text": "Feature Title",
    "description_text": "Feature description here.",
    "title_size": "h3"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `selected_icon` | object | Icon configuration | Default star |
| `view` | string | `default`, `stacked`, `framed` | `default` |
| `shape` | string | `circle`, `square`, `rounded` | `circle` |
| `title_text` | string | Title text | "This is the heading" |
| `description_text` | string | Description content | Lorem ipsum... |
| `link` | object | URL configuration | {} |
| `title_size` | string | HTML tag | `h3` |

### Style Settings (Box)

```json
{
  "position": "block-start",
  "content_vertical_alignment": "top",
  "text_align": "center",
  "icon_space": {"unit": "px", "size": 15},
  "title_bottom_space": {"unit": "px", "size": 15}
}
```

### Style Settings (Icon)

```json
{
  "primary_color": "#007bff",
  "secondary_color": "#ffffff",
  "hover_primary_color": "#0056b3",
  "hover_secondary_color": "#ffffff",
  "icon_size": {"unit": "px", "size": 50},
  "icon_padding": {"unit": "px", "size": 20},
  "rotate": {"unit": "deg", "size": 0},
  "border_width": {"unit": "px", ...},
  "border_radius": {"unit": "px", ...},
  "hover_animation": ""
}
```

### Style Settings (Content)

```json
{
  "title_color": "#333333",
  "title_typography_typography": "custom",
  "title_typography_font_size": {"unit": "px", "size": 20},
  "description_color": "#666666",
  "description_typography_typography": "custom",
  "description_typography_font_size": {"unit": "px", "size": 16}
}
```

---

## Icon List Widget

### Basic Structure
```json
{
  "id": "iconlist123",
  "elType": "widget",
  "widgetType": "icon-list",
  "settings": {
    "icon_list": [
      {
        "_id": "item1",
        "text": "List item 1",
        "selected_icon": {"value": "fas fa-check", "library": "fa-solid"},
        "link": {"url": ""}
      }
    ],
    "view": "traditional",
    "layout": "inline"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Description |
|-----|------|-------------|
| `icon_list` | array | Array of list items with _id, text, icon, link |
| `view` | string | `traditional`, `inline` |
| `layout` | string | `block`, `inline` |
| `align` | string | `flex-start`, `center`, `flex-end` |

### Repeater Item Structure

```json
{
  "_id": "unique_id",
  "text": "Item text",
  "selected_icon": {
    "value": "fas fa-check",
    "library": "fa-solid"
  },
  "link": {
    "url": "",
    "is_external": false,
    "nofollow": false
  }
}
```

### Style Settings

```json
{
  "icon_align": "center",
  "icon_color": "#007bff",
  "icon_size": {"unit": "px", "size": 14},
  "text_color": "#333333",
  "icon_typography_typography": "custom",
  "icon_typography_font_size": {"unit": "px", "size": 14},
  "list_item_padding": {"unit": "px", "size": 10},
  "divider_style": "solid",
  "divider_weight": {"unit": "px", "size": 1},
  "divider_color": "#dddddd",
  "divider_gap": {"unit": "px", "size": 5}
}
```

---

## Image Box Widget

### Basic Structure
```json
{
  "id": "imgbox123",
  "elType": "widget",
  "widgetType": "image-box",
  "settings": {
    "image": {"url": "", "id": "", "alt": ""},
    "image_size": "thumbnail",
    "title_text": "Title",
    "description_text": "Description",
    "link": {"url": ""},
    "title_size": "h3"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options |
|-----|------|---------|
| `image` | object | Media configuration |
| `image_size` | string | `thumbnail`, `medium`, `large`, `full` |
| `title_text` | string | Title text |
| `description_text` | string | Description text |
| `link` | object | URL configuration |
| `title_size` | string | HTML tag |
| `position` | string | `left`, `top`, `right`, `bottom` |

### Style Settings

```json
{
  "image_space": {"unit": "px", "size": 15},
  "image_border_radius": {"unit": "px", ...},
  "content_align": "center",
  "title_color": "#333333",
  "title_typography_font_size": {"unit": "px", "size": 18},
  "description_color": "#666666",
  "description_typography_font_size": {"unit": "px", "size": 14}
}
```

---

## Image Carousel Widget

### Basic Structure
```json
{
  "id": "carousel123",
  "elType": "widget",
  "widgetType": "image-carousel",
  "settings": {
    "carousel": [
      {"url": "", "id": 1, "alt": ""},
      {"url": "", "id": 2, "alt": ""}
    ],
    "slides_to_show": "3",
    "slides_to_scroll": "1",
    "image_stretch": "yes"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `carousel` | array | Array of image objects | [] |
| `slides_to_show` | string | `1`, `2`, `3`, `4`, `5`, `6` | `3` |
| `slides_to_scroll` | string | `1`, `2`, `3`, `4`, `5`, `6` | `1` |
| `image_stretch` | string | `yes`, `no` | `yes` |
| `navigation` | string | `none`, `arrows`, `dots`, `both` | `both` |
| `link_to` | string | `none`, `file`, `custom` | `none` |

### Additional Settings

```json
{
  "autoplay": "yes",
  "autoplay_speed": 5000,
  "pause_on_hover": "yes",
  "pause_on_interaction": "yes",
  "infinite": "yes",
  "speed": 500,
  "direction": "ltr",
  "image_spacing": {
    "unit": "px",
    "size": 0
  }
}
```

---

## Image Gallery Widget

### Basic Structure
```json
{
  "id": "gallery123",
  "elType": "widget",
  "widgetType": "image-gallery",
  "settings": {
    "wp_gallery": [
      {"url": "", "id": 1, "alt": ""},
      {"url": "", "id": 2, "alt": ""}
    ],
    "gallery_columns": "4",
    "gallery_layout": "grid"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `wp_gallery` | array | Array of image objects | [] |
| `gallery_columns` | string | `1`, `2`, `3`, `4`, `5`, `6` | `4` |
| `gallery_layout` | string | `grid`, `masonry` | `grid` |
| `gallery_link` | string | `file`, `none`, `attachment` | `file` |
| `gallery_rand` | string | `yes`, `no` | `no` |

### Style Settings

```json
{
  "image_spacing": {
    "unit": "px",
    "size": 10
  },
  "image_spacing_custom": {
    "unit": "px",
    "size": 10
  },
  "image_border_radius": {"unit": "px", ...}
}
```

---

## Social Icons Widget

### Basic Structure
```json
{
  "id": "social123",
  "elType": "widget",
  "widgetType": "social-icons",
  "settings": {
    "social_icon_list": [
      {
        "_id": "social1",
        "social": "facebook",
        "link": {"url": "https://facebook.com"}
      },
      {
        "_id": "social2",
        "social": "twitter",
        "link": {"url": "https://twitter.com"}
      }
    ],
    "shape": "circle",
    "align": "center"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options |
|-----|------|---------|
| `social_icon_list` | array | Array of social items |
| `shape` | string | `circle`, `square`, `rounded` |
| `view` | string | `default`, `framed`, `stacked` |
| `align` | string | `left`, `center`, `right` |

### Social Icon Types

```
facebook, twitter, linkedin, instagram, youtube, pinterest, 
google-plus, reddit, tumblr, flickr, dribbble, vimeo, 
soundcloud, spotify, skype, whatsapp, telegram, email, rss
```

### Style Settings

```json
{
  "icon_color": "official",
  "icon_primary_color": "#333333",
  "icon_secondary_color": "#ffffff",
  "icon_size": {"unit": "px", "size": 18},
  "icon_padding": {"unit": "em", "size": 0.5},
  "icon_spacing": {"unit": "px", "size": 5},
  "hover_animation": "grow"
}
```

---

## Rating Widget

### Basic Structure
```json
{
  "id": "rating123",
  "elType": "widget",
  "widgetType": "rating",
  "settings": {
    "rating_scale": "5",
    "rating_value": 4.5,
    "style": "star",
    "title": "Customer Rating"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `rating_scale` | string | `5`, `10` | `5` |
| `rating_value` | number | 0 to scale value | 5 |
| `style` | string | `star`, `heart`, `emoji` | `star` |
| `unmarked_style` | string | `outline`, `solid` | `outline` |
| `title` | string | Title text | "" |
| `align` | string | `left`, `center`, `right` | `center` |

---

## Progress Widget

### Basic Structure
```json
{
  "id": "progress123",
  "elType": "widget",
  "widgetType": "progress",
  "settings": {
    "title": "Skill Level",
    "progress_type": "linear",
    "percent": {"size": 75, "unit": "%"},
    "display_percentage": "show"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `title` | string | Progress title | "" |
| `progress_type` | string | `linear`, `circular` | `linear` |
| `percent` | object | {size, unit} | {size: 50, unit: "%"} |
| `display_percentage` | string | `show`, `hide` | `show` |
| `inner_text` | string | Text inside bar | "" |

### Style Settings

```json
{
  "bar_color": "#007bff",
  "bar_bg_color": "#f0f0f0",
  "title_color": "#333333",
  "typography_typography": "custom",
  "bar_border_radius": {"unit": "px", "size": 2}
}
```

---

## Counter Widget

### Basic Structure
```json
{
  "id": "counter123",
  "elType": "widget",
  "widgetType": "counter",
  "settings": {
    "starting_number": 0,
    "ending_number": 1000,
    "prefix": "",
    "suffix": "+",
    "duration": 2000,
    "thousand_separator": "yes",
    "title": "Happy Customers"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Description | Default |
|-----|------|-------------|---------|
| `starting_number` | number | Start value | 0 |
| `ending_number` | number | End value | 100 |
| `prefix` | string | Text before number | "" |
| `suffix` | string | Text after number | "" |
| `duration` | number | Animation duration (ms) | 2000 |
| `thousand_separator` | string | `yes`, `no` | `yes` |
| `thousand_separator_char` | string | `comma`, `dot`, `space` | `comma` |
| `title` | string | Counter title | "" |

### Style Settings

```json
{
  "title_color": "#333333",
  "number_color": "#007bff",
  "typography_typography": "custom",
  "typography_font_size": {"unit": "px", "size": 48},
  "title_typography_typography": "custom",
  "title_typography_font_size": {"unit": "px", "size": 18}
}
```

---

## Testimonial Widget

### Basic Structure
```json
{
  "id": "testimonial123",
  "elType": "widget",
  "widgetType": "testimonial",
  "settings": {
    "testimonial_content": "Great service!",
    "testimonial_image": {"url": "", "id": "", "alt": ""},
    "testimonial_name": "John Doe",
    "testimonial_job": "CEO, Company"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Description |
|-----|------|-------------|
| `testimonial_content` | string | Testimonial text |
| `testimonial_image` | object | {url, id, alt} |
| `testimonial_name` | string | Person name |
| `testimonial_job` | string | Job title |
| `link` | object | URL configuration |
| `image_position` | string | `aside`, `top` |

---

## Tabs Widget

### Basic Structure
```json
{
  "id": "tabs123",
  "elType": "widget",
  "widgetType": "tabs",
  "settings": {
    "tabs": [
      {
        "_id": "tab1",
        "tab_title": "Tab 1",
        "tab_content": "<p>Content 1</p>"
      }
    ],
    "type": "horizontal",
    "tabs_align_horizontal": "stretch"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `tabs` | array | Repeater items | [{...}, {...}] |
| `type` | string | `horizontal`, `vertical` | `horizontal` |
| `tabs_align_horizontal` | string | ``, `center`, `end`, `stretch` | `` |
| `tabs_align_vertical` | string | ``, `center`, `end`, `stretch` | `` |

### Repeater Item

```json
{
  "_id": "unique_id",
  "tab_title": "Tab Title",
  "tab_content": "<p>HTML content</p>"
}
```

### Style Settings

```json
{
  "navigation_width": {"unit": "%", "size": 30},
  "border_width": {"unit": "px", "size": 1},
  "border_color": "#dddddd",
  "background_color": "#f5f5f5",
  "tab_color": "#666666",
  "tab_active_color": "#333333",
  "tab_typography_typography": "custom",
  "content_color": "#333333",
  "content_typography_typography": "custom"
}
```

---

## Accordion Widget

### Basic Structure
```json
{
  "id": "accordion123",
  "elType": "widget",
  "widgetType": "accordion",
  "settings": {
    "tabs": [
      {
        "_id": "item1",
        "tab_title": "Question 1?",
        "tab_content": "<p>Answer 1</p>"
      }
    ],
    "selected_icon": {"value": "fas fa-plus", "library": "fa-solid"},
    "selected_active_icon": {"value": "fas fa-minus", "library": "fa-solid"},
    "title_html_tag": "div",
    "faq_schema": "yes"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `tabs` | array | Repeater items | [{...}] |
| `selected_icon` | object | Closed state icon | `{"value":"fas fa-plus","library":"fa-solid"}` |
| `selected_active_icon` | object | Open state icon | `{"value":"fas fa-minus","library":"fa-solid"}` |
| `title_html_tag` | string | `h1`-`h6`, `div` | `div` |
| `faq_schema` | string | `yes`, `no` | `no` |
| `icon_align` | string | `left`, `right` | `left` |

---

## Toggle Widget

### Basic Structure
```json
{
  "id": "toggle123",
  "elType": "widget",
  "widgetType": "toggle",
  "settings": {
    "title": "Toggle Title",
    "content": "<p>Toggle content</p>",
    "title_html_tag": "div",
    "icon_align": "left"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options |
|-----|------|---------|
| `title` | string | Toggle title |
| `content` | string (HTML) | Toggle content |
| `title_html_tag` | string | HTML tag |
| `icon_align` | string | `left`, `right` |

---

## Alert Widget

### Basic Structure
```json
{
  "id": "alert123",
  "elType": "widget",
  "widgetType": "alert",
  "settings": {
    "alert_type": "info",
    "alert_title": "Note",
    "alert_description": "This is an alert message.",
    "show_dismiss": "yes"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `alert_type` | string | `info`, `success`, `warning`, `danger` | `info` |
| `alert_title` | string | Alert title | "" |
| `alert_description` | string | Alert content | "" |
| `show_dismiss` | string | `yes`, `no` | `yes` |

---

## HTML Widget

### Basic Structure
```json
{
  "id": "html123",
  "elType": "widget",
  "widgetType": "html",
  "settings": {
    "html": "<div>Custom HTML</div>"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Description |
|-----|------|-------------|
| `html` | string | Raw HTML content |

---

## Google Maps Widget

### Basic Structure
```json
{
  "id": "maps123",
  "elType": "widget",
  "widgetType": "google_maps",
  "settings": {
    "address": "New York, NY",
    "zoom": {"size": 10, "unit": "px"},
    "height": {"size": 300, "unit": "px"}
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Description | Default |
|-----|------|-------------|---------|
| `address` | string | Location address | "" |
| `zoom` | object | {size, unit} | {size: 10} |
| `height` | object | {size, unit} | {size: 300} |
| `prevent_scroll` | string | `yes`, `no` | `no` |
| `view` | string | `roadmap`, `satellite`, `hybrid`, `terrain` | `roadmap` |

---

## Container Element

### Basic Structure
```json
{
  "id": "container123",
  "elType": "container",
  "isInner": false,
  "settings": {
    "flex_direction": "row",
    "flex_wrap": "wrap",
    "justify_content": "flex-start",
    "align_items": "stretch",
    "gap": {"unit": "px", "size": 20},
    "content_width": "boxed",
    "width": {"unit": "%", "size": 100},
    "min_height": {"unit": "px", "size": 0},
    "padding": {
      "unit": "px",
      "top": "20", "right": "20", "bottom": "20", "left": "20",
      "isLinked": true
    },
    "background_background": "classic",
    "background_color": "#ffffff"
  },
  "elements": [
    // Child widgets or containers
  ]
}
```

### Layout Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `flex_direction` | string | `row`, `column`, `row-reverse`, `column-reverse` | `row` |
| `flex_wrap` | string | `nowrap`, `wrap`, `wrap-reverse` | `nowrap` |
| `justify_content` | string | `flex-start`, `center`, `flex-end`, `space-between`, `space-around`, `space-evenly` | `flex-start` |
| `align_items` | string | `flex-start`, `center`, `flex-end`, `stretch`, `baseline` | `stretch` |
| `align_content` | string | `flex-start`, `center`, `flex-end`, `stretch`, `space-between`, `space-around`, `space-evenly` | `stretch` |
| `gap` | object | {unit, size} | {size: 20} |

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `content_width` | string | `boxed`, `full` | `boxed` |
| `width` | object | {unit, size} | {size: 100} |
| `min_height` | object | {unit, size} | {size: 0} |
| `padding` | object | Dimensions object | {} |
| `margin` | object | Dimensions object | {} |

### Responsive Settings

```json
{
  "flex_direction_tablet": "column",
  "flex_direction_mobile": "column",
  "gap_tablet": {"unit": "px", "size": 15},
  "gap_mobile": {"unit": "px", "size": 10},
  "hide_mobile": "hidden",
  "hide_tablet": ""
}
```
