# Premier League What If - phone-friendly prototype

## Open it
This is a static website. You can test it from an iPhone without installing a coding app:
1. Upload the contents of this folder to your existing private GitHub repository.
2. In GitHub, open **Settings -> Pages**.
3. Set the source to **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
4. Open the published Pages URL on your phone.

You can also open `index.html` locally, but the data is fetched from GitHub at runtime, so use a browser with internet access.

## Data
The prototype loads:
- `player_seasons.csv`
- `matches.csv`

from the public `ethankaufman/PL-History-Dashboard` GitHub repository, filtered to completed Premier League seasons 2021-22 through 2025-26. The upstream project documents 18,662 player-season rows and 13,166 matches across all seasons, and says its player-season statistics come from the Premier League's public statistics service. The data is loaded directly from the upstream repository; this prototype does not copy or redistribute those CSV files.

Sources:
- https://github.com/ethankaufman/PL-History-Dashboard
- https://github.com/openfootball/england (open public-domain match data alternative)
- https://www.football-data.org/pricing (free API is useful for basic fixtures/results/tables, but not enough for deep historical player stats)

## Important data-rights note
This is a research/testing prototype, not a commercial data license. The upstream history project uses multiple sources, including Premier League public statistics and football-data.co.uk. football-data.co.uk explicitly limits its free CSVs to private/academic use and says commercial use is not permitted without another arrangement. Before public monetization, obtain appropriate rights for each underlying data source or replace it with a commercially licensed provider.

## Simulation limitations
Historical team results and player season totals are real source records. The what-if points/goals output is currently a transparent heuristic, not a full match-level re-simulation. It does not yet model replacement player, role/position, tactics, transfer timing, teammate interactions, opponent matchups, injuries or schedule effects. It is intended to test the workflow and expose the model assumptions before we build a credible simulation engine.

## Next development stage
1. Validate source CSV headers and season/player/team mappings.
2. Add explicit outgoing-player replacement (or specify a vacant squad role).
3. Build match-level expected-goals / scoring simulation calibrated against real season outcomes.
4. Add AI chat via a secure server function (never expose an API key in `index.html`).
5. Add accounts and usage limits only after simulation quality is validated.
