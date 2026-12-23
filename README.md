# Find Astro: working build (internal preview)

Internal preview of the Find Astro iframe app, for comparing layouts. Not the live service.

- Open `index.html`; add `?layout=v1|v2|v3|v4` to switch layouts (v1 = ACM, the default), `?sample=1` for sample Watch Parties, `?preview=acm` to see it inside a mock astroBiz page.
- V1 styles (B13): add `?style=a` (Floodlight, stadium night), `b` (Matchday, editorial), `c` (Colour block) or `d` (Aurora, glass over a full-bleed map). No `style` = the classic V1. The review switcher has a style row too.
- V4 (B14): `?layout=v4` is the dark "Find your match" design (night page, Live sport rail, map + Venues panel, map-first on mobile).
- B15: V4 refined (smaller headline, bigger match cards with channel numbers, States as a league table, motion) and a richer details drawer in every layout. With a Google key in `config.json` (B08), the drawer and rows load live Google Places photos, rating, hours, phone, website and reviews, and the map switches to Google. No key: the drawer uses Find Astro data only.
- B16: V4 keeps B15's Live sport rail, motion and dark details drawer; the header, hero, Places to watch, Browse by State, "Want Astro at home?" and Good to know are back to B14's look. In V4 the drawer shows the address directly below the venue name.
- B17: V4 type scale: title 32 px, section headings 24, panel titles 18, body 16/15, meta 14/13, labels 12. (B17's hero background variants were removed in B18.)
- B18: V4's rail shows 2 sample Watch Parties (2 different matches) first, then the upcoming matches. V4 always shows the sample Watch Parties while there are no real ones (`?sample=0` turns them off). Match cards are information only; they no longer filter the venues. The eyebrow is gone, and the hero has a new one-line description.
- B18 light theme: `?layout=v4&theme=light` is V4 in a light theme (same layout, type scale, motion and drawer). `?layout=v4` stays dark. The switcher has a "V4 theme: Dark / Light" row.
- Built from `find-astro-app/` with `python3 scripts/build.py`. Only the built file is published here.
- B19: V4 rail. Tags no longer cover the artwork, hover and focus are no longer clipped, Watch Party cards have an RSVP button (sample parties show an "Example" note instead of leaving the page), and the search suggestions sit above the rail. Four ways to tell a Watch Party from an upcoming match, also in the switcher's "V4 rail" row (each works with `&theme=light`):
  - `?layout=v4` or `?layout=v4&rail=a`: A, featured parties (tall, wide), matches paired and compact (default)
  - `?layout=v4&rail=b`: B, two labelled rows, "Watch parties" above "Upcoming on Astro"
  - `?layout=v4&rail=c`: C, pink-lit party cards, quiet outline matches after a labelled break
  - `?layout=v4&rail=d`: D, party as a ticket (date stub, venue first), match as a channel scoreboard
