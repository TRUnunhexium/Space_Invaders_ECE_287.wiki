The VGA module for this project was provided by Mika Burmester. Can be found at https://github.com/Mikaburrie/vga-template

The vga.v module is the VGA controller for this project. The vga_controller.v file is an antiquated attempt at building my own VGA module. It was based on the VGA module developed by FPGA Dude for the Basys 3 fpga board, but it proved too difficult to adapt to the DE2. 

The VGA module handles the VGA timing protocol and outputs the x and y coordinates of the pixel that is currently being addressed. It takes in the red, green, and blue values for that pixel and outputs the entire vga signal again. That signal is then directed to the output pins through the top level module.