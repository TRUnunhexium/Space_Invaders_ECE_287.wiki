The space_invaders.v module is the top level module in the project. It handles the inputs from the buttons, all of the wires and registers that connect the other modules together, the game state FSM, and the RGB values for the display.

## Inputs
The clk input is the 50MHz clock on the DE2 board. It is divided in the VGA module to give the 25MHz clock the VGA needs. The left, right, and shoot buttons are set the push buttons 1, 0, and 1 respectively. The rst is connected to push button 3.

## Output
vga_output_data is a 29 bit bus that is driven by the VGA controller module. It is connected to the VGA control pins according to the following guide. 

28 25MHz Clock
27 combined sync
26 blank
25 vsync
24 hsync
16-23 Red 
8-15 Green
0-7 Blue

## Object Instantiation
All 15 aliens, the player, all 16 collision modules, and all 16 bullets are instantiated with calls to their respective modules. The wires to connect all of these modules together are also instantiated. The connections between these modules are described in more detail on each module's page.

## Input flipping
Because the DE2-115 push buttons are active-low, they have to be reversed to be used in the player module and player bullet module.

## Finite State Machine
The game states are controlled by a finite state machine with four states: start, play, win, and lose.

### START
The start state is what the game loads into and is the state the user returns to after reset and between levels. It is a black screen with the word "PLAY" written on it. Pressing both the left and right movement button simultaneously will launch the play state. Start is low during the START state, so all of the gameplay signals are kept constant and reset between levels (except lives).

### PLAY
The play state is where the user has to move their space ship and shoot all of the aliens without losing all of their lives. The start signal is only high during the play state, so shooting and movement will not occur outside of the play state. The user has three lives to get through all the levels. If all lives are lost, the game goes to the Lose state. Lives are displayed with red squares at the top left corner of the screen. Lives are not reset in between levels. If all the levels are beaten, the game goes to the win state. A level is won by killing all the aliens (setting all the alien's alive signals to 1). If the aliens reach the bottom of the screen, the game goes to the lose state. 

### Lose
The lose state is reached by losing all three lives or letting the aliens reach the bottom of the screen. It is a red screen that says "Lose". The game is reset by pressing the reset button. Start is low during the lose state. 

### Win
The win state is reached by killing all the aliens in all the levels. There are 15 aliens in each level and two levels total. The levels can be increased up to 8 by changing the level cap in the player module and the conditions to switch to the win state in the top level module. 