This wiki page is a log of all the work done as part of developing the game.

**6th October**
* Began development of the game
* Created the player (just a square for now) and added movement using RigidBody 2D forces
* Added a guard, and created movement on a fixed path using waypoints

**7th October**
* Added searchlight cone for guards (no collision detection or rotation implemented just yet)

**8th October**
* Searchlight now rotates to point in the direction the guard is facing
* Added player and guard sprites (replacing square placeholder sprites)
* Added linecasting, so guard's know when the player is in their FOV
  * Added a test wall, ensuring guards can't see the player if they're hidden behind the wall
  * For now, the guard's searchlight turns red when the player goes inside of it