----
##MyOctopus Open-Source Components
---
####**DESCRIPTION**   
---  
  
MyOctopus sensor boards are easy connect via [i2c BUS](http://www.circuitbasics.com/basics-of-the-i2c-communication-protocol/) components which you can connect to a micro-controller board (Arduino, Edison, Beaglebone, Pi etc) to quickly give your project senses and extra abilities.  
This board is a **[Logic Function Voltage Level Translator](https://en.wikipedia.org/wiki/Logic_level)**
  
---  
  
####**WHY BUY THIS BOARD?**  
---  
  
This is a custom board created for our [MyOctopus Smart Home](www.myoctopus.io) platform.  
We created it to address our analog to digital and voltage translation needs while we were building our [MyOctopus](www.myoctopus.io) fully open source Smart-home platform.  

#####FEATURES:
* The chip is mounted on a thin light PCB board.  
* Interrupt to allow it wake up uC or a micro-controller board from sleeping mode.
* It can operate in high-speed.
* This sensor board has 4 addresses open, so you can connect directly on one to the i2C BUS, allowing easy data streaming.  
  
#####DIMENSIONS:  
  
Voltage Level Shifter Board: Width **50.623mm**; Length **50.4342mm**   
voltage Level Translator Chip:	**6.5 x 4.4 x 1.15mm**   
Height: **1.15mm**  
Length: **6.5mm**  

---  
####**CHIP DETAILS:** 
---  

This sensor board uses the chip [TXS0108e](http://www.ti.com/product/TXS0108E/datasheet/abstract#SCES1289655) from Texas Instruments. This 8-bit non-inverting translator uses two separate configurable power-supply rails. The A port tracks the VCCA pin supply voltage. The VCCA pin accepts any supply voltage between 1.2 V and 3.6 V. The B port tracks the VCCB pin supply voltage. The VCCB pin accepts any supply voltage between 1.65 V and 5.5 V. Two input supply pins allows for low Voltage bidirectional translation between any of the 1.2 V, 1.8 V, 2.5 V, 3.3 V, and 5 V voltage nodes.

When the output-enable (OE) input is low, all outputs are placed in the high-impedance (Hi-Z) state.

To ensure the Hi-Z state during power-up or power-down periods, tie OE to GND through a pull-down resistor. The minimum value of the resistor is determined by the current-sourcing capability of the driver.  
  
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
