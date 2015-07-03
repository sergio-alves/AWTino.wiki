# AWTino (Abstract Window Toolkit for Arduino) 

This is a simple implementation in c++ to create something like java awt but to be used inside Arduino projects.

This project uses some Arduino + AdaFruit specific libraries:

* Adafruit_ST7735 (my display driver)
* Adafruit_GFX (drawing primitives)
* SPI (to communicate with the TFT display and with the SD card)
* SD (to read data files from the SD reader that comes with my TFT display)

Actually the implementation allow the use of different input devices (not tested) and I'm working to add an abstraction level to the Graphics layer too, to allow the use of other drivers to use other screens.

If you are interested to contribute do not hesitate to contact me, i'll be very happy to get some help and some knowledge sharing. 


 