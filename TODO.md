[Home](https://bitbucket.org/danielwhite94/rpg64/wiki/Home)

# General #
* make Map stuff into a lib that can be used from all sub-projects
* use marching squares in map generation and graphics to blend between e.g. water and land (see [here](https://www.reddit.com/r/gamedev/comments/261na5/2d_tiles_creating_smooth_transitions_between_tile/) or wikipedia)
* if movement fails for player or constant velocity object, would look better if moved up to the object rather than not moving at all
* fix various gen algos which essentially round x/y/w/h values given to nearest region due to simply not checking

# Map Editor #
* MainWindow::mapNew needs to check if already exists, and needs to clear etc
* MainWindow::mapSaveAs needs finishing
* MainWindow::mapClose unsaved changes case needs finishing
* MainWindow::mapGetUnsavedChanges needs implementing
* probably want a minimap showing the whole 256x256 possible map and what regions you are currently looking at
* consider a scale of sorts for the map
	either written at the bottom like say an os map
	or perhaps outside of the image itself, like a graph with axes
* can have a 'play' button which launches the engine with the right map file and with the player positioned where the centre of the screen is currently