# Hardware Design
* Matrix LEDs are driven one row at a time, with outputs D6, D5, D4, D3, D2 driving each column of LEDs
* Matrix rows are disabled by driving the corresponding D9, D8, A4, A3 outputs to HIGH
* Although not optimal, all the LEDs on one row share the same 220Ω resistor
* Button 1 has 10kΩ pull-down resistor and reads HIGH from 3V3 pin when pressed
* Button 2 uses internal 20kΩ pull-up resistor and reads LOW from GND pin when pressed

# Software Design
* Program code does not need to drive the individual LEDs. The `Display` object class creates a pixel buffer and sets up an interrupt handler routine to drive the LEDs
* Arduino interrupt timer2 is used to switch between matrix rows every ~3.9 ms
* The `Buttons` object class provides uniform access to buttons 1 and 2
* The `TextDisplay` object class can display 4x3 dot matrix alphanumeric characters