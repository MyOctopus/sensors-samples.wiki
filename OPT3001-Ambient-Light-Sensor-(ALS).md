

##MyOctopus Open-Source Components


---
MyOctopus sensor boards are easy connect (via [I2C BUS](http://www.circuitbasics.com/basics-of-the-i2c-communication-protocol/) components which easily connect to a micro-controller board (Arduino, Edison, Beaglebone, Pi etc) to quickly give your project senses. This sensor board will measure and monitor the frequency of light in an indoor environment.  
  
---
####**WHY BUY THIS BOARD?**  
---  
  
It is a custom board created for our [MyOctopus](http://www.myoctopus.io) Open Source Smart Home platform.  It measures the light modulation and light levels in your environment, enabling you to schedule and control electric lights. We created it to measure and monitor the frequency of light in an indoor environment (see examples below for more ideas).  
  
* The chip is mounted on a thin light PCB board.
* Interrupt to allow it wake up uC or a micro-controller board from sleeping mode.
* Supports the transmission protocol for standard mode (up to 100 kHz), fast mode (up to 400 kHz), and high-speed mode (up to 2.6 MHz).
* This sensor board has 4 addresses open, so you can connect directly on one to the I2C BUS, allowing easy data streaming.  
* Available I2C config: **0x44 0x45 0x46 0x47**  
* Wide Power-Supply Range: 1.6 V to 3.6 V
* 5.5-V Tolerant I/O
* Flexible Interrupt System
* Measurements: 0.01 lux to 83k lux
  
---  
####DIMENSIONS:  

  **Octagonal Sensor Board:**  - Diameter 11mm  
  **Resistors / Capacitors:** "0201"  - 0.6 mm × 0.3 mm   
  **OPT3001 Lux Meter:** Small-Form Factor: 2.0 mm × 2.0 mm × 0.65 mm

---

####PINOUT AND ADDRESSES:   

![Pinout Diag MO OPT3001 Rev 1](http://i.imgur.com/R0fNPe3.jpg)  
**an example shows that 0x47 addr is selected**

* 1.SDA
* 2.SCL
* 3.INT
* 4.GND
* 5.VDD


| ADR(X) |  ADDRESS (7-bit address)  |  Bin HEX |
| :----------------------: | :----------------------:|:----------------------:| 
| 3 | 1000100 | 0x44 |
| 2 | 1000101 | 0x45 |
| 1 | 1000110 | 0x46 |
| 0 | 1000111 | 0x47 |  

The state of the ADDR point is sampled on every bus communication and must be driven or connected to the desired level before any activity on the interface occurs. Only one ADR point must be soldered before initiate I2C.  

---
####**CHIP DETAILS:**  

This sensor board uses the chip [OPT3001](http://www.ti.com/product/opt3001/technicaldocuments?HQS=TI-null-null-octopart-df-pf-null-wwe) from Texas Instruments. The OPT3001 is a sensor that measures the intensity of visible light. The spectral response of the sensor tightly matches the photopic response of the human eye and includes significant infrared rejection.
![Spectral Responce OPT3001 Rev 1](http://i.imgur.com/xvNxe4r.png) 

The OPT3001 is a single-chip lux meter, measuring the intensity of light as visible by the human eye. The precision spectral response and strong IR rejection of the device enables the OPT3001 to accurately meter the intensity of light as seen by the human eye regardless of light source. The OPT3001 is designed for systems that create light-based experiences for humans, and an ideal preferred replacement for photodiodes, photoresistors, or other ambient light sensors with less human eye matching and IR rejection.

Measurements can be made from 0.01 lux up to 83k lux without manually selecting full-scale ranges by using the built-in, full-scale setting feature. This capability allows light measurement over a 23-bit effective dynamic range.
     
![Optomechanical Design OPT3001 Rev 1](http://i.imgur.com/MZ2j0iN.png) 
Design the window width and window height to give a ±45° field of view.



**Interrupt Operation, INT Pin, and Interrupt Reporting Mechanisms**

The device has an interrupt reporting system that allows the processor connected to the I2C bus to go to sleep,
or otherwise ignore the device results, until a user-defined event occurs that requires possible action.
Alternatively, this same mechanism can also be used with any system that can take advantage of a single digital
signal that indicates whether the light is above or below levels of interest.

The interrupt event conditions are controlled by the high-limit and low-limit registers, as well as the configuration
register latch and fault count fields. The results of comparing the result register with the high-limit register and
low-limit register are referred to as fault events. The fault count register dictates how many consecutive sameresult
fault events are required to trigger an interrupt event and subsequently change the state of the interrupt
reporting mechanisms, which are the INT pin, the flag high field, and the flag low field. The latch field allows a
choice between a **latched window-style** comparison and a **transparent hysteresis-style** comparison.

The INT pin has an open-drain output, which requires the use of a pull-up resistor.




---
#####CHIP Features:  

* Precision Optical Filtering to Match Human Eye: – Rejects > 99% (typ) of IR
* Automatic Full-Scale Setting Feature Simplifies Software and Ensures Proper Configuration
* Measurements: 0.01 lux to 83k lux
* 23-Bit Effective Dynamic Range with Automatic Gain Ranging
* 12 Binary-Weighted Full-Scale Range Settings: < 0.2% (typ) Matching Between Ranges
* Low Operating Current: 1.8 μA (typ)
* Operating Temperature Range: –40°C to +85°C
* Wide Power-Supply Range: 1.6 V to 3.6 V
* 5.5-V Tolerant I/O
* Flexible Interrupt System
  
[datasheet OPT3001](http://www.ti.com/lit/ds/symlink/opt3001.pdf)  
[datasheet SBEA002](http://www.ti.com/lit/an/sbea002/sbea002.pdf)    
   
  
---
####EXAMPLES  
* Drone senses 
* Display Backlight Controls
* Lighting Control Systems
* Tablet and Notebook Computers
* Thermostats and Home Automation Appliances
* Point-of-Sale Terminals
* Outdoor Traffic and Street Lights
* Cameras
* Lights can be configured to go off when the ambient light in a room goes above a certain lux threshold, thus saving you money on energy bills.
  
---   
  
#####We want to know what you think of our parts and would LOVE to see what you make with them!   
##### Simply post a project using our parts on [Hackaday](https://hackaday.io/MyOctopus) or [Hackster.io](https://www.hackster.io/myoctopus1)
#####Please give us a follow too. Thanks!  
  
---  
####LINKS  
---  
  
Any questions about purchase contact on the Tindie Community [Forum](http://discuss.tindie.com/users/myoctopus/activity).  

* More info on [i2c BUS](http://www.i2c-bus.org/)  
* Understanding the I2C Bus - Texas Instruments Guide [PDF](http://www.ti.com/lit/an/slva704/slva704.pdf) 
* [datasheet OPT3001](http://www.ti.com/lit/ds/symlink/opt3001.pdf)  
* [datasheet SBEA002](http://www.ti.com/lit/an/sbea002/sbea002.pdf)  
* [python-mraa-samples](https://github.com/MyOctopus/sensors-samples) -> python examples for Intel Edison and MyOctopus Sensor Boards  
* [Hackaday](https://hackaday.io/MyOctopus)
* [Hackster.io](https://www.hackster.io/myoctopus1/products/myoctopus-ambient-light-sensor-opt3001)   
  
---

###SUPERCHARGE YOUR ELECTRONIC PROJECTS WITH
![](http://i.imgur.com/OnNBt0M.png)