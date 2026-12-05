# Brain Works

The website for Brain Works, a new studio that builds AI agents, workflow automations and SaaS products.

It's one static page with no build step and no dependencies. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Files

- `index.html`: the whole site (HTML, CSS and a little vanilla JS)
- `img/brain.webp` / `img/brain.png`: the hero brain image, supplied by the Brain Works team. If it came from a stock or AI-image site, make sure its licence allows commercial use. It's hidden on phones and floats gently on desktop.
- `squircle.css`, `squircle.js`: continuous-curve (squircle) corners, with a JS fallback for browsers without `corner-shape`

## Notes

- The design follows NETSOL's layout language: a clean white page, a bold charcoal headline with a blue last line, vertical stripe fields, frosted panels, and blue buttons with an arrow tile.
- The example builds (Northgate Supplies, Rota, the people in the inbox) are illustrations, not clients.
- The contact form doesn't send anything yet. Wire `#cform` to your email or form service before launch.
- You can preview its states with `?state=error`, `?state=pending` and `?state=sent`.
- Tool logos are from [Simple Icons](https://simpleicons.org) (CC0). They show integrations, not partnerships.
