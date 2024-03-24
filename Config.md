Linkart allows some values to be adjusted via the config file located in `config/linkart.json`.

### `pathfindingDistance`: 6
This is the maximum distance a cart will follow its parent for. Carts will break apart if their distance is greater.

### `velocityMultiplier`: 1.0
Multiplies the speed of the followers.

### `collisionDepth`: 8
Controls the number of carts a linked cart will ignore collisions with. This works in both directions, so a cart in the middle will ignore <=16 collisions.

### `distance`: 1.2
The minimum spacing between carts.

### `chunkloading`: false
Allow linked carts to load chunks as they move.

### `chunkloadingRadius`: 3
The radius of chunks that a given cart can load.