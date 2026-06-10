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
Collision detection checks if a player is in the same grid location or range as an obstacle. For still obstacles, the logic checks if the next player position is blocked. If it is blocked, the player should not move into that space. For moving obstacles, the logic checks if the player is currently in the path of the car or train. If the player gets hit, then the player loses a life / heart and gets moved back.

Sample code idea:
<img width="569" height="195" alt="image" src="https://github.com/user-attachments/assets/1221e395-eb56-4462-aabc-1ab3c2e74cf8" />

This means the player is hit if they are on the same row as the car and their x position is within the car's range.


# PS/2 Keyboard and Input System
The PS/2 keyboard was one of the more time consuming parts of the project. The keyboard sends scan codes to the FPGA. Then the project has to read those scan codes and turn them into movement signals.

<img width="1108" height="248" alt="image" src="https://github.com/user-attachments/assets/63a896a0-88b8-4157-a121-df780bb2030c" />

The PS/2 controller reads the raw data coming from the keyboard. The keyboard decoder checks the scan code and decides which movement signal should turn on.





## What each part does
                                                                    PS/2 Keyboard

The keyboard sends two main signals to the FPGA:
* PS2_CLK
* PS2_DAT

The keyboard has its own clock, so the FPGA has to read the data at the correct time. This is why the PS/2 part needed more debugging than normal switches or buttons.

                                                                ps2_controller.v

The ps2_controller.v module reads the raw data coming from the keyboard.

This module takes in:
* PS2_CLK
* PS2_DAT

Then it outputs:
* scan_code
* scan_ready

The scan_code is the value that represents which key was pressed. For example, W is 1D.

The scan_ready signal tells the rest of the project that a new scan code is ready to be used. This is helpful because we do not want the movement logic to read old or incomplete keyboard data.

                                                                 keyboard_decoder.v

The keyboard_decoder.v module checks the scan code and turns it into movement signals.

For example:
* 1D turns on move_up
* 1B turns on move_down
* 1C turns on move_left
* 23 turns on move_right

These movement signals are sent to the top module.

                                                                    crossy_road.v

The crossy_road.v file is the top module. This is where the keyboard movement signals connect with the player movement logic.

The top module uses signals like:
* move_up
* move_down
* move_left
* move_right

Then the player position is updated based on which movement signal is active.


## Keyboard controls
The keyboard movement uses WASD and arrow keys. Please view the image below.

<img width="380" height="233" alt="image" src="https://github.com/user-attachments/assets/fbe3c19c-283f-4cf7-8bcb-a082698de6de" />

Sample code:

always_comb begin
    move_up    = 1'b0;
    move_down  = 1'b0;
    move_left  = 1'b0;
    move_right = 1'b0;

    if (scan_ready) begin
        case (scan_code)
            8'h1D: move_up    = 1'b1; // W
            8'h1B: move_down  = 1'b1; // S
            8'h1C: move_left  = 1'b1; // A
            8'h23: move_right = 1'b1; // D
            8'h75: move_up    = 1'b1; // Up arrow
            8'h72: move_down  = 1'b1; // Down arrow
            8'h66: move_left  = 1'b1; // Left arrow
            8'h74: move_right = 1'b1; // Right arrow
        endcase
    end
end

The keyboard implementation is functional, but not perfect. There were still some issues with key press / release behavior and holding a key down. This was one of the parts that needed the most debugging.

# Debugging Process
A lot of the project was debugging. Some parts worked after being connected, but other parts needed a lot of testing before they worked correctly.

Some debugging tools we used:
* LEDR lights to check signals
* HEX displays to show keyboard scan codes
* VGA screen output to check if the display was drawing correctly
* Quartus Assignment Editor for pin assignments
* QSF file edits for fixing pin assignments
* Screenshots of failed and working stages

One major issue was the VGA clock timing. The VGA monitor needed the correct 25 MHz pixel clock. At one point, the clock was divided twice, so the monitor was getting the wrong timing. After fixing the clock path, the VGA display started working correctly.

The PS/2 keyboard was also debugged using HEX displays. This helped confirm that the keyboard was sending the correct scan codes before using those signals for movement.

# Final Visual / Product
The final version of the project shows the game on a VGA monitor. The screen includes the players, background, obstacles, and different game states.

The game includes:
* Start state
* Play state
* Player movement
* Obstacles
* Collision / life system
* End or final screen
* Theme images / sprites

The graphics use small images and colors to make the game look more like a real frogger / crossy road style game. Some of the sprites and theme images are stored using ROM and .mif files, then displayed through the VGA logic.

The final product is not perfect, but it shows the main goal of the project. The players can move, obstacles are displayed, collision is checked, and the game is shown through VGA using the DE1-SoC board.