---
name: Sovereign Reserve
colors:
  surface: '#0b1326'
  surface-dim: '#0b1326'
  surface-bright: '#31394d'
  surface-container-lowest: '#060e20'
  surface-container-low: '#131b2e'
  surface-container: '#171f33'
  surface-container-high: '#222a3d'
  surface-container-highest: '#2d3449'
  on-surface: '#dae2fd'
  on-surface-variant: '#bccac0'
  inverse-surface: '#dae2fd'
  inverse-on-surface: '#283044'
  outline: '#87948b'
  outline-variant: '#3d4a42'
  surface-tint: '#68dba9'
  primary: '#68dba9'
  on-primary: '#003825'
  primary-container: '#25a475'
  on-primary-container: '#00311f'
  inverse-primary: '#006c4a'
  secondary: '#4edea3'
  on-secondary: '#003824'
  secondary-container: '#00a572'
  on-secondary-container: '#00311f'
  tertiary: '#4cd7f6'
  on-tertiary: '#003640'
  tertiary-container: '#009eb9'
  on-tertiary-container: '#002f38'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#85f8c4'
  primary-fixed-dim: '#68dba9'
  on-primary-fixed: '#002114'
  on-primary-fixed-variant: '#005137'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#acedff'
  tertiary-fixed-dim: '#4cd7f6'
  on-tertiary-fixed: '#001f26'
  on-tertiary-fixed-variant: '#004e5c'
  background: '#0b1326'
  on-background: '#dae2fd'
  surface-variant: '#2d3449'
typography:
  headline-xl:
    fontFamily: Manrope
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-xl-mobile:
    fontFamily: Manrope
    fontSize: 30px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.015em
  headline-lg:
    fontFamily: Manrope
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.015em
  headline-lg-mobile:
    fontFamily: Manrope
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Manrope
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
  label-lg:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-md:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Hanken Grotesk
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 14px
    letterSpacing: 0.04em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-mobile: 1rem
  margin: 2rem
  margin-mobile: 1rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2rem
---

## Brand & Style
The design system articulates an ultra-refined private banking aesthetic, tailored for high-trust financial planning and emergency reserve architecture. It balances the discretion of institutional wealth management with modern digital clarity. The visual language evokes solvency, precision, and enduring calm—counteracting the anxiety often associated with liquidity and financial resilience.

Drawing from modern architectural minimalism and disciplined technical interfaces, the system combines structured, hairline borders with rich, dark canvas tiers and controlled emerald luminescence. Interactions are weighted, deliberate, and free of extraneous ornamentation.

## Colors
The color palette relies on deep oceanic slates paired with prestigious emerald accents to signal stability and capital growth. 

- **Canvas & Surface Tier:** Root canvas uses `#0F172A` (Slate 900). Elevated card structures sit on `#1E293B` (Slate 800), with interactive controls and active hover wells layered onto `#334155` (Slate 700).
- **Primary & Accent:** Primary actions and critical financial milestones utilize the deep emerald `#059669`, with `#10B981` (Emerald 500) and soft neon emerald `#34D399` reserved for live progress gauges, positive delta indicators, and focused rings. Secondary data metrics lean into muted cyan (`#06B6D4`), while warning thresholds and educational milestones utilize a restrained amber (`#F59E0B`).
- **Typography & Content:** High-emphasis data points and headlines command crisp readability with `#F8FAFC` (Slate 50). Supporting labels, metadata, and secondary captions sit at `#94A3B8` (Slate 400). Subdued structural hairlines leverage `#334155` at 50% opacity.

## Typography
Typographic hierarchy pairs the geometric stability of **Manrope** for primary headers with the technical, razor-sharp neutrality of **Hanken Grotesk** for long-form data, form labels, and operational metadata.

All currency representations, reserve calculations, run-rate counters, and numeric tables must strictly enforce `font-feature-settings: "tnum" 1` (tabular figures) to eliminate layout jitter during calculations and slider manipulation. Headline weights remain lean (600–700) to maintain an understated, executive atmosphere rather than an aggressive commercial display.

## Layout & Spacing
The layout adheres to a fixed-max-width 12-column system (capped at 1280px) on desktop to prioritize density and glanceable telemetry, transitioning to an 8-column layout on tablet, and a single-column stacked layout on mobile.

