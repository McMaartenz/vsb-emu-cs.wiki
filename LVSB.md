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

`ALOC` - 1<br>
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

`FREE` - 1<br>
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

`COUT` - 1<br>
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