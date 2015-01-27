Once you successfully connected your arc and uploaded the Binary Arc sketch it will start with no lit LEDs other than the current position marker (which is duplicated across all the rings). To quickly test if it actually works try turning the encoders both clockwise and counter clockwise, you should see it stepping through different levels of brightness and different number of zones. At this point you probably want to send it a clock so that you can see changes in the outputs. Simply plug your clock (which can be an LFO) to the digital input 1 (make sure to switch it to the right to enable the external input). Also to simplify things at first do not plug anything into the analog inputs yet and make sure all of the pots are set to minimum. 
  
_It might be easier to follow the next steps if you have [the quick guide](https://raw.githubusercontent.com/scanner-darkly/b-docs/master/BinaryArc_quickguide.jpg) open._  
  
**Rings**  
Let's start with going over how the rings work - they all work in the same manner. Each ring is divided into a number of zones. Dark zones and lit zones have different values assigned to them, but in the beginning both have the value of 0 which is why you don't see them until you change the values.

To change the lit zone value simply turn the encoder clockwise. It will step through 16 different values (from 0 to 15) which will be reflected in the LED brightness. After the value of 15 it goes back to 0, so if you skipped the value you needed just continue to turn it clockwise.

To change the number of zones turn the encoder counter clockwise. The number of zones will switch between 2/4/8/16/32. Similarly, if you skipped the value you wanted just continue turning the encoder until you hit it again.

So essentially you have a ring that is divided into several zones and has 2 different values - one assigned to the lit zones, and one assigned to the dark zones. The current position marker determines which value is used for the CV outputs (same value is used for both, the only difference is CV #1 is quantized and CV #2 is full range). The gate output goes high when in the lit zone. The trigger output fires whenever we cross a zone boundary (or, more accurately, whenever the current position changes from dark to lit or vice versa). That's it!

**Quantization**
