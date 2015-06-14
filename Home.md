Welcome to the LCD_I2C wiki!

Demonstrates the use of Energia to make special characters, print, and do simple animation on an LCD with HD44780 driver and a I2C backpack.

Hardware:
 * Addicore 20x4 Character LCD with I2C backpack
   https://www.addicore.com/2004-20x4-Character-LCD-with-I2C-backpack-p/157.htm
 * Addicore Bi-Directional Logic Level Converter (4 Channel)
   https://www.addicore.com/Logic-Level-Converter-Bi-Directional-5V-to-3-3V-p/227.htm
 * Tested on Texas Instruments MSP430F5529LP, CC3200, MSP-EXP432P401R

The LCD is a 5V module! You must translate 3V3 <---> 5V between the LaunchPad and the LCD.  This example uses a level converter module but other ways are possible such as this circuit using 2 BS170 MOSFETs:

![Logic Converter Circuit](http://1.bp.blogspot.com/-YFPNzX-u7qw/VV6rlWU5MdI/AAAAAAAAG-Q/S7HydDrpjsk/s1600/LCD_20x4_I2C.JPG)

Here is a photograph showing the circuit used here.  It is quick and easy to set up and only uses two pins on the LaunchPad.  The photograph shows the simple animation in progress with the rocket traveling upwards.

![LCD_I2C](http://4.bp.blogspot.com/-ByQHNGPb2n4/VX0F1FATXGI/AAAAAAAAHAo/AEPpJnz_Vi0/s1600/LCD_I2C.jpg)

The library here is a lightly modified version of one at DFRobot.com.
