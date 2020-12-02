# Extended Instructions
[Return home](home)

**To use extended mode, the code must first contain a** `[mode extended]` **notice.**<br>
_Should be placed on a line that will be executed, e.g. first line after_ `DEF main`


***
(r) equired
(o) ptional

1 **`FOR script times`** r-r<br>
2 **`FOR amount`** r<br>
1 Execute a script a certain amount of times.<br>
2 Executes instructions between this defined FOR and a later defined ENDF in the code, a certain amount of times.<br>

1 **`WHILE script compare_instruction value_1 value_2`** r-r-r-r<br>
2 **`WHILE compare_instruction value_1 value_2`** r-r-r<br>
1 Executes a script while the internal instruction compare values return true. Checks the statement before starting code.<br>
2 Executes instructions between this defined WHILE and a later defined ENDW in the code, while the statement is true. Checks the statement before starting code.<br>

1 **`DOWHILE script compare_instruction value_1 value_2`** r-r-r-r<br>
2 **`DOWHILE compare_instruction value_1 value_2`** r-r-r<br>
1 Executes a script while the internal instruction compare values return true. Checks the statement after starting code.<br>
2 Executes instructions between this defined DOWHILE and a later defined ENDDW in the code, while the statement is true. Checks the statement after starting code.<br>

**`SLEEP time`** r<br>
Sleeps the given time in milliseconds.<br>