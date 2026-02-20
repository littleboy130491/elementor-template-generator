# Example: Planning Doc -> Elementor JSON

## A) Planning Doc (Filled Example)

```md
# Design to Elementor Planning Doc

## 1) Design Summary
- Page type: Landing page hero section
- Visual pattern: Split hero with text left and image right
- Primary sections detected:
  - Hero

## 2) Page Structure
- Section 1: Hero

## 3) Section/Container Blueprint
- Section: Hero
  - Container direction: column
  - Nesting plan:
    - Hero outer container
    - Hero inner row container with 2 child containers
      - Left content container
      - Right media container
  - Width strategy:
    - Outer full width
    - Inner content boxed style
    - Left and right columns at 50/50
  - Spacing strategy (container-first):
    - Vertical padding on outer container
    - Horizontal gap on inner row container
  - Positioning notes:
    - No absolute positioning needed

## 4) Widget Mapping
- Visual element: Hero eyebrow text
  - Widget: `heading`
  - Plugin scope: core
  - Content fields needed: `title`, `header_size`
  - Why this widget: Simple short heading line

- Visual element: Main hero headline
  - Widget: `heading`
  - Plugin scope: core
  - Content fields needed: `title`, `header_size`
  - Why this widget: Semantic headline text

- Visual element: Supporting paragraph
  - Widget: `text-editor`
  - Plugin scope: core
  - Content fields needed: `editor`
  - Why this widget: Rich text paragraph

- Visual element: Primary CTA
  - Widget: `button`
  - Plugin scope: core
  - Content fields needed: `text`, `link`
  - Why this widget: Standard CTA

- Visual element: Hero image
  - Widget: `image`
  - Plugin scope: core
  - Content fields needed: `image`
  - Why this widget: Main visual asset

## 5) Styling Plan
- Backgrounds:
  - Hero outer container uses light background color
- Borders / radius:
  - Hero image has local border radius
- Shadows / overlays:
  - None
- Local exceptions:
  - Image border radius only

## 6) Global vs Local Style Decisions
- Global (theme-level):
  - typography
  - button system
  - global text colors
- Local (element/container-level):
  - hero background color
  - image radius
  - section spacing

## 7) Responsive Behavior
- Breakpoints strategy:
  - Desktop: 2 columns
  - Mobile: stacked columns
- Stack/order changes:
  - Row container becomes column on mobile
- Width changes:
  - Child containers move from 50% to 100% on mobile
- Visibility changes:
  - None

## 8) Open Questions / Assumptions
- Questions for missing design data:
  - Exact heading copy not provided
  - Exact image source not provided
- Assumptions used:
  - Placeholder copy and image URL used
```

## B) Resulting Elementor JSON (From Above Planning Doc)

```json
[
  {
    "id": "sec_hero_01",
    "elType": "container",
    "settings": {
      "content_width": "full",
      "flex_direction": "column",
      "padding": {
        "unit": "px",
        "top": "80",
        "right": "24",
        "bottom": "80",
        "left": "24",
        "isLinked": false
      },
      "background_background": "classic",
      "background_color": "#f6f8fb"
    },
    "elements": [
      {
        "id": "hero_row_01",
        "elType": "container",
        "settings": {
          "content_width": "boxed",
          "flex_direction": "row",
          "flex_wrap": "nowrap",
          "justify_content": "space-between",
          "align_items": "center",
          "gap": {
            "unit": "px",
            "size": 40,
            "sizes": []
          },
          "flex_direction_mobile": "column"
        },
        "elements": [
          {
            "id": "hero_col_l1",
            "elType": "container",
            "settings": {
              "width": {
                "unit": "%",
                "size": 50,
                "sizes": []
              },
              "width_mobile": {
                "unit": "%",
                "size": 100,
                "sizes": []
              },
              "flex_direction": "column",
              "gap": {
                "unit": "px",
                "size": 16,
                "sizes": []
              }
            },
            "elements": [
              {
                "id": "hero_hdg_01",
                "elType": "widget",
                "widgetType": "heading",
                "settings": {
                  "title": "New Collection",
                  "header_size": "h6"
                },
                "elements": []
              },
              {
                "id": "hero_hdg_02",
                "elType": "widget",
                "widgetType": "heading",
                "settings": {
                  "title": "Design Faster With Elementor JSON",
                  "header_size": "h1"
                },
                "elements": []
              },
              {
                "id": "hero_txt_01",
                "elType": "widget",
                "widgetType": "text-editor",
                "settings": {
                  "editor": "<p>Use a planning-doc-first workflow to map design into clean, consistent template JSON.</p>"
                },
                "elements": []
              },
              {
                "id": "hero_btn_01",
                "elType": "widget",
                "widgetType": "button",
                "settings": {
                  "text": "Get Started",
                  "link": {
                    "url": "https://example.com",
                    "is_external": false,
                    "nofollow": false
                  }
                },
                "elements": []
              }
            ]
          },
          {
            "id": "hero_col_r1",
            "elType": "container",
            "settings": {
              "width": {
                "unit": "%",
                "size": 50,
                "sizes": []
              },
              "width_mobile": {
                "unit": "%",
                "size": 100,
                "sizes": []
              },
              "flex_direction": "column"
            },
            "elements": [
              {
                "id": "hero_img_01",
                "elType": "widget",
                "widgetType": "image",
                "settings": {
                  "image": {
                    "url": "https://images.unsplash.com/photo-1521572163474-6864f9cf17ab",
                    "id": 0
                  },
                  "border_radius": {
                    "unit": "px",
                    "top": "20",
                    "right": "20",
                    "bottom": "20",
                    "left": "20",
                    "isLinked": true
                  }
                },
                "elements": []
              }
            ]
          }
        ]
      }
    ]
  }
]
```

## C) Validation Summary

- Scope: Core Elementor
- Widget types: `heading`, `text-editor`, `button`, `image`
- Assumptions:
  - Placeholder copy and image URL
  - Global typography/button system handled outside element-level settings
