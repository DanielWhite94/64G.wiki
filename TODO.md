[Home](https://bitbucket.org/danielwhite94/rpg64/wiki/Home)

# General #
* make Engine into a lib that can be used from all sub-projects
* use marching squares in map generation and graphics to blend between e.g. water and land (see [here](https://www.reddit.com/r/gamedev/comments/261na5/2d_tiles_creating_smooth_transitions_between_tile/) or wikipedia)
* if movement fails for player or constant velocity object, would look better if moved up to the object rather than not moving at all
* fix various gen algos which essentially round x/y/w/h values given to nearest region due to simply not checking
* bug somewhere as we still get 'tearing' in some maps, even when generating with single thread
	seems to be continious runs of tiles in a region, wrapping around each line till stopping
	seem to happen anywhere in the region not just say the end
	idea: could implement an optional integrity check after writing out a region by immediately reading it back in to compare to what is still in memory
	MapRegion::save does check fwrite result and its own return value is checked
	MapRegion::save does call fclose - probably need to check return value
	also manpage for fclose mentions fsync

# Map Editor #
* allow selecting tiles/rectangles/regions etc to perform operations on
* add brush style tools to adjust height/moisture/other and/or to set textures etc
* MainWindow::mapNew needs to check if already exists, and needs to clear etc
* MainWindow::mapSaveAs needs finishing
* MainWindow::mapClose unsaved changes case needs finishing
* MainWindow::mapGetUnsavedChanges needs implementing
* probably want a minimap showing the whole 256x256 possible map and what regions you are currently looking at
* consider a scale of sorts for the map
	either written at the bottom like say an os map
	or perhaps outside of the image itself, like a graph with axes
* could have a 'play' button which launches the engine with the right map file and with the player positioned where the centre of the screen is currently
* would be great to fix image sitching issue in map editor
	can make it confusing as looks like grid lines (e.g. for region grid or w/e)
	normal zoom is fine, only problem that remains is when zoomed into 'extra' bit where we have to scale the maptiled images
	issue could be in MainWindow::getMapTiledImageSurface
	seems like the logic is fine but just using a fractional scale might cause issues
* currently in map editor you have to run operations/tools one at a time
	ideally in the pre-options for the tool,
	want buttons to be able to either run immediately as it does now,
	or add it to a queue
	can then at some point run the queue and walk away and leave it
	probably need to have a generic way to represent operations
	and their parameters
	so we can work with them generically
* when passing a filename directly to mapeditor to open initially, doesn't seem to get the initial zoom to fit quite right