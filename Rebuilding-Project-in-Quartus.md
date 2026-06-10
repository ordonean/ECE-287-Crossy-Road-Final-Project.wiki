This page is for rebuilding / running our project in Quartus on the DE1-SoC FPGA board. The goal of this page is to make it easier for someone to open the project, compile it, program the board, and run the game without having to figure out everything from scratch.

### What you need before starting

Before opening the project in Quartus, make sure you have these things:
* DE1-SoC FPGA board
* VGA monitor
* VGA cable
* PS/2 keyboard
* USB Blaster cable
* Quartus installed
* The full project folder from GitHub

**Verilog files**

These are the main code files. The names may be slightly different depending on the final folder, but the project should include files like:
* crossy_road.v
* vga_driver.v
* vga_driver_memory.v
* ps2_controller.v
* keyboard_decoder.v
* hex.v

**crossy_road.v** is the top module. This is the file that connects most of the other modules together.

**Quartus project files**

These files are needed so Quartus knows how the project is set up:

.qpf file
.qsf file
.sdc file

The .qsf file is very important because it has the pin assignments. If the pins are wrong or missing, the board might compile but not work correctly.

The .sdc file is used for timing constraints.

**Note**, some of these files are auto-generated when you created a project in Quartus, so double check to make sure that you do not have copies of the same files.

**Memory / sprite files**

If the project uses images or sprites, make sure the memory files are also included:
* .mif files
* ROM IP files if needed

These are used for the character images / theme images that show up on the VGA screen.

### 1: Download or clone the GitHub project

First, download or clone the full GitHub repository.

Make sure the folder structure stays the same. Do not move the .mif files or Verilog files out of the folders unless you also update the Quartus project to point to the new location.

If Quartus cannot find a file, the project might not compile.

### 2: Open the Quartus project

Open Quartus.

Then go to:

<img width="224" height="48" alt="image" src="https://github.com/user-attachments/assets/1f603e32-f508-41ce-bacc-ce088c74f7dd" />

Open the project file:

[ADD PROJECT FILE NAME HERE].qpf

If the project opens correctly, Quartus should show the project files on the left side.

### 3: Check the top level module

Make sure the top level module is set correctly.

The top module should be:

crossy_road

To check this, go to:

<img width="369" height="56" alt="image" src="https://github.com/user-attachments/assets/0dd361d8-a1df-4ffc-bb96-94248b61526d" />

Then look for the top-level entity.

If this is wrong, Quartus might compile a different file instead of the full game.

### 4: Check that all Verilog files are added

Go to:

Project > Add/Remove Files in Project

Check that the main .v files are included.

Some important files to check for:
* crossy_road.v
* vga_driver.v
* vga_driver_memory.v
* ps2_controller.v
* keyboard_decoder.v
* hex.v
* [ADD OTHER MODULE FILES HERE]

If a file is missing, add it back before compiling.

### 5: Check the pin assignments

This part is very important.

The pin assignments connect the Verilog signals to the physical parts of the DE1-SoC board.

Open:

<img width="345" height="52" alt="image" src="https://github.com/user-attachments/assets/a81ee53e-0159-4412-b204-52f142d80a84" />

or open the .qsf file directly.

Check that these signals have pin assignments:
* CLOCK_50
* SW[9:0]
* KEY[3:0]
* LEDR[9:0]
* HEX0
* HEX1
* HEX2
* HEX3
* VGA_R
* VGA_G
* VGA_B
* VGA_HS
* VGA_VS
* VGA_CLK
* VGA_BLANK_N
* VGA_SYNC_N
* PS2_CLK
* PS2_DAT

For the PS/2 keyboard, make sure the PS/2 clock and data pins are assigned correctly:

PS2_CLK = [ADD PIN HERE]
PS2_DAT = [ADD PIN HERE]

If these are not connected correctly, the keyboard will not send scan codes into the project.

### 6: Check the ROM / .mif files

If the project uses sprite images, make sure the .mif files are still connected.

The .mif files are used to store image data for the sprites / theme images. The ROM IP reads the .mif file and sends the image data to the display logic.

If the ROM image is not showing correctly, check:
* The .mif file is still in the project folder
* The ROM IP is pointing to the correct .mif file
* The .mif file name has not changed
* The image size / depth matches what the ROM expects
* The ROM output is connected to the VGA display logic

If the ROM needs to be regenerated, use the Quartus IP Catalog and update the memory initialization file.

### 7: Compile the project

After checking the files and pin assignments, compile the project.

Click:

<img width="353" height="60" alt="image" src="https://github.com/user-attachments/assets/67d08592-935a-4a38-ae08-fced978c903a" />

