# Mindboon — private-beta landing page

> Historical reference from the original logo package. The copy and metadata
> requirements below have been superseded. The current page uses “Focus on
> demand”, the title “Mindboon”, and no explanatory paragraph or description
> metadata. See [the project README](../../README.md) for the current setup and
> [the page source](../../src/pages/index.astro) for the current content.

## Identity

Mindboon is a quiet, precise tool for focus, with guided Focus Boost and Focus
Reset sessions that adapt as people use it. Its guiding idea is “the silent
instrument”: useful, carefully made and unobtrusive.

The voice is calm, direct, encouraging and non-judgmental. Use short, plain
sentences. Avoid productivity hype, competitive framing, clinical claims,
intelligence scores or promises of cognitive improvement.

## Smallest useful page

One responsive static page at `https://mindboon.com`:

- The same live-text Mindboon logo as the app; see `README.md` and `examples/`.
- One headline and one explanatory sentence.
- A clear “Private beta” status.
- One sign-in link for invited users to `https://app.mindboon.com`.

Keep the page to one content column with generous whitespace. Use the 32 px
standalone logo if there is no header; use the 20 px version for a header.
No feature grid, pricing section, waitlist form, account creation or animation
is needed for this beta page. Sign-in remains in the app.

## Suggested copy

> **A little space for focus.**
>
> Explore guided Focus Boost and Focus Reset sessions that adapt as you use them.
>
> Mindboon is currently in private beta.
>
> **Have an invitation? Sign in**

Link “Have an invitation? Sign in” to `https://app.mindboon.com`.

## Visual direction

Default to the app's Ice slate light palette:

| Role             | Color     |
| ---------------- | --------- |
| Page background  | `#EDF4F6` |
| Optional surface | `#FAFDFD` |
| Primary text     | `#16252C` |
| Secondary text   | `#485C66` |
| Accent           | `#2A7288` |

Use Inter, restrained typography and a single teal accent. Body copy is 16 px
with a 24 px line height; use a 28–36 px semibold headline. Use 16–20 px side
padding on mobile and keep the text column readable on desktop. Avoid decorative
illustrations, gradients, shadows and extra brand colors. Keep native controls,
keyboard navigation and visible focus.

The logo example supports light, dark and system themes for reference. A
light-only beta landing page is sufficient; it does not need a theme picker.

## Implementation notes

- Serve actual HTML containing the page copy, title, description and sign-in link.
- Set the document title to `Mindboon — Private beta` and use the explanatory
  sentence as the page description.
- Copy the supplied web-symbol SVGs without changing their view boxes. The
  original outlined lockups are alternatives for formal brand placements;
  use the live-text composition for this landing page.
- Self-host the bundled Inter Latin font and retain `fonts/INTER-LICENSE.txt`.
- Use the supplied responsive SVG symbols for browser favicons.
- If PostHog is included, use the app's existing public project settings with
  `cross_subdomain_cookie: true` and `persistence: 'localStorage+cookie'` so visitor
  identity carries into the app. Obtain those settings from the app owner; this
  package contains no analytics configuration or account credentials.

## Ready to hand over

Check the page at 320 px and desktop widths, verify the logo/font load, and
confirm the sign-in link opens the app. Verify visible keyboard focus and that
any favicon variants match the browser's color scheme. The page should work
without JavaScript except for optional analytics.
