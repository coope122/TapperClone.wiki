# Welcome to the TapperClone Wiki!
## High-Level Description
This project involved creating a simple Tapper-inspired video game using VGA output on a DE1-SoC FPGA board. Challenges included tackling game logic, understanding VGA output from instantiated .mif files, and managing game piece interactions.

## Relevant Background Information
This project was a final exam in ECE 287, taught by Dr. Peter Jamieson. We were provided with code created by Dr. Jamieson, which displayed a Rick Roll image from a .mif file using VGA. We extended this code to present a background image for our game and added game pieces using the VGA driver.

## Design Description
### Overview
Our game logic and VGA writing are found exclusively in the tapper.v file. While the design is not modular in Verilog, it is organized by function. The top of the file contains the instantiation of inputs, outputs, registers, parameters, and wires, as well as the instantiation of other modules for VGA and debounced switches.

* The always block from lines 168–465 controls the game pieces and their logic.
* The block from lines 469–612 manages the display logic for the background and game pieces.
* The block from lines 628–696 handles game state logic.
* Lastly, a constantly overflowing register for pseudorandom functions is located at the bottom of the file.
### Instantiations and Initializations
The file inputs the FPGA clock, keys, VGA controls, seven-segment displays, and LEDs. Keys are used to control the player’s movement and actions, such as throwing cups or progressing game states. Switch[0] serves as the reset, and the seven-segment displays show the player's score. The VGA module is instantiated, with wires passed through to it. Registers for the x and y locations of game pieces on the screen, as well as parameters for game logic, are created here.

### Game Piece Logic
This always block controls the reset and initialization of all registers and game pieces. Players, customers, and cups are updated using their own update cycles. Player movement is controlled by a finite state machine (FSM), moving the player to different rows represented by y-value parameters.

Cups are thrown using Key[1], which decrements the cup’s x-register value in each row, causing them to move until they collide with the x-value of a customer. Customer x-values increment continuously from the start of the game. Upon collision, both the cup and customer are returned to their starting positions, and the game score is incremented. If a customer reaches the end of a row, the game_over wire goes high and is used in the game state FSM.

### VGA Drawing
The VGA module draws a background using a .mif file. Game pieces are drawn on top of the background in the correct game state. Using the x and y coordinates of game piece registers, blocks of pixels are drawn around those coordinates: brown for the player and cups, and green for the customers. The start screen is displayed by writing text pixel-by-pixel, with the rest of the screen black.

### Game States
There are four main game states: the start game state, level one, level two, and level three. The start game state appears at the beginning of the game and between levels. The game state changes based on the player’s score. Each time the player scores 12 additional points, the level increases, and the difficulty increases by speeding up the customers. A win state is reached when a players total score reaches 36, in which case a green screen appears, and a game loss state occurs when a players fails to stop a customer, in which case a red screen appears.

### Randomizer
This block constantly overflows a register, which is used for pseudorandom game logic, primarily to determine customer speed. The register is periodically modulated, and the remainder is checked to decide whether a customer should increment its x position and "move."

## Summary
This project successfully implemented a simple version of the retro arcade game Tapper. By leveraging the VGA driver provided by Dr. Jamieson and writing extensive game logic in the top-level file, we created a four-lane, enemy-approaching-style game with increasing difficulty and score tracking.

## Demo
A demo of this project can be found via this link: https://youtu.be/C3OXLnhf5mI?feature=shared

## Credits
Credit goes to Dr. Jamieson for his VGA driver and associated modules.