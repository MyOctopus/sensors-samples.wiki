

##MyOctopus Open-Source Components
MyOctopus Barometric Air Pressure Sensor BMP280 (Barometric Sensor) - 300 … 1100 hPa - 1.71V - 4.25V - I2C: 0x76 0x77 - Accuracy ±0.12 hPa

---  

MyOctopus sensor boards are easy connect (via [I2C BUS](http://www.circuitbasics.com/basics-of-the-i2c-communication-protocol/) components which easily connect to a computer-on-module or development board (Arduino, Edison, Beaglebone, Pi etc) to quickly give your project senses. This sensor board can measure pressure 300 … 1100 hPa.
  
---
####ABOUT THIS BREAKOUT BOARD  
---  
This is a custom board created for our [MyOctopus Smart Home](www.myoctopus.io) platform.  
We created it to allow our AI / ML to monitor the air pressure in the environment and to easily access and store data readouts from the sensors.

* The chip is mounted on a thin light PCB board.
* It can operate in the I²C Standard, Fast and High Speed modes (up to 3.4 MHz)
* 2 available I2C addresses: 0x76 0x77
* Temperature range -40 … +85 °C
* Pressure range 300 … 1100 hPa
* Pressure resolution 0.16 Pa
* Temperature resolution 0.01°C
* Current consumption 2.7μA @ 1 Hz sampling rate
* Supply: 1.71V - 4.25V

   
---
#####DIMENSIONS:  
---  
  
* Octagonal Sensor Board: - Diameter 11mm
* Resistors / Capacitors: "0201" - 0.6 mm × 0.3 mm
* BMP280 Package: 8-pin LGA metal-lid
* BMP280 Footprint : 2.0 × 2.5 mm², height: 0.95 mm

---

####PINOUT AND ADDRESSES:   
---  
  

![Pinout Diag MO BMP280 Rev 1](http://i.imgur.com/Fmi2Ujw.png)  

* 1.SDA
* 2.SCL
* 3.NC
* 4.GND
* 5.VDD


| ADR0 |   ADDRESS (7-bit address)  |  Bin HEX |
| :----------------------: | :----------------------:|:----------------------:|
| 1 | 1110110 | 0x76 |
| 0 | 1110111 | 0x77 |

1 - soldered, 0 - open

---
 
#####CHIP DETAILS:  
---  
  
The BMP280 from Adafruit is an absolute barometric pressure sensor especially designed for mobile
applications. The sensor module is housed in an extremely compact 8-pin metal-lid LGA
package with a footprint of only 2.0 × 2.5 mm2 and 0.95 mm package height. Its small
dimensions and its low power consumption of 2.7 μA @1Hz allow the implementation in battery
driven devices such as mobile phones, GPS modules or watches.

The emerging applications of in-door navigation, health care as well as GPS refinement require
a high relative accuracy and a low TCO at the same time. BMP280 is perfectly
suitable for applications like floor detection since both sensors feature excellent relative
accuracy is ±0.12 hPa, which is equivalent to ±1 m difference in altitude. The very low offset
temperature coefficient (TCO) of 1.5 Pa/K translates to a temperature drift of only 12.6 cm/K.

**Measurement flow**

The BMP280 measurement period consists of a **temperature and pressure measurement** with
selectable oversampling. After the measurement period, the data are passed through an
optional IIR filter, which removes short-term fluctuations in pressure (e.g. caused by slamming a
door). The flow is depicted in the diagram below. 

![measurement cycle MO BMP280 Rev 1](http://i.imgur.com/5bCtnrk.png)  


BMP280 can be operated in three power modes
* sleep mode
* normal mode
* forced mode

Pressure and temperature measurement oversampling can be selected
independently from 0 to 16 times oversampling:
* Temperature measurement
* Ultra low power
* Low power
* Standard resolution
* High resolution
* Ultra high resolution


In order to simplify the device usage and reduce the high number of possible combinations of
power modes, oversampling rates and filter settings, Bosch Sensortec provides a proven set of
recommendations for common use-cases in smart-phones, mobile weather stations or flying
toys:  
  
* Handheld device low-power (e.g. smart phones running Android)
* Handheld device dynamic (e.g. smart phones running Android)
* Weather monitoring (setting with lowest power consumption)
* Elevator / floor change detection
* Drop detection
* Indoor navigation



---

#####CHIP SPECS:  
* Pressure range 300 … 1100 hPa (equiv. to +9000…-500 m above/below sea level)
* Package 8-pin LGA metal-lid Footprint : 2.0 × 2.5 mm², height: 0.95 mm
* Relative accuracy ±0.12 hPa, equiv. to ±1 m (950 … 1050hPa @25°C)
* Absolute accuracy typ. ±1 hPa (950 ...1050 hPa, 0 ...+40 °C)
* Temperature coefficient offset 1.5 Pa/K, equiv. to 12.6 cm/K(25 ... 40°C @900hPa)
* Digital interfaces I²C (up to 3.4 MHz)
* Current consumption 2.7μA @ 1 Hz sampling rate
* Temperature range -40 … +85 °C
* Supply: 1.71V - 4.25V

[datasheet BMP280](http://www.adafruit.com/datasheets/BST-BMP280-DS001-11.pdf)   

---

####EXAMPLES  
---  
  
* Drone senses 
* Enhancement of GPS navigation (e.g. time-to-first-fix improvement, dead-reckoning, slope detection)
* Indoor navigation (floor detection, elevator detection)
* Outdoor navigation, leisure and sports applications
* Weather forecast
* Health care applications (e.g. spirometry)
* Vertical velocity indication (e.g. rise/sink speed)
  
---  
####LINKS  
---  
  
####If you have any questions about your purchase please contact us on the Tindie Community [Forum](http://discuss.tindie.com/users/myoctopus/activity) or use the handy Tindie contact box.  
  
* [datasheet BMP280](http://www.adafruit.com/datasheets/BST-BMP280-DS001-11.pdf)   
* [python-mraa-samples](https://github.com/MyOctopus/sensors-samples) -> python examples for Intel Edison and MyOctopus Sensor Boards  
* [Hackaday](https://hackaday.io/MyOctopus)
* [Hackster.io](https://www.hackster.io/myoctopus1/products/myoctopus-pressure-sensor-bmp280)  
* More info on [i2c BUS](http://www.i2c-bus.org/)  
* Understanding the I2C Bus - Texas Instruments Guide [PDF](http://www.ti.com/lit/an/slva704/slva704.pdf)  
* Tutorials coming soon - STAY TUNED!  
  
---  
  
####We want to know what you think of our parts and would LOVE to see what you make with them!   
#### Simply post a project using our parts on [Hackaday](https://hackaday.io/MyOctopus) or [Hackster.io](https://www.hackster.io/myoctopus1)  
####Please give us a follow too. Thanks!  
  
---  

###SUPERCHARGE YOUR ELECTRONIC PROJECTS WITH
![](http://i.imgur.com/OnNBt0M.png)