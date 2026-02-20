# Elementor Core - Available Widgets (Validated)

Source of truth in this repo: `elementor-plugins/elementor/includes/widgets/*.php` (`get_name()` methods).

## Static `widgetType` values

- `accordion`
- `alert`
- `audio`
- `button`
- `counter`
- `divider`
- `google_maps`
- `heading`
- `html`
- `icon`
- `icon-box`
- `icon-list`
- `image`
- `image-box`
- `image-carousel`
- `image-gallery`
- `inner-section`
- `menu-anchor`
- `progress`
- `rating`
- `read-more`
- `shortcode`
- `sidebar`
- `social-icons`
- `spacer`
- `star-rating`
- `tabs`
- `testimonial`
- `text-editor`
- `toggle`
- `video`

## Dynamic widget naming

- WordPress widgets are dynamic: `wp-widget-{id_base}`
  - Source: `elementor-plugins/elementor/includes/widgets/wordpress.php`
  - Example: `wp-widget-recent-posts`

## Internal / not for normal template authoring

- `common`
- `common-base`
- `common-optimized`

These exist in source but are internal base/common widget variants.
