# Ian's Travels ✈️

Pocket guides for every trip — a homepage of passport "stamps", one per country, each opening a phone-first guide with
step-by-step days, photo spots, snack stops, phrases (yes, including flirting 💋), manners and hotel taxi cards.

**Live:** https://ianxjel.github.io/ian-travels/

> GitHub Pages publishes from the **`gh-pages`** branch, not `main`. After pushing to `main`, also run `git push origin main:gh-pages` or the live site won't change.

| Trip | Guide |
|---|---|
| 🇯🇵 Japan · Oct 26 – Nov 5, 2026 | [`/japan/`](japan/) |
| 🇪🇺 Berlin → Amsterdam → London (Pokémon EUIC) · ~Feb 12 – 21, 2027 · ✏️ *in planning* | [`/europe/`](europe/) (draft plan) |
| 🇺🇸 Denver → Dallas: 2 nights of Porter Robinson & Ninajirachi at Red Rocks + TBRU · Mar 23 – 28, 2027 · ✏️ *in planning* | [`/denver-dallas/`](denver-dallas/) (step-by-step guide; `/colorado/` redirects here) |
| 🇵🇪 Peru: Sacred Valley, Machu Picchu, Cusco, Lima Pokémon Special + Huacachina · Apr 20 – 28, 2027 · ✏️ *in planning* | [`/peru/`](peru/) (step-by-step guide) |

## Trips in planning
A trip that isn't booked yet gets `status: "planning"` in `trips.js`. It shows in its own "In planning" section on the
homepage with dashed edges and "(tentative)" dates, and it doesn't count toward the passport stats. Its folder holds a
simple plan page until the route is set. Once it's booked, build the full guide (steps below) and delete the `status` line.

## Add a new country
1. Copy `japan/` to a new folder (e.g. `mexico/`) and rewrite its `data.js` (days, phrases, manners, hotels, SOS).
   Update the brand text in that folder's `index.html` and the `VERSION` in its `sw.js`.
2. Add an entry to `trips.js` with the folder, flag, dates, cities and a cover gradient. For a trip inside one
   country (like a US state), add `nation` so the passport "Countries" stat counts the country, not the state.
3. Commit + push. GitHub Pages serves it from `main`.

No build step — plain HTML, CSS and JS.
