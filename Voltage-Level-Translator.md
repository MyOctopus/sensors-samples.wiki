----
##MyOctopus Open-Source Components
---
####**DESCRIPTION**   

MyOctopus Voltage Translator is a **[Logic Function Voltage Level Translator](https://en.wikipedia.org/wiki/Logic_level)** which transforms data signals between two different Voltage levels. This helps to automatically integrate hardware for data streaming. On one voltage side level you can connect a computer-on-module or development board or micro-controller (Arduino, Edison, Beaglebone, Pi etc) on the other you can connect sensors, shifters, uCs, breakout boards, and switches on other voltage levels.  

---  
  
####**WHY BUY THIS BOARD?**  


This is a custom board created for our [MyOctopus Smart Home](www.myoctopus.io) platform.  
We created it for voltage translation, for auto detection of signal types while we were building our [MyOctopus](www.myoctopus.io) fully open source Smart-home platform. Is designed to connect two I2C and 12 other data signals. It has 5 integrated sockets for one BUS. If you are connecting sensors the INTERUPT/ALERT/IO pin can be used to communicate with your system.  

---

#####FEATURES:

* No Direction-Control Signal Needed
* Maximum Data Rates [110 Mbps (Push Pull), 1.2 Mbps (Open Drain)]
* 1.2 V to 3.6 V on A Port and 1.65 V to 5.5 V on B Port (VCCA ≤ VCCB)
* No Power-Supply Sequencing Required – Either VCCA or VCCB Can Be Ramped First
* Latch-Up Performance Exceeds 100 mA Per JESD 78, Class II
* ESD Protection Exceeds JESD 22 (A Port)
– 2000 V Human Body Model (A114-B)
– 150 V Machine Model (A115-A)
– 1000 V Charged-Device Model (C101)
* IEC 61000-4-2 ESD (B Port)
– ±8 kV Contact Discharge
– ±6 kV Air-Gap Discharge
* 5 sockets (5pin: VCCB GND I/O SDAA SCLA)  for I2CA
* 5 sockets (5pin: VCCB GND I/O SDAB SCLB)  for I2CB
* ech socket has one I/O pin for INTERUPT/ALERT...
* 2 main sockets (12pin for breakout side) 
* plug and play 
* pull-up resistors for I2C

---

#####DIMENSIONS:  
    
**Voltage Level Shifter Hexagonal Board:** diameter 50.43mm 

---  

####SCHEMATIC 


![schematic MO Shiffter Rev 1](http://i.imgur.com/6hK56vv.png)  

---

####PINOUT  

![Pinout Diag MO Shiffter Rev 1](http://i.imgur.com/hcbLSyn.jpg)  


PCB has two solder jumpers, when soldered enable mode is selected 

---

####**CHIP DETAILS:** 

The TXS0108E device is a direction-less voltage-level translator specifically designed for translating logic voltage
levels. The A-port accepts I/O voltages ranging from 1.2 V to 3.6 V. The B-port accepts I/O voltages from 1.65 V
to 5.5 V. The device uses pass gate architecture with edge rate accelerators (one shots) to improve the overall
data rate. The pull-up resistors, commonly used in open-drain applications, have been conveniently integrated so
that an **external resistor is not needed**. While this device is designed for open-drain applications, the device can also translate push-pull CMOS logic outputs.
  
![Voltage Level Translator Rev 1](http://i.imgur.com/XE4sUtN.png)  

**Enable and Disable**

The TXS0108E has an OE pin input that is used to disable the device by setting the OE pin low, which places all
I/Os in the Hi-Z state. The disable time indicates the delay between the time when the OE pin goes low and
when the outputs actually get disabled (Hi-Z). The enable time indicates the amount of time the design must
allow for the one-shot circuitry to become operational after the OE pin goes high.

**Pull-up or Pull-down Resistors on I/O Lines**

The TXS0108E has the **smart pull-up resistors** dynamically change value based on whether a low or a high is
being passed through the I/O line. Each A-port I/O has a pull-up resistor (RPUA) to VCCA and each B-port I/O has
a pull-up resistor (RPUB) to VCCB. RPUA and RPUB have a value of 40 kΩ when the output is driving low. RPUA and
RPUB have a value of 4 kΩ when the output is driving high. RPUA and RPUB are disabled when OE = Low. This
feature provides lower static power consumption (when the I/Os are passing a low), and supports lower VOL
values for the same size pass-gate transistor, and helps improve simultaneous switching performance.

---  
  
#####CHIP SPECS:  
---  
  
  
[datasheet TXS0108e](http://www.ti.com/lit/ds/symlink/txs0108e.pdf)  
  
* Input voltage range 1.4 V to 3.6 V
* Output voltage range 1.65 V to 5.5 V
* Maximum Operating Temperature	+85 °C
* Minimum Operating Temperature	-40 °C
* Maximum High Level Output Current	-50mA
* Maximum Low Level Output Current	50mA

---  
  
####LINKS  
--  
  
>####If you have any questions about your purchase:  
> * Please contact us on the Tindie Community [Forum](http://discuss.tindie.com/users/myoctopus/activity)  
> * Or use the handy Tindie contact box.  
  
---

* [datasheet TXS0108e](http://www.ti.com/lit/ds/symlink/txs0108e.pdf)  
* [python-mraa-samples](https://github.com/MyOctopus/sensors-samples) -> python examples for Intel Edison and MyOctopus Sensor Boards  
* [Hackster.io](https://www.hackster.io/myoctopus1/products/myoctopus-voltage-level-translator-txs0108e)  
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