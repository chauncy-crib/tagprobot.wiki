## Pixel/Tile/Cell/Grid

<img src="https://github.com/chauncy-crib/tagprobot-resources/blob/master/terminology.png" width="500">

[Editable link (Note that this doesn't also update the resources/terminology.png file)](https://docs.google.com/drawings/d/18z9lRNxtATF4BkE7FFKQNEzWvFpPLd7EQOYPj2sTDok/edit)

**Grid**: Has no tagpro specific analog. We use grid synonymous with 2d array, as this is a common data structure for this project.

## Endzones
**My Endzone**: The endzone that I want to score in.

**Enemy Endzone**: The endzone that the enemy wants to score in, and I want to defend.

If I am on team blue, I want to score in `tileTypes.BLUE_ENDZONE`.

## Traversability

**Traversable**: Adjective used to describe a grid unit (either a tile or a cell) that the TagproBot can navigate through. A traversable grid unit is represented as a `1` in traversability grids.

**Nontraversable**: Adjective used to describe a grid unit (either a tile or a cell) that the TagproBot can not navigate through. A nontraversable grid unit is represented as a `0` in traversability grids.

**CNTO**: An abbreviation for circular nontraversable object.