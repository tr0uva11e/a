---
name: Bao Zhen Brand Identity
colors:
  surface: '#fdf9f4'
  surface-dim: '#ddd9d5'
  surface-bright: '#fdf9f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3ee'
  surface-container: '#f1ede8'
  surface-container-high: '#ebe8e3'
  surface-container-highest: '#e6e2dd'
  on-surface: '#1c1c19'
  on-surface-variant: '#504441'
  inverse-surface: '#31302d'
  inverse-on-surface: '#f4f0eb'
  outline: '#827470'
  outline-variant: '#d4c3be'
  surface-tint: '#77574d'
  primary: '#442a22'
  on-primary: '#ffffff'
  primary-container: '#5d4037'
  on-primary-container: '#d4ada1'
  inverse-primary: '#e7bdb1'
  secondary: '#885213'
  on-secondary: '#ffffff'
  secondary-container: '#fdb56e'
  on-secondary-container: '#774403'
  tertiary: '#2e3300'
  on-tertiary: '#ffffff'
  tertiary-container: '#434b00'
  on-tertiary-container: '#b0bd4f'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbd0'
  primary-fixed-dim: '#e7bdb1'
  on-primary-fixed: '#2c160e'
  on-primary-fixed-variant: '#5d4037'
  secondary-fixed: '#ffdcbf'
  secondary-fixed-dim: '#ffb872'
  on-secondary-fixed: '#2d1600'
  on-secondary-fixed-variant: '#6a3b00'
  tertiary-fixed: '#ddeb77'
  tertiary-fixed-dim: '#c1cf5f'
  on-tertiary-fixed: '#1a1e00'
  on-tertiary-fixed-variant: '#434b00'
  background: '#fdf9f4'
  on-background: '#1c1c19'
  surface-variant: '#e6e2dd'
typography:
  headline-xl:
    fontFamily: Epilogue
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Epilogue
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Epilogue
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: beVietnamPro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: beVietnamPro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-lg:
    fontFamily: beVietnamPro
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: beVietnamPro
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.2'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-sm: 16px
  margin-md: 32px
  margin-lg: 64px
---

## Brand & Style
This design system is built to evoke the sensory experience of a slow morning: the aroma of fresh coffee, the grain of a wooden table, and the warmth of sunlight through a window. The brand personality is grounded, hospitable, and vibrantly natural. 

The aesthetic leverages **Minimalism** with **Tactile** influences. It avoids clinical coldness by utilizing organic color transitions and soft UI edges. High-quality whitespace is treated as a premium "ingredient," allowing food photography and core information to breathe. The goal is to create a digital extension of the physical cafe—a space that feels curated yet deeply unpretentious.

## Colors
The palette is rooted in the "Bao Zhen" earthiness. The primary color is a **Deep Oak**, used for core branding and high-hierarchy text. The secondary **Honey Gold** provides the "vibrant" spark needed to guide users toward actions like ordering or booking.

- **Primary (Deep Oak):** Grounding and sophisticated; used for headings and primary buttons.
- **Secondary (Honey Gold):** Warmth and energy; used for accents, highlights, and active states.
- **Tertiary (Sage Leaf):** A natural green to emphasize freshness and healthy menu options.
- **Neutral (Creamy Linen):** The primary background color, providing a softer, more inviting canvas than pure white.

## Typography
The typography pairing balances contemporary editorial style with approachable readability. 

**Epilogue** is used for headlines to provide a distinctive, slightly geometric character that feels both modern and artisanal. **beVietnamPro** is used for all functional and body text; its friendly, open counters ensure that menu descriptions and logistics remain legible and warm even at smaller sizes. Vertical rhythm should prioritize generous line heights to maintain the "minimalist" and "airy" feeling of the cafe environment.

## Layout & Spacing
This design system employs a **Fixed Grid** model for desktop environments to create a focused, boutique-like experience, while transitioning to a fluid layout for mobile users.

The spacing rhythm is based on an 8px scale. Generous margins (Section Spacing) are encouraged to separate different parts of the menu or story. Elements should be grouped using "Safe Areas"—internal padding within cards and containers should never feel cramped. Use larger `margin-lg` values between distinct sections (e.g., Hero to Menu, Menu to Location) to reinforce the minimalist philosophy.

## Elevation & Depth
Depth is achieved through **Tonal Layers** rather than heavy shadows. Instead of traditional grey shadows, this design system uses "Amber Tints"—low-opacity shadows with a hint of the primary Deep Oak color to maintain warmth.

1.  **Base Layer:** The Neutral Creamy Linen background.
2.  **Raised Layer:** White surfaces with a very soft, diffused shadow (15% opacity Deep Oak) for cards and menu items.
3.  **Floating Layer:** Used for navigation bars or "Add to Cart" modals, utilizing a slight backdrop blur to maintain a connection with the content beneath.

Avoid sharp edges or high-contrast shadows which conflict with the "cozy" brand promise.

## Shapes
The shape language is defined by **Rounded** geometry. A base radius of 0.5rem (8px) is applied to standard components like input fields and small buttons. Larger components, such as menu category cards or featured image containers, use a "rounded-xl" (1.5rem / 24px) setting to emphasize a friendly and organic feel. 

Circular shapes are reserved specifically for decorative elements or price badges to act as a visual counterpoint to the structured grid.

## Components
- **Buttons:** Primary buttons use a solid Deep Oak background with Creamy Linen text. Secondary buttons should be outlined in Honey Gold with a subtle hover fill.
- **Chips:** Used for dietary tags (e.g., Vegetarian, Gluten-Free). These should have a Sage Leaf background at 10% opacity with Sage Leaf text for a soft, natural look.
- **Cards:** Product cards for brunch items should have a clean white background, the "rounded-xl" corner treatment, and a single, high-quality photograph that bleeds to the top edges.
- **Input Fields:** Search and contact fields use a 1px border in a light oak tint. Focus states transition the border to Honey Gold.
- **Lists:** Menu lists should use generous vertical spacing and a thin, low-contrast separator line to maintain a minimalist look.
- **Seasonal Badges:** A special component for limited-time offers, using a soft Honey Gold circle with Epilogue Bold typography.