In this section, I will focus on the setup of a Raspberry Pi as main controller. If you don't have a running operating system, just follow the instructions from [here](https://www.howtoforge.com/tutorial/howto-install-raspbian-on-raspberry-pi/). For the final setup, you don't have to boot to the Desktop but it could be useful to check for errors (disabling it improves startup times!).

If you also have my game controllers from [Thingiverse](https://www.thingiverse.com/thing:2728020), you have to connect them to the I2C-GPIO pins of the Raspberry Pi.

## Setup the Linux Environment (Raspberry Pi)
### Packages
To get the engine running, we first of all have to install a few packages:

* In order to download (and automatically update) the engine repository from GitHub, you need to have Git installed. 
* To support the simulation environment of the engine, the loading of images as well as the audio output, you need to install the SDL2 library. 
* To build the project you need the c++ compiler as well as CMAKE.
These packages can be installed by executing the following command:

`sudo apt-get install git libsdl2-dev libsdl2-image-dev g++ cmake`

If you are using the custom game controllers, you have to install i2c-tools. The setup instructions are summarized on [Adafruit](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c). If the engine does not compile (Errors with SMBUS in their name), you also have to install the libi2c-dev files:

`sudo apt-get install libi2c-dev`

### Download/Compile the Engine
If everything finished successfully, you can now download the repository:

`git clone https://github.com/rottaca/LEDTableEngine.git ~/LEDTableEngine`

Now have a look at the configuration header [configuration.hpp](https://github.com/rottaca/LEDTableEngine/blob/master/LEDTableEngine/include/LEDTableEngine/configuration.hpp) and adjust everything according to your setup.

Before building the project, create a build directory:

`mkdir ~/LEDTableEngine/build`

To build the project, just use the provided update script:

`~/LEDTableEngine/update.sh`

On success, we can now start the engine for the first time. 

### Simulation Environment or LED-Matrix?
You can test the engine (e.g. if you haven't finished building your LED-Matrix or if something doesn't work) by using the simulation environment. Here, the final image is rendered to a window on your computer monitor instead of displaying it on the LED-Matrix. (If you don't use this feature, disable the graphical interface of your Linux environment, to save resources and computational power! But in my case (Rpi B+, CLI), the CPU usage was never above 40%).

#### Simulation Environment
To enable the simulation mode, replace the `-c matrix` in the following commands by `-c desktop`. You have to start Linux with a graphical environment!

#### LED-Matrix
To render the image onto the LED matrix, you have to find the virtual serial port that corresponds to your (DIAMEX) led controller. The LED controller is required to transmit the color values to the individual LEDs. Usually, the device file is called `/dev/ttyACM0` or `dev/ttyUSB0` but this depends on your controller and your Linux environment. Identify the correct file by checking, which file appears after plugging in the USB-LED-Controller. Enter the identified device file name in the configuration header of the engine and recompile the project.
To enable the matrix rendering mode, use the `-c matrix` in the following commands (instead of replacing it by `-c desktop` for the simulation environment).

### Keyboard
If you want to use the keyboard to control the engine (maybe just for testing), you unfortunately need root permission with the current implementation to access the keyboard device without a window manager. To do so, you need to find the actual device file that allows use to fetch key presses. Just look for a file, located at **/dev/input/by-path/**, that contains the characters "**-kbd**" in its filename by executing:

`ls /dev/input/by-path/*kbd*`

If the command returns a path, you can start the engine for the first time by executing the following commands:

`cd build/`

`sudo ./LEDTableMain -c matrix -k /dev/input/by-path/*kbd*`

You should now see a main menu on your matrix table. The actual key mapping can be found in the source code: [keyboardInput.cpp](https://github.com/rottaca/LEDTableEngine/blob/master/LEDTableEngine/src/inputHandlers/keyboardInput.cpp)

### Game Controller
If you use the game controllers, you no longer need root permissions but you still need the corresponding device file that gives us access to the I2C bus. The file has the path **/dev/i2c-\<nr\>**, were \<nr\> is replaced by a number. On my raspberry pi, I just had the **/dev/i2c-1** present, but if you use a different Linux distribution, it is very likely, that there are multiple i2c device files. In this case, you can use the **i2cdetect** from **i2ctools** to find your controllers. Plug your game controllers in the I2C port and execute the following command for each i2c device file in the **/dev/** directory:

`sudo i2cdetect -r <nr>`

For the correct I2C device, this will print something like that (a non-empty entry for each controller):
> pi@raspberrypi:~/LEDTableEngine $ sudo i2cdetect -r 1  
> WARNING! This program can confuse your I2C bus, cause data loss and worse!  
> I will probe file /dev/i2c-1 using read byte commands.  
> I will probe address range 0x03-0x77.  
> Continue? [Y/n] y  
>      0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f  
> 00:          -- -- -- -- -- -- -- -- -- -- -- -- --   
> 10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --   
> 20: **20** **21** -- -- -- -- -- -- -- -- -- -- -- -- -- --   
> 30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --   
> 40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --   
> 50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --   
> 60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --   
> 70: -- -- -- -- -- -- -- --          

Now use the corresponding device file, to launch the engine (replace i2c-1 with your file):

`cd build/`

`./LEDTableMain -c matrix -i i2c -I /dev/i2c-1`

You should now see a main menu on your matrix table. The actual key mapping can be found in the source code (but also depends on the way, you soldered the buttons!): [gameControllerInput.cpp](https://github.com/rottaca/LEDTableEngine/blob/master/LEDTableEngine/src/inputHandlers/gameControllerInput.cpp)

## Automated Start
Obviously, we don't want to start the engine by hand all the time. It should be launched automatically after booting. Therefore I wrote a short start script, that requires minimal setup:

If you want to use the I2C controllers, set the variable **i2cDev** to the path, you used in the section above. Otherwise, remove the default path and set it to an empty string. 

To automatically start the script after booting, we use the cron deamon, which is used to execute program's at a given time. Edit the job list by executing:

`crontab -e`

This should edit a file in a text editor (maybe you have to select one). After the file is opened, append the following file to the crontab file and save it:

`@reboot /bin/sh /home/pi/LEDTableEngine/start.sh`

This line will ensure, that the start script is called after booting the computer (just reboot now). If an error occurs and the engine doesn't start, you can have a look at the log file, created in **/home/pi/LEDTableEngine/log.txt**