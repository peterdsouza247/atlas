# 🌍 Atlas & Ages

A free world geography and world history game that works for a three-year-old and a sixty-year-old, from the same page.

Everything lives in a single `index.html`. No build step, no framework, no server. Drop it on GitHub Pages and it works.

---

## Deploy it in five minutes

1. Create a new repository on GitHub — call it whatever you like (`atlas-and-ages` works).
2. Upload `index.html` to the root of the repo. **The filename must be exactly `index.html`.**
3. Go to **Settings → Pages**.
4. Under *Build and deployment*, set **Source** to `Deploy from a branch`, **Branch** to `main`, folder `/ (root)`. Save.
5. Wait about a minute. Your site is live at `https://<your-username>.github.io/<repo-name>/`.

Want it at `https://<your-username>.github.io/` with no repo name in the URL? Name the repository exactly `<your-username>.github.io`.

### Using the command line instead

```bash
git init
git add index.html README.md
git commit -m "Atlas & Ages"
git branch -M main
git remote add origin https://github.com/<you>/<repo>.git
git push -u origin main
# then turn on Pages in Settings → Pages
```

### Custom domain
Add a file called `CNAME` containing just your domain (e.g. `atlasandages.com`), point a CNAME DNS record at `<you>.github.io`, and set the domain in Settings → Pages.

---

## The design, and why

### Three tiers, one site

The hardest part of "ages 3 to 60" is that a three-year-old cannot read and a sixty-year-old does not want to be patronised. The site solves this with a single `data-tier` attribute on `<body>` that rescales the entire UI (`--u`, the root font size, drives every other measurement), plus tier-filtered content.

| Tier | Ages | What changes |
|---|---|---|
| 🐘 **Explorer** | 3–6 | Everything ~40% larger. Continents instead of countries. Flags as pictures with no text labels. Three choices, not four. Questions read aloud automatically. Timelines are three cards of picture-book history. |
| 🧭 **Adventurer** | 7–13 | Real countries and capitals, four choices, hints shown, a second try on the map before the answer is revealed. |
| 📜 **Scholar** | 14+ | The full atlas including the awkward capitals (Sucre, Naypyidaw, Sri Jayawardenepura Kotte), history from Mohenjo-daro to 1991, five-card timelines, no hints, one attempt. |

Every content item carries a tier number, so adding a country or event to the right tier is all it takes to slot it into the right games.

### Four modes

- **🗺️ Map Master** — a real, zoomable Natural Earth world map. Click the country. Explorers click continents instead, with labels shown.
- **🚩 Flags & Capitals** — rotates between flag→country, country→capital, capital→country and country→continent. Distractors are drawn from the *same continent* where possible, so it stays hard.
- **⏳ Timeline** — tap two cards to swap them until the story reads oldest to newest. Partial credit; the years reveal on check.
- **🏛️ History Hotspots** — the fusion mode. "The Hijra: Muhammad travels to Medina." Now click the map where it happened. This is the one that makes geography and history stop feeling like two subjects.

### The teaching principle

Getting it wrong is the point. Every answer — right or wrong — ends with a fact you did not have thirty seconds ago, and every wrong answer is collected into a "Worth remembering" list on the results screen. Nothing is timed. Nothing punishes you. The scoring is stars, not percentages-of-failure.

### Deliberate content choices

The history set is intentionally not Europe-with-footnotes. Mansa Musa, Zheng He, Angkor Wat, Adwa, Bandung, the Year of Africa, the Haitian Revolution and Mohenjo-daro carry as much weight as Magna Carta and Gutenberg. Contested capitals are excluded from capital questions rather than adjudicated (`nocap: 1` on the country record).

---

## Editing the content

Open `index.html` and search for `const COUNTRIES` and `const EVENTS`. Both are plain arrays near the top of the first `<script>` block.

```js
// A country
{ n:"Peru", c:"pe", cap:"Lima", cont:"South America", t:2,
  f:"Machu Picchu was never found by the Spanish, which is why it still stands." }
```

