---
name: Zen Gastronomy System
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
  on-surface-variant: '#4f453f'
  inverse-surface: '#31302d'
  inverse-on-surface: '#f4f0eb'
  outline: '#81756e'
  outline-variant: '#d2c4bc'
  surface-tint: '#705a4c'
  primary: '#26170c'
  on-primary: '#ffffff'
  primary-container: '#3d2b1f'
  on-primary-container: '#ac9181'
  inverse-primary: '#dec1af'
  secondary: '#b72021'
  on-secondary: '#ffffff'
  secondary-container: '#fe554d'
  on-secondary-container: '#5c0005'
  tertiary: '#251800'
  on-tertiary: '#ffffff'
  tertiary-container: '#3f2c00'
  on-tertiary-container: '#b5924c'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#fbddca'
  primary-fixed-dim: '#dec1af'
  on-primary-fixed: '#28180d'
  on-primary-fixed-variant: '#574335'
  secondary-fixed: '#ffdad6'
  secondary-fixed-dim: '#ffb4ac'
  on-secondary-fixed: '#410003'
  on-secondary-fixed-variant: '#93000e'
  tertiary-fixed: '#ffdea5'
  tertiary-fixed-dim: '#e9c176'
  on-tertiary-fixed: '#261900'
  on-tertiary-fixed-variant: '#5d4201'
  background: '#fdf9f4'
  on-background: '#1c1c19'
  surface-variant: '#e6e2dd'
typography:
  headline-xl:
    fontFamily: notoSerif
    fontSize: 64px
    fontWeight: '400'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: notoSerif
    fontSize: 48px
    fontWeight: '400'
    lineHeight: '1.2'
  headline-md:
    fontFamily: notoSerif
    fontSize: 32px
    fontWeight: '400'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: notoSerif
    fontSize: 24px
    fontWeight: '400'
    lineHeight: '1.4'
  body-lg:
    fontFamily: plusJakartaSans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: plusJakartaSans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: plusJakartaSans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
spacing:
  unit: 4px
  xs: 8px
  sm: 16px
  md: 32px
  lg: 64px
  xl: 128px
  gutter: 24px
  margin: auto
  max-width: 1200px
---

## Brand & Style

The design system is centered on the Japanese concept of "Ma"—the pure intentionality of negative space. The brand personality is tranquil, artisanal, and sophisticated, aiming to evoke a sense of calm and anticipation for a high-end culinary experience. 

The style is a disciplined **Minimalism** that blends traditional Japanese architectural cues with modern digital clarity. Every element must feel essential. The interface acts as a quiet frame for high-quality food photography, ensuring that the vibrancy of the cuisine is the focal point. Interactions should be slow and deliberate, avoiding flashy animations in favor of subtle fades and smooth transitions.

## Colors

The palette is derived from natural materials and traditional pigments. 

- **Background (Cream):** The primary canvas is #F9F5F0, a warm off-white that mimics traditional washi paper, providing a softer experience than pure white.
- **Primary (Deep Wood):** #3D2B1F is used for primary text, structural lines, and heavy-weight backgrounds, grounding the design with the feeling of dark timber.
- **Secondary (Traditional Red):** #BC2424 is used sparingly for critical call-to-actions, status indicators, or subtle markers (like a hanko stamp).
- **Accent (Gold):** #C5A059 is reserved for decorative elements, premium tier labels, or subtle dividers to add a sense of luxury.

## Typography

The typographic hierarchy relies on the contrast between the classic, literary feel of **Noto Serif** and the contemporary, geometric clarity of **Plus Jakarta Sans**. 

Headlines should be set with generous leading and occasional large-scale displays to create an editorial feel. Body text must remain highly legible with ample line height to maintain the "airy" feel of the system. Label styles utilize uppercase tracking to denote navigation and metadata without overwhelming the page.

## Layout & Spacing

The layout uses a **Fixed Grid** model. The central content area is constrained to 1200px to ensure a controlled reading experience that emphasizes white space. 

A 12-column system is employed with 24px gutters. Spacing follows a 4px base scale, but vertical rhythm should prioritize the `lg` and `xl` tokens between major sections to prevent visual clutter. Intentional asymmetry—placing a small image against a large block of empty space—is encouraged to mimic the balance found in Japanese garden design.

## Elevation & Depth

To maintain a minimalist and flat aesthetic, the design system avoids shadows entirely. Depth is achieved through **Tonal Layers** and **Low-contrast Outlines**.

- **Layers:** Use the deep wood tone (#3D2B1F) as a full-bleed background for specific sections to create a "container" feel that breaks the cream background.
- **Dividers:** Use very thin (1px) lines in gold or a lightened version of the wood tone to separate menu items or sections.
- **Imagery:** High-quality photography provides the only true sense of three-dimensionality. Images should be crisp with natural lighting.

## Shapes

The shape language is strictly **Sharp (0px)**. This reflects the precision of Japanese woodcraft, architecture (Shoji screens), and the sharp edge of a chef’s knife. 

Buttons, input fields, image containers, and cards must all utilize 90-degree angles. This structural rigidity provides a clean frame that contrasts beautifully with the organic shapes of food presented in the photography.

## Components

### Buttons
Primary buttons are solid Deep Wood (#3D2B1F) with Cream text (#F9F5F0). Secondary buttons are ghost-style with a 1px Wood border. All buttons have a hover state that subtly shifts the background to Gold or Traditional Red for a momentary "spark."

### Cards
Cards are used primarily for menu items. They feature no borders or shadows; instead, they rely on a clear typographic hierarchy and a fixed-aspect-ratio image (usually 4:5 or 1:1) at the top.

### Lists
Menu lists are handled with a traditional dot-leader or simple wide-spaced layout. The name of the dish is in Noto Serif, while descriptions and prices are in Plus Jakarta Sans.

### Input Fields
Inputs are simple 1px bottom-borders (Deep Wood) with Label-caps floating above. This keeps the forms feeling light and unobtrusive for reservation flows.

### Navigation
The navigation should be sparse. A horizontal top bar with large spacing between links, or a hidden "Zen" menu (overlay) that utilizes full-screen Noto Serif typography.

### Decorative Accents
Incorporate thin vertical lines (referencing hanging scrolls) to separate sections or lead the eye down the page. Use the Traditional Red (#BC2424) for tiny, square badges or "Book Now" flags.