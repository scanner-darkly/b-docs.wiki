Either download the 1.1 firmware from [here](https://github.com/nw2s/b) (if you know how to do it and how to upload using the Arduino IDE) or follow instructions from [this thread](http://www.muffwiggler.com/forum/viewtopic.php?t=125272).  
  
* The following instructions are only if you want to use the Arduino IDE.
* Open bGameOfLife sketch in Arduino IDE
* Make sure to update the following line:
    `grid = GameOfLife::create(DEVICETYPE, COLUMNS, ROWS, VARIBRIGHTNESS);`
    * replace DEVICETYPE with DEVICE_40H_TRELLIS if you have the 40h grid, DEVICE_SERIES if you have the series grid and DEVICE_GRIDS for the latest edition grids
    * replace COLUMNS with the number of columns on your grid
    * replace ROWS with the number of columns on your grid
    * replace VARIBRIGHTNESS with true if your grid supports VB and false otherwise
    * Example - the following line will set up the sketch to work with the latest edition grid128 that supports VB:  
    `grid = GameOfLife::create(DEVICE_GRIDS, 16, 8, true);`
* finally, upload your sketch to the ::b. Now press some buttons!

Disclaimer: _the 1.1 version of firmware is still in alpha, so there might be some things that don't fully work. I did test it with my VB grid 128_.