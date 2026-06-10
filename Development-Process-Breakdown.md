                                                ECE-287-Crossy-Road-Final-Project
Welcome to a breakdown on a Crossy Road Final Project ECE 287: Digital Systems Design at Miami University in Oxford, OH. 

Within this section, you will be able to look through a rundown of each module (which can also be found in the src folder code). This page explains the main parts of our development process and how the game was built. The project was broken into smaller sections so that each part could be tested before connecting everything together in the top module. 

Note: All display files can be found underneath 'Visual Images' folder instead of the 'src' folder. 



                                                          What Is Frogger? 

Frogger is a classic arcade game where the player controls a frog trying to cross across 'dangerous' lanes of traffic to reach safe 'home' slots at the top of the screen. Some of the main core gameplay concepts are as follows: 

1. Grid Based Movement
     Frogger moves one tile at a time (up, down, left, right). 
2. Player Objective
     Frogger starts at the bottom of the screen and makes it way back to the very top (where y = 0). Frogger must avoid any obstacles in its path as it journeys upward. 
3. Hazards / Obstacles
      If Frogger hits a vehicle, it will lose. Along with many other applications that will also make it lose. 
4. Score System
      Having Frogger move forward make it gain points; reaching a home slot gives it a bonus and/or bring a fly gives extra points as well. 
5. End Conditions
      The level ends once Frogger has made it to the top of the screen safety or when it has lost all its lives.



                                      Frogger Application in FPGA DE1-SoC Board: Crossy Road 

For our final project, we have implemented a version of Frogger in the form of Crossy Road. Using the objectives checklist from what a frogger game has (found above), we implemented the following: 
1. Grid Mapping & Grid Based Movement: moving sprites across the screen based on grid made
2. Player Objective: getting to top of the screen
3. Obstacles Generation: creating obstacles for the sprites to avoid as moving to top of screen
4. Collision Detection: blocking off moving & non-moving obstacles & decreasing heart count 
 
In all, the implementation of all these traits are found intertwined within the overall Finite State Machine (FSM) that our crossy road game follows. Figure 1 is a drawn out version of our State Diagram. However, as a breakdown, here is what each main state does (excluding error): 
* START state is 1st state of game after the master reset is introduced (if SW[0] == 1). This brings up a green screen that one can include words of their choice if wanted. 
* PLAY state is the 2nd state of the game, that is introduced once the user turns on SW[1]. Within this state, all game logic is executed. Depending what version of the game is being played (either PS2 Keyboard or FPGA KEY version), one is able to either select which player will move depending on designated selection (i.e. in Keyboard version Sprite 1 is moved with WASD & Sprite 2 with arrows; in FPGA KEY version Sprite 1 is moved with the KEYs when SW[2] == 1; Sprite 2 is moved with the KEYs when SW[3] == 1). 
* END state is executed when both sprites have made it to the top of the screen... if(player_y == 0 && player_2y == 0). 

This is depicted visually in Figure 1, the FSM diagram of our simple FSM states in the game:

