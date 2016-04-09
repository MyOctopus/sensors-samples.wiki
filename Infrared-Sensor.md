----

##MyOctopus Open-Source Components  
  
---
  
MyOctopus sensor boards are easy connect (via [I2C BUS](http://www.circuitbasics.com/basics-of-the-i2c-communication-protocol/)) components which easily connect to a computer-on-module or development board Arduino, Edison, Beaglebone, Pi etc.) to quickly give your project senses.  This sensor board will measure the ambient temperature in a room, and can be configured with temperature threshold ranges (THIGH and TLOW).  
  
--- 

#####WHY BUY THIS BOARD?  
This is a custom board created for our [MyOctopus Smart Home](www.myoctopus.io) platform. 
We created it to allow our AI / ML to monitor the ambient temperature in the environment and to easily access and store data readouts from the sensors. 

* The chip is mounted on a thin light PCB board.
* It can operate in fast and fastplus (1 kHz to 1 MHz) and high-speed (1 MHz to 2.5 MHz)
* On this sensor board, the TMP007 has 4 addresses open, so it can connect directly on one to the [I2C BUS](https://learn.sparkfun.com/tutorials/i2c), allowing easy data streaming.  
- 4 available I2C addresses: **0x40 0x41 0x44 0x45**
* Alert modes (INT and COMP)
* Supply: 2.5 V to 5.5 V
  
---  
####DIMENSIONS:
**Octagonal Sensor Board:**  - Diameter 11mm  
**Resistors / Capacitors:** "0201"  - 0.6 mm × 0.3 mm    
**TMP007:** 1.90 mm × 1.90 mm  
  
---
####PINOUT AND ADDRESSES:   

![Pinout Diag MO TMP007 Rev 1](http://i.imgur.com/js6Nvqk.jpg)  

* 1.SDA
* 2.SCL
* 3.ALERT
* 4.GND
* 5.VDD


| ADR1  | ADR0  |  ADDRESS (7-bit address)  |  Bin HEX |
| :----------------------: | :----------------------:|:----------------------:| :----------------------: |
| 0 | 0 | 1000000 | 0x40 |
| 0 | 1 | 1000001 | 0x41 |
| 1 | 0 | 1000100 | 0x44 |
| 1 | 1 | 1000101 | 0x45 |  

1 - soldered, 0 - open


---
#####CHIP DETAILS:  
  
* [datasheet SBOU143b](http://www.ti.com/lit/ug/sbou143b/sbou143b.pdf)
* [datasheet TMP007](http://www.ti.com/lit/ds/symlink/tmp007.pdf)

The TMP007 is a fully-integrated microelectro-mechanical system (MEMS) thermopile sensor that
measures the temperature of an object without direct contact. The thermopile absorbs passive infrared
energy from an object at wavelengths between 4 um to 16 um within the end-user defined field of view.
The internal math engine combines the corresponding change in voltage across the
thermopile with the internal cold-junction reference temperature sensor to calculate the target object
temperature. The TMP007 also provides nonvolatile memory for storing calibration coefficients.
The TMP007 is designed with portability and power in mind, and can easily be placed in the tightest of
spaces while using standard surface-mount assembly processes. Low power consumption also makes it well suited for battery-powered applications.
The Infrared thermopile sensor is specified to operate from –40°C to +125°C. It is possible to measure
object temperature beyond the device operating range as long as the device itself does not exceed
the operating temperature range (–40°C to +125°C).

* Alert Modes: Interupt (INT) and Comparator (COMP)
The INT mode maintains the alert condition until a host controller clears the alert condition by reading the status
register. This mode is useful when an external microcontroller is actively monitoring TMP007 as part of a thermal
management system.
![INT Alert Mode MO TMP007 Rev 1](http://i.imgur.com/xBTZ2m7.png)  
In COMP mode, the limits are used to form an upper limit threshold detector. If the calculated temperature is
above the high limit, the high limit flag is asserted. The high limit flag is then deasserted only after the
temperature goes below the low limit.
![COMP Alert Mode MO TMP007 Rev 1](http://i.imgur.com/xPHK2sP.png)  

* Approximately 50% of the energy sensed
by the TMP007 is within a FOV (θ) = 90°.  
  
![FOV MO TMP007 Rev 1](http://i.imgur.com/88X5U5q.png)  
  

---    
#####CHIP SPECS:  

* Integrated MEMS Thermopile for Noncontact Temperature Sensing
* 14-Bit Local Temperature Sensor for Cold Junction Reference
   * ±1°C (max) from 0°C to +60°C
   * ±1.5°C (max) from –40°C to +125°C

* Integrated Math Engine
– Directly Read Object Temperature
– Programmable Alerts
– Nonvolatile Memory for Storing Calibration Coefficients
– Transient Correction

* Low Power
– Supply: 2.5 V to 5.5 V
– Active Current: 270 μA (typ)
– 2-μA Shutdown (max)

  
---
####EXAMPLES  

* Drone senses 
* Noncontact Temperature Sensing
* Case Temperature
* HVAC Comfort Optimization
* Gas Concentration
* Flame Detection

---  
####LINKS  
---  
  
####If you have any questions about your purchase please contact us on the Tindie Community [Forum](http://discuss.tindie.com/users/myoctopus/activity) or use the handy Tindie contact box.  
  
* [datasheet SBOU143b](http://www.ti.com/lit/ug/sbou143b/sbou143b.pdf)
* [datasheet TMP007](http://www.ti.com/lit/ds/symlink/tmp007.pdf) 
* [python-mraa-samples](https://github.com/MyOctopus/sensors-samples) -> python examples for Intel Edison and MyOctopus Sensor Boards  
* [Hackaday](https://hackaday.io/MyOctopus)
* [Hackster.io](https://www.hackster.io/myoctopus1/products/myoctopus-infrared-sensor-tmp007)  
* More info on [i2c BUS](http://www.i2c-bus.org/)  
* Understanding the I2C Bus - Texas Instruments Guide [PDF](http://www.ti.com/lit/an/slva704/slva704.pdf)  
* Tutorials coming soon - STAY TUNED!  
  
---
---  
  
####We want to know what you think of our parts and would LOVE to see what you make with them!   
#### Simply post a project using our parts on [Hackaday](https://hackaday.io/MyOctopus) or [Hackster.io](https://www.hackster.io/myoctopus1)  
####Please give us a follow too. Thanks!  
  
---  
###SUPERCHARGE YOUR ELECTRONIC PROJECTS WITH
![](http://i.imgur.com/OnNBt0M.png)