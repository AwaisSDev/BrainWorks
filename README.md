# Brain Works

The website for Brain Works, a new studio that builds AI agents, workflow automations and SaaS products.

It's one static page with no build step and no dependencies. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Files

- `index.html`: the whole site (HTML, CSS and a little vanilla JS)
- Hero: a 3D dot-cloud brain drawn on a canvas. The dot pattern is precomputed from `img/brain.png` (supplied by the Brain Works team) and embedded in `index.html` as `DOTS`; each dot gets a depth on a curved surface, plus a sparse back side. It rotates toward the cursor, dots grow, shrink and fade with depth, twinkle, and morph into squares as a scan wave passes. Check the image's licence allows commercial use. Hidden on phones; still for reduced motion.
- `squircle.css`, `squircle.js`: continuous-curve (squircle) corners, with a JS fallback for browsers without `corner-shape`

## Notes

- The design follows NETSOL's layout language: a clean white page, a bold charcoal headline with a blue last line, vertical stripe fields, frosted panels, and blue buttons with an arrow tile.
- The example builds (Northgate Supplies, Rota, the people in the inbox) are illustrations, not clients.
- The contact form doesn't send anything yet. Wire `#cform` to your email or form service before launch.
- You can preview its states with `?state=error`, `?state=pending` and `?state=sent`.
- Tool logos are from [Simple Icons](https://simpleicons.org) (CC0). They show integrations, not partnerships.
