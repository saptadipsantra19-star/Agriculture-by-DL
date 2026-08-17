---
name: AgriN Core
colors:
  surface: '#f6f9ff'
  surface-dim: '#d4dbe3'
  surface-bright: '#f6f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eef4fd'
  surface-container: '#e8eef7'
  surface-container-high: '#e2e9f1'
  surface-container-highest: '#dce3ec'
  on-surface: '#151c22'
  on-surface-variant: '#414844'
  inverse-surface: '#2a3138'
  inverse-on-surface: '#ebf1fa'
  outline: '#717973'
  outline-variant: '#c1c8c2'
  surface-tint: '#3f6653'
  primary: '#012d1d'
  on-primary: '#ffffff'
  primary-container: '#1b4332'
  on-primary-container: '#86af99'
  inverse-primary: '#a5d0b9'
  secondary: '#7f5539'
  on-secondary: '#ffffff'
  secondary-container: '#fec6a3'
  on-secondary-container: '#795035'
  tertiary: '#002d1c'
  on-tertiary: '#ffffff'
  tertiary-container: '#00452e'
  on-tertiary-container: '#75b393'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#c1ecd4'
  primary-fixed-dim: '#a5d0b9'
  on-primary-fixed: '#002114'
  on-primary-fixed-variant: '#274e3d'
  secondary-fixed: '#ffdcc7'
  secondary-fixed-dim: '#f2bb98'
  on-secondary-fixed: '#301401'
  on-secondary-fixed-variant: '#643e24'
  tertiary-fixed: '#b1f0ce'
  tertiary-fixed-dim: '#95d4b3'
  on-tertiary-fixed: '#002114'
  on-tertiary-fixed-variant: '#0e5138'
  background: '#f6f9ff'
  on-background: '#151c22'
  surface-variant: '#dce3ec'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 44px
    fontWeight: '700'
    lineHeight: 52px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 64px
  touch-target-min: 48px
---

## Brand & Style
The design system is built for the modern smallholder farmer. It balances technical precision with regenerative warmth, moving away from cold industrial aesthetics toward a "Digital Agrarian" style. The brand personality is dependable, nurturing, and high-clarity.

The visual direction follows **Corporate Modern** with a **Tactile** edge. It utilizes generous whitespace to reduce cognitive load in high-stress outdoor environments. High-contrast elements ensure readability under direct sunlight, while soft rounded corners and subtle depth cues make the data-driven insights feel approachable rather than intimidating.

## Colors
The palette is grounded in regenerative agriculture. 
- **Primary (Deep Forest Green):** Used for navigation, primary actions, and high-level branding to establish authority and growth.
- **Secondary (Earth Brown):** Used for structural elements and grounding information, representing the soil.
- **Tertiary (Leaf Green):** Used for "healthy" status indicators, growth trends, and secondary buttons.
- **Accent (Sun Yellow):** Reserved for critical highlights, weather alerts, and attention-grabbing data points.
- **Background (Off-White):** A soft, low-glare surface that reduces eye strain compared to pure white.

## Typography
This design system utilizes **Inter** for its exceptional legibility and systematic weight distribution. 
- **Contrast:** Ensure all body text maintains at least a 4.5:1 contrast ratio against the off-white background.
- **Scale:** Headings use a tighter tracking (letter spacing) to appear more cohesive, while labels use slight tracking increases to ensure clarity at small sizes.
- **Outdoor Optimization:** On mobile, font sizes never drop below 12px. Critical data points (like soil pH or temperature) should use `headline-md` even when embedded in cards.

## Layout & Spacing
The layout follows a **Fluid Grid** model optimized for mobile-first interaction. 
- **Mobile (default):** A 4-column grid with 16px margins. 
- **Tablet/Desktop:** A 12-column grid with 24px margins and a maximum content width of 1280px.
- **Rhythm:** Spacing is strictly based on a 4px baseline. Every element's margin and padding must be a multiple of 4.
- **Touch Targets:** All interactive elements (buttons, inputs, chips) must maintain a minimum height/width of 48px to accommodate use in field conditions.

## Elevation & Depth
Depth is conveyed through **Tonal Layers** and **Ambient Shadows**. 
- **Level 0 (Background):** Soft Off-White (#F8F9FA).
- **Level 1 (Cards/Containers):** Pure White (#FFFFFF) with a 1px stroke of #E9ECEF and a soft, diffused shadow (0px 4px 12px rgba(27, 67, 50, 0.05)).
- **Level 2 (Floating/Active):** Higher elevation shadow (0px 8px 24px rgba(27, 67, 50, 0.12)) for modals and floating action buttons.
- **Interaction:** Buttons use a slight inner shadow on 'pressed' states to mimic physical depression.

## Shapes
The shape language is organic yet controlled. 
- **Standard (8px):** Used for input fields, list items, and standard cards.
- **Large (16px):** Used for featured dashboard widgets and primary containers.
- **Extra Large (24px):** Used for bottom sheets and top-level navigation wrappers.
- **Pill:** Reserved exclusively for status indicators (tags) and search bars to differentiate them from actionable buttons.

## Components
- **Buttons:** Primary buttons are solid Deep Forest Green with White text. Secondary buttons use a Leaf Green outline. Both utilize 48px minimum height and `label-md` for text.
- **Input Fields:** Use a 1px stroke (#DEE2E6). Labels are always persistent above the field (not floating) to maintain clarity during data entry. Active state uses a 2px Deep Forest Green border.
- **Cards:** White background, 8px corner radius. Used to group plant diagnostics or weather forecasts. Each card should have a 16px internal padding.
- **Chips/Filter Tags:** Pill-shaped with a light Earth Brown background (#F0EAD6). Used for filtering crop types or soil zones.
- **Progress Bars:** Used for soil moisture or growth cycles. Use Leaf Green for positive progress and Sun Yellow for "needs attention" zones.
- **Diagnostics List:** List items have 16px vertical padding with a 1px divider. Each item should include a minimalist icon on the left (24x24px) for quick scanning.
- **Floating Action Button (FAB):** A Sun Yellow circular button (56px) for the most frequent action (e.g., "Add Observation" or "Scan Plant").