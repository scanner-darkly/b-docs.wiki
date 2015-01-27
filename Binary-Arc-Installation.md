Either download the 1.1 firmware from [here](https://github.com/nw2s/b) (if you know how to do it and how to upload using the Arduino IDE) or follow instructions from [this thread](http://www.muffwiggler.com/forum/viewtopic.php?t=125272).  
  
* The following instructions are only if you want to use the Arduino IDE.
* Open bBinaryArc sketch in Arduino IDE
* Make sure to update the following line:
    `binaryArc = BinaryArc::create(4, false);`
    * replace 4 with the number of encoders your arc has
* Upload your sketch to the ::b. 
* That's it!

Disclaimer: _the 1.1 version of firmware is still in alpha, so there might be some things that don't fully work. Also, I only have arc4, the non push button edition,  so it's possible things won't work quite well with other models - please let me know if that's the case!_.