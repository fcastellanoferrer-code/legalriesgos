---
name: Juris & Security
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#44474d'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#75777e'
  outline-variant: '#c5c6ce'
  surface-tint: '#4e5f7c'
  primary: '#04162f'
  on-primary: '#ffffff'
  primary-container: '#1a2b45'
  on-primary-container: '#8293b2'
  inverse-primary: '#b6c7e8'
  secondary: '#775a19'
  on-secondary: '#ffffff'
  secondary-container: '#fed488'
  on-secondary-container: '#785a1a'
  tertiary: '#0b1627'
  on-tertiary: '#ffffff'
  tertiary-container: '#202b3c'
  on-tertiary-container: '#8792a7'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#b6c7e8'
  on-primary-fixed: '#091c35'
  on-primary-fixed-variant: '#374763'
  secondary-fixed: '#ffdea5'
  secondary-fixed-dim: '#e9c176'
  on-secondary-fixed: '#261900'
  on-secondary-fixed-variant: '#5d4201'
  tertiary-fixed: '#d8e3fa'
  tertiary-fixed-dim: '#bcc7dd'
  on-tertiary-fixed: '#111c2c'
  on-tertiary-fixed-variant: '#3c475a'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
  technical-data:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.5'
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
  section-padding-desktop: 80px
  section-padding-mobile: 40px
---

## Brand & Style
The design system is engineered for a dual-purpose firm where legal expertise meets insurance brokerage. The brand personality is **authoritative, precise, and secure**. It avoids the sterility of modern tech in favor of a **Corporate Modern** aesthetic that leans into traditional institutional values—stability, legacy, and meticulous attention to detail.

The target audience consists of high-stakes clients seeking specialized advice and risk management. The UI must evoke a sense of "protected clarity," utilizing a structured, reliable layout that feels both established and technologically competent. The visual narrative combines the weight of a law firm with the technical efficiency of a modern insurance consultancy.

## Colors
The palette is rooted in **Deep Navy (#1A2B45)**, representing legal authority and depth. This is complemented by **Heritage Gold (#C5A059)**, used sparingly for high-value highlights, active states, and premium borders to signal excellence. 

- **Primary:** Use for headers, primary buttons, and core brand elements.
- **Secondary (Gold):** Use for iconography, thin borders on "featured" cards, and text links that require a premium touch.
- **Surface Tints:** Use subtle grays for background sectioning to maintain a clean, organized hierarchy without introducing visual noise.
- **Functional Colors:** Success (Forest Green), Warning (Burnt Orange), and Error (Crimson) must be desaturated to fit the corporate palette.

## Typography
This design system employs a high-contrast typographic pairing to reflect the firm’s dual nature. **Playfair Display** provides the editorial weight and "Traditional Lawyer" aesthetic required for headlines, while **Inter** ensures that complex insurance clauses and technical data remain highly legible and professional.

All headlines should use optical sizing where possible. For technical notes or legal disclosures, use the `technical-data` style with tabular numbers to ensure alignment in audit reports or premium tables.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy on desktop (1200px max-width) to maintain the structured, orderly feel of a physical legal document. 

- **Grid:** Use a 12-column grid for desktop, 8-column for tablet, and 4-column for mobile.
- **Rhythm:** An 8px base unit governs all spacing.
- **Sectioning:** Content is divided into high-contrast horizontal "strips." Use generous vertical padding (`section-padding-desktop`) to allow the high-quality imagery and serif typography to breathe, preventing the interface from feeling cluttered or "cheap."
- **Alignment:** Strictly align text to the left for legal readability; center-alignment is reserved only for hero introductions.

## Elevation & Depth
In this design system, depth is communicated through **Tonal Layers** and **Low-contrast Outlines** rather than aggressive shadows. This reinforces the "solid" and "grounded" nature of the firm.

- **Planes:** Surface cards use a 1px border (#E2E8F0) rather than a shadow. On hover, a subtle, highly diffused navy tint shadow (4% opacity) may be applied to suggest interactivity.
- **Separation:** Use different background shades (e.g., White vs. Neutral Gray #F8F9FA) to separate content blocks. 
- **Overlays:** Modals and dropdowns should use a crisp, 1px border in Heritage Gold or Navy to define their edges, maintaining a "printed" look even in digital layers.

## Shapes
The shape language is **Soft (0.25rem)**. We intentionally avoid fully sharp corners to prevent the UI from feeling aggressive, but also avoid high-radius "pill" shapes which feel too casual for a legal context. 

- **Buttons & Inputs:** Use the standard 4px (`0.25rem`) radius.
- **Cards:** Use `rounded-lg` (8px) for service cards to provide a subtle modern touch without losing professional structure.
- **Imagery:** Photos of Seville or office interiors should remain sharp or with a very minimal 4px radius to feel like framed architectural photography.

## Components
### Buttons
- **Primary:** Solid Navy (#1A2B45) with White text. Bold, 16px Inter.
- **Secondary:** Transparent with a Heritage Gold (#C5A059) 1.5px border and Gold text.
- **States:** Hover states should involve a subtle shift in background brightness. No bouncy animations; transitions must be linear and swift (150ms).

### Service Cards
Designed with a white background, a 1px gray border, and a 4px Gold top-accent-border. These cards house a Playfair Display sub-headline and Inter body text.

### Technical Warning Blocks
A specialized component for legal disclosures. Use a subtle parchment-colored background (#FCFBF7) with a left-side 4px solid Navy border. This distinguishes "advice" from "technical data" or "legal requirements."

### Forms
Input fields must be high-contrast with dark gray labels. Focus states use a 2px Navy border. Validation messages should appear in a formal, serif-accented error style to emphasize the importance of data accuracy.

### Headers & Footers
- **Header:** Sticky with a white background and a subtle bottom border. The logo must be flanked by clear, serif-based navigation.
- **Footer:** Deep Navy background with White or Gold text. Must include a structured 4-column layout for legal links, certifications, and firm credentials.