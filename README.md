# Little Witch in the Woods: Fish Finder & Sell Price Reference

Static page. A "catchable here, now" filter (fishing area, time of day, shadow size, rarity, cat) shows matches sorted by sell price, so you can decide in a few seconds whether to cast here. A full sortable, searchable table of all 60 fish sits below it.

## Data

Parsed from `../source_bloxodes.html` (bloxodes.com, "All 60 Fish and Where to Catch Them in Little Witch in the Woods", https://bloxodes.com/wiki/little-witch-in-the-woods/fish, fetched 2026-12-02; page itself says "Updated on November 1, 2026") via `../parse.py` into `../parsed.json`, then embedded in `data.js` by `../gen_data_js.py`.

60 fish parsed, two flagged items: one multi-area entry (Mountain Urchin, caught at both Green Forest Waterfall and Wisteria) and one price-vocabulary oddity in the source itself (Coral Flower Crab lists a flat "400 gold (special)" with no separate numeric special price, unlike every other fish's "X gold (Y special)" pattern). Both are preserved as-is, not smoothed over.

## Files

- `index.html` — the page
- `data.js` — the 60 fish's area/time/shadow-size/rarity/sell-price/cat-preference data (also usable from Node via `module.exports`)
- `test.js` — known-answer tests, run with `node test.js`

## Caveat

Single source. Verify in-game.
