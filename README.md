# Find Astro: working build (internal preview)

Internal preview of the Find Astro iframe app, for comparing layouts. Not the live service.

- Open `index.html`; add `?layout=v1|v2|v3|v4` to switch layouts (v1 = ACM, the default), `?sample=1` for sample Watch Parties, `?preview=acm` to see it inside a mock astroBiz page.
- V1 styles (B13): add `?style=a` (Floodlight, stadium night), `b` (Matchday, editorial), `c` (Colour block) or `d` (Aurora, glass over a full-bleed map). No `style` = the classic V1. The review switcher has a style row too.
- V4 (B14): `?layout=v4` is the dark "Find your match" design (night page, Live sport rail, map + Venues panel, map-first on mobile).
- B15: V4 refined (smaller headline, bigger match cards with channel numbers, States as a league table, motion) and a richer details drawer in every layout. With a Google key in `config.json` (B08), the drawer and rows load live Google Places photos, rating, hours, phone, website and reviews, and the map switches to Google. No key: the drawer uses Find Astro data only.
- B16: V4 keeps B15's Live sport rail, motion and dark details drawer; the header, hero, Places to watch, Browse by State, "Want Astro at home?" and Good to know are back to B14's look. In V4 the drawer shows the address directly below the venue name.
- B17: V4 hero backgrounds, for comparison (the default stays B16's hero): `?layout=v4&bg=floodlight` (static, the ACM stadium photo as a purple-pink duotone), `bg=scoreboard` (static, an LED dot board whose lit dots trace a pitch), `bg=beams` (animated floodlight beams sweeping a pitch), `bg=pitch` (animated, pitch markings running toward you in perspective), `bg=led` (animated canvas LED field). The switcher has a "V4 background" row. V4 also has a new type scale: title 32 px, section headings 24, panel titles 18, body 16/15, meta 14/13, labels 12.
- Built from `find-astro-app/` with `python3 scripts/build.py`. Only the built file is published here.
