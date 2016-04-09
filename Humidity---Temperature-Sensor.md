##MyOctopus Open-Source Components


---
MyOctopus sensor boards are easy connect (via [I2C BUS](http://www.circuitbasics.com/basics-of-the-i2c-communication-protocol/) components which easily connect to a computer-on-module or development board (Arduino, Edison, Beaglebone, Pi etc) to quickly give your project senses. This sensor board will measure and monitor humidity and temperature in the environment.  
  
---
####WHY BUY THIS BOARD?  
---  
  
This is a custom board created for our [MyOctopus Smart Home](www.myoctopus.io) platform.  
We created it to measure and monitor humidity and temperature in the environment. (see examples below for more ideas).  
  
* The chip is mounted on a thin light PCB board.
* It can operate in full speed I2C 400kHz
* This sensor board has 4 addresses open, so you can connect directly on one to the i2C BUS, allowing easy data streaming. 
* Available I2C addresses: **0x40 0x41 0x42 0x43**  
* Supply Voltage 3 V to 5 V
  
---
####DIMENSIONS:  
  
**Humidity Chip:** HDC1000  - 2.04 mm x 1.59 mm  
**Resistors / Capacitors:** "0201"  - 0.6 mm × 0.3 mm  
**Octagonal Sensor Board:**  - Diameter 11mm    

---  
####PINOUT AND ADDRESSES:   

![Pinout Diag MO HumTemp Rev 1](http://i.imgur.com/VTNGl2C.png)  
  
* 1.VDD
* 2.GND
* 3.NC
* 4.SCL
* 5.SDA



| ADR1  | ADR0  |  ADDRESS (7-bit address)  |  Bin HEX |
| :----------------------: | :----------------------:|:----------------------:| :----------------------: |
| 0 | 0 | 1000000 | 0x40 |
| 0 | 1 | 1000001 | 0x41 |
| 1 | 0 | 1000010 | 0x42 |
| 1 | 1 | 1000011 | 0x43 |  

1 - soldered, 0 - open
  
---  
    
#####CHIP DETAILS:  
  
The HDC1000 is a digital humidity sensor with
integrated temperature sensor that provides excellent
measurement accuracy at very low power. The
device measures humidity based on a novel
capacitive sensor. The humidity and temperature
sensors are factory calibrated. The innovative
WLCSP (Wafer Level Chip Scale Package) simplifies
board design with the use of an ultra-compact
package. The sensing element of the HDC1000 is
placed on the bottom part of the device, which makes
the HDC1000 more robust against dirt, dust, and
other environmental contaminants. The HDC1000 is
functional within the full -40°C to +125°C temperature
range. 
   
**Application Curve**

The data shown below has been acquired with the HDC1000EVM. The environmental conditions have been
evaluated in a humidity chamber.
![Application Curve MO HumTemp Rev 1](http://i.imgur.com/IcEb63w.png)  
  
---
#####CHIP SPECS:  

* Supply Voltage 3 V to 5 V
* 14 Bit Measurement Resolution
* Relative Humidity Accuracy ±3%
* Temperature Accuracy ±0.2°C 
* Relative Humidity (RH) Operating Range 0% to 100%
* 200 nA Sleep Mode Current
* The HDC1000 is functional within the full -40°C to +125°C temperature range.


[datasheet](http://www.ti.com/lit/ds/symlink/hdc1000.pdf)   
  
---    

  
####EXAMPLES:  
  
---  
  
* HVAC
* Drone senses 
* Smart Thermostats and Room Monitors
* White Goods
* Printers
* Handheld Meters
* Automotive Windshield Defog
* Wearable Devices
* Mobile Devices  
  
---   
####LINKS  
---  
   
####If you have any questions about your purchase please contact us on the Tindie Community [Forum](http://discuss.tindie.com/users/myoctopus/activity) or use the handy Tindie contact box.  
   

* [datasheet HDC1000](http://www.ti.com/lit/ds/symlink/hdc1000.pdf) 
* [python-mraa-samples](https://github.com/MyOctopus/sensors-samples) -> python examples for Intel Edison and MyOctopus Sensor Boards  
* [Hackster.io](https://www.hackster.io/myoctopus1/products/myoctopus-humidity-temperature-sensor-rev-1)  
* [Hackaday](https://hackaday.io/MyOctopus)  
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