[Return home](home)<br>
Are your drawing operations not showing up? Have you checked the color, and if you used the PUPD instruction?
***
[Requires enabling of the graphics option.](Engine-Options)

`PLINE start_x start_y end_x end_y`<br>
Draws a line from start x & y, to end x & y.<br>

`PCOL color`<br>
Sets the drawing color to the given color. Must be in hexadecimal format with prefix `0x`.<br>

`PRECT x y width height`<br>
Draws a rectangle at the given x & y, with the corresponding width and height.<br>

`PFRECT x y width height`<br>
Draws a filled rectangle at the given x & y, with the corresponding width and height.<br>

`PFILL color`<br>
Clears the screen with the given color. Must be in hexadecimal format with prefix `0x`.<br>

`PPX x y`<br>
Draws a pixel at x & y.<br>

`PUPD`<br>
Pushes pending drawing operations to the screen.<br>

`RES w h`<br>
Updates the screen resolution to the specified size.<br>

`PELP x y w h`<br>
Draws an ellipse specified by a bounding rectangle.<br>

`PFELP x y w h`<br>
Draws a filled ellipse specified by a bounding rectangle.<br>

`PCRV x y (...)`<br>
Draws a curve going through each point specified. Add as many points (x & y arguments) as you would like.<br>

`PCCRV x y (...)`<br>
Draws a closed curve going through each point specified, connecting the last point with the first. Add as many points (x & y arguments) as you would like.<br>

`PFCRV x y (...)`<br>
Draws a filled closed curve going through each point specified, filling the contents as well. Connecting the last point with the first. Add as many points (x & y arguments) as you would like.<br>

`PPY x y x2 y2 x3 y3 x4 y4 (...)`<br>
Draws a polygon at the specified coordinates. Add as many points (x & y arguments) as you would like. Amount of points should be a multiple of 3 + 1.<br>

`PFPY x y x2 y2 x3 y3 x4 y4 (...)`<br>
Draws a filled polygon at the specified coordinates. Add as many points (x & y arguments) as you would like. Amount of points should be a multiple of 3 + 1.<br>

`PIMG file x y`<br>
Draws the image of the specified file at the specified coordinates. 