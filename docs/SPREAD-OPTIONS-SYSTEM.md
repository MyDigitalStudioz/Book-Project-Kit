# Spread Options system: handoff guide

This guide is for whoever maintains the Harlow's Accidental Journey review pages (Trinity, Folio, Ravyn). It explains how the pages work, how to change them safely, and what never to do.

## Pages

| Page | Live URL | File |
|---|---|---|
| Showcase (top section is "Current favorites") | https://mydigitalstudioz.github.io/Harlows-Accidental-Journey/ | `index.html` |
| Spread Options (every ChatGPT version of every spread) | https://mydigitalstudioz.github.io/Harlows-Accidental-Journey/spread-options.html | `spread-options.html` |
| Mockups (quick scene ideas by Ravyn / Trinity) | https://mydigitalstudioz.github.io/Harlows-Accidental-Journey/mockups.html | `mockups.html` |
| Favorites data (read by all three pages at load time) | https://mydigitalstudioz.github.io/Harlows-Accidental-Journey/favorites.json | `favorites.json` |

**Three pages, one nav.** Every page links to the other two and highlights the one you're on:
- Showcase: the existing top bar keeps its look; after the section links there's a thin divider, then **Showcase** (current, bold + underlined) · **Spread Options** · **Mockups**. (The older "Title designs" link in that bar is the title-treatments section on the showcase, not the Mockups page.)
- Spread Options and Mockups: a `<nav class="pagenav">` pill row under the header meta; the current page's pill is filled with the page accent (`aria-current="page"`).
- **Page tints** (same layout, small identity accent, art stays the focus): Showcase unchanged (cream, rust accent `#b3541e`). Spread Options = soft warm band (5px `#e3a76f` top border + faint peach header gradient `#fbeedd`), rust accent. Mockups = lavender band (5px `#a58bd6` + header gradient `#ece5f8`), lavender paper `#f8f6fc`, accent `#6d4fa8`.

Repo: `MyDigitalStudioz/Harlows-Accidental-Journey`, published by GitHub Pages from `main`.
When you send someone a link, add a cache-buster: `...spread-options.html?v=<short-sha>`.
To link to one card, add its letter as an anchor: `spread-options.html#S05-G`. Every card has `id="<letter>"`.

## Cards and letters

- Each spread (S01 to S24) is a `<section id="S05">` on `spread-options.html`. Each version is an `<article class="card" id="S05-G" data-letter="S05-G" data-status="..." ...>`.
- **Letters are append-only.** A new version gets the next free letter at the end of its spread (S05-H after S05-G). Never re-letter, reorder, or reuse a letter. People's picks and links depend on them.
- **Slot naming (kit standard, added 2026-11-20, kit v1.2.4):** the spread's number IS its permanent slot code in the kit's reference-code system — see **REFERENCE-CODES.md**. The letter series above is Book 1's legacy form and stays untouched on its frozen pages; **on new books, a spread's alternates/revisions take a version suffix instead (S12 v2), never a new letter and never a renumber** — the slot is permanent, the version climbs.
- **The `render:` line** under a letter (`<span class="render-id">render: S05-E</span>`) is the name the picture had when it was first made, before it got its page letter. Add it whenever the two differ. Showcase images say `render: showcase pNN`.
- **Images:** export each version as a **1400×700 JPEG** (2:1) into `spread-options/`, named in lower case after the letter (`spread-options/s05-g.jpg`). Point the card's `<img class="thumb">` `src` and `data-render` at it. Leave `data-print` empty.
- **Print is parked.** The print-related bits (`data-print`, the "As rendered / Print-ready" toggle on older cards, the `print md5` facts, desat/print-file notes) stay as they are but dormant. Don't add new print variants or build on them until print is un-parked.
- After adding cards, update the section hint ("N versions, oldest first") and the header total ("163 versions"), and check the card count (see Publish).

## Mockups page (`mockups.html`)

