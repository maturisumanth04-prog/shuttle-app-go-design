# EarlyGo — design source (blue theme)

Mobile + web UI screens for the EarlyGo multi-service transport platform
(public shuttle, corporate employee transport, taxi) for Hyderabad.

## What's here
- `project/*.dc.html` — every screen, one file per artboard (phone 390×844, web 1440×1024).
  These are the source files for the EarlyGo Design canvas.
- `project/canvas.json` — canvas layout: board positions, pages and band titles.

Each `.dc.html` is self-describing: inline styles, an inline `<style>` block, and a
small component script. Screens reference shared assets by `/_blob/<id>` (maps, vehicle
and driver photos) and the canvas runtime `./support.js`; those are supplied by the
Design canvas at render time, so open these inside the canvas rather than as loose files.

## Theme
Palette is the EarlyGo **blue** system — see `THEME.md` for the exact tokens.
The logo is an inline SVG "EarlyGo" wordmark (blue on light surfaces, white on the
dark admin sidebar) so it recolours with the theme instead of being a fixed image.
