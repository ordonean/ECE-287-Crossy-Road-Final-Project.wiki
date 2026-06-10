# ECE-287-Crossy-Road-Final-Project Wiki

Welcome to the ECE-287-Crossy-Road-Final-Project wiki! 

For our final project, we made a 2 player frogger / crossy road style game using the DE1-SoC FPGA board. The main goal of the game is for the players to move from the bottom of the screen to the top without getting hit by the moving obstacles.

This project uses VGA display, grid based movement, player collision, moving cars/trains, lives/hearts, and different sprites/images using ROM and .mif files.

Please refer to the page sidebar for any needed resources and/or explanation of our implementation of this game.

## Project Overview
This game was built for ECE 287: Digital Systems Design.

Some of the main parts of the project include:
* VGA display output
* 2 player movement
* KEY button movement
* PS/2 keyboard movement
* Moving obstacles
* Still obstacles
* Collision detection
* Lives / heart system
* ROM and .mif files for graphics
* Finite State Machine for the game states

The project runs on the DE1-SoC FPGA board and displays the game through a VGA monitor.


## What is the objective?

The objective is pretty simple. Each player tries to move across the screen while avoiding cars, trains, and other obstacles. The players start near the bottom of the screen and try to reach the top.

If a player gets hit by a moving obstacle, they lose a heart / life and get sent back. The game keeps track of the players and their current state through the top module and the game logic.


## How the project is organized

This wiki is split into different pages based on the main parts of the project.
* Development Process Breakdown: Talks about how the project was built, including the VGA system, movement, PS/2 keyboard, collision, and debugging process.
* Display Logic / ROM IP Core: Explains how we used ROM and .mif files for the character images and graphics.
* Demo Videos: Contains videos / visuals showing the game working.
* Tools: Includes outside resources, references, and tools that helped us build the project.


## Basic controls
* SW[0] turns on / enables the game
* SW[1] moves from the start state to the play state
* SW[2] selects player 1
* SW[3] selects player 2
* KEY[3:0] can be used for movement
* PS/2 keyboard can also be used for movement with WASD / arrow keys


## Notes

A lot of this project was debugging and figuring out how the modules should connect together. Some parts worked right away, and other parts took a lot more testing, especially the VGA timing and the PS/2 keyboard.

The keyboard implementation is functional, but not perfect. It was still one of the more important parts of the project because it helped connect real keyboard inputs to the game movement logic.

More detailed explanations are included in the other wiki pages.
