
[observer tool]

***
# Modules
## Caster Lower Thirds
1. Add Casters/Analysts
* Add Names
* Select Social Media Platform
* Add social media handle
* Click Add
![Casters and Analysts](https://i.imgur.com/SfSZtwi.png)

2. Assign Casters and Analysts to their respective set of lower thirds
![Lower third set 1 and set 2 ](https://i.imgur.com/XCuuaKy.png)
The Swop button switches the left and right lower thirds

The links can then be added as a browser source to OBS/vMix/whatever
http://localhost:3003/pages/op-rcv-caster/gfx.html?set=1
http://localhost:3003/pages/op-rcv-caster/gfx.html?set=2

***

## RCV-Teams
Used to set current matchup and generates overlays
- Team names and tags
- Format (bo1/bo3/bo5)
- Match score
Winning team is highlighted based on score

[Anleitung---]
Unset: remove current game
Clear Matches: clear history of matches played

### Talk
Shows team names and tags for caster cams / similar screen
### Ingame
Ingame overlay for top scoreboard, scores are only shown when format is not bo1
### Pause
History of all saved matchups

***

## RCV-Tournament-tree
To show a tournament tree (single elimination only for max. 8 teams)
- Team names and tags
- Format (bo1/bo3/bo5)
- Results

Radio button applies team tags and names to rcv-teams
Winning team is highlighted based on score
[anleitung]

***

## Champ Select
Observer Tool required (Champselect synced)
Infos are configured in rcv-teams
Add link to obs/vmix/whatever

***

## RCV-Rune-gfx
API Key required
To display runes during spectator delay (requires game to be live)

Next step to go to next matchup (top-jgl-mid-bot-sup)
Previous step to go to previous matchup
Toggle to show/hide

http://localhost:3003/pages/op-rcv-rune-gfx/gfx.html

***

## Ingame
Requires Observer tool (Ingame synced)
To show Item purchases, level ups, and inhib timers
1. Select which item purchases and level ups to show (ctrl-click to select multiple) and save settings
[screenshot]

Show Inhibtors to display inhib respawn timers
http://localhost:3003/pages/op-league-in-game/gfx/ingmae.html

***

## End of game
Requires matchv5 API (API key required)
### Gold graph
Shows only gold graph

http://localhost:3003/pages/op-league-end-of-game/gfx/gold.html
### Pick-Ban order
Only works if champselect was synced at game start

http://localhost:3003/pages/op-league-end-of-game/gfx/pick-ban-order.html
### End of game
Shows Item builds, can be toggled to show damage stats

http://localhost:3003/pages/op-league-end-of-game/gfx/end-of-game.html
### All in One
All stats combined (excluding Items)

http://localhost:3003/pages/op-league-end-of-game/gfx/all-in-one.html