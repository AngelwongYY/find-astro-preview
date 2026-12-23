# Find Astro: working build (internal preview)

Internal preview of the Find Astro iframe app, for comparing layouts. Not the live service.

- Open `index.html`; add `?layout=v1|v2|v3|v4` to switch layouts (v1 = ACM, the default), `?sample=1` for sample Watch Parties, `?preview=acm` to see it inside a mock astroBiz page.
- V1 styles (B13): add `?style=a` (Floodlight, stadium night), `b` (Matchday, editorial), `c` (Colour block) or `d` (Aurora, glass over a full-bleed map). No `style` = the classic V1. The review switcher has a style row too.
- V4 (B14): `?layout=v4` is the dark "Find your match" design (night page, Live sport rail, map + Venues panel, map-first on mobile).
- Built from `find-astro-app/` with `python3 scripts/build.py`. Only the built file is published here.
