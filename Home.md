# Origin
Found someone selling an old LED grid panel (32 x 120 = 3,840 LEDs) for around $30 and thought that it might be a good idea to experiment with. Unfortunately it had only a few of the related boards and no power supply. It was made up of 6 sub-panels with each sub-panel made up of 2 rows of 8x8 LED grids (5 grids per row).

<img src="../images/20200706_230201.jpg" width="150">

# Early Investigation
My first attempt was to try to determine if I could get the control board working. After taking it apart I was really surprised to see that it contained an entire i386 CPU along with a PLD device. If I could get this board to work the process may have been simple. However it used non-standard power connectors and a bunch of interface cables that seemed extremely proprietary.

<img src="../images/20200705_145132.jpg" width="150">

Realizing that it was too much effort to work with a legacy i386 I decided to try to get it to work with an Arduino first and then porting it to a Linux kernel driver for the Raspberry Pi.

# Reverse engineering the panel
Taking the panel apart revealed some very interesting 90s TTL discrete components and the datasheets were pretty easy to find:

* 1 x CD4514BCN S9848AD (24 pin) 4-Bit Latches / 4-to-16 Line Decoders
* 5 x TOSHIBA TB62705CP 9816K (16 pin) 8-bit Shift Register, Latches & Constant Current Drivers
* 1 x SN74LS245N (20 pin) Octal Bus Transceivers with 3-state outputs (8-bit)
* 1 x DM7417N (14 pin) Hex Buffers with High Voltage Open Collector Outputs
* 1 x TCM680 (8 pin) 5v to +-10v voltage converter

From this parts list it was pretty obvious what was going on. The 4-16 line decoder was for row addressing and the shift registers were for column addressing. With the data sheet and a multi-meter it was not too much effort to trace the lines and determine the pinouts for the connectors on the panels.

<img src="../images/20200706_231554.jpg" width="300">

The pinouts were:
* 1,2,3,4: inputs to the 4-16 line decoder
* 5: Shift Register Serial In
* 11: Shift Register Clock
* 13: Shift Register Latch
* 15: Shift Register Enable
* 6,8,10,12,14,16,18,20: GND

With this information it was not too much effort to write some Arduino firmware to display an image. Also added an I2C interface to act as a spectrum analyzer when hooked up to the Raspberry Pi on which FFT analysis was running with NumPy.

Was quite satisfying replacing an entire i386 control board with an Arduino :)

<img src="../images/20200705_145731.jpg" width="300">

<img src="../images/20200706_231122.jpg" width="300">

# Source Code
Since the Arduino code was mainly a proof of concept it is very messy and hopefully I find time to pretty up the next phase of porting this to a Linux kernel driver.