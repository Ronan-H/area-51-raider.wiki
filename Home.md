# Area 51 Raider Wiki

### Pages
* **Home** *(this page)*: Overall diary of the game's creation
* **Developer Log:** Breakdown of work done on the game for each day it was developed
* **Developer Designer Communications:** Log of communications between me and the game designer, eg. discussing design changes or assets

---

### Getting started
To get started with the development of the game, the first thing I did was create a player sprite (square placeholder) and attach a script to allow movement using the arrow keys. To create fluid movement, using the arrow keys puts a force on the player's RigidBody2D component to push him around.

<div align="center"><img src="images/player-movement.PNG" width="350" /></div>

The next thing I did was add a guard sprite (again, square placeholder, which I should have changed the colour of to distinguish from the player) and a script. I created a set of empty game objects to act as waypoints, which the guard could walk between. This is a common approach to AI in stealth games, and it allows the player to watch the way the guards move so they can plan a route around the map so they don't get seen.

<div align="center"><img src="images/gurad-path-movement.PNG" width="350" /></div>