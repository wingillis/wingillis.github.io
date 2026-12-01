---
name: Winthrop Gillis
description: Personal site of a computational neuroscientist and ML engineer: science, software, writing and art on one quiet dark-teal page.
colors:
  deep-teal: "#0b3239"
  teal-surface: "#0f3c44"
  code-well: "#072429"
  teal-rule: "#24535b"
  mist-text: "#edf5f2"
  sea-glass-muted: "#9ccbc1"
  aqua-link: "#8fe0d6"
  lagoon-strong: "#55cbd3"
  lagoon-tint: "rgba(85, 203, 211, 0.14)"
  pale-mint-button: "#d5f1d4"
  pale-mint-hover: "#f2fbf1"
  button-ink: "#0a3b40"
  portrait-backdrop: "#608a85"
  white-emphasis: "#ffffff"
typography:
  display:
    fontFamily: "IBM Plex Sans, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "clamp(2.75rem, 2rem + 3.2vw, 4.25rem)"
    fontWeight: 600
    lineHeight: 1.02
    letterSpacing: "-0.03em"
  headline:
    fontFamily: "IBM Plex Sans, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "clamp(2rem, 1.6rem + 1.6vw, 2.5rem)"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  title:
    fontFamily: "IBM Plex Sans, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "1.5625rem"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "-0.01em"
  subtitle:
    fontFamily: "IBM Plex Sans, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "-0.01em"
  lead:
    fontFamily: "IBM Plex Sans, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "1.1875rem"
    fontWeight: 400
    lineHeight: 1.6
  body:
    fontFamily: "IBM Plex Sans, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: "0.005em"
  label:
    fontFamily: "IBM Plex Sans, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 400
    lineHeight: 1.55
  code:
    fontFamily: "IBM Plex Mono, ui-monospace, SF Mono, Menlo, monospace"
    fontSize: "0.875rem"
    fontWeight: 400
    lineHeight: 1.6
rounded:
  sm: "4px"
spacing:
  "1": "4px"
  "2": "8px"
  "3": "12px"
  "4": "16px"
  "5": "24px"
  "6": "32px"
  "7": "48px"
  "8": "64px"
  "9": "96px"
components:
  button-primary:
    backgroundColor: "{colors.pale-mint-button}"
    textColor: "{colors.button-ink}"
    rounded: "{rounded.sm}"
    padding: "0 24px"
    height: "44px"
  button-primary-hover:
    backgroundColor: "{colors.pale-mint-hover}"
    textColor: "{colors.button-ink}"
  button-quiet:
    backgroundColor: "transparent"
    textColor: "{colors.mist-text}"
    rounded: "{rounded.sm}"
    padding: "0 24px"
    height: "44px"
  button-quiet-hover:
    backgroundColor: "{colors.lagoon-tint}"
    textColor: "{colors.white-emphasis}"
  icon-link:
    textColor: "{colors.sea-glass-muted}"
    rounded: "{rounded.sm}"
    size: "44px"
  icon-link-hover:
    backgroundColor: "{colors.lagoon-tint}"
    textColor: "{colors.white-emphasis}"
  nav-link:
    textColor: "{colors.sea-glass-muted}"
    height: "44px"
  nav-link-current:
    textColor: "{colors.mist-text}"
  code-block:
    backgroundColor: "{colors.code-well}"
    textColor: "{colors.mist-text}"
    rounded: "{rounded.sm}"
    padding: "16px 24px"
  inline-code:
    backgroundColor: "{colors.lagoon-tint}"
    typography: "{typography.code}"
  portrait-panel:
    backgroundColor: "{colors.portrait-backdrop}"
    rounded: "{rounded.sm}"
    width: "20rem"
---

# Design System: Winthrop Gillis

## Overview

**Creative North Star: "The Clean Lab Notebook"**

A single deep-teal page that reads like a well-kept notebook: one typeface family, one container, one radius, one accent family, and everything else left out. The site was refined from an earlier noisy dark-teal look (gradients, grain, glass, a halftone portrait canvas) into a crisp system that keeps the teal identity but lets text, code and figures carry the page. Density is comfortable and reading-first; long-form posts, code and data charts are the real content.

Hierarchy comes from size, weight (400 vs 600) and the teal-tinted muted tone, never from decoration. Surfaces are flat and separated by 1px teal rules. The only image of the author is a plain cut-out portrait on a studio-style teal backdrop.

**Key Characteristics:**
- Dark teal ground (`deep-teal`) with near-white mist text and aqua links.
- IBM Plex Sans for everything, IBM Plex Mono for code; both self-hosted.
- One shared container (60rem) for header, footer and home; prose is a centered 37rem column; code and charts break out to a centered 50rem width, tables to at least the column and at most 50rem.
- Flat: 1px rules, no shadows, no gradients, one 4px radius.
- 44px minimum targets; 2px lagoon focus ring.

## Colors

A monochrome teal family with one pale-mint call to action; no secondary hue.

