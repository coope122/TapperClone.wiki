# Welcome to the TapperClone wiki!



## High Level Description
This project involved creating a simple tapper inspired videogame using a VGA output on a DE1-SoC FPGA board. Problems needed to tackle included game logic, understanding vga output from instantiated mif files, and game piece interactions.

## Relevant Background Information
This project was a final exam given in ECE 287 by Dr. Peter Jamieson. We were given code created by Dr. Jamieson that was used to draw a rick roll image from a mif file using VGA. We then decided to work from this code to present a background image for out game, and then draw additional game pieces using the VGA driver.

## Design Description
### Overview
Our game logic and VGA writing is found exclusively in the tapper.v file. While not modular in Verilog it is organized by function. The top of the file contains most of the instantiations of inputs, outputs, registers, parameters and wires. As well as the instantiation of our other modules for VGA and debounced switches. The always block from lines 168-465 controls the game pieces and game piece logic. The block from lines 469-612 controls the display logic for the background and game pieces. The block from lines 628-696 is used for game state logic. Lastly at the bottom of the file is a constantly overflowing register for pseudorandom functions. 
### Instantiations and initializations
Our file inputs the FPGA clock, keys, VGA controls, Seven segment displays, and LEDs.  Keys are used to control the movement of the player, as well as throwing cups/progressing game states. Switch[0] is used as our reset, and the seven segment displays are used to show the players score. The VGA wires are passed to the VGA driver made by Dr. Jamieson.

## Summary
Overall this project, successfully implemented a simple version of the retro arcade game tapper. Using the driver provided by Dr. Jamieson and writing many lines of game logic in the top level file we were successful in making a four lane enemy approaching style game with increasing difficulty and score tracking.

## Demo
A demo of this project working can be found via this link: https://youtu.be/C3OXLnhf5mI?feature=shared

## Credits
Credit to Dr. Jamieson for his VGA driver and all driver associated modules.