# DESIGN.md — Clean Minimal (Light)

## Overview
A calm, professional, single-accent personal site. The design favors generous
whitespace, restrained color, and clear typographic hierarchy so the content —
not the chrome — carries the page. The result reads as an academic / engineering
portfolio: trustworthy, legible, and quiet.

## Key Characteristics
- **Light surfaces:** pure white canvas (`#ffffff`) with a soft gray surface (`#f7f7f8`) for chips and call-out blocks.
- **One confident accent:** a single blue (`#2563eb`) for links, primary buttons, and section eyebrows. No competing colors.
- **Charcoal type:** body text in near-black (`#1a1a1a`) with muted gray (`#6b6b72`) for secondary metadata.
- **Soft geometry:** 10px corner radius on cards/buttons, 1px hairline borders (`#e6e6e8`), and very subtle shadows only on the hero portrait.
- **Type:** Inter (300–700). Tight letter-spacing on headings, relaxed 1.65 line-height on body.

## Layout
- Sticky translucent top navigation with blur, linking to every section.
- Centered single-column content, max width 880px.
- Sections separated by hairline rules with an uppercase "eyebrow" label above each heading.
- Cards for projects; chips for skills; two-column lists where space allows.

## Color Palette
| Token       | Value     | Use                          |
|-------------|-----------|------------------------------|
| bg          | `#ffffff` | page background              |
| surface     | `#f7f7f8` | chips, AI-usage block        |
| border      | `#e6e6e8` | hairlines, card borders      |
| text        | `#1a1a1a` | body text, headings          |
| muted       | `#6b6b72` | metadata, secondary text     |
| accent      | `#2563eb` | links, primary CTAs, eyebrow |
| accent-weak | `#eaf0fe` | ghost-button hover           |

## Responsiveness & Accessibility
- Mobile breakpoint at 720px: hamburger menu, stacked hero, single-column grids.
- Smooth in-page scrolling with scroll-padding so anchors clear the sticky nav.
- Semantic landmarks (`header`, `main`, `section`, `footer`), descriptive alt text, and labeled controls.
