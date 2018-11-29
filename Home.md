Welcome to the ECE_287_Project wiki!
To run the VGA properly, one must go to Digikey and download the  vga_with_hw_test_image_v1_1.qar file and use their clock. A link to the site is provided here: https://www.digikey.com/eewiki/pages/viewpage.action?pageId=15925278.

Afterwards, the file vga runner should function properly once the "All_You_Need_Works" folder is downloaded. What the contents of this folder does is take the schematic developed from the digikey file and translates it to VHDL. Everything but the proper timing is transferred, but that is why downloading the .qar is still necessary. The user must add the "altpll0" file to work. The pin assignments can also be imported from this downloaded file.

The game "Tetris" can be played by downloading the contents of the *ENTER NAME HERE* folder, but the clock created from the "altpll0" will need to be added to this file as well.

Gameplay is simple: get as many full lines as possible to increase your score. The blocks will fall with a constant speed and the user can increase this speed by holding the "s" key on a PS/2 keyboard. The blocks created are either a 60x60 pixel block or a 60x180 block depending on the time the block is created. Each block can be moved left by the user pressing the "a" key and it can be moved right by pressing the "d" key.

Once a stack is created that is as tall as the gameplay area is, the game will stop accepting inputs and the user has the ability to reset the game via a press of the "r" key.