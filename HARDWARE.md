# Hardware 

In this file, I will be explaining the choices I made behind each component choice, from the first version (the one I'm currently working on) to the final version.

A first selection of the hardware components was chosen using AI to help me shorten my research time, but as the project is for me to make a flight controller (and not for an AI to make one),I wanted to make more research over
precise and suitable components, as well as being able to explain the choice of component, which I am doing in this file.

## 1. Power Management

Regarding the present choice of 1S LiPo battery, we need to supply the MCU and gyro from a regulated 3.3V rail, as a fully charged LiPo cell is 4.2V, and discharges to about 3V. A suitable solution for that is to use a Buck-Boost converter (well suited solution for a 1S build, as for 2S and more, 5V buck and 3.3V LDO is commonly used).  
I decided to focus on the [TPS6300x](https://www.ti.com/lit/ds/slvs520c/slvs520c.pdf) family for this particular step, by choosing the TPS63001 since it has a fixed 3.3V output compared to the fixed 5V of the TPS63002 or the adjustable 1.2V to 5.5V of the TPS63000.

<img width="306" height="267" alt="image" src="https://github.com/user-attachments/assets/377b45a7-5b36-4717-8cb3-b064712de4b3"/><br>   
As shown in the figure above, the efficiency of the TPS63001 is roughly 65% to 80% on low current load, reaching 90%-95% at an output current of 0.2 to 0.3A, which is the estimated load of the rail (for now, to be confirmed with further tests).
Note that power-save is enabled on the figure above, while it is disabled in this design. Disabling it keeps the switching frequency fixed and should avoid a variable frequency output ripple.

<img width="1045" height="491" alt="image" src="https://github.com/user-attachments/assets/1f99fe81-0843-4892-ac42-2244ae1106dc" />

This is the current version of the schematic of the Buck Boost Converter part. A reversed battery could damage the flight controller, which is why I added diode D3. Diode D4 allows flashing and configure the board without the battery plugged in, simply with a USB connection. R9 is used exclusively for PCB testing. Removing it electrically isolates the converter from the 3.3V rail, allowing the FC / the converter to be tested independently in case of a short-circuit on the 3.3V line.

## 2. Battery Voltage Sense

Like for any drone, this flight controller must monitor the battery voltage during flight, so that the pilot can land the drone before the LiPo cells is over-discharged.

<img width="430" height="395" alt="image" src="https://github.com/user-attachments/assets/209315d3-8885-4536-b9f4-84f5a97c4f21" />

On the figure above, R3 and R4 form a voltage divider that scales the battery voltage down by 2, so that it stays in the 0 to 3.3V input range of the MCU. The two resistors keep the divider current low (about 0.2mA), while keeping the source impedance low enough for an accurate reading. C21 filters the noise on VBAT_SENSE, coming from the motors. The voltage measurement is taken before D3, so it reads the real battery voltage. When the board is powered by USB only, it should read close to 0V, but D3 has a small reverse leakage current that may leave a small residual reading. It will be checked by further measurements, on the prototype.

## 3. 5V Boost Converter (Receiver Supply)

I haven't decided which ELRS receiver i am going to use, but on all those I checked, a 5V supply is needed and none specifies a 3.3V operation. Since the main rail is 3.3V, I needed to add a small boost converter TPS61023 that create a separate 5V rail for receiver connector. 

<img width="415" height="189" alt="image" src="https://github.com/user-attachments/assets/bc841710-8573-4d98-b567-d1b2ebf7ff89" />

Above is the schematic of this 5V Boost Converter. The converter is powered by from VSYS, so the receiver works from either the battery or USB. This setup is far more powerful than what the what the receiver needs, but it is doesn't draw that much current, is tiny and fit the datasheet's recommandation.

