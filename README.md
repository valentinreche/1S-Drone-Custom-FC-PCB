
# 1S-Drone-Custom-FC-PCB
Making a Flight Controller PCB for 1S drone.

## About
State : Work in progress

I am building a 1S drone to enhance my engineering skills and to prepare me for the Embedded System major.
The goal is to have a fully working drone, with a custom-made 1S Flight Controller, focusing on a low-cost high flight time aspect of the drone, with a potential FVP upgrade.
Future enhancements would focus about the addition of FPV system (redisigning the PCB), development of my own flight firmware in C (instead of BetaFlight) and finnaly PCB design of 4in1 ESC Board.

## Components (list under review)
I am basing the FC on few components :
- Motors : HappyModel SE0802 25000 Kv
- LiPo Batteries : GN3 380mah 60C LiPo Batteries

## Schematic (draft)
The current schematic includes multiples sections :
- [Power managment](HARDWARE.md#1-power-management) : Buck Boost Converter for a 3.3V supply from main LiPo battery
- MCU : [STM32F405](https://wiki.st.com/stm32mcu/wiki/STM32StepByStep:STM32MCU_basics), I chose this version of STM32 MCU for the high performance and motor control.
- IMU : MPU-6000
- USB-C Section : For the USB-C connectivity and devlopment
- Motor Outputs
- Status LED and Buzzer

  Hardware is still in development, I made choices over current MCU and IMU that are soumises a des under potential changes

<img width="3332" height="2362" alt="SCH_Schematic1_1-P1_2026-12-06" src="https://github.com/user-attachments/assets/4f2cbcaa-d1f2-4bd8-88e2-7f1a6440210f" />
Figure above is the pre update schematic (I figured out the ELRS receiver needs 5V and not 3.3V, so it needs further adjustments). I'll post under this the completed schematic when done.

## PCB Layout (draft)

This is the first verison of the PCB layout, I am trying to keep the board compact while having proper routing.
So far I am having issues around the placement of the components, having all the components to fit on a small board, while keeping routes clean. 
It also is my first PCB board. I want to learn the hard way. I plan on designing a small PCB to test the process from design, to making, to testing at home, before going on with a full PCB. (probably costy to say the less)
I am currently working on improving component placement, as I might add small changes to some components.
I also need to ensure the power section of the board is well designed to reduce potential stupid errors that would be costing me alot.

<img width="2160" height="2133" alt="PCB_PCB1_2026-12-06" src="https://github.com/user-attachments/assets/b83a6a64-e16e-4bef-a9ef-88952bdbbf71" />

## Devlopment Log

- October 2026 : Created Schematic
- November 2026 : Started designing the PCB Layout
- December 2026 : Reviewing the layout and finalizing components by checking compatibility and requirements
  
