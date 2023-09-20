[Home](https://bitbucket.org/danielwhite94/rpg64/wiki/Home)

# General #
* make Map stuff into a lib that can be used from all sub-projects
* use marching squares in map generation and graphics to blend between e.g. water and land (see [here](https://www.reddit.com/r/gamedev/comments/261na5/2d_tiles_creating_smooth_transitions_between_tile/) or wikipedia)
* if movement fails for player or constant velocity object, would look better if moved up to the object rather than not moving at all
* fix various gen algos which essentially round x/y/w/h values given to nearest region due to bug

# Map Editor #
* MainWindow::mapNew needs to check if already exists, and needs to clear etc
* MainWindow::mapSaveAs needs finishing
* MainWindow::mapClose unsaved changes case needs finishing
* MainWindow::mapGetUnsavedChanges needs implementing
* change grid line caps - look at top left corner say with all grids on
* all functions to avoid redoing things we do, such as:
	* getting tile sizes, and others
		can perhaps be const epressions or w/e for all
	* get drawing area width/height functions
	* get inverse zoom factor function which can be more optimised
* random idea: our directory will completely match slippymap
	and so can just point webpage at these directories after ensuring everything is rendered in the editor
* random code:
	MapTiled::createDirs(map); // .. not needed if map has it generated properly
	MapTiled::generateTileMap(map, 5, 0, 0);
* will want noise to be cohesive at edges so that stuff like height/temp always match
	even if one region is generated earlier than another
	so basically seed consistently, use consistent PRNG algos, etc
* what properties then need editing?
	demogen does the following
	* base textures??? (look into textures)
	* uses noise + factors to generate height and temperature, sets moisture to 0
		uses generic noise logic and modify tiles with potential for threading etc
	* recalculates stats (such as min/max height etc) ready for normalising etc
		this is done often
		may have to do by marking cached values dirty etc
		or just marking whole thing as dirty and redoing when needed
		or even redoing all the time after each operation
		needs thought
	* calculate sea level
		uses generic binary search
	* glacier generation
		uses ???
	* recalc stats
	* sea level again
	* moisture/river calcs
		uses ???
	* recalc stats
	* sea level again
	* calc alpine, cold, hot, river moisture thresholds
	* choose biomes: water, snow, grass, sand etc
		all in one modifytiles call essentially
	* then starts calculating land mass, arable area etc
		this all just comes straight from stats by the looks of it
	* add towns
	* generate npcs/animals etc
		modify tiles
		adds objects though
* want view modes for things like height, temperature, lattitude, etc etc
* probably want a minimap showing the whole 256x256 possible map and what regions you are currently looking at
* consider a scale of sorts for the map
	either written at the bottom like say an os map
	or perhaps outside of the image itself, like a graph with axes
* can have a 'play' button which launches the engine with the right map file and with the player positioned where the centre of the screen is currently