---
name: Heritage & Hearth
colors:
  surface: '#fef9f0'
  surface-dim: '#ded9d1'
  surface-bright: '#fef9f0'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f8f3ea'
  surface-container: '#f2ede4'
  surface-container-high: '#ece8df'
  surface-container-highest: '#e7e2d9'
  on-surface: '#1d1c16'
  on-surface-variant: '#444748'
  inverse-surface: '#32302a'
  inverse-on-surface: '#f5f0e7'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#181919'
  on-primary: '#ffffff'
  primary-container: '#2d2d2d'
  on-primary-container: '#959494'
  inverse-primary: '#c8c6c6'
  secondary: '#615e57'
  on-secondary: '#ffffff'
  secondary-container: '#e7e2d9'
  on-secondary-container: '#67645d'
  tertiary: '#2d1000'
  on-tertiary: '#ffffff'
  tertiary-container: '#4d2000'
  on-tertiary-container: '#d47f49'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e4e2e1'
  primary-fixed-dim: '#c8c6c6'
  on-primary-fixed: '#1b1c1c'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#e7e2d9'
  secondary-fixed-dim: '#cbc6bd'
  on-secondary-fixed: '#1d1b16'
  on-secondary-fixed-variant: '#494640'
  tertiary-fixed: '#ffdbc9'
  tertiary-fixed-dim: '#ffb68c'
  on-tertiary-fixed: '#321200'
  on-tertiary-fixed-variant: '#753401'
  background: '#fef9f0'
  on-background: '#1d1c16'
  surface-variant: '#e7e2d9'
typography:
  display-lg:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Noto Serif
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Work Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Work Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: Work Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  section-padding: 80px
---

## Brand & Style

The brand personality is grounded, artisanal, and deeply hospitable. It aims to evoke the feeling of a quiet, high-end bistro where time slows down. The target audience values provenance, craftsmanship, and a sensory dining experience. 

The design style is **Minimalist with Tactile accents**. It leverages heavy whitespace and a restricted color palette to allow high-quality food photography to serve as the primary visual driver. Subtle, fine-lined border details provide a sense of architectural structure, while the warmth of the background ensures the interface never feels clinical or cold.

## Colors

The palette is anchored by **Elegant Charcoal (#2D2D2D)**, used for primary typography and structural elements to provide a sense of permanence and authority. The primary background surface is **Warm Cream (#FFF9F0)**, which reduces eye strain and mimics the texture of high-quality menu cardstock.

**Deep Terracotta (#8B4513)** serves as the signature accent, used sparingly for call-to-actions, notifications, or active states to provide a warm, earthy contrast. A secondary neutral, **Oatmeal (#F4EFE6)**, is utilized for subtle background shifts in section blocks or decorative borders.

## Typography

The typography pairing creates a balance between tradition and clarity. **Noto Serif** is used for all headlines; its refined serifs communicate classic culinary expertise and trustworthiness. For display sizes, a tighter letter-spacing is applied to enhance the editorial feel.

**Work Sans** is selected for body text and functional labels. Its clean, modern proportions ensure maximum readability for menu descriptions and reservation details. The `label-caps` style is used for small metadata and section overlines to add a touch of modern sophistication through increased letter-spacing.

## Layout & Spacing

This design system utilizes a **Fixed Grid** model centered on the screen. The content area is constrained to a maximum width of 1200px to maintain line-length readability for menus and articles. 

The spacing rhythm is generous, following an 8px base unit. Large `section-padding` is intentionally used to create "breathing room" between different courses of information. Visual elements are often offset or utilize asymmetrical margins to mimic the layout of a premium physical magazine or high-end printed menu.

## Elevation & Depth

To maintain a premium, tactile feel, this design system avoids heavy drop shadows. Depth is instead communicated through **Low-contrast outlines** and **Tonal layers**. 

Most interactive elements sit flat on the cream surface, defined by a 1px border in a slightly darker cream or light charcoal. When an element must "lift" (such as a modal or a floating reservation bar), a very soft, highly-diffused ambient shadow is used (#2D2D2D at 5% opacity) to suggest a paper-like layer rather than a digital window.

## Shapes

The shape language is primarily **Soft (Level 1)**. This slight rounding (4px-8px) takes the "edge" off the charcoal elements, making the interface feel approachable and handcrafted rather than sharp and industrial. 

Buttons and input fields use a consistent 4px radius. High-quality photography may occasionally use a larger 12px radius or remain sharp-edged to emphasize a clean, editorial look. Structural dividers should be thin (1px) and often terminated before the container edge to add a sense of lightness.

## Components

**Buttons:** Primary buttons use a solid Charcoal background with Cream text. Secondary buttons use a 1px Charcoal outline. All buttons utilize the `label-caps` typography style for a formal appearance.

**Input Fields:** Minimalist design with only a bottom border or a very faint 1px Cream-darker outline. Labels should always be visible above the field in `label-caps`.

**Cards:** Used for menu items or blog posts. Cards should have no background fill or shadows; they are defined by generous whitespace and a subtle 1px divider between items.

**Chips:** Used for dietary tags (e.g., Vegan, Gluten-Free). These use the Terracotta accent color as a faint background tint with a dark terracotta text color.

**Menu List:** A specialized component featuring the Noto Serif headline for the dish name, a Work Sans description, and a right-aligned price. Use a dotted leader line to connect the name to the price for a classic bistro aesthetic.

**Photography Containers:** Images should always feature a "soft-load" fade-in effect. For premium storytelling, images may occasionally have a 1px inset border to frame the photography.