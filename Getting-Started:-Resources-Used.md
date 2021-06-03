Bellow is a brief description of all technologies used for the implementation of this game. Please be aware, for the sequence on how to download all technologies and have them available on you machine, read the readme file available on the github page for the project for simpler and quicker explanations. 

# Raspberry Pi 4B

The machine that this project is implemented for is a Raspberry PI 4, It is connected to a normal keyboard and Monitor in order to be used for the game.

 ![Raspberry Pi 4B](https://media.s-bol.com/BBLPZDXE5LWX/1200x917.jpg)

Its specifications are:

• 1.5GHz quad-core ARM Cortex-A72 CPU
• VideoCore VI graphics
• 4kp60 HEVC decode
• True Gigabit Ethernet
• 2 × USB 3.0 and 2 × USB 2.0 ports ( One was used for Keyboard and Mouse, both wireless and communication with the same USB)
• 2 × micro-HDMI ports (1 × 4kp60 or 2 × 4kp30) ( One used as Screen output)
• USB-C for input power, supporting 5V 3A operation

# Simple and Fast Multimedia Library(SFML)

This was the API used to implement the visual part of the implementation such as the game screen itself. SFML provides a simple interface to the various components of the raspberry 4B PI, to ease the development of games and multimedia applications. It is composed of five modules: system, window, graphics, audio and network. This is not a API focused on Raspberry PI 4B itself, but as it has Linux in it. It worked very well using the right set-up.
The documentation is well-written and available at its website: https://www.sfml-dev.org/

# Operational System 

Raspberry Pi OS(Former Raspian) is highly optimized for the Raspberry Pi line of compact single-board computers with ARM CPUs. It runs on every Raspberry Pi except the Pico microcontroller. Raspberry Pi OS uses a modified LXDE as its desktop environment with the Openbox stacking window manager, along with a unique theme. This Operational Systems was loaded into the SD card connected to this project RaspBerry Pi 4B.

# Language C++

C++ was chosen for this implementation as latency in a game is very implement and also as it is a oriented-objective language.

# Images and Game Font

Given the artistic inabilities to find the appropriate images, some examples were download to load textures for the invaders and player space ship, all the other drawing are done using SFML or OpenGL as they required no complicated details.
Fonts are also downloaded from original sources available widely in the internet as Space Invaders Fonts.

![Invaders Texture Example](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.amazon.com%2FMakarios-LLC-Invaders-Trucks-Laptop%2Fdp%2FB07LD7358D&psig=AOvVaw0tM4yaUdhQS3QSqn52rcb_&ust=1622843412538000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCMCikP24_PACFQAAAAAdAAAAABAF) 
