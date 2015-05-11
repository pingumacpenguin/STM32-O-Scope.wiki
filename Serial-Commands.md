Currently the Scope supports a number of serial commands, which are entered on the Arduino serial console. 

You must have the compiled the sketch with the -DSERIAL_USB flag, so for example if you are using a genreic STM32F103C you need something like this in your boards.txt file.

**genericSTM32F103C.menu.upload_method.STLinkMethod.build.upload_flags=-DCONFIG_MAPLE_MINI_NO_DISABLE_DEBUG=1 -DSERIAL_USB**

If you enter an unrecognised command the serial console will respond with "Unknown Command."

The following commands are currently available. Note that they are case sensitive.
Command 

s -> Serial. Returns the current sample buffer. 

h -> Hold. Turns triggering on/off

t -> Timebase Decrease. Decrease Timebase by 10x - Experimental.

T -> Timebase Increase. Increase Timebase by 10x - Experimental.

z -> Zoom Factor Decrease. Zoom out. 

Z -> Zoom Factor Increase. Zoom in. 

r -> Right Scroll viewport.

l -> Left scroll viewport. 

e -> Increment Edge detect type. 0 = both, 1 = negative, 2 = positive. 

.. so for example if you hit "s"<Enter> on the console you should get back a long table of numbers. 

Using the s command allows you to spit out a set of data pairs, the first (x) value is the time offset from the start of the trace (in microseconds) the secnd value is the raw data from the ADC.