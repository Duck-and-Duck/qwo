---
name: Bative Glassmorphic System
colors:
  surface: '#f8f9ff'
  surface-dim: '#d1dbec'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eef4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dfe9fa'
  surface-container-highest: '#d9e3f4'
  on-surface: '#121c28'
  on-surface-variant: '#4a4455'
  inverse-surface: '#27313e'
  inverse-on-surface: '#eaf1ff'
  outline: '#7b7486'
  outline-variant: '#ccc3d7'
  surface-tint: '#7331df'
  primary: '#5300b7'
  on-primary: '#ffffff'
  primary-container: '#6d28d9'
  on-primary-container: '#dac5ff'
  inverse-primary: '#d3bbff'
  secondary: '#5e5c6e'
  on-secondary: '#ffffff'
  secondary-container: '#e4e0f5'
  on-secondary-container: '#646274'
  tertiary: '#3f4049'
  on-tertiary: '#ffffff'
  tertiary-container: '#575761'
  on-tertiary-container: '#cfcdd9'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ebddff'
  primary-fixed-dim: '#d3bbff'
  on-primary-fixed: '#250059'
  on-primary-fixed-variant: '#5b00c5'
  secondary-fixed: '#e4e0f5'
  secondary-fixed-dim: '#c7c4d8'
  on-secondary-fixed: '#1b1a29'
  on-secondary-fixed-variant: '#464555'
  tertiary-fixed: '#e3e1ed'
  tertiary-fixed-dim: '#c7c5d1'
  on-tertiary-fixed: '#1a1b23'
  on-tertiary-fixed-variant: '#46464f'
  background: '#f8f9ff'
  on-background: '#121c28'
  surface-variant: '#d9e3f4'
typography:
  headline-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: '1.2'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '500'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-padding: 40px
  gutter: 24px
  element-gap: 16px
  section-margin: 80px
---

## Brand & Style

The visual identity of the design system is anchored in a futuristic, 2025-forward glassmorphic aesthetic. It targets modern healthcare and dental practices, evoking a sense of cleanliness, technological sophistication, and surgical precision. 

The design style is a hybrid of **Glassmorphism** and **Tactile/Claymorphism**. It utilizes multi-layered translucent surfaces set against high-fidelity 3D environments. The emotional response is one of "calm innovation"—where the clinical sterility of a dental office is softened by ethereal blurs, soft-touch surfaces, and vibrant purple highlights. 

Key principles include:
- **Luminosity:** Elements should feel like they are catching light from the background environment.
- **Depth of Field:** Significant use of background blur to separate the "glass" interface from the 3D "clay" background.
- **Soft Precision:** Sharp, legible typography paired with ultra-soft, rounded containers.

## Colors

The palette is dominated by **Bative Purple (#6D28D9)**, used strategically for calls to action, active states, and 3D focal points. 

The background is not a flat white but a **Clay-White (#E2E1EB)** that features subtle lavender undertones and soft directional shadows, simulating a physical 3D space. 

**Glass Surfaces** are defined by high-transparency whites with varying levels of opacity (10% to 40%). These surfaces must always include a `backdrop-filter: blur(20px)` and a top-weighted white border to simulate the edge of a glass pane. 

**Typography Colors:**
- Headlines: Deep Purple-Black (#1E1B4B)
- Body: Slate Grey (#4B5563)
- Inverse: Pure White (#FFFFFF)

## Typography

This design system utilizes **Plus Jakarta Sans** for its modern, geometric character that remains approachable. 

The typographic hierarchy is tight and high-contrast. Headlines should use heavy weights (700-800) to stand out against the soft, blurred backgrounds. Tracking (letter-spacing) should be tightened for large display text to maintain a "contained" and professional look. 

For readability on translucent glass, body text should never fall below a medium weight (500) to ensure the background noise doesn't interfere with legibility.

## Layout & Spacing

The layout follows a **fluid grid** model with generous safe areas to allow the 3D background elements to breathe. 

**Breakpoints:**
- **Mobile (<768px):** Single column, 20px margins, glass panels span full width.
- **Desktop (>1024px):** 12-column grid, 40px margins, panels are often floating or offset to create depth.

Spacing follows an 8px base unit. Internal padding for glass panels should be significantly larger (minimum 32px) than standard flat designs to emphasize the "capsule" nature of the content. Elements within panels should use dynamic stacking (Flexbox) with a standard 16px or 24px gap.

## Elevation & Depth

Depth is the core differentiator of this system. It is achieved through three layers:

1.  **Level 0 (Background):** The "Clay" environment with blurred 3D objects (dental chairs, medical equipment).
2.  **Level 1 (Glass Panels):** Floating surfaces with `backdrop-filter: blur(20px)`. They feature a 1px solid white border at 60% opacity to define the silhouette.
3.  **Level 2 (Interactive Elements):** Buttons and active cards. These use "Bative Purple" with a soft outer glow (drop shadow) that matches the primary color to simulate light emission.

Shadows on glass panels should be extremely subtle—long, low-opacity (#000 at 5%), and very diffused (40px-60px blur).

## Shapes

The system uses a **Rounded** language (Level 2). 

- **Main Panels:** 24px to 32px corner radius.
- **Buttons & Inputs:** 12px to 16px corner radius.
- **Icons:** Set within circular or highly rounded "squircle" containers.

Avoid sharp 90-degree angles entirely, as they break the soft, organic "claymorphic" feel of the environment.

## Components

### Buttons
Primary buttons are solid "Bative Purple" (#6D28D9) with white text. They should have a subtle inner highlight on the top edge to appear slightly 3D. Secondary buttons are glass-based with a white border and purple text.

### Input Fields
Inputs should be semi-transparent white (10-15% opacity) with a 1px white border. On focus, the border should transition to Bative Purple with a soft outer glow.

### Cards & Panels
Every card is a glass pane. Use a "white-to-transparent" linear gradient (top-left to bottom-right) to simulate a light source hitting the glass.

### Chips/Tags
Small, highly rounded pills. For active states, use a light purple background with dark purple text. For neutral states, use semi-transparent white.

### Calendars & Data Pickers
These should be treated as nested glass elements. The "active" date/selection should use the primary purple color as a circular highlight.