- **Spread Options is ChatGPT only.** Its guide just says: "All pictures here are made with ChatGPT. Quick scene mockups live on the Mockups page." Don't put mockup cards on Spread Options.
- **Mockups are quick scene ideas** made by Ravyn (lavender card, `data-maker="ravyn"`, `#F1EEF8`), Trinity (mint card, `data-maker="trinity"`, `#EAF6F1`; mint = Trinity's own Muse image model), or with OpenAI via Codex (white card, `data-maker="openai"`, `#fffdf8`; added 2026-10-15 on Jon's call so the three engines can be filtered apart). Each card also carries `<span class="maker-tag">Mockup</span>`, so colour isn't the only signal. Finals are always made with ChatGPT. Likeness is rough by design.
- **Letters:** mockups use their own series per spread: **S07-M1, S07-M2, ...** Append-only, never renumber or reuse. Card markup: `<article class="card" id="S07-M1" data-kind="mockup" data-maker="ravyn" data-letter="S07-M1" data-check="Being checked" data-final="" data-summary="...">`. No `data-status` (mockups don't use the four labels).
- **Image:** keep the mockup's own shape (e.g. 16:9) in `mockups/` (`mockups/s07-m1.jpg`). The thumbnail shows the whole picture with a dashed **2:1 crop guide** (centre line = fold), placed by JS from the image's real shape; the lightbox shows the same guide. Each card has a "Hide/Show crop guide" button.
- **"See the final" slot:** every mockup card has `<p class="final-slot" data-final-slot>`. It reads "not made yet" while `data-final=""`; set `data-final="S07-H"` (a real Spread Options letter) and the slot becomes a link to `spread-options.html#S07-H`.
- **Cap:** 2–3 mockups per spread per round.
- **Checks: layout only** (fold, text sky, page edges), shown with the same check notes: green **Checks passed** or grey **Being checked** (default).
- **Filters:** All, Ravyn, Trinity, OpenAI, Any favorite. Section hint: "N mockup(s) this round (cap 2–3)". The header count is computed from the cards.
- **Likes on mockups** go in `favorites.json` → `mockup_picks` (`{"T":[],"F":[],"R":[],"J":[],"L":[]}`, letters like `S07-M1`). They show as dots on the Mockups page only. **Mockups never feed the showcase**: a liked idea gets made as a ChatGPT final, which then goes on Spread Options with a normal letter.
- The Mockups guide explains: what a mockup is, lavender = Ravyn / mint = Trinity, finals are ChatGPT, the 2–3 cap, layout-only checks, the dashed 2:1 box, dots don't reach the showcase, and the M-letter series.
- **First mockup:** Ravyn's S07 scene test was briefly on the options page; on 2026-10-15 it moved to Mockups as **S07-M1** (image `mockups/s07-m1.jpg`), with no stub left behind. The next real S07 ChatGPT option after F (still reserved for the S07-E redo) takes **S07-G**, no skipped letter.

## The four labels

Every card has exactly one status, set in both `data-status` and the status chip:

| Label | Chip | Use it when |
|---|---|---|
| **Candidate** | `<span class="status st-cand">Candidate</span>` | A strong option. It could be the one, still being decided. |
| **Option** | `<span class="status st-opt">Option</span>` | Another version of the page to compare, including versions set aside for taste, color, story or canon reasons. |
| **Needs a fix** | `<span class="status st-fix">Needs a fix</span>` | **Fit problems only.** Something important (a face, a paw, a key character or detail) lands in the middle fold, off the page edge (past trim), or under the words (the text band). It's fixable if we like the idea. Never use it for taste, color, finish or canon. Those cards are **Option** plus a plain note. |
| **Jon's yes** | `<span class="status st-yes">Jon&#x27;s yes</span>` | Only after Jon himself has said yes to that exact version. Nobody else sets it on his behalf. |

**Check notes (Candidate cards only),** placed right after the chip and mirrored in `data-check`:

- `<span class="check ck-pass">Checks passed</span>` (green): it fits the page well (fold, trim and text all pass).
- `<span class="check ck-nits">Passed with small fixes</span>` (amber): it fits, with tiny touch-ups if chosen.
- `<span class="check ck-grey">Being checked</span>` (grey): just made and not looked over yet. This is the default for new renders.

**Plain notes:** a card can carry a short reason for Lois, written in plain words, e.g. `<p class="plain-note">Note: coat color off</p>` (placed before the `summary` paragraph). Use one on every Needs a fix card and on any Option card that was set aside for a reason.

The **"What do these labels mean?"** button (one button only, right under the dot legend at every width, on both Spread Options and Mockups; don't add a second copy in the filter chips) opens the plain-English guide. If you change a label, update the guide panel (`#labelGuide`) too.

Filter chips: All, Candidate, Option, Needs a fix, Jon's yes, plus the favorites filters (Any favorite, 2+ picks, T, F, R, J, L).

## Favorites (`favorites.json`)

```json
{
  "_comment": "...",
  "people": {
    "T": {"name": "Trinity", "color": "#0f766e", "picks": ["S01-I", "S02-D"]},
    "F": {"name": "Folio",   "color": "#7c3aed", "picks": []},
    "R": {"name": "Ravyn",   "color": "#1a1a1a", "picks": []},
    "J": {"name": "Jon",     "color": "#c9a227", "picks": []},
    "L": {"name": "Lois",    "color": "#e11d48", "picks": []}
  },
  "showing": {"S01": "S01-I", "S02": "S02-D", "...": "...", "S24": "S24-G"}
}
```

- `showing` is the image each spread shows on the showcase **right now**. It's the tie-break baseline: on a tie, the showcase keeps this image. Spread Options marks those cards "On the showcase."
- **Whoever changes picks also refreshes `showing` for that spread in the same edit.** After editing `picks`, work out the new winner by the rules below (or run the reference script) and put that letter in `showing` for the spread. Then the file and the page agree, and later ties stay put.

- `picks` are **page letters** (as shown on the cards), never render IDs. These are current favorites only, normally one per spread per person. Moving a pick means replacing that spread's letter.
- **Both pages read `favorites.json` at load time.** Editing that one file updates the dots on Spread Options *and* the Current favorites on the showcase. There's no second edit.
- `spread-options.html` also has a baked copy (picks only) (`const FAVORITES = {...}`) used only as an offline fallback. Keep it in sync when convenient (paste the `people` object), but the live JSON wins.
- **Example: "Mom likes S05-G"** → add `"S05-G"` to `people.L.picks` (remove any other S05 letter from Lois's list), set `"showing": {"S05": "S05-G", ...}` in the same edit, commit `favorites.json`, and publish. S05-G gets a rose **L** dot, and because Lois's pick outranks the desks, the showcase switches S05 to S05-G (unless Jon has an S05 pick, or S05-G is Needs a fix).
- Same for Jon: add the letter to `people.J.picks`. Picks are not labels. If Jon says "yes, that's the one," also set that card to **Jon's yes**.

## Showcase rules ("Current favorites" on `index.html`)

One image per spread that has cards on Spread Options, computed in the browser from `favorites.json` plus the card statuses on `spread-options.html` (`pickShowcase()` in `index.html`). For each spread, in order:

1. **Jon's pick** (J dot).
2. **Lois's pick** (L dot).
3. **Most desk dots** (T/F/R). On a tie, keep the image currently showing (`showing` in `favorites.json`). If that isn't among the tied versions, use Trinity's pick among the tied (then Folio's, then Ravyn's).
4. **No picks:** keep the current `showing` image if one exists, otherwise Folio's pick, otherwise skip the spread.

**Only real Spread Options cards count.** `pickShowcase()` only considers `main article.card[data-status]` on `spread-options.html` and drops any `-M<n>` letter; a pick for a letter that isn't a real card there (a mockup like S07-M1, a letter not in use, a typo) is ignored. `mockup_picks` is never read by the showcase.

**Eligibility:** a **Needs a fix** card can never be on the showcase. It's skipped, and the next rule applies. When someone's pick in a spread was skipped for this reason, the showcase shows a small hint under that spread: "a pick was skipped: needs a fix".

Under each image: the pickers' dots and the page letter, linked to `spread-options.html#<letter>`. Tapping the image opens the big viewer with arrows, as before. "Read text" shows only for spreads that have page text in `spreadText`.

The tie-break baseline lives only in `favorites.json` → `showing` (seeded 2026-10-15 with the 24 images showing then). Spread titles live in `SPREAD_TITLES` in `index.html`. The old `spreads/p0N-*.jpg` images stay in the repo; they're the offline fallback if the page data can't be fetched.

A reference copy of the rules in Python is at `/workspace/haj-batch/tmp/showcase_pick.py` on the box (`python3 showcase_pick.py <repo path>` prints the expected pick per spread; use it to refresh `showing`).

## Review lightbox guides (added 2026-11-20, kit v1.2.3 — from Book 2's review pages)

The review lightbox carries two independent guide toggles, inherited from Book 1's Final Pass pages and loved by the author — keep them on every review page version:

- **Seam guide:** an amber band spanning 44–56% of the spread width plus a dashed center line — shows what falls into the fold.
- **Lulu guide:** taken from the flipbook viewer's own print spec — trim at the page edge, safety frame at 0.5 in (5.88% inset on the square page).
- A **shared page-settings panel** (guides + captions) sits over the review pages, with settings **persisted per device** — the author sets her guides once and they stay set.

## Lightbox backdrop + overlay family (added 2026-11-21, kit v1.2.5 — from Book 2's review pages)

- **A lightbox/modal backdrop is `position: fixed` + `inset: 0` with `height: auto`** — both edges anchored, NEVER an explicit vh/dvh height on the overlay box: when top, bottom AND height are all set, the height wins, the bottom anchor is ignored, and the backdrop inherits every viewport-unit under-measurement (on mobile browsers `100dvh` can under-measure the fixed containing block by roughly the chrome height, leaving an undimmed strip at the bottom). Viewport units are safe only as a **max-height CAP on inner content**, where under-measurement fails safe (the content renders a touch smaller and still fits).
- **The rule covers the whole overlay family** — lightbox, settings-drawer scrim, and the drawer itself all anchor both edges with `height: auto` (a drawer anchored at top only gains `bottom: 0` to join the pattern). Scroll-lock sets `overflow: hidden` on **html AND body** (body alone is insufficient — the document element is the scrolling box).
- **Landscape goes side by side:** in short landscape viewports, a lightbox becomes a grid — the plate dominant at near-full viewport height in its own column, the text demoted to a **side rail** (caption, counter, prev/next, guide toggles) that scrolls internally if it overflows; nothing clips and nothing leaves the frame. Guide overlays are measured against the IMAGE box, not the spread box. Build caution: a media block placed before its base rules in the sheet must out-specify them (prefix its selectors) or lose silently.

## Family-grouped review plates (added 2026-11-21, kit v1.2.5)

When a review page's plates fall into families (Book 2: the E environments / R rooms of REFERENCE-CODES), the page may present them **grouped by family instead of interleaved in story order**: one labeled panel per family, each on a faint per-family tint wash (warm families get distinguishable washes — e.g. sage vs ember at ~7% alpha) with a gold kicker-style sub-header. The lightbox walks the grouped order, extras sheet last. Grouping is per-surface: another surface of the same project (the showcase deck) may keep story order — the codes, not the order, are the shared language.

## One lightbox, several lists; reference decks keep natural aspect (added 2026-11-21, kit v1.2.5)

- **A review page can host several reference decks on ONE shared lightbox** by walking a *current list*: each list keeps its own count noun and end behavior ("Plate N of 13" for plates, "Illustration N of 15" for reference art). Opening a deck swaps the list, not the machinery.
- **Reference art keeps its natural aspect** in a deck — never the uniform-crop shortcut: the stage height follows the active slide (measured, plus a fixed allowance), so odd-shaped reference images are never cropped to the house ratio.
- **Print-guide overlays belong to plates only:** reference entries carry a `plain` flag — the lightbox builds them with no seam/Lulu overlays, while plates in the same lightbox keep theirs.

## The take switcher — N takes per slot, data-driven (added 2026-11-21, kit v1.2.5)

A review card that holds several takes of one slot (an adopted plate, a color alternate, a reimagined plate) carries a **take switcher**: ‹ › buttons (real `<button>`s, 44px targets) + a counter reading "Take X of N".

- **Takes are DATA, never markup duplication:** each slot's entry carries an ordered `takes: [...]` list (or a takes map keyed by the slot's code); the counter is always rendered from the list length — the total appears nowhere in markup, script, or styles.
- **State is per-card and independent,** defaults to Take 1 on load, and does not persist; one card's take never affects a neighbor. A single-take entry (e.g. the extras sheet) gets no switcher.
- **The lightbox resolves the card's selected take,** so the big view always matches the card — and stepping through the lightbox shows every card at its own selected take; the lightbox caption appends the take context ("· Take 2 of 3").
- **Adding a take is a data-only change:** one image file + one list entry per surface. (Proven on Book 2: Take 3 — fully reimagined plates for all 12 place slots — wired into both Places surfaces touching nothing but list entries and image files.) A switcher tap must never trigger the host deck's navigation, and only the centered deck slide's switcher stays in the tab order.
- Switcher buttons hold one fill in every state — no `:hover`-dependent opacity/fill (the locked deck-arrow lesson, PAGE-POLISH).

## Publish process

1. Start from current `main` and note its sha. Create a branch (`cursor/<short-topic>`). Commit only the files you meant to change.
2. Push the branch, then **fast-forward** `main` to it (e.g. `gh api -X PATCH repos/MyDigitalStudioz/Harlows-Accidental-Journey/git/refs/heads/main -f sha=<sha> -F force=false`). If `main` moved, rebase or redo your change on the new main; don't overwrite.
3. Wait for the Pages build (`gh api repos/.../pages/builds/latest` → `built <sha>`).
4. Fetch the live file with `?v=<short-sha>` and compare its size/SHA-256 with the committed file.
5. Verify in a browser: the card count is unchanged unless you added cards (count `main article.card`; it's 163 as of 2026-10-15, after the S07 mockup moved to Mockups as S07-M1), the Mockups page count (5 as of 2026-10-15 evening: S07-M1 Ravyn, S07-M2/M3/M4 + S10-M1 OpenAI via Codex), the nav works both ways on all three pages, only the four labels appear, no script errors, and it looks right at 390px wide.
6. Only then share the link, with `?v=<short-sha>`.

## Never

- Never force-push, and never rewrite published history.
- Never touch the `Harlows-v2` branch (or the other `Harlows-v*` branches).
- Never re-letter, reorder, delete or reuse card letters.
- Never put mockups on Spread Options or the showcase; they live on `mockups.html`.
- Never use "Banked", "Provisional", "Approved", "locked" or "final" wording on cards or in `favorites.json`. Desk recommendations aren't a separate word; they fold into **Candidate** (with its check note) or a plain note. Only Jon gives a yes, shown as **Jon's yes**.
- "Farrelli Farms" door lettering on the S08 truck is canon. Never describe it as an error.
- Never use **Needs a fix** for anything but fit (fold, page edge, text band).
- Never put a Needs a fix card on the showcase.
- Never delete the old `spreads/p0N` images.

## The BookVizon control + lightbox standard (added 2026-12-08, kit v1.2.6 — from Book 2's V2 port + Marmalade's rebuild)
The spread-review page IS this system — future books start from it, not from a bespoke deck.
- **One take selector everywhere:** a compact hug-width pill (steppers + code chip + "n of N") sitting directly under the art it changes, on cards and in the lightbox alike; the chip turns gold on the current (in-book) take. The lightbox take pill steps the open plate through its takes and syncs the card behind it.
- **Clean art:** no arrows ride the art; guide/seam icon buttons live on the lightbox's top row, not over the image. The lightbox panel order is take pill → caption → walk pill.
- **The detached-node rule:** any control that rides a rebuilt container is held by direct reference, never re-fetched by id after a replaceChild — and a probe that only exercises the first render does not cover it; E2E flows step past at least one rebuild.
- **The author's draft art is never a take.** Draft illustrations are reference fuel in their own deck/section only — never a "take" inside a finished-spread card.
- **Deck captions:** splice caption leads by boundary search, never by full-string match — deck files mix literal em dashes with `&mdash;` entities.
- **Lead takes are pixel-verified.** A review deck's lead take must be pixel-verified against the book it mirrors; a caption claiming a pick is not proof of display order.
- **Caption clamp:** long captions clamp to 4 lines with a More/Less toggle (the lightbox caption gets the same treatment, re-fit on caption change) — archival captions stay available but never dominate the page. Tag pills stay SHORT and are allowed to wrap inside their card.
- **Bookend carding model:** the review page cards the covers and the opening/end pages alongside the spreads. Flyleaves are NEVER carded (quiet pages, not review items). The opening spread cards as OP1 = legal page (left) and OP2 = intro page (right); the end spread as EN1 = author's note (left) and EN2 = end picture (right). Until a book's own pages are built, the sister book's finished pages card as Take 2 models behind the book's own placeholders (Take 1). Front and back covers card as SEPARATE cards (front card / back card), takes paired by number in the captions — Front N was designed with Back N.
