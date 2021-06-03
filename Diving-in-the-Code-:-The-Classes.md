# The C++ Classes

The game has its implementation done in a couple files and this section aims to provide a brief idea on how to look at them/ understand.

# Player.h:

This classes has the implementation for the Player itself, including all the necessary elements. Position, Bullets shot, Lives it has and Score mainly.

# Bullet.h:

It instantiate the bullets as objects, where it is possible to use them in other classes.

# Invader.h:

These are the enemies it has a position, score that it will provide to the player once it is killed and its type of invaders (for screen drawing and score points)

# barriers.h:

This class is not implementated yet, but its idea it that it have a fixe position and a number of parts that can be damaged by a bullets and destroying it after hit.

# GameEngine.h:

Responsible for all game inteligence and interaction and contains every single class mentions previously ( 1 Player, 55 Invaders, N bullets and 4 Barriers)

# GameScreen.h: 

This class is used to receive the gameEngine status and draw it on the screen using SFML API for player feedback.
 