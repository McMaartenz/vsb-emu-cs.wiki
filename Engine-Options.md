[Return home](home)
***
## Syntax
`[option state]`<br>
<b>option</b>: The option we are changing.<br>
<b>state</b>: The state to update the option to.<br>

An engine option <b>must</b> be placed inside code that will be run.<br>
For instance, right after entry point `DEF main`.

```
DEF main
    ; This will run
    [mode extended]
    PRINT "Hello World from extended mode!"
```

Wrong usage:
```
; Entry point is the main method, therefore this does not get executed.
[mode extended]
DEF main
    PRINT "Hello World from extended mode!"
```
***
## Engine options
`mode extended|vsb`<br>
extended: enable [extended instructions](Extended-Instructions).<br>
vsb: disable extended instructions and enable VSB compatibility.<br><br>
`graphics enable|disable`<br>
enable: enables a window with graphics support.<br>
disable: disables the window and graphics support.<br><br>