- **Desktop (1024px+):** 12 columns, 24px (`1.5rem`) gutters, and dynamic horizontal margins anchoring the content centrally. Calculators and projection dashboards sit side-by-side in asymmetrical 7:5 splits.
- **Tablet (768px - 1023px):** 8 columns, 24px gutters, 32px outer canvas margins. Secondary breakdown cards compress into 2-column grids.
- **Mobile (< 768px):** 4-column flow with 16px (`1rem`) margins and gutters. Financial projection results lock into sticky bottom summaries.

## Elevation & Depth
Depth is established primarily through architectural tonal layering rather than heavy ambient occlusion. Surfaces never hover ungrounded; each container rests on a slightly darker tier to construct perceived solidity.

- **Level 0 (Canvas):** `#0F172A`, completely non-reflective.
- **Level 1 (Cards & Data Panels):** `#1E293B`, framed with a precise 1px stroke of `rgba(51, 65, 85, 0.5)`. Shadows are virtually non-existent at rest: `0 1px 3px rgba(0, 0, 0, 0.3)`.
- **Level 2 (Modals, Overlays & Active Calculator Sliders):** `#1E293B` raised with an ambient drop: `0 12px 24px -4px rgba(2, 6, 23, 0.6)`.
- **Luminescent Accentuation:** Key metric highlights, focused inputs, and completion milestones project a subtle emerald haze using `0 0 20px -4px rgba(16, 185, 129, 0.15)`. No loud neon blooms; glow is strictly diffused and low-key.

## Shapes
To project institutional trust, high-end solvency, and rigorous order, the shape language utilizes tight, structural geometry (roundedness level `1`). 

- Default elements (buttons, inputs, select fields) implement `0.25rem` (4px) corner radii.
- Medium containers and cards adopt `0.5rem` (8px).
- Large dashboard sections and parent modals cap at `0.75rem` (12px).
Pill shapes are banned except for micro status tags and allocation pills, reinforcing an engineered, balance-sheet aesthetic.

## Components

### Buttons
- **Primary:** Solid `#059669` background with `#F8FAFC` typography, 4px border radius, 0.5px subtle top highlight border (`rgba(255, 255, 255, 0.15)`). Hover shifts to `#10B981` with an ultra-soft emerald glow.
- **Secondary:** Transparent background with a 1px border of `#334155`. Hover transitions to `#1E293B` background and `#F8FAFC` text color.
- **Ghost:** Borderless with `#94A3B8` text, transitioning to `#F8FAFC` on hover with a `#1E293B` background fill.

### Metric Cards
Structured on `#1E293B` with 1px border in `#334155` (50% opacity). Padding is standard `1.5rem` (`space-lg`). The metric value must be rendered in `headline-lg` with `font-feature-settings: "tnum" 1`. A secondary badge sits in the top-right corner indicating runway in months (e.g., "6.0 meses").

### Input Fields & Steppers
- Height: 44px. Background: `#0F172A`. 
- Border: 1px solid `#334155`. Text: `#F8FAFC`.
- Focus state: Border transitions to `#10B981` with an inner ring `box-shadow: 0 0 0 1px #10B981`.
- Currency prefix (`R$`) is fixed in `#94A3B8`, with input values aligned to tabular numbers.

### Range Sliders (Reserve Calculators)
- Track: 4px height, `#334155` filled up to the current value with `#10B981`.
- Thumb: 16px square with 4px border radius (`roundedness: 1`), filled with `#F8FAFC`, surrounded by a 2px border in `#059669`. No circular bubbly thumbs.

### Badges & Status Chips
Small, compact elements with 4px border radius. 
- **Solvent / Target Reached:** Background `rgba(16, 185, 129, 0.1)` with 1px border `rgba(16, 185, 129, 0.3)` and `#34D399` text.
- **Educational / Cautionary:** Background `rgba(245, 158, 11, 0.1)` with 1px border `rgba(245, 158, 11, 0.3)` and `#FBBF24` text.

### Checkboxes & Radio Controls
- Square 16px boxes with 2px corners (`roundedness: 1`).
- Default: `#0F172A` background with 1px `#334155` border.
- Checked: `#059669` fill with crisp white checkmark icon; no rounded pill radios—radios use an inner diamond or square pip to uphold the structured architectural motif.