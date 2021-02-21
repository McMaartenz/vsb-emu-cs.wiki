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