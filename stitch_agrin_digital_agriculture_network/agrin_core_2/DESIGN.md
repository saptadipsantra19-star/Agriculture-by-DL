---
name: AgriN Core
colors:
  surface: '#0d141a'
  surface-dim: '#0d141a'
  surface-bright: '#333a41'
  surface-container-lowest: '#080f15'
  surface-container-low: '#151c22'
  surface-container: '#1d242a'
  surface-container-high: '#282f35'
  surface-container-highest: '#2e363c'
  on-surface: '#dce3ec'
  on-surface-variant: '#c1c8c2'
  inverse-surface: '#dce3ec'
  inverse-on-surface: '#2a3138'
  outline: '#8b938d'
  outline-variant: '#414844'
  surface-tint: '#a5d0b9'
  primary: '#c0ecd4'
  on-primary: '#0e3727'
  primary-container: '#a5d0b9'
  on-primary-container: '#335a48'
  inverse-primary: '#3f6654'
  secondary: '#f2bb98'
  on-secondary: '#49280f'
  secondary-container: '#643e23'
  on-secondary-container: '#dfaa88'
  tertiary: '#b0f1ce'
  on-tertiary: '#003825'
  tertiary-container: '#95d4b3'
  on-tertiary-container: '#1e5d43'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#c1ecd5'
  primary-fixed-dim: '#a5d0b9'
  on-primary-fixed: '#002114'
  on-primary-fixed-variant: '#274e3d'
  secondary-fixed: '#ffdcc7'
  secondary-fixed-dim: '#f2bb98'
  on-secondary-fixed: '#301401'
  on-secondary-fixed-variant: '#643e23'
  tertiary-fixed: '#b0f0ce'
  tertiary-fixed-dim: '#95d4b3'
  on-tertiary-fixed: '#002114'
  on-tertiary-fixed-variant: '#0d5138'
  background: '#0d141a'
  on-background: '#dce3ec'
  surface-variant: '#2e363c'
  sun-yellow: '#f9d423'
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
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 64px
  touch-target: 48px
---

## Brand & Style
The brand personality is **dependable, nurturing, and high-clarity**, specifically tailored for the "Digital Agrarian." It balances technical precision with regenerative warmth, moving away from cold industrial aesthetics toward a style that feels both high-tech and grounded in nature.

The visual direction follows **Corporate Modern** with a **Tactile** edge. The system prioritizes high-contrast elements and generous whitespace to ensure readability in high-stress, variable-light outdoor environments. The introduction of dark mode provides a "Night Harvest" alternative that reduces glare during low-light field operations while maintaining the brand's signature organic professional look.

## Colors
The dark mode palette utilizes a desaturated, high-visibility approach to maintain the "AgriN" identity without causing eye strain.

- **Background & Surface:** The foundation is a deep Charcoal (#151c22), rather than pure black, to prevent harsh contrast and "smearing" on OLED screens. Surfaces use tonal stacking to indicate elevation.
- **Primary (Mint Forest):** In dark mode, the primary green is shifted to a lighter, more vibrant mint (#a5d0b9) to ensure it "pops" against dark backgrounds and meets accessibility standards for interactive elements.
- **Secondary (Pale Earth):** A muted terracotta (#f2bb98) represents the soil in low-light settings, used for grounding secondary information.
- **Status & Alerts:** Sun Yellow remains the critical accent for weather alerts and warnings, providing maximum chromatic contrast against the deep background.
- **Color Mode Toggle:** Implement a theme-switch pattern that persists in the top-right navigation or user settings. The transition between light and dark modes should use a 300ms ease-in-out CSS transition on background-color and color properties.

## Typography
This design system utilizes **Inter** for its systematic legibility. 

- **Weight Adjustments:** In dark mode, text can often appear "thicker" due to light bleed. Use `fontWeight: 400` for body text to maintain clarity.
- **Contrast:** Ensure all text achieves a minimum 4.5:1 ratio. On dark backgrounds, use pure white (#FFFFFF) for headlines and a high-contrast gray (#c1c8c2) for secondary body text.
- **Legibility:** Maintain the tracking increases for labels to ensure they remain legible even when rendered on lower-quality mobile displays in the field.

## Layout & Spacing
The layout follows a **Fluid Grid** model optimized for mobile-first interaction.

- **Grid Logic:** A 4-column grid for mobile and a 12-column grid for desktop (max-width 1280px).
- **Rhythm:** All spacing (padding, margins, gaps) must be multiples of the **4px base unit**.
- **Touch Areas:** In dark mode, interactive boundaries can become less distinct. Maintain strict 48px minimum touch targets to ensure usability when the user is wearing gloves or in motion.

## Elevation & Depth
In dark mode, depth is conveyed through **Tonal Layers** and **Tinted Overlays** rather than heavy shadows.

- **Level 0 (Base):** Deep Charcoal (#151c22).
- **Level 1 (Cards):** A slightly lighter Surface Container (#1d242a). Instead of a traditional shadow, use a 1px stroke of #282f35 to define edges.
- **Level 2 (Modals/Overlays):** Surface High (#282f35) with a subtle, dark green-tinted outer glow (0px 8px 24px rgba(0, 0, 0, 0.4)) to suggest physical distance from the base.
- **Visibility:** High-contrast outlines are preferred over soft shadows in outdoor dark mode scenarios to prevent UI elements from blending together.

## Shapes
The shape language is organic yet controlled, providing a friendly feel to technical data.

- **Radius Scale:** Use 0.5rem (8px) for standard elements like inputs and cards. Use 1.5rem (24px) for top-level containers and navigation sheets.
- **Pill Shape:** Reserved for status badges (e.g., "Active," "Harvested") and search inputs. This distinction helps users quickly identify non-interactive status vs. actionable buttons.

## Components
- **Buttons:** Primary buttons in dark mode use the `inverse-primary` Mint Green (#a5d0b9) with dark text (#151c22). This ensures the most important action is immediately visible.
- **Input Fields:** Use the Surface Container High background with a subtle border. The active state should glow slightly with the primary color to guide the user's focus.
- **Cards:** In dark mode, cards should not have a white background. Use the tiered surface colors (Surface-Low to Surface-High) to group content.
- **Floating Action Button (FAB):** Remains Sun Yellow (#f9d423) in both modes to ensure the "primary task" is always the most prominent element on the screen.
- **Progress Bars:** Use Leaf Green for positive progress. In dark mode, the "track" of the progress bar should be a dark, semi-transparent green to maintain the theme's chromatic harmony.