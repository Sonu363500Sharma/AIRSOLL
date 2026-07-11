# AIRSOLL — Industrial Air Systems (single-file website)

A single self-contained HTML file (`airsoll.html`) for a fictional
industrial air compressor brand, AIRSOLL. All CSS and JavaScript are
inlined directly in the file — no external stylesheet or script files, no
build step. It's a one-page site with anchor navigation (Home, Products,
About, How We Build, Contact).

## What's inside `airsoll.html`

- Sticky header with a mobile nav toggle and scroll-based active-link
  highlighting
- Hero with an animated SVG pressure-gauge graphic
- Six product family sections with specs (screw, PM VSD, oil-free screw,
  portable diesel, piston, air treatment)
- Spare parts / aftercare section
- Industries served
- About section with a company timeline
- "How we build" four-stage process section
- Contact section with a front-end-only enquiry form

## Notes

- All copy, layout, palette, icons (inline SVG) and structure were written
  from scratch — nothing copied from any other site.
- Fonts (Space Grotesk, IBM Plex Sans, IBM Plex Mono) load from Google
  Fonts via a `<link>` tag in the `<head>` — an internet connection is
  needed for the intended look, though the page still works without it
  using system font fallbacks.
- The contact form is front-end only — it shows a confirmation message on
  submit but isn't wired to send anywhere. Connect it to a real form
  backend or email service before using it live.
- All contact details, stats and company history are placeholders —
  replace with your real information before publishing.

## Running it

Just open `airsoll.html` in any browser — double-click it, no server or
build step required.
