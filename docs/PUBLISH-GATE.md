# Publish Gate — four-part diff, one source of truth

Locked after the Book 1-era regressions (Oct 2026). Applies to every design publish in the system — pages, boards, covers, flipbook visuals.

## The rules
1. **One source of truth:** nothing ships unless it is in the design source (the artifact / design file) first. Any change ever made directly to a published file gets ported back into the source in the SAME round.
2. **Four-part pre-publish diff** of the new export against the currently LIVE build — any unexplained difference BLOCKS the push:
   - (a) **Palette tokens** — every color variable/value compared
   - (b) **Copy markers** — the strings that prove the intended copy is present and the old copy is gone
   - (c) **Image inventory** — hash every embedded image and compare the sets; add a warm/cool pixel signature when tone matters
   - (d) **File size** — a size jump is a finding, not a footnote
3. **Share assets ride along:** og-image + screenshots are re-captured from the new build and pushed in the same pass as any visual change — never left stale.

## Companion gates
- **Flipbook changes** additionally pass the port gate (RUNBOOK Step 3): AST/scope census + cold-boot behavior probes in Chromium and WebKit, before and after shipping.
- **Selective/masked image edits** additionally produce a change map: verify the target moved as intended AND the off-target is ~untouched. A target-only check is not verification.

## Companion gates (added 2026-12-08, kit v1.2.6 — from Marmalade + Book 2)
- **Byte-verify is not behavior-verify.** After ANY edit to a data-driven page, run the render E2E before calling it done — an md5 match only proves the bytes uploaded faithfully, including broken ones.
- **Fetch every new asset live.** A swap's verification includes a live fetch of each new deck/page asset URL itself (HTTP 200 + valid image + size/hash) — not just the HTML, not just the book pages.
- **Sweep every surface after a swap.** Verify EVERY surface that carries the art matches the keeper (all book editions, the standalone viewer copy, the deck) — a stale copy on a side surface is the classic miss.
- **A probe rig mirrors the real file layout.** Serving a page without its sibling data files manufactures errors that don't exist live; an error found in a stripped rig is a rig finding until reproduced against the real layout or the live URL, and is reported that way.
