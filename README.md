# Brain Works

The website for Brain Works, a twelve-person studio of designers and engineers.

It's one static page with no build step and no dependencies. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Files

- `index.html`: the whole site (HTML, CSS and a little vanilla JS)
- `squircle.css`, `squircle.js`: continuous-curve (squircle) corners, with a JS fallback for browsers without `corner-shape`
- `img/hero.jpg`, `img/case.jpg`: photos

## Notes

- The team, clients and numbers are placeholder content. Replace them with the real ones.
- The contact form doesn't send anything yet. Wire it to your email or form service before launch.
- You can preview the form states with `?state=error`, `?state=pending` and `?state=sent`.

## Photos

Both photos are under the [Unsplash License](https://unsplash.com/license), which doesn't require attribution:

- Hero: [Green rolling hills under a blue sky](https://unsplash.com/photos/green-rolling-hills-under-a-blue-sky-with-clouds--OAiRx5TmmY)
- Work section: [Rocky mountain peak above green meadow](https://unsplash.com/photos/rocky-mountain-peak-above-green-meadow-5Ld5lVf1BXI)
