# trailingzero-data

The data shown on the trailingzero site, prepared elsewhere. Don't edit the files by hand: they are overwritten.

| Path | What it is |
|---|---|
| `football/leagues.json` | The competitions: id, name, country, tier |
| `football/league-tables/<league>.json` | Every past season's final table, one row per team, and this season's table when the file was written |
| `football/current-season.json` | This season's tables so far, all leagues; updated by itself |

A row is: season, club, played, won, drawn, lost, goals scored, goals conceded, points, position, teams in the league, relegated,
points deducted, promoted, and the club's name at the time if it was another one.
