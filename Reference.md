# 'Physics' #
Maps are made up of regions, up to a maximum of 256x256, and each region is made up of 256x256 tiles, each of which represents a square-metre in-game. So each region is ~0.26km wide/high, with total area ~0.07km^2,  while the map can be up to ~65km wide/height, with total area ~4300km^2.

Tiles consist of a series of layers (up to 4 currently), each with a texture and hit-mask. demogen currently uses the layers as follows:

* 0 -	Ground - water, grass, sand, snow, alpine, rivers, roads etc
* 1 - Decoration - rose bush
* 2 - Half - bench, sign
* 3 - Full - house, tree


Objects cover anything which moves or is not grid aligned (such as the player, npcs/enemies and items). The coordinate system used for e.g. object positions is 1/8 of a tile in each dimension (so that tiles are divided into 8*8=64 smaller cells).