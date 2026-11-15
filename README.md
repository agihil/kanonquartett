# Kanon-Quartett — Website

A one-page website for **Kanon-Quartett**, a Quartett (Top Trumps) card game based on the
canonicity data from this repository. It presents the game, explains the rules, and prints
all three card decks in full. Live at the project's GitHub Pages URL (see "Deployment" below).

## Structure

```
website/
├── index.html            live one-pager (hero + rules + print guide + full decks + credits + about), self-contained
├── style.css              (legacy stylesheet, superseded by inline <style> in index.html)
├── assets/
│   ├── black_figure4_rang.png   logo/hero artwork
│   └── img/
│       ├── deck1_top32/         portraits + manifest.csv for "Top 32"
│       ├── deck2_authors/       portraits + manifest.csv for "Eine andere Top 32"
│       └── deck3_20th/          portraits + manifest.csv for "Das 20. Jahrhundert"
├── decks/
│   ├── top32/cards.html         standalone printable sheet, deck 1
│   ├── authors/cards.html       standalone printable sheet, deck 2
│   └── 20th/cards.html          standalone printable sheet, deck 3
├── scripts/
│   ├── generate_top32_cards.py    builds decks/top32/cards.html from data + manifest
│   ├── generate_authors_cards.py  builds decks/authors/cards.html
│   ├── generate_20th_cards.py     builds decks/20th/cards.html
│   ├── fetch_wikipedia_portraits.py  (unused — see "Image sourcing" below)
│   ├── crop_tool.py / crop_tool.html  local editor for per-card portrait crops (see below)
│   ├── export_card_images.py   renders the final card portraits into assets/img/<deck>/cards/
│   ├── export_card_backs.py    renders the card backs into assets/card-back-<deck>[-print].png
│   ├── build_print_pdfs.py     builds the print-and-cut PDFs in downloads/ and etiketten/
│   ├── credits_data.py         cleaned-up image credits from the manifests (one per portrait)
│   └── generate_credits_section.py  fills the "Bildnachweise" section of index.html
├── downloads/               one print PDF per deck (linked from "Deck herunterladen")
├── etiketten/               label-sheet PDFs for sticking onto blank cards (not on the site)
├── exports/                PNG card exports for the print publication (see below)
└── mockups/                 early design mockups, not part of the live site
```

The live site only needs `index.html`, the website card backs `assets/card-back-<deck>.png`
(not the `-print` variants, which only live inside the PDFs), `decks/<deck>/cards.html`, the
PDFs in `downloads/`, and per image deck `manifest.csv` plus the exported `cards/` portraits.
Everything else (`scripts/`, `mockups/`, `exports/`, `etiketten/`, the original portraits) is
dev-only. Deployment: see "Deployment" at the end.

## The three decks

All three decks are drawn from `data/canonicity_scores.xlsx` + `data/data.csv` (merged on GND),
sorted by `canonicity_rank`, then the top 32 matching rows are taken and re-ranked 1–32 within
the deck:

| Deck | Category label on card | Selection |
|---|---|---|
| 1 | **Top 32** | Top 32 authors overall by canonicity rank |
| 2 | **Eine andere Top 32** | Top 32 among authors with `GND_gender == "Weiblich"` |
| 3 | **Das 20. Jahrhundert** | Top 32 among authors with `1900 <= GND_birth <= 1999` |

Each card shows: rank, category, portrait, name, and a stats block — **Kanonizitätsscore**,
Nennungen Uni-Leselisten, Anzahl Forschungstexte, Wikipedia Pageviews, Alter, Geburtsjahr,
Anzahl GND-Berufe.

### Missing portraits

A few authors have no freely licensed portrait available:
- Deck 2: Fleißer, Aichinger
- Deck 3: Koeppen, Fleißer, Aichinger, Andersch, Sebald

Decision (explicit, from the author): keep these cards in the deck rather than dropping them or
substituting a non-portrait image, and show a text placeholder ("Bild folgt") in the photo slot
instead. This is implemented via `PHOTO_PLACEHOLDER` in the two affected generator scripts.

## Image sourcing & licensing

Portraits come from Wikipedia/Wikimedia Commons, found via the MediaWiki API
(`action=query`, `prop=pageimages|imageinfo`, `iiprop=url|extmetadata`) and **downloaded with
direct `curl` commands**, one author at a time — deliberately not through an automated
download script/loop (`fetch_wikipedia_portraits.py` exists but was abandoned in favor of this
manual approach). Wikimedia's CDN rate-limits rapid original-resolution downloads (HTTP 429
after ~10–12 requests); the workaround used throughout is to fall back to
`.../thumb/X/YZ/FILENAME/500px-FILENAME` thumbnail URLs.

