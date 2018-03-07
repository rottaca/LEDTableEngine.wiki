# Requirements
Here is a list of part you need. Especially what components have been tested with this framework. In this document I won't go into too much details, how to build your own wooden table. If you are not very good at dealing with woodwork, you could just buy a small table and put the LED matrix on top of it. Additionally, I will just give the general instructions to setup the hardware. You need to be able to solder a few connections!

To use this system with all its features, you need the following components:
* **A Table** with a size of approx 100 x 70 mm
* **Raspberry Pi**: I used a Raspberry Pi 2 B+ for that job but it should work with any Linux based platform (please try it and give me feedback ! 😄).
* **LED-Strip**: I used an [WS2812B LED-Strip](https://www.ebay.de/itm/5m-30-60-144-RGB-LED-Strip-Stripe-mit-WS2812B-5050-SMD-LEDs-WS2812-Versand-au-DE/222192610445) with 300 LED's (2 x 5 meter with 150 LED's each). The more LED's you use, the more power you need 😄!
* **LED-Strip-Controller**: To control the LED's strip, I used the [Diamex LED-Player](https://www.ebay.de/itm/Diamex-LED-Player-fur-WS2812-LEDs/192406060545?hash=item2ccc4b7e01:g:CwcAAOSw3wVaX1E9). Basically you should be able to use any USB-LED-Controller with minor tweaks but it has to support the [TMP2-Protocol](http://www.ledstyles.de/index.php/Attachment/28200-TPM2-Specs-V1-0-2013-ger-pdf/). Unfortunately, I only found the German version of the protocol documentation but it is basically a binary protocol to control LED-Strips and -Matrices. The controller has to be visible in Linux as a serial device, were we can send our data to. More on that in the software setup instructions below.
* **Power-Supply**: Obviously, we need some kind of power supply to drive the full circuit in all possible scenarios (a bright white display requires the most power!). For that task, I used something like [this one](https://www.ebay.de/itm/DIY-Schaltnetzteil-5V-12V-24V-48V-Netzteil-Trafo-LED-Strip-Power-Supply-Free-DHL/152748036902?hash=item23907e1326:m:myTOdGzfLZ4EoPH-d9iEjWg). You need a power supply with 5 Volt output voltage and up to 10 Ampere current to drive the LED matrix as well as the Raspberry Pi. If your amount of LED's differs strongly from my suggestions, you have to re-compute the requirements for your own setup!
* **Grid-Structure**: We need some kind of grid layout that overlays the LED-Matrix. Otherwise we would see intermixed colors from adjacent cells instead of clear and sharp squared pixels as you can see on the start page of that Wiki. You can build your own grid by using wood. I was too lazy to build the grid that way and therefore I designed a 3D-printable grid segment with 3x4 pixels each. By printing the grid segment several times and gluing the parts together I got a perfectly flat grid with a resolution of 15 by 20 pixels. You can download the grid segment on [Thingiverse (TODO)](TODO).
* **Cables**: You also need some basic equipment such as a USB-Cable and a few normal wires to connect everything.

# Hardware Setup
The hardware setup is quite simple. You just have to connect your Raspberry Pi and the LED-Controller to the 5 Volt power supply as shown in the figure below. Connect the power supply to the Raspberry Pi and the LED-Controller. There are several ways to power the Raspberry Pi, but I used the cleanest way in my opinion. I cut an old USB-Cable in half and soldered the red and black wire to the 5 Volt power supply. By doing this, I can power the Raspberry Pi via the USB-Connector.
The LED-Controller requires a separate connection to the 5 Volt power supply to control the actual LED-Matrix. My Diamex LED-Controller already had some connection points for the external power supply. A additional USB-Cable is required to connect the LED-Controller to the Raspberry Pi.
[[ /images/connections.png ]]

The actual LED-Matrix has to be layed out as shown in the figure below. The WS2812B LED-Strips have 3 connections. A connection for 5 Volt, Ground and Data. Each LED contains a small micro controller that processes the incoming data on the data line and and forward the remaining data to the next LED in the chain. Therefore it is important, in which orientation the LED strips are connected. Usually, there are small arrows and (in/out) labels on each led. 

In my case, I use the zig-zag layout, shown in the picture below to minimize the required length of the data wire. Additionally, I connected smaller segments of LED strips (10 LED's each) in parallel to the power supply, to avoid noticeable voltage drops along a single segment. Therefore I had 20 parallel LED strips with 10 LED's each, were the data wire moves in a zig-zag pattern along the full led strip. One end of the matrix is then connected to the LED-Controller as shown in the picture. If you use the same Diamex-Controller, you can use the two buttons on the chip to test your hardware configuration.

**At the moment, only this matrix layout is implemented in the engine, but it is easy to extend the functionality to support other LED layouts!**

[[ /images/matrixGridConnetions.png ]]

# Software Setup
## Setup the Linux Environment (Raspberry Pi)
## Setup the Engine