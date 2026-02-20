# Elementor Pro - JSON Structure Reference

> **Plugin:** Elementor Pro  
> **Version:** 3.20+

## Table of Contents

1. [Form Widget](#form-widget)
2. [Login Widget](#login-widget)
3. [Nav Menu Widget](#nav-menu-widget)
4. [Mega Menu Widget](#mega-menu-widget)
5. [Search Widget](#search-widget)
6. [Price Table Widget](#price-table-widget)
7. [Price List Widget](#price-list-widget)
8. [Posts Widget](#posts-widget)
9. [Portfolio Widget](#portfolio-widget)
10. [Loop Grid Widget](#loop-grid-widget)
11. [Slides Widget](#slides-widget)
12. [Testimonial Carousel Widget](#testimonial-carousel-widget)
13. [Media Carousel Widget](#media-carousel-widget)
14. [Animated Headline Widget](#animated-headline-widget)
15. [Call to Action Widget](#call-to-action-widget)
16. [Flip Box Widget](#flip-box-widget)
17. [Countdown Widget](#countdown-widget)
18. [Gallery Widget](#gallery-widget)
19. [Lottie Widget](#lottie-widget)
20. [Table of Contents Widget](#table-of-contents-widget)
21. [Share Buttons Widget](#share-buttons-widget)
22. [Theme Builder Widgets](#theme-builder-widgets)
23. [WooCommerce Widgets](#woocommerce-widgets)

---

## Form Widget

### Basic Structure
```json
{
  "id": "form123",
  "elType": "widget",
  "widgetType": "form",
  "settings": {
    "form_name": "Contact Form",
    "form_fields": [...],
    "button_text": "Send",
    "submit_actions": ["email"]
  },
  "elements": []
}
```

### Content Settings

#### Form Fields (Repeater)

```json
{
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
  ]
}
```

#### Field Types

| Type | Description | Additional Settings |
|------|-------------|---------------------|
| `text` | Single line text | `placeholder`, `required` |
| `email` | Email input | `placeholder`, `required` |
| `textarea` | Multi-line text | `placeholder`, `rows`, `required` |
| `url` | URL input | `placeholder` |
| `tel` | Telephone | `placeholder` |
| `number` | Number input | `placeholder` |
| `date` | Date picker | - |
| `time` | Time picker | - |
| `select` | Dropdown | `field_options`, `allow_multiple`, `select_size` |
| `radio` | Radio buttons | `field_options`, `inline_list` |
| `checkbox` | Checkboxes | `field_options`, `inline_list` |
| `acceptance` | Acceptance checkbox | - |
| `upload` | File upload | - |
| `password` | Password field | `placeholder` |
| `html` | HTML content | `field_html` |
| `hidden` | Hidden field | `field_value` |
| `recaptcha` | reCAPTCHA v2 | `recaptcha_size`, `recaptcha_style` |
| `recaptcha_v3` | reCAPTCHA v3 | `recaptcha_badge` |

#### Field Options Format

```json
{
  "field_options": "Option 1\nOption 2\nOption 3|value3"
}
```

### Form Settings

```json
{
  "form_name": "Contact Form",
  "input_size": "md",
  "show_labels": "true",
  "mark_required": "",
  "label_position": "above"
}
```

### Button Settings

```json
{
  "button_text": "Send Message",
  "button_size": "md",
  "button_width": "100",
  "selected_button_icon": {
    "value": "",
    "library": ""
  },
  "button_icon_align": "row",
  "button_icon_indent": {
    "unit": "px",
    "size": 8
  },
  "button_css_id": ""
}
```

### Submit Actions

```json
{
  "submit_actions": ["email", "mailchimp", "webhook"]
}
```

**Available Actions:**
- `email` - Send email
- `mailchimp` - Mailchimp integration
- `mailerlite` - MailerLite integration
- `activecampaign` - ActiveCampaign integration
- `getresponse` - GetResponse integration
- `convertkit` - ConvertKit integration
- `drip` - Drip integration
- `slack` - Slack notification
- `discord` - Discord webhook
- `webhook` - Custom webhook

### Email Action Settings

```json
{
  "email_to": "admin@example.com",
  "email_subject": "New Contact Form Submission",
  "email_from": "noreply@example.com",
  "email_name": "Contact Form",
  "email_reply_to": "[field id=\"email\"]",
  "email_cc": "",
  "email_bcc": "",
  "form_metadata": ["date", "time", "page_url", "user_agent", "remote_ip"]
}
```

### Step Settings (Multi-step)

```json
{
  "step_type": "number_text",
  "step_icon_shape": "circle",
  "step_next_label": "Next",
  "step_previous_label": "Previous",
  "display_percentage": ""
}
```

**Step Types:** `none`, `text`, `icon`, `number`, `progress_bar`, `number_text`, `icon_text`

### Validation Settings

```json
{
  "form_validation": "",
  "custom_messages": "",
  "success_message": "Thank you! Your submission has been received!",
  "error_message": "Oops! Something went wrong.",
  "required_message": "This field is required.",
  "invalid_message": "There's something wrong. Please check your entries.",
  "success_redirect": "",
  "redirect_after": "3"
}
```

### Form Styling

```json
{
  "form_columns_spacing": {
    "unit": "px",
    "size": 20
  },
  "form_row_spacing": {
    "unit": "px",
    "size": 20
  },
  "label_spacing": {
    "unit": "px",
    "size": 0
  },
  "label_color": "#333333",
  "label_typography_typography": "custom",
  "field_color": "#666666",
  "field_typography_typography": "custom",
  "field_background_color": "#ffffff",
  "field_border_color": "#dddddd",
  "field_border_width": {
    "unit": "px",
    "size": 1
  },
  "field_border_radius": {
    "unit": "px",
    "size": 4
  },
  "field_padding": {
    "unit": "px",
    "top": "10",
    "right": "15",
    "bottom": "10",
    "left": "15"
  }
}
```

---

## Login Widget

### Basic Structure
```json
{
  "id": "login123",
  "elType": "widget",
  "widgetType": "login",
  "settings": {
    "redirect_after_login": "",
    "redirect_url": {"url": ""},
    "show_lost_password": "yes",
    "show_remember_me": "yes",
    "show_register": "",
    "register_url": {"url": ""}
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Description |
|-----|------|-------------|
| `redirect_after_login` | string | `yes`, `no` |
| `redirect_url` | object | URL to redirect after login |
| `show_lost_password` | string | Show "Lost Password" link |
| `show_remember_me` | string | Show "Remember Me" checkbox |
| `show_register` | string | Show register link |
| `register_url` | object | Custom register URL |
| `labels_switcher` | string | Show/hide labels |
| `placeholder_switcher` | string | Show placeholders |

### Labels

```json
{
  "user_label": "Username or Email",
  "user_placeholder": "Username or Email",
  "password_label": "Password",
  "password_placeholder": "Password",
  "lost_password_link_text": "Lost your password?",
  "remember_me_text": "Remember Me",
  "login_button_text": "Log In"
}
```

---

## Nav Menu Widget

### Basic Structure
```json
{
  "id": "nav123",
  "elType": "widget",
  "widgetType": "nav-menu",
  "settings": {
    "menu": "main-menu",
    "layout": "horizontal",
    "align_items": "center"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `menu` | string | Menu slug/ID | "" |
| `layout` | string | `horizontal`, `vertical`, `dropdown` | `horizontal` |
| `align_items` | string | `flex-start`, `center`, `flex-end`, `space-between` | `center` |
| `pointer` | string | `none`, `underline`, `overline`, `double-line`, `framed`, `background` | `underline` |
| `animation` | string | `fade`, `grow`, `shrink`, `sink`, `float`, `skew` | `fade` |
| `indicator` | string | `none`, `classic`, `chevron` | `none` |
| `submenu_icon` | object | {value, library} | Chevron icon |

### Mobile Menu Settings

```json
{
  "toggle": "burger",
  "toggle_align": "center",
  "full_width": "yes",
  "text_align": "left",
  "toggle_size": {
    "unit": "px",
    "size": 24
  },
  "toggle_border_width": {
    "unit": "px",
    "size": 1
  }
}
```

### Styling

```json
{
  "typography_typography": "custom",
  "menu_typography_font_size": {"unit": "px", "size": 16},
  "color_menu_item": "#333333",
  "color_menu_item_hover": "#007bff",
  "color_menu_item_active": "#007bff",
  "pointer_color": "#007bff",
  "background_color_submenu": "#ffffff",
  "color_submenu_item": "#333333",
  "color_submenu_item_hover": "#007bff"
}
```

---

## Mega Menu Widget

### Basic Structure
```json
{
  "id": "mega123",
  "elType": "widget",
  "widgetType": "mega-menu",
  "settings": {
    "menu": "main-menu",
    "layout": "horizontal",
    "enable_mega_menu": "yes"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Description |
|-----|------|-------------|
| `menu` | string | Menu to use |
| `layout` | string | `horizontal`, `vertical` |
| `enable_mega_menu` | string | Enable mega menu functionality |
| `mega_menu_trigger` | string | `hover`, `click` |
| `mega_menu_width` | string | `content`, `full`, `custom` |
| `mega_menu_custom_width` | object | {size, unit} |

### Styling (Similar to Nav Menu)

---

## Search Widget

### Basic Structure
```json
{
  "id": "search123",
  "elType": "widget",
  "widgetType": "search",
  "settings": {
    "skin": "classic",
    "placeholder": "Search...",
    "search_button_text": ""
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options | Default |
|-----|------|---------|---------|
| `skin` | string | `classic`, `minimal`, `full_screen` | `classic` |
| `placeholder` | string | Placeholder text | "Search..." |
| `search_button_text` | string | Button text | "" |
| `icon_skin` | string | `classic`, `minimal` | `classic` |
| `button_skin` | string | `icon`, `text` | `icon` |

### Full Screen Settings

```json
{
  "search_container_width": {
    "unit": "%",
    "size": 60
  },
  "placeholder_color": "#ffffff",
  "text_color": "#ffffff",
  "background_color": "#000000",
  "overlay_background_color": "rgba(0,0,0,0.95)"
}
```

---

## Price Table Widget

### Basic Structure
```json
{
  "id": "price123",
  "elType": "widget",
  "widgetType": "price-table",
  "settings": {
    "heading": "Basic Plan",
    "sub_heading": "For individuals",
    "price": "29",
    "currency_symbol": "$",
    "period": "/month",
    "features_list": [...],
    "button_text": "Get Started"
  },
  "elements": []
}
```

### Content Settings

#### Header
```json
{
  "heading": "Basic Plan",
  "sub_heading": "For individuals",
  "heading_tag": "h3"
}
```

#### Pricing
```json
{
  "price": "29",
  "sale_price": "19",
  "currency_symbol": "$",
  "currency_position": "before",
  "period": "/month",
  "fractional_part": "99"
}
```

#### Features (Repeater)
```json
{
  "features_list": [
    {
      "_id": "feature1",
      "item_text": "Feature 1",
      "item_icon": {
        "value": "fas fa-check",
        "library": "fa-solid"
      }
    }
  ]
}
```

#### Footer
```json
{
  "button_text": "Get Started",
  "link": {"url": "#", "is_external": false, "nofollow": false},
  "footer_additional_info": "30-day money back guarantee"
}
```

#### Ribbon
```json
{
  "show_ribbon": "yes",
  "ribbon_title": "Popular",
  "ribbon_horizontal_position": "right"
}
```

### Styling

```json
{
  "header_background_color": "#007bff",
  "header_color": "#ffffff",
  "pricing_color": "#333333",
  "features_color": "#666666",
  "button_background_color": "#007bff",
  "button_color": "#ffffff",
  "button_hover_background_color": "#0056b3"
}
```

---

## Price List Widget

### Basic Structure
```json
{
  "id": "pricelist123",
  "elType": "widget",
  "widgetType": "price-list",
  "settings": {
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

## Posts Widget

### Basic Structure
```json
{
  "id": "posts123",
  "elType": "widget",
  "widgetType": "posts",
  "settings": {
    "post_type": "post",
    "posts_per_page": 6,
    "layout": "grid"
  },
  "elements": []
}
```

### Content Settings

#### Query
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
  "offset": 0,
  "ignore_sticky_posts": "yes"
}
```

#### Layout
```json
{
  "layout": "grid",
  "columns": 3,
  "masonry": "no",
  "pagination_type": "",
  "row_gap": {
    "unit": "px",
    "size": 35
  }
}
```

**Layouts:** `cards`, `grid`, `full_content`

#### Skin
```json
{
  "skin": "classic",
  "classic_columns": 3,
  "classic_thumbnail_size": "medium",
  "classic_item_ratio": {
    "width": 4,
    "height": 3
  }
}
```

#### Content
```json
{
  "show_title": "yes",
  "title_tag": "h3",
  "show_excerpt": "yes",
  "excerpt_length": 25,
  "show_read_more": "yes",
  "read_more_text": "Read More",
  "show_image": "yes",
  "image_position": "top",
  "show_meta": "yes",
  "meta_data": ["author", "date", "comments"]
}
```

---

## Portfolio Widget

### Basic Structure
```json
{
  "id": "portfolio123",
  "elType": "widget",
  "widgetType": "portfolio",
  "settings": {
    "post_type": "portfolio",
    "posts_per_page": 9,
    "columns": 3
  },
  "elements": []
}
```

### Content Settings

```json
{
  "post_type": "portfolio",
  "posts_per_page": 9,
  "columns": 3,
  "item_ratio": {
    "width": 4,
    "height": 3
  },
  "show_title": "yes",
  "show_category": "yes",
  "orderby": "date",
  "order": "desc"
}
```

---

## Loop Grid Widget

### Basic Structure
```json
{
  "id": "loop123",
  "elType": "widget",
  "widgetType": "loop-grid",
  "settings": {
    "template_id": "123",
    "posts_per_page": 6,
    "columns": 3
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Description |
|-----|------|-------------|
| `template_id` | string | Loop item template ID |
| `posts_per_page` | number | Number of posts |
| `columns` | number | Grid columns (1-6) |
| `orderby` | string | Sort orderby |
| `order` | string | `asc`, `desc` |
| `pagination_type` | string | `numbers`, `prev_next`, `numbers+prev_next`, `load_more`, `infinite` |

---

## Slides Widget

### Basic Structure
```json
{
  "id": "slides123",
  "elType": "widget",
  "widgetType": "slides",
  "settings": {
    "slides": [...],
    "autoplay": "yes",
    "infinite": "yes"
  },
  "elements": []
}
```

### Content Settings (Repeater)

```json
{
  "slides": [
    {
      "_id": "slide1",
      "heading": "Slide Title",
      "description": "Slide description",
      "button_text": "Learn More",
      "link": {"url": ""},
      "background_image": {"url": "", "id": "", "alt": ""},
      "background_color": "#000000",
      "background_overlay": "rgba(0,0,0,0.5)"
    }
  ]
}
```

### Slider Settings

```json
{
  "autoplay": "yes",
  "autoplay_speed": 5000,
  "pause_on_hover": "yes",
  "infinite": "yes",
  "transition": "slide",
  "transition_speed": 500,
  "navigation": "both",
  "ken_burns": "",
  "ken_burns_zoom_direction": "in"
}
```

---

## Testimonial Carousel Widget

### Basic Structure
```json
{
  "id": "testimonial123",
  "elType": "widget",
  "widgetType": "testimonial-carousel",
  "settings": {
    "testimonials": [...],
    "skin": "default"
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
      "name": "John Doe",
      "title": "CEO",
      "image": {"url": "", "id": "", "alt": ""}
    }
  ]
}
```

### Slider Settings

```json
{
  "skin": "default",
  "slides_per_view": 1,
  "slides_to_scroll": 1,
  "autoplay": "yes",
  "autoplay_speed": 5000,
  "infinite": "yes",
  "navigation": "both"
}
```

---

## Media Carousel Widget

### Basic Structure
```json
{
  "id": "mediacar123",
  "elType": "widget",
  "widgetType": "media-carousel",
  "settings": {
    "carousel": [...],
    "skin": "default"
  },
  "elements": []
}
```

### Content Settings (Repeater)

```json
{
  "carousel": [
    {
      "_id": "media1",
      "type": "image",
      "image": {"url": "", "id": "", "alt": ""},
      "thumbnail": {"url": "", "id": "", "alt": ""},
      "video": {"url": ""}
    }
  ]
}
```

**Types:** `image`, `video`

---

## Animated Headline Widget

### Basic Structure
```json
{
  "id": "headline123",
  "elType": "widget",
  "widgetType": "animated-headline",
  "settings": {
    "before_text": "We are",
    "animated_text": "Creative, Innovative, Professional",
    "after_text": "Team",
    "headline_style": "rotate",
    "animation_type": "rotate-1"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Description |
|-----|------|-------------|
| `before_text` | string | Text before animated part |
| `animated_text` | string | Comma-separated rotating text |
| `after_text` | string | Text after animated part |
| `headline_style` | string | `rotate`, `highlight` |
| `animation_type` | string | `rotate-1`, `rotate-2`, `rotate-3`, `typing`, `swirl`, `blinds`, `clip`, `drop-in`, `wave`, `slide` |
| `highlight_animation` | string | `circle`, `curly`, `underline`, `double`, `zigzag` |
| `rotating_text` | array | Repeater of text items |

---

## Call to Action Widget

### Basic Structure
```json
{
  "id": "cta123",
  "elType": "widget",
  "widgetType": "call-to-action",
  "settings": {
    "title": "Ready to get started?",
    "description": "Join thousands of satisfied customers.",
    "button": "Sign Up Now",
    "link": {"url": ""},
    "skin": "classic"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Description |
|-----|------|-------------|
| `title` | string | CTA title |
| `description` | string | Description text |
| `button` | string | Button text |
| `link` | object | Button URL |
| `skin` | string | `classic`, `cover`, `full-bleed` |
| `layout` | string | `row`, `column` |
| `image` | object | Background image |
| `bg_overlay` | object | Background overlay color |

---

## Flip Box Widget

### Basic Structure
```json
{
  "id": "flipbox123",
  "elType": "widget",
  "widgetType": "flip-box",
  "settings": {
    "front_title": "Front Title",
    "front_description": "Front description",
    "back_title": "Back Title",
    "back_description": "Back description",
    "flip_effect": "flip"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Description |
|-----|------|-------------|
| `front_icon` | object | Front side icon |
| `front_icon_view` | string | `default`, `stacked`, `framed` |
| `front_icon_shape` | string | `circle`, `square` |
| `front_title` | string | Front title |
| `front_title_tag` | string | HTML tag |
| `front_description` | string | Front description |
| `back_icon` | object | Back side icon |
| `back_title` | string | Back title |
| `back_description` | string | Back description |
| `back_button_text` | string | Button text |
| `back_button_link` | object | Button URL |

### Flip Settings

```json
{
  "flip_effect": "flip",
  "flip_direction": "left",
  "height": {
    "unit": "px",
    "size": 300
  }
}
```

**Effects:** `flip`, `slide`, `push`, `zoom-in`, `zoom-out`, `fade`

---

## Countdown Widget

### Basic Structure
```json
{
  "id": "countdown123",
  "elType": "widget",
  "widgetType": "countdown",
  "settings": {
    "due_date": "2024-12-31 23:59",
    "label_display": "block",
    "show_days": "yes"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Description |
|-----|------|-------------|
| `due_date` | string | Target date (YYYY-MM-DD HH:MM) |
| `show_days` | string | Show days counter |
| `show_hours` | string | Show hours counter |
| `show_minutes` | string | Show minutes counter |
| `show_seconds` | string | Show seconds counter |
| `label_display` | string | `block`, `inline` |
| `days_label` | string | Custom days label |
| `hours_label` | string | Custom hours label |
| `minutes_label` | string | Custom minutes label |
| `seconds_label` | string | Custom seconds label |
| `expire_actions` | array | Actions when timer expires |

---

## Gallery Widget

### Basic Structure
```json
{
  "id": "gallery123",
  "elType": "widget",
  "widgetType": "gallery",
  "settings": {
    "gallery": [...],
    "gallery_type": "grid",
    "columns": 4
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options |
|-----|------|---------|
| `gallery` | array | Array of image objects |
| `gallery_type` | string | `grid`, `masonry`, `justified` |
| `columns` | number | 1-12 |
| `ideal_row_height` | object | For justified layout |
| `gap` | object | Spacing between items |
| `link_to` | string | `file`, `none`, `custom` |
| `lazyload` | string | Enable lazy loading |

### Overlay Settings

```json
{
  "overlay_background": "rgba(0,0,0,0.5)",
  "overlay_title": "yes",
  "overlay_description": "yes",
  "content_alignment": "center"
}
```

---

## Lottie Widget

### Basic Structure
```json
{
  "id": "lottie123",
  "elType": "widget",
  "widgetType": "lottie",
  "settings": {
    "source_json": {"url": "", "id": ""},
    "source_external_url": "https://...",
    "autoplay": "yes"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Description |
|-----|------|-------------|
| `source_json` | object | Uploaded JSON file |
| `source_external_url` | string | External Lottie URL |
| `autoplay` | string | Auto-start animation |
| `loop` | string | Loop animation |
| `speed` | object | Animation speed |
| `reverse` | string | Reverse animation |
| `link_to` | string | `none`, `custom` |
| `link` | object | URL to link |

---

## Table of Contents Widget

### Basic Structure
```json
{
  "id": "toc123",
  "elType": "widget",
  "widgetType": "table-of-contents",
  "settings": {
    "title": "Table of Contents",
    "headings_by_tags": ["h2", "h3"],
    "marker_view": "bullets"
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options |
|-----|------|---------|
| `title` | string | Widget title |
| `headings_by_tags` | array | Which heading tags to include |
| `marker_view` | string | `bullets`, `numbers`, `icon` |
| `exclude_headings` | string | CSS selectors to exclude |
| `hierarchical_view` | string | `yes`, `no` |
| `collapse_box` | string | `yes`, `no` |
| `minimize_box` | string | Auto-minimize |

---

## Share Buttons Widget

### Basic Structure
```json
{
  "id": "share123",
  "elType": "widget",
  "widgetType": "share-buttons",
  "settings": {
    "share_url": {"url": ""},
    "share_title": "",
    "skin": "gradient",
    "socials": ["facebook", "twitter", "linkedin"]
  },
  "elements": []
}
```

### Content Settings

| Key | Type | Options |
|-----|------|---------|
| `share_url` | object | Custom share URL (empty = current page) |
| `share_title` | string | Custom share title |
| `socials` | array | Enabled social networks |
| `skin` | string | `gradient`, `minimal`, `framed`, `box` |
| `shape` | string | `circle`, `square`, `rounded` |
| `view` | string | `icon`, `icon-text`, `text` |

### Available Social Networks

```
facebook, twitter, linkedin, pinterest, reddit, vk, odnoklassniki, 
tumblr, delicious, digg, skype, stumbleupon, mix, telegram, 
pocket, xing, whatsapp, email, print
```

---

## Theme Builder Widgets

### Post Title Widget
```json
{
  "id": "posttitle123",
  "elType": "widget",
  "widgetType": "post-title",
  "settings": {
    "title": "",
    "header_size": "h1",
    "link": {"url": ""}
  },
  "elements": []
}
```

### Post Content Widget
```json
{
  "id": "postcontent123",
  "elType": "widget",
  "widgetType": "post-content",
  "settings": {},
  "elements": []
}
```

### Post Excerpt Widget
```json
{
  "id": "excerpt123",
  "elType": "widget",
  "widgetType": "post-excerpt",
  "settings": {
    "excerpt_length": 25
  },
  "elements": []
}
```

### Post Featured Image Widget
```json
{
  "id": "featuredimg123",
  "elType": "widget",
  "widgetType": "post-featured-image",
  "settings": {
    "image_size": "large",
    "align": "center"
  },
  "elements": []
}
```

### Site Logo Widget
```json
{
  "id": "logo123",
  "elType": "widget",
  "widgetType": "site-logo",
  "settings": {
    "align": "center",
    "width": {"unit": "%", "size": 100}
  },
  "elements": []
}
```

### Site Title Widget
```json
{
  "id": "sitetitle123",
  "elType": "widget",
  "widgetType": "site-title",
  "settings": {
    "header_size": "h1",
    "link": {"url": ""}
  },
  "elements": []
}
```

### Breadcrumbs Widget
```json
{
  "id": "breadcrumbs123",
  "elType": "widget",
  "widgetType": "breadcrumbs",
  "settings": {
    "home_text": "Home",
    "separator": "›"
  },
  "elements": []
}
```

---

## WooCommerce Widgets

### Product Title Widget
```json
{
  "id": "producttitle123",
  "elType": "widget",
  "widgetType": "product-title",
  "settings": {
    "header_size": "h1",
    "link": {"url": ""}
  },
  "elements": []
}
```

### Product Price Widget
```json
{
  "id": "productprice123",
  "elType": "widget",
  "widgetType": "product-price",
  "settings": {
    "sale_badge_display": "",
    "sale_badge_text": "Sale!"
  },
  "elements": []
}
```

### Product Add to Cart Widget
```json
{
  "id": "addtocart123",
  "elType": "widget",
  "widgetType": "product-add-to-cart",
  "settings": {
    "show_quantity": "yes",
    "quantity_position": "before"
  },
  "elements": []
}
```

### Product Images Widget
```json
{
  "id": "productimages123",
  "elType": "widget",
  "widgetType": "product-images",
  "settings": {
    "sale_badge": "yes",
    "sale_badge_text": "Sale!"
  },
  "elements": []
}
```

### Products Widget (Archive)
```json
{
  "id": "products123",
  "elType": "widget",
  "widgetType": "products",
  "settings": {
    "columns": 4,
    "rows": 4,
    "paginate": "yes",
    "allow_order": "yes",
    "show_result_count": "yes"
  },
  "elements": []
}
```

### Cart Widget
```json
{
  "id": "cart123",
  "elType": "widget",
  "widgetType": "cart",
  "settings": {
    "shipping_calculator": "yes",
    "coupon_form": "yes"
  },
  "elements": []
}
```

### Checkout Widget
```json
{
  "id": "checkout123",
  "elType": "widget",
  "widgetType": "checkout",
  "settings": {
    "form_login_message": "",
    "form_coupon_message": ""
  },
  "elements": []
}
```
