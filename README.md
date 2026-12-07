# Brain Works

The website for Brain Works, a new studio that builds AI agents, workflow automations and SaaS products.

It's one static page with no build step and no dependencies. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Files

- `index.html`: the whole site (HTML, CSS and a little vanilla JS)
- Hero: "Agent Core", a 3D particle swarm drawn on a canvas (no libraries). About 1,400 particles morph between four forms, each named in a caption under it: a sphere (core intelligence), a twisted torus coil (automation loops), a double helix (agents at work) and a spiral galaxy (built to scale). Three agent nodes in cyan, green and orange orbit on tilted rings with fading trails, reaching to the nearest particles with dotted links that carry pulses; faint lines join nearby particles. It rotates toward the cursor, dots shade and resize with depth, twinkle, and morph into squares as a scan wave passes. Hidden on phones; still for reduced motion; paused offscreen. `img/brain.png` is no longer used.
- `squircle.css`, `squircle.js`: continuous-curve (squircle) corners, with a JS fallback for browsers without `corner-shape`

## Notes

- The design is a light "daylight" theme: a white page with a faint grid and soft blue/violet aurora behind the hero, Sora headings with Inter body text, a blue-to-violet gradient for buttons and accents, gradient text for highlights, glass panels, a scrolling logo strip, cards that lift on hover, and sections that fade up as they scroll into view. The theme lives in one block at the end of the `<style>` tag (`theme: daylight`), which overrides the original styles above it.
- The example builds (Northgate Supplies, Rota, the people in the inbox) are illustrations, not clients.
- The contact form doesn't send anything yet. Wire `#cform` to your email or form service before launch.
- You can preview its states with `?state=error`, `?state=pending` and `?state=sent`.
- Tool logos are from [Simple Icons](https://simpleicons.org) (CC0). They show integrations, not partnerships.
