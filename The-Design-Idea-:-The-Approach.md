This implementation made use of a object-oriented approach as much as possible. There are several entities in the game and they are: Bullets, Player, Invaders and Barriers.

The main idea is to have all of these objects included in the main Space that givens them life, for this implementation it was called Game Engine. The so called Game Engine will handle all the relation in between all the classes and change them according to inputs from the player for the player case and according to the game dynamic as well(Destroying invaders, player getting hit by bullets, bullets moving and collision detection).
This results are passed to a class called GameScreen, this one has no other responsibility than printing the current state on the screen using the SFML API.

  