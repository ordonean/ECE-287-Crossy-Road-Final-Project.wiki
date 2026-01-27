When dealing with the Display Logic, there were two different methods used by our team:
1. ROM Instantiations for images 
2. Hardcoding Start and End Screens 

# ROM Instantiations

Once the full logic was implemented throughout the project, the game display looked like Figure 1, a simple solid color for where said sprite or object logic was currently present in. This is the easiest way to visualize the game logic that is being implemented without adding additional levels of unnecessary concern in the moment. AKA - think of figure 1 as step 1 for having a proper game display.

<img width="841" height="706" alt="Screenshot 2026-01-27 150255" src="https://github.com/user-attachments/assets/85781b59-7b6a-429d-a63f-809ae7c2f033" />


Figure 1. Full Logic Implementation with Grid Blocks

However, once you are at a good point in your project where all you have left to worry about is the display images themselves, you can address game display with Intel FPGA IP Cores, the one we did in this project. All Display logic happens in the vga_driver_memory.v file within this project, resulting in the final game image (Figure 2).

<img width="1147" height="916" alt="Screenshot 2026-01-27 150303" src="https://github.com/user-attachments/assets/913e7898-dab5-4146-9bdc-d2a52630487e" />


Figure 2. Full Game Display w/ Images

STEPS TO FOLLOW: as an example guide on how to do this method, the following will be a step-by-step breakdown on how to display image for sprite2 within crossy_road project.

Choose an Image to represent [sprite2] with online search.
Save as a .png image
Go to Claude by Anthropic and upload prompt "create a png to mif converter to upload mif files to quartus" (see Figure 3)

<img width="1120" height="957" alt="Screenshot 2025-12-12 223800" src="https://github.com/user-attachments/assets/7cdc99a2-916d-409b-af70-4d85668e7e80" />

Figure 3. Prompting Claude by Anthropic to create a mif converter
Set paratemeters for creating mif file from converter & download

Note: This means knowing how big (bit wise) your color output is. In this project, we used a 24 bit output, so 24-bit color depth was selected.

Note: You must know your pixel range.... Ex: If Sprite is represented by 1 grid square at a time and each grid = 40 x 40 pixels, select correct choice. Else, change to applicable sizing

<img width="1096" height="377" alt="Screenshot 2025-12-12 223929" src="https://github.com/user-attachments/assets/071b9f73-7719-4f1a-a45b-2647c0066108" />

Figure 4. Selecting parameters within mif file converter

Upload all .mif files to a common repository within pre-established project folder Ex: ECE287 -> final project -> crossy_road (top module folder) -> .mif files (mif files reside here!!) Note: As a housekeeping item before advancing, ensure your mif files do not have foregin signage such as parenthesis. Quartus does not register this as known so whenever you compile it will shoot a warning. Ex: if your mif file = "sprite1(1).mif", change mif file name to "sprite1.mif".

ROM cretation using Dr. Eric Schwartz's "Quartus ROM Creation Tutorial" up to page 3 out of 4 Note: Find this tutorial under the tools section of the github; only follow up until page 3 out of 4, where last action is to "select yes".

<img width="1007" height="1149" alt="Screenshot 2026-01-27 150459" src="https://github.com/user-attachments/assets/99ccf32c-79ac-43ac-a87f-1441581fe73c" />

Figure 5. Last page to follow on tutorial

Create ROM instantiation & logic
Note: Create your instantiation as you have done for any other file up to this point. However, to know what inputs/outputs you have, refer to your .vhd file created in your main project folder as a result to following the tutorial in step 6. Open file and scroll down to the "ENTITY [name of file] IS" portion of the text to see what must be instantiated.

<img width="917" height="433" alt="Screenshot 2026-01-27 150507" src="https://github.com/user-attachments/assets/c3eba3a1-93b5-4fdc-a122-de7fc1e1e526" />
Figure 6. inputs / outputs in .vhd file

Note: The following is a breakdown of what all the inputs / outputs mean...

'address' = the address is the one you feed it based on the position of your sprite/object; specifically, where they are on the display screen.

'clock' = connect the clock to whatever clock you are using to manage the pixel displays on your screen. In this case, ours is named "vga_pix_clk", a 25MHz clock derived from the original CLOCK_50 (50 MHz clock) used throughout the project.

'data' = functionally inactive; since ROM doesn't write data, this input down not affect the behavior, rather tied low for ROM read-only operations.