### Primary
- **Aqua Link** (`aqua-link`): body link color. Links carry a 1px underline at 45% opacity of this color, offset 0.2em, which goes solid on hover while the text turns white.
- **Lagoon Strong** (`lagoon-strong`): the active-state color. Focus rings, the current nav item's underline, post-title hover underline, caret. Its 14% tint (`lagoon-tint`) is the only hover fill (icon links, quiet button) and the inline-code background; at 38% it is the text selection.

### Neutral
- **Deep Teal** (`deep-teal`): page background. The one ground for every page.
- **Teal Surface** (`teal-surface`): placeholder fill behind gallery thumbnails only.
- **Code Well** (`code-well`): code block background, darker than the page so code reads as recessed.
- **Teal Rule** (`teal-rule`): every hairline: header and footer borders, list separators, table rows, `hr`, blockquote bar, code block border, quiet button outline, scrollbar.
- **Mist Text** (`mist-text`): body text and headings.
- **Sea-Glass Muted** (`sea-glass-muted`): secondary text: nav items at rest, meta lines, captions, footer, list markers, table header underline.
- **White Emphasis** (`white-emphasis`): `strong`, and the hover state of links, site name and icon links. Currently a literal in the stylesheet, not a custom property.
- **Pale Mint Button / Hover / Button Ink**: the primary button fill, its brighter hover, and its dark teal label.
- **Portrait Backdrop** (`portrait-backdrop`, token `--portrait-bg`): a radial teal gradient behind the cut-out portrait, #a0c4bc behind the head falling to #608a85 and #345654 at the edges, so the photo's natural shoulder shading reads as real light. Never a flat pale panel: it makes the cut-out look pasted on.

### Named Rules
**The Teal-Tinted Muted Rule.** Muted text is `sea-glass-muted`, a teal-tinted tone. Never use a neutral gray for secondary text on this ground.

**The One Accent Family Rule.** Accents are aqua and lagoon only. Pale mint is reserved for the primary button. Do not introduce a second hue.

