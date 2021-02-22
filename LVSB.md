[Return home](home)
***
## LVSB

LVSB (Light Visual Scratch Basic) is a light version of the VSB Engine. It is more similar to Assembly, and still in the making.<br>
*Maartanic Engine only supports Visual Scratch Basic, and not the light variant. This is merely a documentation. This work-in-progress project may be found [here](https://scratch.mit.edu/projects/490528542/). Advised to view with TurboWarp, project is not shared at the moment.*

## Syntax

You write an opcode down, and **add** the corresponding amount of lines the instruction requires. These are the arguments.

<details>
<summary>Example</summary>
Allocate 5 new memory spaces

```asm
ALOC
~5
```

</details>

With that out of the way, your arguments have prefixes. Each prefix has a different meaning. `~` is for a literal value.<br>
Here is a list of available prefixes, do not forget to add them!

* `~` Used for literal values, anything can be put after this.
* `#` Used for memory space, must be above 0 and not higher than the allocated memory.

## Instructions

`Opcode` - Arguments required<br>
Instruction description
<details>
<summary>Example</summary>
Code description

```asm
OPCODE
~1
#14
```
</details>

***

`ALOC` - 1 :: X<br>
Allocate X memory spaces to be used later inside operations.
<details>
<summary>Example</summary>
Allocates 5 memory spaces, initialized with `0`.

```asm
ALOC
~5
```
</details>

***

`FREE` - 1 :: X<br>
Free X memory spaces.
<details>
<summary>Example</summary>
Frees the last 127 memory spaces

```asm
FREE
~127
```
</details>

***

`HLT` - 0<br>
Halts program.
<details>
<summary>Example</summary>
Halt the program. The next `FREE` instruction will not be executed, and 5 memory spaces will not be freed.

```asm
HLT
FREE
~5
```
</details>

***

`COUT` - 1 :: text<br>
Console OUT, print to the system console.
<details>
<summary>Example</summary>
Print Hello world! to the screen.

```asm
COUT
~Hello world!
```
</details>

***

`MOV` - 2 :: memory address to store to; what to store<br>
Store to a memory address.
<details>
<summary>Example</summary>
Set memory space 1 to data inside memory 5. (Copy data from #5 to #1)

```asm
MOV
~1
#5
```
</details>

***

`SUB` - 3 :: destination; x; y<br>
DEST ← (X - Y)
<details>
<summary>Example</summary>
Subtract 5 from 4, put result in #2 and print to the screen.

```asm
SUB
~2
~4
~5
COUT
#2
```
</details>

***

`ADD` - 3 :: destination; x; y<br>
DEST ← (X + Y)
<details>
<summary>Example</summary>
Add 8 to 16, put result in #127 and print to the screen.

```asm
ADD
~127
~16
~8
COUT
#127
```
</details>

***

`DIV` - 3 :: destination; x; y<br>
DEST ← floor(X / Y) ***Integer division***
<details>
<summary>Example</summary>
Divide 16 by 7 and store in #63, then print it.

```asm
DIV
~63
~16
~7
COUT
#63
```
</details>

***

`FDIV` - 3 :: destination; x; y<br>
DEST ← (X / Y) ***Floating point division***
<details>
<summary>Example</summary>
Divide 4 by 53 and store in #1, then print it.

```asm
FDIV
~1
~4
~53
COUT
#1
```
</details>

***

`MUL` - 3 :: destination; x; y<br>
DEST ← floor(X * Y) ***Integer multiplication***
<details>
<summary>Example</summary>
Multiply 42 with 3 and store in #3221.

```asm
MUL
~3221
~42
~3
```
</details>

***

`FMUL` - 3 :: destination; x; y<br>
DEST ← (X * Y) ***Floating point multiplication***
<details>
<summary>Example</summary>
Multiply 10.0 with 3.14159 and store in #255.

```asm
FMUL
~255
~10
~3.14159
```
</details>

***

`SQRT` - 2 :: destination; x<br>
DEST ← floor( sqrt(X) ) ***Integer***
<details>
<summary>Example</summary>
Put square root of 25 in #4

```asm
SQRT
~4
~25
```
</details>

***

`FSQRT` - 2 :: destination; x<br>
DEST ← sqrt(X) ***Floating point***
<details>
<summary>Example</summary>
Put square root of 23 inside #3

```asm
FSQRT
~3
~23
```
</details>

***

`FLR` - 2 :: destination; x<br>
DEST ← floor(X)
<details>
<summary>Example</summary>
Put floor of 33.9299 in memory address stored in #3.

```asm
FLR
#3
~33.9299
```
</details>

***

`CEIL` - 2 :: destination; x<br>
DEST ← ceil(X)
<details>
<summary>Example</summary>
Put ceiling of 2.71828 in memory address stored in #8

```asm
CEIL
#8
~2.71828
```
</details>

***

`ABS` - 2 :: destination; x<br>
DEST ← abs(X)
<details>
<summary>Example</summary>
Put absolute value of -31 in #49

```asm
ABS
~49
~-31
```
</details>

***

`JMP` - 1 :: address<br>
Set program counter to given address
<details>
<summary>Example</summary>
Jumps to the first line of the code.

```asm
JMP
~1
```
</details>

***

`JZ` - 2 :: address, data<br>
Set program counter to given address, if the given data is 0.
<details>
<summary>Example</summary>
Jumps to the first line of the code, if #2 is 0.

```asm
JZ
~1
#2
```
</details>

***

`JNZ` - 2 :: address, data<br>
Set program counter to given address, if the given data is not 0.
<details>
<summary>Example</summary>
Jumps to the third line of the code, if #1 is not 0.

```asm
JNZ
~3
#1
```
</details>

***

`RJMP` - 1 :: address<br>
Set program counter to address relative to current program counter.
<details>
<summary>Example</summary>
Jumps to the first line of the code.

```asm
RJMP
~1
```
</details>

***

`RJZ` - 2 :: address, data<br>
Set program counter to given address relative to current, if the given data is 0.
<details>
<summary>Example</summary>
Jumps seven lines forward, if #2 is 0.

```asm
RJZ
~7
#2
```
</details>

***

`RJNZ` - 2 :: address, data<br>
Set program counter to given address relative to current, if the given data is not 0.
<details>
<summary>Example</summary>
Jumps seventeen lines backwards, if #1 is not 0.

```asm
RJNZ
~-17
#1
```
</details>

***

`CIN` - 1 :: address<br>
Console IN, acquire text from the system console.
<details>
<summary>Example</summary>
Store user input inside memory address 16

```asm
CIN
~16
```
</details>

***

`INC` - 1 :: address<br>
Increment the given memory address.
<details>
<summary>Example</summary>
Increment #15

```asm
INC
~15
```
</details>

***

`DEC` - 1 :: address<br>
Decrement the given memory address.
<details>
<summary>Example</summary>
Decrement #63

```asm
DEC
~63
```
</details>

***

`JE` - 3 :: address, x, y<br>
Jump to the given address if X == Y.
<details>
<summary>Example</summary>
Jump to L14 if #1 is 0.

```asm
JE
~14
#1
~0
```
</details>

***

`RJE` - 3 :: address, x, y<br>
Jump to the given address relative to the current if X == Y.
<details>
<summary>Example</summary>
Jump fourteen lines forward if #1 is 1337.

```asm
RJE
~14
#1
~1337
```
</details>

***

`JNE` - 3 :: address, x, y<br>
Jump to the given address if X != Y.
<details>
<summary>Example</summary>
Jump to L12 if #6 is 3.14159.

```asm
JNE
~12
#6
~3.14159
```
</details>

***

`RJNE` - 3 :: address, x, y<br>
Jump to the given address relative to the current if X != Y.
<details>
<summary>Example</summary>
Jump twenty-five lines forward if #3 is 2017.

```asm
RJNE
~25
#3
~2017
```
</details>

***

`JA` - 3 :: address, x, y<br>
Jump to the given address if X > Y
<details>
<summary>Example</summary>
Jump to L4 if #32 is greater than 3.1.

```asm
JA
~4
#32
~3.1
```
</details>

***

`RJA` - 3 :: address, x, y<br>
Jump to the given address relative to the current if X > Y.
<details>
<summary>Example</summary>
Jump back 6 lines if 1 is greater than 2020.

```asm
RJA
~-6
~1
~2020
```
</details>

***

`JAE` - 3 :: address, x, y<br>
Jump to the given address if X >= Y
<details>
<summary>Example</summary>
Jump to L325 if #32 is greater than or equal to #130

```asm
JAE
~325
#32
#130
```
</details>

***

`RJAE` - 3 :: address, x, y<br>
Jump to the given address relative to the current if X >= Y.
<details>
<summary>Example</summary>
Jump forward 644 lines if #431 is greater than or equal to #12.

```asm
RJAE
~644
#431
#12
```
</details>

***

`JB` - 3 :: address, x, y<br>
Jump to the given address if X < Y
<details>
<summary>Example</summary>
Jump to L325 if #32 is less than or equal to #130

```asm
JB
~325
#32
#130
```
</details>

***

`RJB` - 3 :: address, x, y<br>
Jump to the given address relative to the current if X < Y.
<details>
<summary>Example</summary>
Jump forward 644 lines if #431 is less than #12.

```asm
RJB
~644
#431
#12
```
</details>

***

`JBE` - 3 :: address, x, y<br>
Jump to the given address if X <= Y
<details>
<summary>Example</summary>
Jump to L325 if #32 is less than or equal to #130

```asm
JBE
~325
#32
#130
```
</details>

***

`RJBE` - 3 :: address, x, y<br>
Jump to the given address relative to the current if X <= Y.
<details>
<summary>Example</summary>
Jump forward 644 lines if #431 is less than or equal to #12.

```asm
RJBE
~644
#431
#12
```
</details>

***

`JP` - 2 :: address, x<br>
Jump to the given address if X is positive. (X > 0)
<details>
<summary>Example</summary>
Jump to 125 if #36 is positive.

```asm
JP
~125
#36
```
</details>

***

`RJP` - 2 :: address, x<br>
Jump to the given address relative to the current if X is positive. (X > 0)
<details>
<summary>Example</summary>
Jump forward 101 lines if #54 is positive.

```asm
RJP
~101
#54
```
</details>

***

`JN` - 2 :: address, x<br>
Jump to the given address if X is negative(X < 0)
<details>
<summary>Example</summary>
Jump to 12 if #366 is negative.

```asm
JN
~12
#366
```
</details>

***

`RJN` - 2 :: address, x<br>
Jump to the given address relative to the current if X is negative.(X < 0)
<details>
<summary>Example</summary>
Jump forward 123 lines if #542 is negative.

```asm
RJN
~123
#542
```
</details>

***

`PUSH` - 1 :: x<br>
Push X to the stack.
<details>
<summary>Example</summary>
Pushes #33 to the stack

```asm
PUSH
#33
```
</details>

***

`POP` - 1 :: x<br>
Pop from the stack, store in #X.
<details>
<summary>Example</summary>
Pop from the stack and store it in #11.

```asm
POP
~11
```
</details>

***

`PEEK` - 1 :: x<br>
Peek from the stack, store in #X. Does not pop.
<details>
<summary>Example</summary>
Peek from the stack and store it in #35.

```asm
PEEK
~35
```
</details>

***

`RND` - 3 :: address, X, Y<br>
Store a random number between X and Y into address
<details>
<summary>Example</summary>
Generate a random number between #2 and #3 and store inside #1

```asm
RND
~1
#2
#3
```
</details>

***

`RD` - 2 :: address, X<br>
Round X and store inside given address
<details>
<summary>Example</summary>
Rounds 3.14159 to 3 and stores inside #5

```asm
RD
~5
~3.14159
```
</details>

***

`RDD` - 3 :: address, X, Y<br>
Round X and keep Y digits after the point and store inside given address
<details>
<summary>Example</summary>
Rounds 2.71828 to 2.72 and stores inside #6

```asm
RDD
~6
~2.71828
~2
```
</details>