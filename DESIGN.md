---
name: Industrial Precision
colors:
  surface: '#121414'
  surface-dim: '#121414'
  surface-bright: '#38393a'
  surface-container-lowest: '#0c0f0f'
  surface-container-low: '#1a1c1c'
  surface-container: '#1e2020'
  surface-container-high: '#282a2b'
  surface-container-highest: '#333535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#e1c0b3'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#a88a7f'
  outline-variant: '#594238'
  surface-tint: '#ffb596'
  primary: '#ffb596'
  on-primary: '#581e00'
  primary-container: '#ef671f'
  on-primary-container: '#4d1900'
  inverse-primary: '#a43e00'
  secondary: '#ffb4ac'
  on-secondary: '#690007'
  secondary-container: '#921517'
  on-secondary-container: '#ff9f95'
  tertiary: '#c8c6c5'
  on-tertiary: '#313030'
  tertiary-container: '#929090'
  on-tertiary-container: '#2a2a29'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdbcd'
  primary-fixed-dim: '#ffb596'
  on-primary-fixed: '#360f00'
  on-primary-fixed-variant: '#7d2d00'
  secondary-fixed: '#ffdad6'
  secondary-fixed-dim: '#ffb4ac'
  on-secondary-fixed: '#410002'
  on-secondary-fixed-variant: '#8e1214'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1c1b1b'
  on-tertiary-fixed-variant: '#474646'
  background: '#121414'
  on-background: '#e2e2e2'
  surface-variant: '#333535'
typography:
  headline-xl:
    fontFamily: Archivo Narrow
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-xl-mobile:
    fontFamily: Archivo Narrow
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Archivo Narrow
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Archivo Narrow
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-bold:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  price-display:
    fontFamily: Archivo Narrow
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  section-gap-desktop: 120px
  section-gap-mobile: 64px
  grid-margin: 24px
  container-max-width: 1140px
---

## Brand & Style

This design system is engineered for a high-conversion, professional-grade sales environment. The aesthetic is **Industrial Minimalism** mixed with **High-Contrast Bold** elements, specifically tailored for the construction and DIY sectors. It evokes a sense of durability, reliability, and professional utility.

The UI utilizes a dark-mode foundation to make the product imagery and CTA buttons pop with high intensity. Visuals are grounded in a "rugged-modern" philosophy: clean lines, substantial weights, and a lack of decorative fluff. The atmosphere is functional and urgent, driving the user toward a clear purchase decision through high-contrast visual cues and a clear hierarchy of information.

## Colors

The palette is designed for maximum visual impact and psychological conversion triggers.

- **Primary (#E8621A):** Used exclusively for primary Action/CTA buttons and active states. It represents the "energy" of the site.
- **Secondary (#991B1B):** Reserved for urgency elements like countdown timers, discount badges, and heavy structural borders.
- **Backgrounds:** The primary background is the deep Black (#111111). Secondary containers and product cards use Light Grey (#F5F5F5) with dark text to create a high-contrast "pop out" effect against the dark page.
- **Typography:** Pure White is used on dark backgrounds; Dark Grey (#333333) is used on light card backgrounds for maximum legibility.

## Typography

The typography system uses a pairing of **Archivo Narrow** for headlines to provide a condensed, impactful, and authoritative "industrial" feel, and **Hanken Grotesk** for body text to ensure modern clarity and high readability.

Headlines should always be set with tight line-heights to emphasize their mass. Key selling points and labels use uppercase with slight letter spacing to mimic industrial tool branding and safety signage.

## Layout & Spacing

The layout follows a **fluid grid** model optimized for mobile-first conversion. 

- **Mobile:** Single column focus. 100% width for CTA buttons to ensure easy thumb reach. Margins are a fixed 24px to provide "breathing room" against high-contrast backgrounds.
- **Desktop:** 12-column grid. Pricing cards and testimonials should span 4 columns each. Product selectors and hero images should be split 50/50.
- **Rhythm:** Spacing is strictly based on an 8px scale. Section headers should have a consistent bottom margin of 32px from the following content.

## Elevation & Depth

To maintain the rugged, industrial feel, this design system avoids soft ambient shadows. Instead, it uses **Tonal Layers** and **Bold Borders**.

- **Cards:** Product and testimonial cards use a flat Light Grey (#F5F5F5) background with a thick 2px solid border in Dark Red (#991B1B) to signify importance or "Heavy Duty" status.
- **Depth:** Depth is achieved through "Stacked Contrast." Elements do not "float"; they are "mounted." Use inner shadows on input fields to create a recessed, physical feel.
- **Overlays:** Modals or mobile menus should use a 90% opacity Black background without blur to maintain high contrast and speed.

## Shapes

The shape language is "Soft-Industrial." While purely sharp edges (0px) can feel dated, large rounds (Pill-shaped) feel too consumer-soft. A subtle **0.25rem (4px)** radius is applied to buttons and cards to provide a professional, finished look that still feels "hard."

Special Case: **Badges** (like "Save 20%") should remain perfectly sharp (0px) to mimic industrial metal tags or warning labels.

## Components

- **CTA Buttons:** Primary buttons use Orange (#E8621A) with white, bold uppercase text. They must feature a subtle "sheen" or 1px top highlight to look physical.
- **WhatsApp Buttons:** Floating or fixed-width, using the brand's Orange rather than standard Green to maintain the site's aggressive color hierarchy, but featuring the recognizable icon.
- **Product Selectors:** Large, tactile "tiles" instead of dropdowns. Active states are indicated by a 2px Dark Red border and a small checkmark icon.
- **Pricing Cards:** Use Light Grey background. The "Recommended" or "Best Value" card should feature a Dark Red header bar with White "MOST POPULAR" text.
- **Countdown Timers:** Monospaced numbers for a technical feel, housed in Dark Red boxes with high-contrast White text.
- **Testimonials:** Clean grid layout. Use a 5-star rating component where the stars are also Orange (#E8621A).
- **FAQ:** Simple accordion style. Titles are Bold Sans-serif. Use a "Plus/Minus" icon that is weighted heavily (2px stroke).