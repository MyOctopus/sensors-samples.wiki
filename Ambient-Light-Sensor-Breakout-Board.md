

##MyOctopus Open-Source Components


---
MyOctopus sensor boards are easy connect (via [i2c BUS](http://www.circuitbasics.com/basics-of-the-i2c-communication-protocol/) components which easily connect to a micro-controller board (Arduino, Edison, Beaglebone, Pi etc) to quickly give your project senses. This sensor board will measure and monitor the frequency of light in an indoor environment.  
  
---
####WHY BUY THIS BOARD?
It is a custom board created for the [MyOctopus](http://www.myoctopus.io) Open Source Smart Home platform.  It measures the light modulation and light levels in your environment, enabling you to schedule and control electric lights. We created it to measure and monitor the frequency of light in an indoor environment (see examples below for more ideas).  
  
* The chip is mounted on a thin light PCB board.
* Interrupt to allow it wake up uC or a micro-controller board from sleeping mode.
* It can operate in high-speed.
* This sensor board has 4 addresses open, so you can connect directly on one to the i2C BUS, allowing easy data streaming.  
* Available I2C config: **0x44 0x45 0x46 0x47**  
  
---  
####DIMENSIONS:  

  **Sensor Board:** 11mm x 11mm  
  **OPT3001 Lux Meter:** Small-Form Factor: 2.0 mm × 2.0 mm × 0.65 mm

---
#####CHIP DETAILS:  
This sensor board uses the chip OPT3001. The OPT3001 is a sensor that measures the intensity of visible light. The spectral response of the sensor tightly matches the photopic response of the human eye and includes significant infrared rejection.

The OPT3001 is a single-chip lux meter, measuring the intensity of light as visible by the human eye. The precision spectral response and strong IR rejection of the device enables the OPT3001 to accurately meter the intensity of light as seen by the human eye regardless of light source. The OPT3001 is designed for systems that create light-based experiences for humans, and an ideal preferred replacement for photodiodes, photoresistors, or other ambient light sensors with less human eye matching and IR rejection.

Measurements can be made from 0.01 lux up to 83k lux without manually selecting full-scale ranges by using the built-in, full-scale setting feature. This capability allows light measurement over a 23-bit effective dynamic range.
     
---
#####CHIP SPECS:  
- Precision Optical Filtering to Match Human Eye: Rejects > 99% (typ) of IR  
- Automatic Full-Scale Setting Feature Simplifies Software and Ensures Proper Configuration  
- Measurements: 0.01 lux to 83k lux  
- 23-Bit Effective Dynamic Range with Automatic Gain Ranging  
- 12 Binary-Weighted Full-Scale Range Settings: < 0.2% (typ) Matching Between Ranges  
- Low Operating Current: 1.8 µA (typ)  
- Operating Temperature Range: –40°C to +85°C  
- Wide Power-Supply Range: 1.6 V to 3.6 V  
- 5.5-V Tolerant I/O  
- Flexible Interrupt System  
  
[datasheet OPT3001](http://www.ti.com/lit/ds/symlink/opt3001.pdf)   
  
---
####EXAMPLES  
* Measure and monitor light levels in an environment
* Lights can be configured to go off when the ambient light in a room goes above a certain lux threshold, thus saving you money on energy bills.
  
_We would like to know about the projects you come up with - please post on our forum pages_   

---  

####LINKS
Any questions about purchase contact us here on the [Tindie Community](http://discuss.tindie.com/users/myoctopus/activity).  
Please use our [forum]() for detailed help / advice /discussion, or to post your project.  

* [tutorial]()
* [datasheet OPT3001](http://www.ti.com/lit/ds/symlink/opt3001.pdf)  
* [datasheet SBEA002](http://www.ti.com/lit/an/sbea002/sbea002.pdf)  
* [CODE LIBRARIES python-libmra](https://github.com/MyOctopus/sensors-samples) 
* [Hackaday](https://hackaday.io/MyOctopus)
* [Hackster.io](https://www.hackster.io/myoctopus1)   
  
---

###SUPERCHARGE YOUR ELECTRONIC PROJECTS WITH
![](http://i.imgur.com/OnNBt0M.png)
