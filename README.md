# Brain Works

The website for Brain Works, a Lahore software house that builds dedicated product teams for companies in the US and UK.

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
- You can preview the states with `?state=error`, `?state=pending`, `?state=sent` (contact form) and `?state=empty` (team builder).
- The team builder's monthly costs are indicative placeholders. Set your real rates in the `ROLES` list in `index.html`.
- Client names, stats, case studies, office addresses and job openings are placeholders. Phone numbers are from fictional ranges.

## Photos

All three photos are under the [Unsplash License](https://unsplash.com/license), which doesn't require attribution:

- Hero: [Badshahi Mosque at sunset](https://unsplash.com/photos/badshahi-mosque-at-sunset-with-dramatic-sky-XkA0rziC9sc)
- Dedicated teams: [Four people working at desks in a modern office](https://unsplash.com/photos/four-people-working-at-desks-in-a-modern-office-LycaA7rWsHc)
- Lahore studio: [A large white and red building surrounded by trees](https://unsplash.com/photos/a-large-white-and-red-building-surrounded-by-trees-qme-nmhIZA8)
