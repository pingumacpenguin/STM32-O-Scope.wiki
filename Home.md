Welcome to the STM32-O-Scope wiki.
![Big mess o' wires and a real oscilloscope.](https://lh4.googleusercontent.com/-aVD7MjMca6U/VUzV926XMlI/AAAAAAAACEo/c66tyIPhrP4/w535-h713-no/IMG_0108.JPG)

In the box is .. a Generic STM32F103RC and ILI9341 display, some wires and a 1Meg Ohm resistor. 

This little project was inspired by [Ray Burnette's $10 Oscilloscope](http://www.hackster.io/rayburne/10-arduino-o-scope).... which in turn came about as a result of efforts to [port the STM32F103 series microcontrollers to the Arduino IDE environment. ](http://stm32duino.com/index.php)

Don't expect a full multi-megaherz scope like the Tektronix in the background of the image above, to emerge on this page, the STM32F103 ADC is only capable of a theoretical maximum resolution of 2MHz and the current software using the Arduino analogRead() function on the STMF103 can only manage about 7us conversion times due to other software overheads. However the sketch improves on this and can currently manage sub 2 microsecond conversions

![Faster than analogRead()](https://plus.google.com/u/0/photos?pid=6147600729363547474&oid=111082960064282217370)

![STM32-O-Scope ](https://lh3.googleusercontent.com/-QxQ-r_ugjAI/VU0YNt8MV0I/AAAAAAAACJw/UC8S4WsNTLc/w777-h583-no/IMG_0327.JPG)

It would be possible to get 2MHz from the ADC, but that would require a little more effort. Furthermore if we can manage 2MHz (or even 1MHz) we can observe i2c and similar serial protocols. 

Mainly though, this project aims to show of what is possible with the STM32F103C8T6 which is available for a few dollars in a number of PCB formats on line.

What the scope can do so far?.. Trigger, scale the input, change timebase, sample 6K analog samples per event, hold the image, and spit out the samples on the USB serial port. 

What can't it do? Well, the triggering requires more work, the sampling should be changed to use DMA and its speed increased to the maximum possible rate, and as it stands, it is limited to relatively low signal levels as the attenuator is a simple 1M Ohm resistor. However considering the pocket money price it is a pretty useful educational and practical tool. 

How do I make one? Follow the instructions > https://github.com/pingumacpenguin/STM32-O-Scope/wiki/Contruction