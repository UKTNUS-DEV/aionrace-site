# AION brand guide (public pages)

The single source for how AION's public pages look and read: aionhub.io, the
Sign-ups app page, the race timing app's home page, aionrace.com. Chosen by
Josh in the design session of 2026-12-05; "for now", expect changes. Private
design canvas: https://claude.ai/artifact/TiKLgKRPU8KNXfXC73WLR3

## Two layers

| Layer | Follows | Look |
| --- | --- | --- |
| **Public pages** (marketing, the front door) | this guide | Outdoor palette, Inter, season wheel, grass and roots |
| **App screens** (dashboard, race day, timing) | `docs/DESIGN.md` | Dense, monochrome, one accent (cobalt) |
| **An organizer's own public pages** (`/r/`, `/s/`) | the organizer's colours | unchanged |

Josh has not yet said whether the outdoor palette replaces `docs/DESIGN.md`
inside the app. Until he does, the app keeps `DESIGN.md`.

## Idea and words
- Biking at the roots: getting more people out on bikes. AION is unbroken, cycling time.
- Headline: **The wheel keeps turning.** Support: **Every ride adds up.**
- Close: **Get more people out on bikes.** It starts at the grassroots.
- Simple and grassroots. Never techie or "AI" looking.
- Customers are **organizers**, never "clubs" or "promoters".
- Claim only what is built. Sign-ups is in testing: say so. Do not name a customer.
- **Do not link to the race timing app or to results** until the race timing app
  launches and the old results are moved over.
- No real rider names, no secrets.

## Logo and icons
Season wheel: a bike wheel inside a ring of twelve months (`logo/`). Name beside
it: AION, Inter SemiBold, letter spacing .08em. Rough artwork; a designer
should redraw it. Icons: Events (flag), Time (stopwatch), Schedule (calendar)
(`icons/`).

## Colour (`brand.css`, palette v2, approved 2026-12-06)
Six families, five steps each, light to deep. The bold step leads.

| Family | Steps (light to deep) |
| --- | --- |
| Sun | Pale #FFF1BF, Glow #FFE070, **Sun #FFC933**, Amber #F2A516, Ember #C97A06 |
| Sky | Mist #DDF0FB, Air #A5D8F3, **Sky #5DB7E8**, Lake #2A8AC4, Dusk #1F5F8E |
| Grass | Spring #D8F2C0, Meadow #8ED45A, **Grass #4DB04A**, Leaf #2E8540, Pine #1D5A33 |
| Trail | Sand #F0E3CD, Dust #DCC3A0, **Trail #B98B5E**, Clay #8F6040, Cafe noir #4C3625 |
| Slate | Cloud #E6ECEF, Ash #A9B5B4, Haze #7C93A5, **Slate #4E6A83**, Night #2F4357 |
| Olive | Moss #C9CBA0, Sage #97996A, Fern #6F7140, **Olive #494822**, Bark #2E2E15 |

Page background #EEF0EC and white stay. The old Sun yellow #FAB44B is retired.
A preview of every step is in `palette.html`.

**Use**
- Main button: Sun #FFC933 with Cafe noir text (7.3:1).
- Links and secondary buttons: Sky or Dusk (white on Dusk 6.8:1).
- Grassroots band: Grass, Leaf, Pine (white text on Pine 8.2:1; brown on Grass is only 4.1:1, so not for body text).
- Roots and earth: Trail and Clay. Text: Cafe noir.
- Ash and the light steps are for lines and backgrounds, never text.
- Status: on = Leaf #2E8540 (white text); needs coaches = Sun (brown text); cancelled = #B3261E (white text).

**Seasons** (lead colours): Summer Sky + Sun + Grass + Trail. Autumn Air + Amber + Fern + Clay. Winter Slate + Sun + Cloud + Haze (Night text). Spring Mist + Glow + Meadow + Dust. The logo stays.

Note: the logo and icons in `logo/` and `icons/` still use the retired #FAB44B. They are unchanged until Josh asks for a redraw.

## Type and shape
Inter (400, 500, 600; headlines 600, never heavier). Chosen 2026-12-06 over Figtree, which read too bold and casual. Numbers and clocks: JetBrains Mono, tabular.
Flat. Corners 4px in dense tables, 6px on buttons and cards. No gradients on
controls, no heavy shadows. Self-host fonts when a page goes final.

## Photos (`photos/`)
Real-feeling roads, gravel, hills; riders from behind, helmets on, no
recognisable faces, no logos or text on kits. Young riders with grown-ups; some
kits pink and turquoise. Headline upper left over a soft dark shade.
`hero-placeholder.webp` is Gemini-made at 1376 x 768. **Still needed:** a
2560 x 1100 hero and a 1080 x 1350 phone crop.

## Motion
Bottom of the page: grass sways, roots grow. Off when the visitor turns motion
off (`prefers-reduced-motion`).

## Every public page must
- work on a phone (no fixed widths; stack columns; 16px form fields);
- use only buttons and links that go somewhere real;
- not link to the race timing app or its results until the new race timing app launches
  and the old results are moved over. aionhub.io is the platform; aionrace.com is the
  timing and results app. Until launch, aionrace.com shows no button to the platform and
  says: "Updates coming for 2027. Check back soon.";
- load its colours and fonts from `brand.css`, not its own copies.

## How pages share this guide
`brand/` in the **aion repo** is the only place to edit. Other repos
(Lap-Logger for aionhub.io, `aionrace-site`) keep a copy in their own `brand/`
folder, written by:

```
npm run brand:sync -- C:\Users\joshw\dev\Lap-Logger      # copy
npm run brand:sync -- C:\Users\joshw\dev\Lap-Logger --check   # fail if it differs
```

The copy carries a `BRAND-HASH` file, so a stale copy is easy to spot.
