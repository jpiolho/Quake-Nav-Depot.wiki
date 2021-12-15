This page was written by JPiolho:

Having done the navigation for a lot of maps now, I've gathered a bunch of suggestions and ideas for future improvement of the bots. Either by Quake developers or community made mods, I wanted to have a list public for reference for everyone, so that they can reference it and that I can keep it updated. So, without further ado, here's the list:


## Bugsfixes
* Dying while having the nav editor open, turning it off and then respawning, will crash the game.
* When linking an elevator top and bottom together, it creates a two-way elevator. The top one should be 'Walk Off Ledge'.
* ~~Improved edict detection. e2m6 and e3m4 have issues when loading the navs that the links will have different edicts connected to them instead of the ones that it was saved with.~~

## Editor
* View traversals for the currently selected node, just like bot_drawnavnodes 1.
* Fixing the dynamic traversal issue:
  * Able to trigger traversal generation for the currently selected node, instead of only when saving.
  * Able to toggle lock these traversals so they don't change on save, unless the node gets moved / flags changed.
* ~~When inside a liquid, create a node in front of the player instead of where aiming in the distance. Makes it a lot easier to do big stretches of water.~~
* ~~Cvar to set the default node radius~~
* ~~Cvar or toggle to allow node placement anywhere. Makes it easier to do some special areas where there's a lot of complex geometry.~~
* ~~Toggle to allow locking the Z level of a node when moving it.~~
* Console command to teleport to a specific node id. It would be super useful when linking teleports together.

## Navigation
* **Low Priority node flag**: Bot will favor another route if available before considering this one. Useful to do 'logic' if a route needs some trigger first.
* **Strafe longjump**: Bot will jump further by doing a strafe jump. Some deathmatch maps have items that you can't get to otherwise.
* **Rocketjump**: Bot will attempt to jump up with a rocket. Only if it has health to spare. 
* **Walk / jump if unobstructed**: Kinda like a Hazard node but for links. It traces towards the next node to check if there's a collision. If there is, then this link is no-go. Useful to check if certain paths are available.
* **Wait**: Bot waits here for a few seconds. Useful when some triggers or actions are delayed.
* **Multiple Train edicts**: Train links are able to use multiple edicts. Eg, to support e3m4 which has 2 trains going around in the same path.
* **Chain multiple edicts**: Being able to chain multiple edicts into a link. Eg, need to click 2 buttons before proceeding. Need to shoot 4 things before proceeding. Plenty of id1 maps have these kind of puzzles.
* **Keys**: If a door / button that the bot wants to use requires a key, it needs to fetch that key first. Co-op support basically.
* **Goal node flag**: Bots will, in general, move toward to this node, eg: level exit. Although this probably would need to be a bit more complex like with multiple goal nodes that get disabled along the way to create some 'progression'.

## Behavior
* **Underwater**: If running low on air, surface for a gasp if close to surface.
* **Lava**: Lava nodes are no-go unless bot has pentagram which allows him to move through lava. This would allow the lava secret in e1m8.
* **Slime / Acid**: Bot avoids taking these unless it has the protection suit or has no other option. An estimate of damage that it would take could be factored into the decision so it could potentially traverse these nodes without the suit if it has enough health to do so (also to prevent literally killing themselves)
* ~~**Panic**: Sometimes it's possible to save yourself from lava, slime and acid. So if the bot ends up falling into these, make it try to escape to the closest safe node if there's a path. Regardless if it has a pentagram or suit.~~
* **Water air time**: Similar logic to the previous, in that calculates distance underwater to know if it needs a suit or not before attempting to traverse a path. This can get messy though, like.. how to distinguish between paths that are fully underwater and those where it can take a gasp in the middle. This could potentially be solved by using the 'force air gasping' trick right now which is to put a non-underwater node in the middle of the path.

## Crazy ideas
* Randomized paths: Currently bots take the fastest route to an item. They could alternatively take a more random route so less traveled paths get some action too. Probably only useful in deathmatch maps.
* Underwater nodes are spheres instead of cylinders, in terms of radius and visuals.


