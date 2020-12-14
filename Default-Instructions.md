[Return home](home)
***
## Notice
This page contains just the default instructions.<br>
[The extended instructions](Extended-Instructions) offer more features you may use.
***
## Variable syntax
`$A`&nbsp;&nbsp;&nbsp;&nbsp;where A is the name of the variable, case sensitive.<br>
* A variable requires a dollar sign '$' in front. The engine automatically replaces this with the contents of this variable when ever seen.<br>
* Some instructions *put out* data and need a place for it to be stored. In such case, the dollar sign '$' is omitted.<br>
By not providing the dollar sign '$' it will be considered a pointer to a variable.<br>
* Variable pointers should **only** be used for an argument that accepts one.<br>
Incorrectly using this syntax may result into it being parsed to text.

***
## Indenting code
```
DEF MAIN
--->NEW i
--->FOR 15
------->ADD i 1
------->PRINT $i
--->ENDF
ENDDEF
```
* Indenting code is fully supported and will not affect execution in any way.<br>
This is generally used for readability and to help convey the structure of a program to programmers.<br>
* Blank lines are fully ignored by the StreamReader and Engine.<br>
Refer to title [Engine messages](Extended-Instructions#Engine-messages)
* Comments are done with a semi-colon ';'.<br>
This line gets fully ignored by the engine. A comment should get its own line.

***
## Instruction syntax
`Opcode *Arg Arg ...`
* Opcode is the name of the instruction, often capitalized in code as a coding convention, but is essentially case insensitive.
* There are two types of arguments. The one that *accepts* and the one that *returns*.<br>
An argument that *accepts* requires input, that can either be a string, a variable, or a number.<br>
An argument that *returns* requires a variable pointer, to store data in. This argument is marked with an asterisk '*'.<br>
* An instruction may show multiple instructions below each other.<br>
This indicates there are more possible options. As alternative, parantheses around an argument may be used.
* Three dots included at the end means it doesn't matter how much arguments you may give it.

***
## Instructions

### String

`SIZE *length value`<br>
`SIZE *valueAndLength`<br>
Get the size of the value, and store it.

`SUBSTR *result input startIndex length`<br>
`SUBSTR *inputAndResult startIndex Length`<br>
Get the substring of input starting from an index continuing for a certain length, and store it.

`CHARAT *result input index`<br>
`CHARAT *inputAndResult index`<br>
Get the character of a string with index, and store it.

`TRIM *output input`<br>
Trim the input removing excess space between words, and store it.

`RPLC *output input oldValue newValue`<br>
`RPLC *inputAndOutput oldValue newValue`<br>
Replace any oldValue occurrence with newValue, and store it.

`COUNT *output input string`<br>
`COUNT *inputAndOutput string`<br>
Count how much times the string appears inside input, and store it.

`FIND *output input string`<br>
`FIND *inputAndOutput string`<br>
Find the index of the first occurrence of string inside input, and store it.

***
### System
`DEF methodName`<br>
Start the definition of a method. See `ENDDEF`.

`EDEF methodName`<br>
`ENDDEF methodName`<br>
Indicates the end of the definition of a method.

`HLT` <br>
Abort execution.

`RET (value)`<br>
Return to parent process. [A list of codes](Exit-Codes).

`KEY key`<br>
Detect if the key is pressed, and store the result in predefined variable `$_key`.

`DO method (...)`<br>
`CALL method (...)`<br>
Jump to the method and execute its contents, then return to this code. See `RET`.
[Extended mode](Extended-Instructions) offers the ability to send arguments to a method, accessible through the `@` variable prefix.

### Screen I/O
`PRINT text ...`<br>
Print text to the screen, with a newline included.

`OUT text ...`<br>
Print text to the screen, without a newline included.

`CLEAR (lines)`<br>
Clear the console buffer.

### Variables and data
`NEW *variableName (data) (| ...)`<br>
Create a new variable, default data is `0`<br>
Multiple variable declarations in one line are separated by a pipeline `|` where `*variableName (data)` is the declaration.
Example: `NEW a te | b | c | d qw`. Parsed data: a = "te", b = 0, c = 0, d = "qw". To escape pipeline, use quotes.

`SET *variableName newData`<br>
Set an existing variable to new data.

`DEL *variableName (...)`<br>
Removes listed variables.

`PUSH value`<br>
Push to the stack.

`POP *value`<br>
Pop value from the stack.

`QPUSH value`<br>
Enqueue to the queue.

`QPOP *value`<br>
Dequeue from the queue.

`ALOC allocationAmount`<br>
Allocate memory space. Default value is `0`.

`FREE freeAmount`<br>
Frees allocated memory space.

`SETM address value`<br>
Set an existing memory address to a new value.

`GETM *value address`<br>
Get the value of an existing memory address.

***
### Math functions
`ADD *result operandA operandB`<br>
`ADD *operandAndResult operandB`<br>
Add two values together and store the result.

`SUB *result operandA operandB`<br>
`SUB *operandAndResult operandB`<br>
Subtract two values and store the result.

`MUL *result operandA operandB`<br>
`MUL *operandAndResult operandB`<br>
Multiply two values together and store the result.

`DIV *result operandA operandB`<br>
`DIV *operandAndResult operandB`<br>
Divide two values and store the result.

`ROUND *result value digits`<br>
`ROUND *valueAndResult digits`<br>
Round a value at some digits and store the result.

`RAND *result lowerLimit higherLimit`<br>
Pick a random number between the set limits and store the result.

`ABS *result value`<br>
`ABS *resultAndValue`<br>
Get the absolute value and store the result.

`MIN *result valueA valueB`<br>
`MIN *valueAndResult valueB`<br>
Get the lowest number of the two, and store the result.

`MAX *result valueA valueB`<br>
`MAX *valueAndResult valueB`<br>
Get the highest number of the two, and store the result.

`COS *result value`<br>
`COS *valueAndResult`<br>
Degrees. Calculate the cosine of the value, and store the result.

`SIN *result value`<br>
`SIN *valueAndResult`<br>
Degrees. Calculate the sine of the value, and store the result.

`TAN *result value`<br>
`TAN *valueAndResult`<br>
Degrees. Calculate the tangent of the value, and store the result.

`ACOS *result value`<br>
`ACOS *valueAndResult`<br>
Degrees. Calculate the arccosine of the value, and store the result.

`ASIN *result value`<br>
`ASIN *valueAndResult`<br>
Degrees. Calculate the arcsine of the value, and store the result.

`ATAN *result value`<br>
`ATAN *valueAndResult`<br>
Degrees. Calculate the arctangent of the value, and store the result.

`LOG *result value`<br>
`LOG *valueAndResult`<br>
Calculate the logarithm of the value, and store the result.

`MATH_LN *result value`<br>
`MATH_LN *valueAndResult`<br>
Calculate the natural logarithm of the value, and store the result.

`EPOW *result value`<br>
`EPOW *valueAndResult`<br>
Calculate the e to the power of the value, and store the result.

`TENPOW *result value`<br>
`TENPOW *valueAndResult`<br>
Calculate 10 to the power of the value, and store the result.

`FLR *result value`<br>
Calculate the floor of the value, and store the result.

`CEIL *result value`<br>
Calculate the ceiling of the value, and store the result.

`SQRT *result value`<br>
Calculate the square root of the value, and store the result.

***
### Loop control and conditions

`IF (NOT) condition`<br>
Specifies a body of code that is ran if the condition results into a true.<br>Else jump to the `ELSE` statement (Or if it does not exist, `ENDIF`). See `ENDIF` and `ELSE`.

`ELSE`<br>
This specifies a body of code that is ran if the corresponding `IF` statement had a failed condition.<br>
After the body of IF is executed, it stumbles across the `ELSE` instruction, to which it automatically jumps to the `ENDIF`.

`ENDIF`<br>
Specifies the end of the `IF` statement.

`CMPR type valueA valueB`<br>
`CMP type valueA valueB`<br>
Compare the values using a compare type and store the result into predefined variable `$_cmpr`/`$_cmp`. See title Compare types.

***
### Conversions
`COLRGBTOHEX *result r g b`<br>
Calculate the hexadecimal number of an RGB color code, and store the result.

`TORAD *output input`<br>
`TORAD *inputAndOutput input`<br>
Convert degrees to radians, and store the result.

`TODEG *output input`<br>
`TODEG *inputAndOutput`<br>
Convert radians to degrees, and store the result.

***
### Graphics

Requires graphics to be enabled at start, or [manually](Engine-Options).

`SCREENPX x y color`<br>
Set a pixel at (x,y) on screen to a hexadecimal color.

`SCREENFILL color`<br>
Fill the screen with a hexadecimal color.

`SCREENLN x y a b color`<br>
Render a line from (x,y) to (a,b) with a hexadecimal color.

`SCREENOUT x y color text`<br>
Render text at (x,y) on screen with a hexadecimal color.

`SCREENREC x y a b color`<br>
Render a non-filled rectangle from (x,y) to (a,b) with a hexadecimal color.

`SCREENUPD`<br>
Update the screen with pending GPU operations.

***
## Predefined variables

`$_ww`<br>
Return window width.

`$_wh`<br>
Return window height.

`$_cmpr`<br>
`$_cmp`<br>
Return previous `CMPR`/`CMP` instruction output, default is false.

`$_projtime`<br>
Return time elapsed since program start.

`$_projid`<br>
Return 0, project ID is not supported since we are not working inside a Scratch environment.

`$_user`<br>
Return `*guest` since username is not supported since we are not working inside a Scratch environment.

`$_ver`<br>
Return latest supported VSB version.

`$_mx`<br>
Return X position of the mouse.

`$_my`<br>
Return Y position of the mouse.

`$_md`<br>
Currently not working inside Maartanic.

`$_ask`<br>
Ask for user input in the console window and return.

`$_ret`<br>
Return the returned code/value of the child process.

`$_key`<br>
Return the value the `KEY` instruction returned.

`$_redraw`<br>
Return if a program should redraw its contents, true by default until `REDRAWOK` is called.

`$_graphics`<br>
Return if graphics mode is enabled.

`$_thour`<br>
Return current hour.

`$_tminute`<br>
Return current minute.

`$_tsecond`<br>
Return current second.

`$_tyear`<br>
Return current year.

`$_tmonth`<br>
Return current month. (Int32 value)

`$_tdate`<br>
Return day of month. (date, Int32 value)

`$_tdow`<br>
Return day of week. (Int32 value)

***

## Compare types

EQL / E<br>
Equality check between A and B

NEQL / NE<br>
Inequality check between A and B

G<br>
If A greater than B

NG<br>
If A not greater than B

GE<br>
If A greater than or equal to B

NGE<br>
If A not greater than or equal to B

L<br>
If A less than B

NL<br>
If A not less than B

LE<br>
If A less than or equal to B

NLE<br>
If A not less than or equal to B
***
### Bitwise operations on 1 bit
Works on one value, not 111 and 010 for instance.<br><br>

OR<br>
A or B

AND<br>
A and B

XOR<br>
A xor B

XNOR<br>
A xnor B

NOR<br>
A nor B

NAND<br>
A nand B