# Extended Instructions
[Return home](home)

**To use extended mode, the code must first contain a** `[mode extended]` **notice.**<br>
More explanation: [At this page](Engine-Options)


***
## Predefined variables

**`$_pask`**<br>
Returns user input from a messagebox.<br>

***
## Instructions

### Loop control
1 **`FOR script times`**<br>
2 **`FOR times`**<br>
1 Execute a script a certain amount of times.<br>
2 Executes instructions between this defined FOR and a later defined ENDF in the code, a certain amount of times.<br>

1 **`WHILE script compare_instruction value_1 value_2`**<br>
2 **`WHILE compare_instruction value_1 value_2`**<br>
1 Executes a script while the internal instruction compare values return true. Checks the statement before starting code.<br>
2 Executes instructions between this defined WHILE and a later defined ENDW in the code, while the statement is true. Checks the statement before starting code.<br>

1 **`DOWHILE script compare_instruction value_1 value_2`**<br>
2 **`DOWHILE compare_instruction value_1 value_2`**<br>
1 Executes a script while the internal instruction compare values return true. Checks the statement after starting code.<br>
2 Executes instructions between this defined DOWHILE and a later defined ENDDW in the code, while the statement is true. Checks the statement after starting code.<br>

**`BREAK`**<br>
Break outside of a loop. Must be used inside of a loop.<br>

**`CONTINUE`**<br>
Skip the rest inside of the loop and continue on the next iteration of the loop. Must be used inside of a loop.<br>
***
### System
**`SLEEP time`**<br>
Sleeps the given time in milliseconds. Can be interrupted by another thread.<br>

**`CONMODE hide|show`**<br>
Hides or shows the console depending on the input. Invalid input defaults into show. Exiting extended mode shows the console again.<br>
***
### String functions
1 **`CASEU variable input`**<br>
2 **`CASEU variable`**<br>
1 Sets the given variable to the uppercase version of input.<br>
2 Sets the given variable to the uppercase version of itself.<br>

1 **`CASEL variable input`**<br>
2 **`CASEL variable`**<br>
1 Sets the given variable to the lowercase version of input.<br>
2 Sets the given variable to the lowercase version of itself.<br>
***
### Graphics functions
**[Requires enabling.](Engine-Options)**<br>
**`PLINE start_x start_y end_x end_y`**<br>
Draws a line from start x & y, to end x & y.<br>

**`PCOL color`**<br>
Sets the drawing color to the given color. Must be in hexadecimal format, without prefix (e.g. '#' or '0x').<br>

**`PRECT x y width height`**<br>
Draws a rectangle at the given x & y, with the corresponding width and height.<br>

**`PFILL color`**<br>
Clears the screen with the given color. Must be in hexadecimal format, without prefix (e.g. '#' or '0x').<br>

**`PPX x y`**<br>
Draws a pixel at x & y.<br>

**`NOP`**<br>
Does nothing (No OPeration).<br>
***
### Conversions
1 **`TOBIN variable integer`**<br>
2 **`TOBIN variable`**<br>
1 Converts an INT32 to binary, to then be stored inside the variable.<br>
2 Converts the contents of the variable (INT32) to binary, and stores it inside of that.<br>

1 **`BINTOINT variable integer`**<br>
2 **`BINTOINT variable`**<br>
1 Converts a binary value to INT32, to then be stored inside the variable.<br>
2 Converts the contents of the variable (binary) to INT32, and stores it inside of that.<br>