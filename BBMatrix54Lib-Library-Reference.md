The BBMatrix54Lib library is an Arduino library that allows the [BBMatrix54 device](https://github.com/mtejada11/BBMatrix54/blob/master/README.md) to be programmed with higher level methods/functions than the Arduino `digitalWrite` and `digitalRead` functions. This library includes functionality to clear the display, light up pixels, draw lines, draw text and scroll the display. The library also includes functionality to use the buttons.

To use the this library in an Arduino .ino sketch, add the following line at the top of the sketch:

`#include "BBMatrix54.h"`

# Installation in Arduino IDE

To install this library in the Arduino IDE:
1. Download [BBMatrix54Lib.zip](https://github.com/mtejada11/BBMatrix54/blob/master/Lib/BBMatrix54Lib.zip?raw=true) from this repository
2. In Arduino IDE, go to **Sketch**  >  **Include Library**  >  **Add .ZIP Library...**
3. Find downloaded file and press OK

# Class Display

Class that abstracts the BBMatrix54 LED matrix as a display, with methods/functions to clear the display, draw pixels, draw horizontal or vertical lines and draw text.

## Public Methods

| Method | Description |
| --- | --- |
| `Setup` | `void Setup(byte numCols, byte numRows)` <br> Initializes a `Display` object. This method must be called first. Internally, this method calls the Arduino `pinMode(...,OUTPUT)` function for all row and column control lines of the LED matrix. Arduino pins D9, D8, A3, A4 are used to enable the LED matrix rows, and pins D2, D3, D4, D5, D6 are used to drive the LED matrix columns. |
| `Clear` | `void Clear()` <br> Clears the LED matrix by turning off all LEDs. |
| `SetPixel` | `byte SetPixel(byte x, byte y, byte c = 1)` <br> Turns LED at position `(x,y)` on or off. If `c` is omitted as in `SetPixel(x,y)`, the LED is turned on. To turn an LED off, use `SetPixel(x,y,0)`. Return value is the value the display buffer byte after change. |
| `hLine` | `void hLine(byte y, byte x1 = 255, byte x2 = 255)` <br> Turns LEDs on in a horizontal line at vertical position `y`. If `x1` and `x2` are omitted as in `hLine(y)`, the entire row of LEDs is turned on. Parameter `x1` indicates starting *x* coordinate, and parameter `x2` indicates ending *x* coordinate. For `x1` and `xy2`, value `255` indicates absent value. |
| `vLine` | `void vLine(byte x, byte y1 = 255, byte y2 = 255)` <br> Turns LEDs on in a vertical line at horizontal position `x`. If `y1` and `y2` are omitted as in `vLine(x)`, the entire column of LEDs is turned on. Parameter `y1` indicates starting *y* coordinate, and parameter `y2` indicates ending *y* coordinate. For `y1` and `y2`, value `255` indicates absent value. |
| `hShift` | `void hShift(byte dir = 0, bool wrap = false)` <br> Shifts entire image in LED matrix horizontally by one pixel. If `dir` and `wrap` are omitted, image is shifted left by one pixel without wrapping. Parameter `dir` indicates left shift with `0` and right shift with `1`. Parameter `wrap` indicates wrapping around of image with `true`, otherwise pixels are not wrapped around when shifting. |
| `vShift` | `void vShift(byte dir = 0, bool wrap = false)` <br> Shifts entire image in LED matrix vertically by one pixel. If `dir` and `wrap` are omitted, image is shifted up by one pixel without wrapping. Parameter `dir` indicates upward shift with `0` and downward shift with `1`. Parameter `wrap` indicates wrapping around of image with `true`, otherwise pixels are not wrapped around when shifting. |

## Public Members

| Member| Description |
| --- | --- |
| `numCols` | `byte numCols` <br> Number of columns that LED matrix has been initialized for. |
| `numRows` | `byte numRows` <br> Number of rows that LED matrix has been initialized for. |

## Additional Public Methods

| Method | Description |
| --- | --- |
| `SetByte` | `void SetByte(byte x, byte bits)` <br> Sets a full byte of bit values in `bits` at column `x` of the LED matrix. This method is used by `class TextDisplay` to copy the 3x4 dot-matrix font patterns to the LED matrix. |
| `MakeBit` | `static byte MakeBit(byte y)` <br> Returns a byte value with a single bit set at the position corresponding to y coordinate `y`. This method is used by `class Laser` of the Space Invaders game to create a bit mask for collision detection between the pixels of the firing laser and of the advancing aliens. |
| `SetSlowdown` | `void SetSlowdown(byte factor)` <br> Sets a factor by which to slow down the multiplexing of the LED matrix rows. By default, the LED matrix row multiplexing runs at its maximum rate. If `factor` is set to `2`, then it is slowed down by a factor of 2, and so on. This is useful for demonstration purposes. |

# Class Buttons

Class that simplifies the use of the pushbuttons on the BBMatrix54 board. 

## Public Constants

| Constant | Description |
| --- | --- |
| `BTN1` | Left button on BBMatrix54 board. |
| `BTN2` | Right Button on BBMatrix54 board. |

## Public Methods

| Method | Description |
| --- | --- |
| `Setup` | `void Setup()` <br> Initializes a `Buttons` object. This method/function must be called first. Internally, this method calls the Arduino `pinMode(...,INPUT)` function for three button input pins. Arduino pins A0 and A5 are used for button input. |
| `BtnPressed` | `bool BtnPressed(byte i)` <br> Returns `true` if button `i` has been pressed. Internally, the state of the pressed buttons is saved, and a value of `true` will be returned only if the button has already been released. A value of `false` will be returned if a button is not being pressed or if it is being pressed but has not yet been released. |
| `BtnDown` | `bool BtnDown(byte i)` <br> Returns `true` if button `i` is being pressed down and `false` if the button is not being pressed. |

# Class TextDisplay

Class to write text characters to the LED matrix, with methods/functions to display static or scrolling text.

## Public Methods

| Method | Description |
| --- | --- |
| Constructor | `TextDisplay(Display& display)` <br> Constructor that creates and initializes a `TextDisplay` object. The argument `display` is used to pass in a `Display` object through which the text will be drawn. |
| `DisplayText` | `void DisplayText(String s, int pos = 0)` <br> This method/function displays the text string `s` on the LED matrix starting at column position `pos`. |
| `DisplayTextCentered` | `void DisplayTextCentered(String s)` <br> This method/function displays the text string `s` on the LED matrix. The text is centered on the LED matrix. |
| `ScrollText` | `void ScrollText(String s, int counter)` <br> This method/function displays the text string `s` on the LED matrix as a scrolling text display. This method/function should be called repeatedly while incrementing the value of `counter` in order to scroll the text. When the value of `counter` is 0, the text will be just outside the right edge of the LED matrix. Incrementing `counter` by 1 scrolls the text display to the left by 1 pixel. |
| `GetWidth` | `int GetWidth(String s)` <br> Returns the width of the text string `s` in pixels. |
| `GetScrollWidth` | `int GetScrollWidth(String s)` <br> Returns the total width in pixels the required for stepping the scrolling text string of text string `s` when using `ScrollText`. |