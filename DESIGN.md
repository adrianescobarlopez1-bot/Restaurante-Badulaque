---
name: Badulaque Mediterranean Narrative
colors:
  surface: '#fcf9f1'
  surface-dim: '#dcdad2'
  surface-bright: '#fcf9f1'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3eb'
  surface-container: '#f1eee6'
  surface-container-high: '#ebe8e0'
  surface-container-highest: '#e5e2db'
  on-surface: '#1c1c17'
  on-surface-variant: '#57423d'
  inverse-surface: '#31312c'
  inverse-on-surface: '#f3f1e9'
  outline: '#8a726b'
  outline-variant: '#ddc0b9'
  surface-tint: '#a23e23'
  primary: '#9f3c20'
  on-primary: '#ffffff'
  primary-container: '#bf5336'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb5a1'
  secondary: '#2e647c'
  on-secondary: '#ffffff'
  secondary-container: '#ade1fd'
  on-secondary-container: '#2f657d'
  tertiary: '#006670'
  on-tertiary: '#ffffff'
  tertiary-container: '#00818d'
  on-tertiary-container: '#f6feff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbd1'
  primary-fixed-dim: '#ffb5a1'
  on-primary-fixed: '#3b0800'
  on-primary-fixed-variant: '#82270d'
  secondary-fixed: '#bfe8ff'
  secondary-fixed-dim: '#99cee9'
  on-secondary-fixed: '#001f2b'
  on-secondary-fixed-variant: '#0d4d63'
  tertiary-fixed: '#91f1ff'
  tertiary-fixed-dim: '#72d5e2'
  on-tertiary-fixed: '#001f23'
  on-tertiary-fixed-variant: '#004f57'
  background: '#fcf9f1'
  on-background: '#1c1c17'
  surface-variant: '#e5e2db'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  quote-serif:
    fontFamily: Playfair Display
    fontSize: 22px
    fontWeight: '400'
    lineHeight: '1.4'
  label-caps:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
---

## Brand & Style

The design system is built on a "Warm Minimalism" philosophy, capturing the intersection of artisanal Mediterranean heritage and modern culinary sophistication. It targets an audience seeking an elevated yet approachable dining experience in Rota, Cádiz.

The style blends **Modern Minimalism** with **Tactile** influences. It avoids clinical coldness by utilizing generous whitespace alongside organic textures and soft, layered depth. The UI should evoke the feeling of sunlight hitting a limewashed wall—bright, textured, and calm. Interactive elements are designed to feel weighted and physical, mimicking the high-quality materials found within the physical restaurant space.

## Colors

The palette is derived from the natural landscape of the Cadiz coastline. 

- **Primary (Terracotta):** Used for primary actions and key brand moments. It represents the sun-baked earth and artisanal pottery.
- **Secondary (Deep Ocean):** Used for footer backgrounds, heavy contrast areas, and navigation text to provide an authoritative, grounded feel.
- **Tertiary (Turquoise Accents):** Reserved for subtle highlights, success states, or decorative icons, reflecting the shallow waters of the Mediterranean.
- **Neutral (Cream/Ivory):** The foundational background color. It is never pure white, ensuring the UI feels warm and historic rather than digital.
- **Text:** High-contrast text uses the Secondary Deep Ocean, while secondary text utilizes a desaturated version of the Primary Terracotta to maintain a warm monochromatic harmony.

## Typography

This design system utilizes a tiered typographic hierarchy to balance functional clarity with editorial elegance. 

**Montserrat** is used for structural UI elements, headers, and buttons to maintain a modern, clean edge. **Inter** handles the bulk of the body copy for maximum readability, especially on reservation forms and menus. **Playfair Display** is employed sparingly for "brand moments"—pull quotes, descriptive storytelling, and section headers that require a handcrafted, sophisticated touch.

All display text should utilize slightly tighter letter spacing to create a rhythmic, confident presence.

## Layout & Spacing

The layout follows a **Fluid Grid** model with an emphasis on "breathable" vertical rhythm. 

- **Desktop:** A 12-column grid with 64px side margins. Large sections of whitespace are used to separate the menu from the photography, preventing visual clutter.
- **Mobile:** A 4-column grid with 20px margins. Elements stack vertically with generous padding between cards (32px+) to maintain the premium feel.
- **Rhythm:** Spacing between related elements (label to input) uses 8px. Spacing between unrelated sections (menu category to gallery) uses 80px or 120px to enforce a sense of calm and deliberate pacing.

## Elevation & Depth

Hierarchy is established through **Ambient Shadows** and **Tonal Layering**. 

Instead of harsh black shadows, this design system uses shadows tinted with the Primary color (`rgba(200, 90, 60, 0.08)`). This ensures that raised elements, like reservation cards or hovering menu items, feel integrated into the warm environment. 

Surfaces utilize three tiers:
1. **Base:** Neutral Cream (`#FCF9F1`).
2. **Surface:** Pure White (`#FFFFFF`) for cards and inputs to create a "lifted" effect against the cream background.
3. **Overlay:** Soft blurs (10px) are used for mobile navigation menus to provide a modern, airy feel without losing the artisanal warmth.

## Shapes

The shape language is consistently **Rounded**. The 0.5rem (8px) base radius avoids the "bubble" look of overly rounded designs while removing the aggressive sharpness of modern enterprise software. 

- **Buttons & Inputs:** Use the standard `rounded` (0.5rem) setting.
- **Featured Imagery:** Use `rounded-xl` (1.5rem) to soften the photography of food and coastal scenery, making it feel like an organic part of the layout.
- **Selection Indicators:** Use pill-shapes for active tags or category filters to differentiate them from functional buttons.

## Components

### Buttons
- **Primary:** Filled with Terracotta, white Montserrat text (bold). No border. Subtle shadow on hover.
- **Secondary:** Outlined with Deep Ocean, 1.5px border weight. 

### Cards
Cards (e.g., for Menu Items or Wine Lists) should have a pure white background against the cream page background. Use a very soft, spread-out shadow and `rounded-lg`. 

### Input Fields
Inputs use a white background with a thin 1px border in a muted terracotta-grey. On focus, the border thickens to 2px in the Primary Terracotta.

### Chips & Tags
Used for dietary restrictions (Vegan, Gluten-Free). These should be small, capitalized Montserrat labels with a subtle Tertiary (Turquoise) background and 20% opacity.

### Featured Menus
Special components for "Chef's Recommendations" should use the **Playfair Display** italic for the title, centered layout, and a thin horizontal rule in Terracotta to divide items.