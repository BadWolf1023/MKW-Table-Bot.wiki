**Please Note:**

* You cannot start a war or load a room until the first race has finished. 
* Things in parentheses `()` are optional. They have defaults if you do not put them. Things not in parentheses are required. 
* Abbreviated versions of commands are noted if applicable (eg. you may use `?sw` instead of `?startwar`).
* When applicable, you can use player names instead of player numbers (eg. `?edit John 1 18` instead of `?edit 1 1 18`

## Main Commands: 

`startwar <format> <numberOfTeams> (room) (gps=numberOfGPs)`: abbr. `sw` — This loads the room and starts a war. Format must be FFA, 2, 3, 4, or 6. NumberOfTeams is how many teams are playing. In Lounge, you will not be able to start a war for anyone else. The gps= default is 3. Room can be specified with a fc, lounge name, or Wiimfi room id (rxx). 

`warpicture`: abbr. `wp` — This will update the room with any races that have been played, then display the table along with any errors that the room had. Please read the errors carefully, they may affect the table. To display both Lounge names and mii names (useful for comparing against a picture): “miis=yes loungenames=yes” after wp

## Utility Commands: 

`reset` — Resets the bot for the channel. Useful if you made a mistake, or if something odd is happening. 

`edit (<playerNumber> <GPNumber> <score>)` — If edit is run alone, a numbered list of players will be displayed. playerNumber is the player on that list. You can also use a player's Lounge name instead of playerNumber. GPNumber is the GP number you are editing their score for. Score is what you are changing that player's GP score to. 

`dcs` — Displays a list of the room's disconnections. Use this information to correctly run dc. 

`dc <playerNumber> <on/before>` — playerNumber is the number on the list for ?dcs. If that DC was on the results for that race, do ?dc <playerNumber> onresults. If they DCed before that race, put before. This is an important command that can quickly fix tables. 

`earlydc <gpNumber>` — Use this command when someone DCs on race one of a GP. Do not use if someone DCs before race one (ie. not on results). This is an important command that can quickly fix tables. 

`penalty (<playerNumber> <amount>)`: abbr. `pen` — This will penalize a player. If penalty is run alone, a numbered list of players will be displayed. playerNumber must be a number on that list. Amount is the amount that a player will be penalized by. If you want to reverse a penalty, just make this amount negative. 

`quickedit <playerNumber> <raceNumber> <placement>`: abbr. `qe` — Use this command when someone has blank race time, or a tie has occurred. It will correctly adjust all placements and scores to match what is given. You can also use a player's Lounge name instead of playerNumber. 

`changetag <playerNumber> <tag>` — Changes someone's tag. You can also use a player's Lounge name instead of playerNumber. 

`raceresults (raceNumber)`: abbr. `rr` — This will display the race's results for that raceNumber. If no raceNumber is given, the most recent race's results will be displayed. 

`races` — Displays all the tracks the room has played: useful for avoiding repicks.

`fc (loungeName)`: Displays the friend code of that Lounge name.

`allplayers`: abbr. `ap` — Displays all the players that have been in the room.

`rxx` — Displays the rxx number(s) of the room that is currently loaded. You can use this rxx number to load a room up to 24 hours after the room closes. This is useful because you cannot table a war after the room has closed unless you have the rxx number. Also gives you the link to the room's page on the wiimmfi website.

`changename <playerNumber> <name>` — Use this command to change a player's name on a table to something else. You can also use a player's Lounge name instead of playerNumber.

`tabletext`: abbr. `tt` — Gives you the table text for the current table loaded. Useful for when Lorenzi’s site is down or when you need to make final edits before submitting the table.

`undo` — Undoes any command that modifies your table. Can be used multiple times if needed.

`mergeroom <yourLoungename>`: abbr. `mr` — This command is merely for merging rooms when a room dies, and you don’t want to have 2 separate tables. This command should work perfectly if there are no subs. With subs, it will generally only work if the room changes between gps. 

`removerace <raceNumber>` — Removes a race’s results from the table (used when multiple people DC causing the race not to count). Should be used immediately after the war picture updates.