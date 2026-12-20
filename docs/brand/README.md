# Mindboon logo package

## Developer quick start

This package follows the current Mindboon app implementation. Its web symbols
and live-text composition supersede the corresponding original logo exports
and instructions. Use the same composition on the private-beta landing page.

1. Extract `mindboon_logo_package.zip`.
2. Read `LANDING_PAGE_BRIEF.md` for the private-beta page scope and suggested copy.
3. From inside the extracted `mindboon_logo_package` folder, run
   `python3 -m http.server 8080 --bind 127.0.0.1` and open
   `http://127.0.0.1:8080/examples/` to preview both logo sizes and themes.
4. Copy the logo markup from `examples/index.html`, the reusable styles from
   `examples/logo.css`, and the required symbols and font into your project.
   Update asset URLs to match their destination. The example uses plain HTML/CSS
   and a small theme selector; it has no build step or external network requests.

Package contents:

- `symbol/`: current app SVGs, in light/dark and standard/small/micro variants.
- `app-icon/`: current 1024 px SVG masters and 180/192/512 px PNG exports.
- `primary/`: original outlined horizontal and stacked lockups, unchanged.
- `monochrome/`: original monochrome symbols and lockups, unchanged.
- `fonts/`: the app's Inter variable Latin webfont and its SIL Open Font License.
- `examples/`: reusable logo CSS, a visual reference page and preview-only CSS.
- `LANDING_PAGE_BRIEF.md`: identity, minimal page scope and suggested copy.
- `MANIFEST.txt`: exact file list and provenance.

This file is the canonical logo guide; the ZIP contains an identical `README.md`.

## Core identity

The logo combines a sequence of crisp vertical slices with a resolved semicircle.
The wordmark is lowercase `mindboon` set in Inter SemiBold and has been converted
to vector paths in the supplied formal lockup SVGs. Product UI and the landing
page use the approved live-text composition described below.

## Theme variants

### Ice slate / light

- Background reference: `#EDF4F6`
- Wordmark: `#16252C`
- Semicircle: `#2A7288`
- Slice progression: `#D6DEE2`, `#A6B6BE`, `#738791`

### Slate dusk / dark

- Background reference: `#162128`
- Wordmark: `#EDF5F7`
- Semicircle: `#66A6BC`
- Slice progression: `#33454F`, `#58707B`, `#82A4B0`

## Responsive symbol rules

- 32 px and above: `standard` — 3 slices
- 20–31 px: `small` — 2 slices
- 16–19 px: `micro` — 1 slice

These thresholds refer to the rendered SVG box width in CSS pixels. Do not
simply scale the 3-slice mark into the micro range; use the dedicated asset.
The live-text product logo below has an explicit exception: use the standard
geometry at both approved sizes, including the 30 px app-bar symbol box.

## Lockups

- Live-text composition: default for product UI and web marketing, including the private-beta landing page.
- Horizontal outlined lockup: for documents and formal brand placements where the outlined wordmark remains comfortably legible.
- Stacked lockup: secondary option for centered compositions, onboarding and brand moments.
- Symbol-only: app icon, avatar, compact UI and favicon contexts.

### Live-text web logo

Use the same horizontal composition in the app bar, launch screen and sign-in
screen and on the landing page: the appropriate theme symbol to the left of a
live-text wordmark, vertically centered. Scale the entire composition uniformly
between placements.

- Use the `standard` symbol geometry.
- Set lowercase `mindboon` in Inter SemiBold (`600`).
- Use `-0.03em` letter spacing and a unitless line height of `1.2`.
- Use the approved wordmark color for the active theme.
- Set the symbol's SVG box width to 1.5× the wordmark font size, preserving its aspect ratio.
- Set the symbol-to-wordmark gap to 0.375× the wordmark font size (0.25× the SVG box width).
- Preserve an accessible text or link label even when the symbol is decorative.
- Use the default cursor for a static logo and a pointer when it is a link.

| Placement                    | Wordmark font size |
| ---------------------------- | ------------------ |
| App bar                      | `1.25rem`          |
| Launch and sign-in screens   | `2rem`             |
| Landing-page header          | `1.25rem`          |
| Standalone landing-page logo | `2rem`             |

At a 16 px root font size, the app-bar symbol box is 30 px wide with a 7.5 px
gap; the launch/sign-in symbol box is 48 px wide with a 12 px gap. These are SVG
box dimensions, not visible artwork dimensions. Keep the typography, symbol
proportions and spacing consistent across both sizes.

Load Inter before relying on the final wordmark appearance. The package includes
the same Latin variable WOFF2 used by the app; `examples/logo.css` declares it as
`Inter Variable` at weights 100–900 and renders the wordmark at 600. Preserve the
included font license when redistributing the font. Additional character sets
need their corresponding Inter font subsets.

This is an approved web composition, not a replacement for the formal
outlined lockups in brand documents or large-format placements.

### Web symbol view box

All six files in `symbol/` match the deployed app assets exactly. They preserve
the original 168-unit symbol geometry inside `viewBox="32 32 192 192"`, so the
visible mark occupies 87.5% of its SVG box. This tighter view box is approved for
both the live-text web logo and standalone web symbols, including favicons.

Use the supplied view box as-is. Do not restore the original 256-unit view box
or apply a second crop. Do not change the internal geometry, slice spacing or
colors. The formal outlined lockups and monochrome assets retain their original
geometry and view boxes; app-icon masters keep their full 1024-unit square.

### Browser favicons

Use the dedicated responsive symbol geometry at each target size: `micro` at
16–19 px, `small` at 20–31 px and `standard` at 32 px and above.

Use the same tightly framed web symbols; no additional favicon crop is needed.
Declare matching `sizes` and light/dark `media` values on favicon links, as shown
in `examples/index.html`. Favicons follow the browser/system color scheme;
the on-page logo follows the selected page theme, falling back to the system.

## Clear space

Keep at least 0.25× the visible symbol diameter of clear space outside the
complete lockup or standalone mark. For tightly framed web symbols, surrounding
layout supplies any clear space not already present inside the SVG box; do not
expand the view box. The prescribed gap inside the live-text logo is fixed by
the composition rules above. For favicons, browser chrome supplies separation.

## Monochrome

Use the monochrome assets when tonal slice differentiation is unavailable.
The geometry and transparent gaps preserve the concept without relying on color.

## App icon

The app-icon masters are full 1024×1024 squares. Do not pre-round the corners;
the platform mask should control the final shape. Export PNG renditions only at
the sizes required by the target platform, such as 180 px for Apple touch icons
and 192 px or 512 px for installable web apps.

## File-format guidance

- Use SVG symbols in product UI and browser favicons.
- Use live Inter SemiBold text for the approved product and landing-page logo composition.
- Use the outlined SVG wordmark for formal horizontal and stacked lockups.
- Use PNG only where a platform or installation surface requires a raster app icon.
- Do not rasterize ordinary interface wordmarks.

## Avoid

- Mixing the light-theme semicircle with the dark-theme slice palette, or vice versa.
- Recoloring individual slices independently.
- Changing the equal-width slice system in the standard mark.
- Adding blur, glow, shadows or outlines to the core logo.
- Re-typesetting the wordmark outside the approved web composition.
- Using a weight other than Inter SemiBold (`600`) for the live web wordmark.
- Applying the web-symbol crop to app-icon masters or formal lockups.
