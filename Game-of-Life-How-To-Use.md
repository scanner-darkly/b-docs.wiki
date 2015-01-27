Ok, you're running it and nothing is happening. That's because you don't have any live cells yet. Simply press grid buttons to create new cells and see what happens.  

_It helps to have [the quick guide](https://raw.githubusercontent.com/scanner-darkly/b-docs/master/gameoflife.jpg) open while you read this._

**Let's start with the outputs:**
* The top row gets mirrored on digital outputs, by default those will be triggers. So whenever a cell in the top row becomes live the corresponding digital output will get a trigger. They're synced to the clock, of course, as the next generation gets populated on the clock, but if you manually create any cells in the top row those will send a trigger without waiting for the clock.
* The first two digital outputs are an exception as they are reserved for something else: the first one goes high when the colony becomes too populated, and the second one goes high when the colony is too small. This is handy if you want a self playing patch as you can use these triggers to trigger new random colonies, for instance, ensuring that life never stops. Since these two will never be high at the same time you can use a simple mixer to get a trigger when a colony is either too populated or too small.
* Each column also gets a corresponding output on one of the analog outputs. If all the cells in that column are dead the voltage is at 0. If all the cells are alive the voltage is at the maximum (the actual value depends on your version of the ::b). This scale can be changed on the control page if you need to define a smaller range for your modulations.
  
**The real fun starts when you start bending the rules! And there are many ways to do so.**
* Instead of creating new cells by pressing buttons you can use digital in #2 - send a trigger here and it will create a new cell, or several. There are several predetermined shapes that were chosen to work well with the classic rules, and, of course, you can CV control the shape itself by using the analog input #2. The new shape will be created at the coordinates specified by the analog inputs #3 and #4 - so you can CV control that too. The last 4 shapes are gliders - useful for repeatable actions.
* If you want something more drastic try digital input #3 - a trigger here will replace the current colony with a completely new randomly generated one. The density of the new colony is determined by the analog input #9. This can be useful for self playing patches - use the digital outputs #1 and 2 for this - this way it will keep going no matter what happens.
* Triggers to the digital inputs 5/6/7/8 will shift the colony left/right/up/down - Try plugging some of the digital outputs here!
* Instead of using the classic rules try your own - you can control them by using the analog inputs 5-8. To switch to CV rules you have to put the digital input #4 to the left position (you can use a gate or trigger here too for interesting effects). Analog inputs 5 and 6 control the minimum and maximum number of neighbours for a cell to be born, and number 7 and 8 control the min and max number of neighbours to survive. This is all about finding sweet spots as creating conditions for life can be tricky, but spend some time here and you can get some really crazy patterns, especially if you plug some of the analog outputs here, so that the game will control itself.
  
**Control page:**
* You can use the control page to adjust the outputs. To enter the control page press the two top leftmost buttons together. They'll be constantly lit up while you're on the control page so that you know where you are (the Game itself continues to run while you're on the control page).
* The top row lets you select between triggers and gates for the digital outputs. When it's lit it means it's set to gate, otherwise it's a trigger.
* The bottom row is reserved for v2, so nothing will happen if you press there.
* The area in between lets you control the CV range for the analog outputs for each column. To select a new range press any two buttons in that column and it will scale the voltage accordingly.
* To exit the page press the two top leftmost buttons again. When you exit the control page all of your settings are saved on the SD card, and they will get loaded automatically next time you use the sketch (or if you press the reset button). _not supported in the pre-alpha 1.1 release, grab the latest 1.1 from github instead if you want this_
  
**Final notes:**
* if you have a grid that supports varibrightness you will see cells getting dimmer as they get older
* tempo can be CV controlled (analog input 1) or it can be slaved to external clock - you need to modify your sketch or JSON for this!
* I recommend reading up on GoL to see how you can use different building blocks to have some control over your colony. But really it's all about playing with it - you'll get something crazy going very soon! 