| Field | Meaning |
|---|---|
| `n` | Name. **Must match the map file's name** if you want it clickable — see below. |
| `sn` | Optional shorter display name (e.g. `"United States"` for the map's `"United States of America"`). |
| `c` | ISO 3166-1 alpha-2 code, lowercase. Used to fetch the flag from flagcdn. |
| `cap` | Capital city. |
| `cont` | One of the six continent strings. |
| `t` | Lowest tier that uses it: `1` = everyone, `2` = Adventurer up, `3` = Scholar only. |
| `a` | Optional array of alternate spellings the map file might use (`["Turkey","Türkiye"]`). |
| `f` | The one-line fact shown after answering. This is the part people remember — make it good. |
| `nocap` | Set to `1` to exclude from capital questions. |

```js
// An event
{ y:1324, t:"Mansa Musa's pilgrimage to Mecca", w:["Mali"], cont:"Africa", tier:2,
  f:"He gave away so much gold in Cairo that he accidentally crashed its economy for a decade." }
```

`y` is the year — use a negative number for BCE. `w` is an array of country names (matching `n` values) where it happened; any of them counts as a correct click.

**If a name doesn't match the map file**, the game quietly drops that country from map-based questions rather than breaking. Open the browser console to see which ones didn't match, then add the map's spelling to the `a` array. (Singapore, for example, is too small to appear in the 110m map file and is silently skipped in Map Master.)

Also editable: `HOOKS` (the "Did you know" line on the home screen), `CONT_FACTS`, `PRAISE`, and `TIERS` (round lengths and number of choices per tier).

---

## How it works technically

- **One file.** All HTML, CSS and JS inline. Roughly 1,250 lines.
- **Two CDN dependencies**, both loaded from jsDelivr: [D3 v7](https://d3js.org) for projection and zoom, and topojson-client for decoding the map.
- **Map data**: `world-atlas@2/countries-110m.json` — Natural Earth, public domain, about 100 KB. Rendered with a Natural Earth projection, pan and pinch-zoom to 9×.
- **Flags**: [flagcdn.com](https://flagcdn.com), fetched by ISO code. Chosen over emoji flags because Windows Chrome doesn't render emoji flags at all.
- **Progress** is stored in `localStorage` with an in-memory fallback, so nothing breaks in private browsing or in an iframe.
- **Narration** uses the browser's built-in `speechSynthesis`. No audio files, no API keys, works offline once the page has loaded.
- **Offline / blocked CDN**: if the map file can't be fetched, Map Master and History Hotspots automatically fall back to written multiple-choice versions and the user gets a short notice. The site never shows a broken screen.
- **Accessibility**: keyboard navigable, Enter advances, Escape returns home, `prefers-reduced-motion` respected, flag images carry alt text, everything scales with root font size so browser zoom works properly.

---

## Ideas for where to take it next

- **Hot/cold map feedback** — on a wrong click, show how many kilometres off you were. Turns a miss into a near-miss, which is much more motivating.
- **Two-player pass-and-play** on one tablet, alternating questions. Works brilliantly for a parent and child at different tiers.
- **A daily challenge** — seed the shuffle from the date so everyone worldwide gets the same ten questions, and add a share string.
- **Country deep-dives** — click any country outside a game to read its facts, flag and the events that happened there. This is the mode that turns the site from a quiz into something people browse.
- **Physical geography** — rivers, mountain ranges, deserts. Currently missing entirely and the most obvious gap.
- **More languages** — the content arrays are cleanly separated from the logic, so a translated copy is a fork away.
- **A real service worker** for full offline play, plus bundling the topojson locally instead of from a CDN.

---

## Credits and licence

Map boundaries from [Natural Earth](https://www.naturalearthdata.com/) (public domain) via [world-atlas](https://github.com/topojson/world-atlas). Flags from [flagcdn.com](https://flagcdn.com). Built with [D3](https://d3js.org).

The code is yours to do anything with. If you publish it, MIT is a reasonable default — add a `LICENSE` file.
