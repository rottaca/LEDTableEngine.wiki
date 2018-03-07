# Requirements
Here is a list of part you need. Especially what components have been tested with this framework. In this document I won't go into too much details, how to build your own wooden table. If you are not very good at dealing with woodwork, you could just buy a small table and put the LED matrix on top of it. Additionally, I will just give the general instructions to setup the hardware. You need to be able to solder a few connections!

To use this system with all its features, you need the following components:
* **A Table** with a size of approx 100 x 70 mm
* **Raspberry Pi**: I used a Raspberry Pi 2 B+ for that job but it should work with any Linux based platform (please try it and give me feedback ! 😄).
* **LED-Strip**: I used an [WS2812B LED-Strip](https://www.ebay.de/itm/5m-30-60-144-RGB-LED-Strip-Stripe-mit-WS2812B-5050-SMD-LEDs-WS2812-Versand-au-DE/222192610445) with 300 LED's (2 x 5 meter with 150 LED's each). The more LED's you use, the more power you need 😄!
* **LED-Strip-Controller**: To control the LED's strip, I used the [Diamex LED-Player](https://www.ebay.de/itm/Diamex-LED-Player-fur-WS2812-LEDs/192406060545?hash=item2ccc4b7e01:g:CwcAAOSw3wVaX1E9). Basically you should be able to use any LED controller with minor tweaks, that supports the [TMP2-Protocol](http://www.ledstyles.de/index.php/Attachment/28200-TPM2-Specs-V1-0-2013-ger-pdf/). Unfortunately, I just found the German version of the protocol documentation but it is basically a binary protocol to control LED-Strips and -Matrices.

# Hardware Setup


# Software Setup