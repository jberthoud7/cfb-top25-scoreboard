# CFP Top 25 Scoreboard

A single-page dashboard showing the current College Football Playoff Top 25 with each ranked team's game for the current week: live scores, finals (W/L and margin), and upcoming kickoffs with TV info.

## Run it

Open `index.html` in any modern browser. No build step, server, or API key needed.

- Loads data once on open; click **Refresh scores** or reload for the latest.
- Filter by Live / Final / Upcoming / Bye.
- View a different regular-season week with `?week=N` (e.g. `index.html?week=12`).
- Falls back to the AP Top 25 before the first CFP rankings are released.

## Data

Uses ESPN's public (undocumented) site API, which is free and needs no key:

- Rankings: `https://site.api.espn.com/apis/site/v2/sports/football/college-football/rankings`
- Scores: `https://site.api.espn.com/apis/site/v2/sports/football/college-football/scoreboard?groups=80&limit=300`

Because the API is unofficial, its response format may change without notice.
