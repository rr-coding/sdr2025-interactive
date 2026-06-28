# Strategic Defence Review 2025 — Interactive Summary

An unofficial, interactive scrollytelling web experience distilling the UK **Strategic Defence Review 2025: Making Britain Safer — secure at home, strong abroad** into 15 animated full-screen stages.

## ⚠ Unofficial Summary

This is an **unofficial interactive summary**, not the official publication. It deliberately omits large amounts of the source document. For the complete and authoritative text, read the [full Review on GOV.UK](https://www.gov.uk/government/publications/the-strategic-defence-review-2025-making-britain-safer-secure-at-home-strong-abroad/the-strategic-defence-review-2025-making-britain-safer-secure-at-home-strong-abroad).

## Attribution — Open Government Licence v3.0

Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

Source: *Strategic Defence Review 2025 — Making Britain Safer: secure at home, strong abroad*, Ministry of Defence, © Crown copyright 2025.

The map images in `/assets/img/` are Crown copyright 2025 and reproduced under the Open Government Licence v3.0.

## Running locally

Open `index.html` directly in any modern browser, or serve with:

```bash
python3 -m http.server
```

then visit `http://localhost:8000`.

## Deploying to GitHub Pages

1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Source**, select **Deploy from a branch** → `main` → `/ (root)`.
4. Save. Your site will be live at `https://<username>.github.io/<repo>/`.

All paths in the project are relative, so it works on both root domains and project sub-paths.

## Structure

```
/
├── index.html          # Complete experience (HTML + CSS + JS inline)
├── assets/
│   └── img/
│       ├── threat-map.png          # Threat to UK Homeland map (Crown copyright, OGL v3.0)
│       └── defence-across-uk.png   # Defence Across the UK map (Crown copyright, OGL v3.0)
└── README.md
```

## Features

- 15 full-screen scroll-snapped stages
- Multi-colour HUD aesthetic — each stage group uses a distinct accent:
  - **Cyan** — structural chrome, title, vision, alliances, force structure
  - **Amber** — threat environment and spending stages
  - **Purple** — five ambitions and whole-of-society resilience
  - **Green** — innovation and engine for growth
  - **Red-orange** — homeland threat stage
  - **Gold** — investment and commitments stage
  - Domain cards (stage 13) each carry a unique per-domain colour
- "Scroll to begin" cue fades automatically after 6 seconds (or when the user scrolls to stage 2)
- "Back to top" button has a solid dark background so it reads clearly against any content
- Trigger-on-arrival animations via IntersectionObserver
- Keyboard navigation (↑↓, PageUp/Down, Home, End)
- Dot navigation rail with stage labels
- Animated stat counters, SVG line-draw diagrams, re-skinned maps
- `prefers-reduced-motion` respected throughout
- Fully offline — no CDN, no network dependencies at runtime
- Semantic HTML with ARIA landmarks
