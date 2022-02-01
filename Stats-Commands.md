These commands display data from Table Bot's race database. As of now, only races played as part of Lounge events are counted. 

## Popularity Commands

`?populartracks <rt/ct> (tier) (days)` — Displays the most played tracks

`?unpopulartracks <rt/ct> (tier) (days)` — Displays the least played tracks

## Track Commands

`?besttracks <rt/ct> (playername) (tier) (days)`: abbr. `bt` — Displays your top tracks based on your average points on the track. 

`?worsttracks <rt/ct> (playername) (tier) (days)`: abbr. `wt` — Displays your worst tracks sorted by average points. 

`?topplayers <trackname> (tier) (days)`: abbr. `tp` — Displays the top players for a track based on how many points they score on the track on average.

For the commands above:

- Specify a playername to look up information about them instead of yourself.
- Specify a tier (t1, t2, etc.) to look up information only in that tier.
- Specify days (7d, 31d, etc.) to look up only information in the last # of days.
- You can supply min=25 to only consider players who have played a track 25 times or more

## Misc Commands

`?record <opponentName>` — Displays your Win/Loss record against another Lounge player. 