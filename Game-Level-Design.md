### Level 1

<p align="center">
<img src="https://i.imgur.com/VVEgRxn.png" alt="Level 1 design"/>
</p>

The first level works as a fluid tutorial. While it does not tell the player directly what he needs to do, it guides the player to explore some of the mechanics of the game.  
The level portrays the basement floor of Area 51. It consists of 4 big rooms and an elevator that allows access to the next level. Rooms are connected through a couple of corridors. The Alien begins its journey in the main room, where it meets several scientists. There is a weapon lying around so the player can fight the soldiers in the first corridor.  
The red line on the figure above represents a locked door. The player can only progress through the level if they complete the wall running tutorial. This way we indirectly force the player to practice this movement mechanic. The wall running room looks like this:

<p align="center">
<img src="https://i.imgur.com/B27hMJG.png" alt="Wall run room"/>
</p>

Jumping is not enough to get on top of the first ramp. Therefore, the player has the chance to practice wall running in this initial obstacle. Afterwards, we decided to make the second platform a bit shorter to force the player to jump while wall running. This also allows the player to try out air movement, in which they can control and even accelerate while in mid-air.  
Once the player activates the red lighted console (behind the soldier in the picture above), the door is unlocked and gives access to the rest of the level. The remaining doors of this level open automatically to make the military base feel futuristic.  
The remaining two rooms are merely exploratory, each containing a soldier and some scientists. In these rooms, there might be some weapons and even collectable lore (which we did not implement for this prototype) to incentivize exploration. The elevator, which is the player's goal in this level, is playing music to catch the player's attention and provide an audio clue to where the player is supposed to go. This music can be listened when the player gets to the elevator corridor.

### Transition between levels (cutscene)
A cutscene was created for the transition between levels. The Alien enters the elevator and his position remains fixed while the cameras travel around its body to show the Alien's entire structure. The elevator soundtrack is happy and light to give the player a small break from all the tension of the game.  
The elevator includes a mirror, not only to feel more authentic, but also to show the Alien's current colors (it can be either normal or evil)

![Cutscene](https://img.itch.zone/aW1hZ2UvMTA5MTI3OS82Mjk1NDU1LnBuZw==/original/OXK%2F0S.png)


### Last level

<p align="center">
<img src="https://i.imgur.com/PTeRlEY.png" alt="Level 2 design"/>
</p>

We decided to implement the first and last levels for this prototype to provide a small tutorial and then a more complete experience of what the game would feel like.  
The last level pictures the exterior of Area 51. There are several empty warehouses to make the space more authentic. However, the player can only play inside the one with its spaceship. To ensure that, we created an invisible wall between the warehouse and the crane.  
This level is wider and more open to allow the player to explore different possibilities to traverse it and take down the enemies.

<p align="center">
<img src="https://i.imgur.com/JdF90Cz.png" alt="Level 2 main room"/>
</p>

The goal of the player is to escape, so it has to find a way to activate the Alien's spaceship. This can be accomplished by activating the control panels at the left of the ship (in the image it appears above the ship). If the player gets close to the panels, he or she will either be prompted to clear the room first (i.e. to kill all soldiers in the hangar) or, if the player has already done so, to press *E* to activate the spaceship and escape.  
Note that the player is never required to kill the scientists, as that represents part of the morality system in place.