[Return home](home)
***
**[Requires enabling of the extended mode option.](Engine-Options)**<br>

## Predefined variables

`$_pask`<br>
Returns user input from a messagebox. Requires graphics option enabled.<br>

`$_maartanic`<br>
Returns whether or not the code is ran in the Maartanic engine.<br>

`$_istype`<br>
Returns the output of the `ISTYPE` instruction.

`$_pconf`<br>
Returns user confirmation from a messagebox. Requires graphics option enabled.<br>

`$_focus`<br>
Returns whether or not the console or display window is focused.<br>

`$_time`<br>
Return time elapsed since program start. Shorter version of `$_projtime`.

`$_pw`<br>
Return console window width, or display window width when graphics are enabled.

`$_ph`<br>
Return console window height, or display window height when graphics are enabled.

`$_scrw`<br>
Return screen width.

`$_scrh`<br>
Return screen height.

***
## Advanced variable syntax
Adding onto the `$` syntax, we have a *memory* address, an *indexer*, and a *parameter*.<br>

Briefly explained:<br>
* `#A` *(memory accessor)*<br>Return value at memory address of A&emsp;&#8594;&emsp;*Memory address indexing starts from 0.*
* `%B.A` *(string indexer)*<br>Return character at index B of value A.
* `@A` *(parameter accessor)*<br>Return parameter nr. A given from parent method. See `DO`/`CALL`

***
## Instructions

### Loop control
1 `FOR script times`<br>
2 `FOR times`<br>
1 Execute a script a certain amount of times.<br>
2 Executes instructions between this defined FOR and a later defined ENDF in the code, a certain amount of times.<br>

1 `WHILE script compare_instruction value_1 value_2`<br>
2 `WHILE script case`<br>
3 `WHILE compare_instruction value_1 value_2`<br>
4 `WHILE case`<br>
1 Executes a script while the internal instruction compare values return true. Checks the statement before starting code.<br>
2 Executes a script as long as case is true.<br>
3 Executes instructions between this defined `WHILE` and a later defined ENDW in the code, while the statement is true. Checks the statement before starting code.<br>
4 Executes instructions between this defind `WHILE` and a later defined `ENDW` in the code, while the case is true.<br>

1 `DOWHILE script compare_instruction value_1 value_2`<br>
2 `DOWHILE script case`<br>
3 `DOWHILE compare_instruction value_1 value_2`<br>
4 `DOWHILE case`<br>
1 Executes a script while the internal instruction compare values return true. Checks the statement after starting code.<br>
2 Executes a script as long as case is true.
3 Executes instructions between this defined `DOWHILE` and a later defined ENDDW in the code, while the statement is true. Checks the statement after starting code.<br>
4 Executes instructions between this defined `DOWHILE` and a later defined ENDDW in the code, while the statement is true.<br>

`BREAK`<br>
Break outside of a loop. Must be used inside of a loop.<br>

`CONTINUE`<br>
Skip the rest inside of the loop and continue on the next iteration of the loop. Must be used inside of a loop.<br>

`USING variable (data)`<br>
Make a scope where a variable is available in. When `ENDU` is reached, it reaches the end of the `USING` statement. It automatically disposes the variable for you.

***
### System
`SLEEP time`<br>
Sleeps the given time in milliseconds. Can be interrupted by another thread.<br>

`CONMODE hide|show` Requires [real mode](Real-Mode).<br>
Hides or shows the console depending on the input. Invalid input defaults into show. Exiting extended mode shows the console again.<br>

`REALMODE condition`<br>
Enables or disables the real mode. Enabling requires explicit confirmation from user. [Real mode](Real-Mode) is dangerous.

`CLP text` Requires [real mode](Real-Mode).<br>
Sets clipboard to the text.<br>

`NOP`<br>
Does nothing (No OPeration).<br>

`TRY`<br>
Specifies a body that should be protected from runtime errors. On an exception, it jumps to the corresponding `CATCH` instruction of the try...catch statement.<br>
After the TRY statement succeeded or not, it jumps to the corresponding `ENDT` instruction of the try...catch statement.
<br>A `TRY` body has the structure of `TRY` ... `CATCH` ... `ENDT`.<br>
[Event codes that will appear.](Event-Codes)

`ERR code message`<br>
Raise an exception, code must be an [event code](Event-Code).

`EXTCALL file entryPoint (...)`<br>
Call an external function from the specified file. Allows for optional arguments to be given at the end.

***
### String
1 `CASEU variable input`<br>
2 `CASEU variable`<br>
1 Sets the given variable to the uppercase version of input.<br>
2 Sets the given variable to the uppercase version of itself.<br>

1 `CASEL variable input`<br>
2 `CASEL variable`<br>
1 Sets the given variable to the lowercase version of input.<br>
2 Sets the given variable to the lowercase version of itself.<br>

***
### Graphics
[Moved](Graphics-Instructions)

***
### Conversions
1 `TOBIN variable integer`<br>
2 `TOBIN variable`<br>
1 Converts an Int32 to binary, to then be stored inside the variable.<br>
2 Converts the contents of the variable (Int32) to binary, and stores it inside of that.<br>

1 `BINTOINT variable integer`<br>
2 `BINTOINT variable`<br>
1 Converts a binary value to Int32, to then be stored inside the variable.<br>
2 Converts the contents of the variable (binary) to Int32, and stores it inside of that.<br>

`RGBTOHEX *result r g b`<br>
Converts an RGB code to hexadecimal, to then be stored inside the variable.<br>

`HEXTORGB *r *g *b hex`<br>
Converts a hexadecimal code to RGB, to then be stored inside each variable, respectively.<br>

`ISTYPE T value`<br>
Tests if value is a type of T, to then be stored whether or not it is inside `$_istype`.<br>
T must either be: int, int32, uint, uint32, bool, double, float, byte, char.<br>

***
### Coordinates

`IINS *result x y rec_x rec_y rec_w rec_h`<br>
Is INSide. Checks if the coordinates x and y are inside the specified rectangle, to then be stored in the result.<br>

`IINSI *result x y rec_x rec_y rec_w rec_h`<br>
Is INSide Inclusive. Checks if the coordinates x and y are inside the specified rectangle, to then be stored in the result. Borders of rectangle included, unlike `IINS` instruction.<br>

`ININS *result x y rec_x rec_y rec_w rec_h`<br>
Is Not INSide. Checks if the coordinates x and y are **not** inside the specified rectangle, to then be stored in the result.<br>

`ININSI *result x y rec_x rec_y rec_w rec_h`<br>
Is Not INSide Inclusive. Checks if the coordinates x and y are **not** inside the specified rectangle, to then be stored in the result. Borders of rectangle included, unlike `ININS` instruction.<br>

`RECTCH *result x y w h x2 y2 w2 h2`<br>
Check whether or not the two specified rectangles are touching each other, to then be stored inside the result.<br>

`DIST *result x y x2 y2`<br>
Calculate the distance between point (x, y) and (x2, y2) with float, to then be stored inside the result.<br>

`MIDPNT *resx *resy x y x2 y2`<br>
Calculate the midpoint between point (x, y) and (x2, y2) with float, to then be stored inside the result x & y.<br>