**The Light Chart Exception.** Plotly charts render on a light panel (#fafbfa) because their figures are authored light; this is the only light surface besides the button. Syntax colors come from the generated github-dark Chroma theme with its background removed so code sits on `code-well`.

## Typography

**Body Font:** IBM Plex Sans (variable, 100 to 700, roman and italic; fallback system-ui, -apple-system, Segoe UI, sans-serif)
**Mono Font:** IBM Plex Mono 400 (fallback ui-monospace, SF Mono, Menlo, monospace)

**Character:** One technical humanist family for display and text, paired with its own mono. Precise without being cold, which suits a scientist who writes code.

### Hierarchy
- **Display** (600, clamp 2.75 to 4.25rem, 1.02, -0.03em): the home page name only.
- **Headline** (600, clamp 2 to 2.5rem, 1.2, -0.02em): page and post `h1`.
- **Title** (600, 1.5625rem, 1.2): prose `h2`.
- **Subtitle** (600, 1.25rem, 1.2): prose `h3` and post-list titles (line-height 1.3 there).
- **Lead** (400, 1.1875rem, 1.6): home introduction paragraphs, capped at 34em.
- **Body** (400, 1.0625rem, 1.65, +0.005em): all prose; `h4`/`h5` use body size at 600.
- **Label** (400, 0.875rem): meta lines (tabular numerals), captions (1.55, max 32rem), footer, the home "Selected papers" heading and paper meta lines.
- **Code** (Plex Mono 400): 0.875rem in blocks, 0.875em inline.

Headings use `text-wrap: balance`; paragraphs, list items and captions use `text-wrap: pretty`.

### Named Rules
**The Two Weights Rule.** Only 400 and 600. Emphasis is weight plus white, not a new size or color.

**The Measure Rule.** Running text never exceeds 37rem (about 70 characters).

## Layout

**One container.** Every page uses the same wrapper: `min(100% - 2 × gutter, 60rem)`, centered, with a fluid gutter of clamp(1rem, 4vw, 2rem). Header, content and footer therefore share one left edge.

**Centered reading column.** On Science, Software, Blog and post pages the page header and prose children are capped at the 37rem measure and centered in the container (margins are set with `margin-block` so the inline `auto` centering is never overwritten). Code blocks and Plotly figures widen to the 50rem `--breakout`, centered on the column. Tables are `fit-content`, at least column width and at most 50rem, and scroll horizontally beyond that. The Art page (`.page--wide`) keeps its heading and intro on the container's left edge because its image grid spans the full container.

**Spacing** follows a 4px-based scale (4, 8, 12, 16, 24, 32, 48, 64, 96px). Pages start 64px below the header (32px on the home page under 48rem); the footer sits 96px below content. Prose `h2` gets 48px above, `h3` 32px; paragraphs and lists 16px below.

**Home** is a two-column grid (copy, then a 15 to 20rem portrait column, 64px gap). Under 48rem it collapses to one column with a 9rem portrait moved above the copy. Below the intro, "Selected papers" lists papers from the `selected_papers` front matter in `content/_index.md`: each is a bold title link with a muted "Venue · Year · Note" line, separated by hairlines. It shows papers only, never skill keywords.

**Header** is a single row (site name left, nav right, min 64px tall) that wraps under 34rem with the nav taking full width.

**Breakpoints:** 48rem (home grid collapse) and 34rem (header reflow).

## Elevation & Depth

Flat. There are no shadows anywhere. Depth is expressed by tone alone: code blocks sit in a darker `code-well`, thumbnails on `teal-surface`, and regions are divided by 1px `teal-rule` hairlines. The quiet button's outline is an inset 1px rule-colored ring, not a shadow.

### Named Rules
**The Hairline Rule.** Separation is a 1px `teal-rule` line or a tonal step. No drop shadows, glows, glass, gradients or grain.

## Shapes

One radius: 4px (`rounded.sm`) for buttons, icon-link hit areas, code blocks, figures, the portrait panel, Plotly frames and gallery tiles. Inline code uses 3px and the focus ring 2px so they sit tight to text. Images are clipped to the radius; the portrait is a 4:5 crop anchored at top center.

## Components

### Buttons
Restrained and solid; there are only two.
- **Shape:** gently squared (4px), min height 44px, 24px horizontal padding, inherits the body font at 600.
- **Primary:** pale mint fill with dark teal ink; hover brightens to near-white mint. 150ms ease-out background transition. Used for the single main action (home "All publications", "Download CV (PDF)").
- **Quiet:** transparent with an inset 1px rule outline and mist text; hover fills with the lagoon tint and turns text white. Used in link rows (CV).
- **Focus:** the global 2px lagoon outline, offset 3px.

### Links
Aqua text, 1px underline at reduced opacity offset 0.2em; on hover text goes white and the underline solid. Post-list titles are the exception: mist text with no underline until hover, when a lagoon underline appears.

### Icon links
Monochrome SVGs (Email, GitHub, LinkedIn, RSS) inlined and filled with `currentColor` at 20px, each in a 44px square hit area with `aria-label` and `title`. Muted at rest; hover turns them white on the lagoon tint. The row is pulled left by 12px so the glyphs, not their hit areas, align to the container edge. Shown in the home actions and the footer of inner pages.

### Navigation
Site name (mist, 600) left; four text links right with 24px gaps. Links are muted at rest, mist on hover; the current section is mist with a 1px lagoon bottom border, marked with `aria-current`. Each link is at least 44px tall.

### Code
Blocks: `code-well` background, 1px rule border, 4px radius, 16px by 24px padding, horizontal scroll, Plex Mono 0.875rem at 1.6. Inline: lagoon-tint chip, 0.875em, 3px radius.

### Figures and media
Full-width images and videos clipped to 4px, with a muted 0.875rem caption (optional 600 title) below, capped at 32rem. Pairs sit in an auto-fit grid (min 14rem, 12px gap). Animated GIFs are shipped as muted looping MP4 with a poster; a script removes autoplay and pauses them under `prefers-reduced-motion: reduce`. Remote images (imgur) carry `referrerpolicy="no-referrer"` and lazy loading.

### Portrait panel
The author's cut-out photo (no background) on a flat `portrait-mint` panel, 4:5, 4px radius, object-position top. Plain: no filters, overlays or canvas effects.

### Post list and gallery
Posts are a measure-wide list, each item separated by a top rule with 24px vertical padding, title at subtitle size and a muted date. The gallery is an auto-fill grid of 16:9 thumbnails (min 14rem, 12px gap) that dim to 85% opacity on hover.

## Do's and Don'ts

### Do:
- **Do** put every page inside the one 60rem container so header, content and footer share a left edge.
- **Do** cap running text at the 37rem measure, centered; let code and Plotly charts break out to the 50rem breakout width.
- **Do** use `sea-glass-muted` (#9ccbc1) for secondary text.
- **Do** underline links with a 1px line in the accent color, offset 0.2em.
- **Do** give every interactive element a 44px minimum target and rely on the global 2px `lagoon-strong` focus ring.
- **Do** render icon links as monochrome inline SVG with `currentColor`, an `aria-label` and a 44px hit area.
- **Do** ship animated GIFs as muted looping MP4 with a poster and reduced-motion handling.
- **Do** add `referrerpolicy="no-referrer"` to remote (imgur) images.
- **Do** separate regions with 1px `teal-rule` hairlines and tonal steps.

### Don't:
- **Don't** add decorative gradients, grain, glass or blur.
- **Don't** add tinted cards or boxed panels around content.
- **Don't** add eyebrow or kicker labels above headings.
- **Don't** use neutral gray for muted text.
- **Don't** add shadows, or a second radius beyond 4px.
- **Don't** apply halftone, canvas or filter effects to the portrait; it stays a plain cut-out on a flat panel.
- **Don't** introduce colored or multi-color brand icons.
- **Don't** use a third font weight or a second typeface family.
