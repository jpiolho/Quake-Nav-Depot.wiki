# Downloading

## All navs

If you want to download all the .nav files, there's now an always up-to-date build under 'Releases'. [You can find it here.](https://github.com/jpiolho/Quake-Nav-Depot/releases/tag/latest).

Just extract this zip in your /rerelease folder and you're good to go!

## Individual navs

When you download a .navjson file from the depot, it comes in json format. This is not compatible directly with the game, so first you need to convert it to a .nav file. You can do this easily with the [nav2json](https://github.com/jpiolho/nav2json) program.

1. Drag and drop .navjson onto nav2json.exe program
2. Verify that a .nav file was generated in the same folder as the .navjson
3. If you don't have the .bsp file for the map, you need to download and install that separately. If you open the .navjson with Notepad or similar usually you can find links to download the bsp near the top of the file.

### Installing

Installing it is just as easy as putting the file in the correct folder

1. Copy the .nav file to `Quake/rerelease/id1/bots/navigation` folder

# Playing

If you're not using a mod that allows you to easily level select, you can do some commands with the console in order to play on custom maps.

## Method 1
Use the "Local Play" to set up a bot game and then use the console `changelevel <mapname>` and all your bot settings will carry over to the map.

## Method 2
Open the console and type:
1. Type `deathmatch 1` ([or pick your favorite deathmatch mode](https://quakewiki.org/wiki/deathmatch))
2. Type `coop 0`
3. Type `maxplayers 8`
4. Type `map <mapname>` replace `<mapname>` with the name of the map you want to play on
5. Add bots via "addbot" command
