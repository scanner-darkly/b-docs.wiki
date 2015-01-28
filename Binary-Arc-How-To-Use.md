Once you successfully connected your arc and uploaded the Binary Arc sketch it will start with no lit LEDs other than the current position marker (which is duplicated across all the rings). To quickly test if it actually works try turning the encoders both clockwise and counter clockwise, you should see it stepping through different levels of brightness and different number of zones. At this point you probably want to send it a clock so that you can see changes in the outputs. Simply plug your clock (which can be an LFO) to the digital input 1 (make sure to switch it to the right to enable the external input). Also to simplify things at first do not plug anything into the analog inputs yet and make sure all of the pots are set to minimum. 
  
_It might be easier to follow the next steps if you have [the quick guide](https://raw.githubusercontent.com/scanner-darkly/b-docs/master/BinaryArc_quickguide.jpg) open._  
  
**Rings**

Let's start with going over how the rings work - they all work in the same manner. Each ring is divided into a number of zones. Dark zones and lit zones have different values assigned to them, but in the beginning both have the value of 0 which is why you don't see them until you change the values.

To change the lit zone value simply turn the encoder clockwise. It will step through 16 different values (from 0 to 15) which will be reflected in the LED brightness. After the value of 15 it goes back to 0, so if you skipped the value you needed just continue to turn it clockwise.

To change the number of zones turn the encoder counter clockwise. The number of zones will switch between 2/4/8/16/32. Similarly, if you skipped the value you wanted just continue turning the encoder until you hit it again.

So essentially you have a ring that is divided into several zones and has 2 different values - one assigned to the lit zones, and one assigned to the dark zones. The current position marker determines which value is used for the CV outputs (same value is used for both, the only difference is CV #1 is quantized and CV #2 is full range). The gate output goes high when in the lit zone. The trigger output fires whenever we cross a zone boundary (or, more accurately, whenever the current position changes from dark to lit or vice versa). That's it!

**Quantization and Transposition CVs**  
  
There is a quantized CV output for each ring. The way it's quantized is different from your typical quantizer in that it doesn't use the 1V/Oct scale. Instead each level (remember, the encoder steps through levels 0-15 for lit zones) is mapped to a scale note. All scales used in the sketch are assumed to be octave repeating to have enough notes for 16 levels. Let's say we have the Major scale selected, which is defined as C, D, E, F, G, A, B notes. Then the levels will be mapped as follows:  

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C0 | D0 | E0 | F0 | G0 | A0 | B0 | C1 | D1 | E1 | F1 | G1 | A1 | B1 | C2 | D2 |

So increasing level by one makes it jump to the next note within the chosen scale. The quantized output is always limited to 3 octaves to keep it usable. 

Analog inputs 1-4 transpose the value for all zones. The whole CV range here is mapped to one octave scale (negative CV is ignored). What this means is - say, there are 5 notes in a scale. Then CV applied to one of the analog inputs 1-4 will result in a value between 0 and 4 which will be used as the base note - this is the value assigned to the dark zones and it is added to the level set by the encoder for the lit zones. Example: using the Major scale above let's say the active zone level is set with the encoder to 4. The transpose CV is +5V which translates into 6 (seven notes in the scale - 1). So the dark zone level will be 6 which translates into B0, and the lit zone level will be 4+6=10 which translates into F1. Hope this makes sense! The changes to transpose CVs take effect at the next clock, or whenever the ring itself changes (which could be either the encoder or the control voltages affecting the phase, the divisor or the level).

The sketch supports 16 (completely arbitrarily chosen) scales. The currently selected scale is indicated by the red LED on the left. Use the digital input 3 to switch to the next scale. Here is the list of supported scales:

* chromatic
* major
* harmonic minor
* Yo
* Ukrainian Dorian
* Persian
* Iwato
* Hungarian
* enigmatic
* Prometheus
* Phrygian dominant
* Tritone
* Acoustic
* Altered
* Hirajoshi
* Insen
  
**Phase and Divisor CVs**
  
Strictly binary zones would be pretty boring - let's make them more interesting by taking advantage of the Phase CVs. Analog inputs 5-8 influence the phase of each ring. The full positive CV range here maps to a phase shift between 0 and 360 degrees (negative CVs are ignored). Changes applied here take effect immediately (or rather with up to a 110ms delay if we really want to be accurate).  
  
  
  
Note: if you use arc2 the rings #3 and #4 will still work, you just won't be able to change the active zone values. You can still change the base notes and number of zones using control voltage though, so it's still possible to take advantage of the 2 extra zones!
