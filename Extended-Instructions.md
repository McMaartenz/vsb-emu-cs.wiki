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
2 Executes instructions between this defined FOR and a later defined ENDFOR in the code, a certain amount of times.<br>

**`WHILE script compare_instruction value_1 value_2`** r-r-r-r<br>
Executes a script while the internal instruction compare values return true. Checks the statement before starting code.<br>

**`DOWHILE script compare_instruction value_1 value_2`** r-r-r-r<br>
Executes a script while the internal instruction compare values return true. Checks the statement after starting code.<br>