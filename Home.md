**--------------------Under Construction--------------------**

# Welcome to the LEDTableEngine wiki!
This wiki is a compact summary of all features and the required setup instructions to build your own LED-Matrix-Table!

## Features
The LEDTableEngine is a flexible C++ framework for linux-based LED-Matrix-Displays that provides a simple programming interfaces to implement almost any kind of (multi-player!) game or visualization technique.
The modular structure enables the support of different types of displays:
* Desktop-Rendering: As simulation environment for easy development of new applications directly on your computer!
* LED-Matrix-Rendering: Supports any kind of LED-Controller (tested with Diamex LED-Player) that supports the TPM2-Protocol. Currently only a single LED layout is implemented (see setup instructions).

and input devices:
* Keyboard: Allows you to control your LED matrix with a USB-Keyboard. Currently, keys for two players are supported on a single keyboard.
* Custom I2C-Controllers: The actual Matrix-Table should be controlled by actual game controllers. Therefore I designed, 3D-printed and built two custom controllers with just a single circuit board inside. The instructions and files to build these controllers are listed here: [Thingiverse](https://www.thingiverse.com/thing:2728020)