or press the compile button.

The compile may take a little bit.

If there are errors, fix the errors first. If there are warnings, read them carefully, especially warnings about:
* missing pin assignments
* missing files
* timing
* memory / ROM files
* top module mismatch

A warning does not always mean the project will fail, but some warnings are important.

### 8: VGA clock warning

One big issue we had was the VGA clock timing.

The VGA display needs a 25 MHz pixel clock. The DE1-SoC board has a 50 MHz clock, so the project needs to divide the clock correctly.

The problem we ran into was that the 50 MHz clock was being divided twice. This made the VGA clock become 12.5 MHz instead of 25 MHz. Because of that, the monitor showed an input timing error and the VGA screen did not work.

The fix was to only divide the clock once.

The correct idea is:
<img width="228" height="359" alt="image" src="https://github.com/user-attachments/assets/4556382a-8077-415e-a1c3-35526bb4a4dc" />


Do not divide the VGA clock twice.

This was one of the biggest debugging issues, so if the monitor says something like input timing not supported, check the VGA clock path first.

### 9: Program the board

After the project compiles, connect the DE1-SoC board with the USB Blaster cable.

Then open:

<img width="237" height="68" alt="image" src="https://github.com/user-attachments/assets/8c91abd5-89a5-4ba8-8a0c-eaf32c7264f9" />

Make sure the hardware is selected. It should show something like:

USB-Blaster

Then add the .sof file if it is not already there.

The .sof file is usually found in the output folder after compiling.

Example:

output_files/[ADD SOF FILE NAME HERE].sof

Check the Program / Configure box.

Then click:

<img width="97" height="61" alt="image" src="https://github.com/user-attachments/assets/6ae50103-373b-41b1-8d5d-03deafdc7412" />

Wait until it reaches 100%.

### 10: Connect the VGA monitor

Connect the VGA cable from the DE1-SoC board to the monitor.

Make sure the monitor is set to VGA input.

If the screen does not look right, check the monitor settings. We had to use the monitor settings to make sure the aspect ratio looked correct.

If the picture is stretched or does not fit right, check:

<img width="522" height="76" alt="image" src="https://github.com/user-attachments/assets/09e8fed1-4137-486d-b83f-8ac604a4fbc1" />

Set it to 4:3 if needed.

### 11: Connect the PS/2 keyboard

Connect the PS/2 keyboard to the board.

Make sure it is connected before testing keyboard movement.

If the keyboard is not working, check:
* PS2_CLK pin assignment
* PS2_DAT pin assignment
* keyboard decoder scan codes
* HEX display debug output
* reset signal for the PS/2 module

The HEX display can be used to show scan codes and make sure the keyboard is sending the correct values.

### 12: Start the game

After programming the board, use the switches to start the game.

Basic controls:
<img width="456" height="188" alt="image" src="https://github.com/user-attachments/assets/3885deb7-4fe2-4417-b9da-b808971a8772" />

The goal is to move the players from the bottom of the screen to the top while avoiding moving obstacles.

### 13: Quick testing checklist

After programming the board, check these things:
* VGA screen turns on
* start screen appears
* SW[0] enables the game
* SW[1] moves to play state
* player 1 can be selected
* player 2 can be selected
* player movement works
* cars / trains move
* collision works
* hearts / lives update
* end screen appears
* keyboard scan codes show correctly on HEX if debugging

If one thing does not work, test that part by itself first.

### **Common issues**

**Black screen**

Check:

VGA cable
monitor input
VGA pin assignments
VGA clock
SW[0]
reset signal

**Monitor says input timing not supported**

Check the VGA clock path.

The VGA pixel clock should be 25 MHz, not 12.5 MHz.

**Keyboard does not work**

Check:
* PS/2 keyboard is plugged in
* PS2_CLK and PS2_DAT pins
* scan codes on HEX display
* reset for the PS/2 controller
* keyboard decoder case statement


**Sprites do not show up**

Check:
* .mif file is included
* ROM IP is using the correct .mif file
* ROM output is connected to VGA display logic
* sprite x/y grid position is correct


**Player does not move**

Check:
* player select switch
* movement signal
* movement clock / tick
* collision blocking logic
* reset signal


**Notes**

This project has a lot of connected parts, so debugging one part at a time is the best way to fix problems.

For example, do not debug the keyboard and movement and VGA all at once. First check if the keyboard sends scan codes. Then check if the decoder creates movement signals. Then check if the player position changes. Then check if the VGA screen draws the new position.

This made debugging a lot easier for us.