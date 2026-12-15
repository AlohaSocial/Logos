# Aloha Social design guidelines

**Version 1.0 — December 2026.** This document is the complete design
concept for Aloha Social: what the brand is, how the logo is used, and
the colour, type, spacing and component rules that every Aloha surface
(website, apps, directory, documents) follows. The machine-readable
values live in [`../design-tokens.json`](../design-tokens.json) and
[`../aloha-brand.css`](../aloha-brand.css); the visual summary is the
[brand sheet](brand-sheet.png) ([HTML source](brand-sheet.html)).

The short version, as the [brand page](https://aloha.social/brand/) puts
it: **Coral is the action, deep sea is the voice, sand is the room.**

---

## 1. Brand essence

Aloha Social is an open-source social network built around digital
well-being. It brings text, photos, video and Shorts together in a
carefully designed app, connects to the open social web, and keeps
federation complexity out of the way.

The mark is the **@ stamen hibiscus**: a five-petal hibiscus flower
whose centre is an “@” — the address symbol of the fediverse, held
inside a flower of welcome. “Aloha” is a greeting and a way of
treating people; the design should feel the same way.

### Personality

| We are | We are not |
| --- | --- |
| Warm, calm, clearly human | Loud, glossy, or “techy” |
| Serious about the boring parts: privacy, accessibility, legibility | Decorative for decoration’s sake |
| Plain-spoken; things are present and working, in the present tense | Vaporous roadmap-speak |
| Open: published logo files, open fonts, open tokens | A logo redrawn differently on every surface |

### Design principles

1. **Flat first.** Colour, type and hairline borders carry the design.
   No decorative gradients, glass blur, glows or stacked shadows.
2. **One accent at a time.** Coral is the single action/highlight
   colour in any view, used sparingly (roughly ≤ 10 % of a surface).
3. **The same logo everywhere, as published.** Use the files in this
   repository, unaltered. Consistency is the point of a published brand.
4. **Text works without colour.** State is never conveyed by colour
   alone — pair it with words, weight, icon or position.
5. **Accessible by default.** WCAG 2.2 AA contrast, visible focus,
   reduced-motion support, and a dark theme with parity, not an afterthought.
6. **Nothing loads from a third party.** Fonts are self-hosted; the
   logo wordmark is outlines, so it needs no font at all.

---

## 2. Logo system

All text in the SVGs is converted to outlines, so the files look the
same everywhere without needing the Fredoka font installed.

### 2.1 Variants and where they are used

| Variant | File | Use |
| --- | --- | --- |
| Horizontal | `svg/logo-horizontal.svg` | **The default.** Header lockup on light backgrounds (sand, white). |
| Horizontal, on dark | `svg/logo-horizontal-on-dark.svg` | Same geometry, sand wordmark, for deep-sea/dark backgrounds. |
| Stacked | `svg/logo-stacked.svg` | Mark above wordmark, for square or narrow spaces. |
| The mark | `svg/mark.svg` | The @ stamen hibiscus alone: favicon, avatars, small placements. |
| Mark, mono deep | `svg/mark-mono-deep.svg` | One-colour use on light backgrounds (stamps, single-ink print). The @ is cut out, so the background shows through. |
| Mark, mono white | `svg/mark-mono-white.svg` | One-colour use on dark backgrounds. |
| App icon | `svg/app-icon.svg`, `png/app-icon-*.png` | iOS (1024 square, no transparency) and Play listing (512). |
| Android adaptive | `svg/android-adaptive-*.svg` | Foreground/background pair; the mark sits inside the safe zone. |
| Favicon set | `svg/favicon.svg`, `png/favicon.ico`, `png/apple-touch-icon-180.png` | Browser tab and home screen. |
| GitHub | `png/github-avatar-500.png`, `png/github-social-preview-1280x640.png` | Org/repo avatar and social preview. |

Raster exports of the mark and lockups are in `png/` (16 px … 1024 px,
256/512 px lockup heights) for places that cannot use SVG.

### 2.2 Clear space and minimum size

- Keep a minimum clear space of **one quarter of the flower’s width**
  on every side of the logo. Nothing enters that space — no type, no
  edges, no other marks. (On the brand page this is also expressed as
  “equal to the height of the @ symbol”; use whichever is larger.)
- Below about 32 px the @ becomes too small to read and the mark reads
  as a simple flower. That is fine for favicons; for anything a person
  must recognise as Aloha, keep the mark at 32 px or larger.
- Keep the horizontal lockup at least ~24 px high on screen; below
  that, use the mark alone.

### 2.3 Approved backgrounds

- The mark and the light lockup work on **coral, sand, deep sea and
  plain light backgrounds** (white counts as plain light).
- On deep/dark backgrounds, use `logo-horizontal-on-dark.svg`
  (sand wordmark) or `mark-mono-white.svg`.
- For product lockups, set the official logo first, then a hairline
  divider, then the product name in the text face — semibold, sentence
  case, e.g. “Aloha Social │ Directory”. Do not set a product name in
  Fredoka next to the wordmark, and never extend the wordmark itself
  (“Aloha Social Directory” as one drawn wordmark is not a thing).

### 2.4 Don’ts

- Don’t recolour the mark, or swap the coral for an adjacent colour.
- Don’t stretch, rotate, add a shadow or a second outline.
- Don’t put it on a busy photograph, or inside somebody else’s frame.
- Don’t redraw, retype or approximate the wordmark — use the files.
- Don’t add gradients, effects, or animation to the logo itself.

---

## 3. Colour

The brand is three colours, published as they are. Everything else is
derived from them in a disciplined way.

### 3.1 Core palette

| Name | Hex | RGB | Role |
| --- | --- | --- | --- |
| Coral | `#E8604C` | 232, 96, 76 | The flower, actions and accents — what says “press me” (graphic colour, see accessibility note) |
| Deep sea | `#0F4C5C` | 15, 76, 92 | The wordmark, headings and anything that has to be read at length — the voice |
| Sand | `#FBF4EA` | 251, 244, 234 | Backgrounds, the reverse wordmark and breathing room — the room |

### 3.2 Derived scales

Derived by mixing the core colour toward white/black, plus the
published functional steps used on aloha.social:

| Coral (action) | Hex | Deep sea (voice) | Hex | Sand (room) | Hex |
| --- | --- | --- | --- | --- | --- |
| Coral soft tint | `#FBE3DE` | Sea soft | `#E2EDF0` | Canvas (sand) | `#FBF4EA` |
| 75 % toward white | `#F9D7D2` | 90 % toward white | `#E7EDEF` | Surface 2 | `#F7EFE3` |
| 50 % toward white | `#F4B0A6` | 75 % toward white | `#C3D2D6` | Line | `#E9DFD1` |
| 25 % toward white | `#EE8879` | 50 % toward white | `#87A6AE` | Line strong | `#D9CDBA` |
| **Coral (brand)** | **`#E8604C`** | **Deep sea** | **`#0F4C5C`** | 5 % toward black | `#EEE8DE` |
| 15 % toward black | `#C55241` | 25 % toward black | `#0B3945` | 10 % toward black | `#E2DCD3` |
| **Coral, text-safe** | **`#B14330`** | 50 % toward black | `#08262E` | 20 % toward black | `#C9C3BB` |
| **Coral, strong** | **`#963A2B`** | | | | |
| Coral, on dark | `#FFC0B4` | Sea, on dark | `#9ED4E6` | | |

### 3.3 Semantic tokens

Use semantic tokens in products, not raw brand hexes. These are the
values used on aloha.social (light and dark):

| Token | Light | Dark | Meaning |
| --- | --- | --- | --- |
| `canvas` | `#FBF4EA` | `#0D2029` | Page background (sand / deep-sea night) |
| `surface` | `#FFFFFF` | `#132B35` | Cards and panels |
| `surface-2` | `#F7EFE3` | `#17323E` | Raised/inset areas, table headers, code |
| `ink` | `#1C2F37` | `#F4EEE4` | Body text |
| `ink-strong` | `#0F4C5C` | `#FDF8EF` | Headings and emphasis text |
| `muted` | `#5F7078` | `#A0B2B9` | Secondary text, labels, hints |
| `line` | `#E9DFD1` | `rgb(255 255 255 / 0.11)` | Hairline borders |
| `line-strong` | `#D9CDBA` | `rgb(255 255 255 / 0.22)` | Stronger borders, input frames |
| `coral` | `#B14330` | `#EF7A66` | **Action colour for text and buttons** (text-safe step) |
| `coral-strong` | `#963A2B` | `#F5917F` | Hover/pressed action, strong emphasis |
| `coral-brand` | `#E8604C` | `#EF7A66` | The mark and large graphics only (see §3.4) |
| `coral-on-dark` | `#FFC0B4` | `#FFC0B4` | Coral-tinted text/icons on deep sea |
| `coral-soft` | `#FBE3DE` | `rgb(232 96 76 / 0.16)` | Coral-tinted backgrounds (badges, notices) |
| `sea` | `#0F4C5C` | `#9ED4E6` | Links and sea-coloured elements |
| `sea-soft` | `#E2EDF0` | `rgb(158 212 230 / 0.14)` | Sea-tinted backgrounds |

Fixed brand values that never remap: `sand = #FBF4EA`,
`deepsea = #0F4C5C`.

Status colours (success/warning/error/info) are **not** brand colours.
Derive them per product from text-safe steps, always paired with words
or icons, never colour alone. Coral-strong may double as the error
emphasis only where it cannot be confused with a brand action.

### 3.4 Accessibility (measured)

Contrast ratios (WCAG relative luminance):

| Pair | Ratio | Verdict |
| --- | --- | --- |
| Ink `#1C2F37` on sand | 12.73 : 1 | AAA |
| Deep sea `#0F4C5C` on sand / white | 8.71 / 9.51 : 1 | AAA |
| Sand `#FBF4EA` on deep sea | 8.71 : 1 | AAA |
| Muted `#5F7078` on sand / white | 4.72 / 5.15 : 1 | AA (secondary text only) |
| Coral text `#B14330` on white / sand | 5.65 / 5.18 : 1 | AA |
| White on coral text `#B14330` (primary button) | 5.65 : 1 | AA |
| **Coral brand `#E8604C` on white / sand** | **3.38 / 3.10 : 1** | **Large/graphic only — fails AA for body text** |
| Coral strong `#963A2B` on white | 7.15 : 1 | AAA |
| Coral on dark `#FFC0B4` on deep sea | 6.09 : 1 | AA |
| Ink dark `#F4EEE4` on canvas dark `#0D2029` | 14.49 : 1 | AAA |
| Sea dark `#9ED4E6` on canvas dark | 10.36 : 1 | AAA |
| Coral dark `#EF7A66` on canvas dark | 6.09 : 1 | AA |
| Muted dark `#A0B2B9` on canvas dark | 7.62 : 1 | AAA |

Rules that follow from the numbers:

- Brand coral `#E8604C` is a **graphic** colour: the mark, large
  accents, charts. Never body text, never small button labels.
- Anything textual in coral uses the text-safe step `#B14330`
  (light) / `#EF7A66` (dark).
- `muted` passes AA-normal only just — use it for secondary text,
  labels and hints, not for essential small print.
- Deep sea and ink are safe for reading at length at any size.

### 3.5 Proportion

A typical screen is mostly sand/white room, with deep-sea text and
structure, and coral as the single accent (rule of thumb: ≤ 10 % of
the surface). If everything is coral, nothing is an action.

---

## 4. Typography

Three open faces (SIL Open Font License), self-hosted — never loaded
from a third-party origin.

| Face | Used for | Weights |
| --- | --- | --- |
| **Fredoka** | Wordmark (as outlines in the logo files) and headings on the main website | 300–700 |
| **Public Sans** | Body copy and interface text | 100–900 |
| **IBM Plex Mono** | Labels, code, data, serials and counters | 400–600 |

Notes:

- Because the logo SVGs carry the wordmark as outlines, Fredoka does
  **not** need to be installed (or loaded) to use the logo correctly.
- Products that cannot ship the webfonts fall back to the system sans
  stack (`system-ui, -apple-system, "Segoe UI", Roboto, …`) and system
  mono — the layout must survive the fallback.
- Headings are sentence case. The wordmark is the exception: it is
  drawn lowercase (“aloha social”) and is never retyped.
- Numbers/serials in data use tabular figures where the face supports them.

### Type scale (reference)

| Style | Face / weight | Size | Line-height | Tracking |
| --- | --- | --- | --- | --- |
| Display | Fredoka 600 | 2.6rem (42px) | 1.12 | −0.03em |
| H1 | Fredoka 600 / Public Sans 700 | 2.15–2.4rem | 1.15 | −0.02em |
| H2 | Fredoka 600 / Public Sans 700 | 1.35–1.5rem | 1.2 | −0.015em |
| Lead | Public Sans 400 | 1.1–1.15rem | 1.55 | 0 |
| Body | Public Sans 400 | 1rem (16px) | 1.6 | 0 |
| Small | Public Sans 400 | 0.85–0.9rem | 1.5 | 0 |
| Eyebrow/label | IBM Plex Mono 600, uppercase | 0.7–0.8rem | 1.3 | +0.08em |
| Code | IBM Plex Mono 400 | 0.85–0.9rem | 1.5 | 0 |

---

## 5. Spacing, layout, surfaces

### 5.1 Spacing scale

4 px base: `4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96` (0.25rem
steps). Sections breathe: page sections use 64–80px of vertical
padding on the marketing site; inside a product, headings carry the
rhythm (H2 top margin ≈ 1.6em) instead of extra wrappers.

### 5.2 Widths (one system everywhere)

| Token | Value | Use |
| --- | --- | --- |
| `--width-page` | `72rem` (1152px) | Outer container: header, main and footer share it, so edges always line up |
| `--width-read` | `46rem` (736px) | Reading column: prose, lead paragraphs, forms, notices |
| Gutter | `clamp(1rem, 4vw, 2rem)` | Horizontal page padding inside the container |

The curator console uses the same `--width-page` for its content
column next to the sidebar. Auth/login cards are the one deliberate
exception: a centred narrow card (~30rem).

### 5.3 Radii, borders, shadows

| Token | Value | Use |
| --- | --- | --- |
| `--radius-small` | 6px | Buttons and inputs in products |
| `--radius` | 10px | Cards and panels in products |
| Marketing cards | 16px (1rem) | Large cards on aloha.social |
| Pills | 999px | Badges, segmented controls, marketing buttons |
| Border | 1px `line` | Hairlines everywhere; `line-strong` for inputs/outlines |
| Shadow | `0 1px 2px rgb(15 76 92 / 0.06)` | The one shadow. No stacked, coloured or glowing shadows |

Focus is always visible: `3px solid coral` outline with 2px offset
(text-safe coral), or an equivalent coral ring on inputs.

---

## 6. Components

### Buttons

| Variant | Appearance | Use |
| --- | --- | --- |
| Primary | Coral (text-safe `#B14330`, hover `#963A2B`), white text | The one main action per view |
| Sea | Deep sea background, white/sand text | Secondary solid action (e.g. console submit, “Filter”) |
| Outline | 1px `line-strong`, ink text; hover: coral border + text | Secondary actions next to a primary |
| Quiet | Text only; hover turns coral | Tertiary links/actions |

White on brand coral `#E8604C` is only 3.38:1 — buttons therefore use
the text-safe coral step, exactly like `.btn-primary` on aloha.social.
One primary button per view; if two actions compete, one becomes outline.

### Cards and panels

`surface` background, 1px `line` border, product radius 10px
(marketing 16px), padding 16–24px. Hover (where interactive) changes
**border colour only** — no lift, no growing shadow. Group related
facts in one card instead of scattering one-fact boxes.

### Badges and pills

Soft tint background (`coral-soft`, `sea-soft`, status tints) with
text-safe shade text and a small dot or icon. Colour is never the only
signal: the label text always says what the badge means.

### Forms

Labels above fields, semibold; inputs on `surface` with hairline
`line` borders; focus = sea border + coral ring/outline; hints in
`muted`; errors in coral-strong **with text**, never colour alone.
Required/optional state is written out (“(required)” / “(optional)”),
not just an asterisk.

### Tables

Header row on `surface-2` with small uppercase muted labels; hairline
row separators; tabular figures; numeric columns right-aligned.
Wrap wide tables in a bordered, horizontally scrollable container with
the same radius as cards.

### Navigation

Text links on the page background. Hover and the current page use
**the same** single underline: 2px deep-sea bottom border (the current
page additionally semibold). Never combine a text underline *and* a
border underline — that is the double-line bug this rule exists to
prevent. In product sidebars the current item is a filled coral pill
instead, with the label in text.

### Notices and facts

Notices: soft-tint background, 3–4px coloured left border, icon/text
together. Fact lists: small muted label above or beside a normal-weight
value, grouped logically (“Signing up” before “Your account”, operator
facts together) — decision-relevant facts (places, signup mode, wait)
also appear in a summary strip at the top of a server page, not only
in the sidebar.

---

## 7. Iconography

- Inline SVG on a 24px grid, stroke-based: `fill: none`,
  `stroke: currentColor`, stroke-width 2, round caps and joins
  (as in the website’s `icon.html` partial).
- Default rendered size 16px (`size-4`); 20px for standalone buttons.
- Decorative icons are `aria-hidden`; icons that carry meaning get a
  text label or `aria-label`.
- No emoji as icons, no icon fonts, no raster icons, no filled novelty
  icons next to stroke icons.

## 8. Imagery and illustration

- Warm, natural light and real people/communities; sand and deep-sea
  tones occur naturally in such scenes — don’t grade images into
  brand duotone.
- No busy photographs behind the logo (see §2.4), no glossy 3D renders,
  no generic stock/AI sheen. Screenshots of the real product, plainly
  framed, beat illustrations of imagined ones.
- Pattern/texture, if any, is flat sand/sea geometry — never gradients.

## 9. Motion

- State changes only: colour/border transitions of 120–200ms ease.
- No decorative animation, parallax, or animated logo treatment.
- `prefers-reduced-motion` disables transitions/animations entirely.

## 10. Accessibility checklist

- WCAG 2.2 AA contrast for text (§3.4), including in dark mode.
- Visible focus everywhere (§5.3); never remove outlines without a replacement.
- Interactive targets at least 24×24 CSS px (WCAG 2.2 AA minimum),
  aim larger (≈40px) for primary touch targets.
-Colour-independent state: labels, weight, position or icon + text.
- Dark theme is a first-class token set (§3.3), with the on-dark logo
  variant (§2) — not an inverted afterthought.
- Reduced motion respected (§9); content survives disabled JavaScript
  (progressive enhancement).

## 11. Voice

Short, plain sentences; present tense for features that exist
(“Native apps are available”, not “will be”). Branding is
**Aloha Social** / “your Aloha”. Boilerplate and the one-line pitch
live in the website’s `data/reasons.json` and are reproduced in
appendix A so press material stays in sync with this repository.

## 12. Assets, tokens and governance

- This repository is the source of truth for logo files. **Do not
  rename published files** — websites and apps link to these paths.
- SVG text is outlines on purpose; keep it that way so the logo needs
  no font installed.
- `design-tokens.json` and `aloha-brand.css` are the machine-readable
  form of §3/§4/§5. When a token changes, change it here first, then
  in the products (aloha.social `assets/css/input.css`, directory
  `site.css`/`console.css`).
- New files follow the existing layout: `svg/` (vector masters),
  `png/` (raster exports, named by pixel size/height), `docs/`
  (guidelines and specimens).
- Propose brand changes as a pull request with the rendered result
  attached (e.g. an updated brand sheet), the way logo changes are
  reviewed on the brand page.

## Appendix A — Boilerplate

> Aloha Social is a fully open-source social network you run on your
> own server. It brings posts, photos, Shorts and video channels
> together in one carefully designed app, on infrastructure the
> organisation controls. Native apps are available for Android and
> Apple platforms, alongside the web app. The software includes no
> advertising or third-party tracking code, and engagement counts are
> hidden by default. The personalised For You feed explains
> recommendations and gives readers controls over feedback and
> consented learning. Posts stay on servers the organisation runs,
> next to its files, calendar and chat. Aloha is fully open source
> and designed with care.

One line: *Aloha Social is an open-source social network built around
digital well-being. It brings text, photos, video and Shorts together
in a carefully designed app, connects to the open social web, and
keeps federation complexity out of the way.*

## Appendix B — File inventory

Vectors (`svg/`): `logo-horizontal`, `logo-horizontal-on-dark`,
`logo-stacked`, `mark`, `mark-mono-deep`, `mark-mono-white`,
`favicon`, `app-icon`, `app-icon-rounded`, `android-adaptive-foreground`,
`android-adaptive-background`, `github-social-preview`.

Rasters (`png/`): mark at 16/32/48/64/128/192/256/512/1024 px,
lockups at 256/512 px height (light and on-dark), stacked at
256/512 px height, mono marks at 256/512 px, app icons at
512/1024 px, `apple-touch-icon-180`, `favicon.ico`, GitHub avatar
and social preview.

Concept documents: this file (`docs/design-guidelines.md`),
[`design-tokens.json`](../design-tokens.json),
[`aloha-brand.css`](../aloha-brand.css), and the visual
[brand sheet](brand-sheet.png) (source: `docs/brand-sheet.html`).
