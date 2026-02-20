# Elementor Core - Available Widgets

> **Plugin:** Elementor (Core/Free)  
> **Version:** 3.20+  
> **Total Widgets:** 35

## Widget Categories

### Basic Widgets

| Widget Type | Name | Description |
|-------------|------|-------------|
| `heading` | Heading | Title/heading element with HTML tag options |
| `text-editor` | Text Editor | Rich text content editor (WYSIWYG) |
| `button` | Button | Clickable button with icon support |
| `image` | Image | Image display with caption and lightbox |
| `video` | Video | Embedded video (YouTube, Vimeo, Dailymotion) |
| `divider` | Divider | Horizontal separator line |
| `spacer` | Spacer | Empty space element |
| `google_maps` | Google Maps | Google Maps embed |
| `html` | HTML | Custom HTML code |
| `shortcode` | Shortcode | WordPress shortcode insertion |

### General Widgets

| Widget Type | Name | Description |
|-------------|------|-------------|
| `icon` | Icon | Single icon display |
| `icon-box` | Icon Box | Icon with title and description |
| `icon-list` | Icon List | List items with icons |
| `image-box` | Image Box | Image with title and description |
| `image-carousel` | Image Carousel | Image slider/carousel |
| `image-gallery` | Image Gallery | Grid gallery display |
| `social-icons` | Social Icons | Social media icon links |
| `star-rating` | Star Rating | Star rating display |
| `rating` | Rating | Rating widget |
| `progress` | Progress Bar | Animated progress bar |
| `counter` | Counter | Animated number counter |
| `testimonial` | Testimonial | Customer testimonial block |

### Layout Widgets

| Widget Type | Name | Description |
|-------------|------|-------------|
| `tabs` | Tabs | Tabbed content (horizontal/vertical) |
| `accordion` | Accordion | Collapsible content panels |
| `toggle` | Toggle | Single toggle/collapsible panel |
| `alert` | Alert | Alert/notification message box |
| `menu-anchor` | Menu Anchor | Page anchor for smooth scrolling |
| `sidebar` | Sidebar | WordPress widget area |

### Media Widgets

| Widget Type | Name | Description |
|-------------|------|-------------|
| `audio` | Audio | Audio player |
| `video` | Video | Video embed |
| `image` | Image | Image with advanced options |

### WordPress Widgets

| Widget Type | Name | Description |
|-------------|------|-------------|
| `wordpress` | WordPress Widget | WordPress widget placeholder |
| `sidebar` | Sidebar | WordPress sidebar/widget area |

### Structural Elements

| Element Type | Name | Description |
|--------------|------|-------------|
| `section` | Section | Legacy layout container |
| `column` | Column | Legacy column container |
| `container` | Container | Modern flexbox container |
| `inner-section` | Inner Section | Nested section element |

## Widget Type Quick Reference

```
Basic:
  heading, text-editor, button, image, video, divider, spacer,
  google_maps, html, shortcode

General:
  icon, icon-box, icon-list, image-box, image-carousel, image-gallery,
  social-icons, star-rating, rating, progress, counter, testimonial

Layout:
  tabs, accordion, toggle, alert, menu-anchor, sidebar

Media:
  audio, video, image

Structural:
  section, column, container, inner-section
```

## Element Type vs Widget Type

| elType | Has widgetType? | Purpose |
|--------|-----------------|---------|
| `widget` | Yes | Content widgets (heading, button, etc.) |
| `container` | No | Modern flexbox layout container |
| `section` | No | Legacy layout container |
| `column` | No | Legacy column within section |

## Deprecated Widgets

| Widget | Status | Replacement |
|--------|--------|-------------|
| `star-rating` | Deprecated | `rating` |
| `tabs` (legacy) | Deprecated | `nested-tabs` (Pro) |
| `accordion` (legacy) | Deprecated | `nested-accordion` (Pro) |

## Notes

- All widget types are lowercase with hyphens
- Widgets are registered in `/includes/widgets/` directory
- Each widget extends `Widget_Base` class
- Core widgets do not require Elementor Pro
