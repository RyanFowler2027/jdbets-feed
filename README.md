# jdbets-feed

Daily JDBetsHQ picks feed for Ryan's Sports Network (https://slate-amber-birch-vivid.grok.me).

The app's **JDBetsHQ** tab reads this file on the server:

```
https://raw.githubusercontent.com/RyanFowler2027/jdbets-feed/main/feed.json
```

The app caches the file for about 10 minutes, and GitHub's raw CDN can hold an older copy for about 5 minutes. A daily update usually shows up within about 15 minutes, with no republish. This repo is public on purpose: the app has no GitHub login, and the file only holds public YouTube picks.

## Daily update

Overwrite `feed.json` on `main` with the new day's data. Keep the same shape. Always rewrite the whole file, including the full `history` array (one row per graded day since `trackingSince`). Do not invent results. Only use graded picks from the tracker.

## feed.json schema (version 1)

| Field | Type | Meaning |
| --- | --- | --- |
| `version` | number | Schema version. Current: `1`. |
| `updatedAt` | string | ISO 8601 time the feed was written, UTC (`Z`). The tab shows it in Eastern Time. |
| `channel` | string | `@JDBetsHQ`. |
| `trackingSince` | string | `YYYY-MM-DD`. First tracked day (`2026-12-23`). |
| `today` | object | Today's video and picks. |
| `today.date` | string | `YYYY-MM-DD` of today's slate (Eastern). |
| `today.video` | object | `{ "id", "title", "url" }`. |
| `today.pickCount` | number | Number of straight plays listed (parlay not included). |
| `today.summary` | string, optional | One plain sentence about today's card. |
| `today.picksBySport` | array | Groups: `{ "sport": string, "picks": Pick[] }`. |
| `today.parlay` | object or null | `{ "legs": number, "odds": string, "counted": false, "note": string }`. |
| `yesterday` | object or null | Graded results for the previous slate. `null` if not graded yet. |
| `yesterday.date` | string | `YYYY-MM-DD`. |
| `yesterday.video` | object | `{ "id", "title", "url" }` of the video that posted those picks. |
| `yesterday.record` | object | `{ "wins", "losses", "pushes" }`. |
| `yesterday.summary` | string, optional | Short plain summary. |
| `yesterday.highlights` | string[] | What hit. |
| `yesterday.misses` | string[] | Notable misses. |
| `yesterday.parlayNote` | string or null | Parlay result. Parlays are not counted. |
| `record` | object | Overall since `trackingSince`: `{ "since", "wins", "losses", "pushes", "pct", "note"? }`. `pct` is wins / (wins + losses), rounded, pushes excluded. |
| `agreesWithApp` | array | `Compare[]`. JD picks that match the app. |
| `disagreements` | array | `Compare[]`. JD picks where the app is on the other side. |
| `notes` | string[] | Extra plain notes (for example, props the app doesn't cover). |
| `history` | array | Daily records, oldest first: `{ "date", "wins", "losses", "pushes", "voids"?, "video"? }`. |

### Pick

```json
{ "pick": "Kings +9.5", "odds": "-102", "matchup": "PHI @ SAC", "betType": "spread", "note": "optional" }
```

- `pick` (string, required): the play as JD said it.
- `odds` (string or null): American odds, like `"-110"` or `"+108"`. `null` if not stated.
- `matchup` (string or null, optional)
- `betType` (string, optional): `spread`, `total`, `moneyline`, `prop`, `side`.
- `note` (string, optional): plain note, such as a garbled caption.

### Compare

```json
{ "pick": "Kings +9.5", "sport": "NBA", "appPick": "Kings +9.5", "appBand": "Best Bet", "appConfidence": 9.6, "bestBet": true, "note": "optional" }
```

- `pick` (string, required): JD's pick.
- `appPick` (string, optional): the app's pick on that game.
- `appBand` (string, optional): `Best Bet`, `High`, `Mid`, or `Low`.
- `appConfidence` (number, optional): app confidence, 0 to 10.
- `bestBet` (boolean): `true` when the app lists it as a Best Bet. The tab highlights these.
- `sport`, `note` (optional).

The app ignores unknown fields and skips list items that are missing `pick`. If `feed.json` is missing or not valid JSON, the tab says "JDBetsHQ update not available yet".

## Short example

```json
{
  "version": 1,
  "updatedAt": "2026-12-29T17:42:40.585Z",
  "channel": "@JDBetsHQ",
  "trackingSince": "2026-12-23",
  "today": {
    "date": "2026-12-29",
    "video": { "id": "18hTD43MdsM", "title": "TUESDAY MONEY CHASERS", "url": "https://www.youtube.com/watch?v=18hTD43MdsM" },
    "pickCount": 1,
    "picksBySport": [
      { "sport": "NBA", "picks": [ { "pick": "Kings +9.5", "odds": "-102", "matchup": "PHI @ SAC", "betType": "spread" } ] }
    ],
    "parlay": null
  },
  "yesterday": {
    "date": "2026-12-28",
    "video": { "id": "Zdohm8IJhPU", "title": "MONDAY MONEY CHASERS", "url": "https://www.youtube.com/watch?v=Zdohm8IJhPU" },
    "record": { "wins": 13, "losses": 6, "pushes": 1 },
    "highlights": ["NHL went 10-2."],
    "misses": ["Dahlin and Panarin missed."],
    "parlayNote": "His 10-leg parlay at +955 hit. Parlays don't count toward his record."
  },
  "record": { "since": "2026-12-23", "wins": 39, "losses": 45, "pushes": 1, "pct": 46 },
  "agreesWithApp": [
    { "pick": "Kings +9.5", "appPick": "Kings +9.5", "appBand": "Best Bet", "appConfidence": 9.6, "bestBet": true }
  ],
  "disagreements": [
    { "pick": "Texas -36.5", "appPick": "East Texas A&M +36.5", "appBand": "Best Bet", "appConfidence": 10.0, "bestBet": true }
  ],
  "notes": [],
  "history": [
    { "date": "2026-12-28", "wins": 13, "losses": 6, "pushes": 1 }
  ]
}
```
