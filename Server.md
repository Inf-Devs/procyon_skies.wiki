# Server side stuff

The server side needs to keep track of these things:

* Players
* Objects (exhaust bubbles, torpedoes, asteroids, and the like)
* updating _everything_

## Players

### Connection

When a new player connects, a Websocket connection with the client is not immediately opened. Instead, the client first sends the player's name with a `POST` request. The server then picks a colour and a six-character id, and sends these with the response.

Once the player receives a response, a Websocket connection is opened.

### The `Player` type

The `Player` type stores the player's colour, id, position (`x` and `y`), orientation (`angle`), and name. It also stores the states of the up, down, left, right, and weapons keys.

## Various Objects (in order)

### `Bubble`

Exhaust pumes. They are created by players' ships and torpedo rockets.

### `Blaster_bullet`

When the players fire their blasters (`Z` key), one of these is created. It takes the player's colour. Blaster bullets last for about 2 seconds before despawning.

### `Torpedo_rocket`

When the players fire a torpedo (`X` key), one of these is created. It takes the player's colour. As a rocket, it keeps flying in a straight line until it hits something or the edge of the map. It also leaves exhaust bubbles behind.

### `Asteroid_rock`

Asteroids spawn in a band around the star, 800 to 900 pixels away. They are spawned via the `spawn_asteroid()` function. If there are more than 100 asteroids or if a player would be within 1000 pixels of the spawning asteroid, then an asteroid is not spawned.

Asteroids drift around, colliding with each other, planets, stars, and the player. When they are destroyed, they leave behind some resource items for players to pick up and two smaller asteroids. If the destroyed asteroid is of the smallest size, it disappears.

### `Resource_item`

When asteroids are destroyed, a few of these are spawned. Currently, collecting them does nothing.

Resource items are rendered in the same colour as the player.

### `Star`

Represents the sun. Big, yellow, doesn't move.

### `Planet`

Orbits the star. There are two of them, one on either side of the asteroid belt. They also turn slowly.

## Updating everything

The server first calculates the amount of time since the last update (in milliseconds).

Every object has an `update()` method which is then called. Usually, `update()` is just calculating a new position and checking for collision.

## Resources

A `resource` is defined in `resources.js` and contains its display name and base value. For practical usage, each instance of a resource is gotten using `get_resources()` in `resources.js` and to access the number, use `resource[key].count`.

## Miscellaneous

### Physics

...to come soon...

### Kepler's Law (kind of)

### Collision detection

To simplify collision detection, every object is the game is treated as a circle.

### Asteroid Spawning

Asteroids are spawned via the `spawn_asteroid()` function. As mentioned before, asteroids spawn in a belt around the star.

First, a location within the asteroid belt is picked. This is done by first choosing the distance from the star (800 to 900 pixels), then its angle relative to the star (from 0 to 2&#960; radians). The `x` coordinate is given with `x = Math.cos(angle) * distance` and the y coordinate is given with `y = Math.sin(angle) * distance`.

> Note: in the source code of `spawn_asteroid()`, `distance` is replaced with `spawn_radius`.

If there are more than 100 asteroids present or if a player is within 1000 pixels of the spawning point, then the asteroid is not spawned.