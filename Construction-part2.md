You will of course need a an STM32F103 board of some description, the exact board doesn't matter however the board I used was one of these... 

![STM32F103C8XX board from ebay](https://lh6.googleusercontent.com/-ohiI0rIgvgY/VODXkdmweZI/AAAAAAAAB8k/B3Ncrwwzgyk/w951-h713-no/RIMG0602.JPG) 

... which are available at very reasonable prices from the usual suspects. You can also use a Leaflabs board http://leaflabs.com/docs/hardware/maple.html or one of STM's own development boards. 

You will also need a display. Again these are available for not very much from ebay. I used an STLink V2 clone to program the board with the pinout as described in the Arduino sketch. 

![](https://lh6.googleusercontent.com/-rH9T35Xf4l4/VS-0sevo_tI/AAAAAAAACCY/23iy8jPtfDg/w951-h713-no/IMG_0172.JPG)

Ignore the Nokia display in the picture, you could use one of those, but the resolution really isn't up to much. I opted for an ILI9341 display, although this is only 240 x 320, but it is colour. 

![](https://lh6.googleusercontent.com/-NdBz7TJesHk/VS-0rFF-73I/AAAAAAAACCQ/yQzSBV6m3_M/w951-h713-no/IMG_0170.JPG)

You can also use a serial USB converter to program the STM32F103 as per the image below.

![](https://lh6.googleusercontent.com/-2Ppf9VOG0pM/VODYs93rguI/AAAAAAAAB9E/HcJdQEg-L3w/w951-h713-no/RIMG0604.JPG)

Exact construction details I will leave up to your imagination, but here are a few picture from my "Pig Scope" build to fire up your imagination. The pig in question is a squeaky dog toy from the local Poundstretchers shop, which I picket up while looking for a suitable locking food container to put my prototype in. 

![](https://lh6.googleusercontent.com/-BUz5rM3B5JI/VVPCLprqN0I/AAAAAAAACQY/paT_I0aLEbY/w951-h713-no/IMG_0359.JPG)

![](https://lh6.googleusercontent.com/-kCEecRZ1MOg/VVPEXU84vhI/AAAAAAAACRw/MgiUhP6dCMs/w951-h713-no/IMG_0370.JPG)

Lots of hot glue (aka. hot snot) was used to hold everything together.

![](https://lh6.googleusercontent.com/-mnHiVKZ3-To/VVPFf1YVMHI/AAAAAAAACSk/DwG0bWWNbBU/w951-h713-no/IMG_0377.JPG) 

BNC and 1M Ohm attenuation resistor attached to PB0 - Test pin on PB1 attached to the ring in the end of the pigs nose. Scope probe attached to BNC and connected to test signal. It works!

![](https://lh3.googleusercontent.com/-M5CGO7-uWzw/VVUrdT0fi6I/AAAAAAAACV8/uIi0bf6AkmU/w777-h583-no/IMG_0390.JPG)

Add some graphics and off we go... stuffing it in the pig is of course optional.