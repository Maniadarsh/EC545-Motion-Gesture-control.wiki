Welcome to the EC545-Motion-Gesture-control wiki!
# Lab Resource
ECE PHO105: Electronics Laboratory
https://www.bu.edu/eng/departments/ece/resourcesforcurrentstudent/instructionallaboratories/pho105-electronics-laboratory/

# Arduino
## Getting Start with UNO
https://www.arduino.cc/en/Guide/ArduinoUno
## Examples
## Programming Reference
https://www.arduino.cc/reference/en/
## Schematic
https://www.arduino.cc/en/uploads/Main/arduino-uno-schematic.pdf

# Datasheet and Example
## RF Wireless Module
https://www.nordicsemi.com/products/nrf24-series
### Jumper Pin Definition

|Name|Pin | Pin | Name|
|----|----|-----|-----|
| GND | 1 |  2  | VDD |
| CE  | 3 |  4  | CSN | 
| SCK | 5 |  6  | MOSI| 
| MISO| 7 |  8  | IRQ | 



## Accelerometer & Gyrometer
https://mschoeffler.com/2017/10/05/tutorial-how-to-use-the-gy-521-module-mpu-6050-breakout-board-with-the-arduino-uno/

https://github.com/jrowberg/i2cdevlib/tree/master/Arduino/MPU6050

http://www.geekmomprojects.com/gyroscopes-and-accelerometers-on-a-chip/

https://playground.arduino.cc/Main/MPU-6050/#sketch
## LED array

https://www.instructables.com/User-Manual-MAX7219-Dot-Matrix-4-in-1/

Download this sample source code and open it in your Arduino IDE

Download the LedControl library created by Eberhard Fahle here: https://github.com/wayoda/LedControl/releases

Once downloaded, just extract the content of the zip files inside your [Arduino-->libraries] folder.

This tutorial uses 4 - 8x8 led arrays, we will have to modify the sample code to suit our requirements.


|Pin| Name|
|---|----|
|1|VCC|
|2|GND|
|3|DIN/DOUT|
|4|CS|
|5|CLK|
