---
name: Cyber-Kinetic Arcade
colors:
  surface: '#131318'
  surface-dim: '#131318'
  surface-bright: '#39383e'
  surface-container-lowest: '#0e0e13'
  surface-container-low: '#1b1b20'
  surface-container: '#1f1f25'
  surface-container-high: '#2a292f'
  surface-container-highest: '#35343a'
  on-surface: '#e4e1e9'
  on-surface-variant: '#b9cacb'
  inverse-surface: '#e4e1e9'
  inverse-on-surface: '#303036'
  outline: '#849495'
  outline-variant: '#3a494b'
  surface-tint: '#00dbe7'
  primary: '#e1fdff'
  on-primary: '#00363a'
  primary-container: '#00f2ff'
  on-primary-container: '#006a71'
  inverse-primary: '#00696f'
  secondary: '#fface8'
  on-secondary: '#5e0053'
  secondary-container: '#ff24e4'
  on-secondary-container: '#520049'
  tertiary: '#fff6ed'
  on-tertiary: '#412d00'
  tertiary-container: '#ffd58c'
  on-tertiary-container: '#7e5900'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#74f5ff'
  primary-fixed-dim: '#00dbe7'
  on-primary-fixed: '#002022'
  on-primary-fixed-variant: '#004f54'
  secondary-fixed: '#ffd7f0'
  secondary-fixed-dim: '#fface8'
  on-secondary-fixed: '#3a0033'
  on-secondary-fixed-variant: '#840076'
  tertiary-fixed: '#ffdea8'
  tertiary-fixed-dim: '#ffba20'
  on-tertiary-fixed: '#271900'
  on-tertiary-fixed-variant: '#5e4200'
  background: '#131318'
  on-background: '#e4e1e9'
  surface-variant: '#35343a'
typography:
  display-lg:
    fontFamily: Sora
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-md:
    fontFamily: Sora
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  display-sm:
    fontFamily: Sora
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.2'
  hud-score:
    fontFamily: Sora
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.05em
  body-lg:
    fontFamily: Geist
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.0'
    letterSpacing: 0.1em
  display-lg-mobile:
    fontFamily: Sora
    fontSize: 32px
    fontWeight: '800'
    lineHeight: '1.1'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 40px
  xl: 64px
  container-max: 1200px
  gutter: 24px
---

## Brand & Style
The design system is engineered for high-velocity interaction and sensory immersion. It draws heavily from **Modern Arcade** and **Glassmorphism** aesthetics, creating a digital environment that feels both futuristic and tactile. The core personality is high-energy, precise, and rewarding, aimed at players who value reflex-based gameplay and "flow-state" experiences.

The visual language utilizes deep space voids contrasted against vibrant "light-pipe" accents. UI elements should feel like projected holographic interfaces—crisp, luminous, and slightly ephemeral. Every interaction is designed to provide immediate visual feedback through "bloom" effects and color shifts, ensuring the player remains anchored in the rhythmic loop of the game.

## Colors
The palette is built on a "Void and Neon" philosophy. The primary background is a near-black **Space Obsidian**, providing the infinite depth required for neon accents to pop without causing eye strain during long sessions.

- **Electric Cyan (Primary):** Used for standard movement, active gates, and successful timing windows. It represents the "Go" state.
- **Pulse Magenta (Secondary):** Reserved for high-score streaks, critical multipliers, and "Overdrive" mechanics.
- **Warning Amber (Tertiary):** Strictly for shields, hazard warnings, and instructional alerts.
- **Surface Neutrals:** Use varying opacities of white (10-20%) for glass panels to maintain background visibility.

## Typography
This design system employs a dual-font strategy to balance character with utility. 

**Sora** is the display powerhouse. Its geometric structure and wide stance evoke a futuristic, tech-forward feel. It is used exclusively for scores, headings, and high-impact game feedback. In HUD contexts, use increased letter spacing to enhance the "digital readout" aesthetic.

**Geist** provides the functional backbone. Chosen for its monospaced-influenced terminals and exceptional legibility, it handles all settings, descriptions, and fine-print UI. Its technical "developer" feel complements the arcade theme while ensuring settings are easy to navigate at a glance.

## Layout & Spacing
The layout follows a **Fluid Grid** model designed for responsiveness across varying aspect ratios. In-game HUD elements are pushed to the "safe zones" of the screen, utilizing 40px (lg) margins to ensure controls don't interfere with the central action.

A 12-column grid is used for menu screens and setting overlays, with a 24px (md) gutter. For the gameplay interface, a **No Grid** contextual approach is applied, where elements like score multipliers and energy bars are anchored to screen corners or floating relative to the player's avatar. All spacing is derived from an 8px base unit to maintain mathematical rhythm.

## Elevation & Depth
Depth is communicated through **Glassmorphism** and **Luminous Bloom** rather than traditional shadows.

1.  **Backdrop Blurs:** Overlays and HUD panels must use a `backdrop-filter: blur(16px)`. This simulates thick glass, allowing game movement to remain visible but non-distracting behind the UI.
2.  **Neon Glows:** Active elements (buttons, gates, energy bars) utilize multi-layered `box-shadow` effects. A sharp, high-opacity inner glow combined with a soft, diffused outer glow creates a "bloom" effect that mimics real light emission.
3.  **Tonal Stacking:** Higher-level modals should be slightly lighter (15% opacity) than base HUD panels (10% opacity) to indicate hierarchy.

## Shapes
The shape language is "Soft-Tech." This design system avoids aggressive sharp corners to maintain a premium, polished feel, opting instead for **Rounded (0.5rem)** corners on all standard components.

- **Standard Elements:** 8px (0.5rem) radius for buttons and input fields.
- **Large Panels:** 16px (1rem) for HUD containers and menu cards.
- **Pill Shapes:** Reserved for status indicators (e.g., "Active," "Ready") and progress bar caps to emphasize motion.

## Components
### Buttons
Buttons are defined by high-contrast borders. Use a 2px solid border in Electric Cyan or Pulse Magenta. On hover, the button should fill with a 20% tint of the border color and trigger a 15px outer glow (bloom).

### HUD Elements
HUD panels are "frameless." Use a 1px border at 30% opacity on the top and left sides only to simulate a light source hitting the edge of a glass pane. Labels should always use the `label-caps` typography style for a diagnostic look.

### Input Fields & Toggles
Toggles are the primary interaction for settings. The "track" should be a dark neutral, while the "thumb" should glow in Electric Cyan when active. Checkboxes are replaced by "Hex-Boxes"—diamond-shaped toggles that fill with color when selected.

### Progress Bars
Energy and timing bars should have a subtle pulse animation. Use a gradient fill (e.g., Electric Cyan to a darker blue) to indicate fluid energy movement.

### Cards
Cards in the shop or menu use the glassmorphic style. Backgrounds are #FFFFFF at 5% opacity with a blur. Use a 1px border at 10% opacity to define the shape without closing it off from the environment.