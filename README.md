# jc-hyrox-record

Personal HYROX results tracker PWA (Jason Chong / Esther Li). Vanilla HTML/CSS/JS,
no framework, no build step. CMD/terminal style. Works offline after first load;
add to home screen from the browser.

Development flow: in-chat mockup → Muse space → this repo. GitHub only hosts
major-version releases; day-to-day iteration happens in mockups/space.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (UI + logic). `APP_VERSION` constant near top of the script. |
| `data.json` | All race data. **New race = edit this file only.** |
| `version.json` | `{"version": "1.0", "dataVersion": 1}` — app version + data version the release shipped with. |
| `sw.js` | Service worker. Cache name includes app version (`jc-hyrox-v1.0`). |
| `manifest.json`, `icon-*.png`, `apple-touch-icon.png` | PWA install metadata/icons. |

## Update behaviour (on launch)

1. App fetches `version.json` and `data.json` network-first with a cache-busting
   query, so a fresh deploy is seen immediately.
2. If `version.json.version` differs from the running `APP_VERSION`, a banner
   offers the update; tapping it updates the service worker and reloads once.
3. If `data.json.dataVersion` is newer than the cached copy, the new data is
   rendered and cached (small "race data updated" banner).
4. Offline: the service worker serves the cached shell + last `data.json`;
   the last-seen data is also kept in `localStorage` as a second fallback.

## Adding a new race (data-only update)

1. Append one object to `results` in `data.json` (schema below).
2. Bump `dataVersion` by 1 and set `updated` to today's date (`YYYY-MM-DD`).
3. Also bump `dataVersion` in `version.json` to match.
4. Commit/push. Installed PWAs pick it up on next launch — no app release needed.
5. Move the race out of `upcoming` if it was listed there.

## Releasing a new app version (major change)

1. Bump the version in **three places together**: `APP_VERSION` in
   `index.html`, `APP_VERSION` in `sw.js` (renames the cache, old cache is
   deleted on activate), and `"version"` in `version.json`.
2. Commit/push. Existing installs see the update banner on next launch.

## data.json schema

All times are **integer seconds**. Dates are `YYYY-MM-DD`.

```jsonc
{
  "dataVersion": 1,            // bump on every data edit
  "updated": "2026-12-13",     // date of last data edit
  "athletes": [
    { "id": "JC", "name": "Jason Chong" },
    { "id": "EL", "name": "Esther Li" }
  ],
  "results": [
    {
      "id": "jc-2026-05-08-hongkong-os", // unique, any string
      "athlete": "JC",                    // athlete id
      "date": "2026-05-08",
      "location": "Hong Kong",            // city only
      "category": "OPEN",                 // OPEN | PRO | DOUBLES | PRO_DOUBLES | MIXED | RELAY
      "division": "Open Men",             // full division name
      "divCode": "OS",                    // OS | PS | MD | WD | PD | MX | RE
      "partner": null,                    // partner/team names, or null for singles
      "ageGroup": "30-34",
      "finish": 5484,                     // seconds
      "agRank": 222,                      // age-group rank, or null
      "totalRun": 2531,                   // seconds, all 8 runs
      "totalStation": 2256,               // seconds, all 8 stations
      "rox": 697,                         // seconds, total roxzone
      "splits": {                         // seconds each
        "run1": 242, "ski": 280, "run2": 283, "push": 200,
        "run3": 306, "pull": 256, "run4": 312, "bbj": 332,
        "run5": 322, "row": 312, "run6": 312, "farm": 146,
        "run7": 314, "lung": 296, "run8": 445, "wall": 434
      },
      "note": "incl. 7-min penalty"       // optional
    }
  ],
  "upcoming": [
    {
      "athlete": "JC",
      "date": "2027-01-07",               // or null + dateWindow when day TBC
      "dateWindow": "2027-01-07/2027-01-10", // optional, only when date is null
      "location": "Hong Kong",
      "division": "Open Men",
      "divCode": "OS",
      "partner": null
    }
  ]
}
```

Notes:

- `totalRun + totalStation + rox` should equal `finish`. Where the official
  totals were available they are used as-is; individual splits may sum a few
  seconds differently (per-segment rounding in the timing data).
- Category filter buttons are derived from the data: e.g. a `PRO_DOUBLES`
  filter appears automatically once a Pro Doubles result exists.
- Derived values (PBs, best splits, paces, theoretical total) are computed in
  the app, per-event first, then best across events in the current filter.
  `ALL` best splits exclude relay.

## Adding an athlete (data.json only)

1. Add to `athletes`: `{"id": "XX", "name": "Full Name"}` — the header tab
   is generated from this list, no app change needed.
2. Add their races to `results` with `"athlete": "XX"` (same fields as
   existing entries; times in integer seconds) and any `upcoming` entries.
3. Bump `dataVersion` and set `updated`. Launch check picks it up.
