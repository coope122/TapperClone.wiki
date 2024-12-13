# Welcome to the TapperClone wiki!



## High Level Description
This project involved creating a simple tapper inspired videogame using a VGA output on a DE1-SoC FPGA board. Problems needed to tackle included game logic, understanding vga output from instantiated mif files, and game piece interactions.

## Relevant Background Information
This project was a final exam given in ECE 287 by Dr. Peter Jamieson. We were given code created by Dr. Jamieson that was used to draw a rick roll image from a mif file using VGA. We then decided to work from this code to present a background image for out game, and then draw additional game pieces using the VGA driver.

## Design Description
Our design logic is almost exclusively found in the top level tapper.v file. We instantiated all needed registers, wires, and ports towards the beginning of the file. We then implemented reset and beginning game logic to initialize all registers and wires to their start states. Using a finite state machine we move from game start, to levels of increasing difficulty. We track game pieces such as the player using registers for their x and y positions, and then draw these pieces towards the bottom of the file using comparison logic for the VGA pixel write locations. For "random" logic such as enemy movement speeds a constantly overflowing register is instantiated at the bottom of the file, by occasionally dividing this register by a constant and checking the remainder, we "randomly" move game pieces. Any expansion would likely involve adding additional states to our top level finite state machine, and adding additional game pieces using more x and y registers, then updating the drawing logic to accommodate them.

## Summary
Overall this project, successfully implemented a simple version of the retro arcade game tapper. Using the driver provided by Dr. Jamieson and writing many lines of game logic in the top level file we were successful in making a four lane enemy approaching style game with increasing difficulty and score tracking.

## Demo
A demo of this project working can be found via this link: https://youtu.be/C3OXLnhf5mI?feature=shared

## Credits
Credit to Dr. Jamieson for his VGA driver and all driver associated modules.