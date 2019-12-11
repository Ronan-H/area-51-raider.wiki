# Area 51 Raider Wiki
* **Home** *(this page)*: Overall diary of the game's creation
* **Developer Designer Communications:** Log of communications between me and the game designer

---

## Developer Diary

### Table of contents:
 * [Player movement](#player-movement)
 * [Guard movement patterns](#guard-movement-patterns)
 * [Drawing a searchlight](#drawing-a-searchlight)
 * [Using proper sprites](#using-proper-sprites)
 * [Detecting the player using LineCast](#detecting-the-player-using-linecast)
 * [Following camera](#following-camera)
 * [Building the first level](#building-the-first-level)
 * [Splash screen](#splash-screen)
 * [Guard chasing](#guard-chasing)
 * [Building more levels](#building-more-levels)
 * [Boxes](#boxes)
 * [Items](#items)
 * [Music and sound](#music-and-sound)
 * [Winning the game](#winning-the-game)
 * [Main menu, options overlay, and tutorial](#main-menu-options-overlay-and-tutorial)
 * [Testing](#testing)

### Player movement
To get started with the development of the game, the first thing I did was create a player sprite (square placeholder) and attach a script to allow movement using the arrow keys. To create fluid movement, using the arrow keys puts a force on the player's RigidBody2D component to push him around. I used [this](https://unity3d.com/pt/learn/tutorials/projects/2d-ufo-tutorial/controlling-player) official unity tutorial to help remind me how to do this.

<div align="center"><img src="images/player-movement.PNG" width="350" /></div>

### Guard movement patterns
The next thing I did was add a guard sprite (again, square placeholder, which I should have changed the colour of to distinguish from the player) and a script. I created a set of empty game objects to act as waypoints, which the guard could walk between. This is a common approach to AI in stealth games, and it allows the player to watch the way the guards move so they can plan a route around the map so they don't get seen. I watched [this](https://www.youtube.com/watch?v=ZeeJLsEXjno) YouTube tutorial to help me achieve this.

<div align="center"><img src="images/gurad-path-movement.PNG" width="350" /></div>

### Drawing a searchlight
After that, I wanted to add the guard's searchlight. After some research, I found out I would have to **draw the searchlight** and run the **collision detection** separately. Using LineRenderer, I was able to draw an **arc** given a specified guard FOV and search distance (radius of the arc). I looked at [this](https://docs.unity3d.com/ScriptReference/LineRenderer.SetPosition.html) documentation for LineRenderer and [this](https://gamedev.stackexchange.com/questions/128432/how-to-draw-an-arc-between-two-angles) stackexchange post to help me do this.

<div align="center"><img src="images/yellow-arc.PNG" width="350" /></div>
(This screenshot was taken before the arc was positioned where the guard is)

Using [SerializeField] allowed me to adjust the guard's FOV/search distance on the fly as the game ran, which made testing significantly easier:

<div align="center"><img src="images/searchlight-vars.PNG" width="350" /></div>

### Using proper sprites

Around this time, I received an asset pack from the game designer, so I replaced the placeholder assets with proper sprites:

<div align="center"><img src="images/sprites-added.PNG" width="350" /></div>

### Detecting the player using LineCast

With the visual representation of the guard's searchlight finished, next I added the code that actually detects the player within the arc. An important part of this was making sure that the guard could not see the player if they're hidden, eg. behind a wall. To achieve this, I used LineCast. LineCast is similar to RayCast, except LineCast works on a fixed distance instead of a ray. This made more sense than using RayCast since the guards should only be able to see for a fixed distance ahead of them (the searchDist variable).

Using LineCast, I used casts at regular intervals along the arc.

<div align="center"><img src="images/linecast-test.PNG" width="200" /></div>

The more LineCasts that are used, the more accurate the collision detection would be, but having too many casts could degrade performance. I used [SerializeField] again to find an appropriate interval angle.

Using LineCasts, the player can't be seen behind walls:

<div align="center"><img src="images/wall-stops-line-trace.PNG" width="200" /></div>

But can be seen if the guard's line of sight is clear:

<div align="center"><img src="images/guard-spots-player.PNG" width="200" /></div>

The guard's searchlight turns red when the player is visible to him, which made testing/debugging very easy.

### Following camera

Next, I added a script to the main camera so that it follows the player around as he moves. I used [this](https://www.youtube.com/watch?v=MFQhpwc6cKE) YouTube tutorial to achieve this.

### Building the first level

Now that the fundamentals of the game had been made, it was time to build the first level. I drew out a plan for the level on paper:

<div align="center"><img src="images/level-1-plan.jpg" width="400" /></div>

Which then looked like this when I placed everything in Unity:

<div align="center"><img src="images/level-1-in-game.png" width="400" /></div>

After that, I added a tilemap for the background. Unity allows you to quickly and easily draw out tilemaps from a tile palette. I watched [this](https://youtu.be/ryISV_nH8qw) tutorial to learn how to use tilemaps.

<div align="center"><img src="images/tilemap.PNG" width="200" /></div>

To finish the first level, I needed an area the player can reach to progress to the next level. Since the player is attempting to enter the base in the first level, I decided it would be fitting for them to have to touch a barbed wire fence to get to the next level (as if they had to jump over it):

<div align="center"><img src="images/next-level-barbed-wire.PNG" width="200" /></div>

This was just a case of using triggers, specifically **OnTriggerEnter2D()**, and also a repeating texture for the fence.

### Splash screen

I then added a splash screen to the game. This was just a scene with a background canvas image, and some TextMeshPro text that fades in and out.

### Guard chasing

I added some code to the **GuardMovement** script that makes the guards chase the player when the player has been spotted. For this I just used **Vector2.MoveTowards()**. 

I also realised that it can be very annoying if a guard turns 180 degrees to face a new waypoint, because they may instantly spot the player without the player having any chance to avoid this. To combat this, I made guards rotate slowly instead of instantly snapping to a new angle, and reduced their searchlight distance as they turn:

<div align="center"><img src="images/searchlight-turn-shrink.png" width="200" /></div>

### Building more levels

Building the remaining 4 levels was just a case of copying and pasting prefabs and placing them in the scene, for the most part. I did continue to create more gameplay mechanics as I went, though (as per the design document).

In general, each level gets increasingly difficult. This may be from having more guards, faster guards, guards with a wider FOV or further search distance, etc. There are three versions of guards: green, blue, and red. In general, green guards are the easiest to avoid, blue are harder, and red guards navigate through waypoints randomly, which may make them more difficult to predict.

### Boxes

Level 2 onwards features Metal Gear Solid-esque boxes that the player can climb into:

<div align="center"><img src="images/boxes.PNG" width="200" /></div>

When the player is inside a box, and not moving, the guards don't know the player's there:

<div align="center"><img src="images/player-in-box.PNG" width="200" /></div>

The way I got this to work was to use triggers and **BoxCollider2D** for collision detection, change the player's sprite to a box when they "enter" a box and destroy the box gameobject, and reverse this when they leave the box.

I faced a few issues with implementing this behavior. The main issue was that if a player held space, they would rapidly enter and exit the box they were touching. To prevent this, I make sure that the player first lets go of space before pressing again to enter a box, and the same for exiting a box.

Amusingly, the player can go straight from one box to another if they're in a box and are touching another box.

Another thing I realised after implementing boxes is that they actually block the guard's line of sight, even if the player is not in them. This made me realise that other items in the game may be used to obstruct a guard's view of the player.

### Items

The design document described two items that you can pick up from certain levels, which give you certain benefits. One of these is the running shoes:

<div align="center"><img src="images/yeezys.PNG" width="200" /></div>

These allow you to move faster. I made a script for items that makes their hue change colour, and makes them get bigger and smaller, so the player knows it's an item that they can pick up. 

There is also an invisibility cloak which makes the guards on dark levels (4 and 5) have reduced visibility (as if they can't see you as well), and also a collectible item which acts as the player's **score**.

### Music and sound

Music and sound effects weren't too difficult to add to the game, although I did have to make my own sound effects. To do this, I used two free tools. The first is called [sfxr](http://www.drpetter.se/project_sfxr.html), and allows you to quickly and easily create 8 bit sound effects:

<div align="center"><img src="images/sfxr.PNG" width="500" /></div>

The second is called [Audacity](https://www.audacityteam.org/), which is widely used open source audio software. I used this to manipulate a sound I produced in sfxr, to sound like a siren going off:

<div align="center"><img src="images/audacity.PNG" width="500" /></div>

I created a SoundManager script to play sounds. This was all fairly easy, although I did have some issues later on with having a SoundManager in every scene, so I had to check if one already existed in the scripts Start() method, and destroy it if there was, so that you don't get a tonne of overlapping music tracks every time the scene changes.

### Winning the game

When the player rescues the alien on level 5 and reaches the "secret exit" at the top of the level, they win the game. They haven't truly beaten the game though until they find the secret collectible item in each level.

The player cannot lose the game, but if they get caught by a guard, the level restarts. I believe the game is already difficult enough without having the concept of "lives".

### Main menu, options overlay, and tutorial

I then added a main menu to the game. This consists of three buttons: Play, Tutorial, and Quit. I watched [this](https://youtu.be/zc8ac_qUXQY) tutorial to do this, but I already had a good idea of what I was doing from the labs. Play brings you to level 1, quit just exits the application, and tutorial shows the player how to play the game. To make the tutorial, I made a list of game objects, each of which has some text, and accompanying sprites/prefabs. These are shown/hidden by a script as the player clicks through the tutorial. For example, one "page" of the tutorial describes how to use the boxes in the game, along with a box and player sprite:

<div align="center"><img src="images/tutorial.PNG" width="500" /></div>

This ten page tutorial should be enough to teach players how to play the game.

I also added separate mute buttons for the sound effects and music:

<div align="center"><img src="images/mute-buttons.PNG" width="100" /></div>

These are present on the screen throughout the whole game (except for the splash screen), so the player can enable/disable sound effects or music at any point.

### Testing

No test plan was provided by the designer for the game. Here is a brief test plan that I came up with to test some of the functionality of the game:

Description | Procedure | Expected result | Actual result
------------|-----------|-----------------|--------------
Player movement | Press up/down/left/right on the arrow keys in turn | Player moves in the corresponding direction | Matches expected
Guards spotting player | Move player into a guard's searchlight (player must not be obscured by an object) | All guard searchlights turn red, all guards chase player | Matches expected
Walls hide player from guards | Move player behind a wall, allow guard's searchlight to intersect the player | Guard does not spot the player behind the wall | Matches expected
Picking up items | Move the player into an item | Item disappears, ba-ding sound effect plays, score increments for scoring item | Matches expected
Next level trigger | Move player into a next level trigger | Scene changes to next level | Matches expected
Player enters box | Move player on top of a box, press space | Player sprite replaced with box sprite, box destroyed, player movement is noticeably slower | Matches expected
Player exits box | With the player inside a box, press space | Player sprite reset, box spawned where player is, player's movement speed restored | Matches expected