----
##**MyOctopus Smart Home Maker  Open-Source Components**  

###**DESCRIPTION**

This is a custom built breakout board that includes the OPT3001 Light Sensor.
The OPT3001 is a sensor that measures the intensity of visible light. The spectral response of the sensor tightly matches the photopic response of the human eye and includes significant infrared rejection.

This Sensor board is designed to measure and monitor the frequency of light in an indoor environment.

The OPT3001 is a single-chip lux meter, measuring the intensity of light as visible by the human eye. The precision spectral response and strong IR rejection of the device enables the OPT3001 to accurately meter the intensity of light as seen by the human eye regardless of light source. The OPT3001 is designed for systems that create light-based experiences for humans, and an ideal preferred replacement for photodiodes, photoresistors, or other ambient light sensors with less human eye matching and IR rejection.

Measurements can be made from 0.01 lux up to 83k lux without manually selecting full-scale ranges by using the built-in, full-scale setting feature. This capability allows light measurement over a 23-bit effective dynamic range.

SPECS:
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
- Available I2C config: **0x44 0x45 0x46 0x47**  
  
-----  

###**DIMENSIONS:**
  **Sensor Board:** 11mm x 11mm  
  **OPT3001 Lux Meter:** Small-Form Factor: 2.0 mm × 2.0 mm × 0.65 mm
  -------------------------------------------------


####WHY BUY THIS BOARD?
It is a custom board created for MyOctopus Open Source Smart Home.  It measures the light modulation and light levels in your environment, enabling you to schedule and control electric lights.

The available I2C config: **0x44 0x45 0x46 0x47** allow you to easily connect to the i2c BUS of your microcontroller or breakout board & to easily read data from it.

In creating this board, we had to solve these problems:


####DATA COMES OFF VIA:
i2c

####EXAMPLES:  
Lights can be configured to go off when the ambient light in a room goes above a certain lux threshold, thus saving you money on energy bills.
  
  
####LINKS:  
how-to  
[datasheet OPT3001](http://www.ti.com/lit/ds/symlink/opt3001.pdf)  
[datasheet SBEA002](http://www.ti.com/lit/an/sbea002/sbea002.pdf)  


[python-libmra](https://github.com/MyOctopus/sensors-samples)  

