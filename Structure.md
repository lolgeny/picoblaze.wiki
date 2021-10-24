# Structure
Adds `/structure` for managing structures.

## Saving
```
structure save <name> <from> <to> <entities>
```
Saves a structure with coords between `from` and `to`. If `entities` is true, include entities.

## Loading
```
structure load <name> <to> [rotation] [mirror] [includeEntities] [updateNeighbours] [integrity] [seed]
```
Loads a structure to coords `to`. The various arguments determine how the structure is loaded.
- `rotation`: one of `0, 90, 180, 270`
- `mirror`: one of `front_back`, `left_right`, `none`
- `updateNeighbours`: if true, update all neighbours. If false, only update listeners.