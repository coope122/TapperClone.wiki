# Welcome to the TapperClone wiki!



## High Level Description
This project involved creating a simple tapper inspired videogame using a VGA output on a DE1-SoC FPGA board. Problems needed to tackle included game logic, understanding vga output from instantiated mif files, and game piece interactions.

## Relevant Background Information
This project was a final exam given in ECE 287 by Dr. Peter Jamieson. We were given code created by Dr. Jamieson that was used to draw a rick roll image from a mif file using VGA. We then decided to work from this code to present a background image for out game, and then draw additional game pieces using the VGA driver.

## Design Description
### Overview
Our game logic and VGA writing is found exclusively in the tapper.v file. While not modular in Verilog it is organized by function. The top of the file contains most of the instantiations of inputs, outputs, registers, parameters and wires. As well as the instantiation of our other modules for VGA and debounced switches. The always block from lines 168-465 controls the game pieces and game piece logic. The block from lines 469-612 controls the display logic for the background and game pieces. The block from lines 628-696 is used for game state logic. Lastly at the bottom of the file is a constantly overflowing register for pseudorandom functions. 
### Instantiations and initializations
Our file inputs the FPGA clock, keys, VGA controls, Seven segment displays, and LEDs.  Keys are used to control the movement of the player, as well as throwing cups/progressing game states. Switch[0] is used as our reset, and the seven segment displays are used to show the players score. The VGA module is instantiated and wires are passed through. Registers used for the x and y locations of game pieces on the screen and parameters for game logic are created here as well.
### Game Piece Logic
This always block control the reset and initialization of all registers and game pieces. Players, customers, and cups are all updated using their own update cycles here. The player movement is controlled by a FSM moving them to different rows which are just y value parameters. Cups are thrown with Key[1] which starts decrementing the cup x register value in each row, causing them to move until the coliid with the X value of a customer, which has been incrementing their x value since the start of the game. After the collision both cup and register are moved back to their starting positions and the games score is incremented. When customer reaches the end of a row the wire game_over goes high to be used in the games state FSM.
### VGA Drawing
The VGA drawing is simiple

## Summary
Overall this project, successfully implemented a simple version of the retro arcade game tapper. Using the driver provided by Dr. Jamieson and writing many lines of game logic in the top level file we were successful in making a four lane enemy approaching style game with increasing difficulty and score tracking.

## Demo
A demo of this project working can be found via this link: https://youtu.be/C3OXLnhf5mI?feature=shared

## Credits
Credit to Dr. Jamieson for his VGA driver and all driver associated modules.