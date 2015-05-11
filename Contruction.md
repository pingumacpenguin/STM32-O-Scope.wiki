## How to construct an STM32-[O](https://www.youtube.com/watch?v=MyqZf8LiWvM)-Scope. 


!["O" Building and O'Scope](https://lh6.googleusercontent.com/-N4HqpfcJpLk/VU32wnAmQ1I/AAAAAAAACKg/pHfGWkqAXD8/w951-h713-no/IMG_0330.JPG)

Bill of materials. 

1) Any STM32F103XXXX board will be suitable, but if you want to keep costs down, go for the STM32F103C8XX series as they are [available for around $5 US - shipped from China](http://www.ebay.com/sch/i.html?_sacat=0&_nkw=stm32f103+board&_sop=15&_frs=1) - the "maple mini" boards are a few cents more but they have more flash, which is not needed for this build could be useful if you wish to add more features or re-purpose the board later. 

2) Any ILI9341 based 240 x 320 display (actually other displays would work, but you would need to change the code to suit). [Ebay Search](http://www.ebay.com/sch/i.html?_from=R40&_sacat=0&_nkw=ILI9341&_sop=15) 
   The board I built the prototype with has a touch panel, but I haven't added touch to the build (yet). 

3) A [1 Meg Ohm resistor](http://www.ebay.com/sch/i.html?_from=R40&_sacat=0&_nkw=1+meg+ohm+resistor&_sop=15). This gives an attenuation of approximately 50% so if the STM32 ADC voltage is 3.3V we can measure up to around 6.6V - the exact attenuation will depend on a number of factors, so assume a full range of 0 to 6V for the input and you should be safe. 

4) A programmer for your STM32 - I used an [ST-Link V2 clone](http://www.ebay.com/sch/i.html?_from=R40&_sacat=0&_nkw=st-link+v2&_sop=15) available from the usual suspects, but you can also use a [3.3V USB Serial adapter.](http://www.ebay.com/sch/i.html?_odkw=usb+serial+adapter+3v&_sop=15&_osacat=0&_from=R40&_trksid=p2045573.m570.l1313.TR0.TRC0.H0.Xusb+serial+adapter+3.3v.TRS0&_nkw=usb+serial+adapter+3.3v&_sacat=0)

5) The latest build of the Arduino STM32 software see [here](http://stm32duino.com/index.php?sid=6935d3fbf586537989c56f11ac8e2b66) for details. 

6) The sketch from [here](https://github.com/pingumacpenguin/STM32-O-Scope). 

7) Suitable [wire to hook it all up.](http://www.ebay.com/itm/New-20cm-20pcs-Female-to-Female-2-54mm-1P-1P-Dupont-Cabl-Color-Jumper-Wire-/391026523902?pt=LH_DefaultDomain_0&hash=item5b0aff3efe) 

Optional.

A [probe](http://www.ebay.com/itm/P6100-DC-100MHz-Oscilloscope-Scope-Clip-Probe-100MHz-For-Tektronix-HP-new-SC-/251751686304?pt=LH_DefaultDomain_0&hash=item3a9d91e0a0) and a [BNC Socket](http://www.ebay.com/itm/BNC-KE-Female-50-ohm-BNC-Socket-All-Copper-For-Welding-Pcb-Board-good-quality-/231533735993?pt=LH_DefaultDomain_0&hash=item35e87c7039).

The BNC socket and probe are not strictly necessary, but they do give the project a more professional look. The probe also includes a 10x attenuator, but its actual effect would have to be determined by experimentation. 

Construction consists of wiring up the STM board to the programmer and the display, exact pinouts will depend on which boards you are using. 

I used the following wiring colours for the display.

Additional  display specific signals (i.e. non SPI) for STM32F103C8T6 (Wire colour)

TFT_DC        PA0                 (Green) 

TFT_CS        PA1                 (Orange) 

TFT_RST       PA2                 (Yellow)

Hardware SPI1 on the STM32F103C8T6 *ALSO* needs to be connected and pins are as follows.

SPI1_NSS  (PA4) (LQFP44 pin 14)    (n.c.)

SPI1_SCK  (PA5) (LQFP44 pin 15)    (Brown)

SPI1_MOSO (PA6) (LQFP48 pin 16)    (White)

SPI1_MOSI (PA7) (LQFP48 pin 17)    (Grey)

...and of course a (red) wire for the display 3v3 supply and a (black) wire for GND.

The LCD backlight should be connected to whatever signal is appropriate, some ILI9341 boards have a transistor to drive the backlight, others don't. NOTE: If your display does not have a transistor to control the backlight, the pins on the STM32F103 can't directly drive the 80mA required for the LEDs at full brightness, but will manage about 40% duty cycle on a PWM pin, this obviously makes for a dimmer display. 

The analog input is on pin PB0 and a test signal (PWM approx 500Hz) is on PB1 

NOTE: The free hamburger give away toy ["O"](https://www.youtube.com/watch?v=MyqZf8LiWvM) is optional. No endorsement of the STM-O-Scope by any third party, burger manufacturer or otherwise is implied. This build will not allow you to shoot lasers from your eyes.  