Every deck folder has a `manifest.csv` (`rank, author, GND, wiki_page_url, image_url,
commons_file_page, license_short_name, artist, credit, local_filename`) recording where each
image came from and under what license. All images used are Public Domain, CC0, CC BY, or
CC BY-SA — all safe for redistribution provided attribution is given.

On-card attribution: a small vertical two-line credit along the right edge of each photo — the
license abbreviation and a truncated Commons source URL, shown as visible text so it stays
legible on printed/physical cards, per the author's request. Since 2026-10-26 the credit is
**burned into the image file** by `export_card_images.py` (no longer an HTML overlay, so it is
not clickable on the card itself).

The clickable credits live in the **"Bildnachweise"** section at the bottom of `index.html`: a
"cloud" of small tilted tiles, one per distinct portrait (79; portraits used in several decks
appear once), alphabetical by surname, each with its license chip on top (linked to the CC
deed; public domain shown as "Gemeinfrei"), the picture linked to its Commons page, and name +
creator below.

The tiles are generated by `scripts/generate_credits_section.py`, which only rewrites the part
between `<!-- BILDNACHWEISE:START -->` and `<!-- BILDNACHWEISE:END -->`. Display clean-up of
the raw Commons `artist` field (unknown-author variants → "unbekannt", "Kolbe, Jörg" → "Jörg
Kolbe", Bundesarchiv named for its images, missing photographer for Strauß, …) lives in
`scripts/credits_data.py` (`ARTIST_FIX`, `ARTIST_BY_FILE`, `LICENSE_FIX`). Re-run the generator
whenever a manifest or a card image changes.

`CREDITS.md` in the GitHub repository aggregates all three manifests into one Markdown table
per deck, as a redistribution/licensing record (no generator in `scripts/`; it
lived in the old `repo/` folder).

## Card generation workflow

0. Crop the portraits in the crop tool, then run `scripts/export_card_images.py` (see below).
1. `scripts/generate_<deck>_cards.py` reads the deck's data slice + `manifest.csv`, renders
   `CARD_TEMPLATE` for each author (photo = `assets/img/<deck>/cards/<stem>.jpg`), and writes
   a standalone printable sheet to `decks/<deck>/cards.html`.
2. The `<div class="sheet">…</div>` block from that file is extracted (regex:
   `r'<div class="sheet">\n(.*?)\n</div>\n\n</body>'`) and manually re-embedded into the
   matching `.deck-full` block in `index.html` (with image paths adjusted from `../../assets/…`
   to `assets/…`). After every embed, `<div`/`</div>` counts are diffed to confirm the page
   wasn't left with an unbalanced tag.
   The three hero cards at the top of `index.html` are hand-written and point at the same
   `cards/` images; update them by hand if a hero author's data changes.
3. Run `scripts/generate_credits_section.py` if images or manifests changed.
4. Run `scripts/export_card_backs.py` if the back design changed.
5. Run `scripts/build_print_pdfs.py` — the PDFs are built from `decks/<deck>/cards.html`, so
   they must be rebuilt after any change to the cards, the card CSS or the backs.
6. Commit and push with GitHub Desktop (see "Deployment").

Card CSS lives in four places that must stay in sync: the three generators and `index.html`.
Change all four, regenerate the decks, and check that the embedded sheets in `index.html` still
match the generator output.

## Portrait crops (`scripts/crop_tool.py`)

`python3 scripts/crop_tool.py` starts a local server (default `http://localhost:8765/`, opens in
the browser) with an editor that renders every card exactly as embedded in `index.html`. Drag a
portrait to move it, scroll/pinch to zoom; each change is saved immediately to the deck's
`manifest.csv` in three columns: `crop_x`, `crop_y` (focal point in %), `crop_zoom` (≥ 1).
Empty = default (`50% 6%`, zoom 1). The tool never touches other manifest columns.

The crop maps to CSS as
`object-position:X% Y%; transform-origin:X% Y%; transform:scale(Z)` on the `<img>` (with
`object-fit:cover` inside the `overflow:hidden` `.photo` frame). The tool reads the cards from
`index.html` but swaps in the original portraits (via `/api/sources`), so you always edit the
uncropped image.

Crops reach the site only through `scripts/export_card_images.py`: it renders each photo frame
with that same CSS in headless Chrome (1000×648 px, credit burned in) and writes
`assets/img/<deck>/cards/<stem>.jpg`. After changing crops: export → (generators only if card
data changed) → commit/push.

## Design

- Accessibility: logo is the page `h1`, section `h2`, deck `h3`, card names `h4` (hero cards:
  `p.title`). Text colours meet WCAG AA 4.5:1 (darkened `--ink-soft` for authors/20th, `.card-no`
  `#756f60`, buttons on `--ink` instead of `--accent`). A script adds a visually hidden
  `.flip-toggle` button to every flip card (shown on keyboard focus, `aria-pressed`), and
  `prefers-reduced-motion` switches animations off. Keep this when changing the generators.
- Fonts: 'Titan One' (headings/labels), 'Alfa Slab One' (logo mark), both self-hosted in
  `assets/fonts/` (woff2, latin + latin-ext, SIL OFL 1.1 with license texts) via `@font-face` in
  `index.html`, not loaded from Google Fonts (no visitor IPs sent to Google).
- KQ badge on the cards: K filled with the logo gradient, Q hollow (cream `#fff8ec` fill, black
  outline), like "Kanon-" / "Quartett" in the logo. The Q fill is set explicitly
  (`color` + `-webkit-text-fill-color` on `.kq-slab .q`): Safari leaves inline-block children
  out of `background-clip:text` (hollow Q), Chrome does not (gradient Q), so without it the
  badge looked different per browser.
- Category bar at the top of the cards: border in the deck colour (`--accent`), text in the
  darker deck tone (`--ink`), same as the deck headings.
- Each deck section has a "Deck herunterladen" button (`.deck-download`) under its heading,
  linking `downloads/kanon-quartett-<deck>.pdf` with the `download` attribute.
- Card colour accents per deck: `--accent` purple/pink for Top 32, orange for Eine andere
  Top 32, blue for Das 20. Jahrhundert.
- Site background: `#e9e6df` (beige) — tried white and a warmer `#ede4d1` tone, both reverted.
- Page title (browser tab): just "Kanon-Quartett" (was "Kanon-Quartett (KQ)").
- Section order: Start (hero) → Spielanleitung (`#spielanleitung`, with the still dead
  "Anleitung herunterladen" button) → Druckanleitung (`#druckanleitung`, empty so far) → Decks
  → Bildnachweise → About this (`#about`, last). Spielanleitung/Druckanleitung replaced the
  single "Anleitung" section (2026-10-31); About moved to the bottom (2026-11-01).
- Navigation: a vertical "dot-nav" fixed to the right edge on wide screens (one dot + label per
  section), falling back to the original sticky top bar on narrow screens (≤760px). Dot accent
  colour is `--logo-c2` (`#c93a5e`, the logo's red), not the pink `--logo-c3`.
  - Active dot: computed on scroll/resize — the last section whose top is above 40 % of the
    viewport; at the very end of the page always the last section. (It used to be an
    `IntersectionObserver` band at 40–45 %, which the short About section at the bottom can
    never reach, so its dot never lit up.)
  - Top bar ≤520px: six items don't fit, so it scrolls sideways (`overflow-x:auto`, hidden
    scrollbar, `justify-content:safe center` so the first items aren't cut off on the left).
- Hero section shows one live "teaser" card per deck (Goethe / Droste-Hülshoff / Bachmann),
  using each author's real values from their respective deck rather than placeholder data.
  Clicking a hero card flips it to its deck's back.
- The cards in the deck sections can be flipped the same way (click anywhere on a card). A small
  script at the end of `index.html` wraps each `.deck-full .card` in the flip markup at page
  load, so the generated deck HTML (and the crop tool, which reads it) stays unchanged.

## Print PDFs (`scripts/build_print_pdfs.py`)

One PDF per deck in `downloads/` (`kanon-quartett-{top-32,eine-andere-top-32,das-20-jahrhundert}.pdf`):
A4, 3 × 3 cards per page at real playing-card size (57 × 89 mm, "bridge"), grey dashed cut
lines across the page with a small scissors icon at the margin end of each line, and a footer
with deck/sheet/side ("Kanon-Quartett · Top 32 · Blatt 1/4 · Vorderseiten"). 4 sheets = 8 pages
per deck.

Each page of fronts is followed by a page of backs for duplex printing (**"flip on long
edge"**); back pages mirror the front layout left-to-right so backs line up on the last, partly
filled sheet (5 cards).

Fronts reuse the card HTML from `decks/<deck>/cards.html`, restyled for print: white background
instead of beige (hides slight duplex misregistration and looks clean on white paper), square
corners, no border, gloss or shadows, scaled with CSS `zoom`. The site itself stays beige. The
backs are the white print variants `assets/card-back-<deck>-print.png` from
`export_card_backs.py`. Rendered to PDF by headless Chrome; fonts are embedded.

**Label variant** (`etiketten/kanon-quartett-<deck>-etiketten.pdf`): for A4 self-adhesive label
sheets (inkjet, full-sheet) stuck onto the blank cards bought (54 × 87 mm). Labels are
52 × 81.2 mm, the card layout at its own aspect ratio (57:89), fitted to the card width, so a thin white card margin stays around the label
and it need not be placed exactly. All front pages come first, then the back pages, not
mirrored (separate labels, no duplex). Kept out of `downloads/`, which holds only the PDFs
linked from the site.

Workarounds for macOS Preview, which draws parts of Chrome's PDFs wrongly (other viewers such as
poppler show them correctly, so always check in Preview — `sips -s format png file.pdf --out
x.png` renders page 1 with the same engine):
- **KQ badge:** the gradient text (`background-clip:text`) came out as misplaced colour bands
  (Chrome stores it as a Type 3 font). The print version hides the letters and puts a
  transparent PNG of them (rendered per deck by `render_kq()` at 16×, ~1500 dpi) as the badge
  background. `pdffonts` should list no Type 3 font.
- **Shadows** (`box-shadow`, e.g. under the KQ badge) were drawn as grey boxes, so all shadows
  are switched off in print.

The photo frame on all cards has a fixed aspect ratio (`aspect-ratio:1000 / 648` on the `<img>`,
matching `export_card_images.py`). Before, its height followed the space left by the text, so in
print `object-fit:cover` cut off the right edge of the image, where the burned-in Commons link
sits.

The photo frame on all cards has a fixed aspect ratio (`aspect-ratio:1000 / 648` on the `<img>`,
matching `export_card_images.py`). Before, its height followed the space left by the text, so in
print and on the tilted hero cards `object-fit:cover` cut off the right edge of the image, where
the burned-in Commons link sits.

## Card backs (`scripts/export_card_backs.py`)

One back per deck, identical for all 32 cards of that deck (a back must never reveal which card
it is): the bars of the paper figure `assets/black_figure4_rang.png` recoloured in the deck's
signature colour at 35 % opacity, flush with the left edge (grid lines and axis removed); the
"Kanon-Quartett" logo centred, at 1.65× the size of the old CSS back; the deck title as plain
text in the accent colour in the bottom-right corner (~4 mm from the edges). Rendered with
headless Chrome at 1346 × 2102 px (57 × 89 mm @ 600 dpi) in two variants (`VARIANTS`):
`assets/card-back-{top32,authors,20th}.png` with the beige card background for the site
(`.card-back img` on all flip cards), and `assets/card-back-<deck>-print.png` with a white
background for the print PDFs. The chosen
design is kept as `mockups/15-rueckseite-top32-logo-sehr-gross.png`.

Note: the logo comes within ~1.5 mm of the left/right edge (chosen deliberately); for
professionally cut prints this is below the usual 3 mm safe zone.

## Publication PNG exports (`exports/`)

Standalone white-background, high-resolution PNGs of the three hero cards, for use outside the
website (e.g. in the accompanying paper):

- `die-top32-goethe.png`, `eine-andere-top32-droste-huelshoff.png`,
  `das-20-jahrhundert-bachmann.png` — one card each, 1072×1568.
- `drei-decks-nebeneinander.png` — all three side by side, 3200×1696.

Generated via headless Chrome screenshots of standalone HTML/CSS card renders (built by
ad-hoc scripts, not checked into this repo): `--force-device-scale-factor=4` for resolution,
`--virtual-time-budget=8000` so Google Fonts finish loading before capture (otherwise it
silently falls back to a system serif font). Card photo crop uses `object-position: 50% 6%`
(top-aligned) as the default — an earlier export mistakenly centered Goethe's portrait because
that default wasn't set in the export template.

## Deployment (GitHub Pages)

Published via GitHub Pages: **Settings → Pages → Deploy from a branch → root**. Since
2026-11-01 changes are committed and pushed with the **GitHub Desktop** app; the old `repo/`
mirror folder and `scripts/sync_repo.py` were removed.
The GitHub repo needs to be public for Pages to serve on the free tier (private
repos require GitHub Pro/Team/Enterprise). No `robots.txt`/`noindex` was added — the site is
public but not linked from anywhere discoverable, which was judged sufficient.

After a push, Pages may take a few minutes, and browsers may serve a cached PDF — reload
without cache (Safari: Cmd+Alt+R).

