----
##MyOctopus Open-Source Components
---
####**DESCRIPTION**   

MyOctopus Voltage Translator transform data signal between two different Voltage levels. Helps to automatically integrates hardware for data streaming. On one side you can connect micro-controller board (Arduino, Edison, Beaglebone, Pi etc) on the other side: sensors, another shiffters, uCs, breakout boards, switches. This board is a **[Logic Function Voltage Level Translator](https://en.wikipedia.org/wiki/Logic_level)**

---  
  
####**WHY BUY THIS BOARD?**  

This is a custom board created for our [MyOctopus Smart Home](www.myoctopus.io) platform.  
We created it for voltage translation, auto detection of signal type while we were building our [MyOctopus](www.myoctopus.io) fully open source Smart-home platform. Is designed to connect two I2C and 12 other data signals. Has 5 integrated sockets for one BUS. If You are connecting sensors INTERUPT/ALERT/IO pin can be used to communicate with your system.  

---

#####FEATURES:

* No Direction-Control Signal Needed
* Maximum Data Rates [110 Mbps (Push Pull), 1.2 Mbps (Open Drain)]
* 1.2 V to 3.6 V on A Port and 1.65 V to 5.5 V on B Port (VCCA ≤ VCCB)
* No Power-Supply Sequencing Required – Either
VCCA or VCCB Can Be Ramped First
* Latch-Up Performance Exceeds 100 mA Per
JESD 78, Class II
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
  
**Voltage Level Shiffter Hexagonal Board:** diameter 50.43mm 

---  


####**CHIP DETAILS:** 

The TXS0108E device is a directionless voltage-level translator specifically designed for translating logic voltage
levels. The A-port accepts I/O voltages ranging from 1.2 V to 3.6 V. The B-port accepts I/O voltages from 1.65 V
to 5.5 V. The device uses pass gate architecture with edge rate accelerators (one shots) to improve the overall
data rate. The pull-up resistors, commonly used in open-drain applications, have been conveniently integrated so
that an **external resistor is not needed**. While this device is designed for open-drain applications, the device can also translate push-pull CMOS logic outputs.
  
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
  
[datasheet TXS0108e](http://www.ti.com/lit/ds/symlink/txs0108e.pdf)  
  
- Maximum Operating Supply Voltage	3.6 V, 5.5 V
- Minimum Operating Supply Voltage	1.2 V, 1.65 V
- Maximum Operating Temperature	+85 °C
- Minimum Operating Temperature	-40 °C
- Maximum High Level Output Current	-50mA
- Maximum Low Level Output Current	50mA
- Output Type	**Open Drain ** 
  
----  
  
##### PORTS:

- 1.2 V to 3.6 V on A Port and 
-     1.65 V to 5.5 V on B
-     Port (VCCA ≤ VCCB)  
- **ESD Protection Exceeds JESD 22 (A Port)**
- 2000 V Human Body Model (A114-B)
- -   150 V Machine Model (A115-A)
- -   1000 V Charged-Device Model (C101)
- **IEC 61000-4-2 ESD (B Port)**
- -     ±8 kV Contact Discharge
- -     ±6 kV Air-Gap Discharge 
  
---
#####**OTHER SPECS:**  
  
- Maximum Propagation Delay Time @ Maximum CL	312 ns@ 1.8 V
- Pin Count  20  
- Latch-Up Performance Exceeds 100 mA Per JESD 78, Class II
  
---  
  ---  
  
####LINKS  
--  
  
If you have any questions about your purchase please contact on the Tindie Community [Forum](http://discuss.tindie.com/users/myoctopus/activity) or use the contact box.  

* [datasheet TXS0108e](http://www.ti.com/lit/ds/symlink/txs0108e.pdf)  
* [python-mraa-samples](https://github.com/MyOctopus/sensors-samples) -> python examples for Intel Edison and MyOctopus Sensor Boards  
* [Hackster.io](https://www.hackster.io/myoctopus1/products/myoctopus-voltage-level-translator-txs0108e)  
* [Hackaday](https://hackaday.io/MyOctopus) 
  
---  
  
>_We want to know what you think of our parts and would LOVE to see what you make with them!  Post a project using our parts on [Hackaday](https://hackaday.io/MyOctopus) or [Hackster.io](https://www.hackster.io/myoctopus1) and please give us a follow too. Thanks!_   

---  

##SUPERCHARGE YOUR ELECTRONIC PROJECTS WITH  
![](http://i.imgur.com/OnNBt0M.png)  