'q' = this is your visual output. It is connected to the image itself you are trying to upload in, which will then be assigned to your given color output variable throughout your game display always block (in our case, vga_color = [designated image output variable];

'wren' = permanently set to 0, disabled to enforce read-only operation.

Create ROM Instantiation Logic
Note: Figure 7 is the logic within vga_driver_memory.v for sprite 2 after the ROM instantiation has been set. Screenshot 2025-12-15 153339

<img width="1989" height="628" alt="Screenshot 2025-12-15 153339" src="https://github.com/user-attachments/assets/f96de6ce-85b3-46d1-b633-5f1a25f944a5" />

Figure 7. Sprite 2 ROM Instantiation Logic

Note: Important lines to mention/ make a note of...

Line 254... is the declaration of your assigned 'q' from your ROM instantiation. It is 24 bits because you are then assigning it to the 24-bit vga_color output, 24'hrrggbb.

Line 255/256... 'xPixel_Internal' and 'yPixel_internal' are declared earlier in module, as this module's version of the 'xPixel' and 'yPixel' found in vga_driver.v, refer to the vga_driver instantiation for further details.

Line 266... transparency check is subject to change / dependent on .png /.mif's image background. Typically, it is '000000' which is why we have the given logic, but if it is a different color, either change the color code within the mif file to match transparency check or vice versa.

Line 270... this is a sequential always block that accounts for the time delay that happens when checking to see the placement of sprite's pixels and reading the ROM. Since the ROM reading takes 1 clock cycle, the delayed variable stores the within_sprite2 signal and aligns it to the 'pixel presence' information within the actual color data that emerges from the ROM one cycle later. * Acknowledgement goes to Nat Wagner for bringing up this logic discrepancy

Note: While this logic remains extremely similar to all objects present in the display (i.e. sprites, still obstacles, moving obstacles, etc.), the logic changes slightly when accounting for larger that 1 grid block (40 x 40 px) images.


<img width="2307" height="747" alt="Screenshot 2025-12-15 145710" src="https://github.com/user-attachments/assets/feac0909-f1fe-4fa8-ac92-1f88699f745f" />

Figure 8. ROM Instantiation Logic Changes for Multiblock Object

Apply ROM Instantiation Logic to Game Display Always Block Now that the logic has been created surrounding the object's pixels, it is time to incorporate these changes within the game display always block. Based on your previously established logic, not a lot changes except for what you assign vga_color to be.

REMEMBER: placement matters!! So if you are testing Sprite 2 before Sprite 1, place Sprite 2 as the initial if statement and sprite 1 as the secondary.

<img width="1027" height="446" alt="Screenshot 2026-01-27 150528" src="https://github.com/user-attachments/assets/7b9e6cf7-7298-49f8-a73e-12c4b4d98bf2" />

Figure 9. New ROM game display always block

You have now successfully used IP Core / ROM Instantiations for game display!! 

<img width="1073" height="968" alt="Screenshot 2026-01-27 150534" src="https://github.com/user-attachments/assets/cc6f9de5-f454-4b13-b960-c81d0c17a2a0" />

Figure 10. Successful Sprite 2 visual display after following steps



## Hardcoding Start & End Screens

Due to a lot of the memory going to the ROM instantiations done for the visuals of the frogger game, the start and end screen that showcase the start and end states of the Finite State Machine were 'hardcoded'. 
AKA - coordinates placed within Quartus to allow the letters of the words to be displayed. 

![20251212_150334](https://github.com/user-attachments/assets/2132791a-721b-4b4c-abf4-821b4f96622f)


Figure 11. End Screen State "You Have Successfully? Finished the Final Project!"

This version of the end screen was accomplished by measuring out the character spacing of the total phrasing across the total screen measurements, and giving consistent thickness measurements to letters on the screen. 

1. set the background color for the state screen within your display always block inside the vga_driver_memory. 

For our project, this looks as shown in Figure 12. 

<img width="1042" height="435" alt="Screenshot 2026-01-27 155231" src="https://github.com/user-attachments/assets/116307bb-dfd3-454a-a9be-78aec301d33a" />

Figure 12. Including background colors for start/end screens on display logic always block

After one has confirmed that the color is shown, you move on to planning out your letter measurements. For example, ours was as such: 

<img width="1883" height="1186" alt="IMG_0099" src="https://github.com/user-attachments/assets/743be365-7e10-49c2-86bc-ea6c78b4bcc1" />


Figure 13. Mapping out Letter Blocks 

With the encasing black square being the same total grid measurements as the grid screen, each individual square is a 40 x 40 pixel grid block. With this information, the words were arranged in a visually pleasing position on the screen and from there, measured out. 

From there, we decided in giving each letter block the measurements of (35 x 40), 35 pixels wide x 40 pixels tall. Based on the screen placement, our initial point was calculated to be x = 119. Since 119 + 35 = 154, and after an estimation of 6 pixel spacing in between each letter, the remaining x ranges of each letter block were determined. 

For the y range of each block letter, the initial y was y = 39, meaning the letter height would start exactly one grid block from the top edge of the screen. We kept this number consistent across the rest of rows 1, 2, and 3, but changing the spacing for the final 3 rows (this was done for aesthetic purposes). 

After these general placements were determined the next steps were taken: 

* Mapping out how each letter would be displayed within its block, with measured internal ranges
* Using the xPixel_internal and yPixel_internal variables to display each letter's inner ranges


In the following example we will use the letter "O". 

![ECE287_measuringO](https://github.com/user-attachments/assets/5a49c391-f34c-4f2a-9e4f-d37e4944e263)

Figure 14. Related Measurements for the letter "O"

In figure 14 above, you can see the coordinate measurements of the letter. It has an equal thickness of 12 pixels for the vertical lines and an equal thickness of 10 pixels for the horizontal bars at the top and bottom edge. 

Given their initial coordinates of y = 39 and x = 160,one is able to add 12 to 160 for 160 - 172, and 183 - 195. Equally, one adds 10 to 39 to get the range 39 - 49 and 69 - 79. These thickness measurements are the same throughout the other letters unless some differences must be made due to the letter's orientation. However, with these now coordinates, one is able to insert these as an if condition underneath the end screen background color. 

These ranges are 'tied' together with an or, which at the very end of all letter coordinates being inserted, is then given its respective color. 

Note: Remember if there are more letter after the one you are currently working on, another or sign is placed at the of the letter to proceed with the next letter. This must happen after an additional () is added to the beginning and end of the letter's total coordinates. 





