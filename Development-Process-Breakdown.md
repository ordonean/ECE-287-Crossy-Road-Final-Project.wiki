                                                ECE-287-Crossy-Road-Final-Project
Welcome to a breakdown on a Crossy Road Final Project ECE 287: Digital Systems Design at Miami University in Oxford, OH. 

Within this section you will be able to look through a rundown of each module (which can also be found in the src folder code). 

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

Figure #. 


![IMG_0097](https://github.com/user-attachments/assets/1e89bc48-122f-41e9-9a43-4444586f65f7)
Figure #. Active Pixel Display Area Turned into Grid 


This allows for us to be able to create 2D arrays when creating obstacles that move across a singular y axis (i.e. train & cars). With this layout now in place, we can create the movement for the sprites across the board within the top module (crossy_road.v). The following images are lines 500 - 532: PS2 Keyboard movement and lines 540 - 564: KEYs movement. With the logic surrounding it, the sprites are able to move in intervals of one (1) coordinate at a time: one 'step' in the x or y direction as long as they within bounds (less than x = 15 & y = 11) and not yet at intended area (y = 0). 

Due to the grid layout, we are able to designate the '-1' or '+1' logic at each up/down/left/right movement, signifying its 1 grid block progression. 

<img width="1067" height="1074" alt="Screenshot 2025-12-15 190218" src="https://github.com/user-attachments/assets/38f3c7cd-ebb1-4512-a64e-748e52e6c855" />


Figure #. PS2 Keyboard Sprite Movement Logic 

<img width="852" height="820" alt="Screenshot 2025-12-15 190230" src="https://github.com/user-attachments/assets/4fb080ea-c40b-4772-b671-b7e47ceb6c19" />
 
Figure #. FPGA KEYs Sprite Movement Logic

Note: Logic not shown in Figures # & Figure # - collision logic, next movement, movement clock divider, moving obstacle logic (will be discussed below). 



## Obstacle Generation (Still & Moving) 
Still Obstacles: 

For still obstacles such as streets, trees, railroad crossing end posts / gates, an individual submodule was created to be instantiated into the top module (crossy_road.v). This said module provides fixed obstacle locations across the parameterized grid and sends a 1-bit signal to notify that there is an obstacle present in said grid square. 

With the set parameters GRID_WIDTH and GRID_HEIGHT, line 21 creates this matrix format that references items in the [x][y] format. Following this, the approach we took was to hardcode each individual obstacle grid block. To do so, we needed to first initialize all grid blocks in a sequential always block under if(rst == 1'b0), obstacles_grid[x][y] <= 0; else begin obstacles_grid[x][y] <= 1'b1; 

This, with the previous stated combinational always block on lines 24 - 30: 

<img width="622" height="289" alt="Screenshot 2025-12-15 201858" src="https://github.com/user-attachments/assets/52da1228-ba04-4134-b0b0-9aee7f86cd15" />

Figure #. 

create the 1-bit signal that signifies there is a obstacle in said grid square. 


Note: If you don't want to do the hardcoded and each (192) grid block initialization, you can do a for loop instead. 

<img width="1453" height="1247" alt="Screenshot 2025-12-15 194405" src="https://github.com/user-attachments/assets/ddd7fe0c-958b-4860-a83b-f9135ca01cc4" />
Figure #. Still Obstacle Matrix Blocked


Moving Obstacles: 
enter explanation here 



### Collision Detection & Live Counts 
collision detection is also found withing top module crossy_road.v and live counts also here... p1/p2 _alive is condition set in vga_driver_memory.v to 



#### Display Logic & Instantiating a ROM IP Core via IP Catalog 

When dealing with the Display Logic, there were two different ways this was addressed by our team:

Once the full logic was implemented throughout the project, the game display looked like Figure 2, a simple solid color for where said sprite or object logic was currently present in. 
This is the easiest way to visualize the game logic that is being implemented without adding additional levels of unnecessary concern in the moment. AKA - think of figure 2 as steo 1 for having a proper game display. 

![Image](https://github.com/user-attachments/assets/f4f21ea7-7768-421a-adef-542a9b908b41)

Figure 2. Full Logic Implementation with Grid Blocks 
                  

However, once you are at a good point in your project where all you have left to worry about is the display images themselves, you can address game display with Intel FPGA IP Cores, the one we did in this project. 
All Display logic happens in the vga_driver_memory.v file within this project, resulting in the final game image (Figure 3). 

![Image](https://github.com/user-attachments/assets/1e45e480-1f60-450e-9868-6f53b47a840f)

Figure 3. Full Game Display w/ Images 

STEPS TO FOLLOW: as an example guide on how to do this method, the following will be a step-by-step breakdown on how to display image for sprite2 within crossy_road project. 
1. Choose an Image to represent [sprite2] with online search. 
2. Save as a .png image
3. Go to Claude by Anthropic and upload prompt "create a png to mif converter to upload mif files to quartus" (see Figure 4)
<img width="2313" height="1073" alt="Image" src="https://github.com/user-attachments/assets/e249ac26-9167-4b38-b2b5-86f7579f3f65" /> 
Figure 4. Prompting Claude by Anthropic to create a mif converter                 

4. Set paratemeters for creating mif file from converter & download

   Note: This means knowing how big (bit wise) your color output is. In this project, we used a 24 bit output, so 24-bit color depth was selected.

   Note: You must know your pixel range.... Ex: If Sprite is represented by 1 grid square at a time and each grid = 40 x 40 pixels, select correct choice. Else, change to applicable sizing 
<img width="1096" height="377" alt="Image" src="https://github.com/user-attachments/assets/fe25d004-01f3-4e87-a739-8537d9e23a2a" /> 

Figure 5. Selecting parameters within mif file converter 

5. Upload all .mif files to a common repository within pre-established project folder
     Ex: ECE287 -> final project -> crossy_road (top module folder) -> .mif files (mif files reside here!!)
     Note: As a housekeeping item before advancing, ensure your mif files do not have foregin signage such as parenthesis. Quartus does not register this as known so whenever you compile it will shoot a warning.
       Ex: if your mif file = "sprite1(1).mif", change mif file name to "sprite1.mif".

6. ROM cretation using Dr. Eric Schwartz's "Quartus ROM Creation Tutorial" up to page 3 out of 4
         Note: Find this tutorial under the tools section fo the github; only follow up until page 3 out of 4, where last action is to "select yes".
<img width="1180" height="968" alt="Image" src="https://github.com/user-attachments/assets/a6c94635-8b73-4cbc-8d0c-28cefb59fe5b" />

Figure 6. Last page to follow on tutorial 

7. Create ROM instantiation & logic
            
Note: Create your instantiation as you have done for any other file up to this point. However, to know what inputs/outputs you have, refer to your .vhd file created in your main project folder as a result to following the tutorial in step 6. Open file and scroll down to the "ENTITY [name of file] IS" portion of the text to see what must be instantiated. 

<img width="815" height="361" alt="Screenshot 2025-12-15 145903" src="https://github.com/user-attachments/assets/cffccf8d-03fd-4142-b773-6c86764ccf75" />

Figure 7. inputs / outputs in .vhd file

Note: The following is a breakdown of what all the inputs / outputs mean... 
* 'address' = the address is the one you feed it based on the position of your sprite/object; specifically, where they are on the display screen. 
* 'clock' = connect the clock to whatever clock you are using to manage the pixel displays on your screen. In this case, ours is named "vga_pix_clk", a 25MHz clock derived from the original CLOCK_50 (50 MHz clock) used throughout the project. 
* 'data' = functionally inactive; since ROM doesn't write data, this input down not affect the behavior, rather tied low for ROM read-only operations. 
* q' = this is your visual output. It is connected to the image itself you are trying to upload in, which will then be assigned to your given color output variable throughout your game display always block (in our case, vga_color = [designated image output variable]; 
* 'wren' = permanently set to 0, disabled to enforce read-only operation. 

8. Create ROM Instantiation Logic 

Note: Figure 8 is the logic within vga_driver_memory.v for sprite 2 after the ROM instantiation has been set. 
<img width="1989" height="628" alt="Screenshot 2025-12-15 153339" src="https://github.com/user-attachments/assets/e24c23da-9c1b-4ad4-a415-c290e5183fe9" />


Figure 8. Sprite 2 ROM Instantiation Logic 

Note: Important lines to mention/ make a note of...
* Line 254... is the declaration of your assigned 'q' from your ROM instantiation. It is 24 bits because you are then assigning it to the 24-bit vga_color output, 24'hrrggbb. 
* Line 255/256... 'xPixel_Internal' and 'yPixel_internal' are declared earlier in module, as this module's version of the 'xPixel' and 'yPixel' found in vga_driver.v, refer to the vga_driver instantiation for further details. 
* Line 266... transparency check is subject to change / dependent on .png /.mif's image background. Typically, it is '000000' which is why we have the given logic, but if it is a different color, either change the color code within the mif file to match transparency check or vice versa. 
* Line 270... this is a sequential always block that accounts for the time delay that happens when checking to see the placement of sprite's pixels and reading the ROM. Since the ROM reading takes 1 clock cycle, the delayed variable stores the within_sprite2 signal and aligns it to the 'pixel presence' information within the actual color data that emerges from the ROM one cycle later. 
       * Acknowledgement goes to Nat Wagner for bringing up this logic discrepancy 

Note: While this logic remains extremely similar to all objects present in the display (i.e. sprites, still obstacles, moving obstacles, etc.), the logic changes slightly when accounting for larger that 1 grid block (40 x 40 px) images. 

<img width="1433" height="801" alt="Screenshot 2025-12-15 155324" src="https://github.com/user-attachments/assets/37ebf27f-22b0-4e97-b6f9-19f04d6fce6f" />

Figure 9. ROM Instantiation Logic Changes for Multiblock Object


9. Apply ROM Instantiation Logic to Game Display Always Block 
Now that the logic has been created surrounding the object's pixels, it is time to incorporate these changes within the game display always block. Based on your previously established logic, not a lot changes except for what you assign vga_color to be. 
* REMEMBER: placement matters!! So if you are testing Sprite 2 before Sprite 1, place Sprite 2 as the initial if statement and sprite 1 as the secondary. 
<img width="1086" height="418" alt="Screenshot 2025-12-15 155959" src="https://github.com/user-attachments/assets/35e52953-1976-4b0b-8378-eb214e1993be" />

Figure 10. New ROM game display always block 

You have now successfully used IP Core / ROM Instantiations for game display!! 
![20251210_002914](https://github.com/user-attachments/assets/2dce166c-1f04-4297-a63c-6184e1f0b2ec)

Figure 11. Successful Sprite 2 visual display after following steps 