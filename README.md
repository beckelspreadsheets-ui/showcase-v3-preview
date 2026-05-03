# showcase-v3-preview

Source for `system.showcase-designs.com/v3-preview.html` — the v3 marketing/portfolio page for Showcase Designs. Forked off here so a 3D counterpart can be developed alongside.

## Files

- `v3-preview.html` — main page (mirror of what is currently live)
- `privacy.html`, `terms.html` — linked from the footer
- `img/` — five mobile screenshots used in the case-study grid

External deps load via CDN (GSAP + ScrollTrigger, Lenis, Phosphor Icons, split-type) — no build step.

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000/v3-preview.html
```

## Deploy

The live page at `system.showcase-designs.com/v3-preview.html` is served from `/var/www/sites/system-preview/v3-preview.html` on the Beckel VPS (Cloudflare Tunnel → Nginx). It is **not** auto-synced from this repo yet — promote changes manually for now.