![IMG_0096](https://github.com/user-attachments/assets/c24566a9-0672-45b6-94a8-e3f80fc35201)
                               Figure 1. FSM Diagram

                                           Technical Specifications of FPGA DE1-SoC Crossy Road 

The following subsections are detailed descriptions of the applied components to our version of the frogger game. With in depth instructions and main points to note, the following covers all main features. 

# Grid Mapping & Grid Based Movement 

Within the vga_driver.v module provided by Dr. Jamieson, the Horizontal & Vertical timings declare the total width to be 800 pixels and total height to be 525 pixels. However, from this same vga_driver.v module one can also note the VA_END & HA_END, which depict the active screen display pixels. The remaining amount of pixels not within these HA/VA_END bounds is part of the Horizontal & Vertical Syncs (HSYNC & VSYNC), that triggers the timing intervals known as front & back porch. 
* Acknowledgements go to Dr. Jamieson's vga_driver.v module
* Acknowledgements go to BlagoBlagojevic for vga timer image breakdown. Further information & acknowledgements / references can be found in the tools section

With this in mind, we are working within the active pixel area, which is the 480 x 640 pixels. To make this overall layout of the game much more efficient and simpler to handle, the active area was turned into a grid display, 16 columns & 12 rows, so that each grid block remains a perfect square, turning this into a manageable layout. 

This is made possible with the following logic within the vga_driver_memory.v module: 

<img width="573" height="324" alt="Screenshot 2025-12-15 201818" src="https://github.com/user-attachments/assets/4ea4e8a4-ef39-43b2-87b3-8f6c762a4d38" />



![IMG_0097](https://github.com/user-attachments/assets/1e89bc48-122f-41e9-9a43-4444586f65f7)
Figure 2. Active Pixel Display Area Turned into Grid 


This allows for us to be able to create 2D arrays when creating obstacles that move across a singular y axis (i.e. train & cars). With this layout now in place, we can create the movement for the sprites across the board within the top module (crossy_road.v). The following images are lines 500 - 532: PS2 Keyboard movement and lines 540 - 564: KEYs movement. With the logic surrounding it, the sprites are able to move in intervals of one (1) coordinate at a time: one 'step' in the x or y direction as long as they within bounds (less than x = 15 & y = 11) and not yet at intended area (y = 0). 

Due to the grid layout, we are able to designate the '-1' or '+1' logic at each up/down/left/right movement, signifying its 1 grid block progression. 

<img width="1067" height="1074" alt="Screenshot 2025-12-15 190218" src="https://github.com/user-attachments/assets/38f3c7cd-ebb1-4512-a64e-748e52e6c855" />


Figure 3. PS2 Keyboard Sprite Movement Logic 

<img width="852" height="820" alt="Screenshot 2025-12-15 190230" src="https://github.com/user-attachments/assets/4fb080ea-c40b-4772-b671-b7e47ceb6c19" />
 
Figure 4. FPGA KEYs Sprite Movement Logic

Note: Logic not shown in Figures 3 & Figure 4 - collision logic, next movement, movement clock divider, moving obstacle logic (will be discussed below). 



# Obstacle Generation (Still & Moving) 
Still Obstacles: 

For still obstacles such as streets, trees, railroad crossing end posts / gates, an individual submodule was created to be instantiated into the top module (crossy_road.v). This said module provides fixed obstacle locations across the parameterized grid and sends a 1-bit signal to notify that there is an obstacle present in said grid square. 

With the set parameters GRID_WIDTH and GRID_HEIGHT, line 21 creates this matrix format that references items in the [x][y] format. Following this, the approach we took was to hardcode each individual obstacle grid block. To do so, we needed to first initialize all grid blocks in a sequential always block under if(rst == 1'b0), obstacles_grid[x][y] <= 0; else begin obstacles_grid[x][y] <= 1'b1; 

This, with the previous stated combinational always block on lines 24 - 30: 

<img width="622" height="289" alt="Screenshot 2025-12-15 201858" src="https://github.com/user-attachments/assets/52da1228-ba04-4134-b0b0-9aee7f86cd15" />

Figure 5. 

create the 1-bit signal that signifies there is a obstacle in said grid square. 


Note: If you don't want to do the hardcoded and each (192) grid block initialization, you can do a for loop instead. 

<img width="1453" height="1247" alt="Screenshot 2025-12-15 194405" src="https://github.com/user-attachments/assets/ddd7fe0c-958b-4860-a83b-f9135ca01cc4" />
Figure 6. Still Obstacle Matrix Blocked


Moving Obstacles: 
enter explanation here 



# Collision Detection & Live Counts 
collision detection is also found withing top module crossy_road.v and live counts also here... p1/p2 _alive is condition set in vga_driver_memory.v to 


