# Shubham ❤️ Nitu — Lavender Wedding Website

Live: https://shubham-nitu-lavender.vercel.app/

## Highlights
- **Standalone single-file build**: All artwork and the calligraphy font are embedded once in `index.html` as deduplicated data URIs (~887 KB).
- **Social link preview**: `og-image.jpg` (1200×630) powers rich WhatsApp, Facebook, and Twitter/X preview cards.
- **Bilingual (Hindi default / English toggle)**: Seamless switching with Great Vibes script headings in English mode.
- **Interactive features**: Ribbon-door reveal with replay option, live countdown with Wedding Day state, centered SVG heart calendar, Google Calendar + `.ics` download, editorial event timeline, venue card with Google Maps link, RSVP flow (supports WhatsApp when `CONFIG.whatsappNumber` is set, plus copy-message & quick-call fallback), and Web Share / copy link.

## Quick Customization
Edit the `CONFIG` block near the top of `index.html`:
- `whatsappNumber`: Country code + digits with no `+` or spaces (e.g. `"918544348149"`).
- `events`: Add `time` or update `date` / `venue` for any ceremony (empty fields hide automatically).
- `venueMapUrl`: Update the Google Maps venue link if needed.
