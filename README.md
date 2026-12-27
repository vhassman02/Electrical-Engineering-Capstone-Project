Complete set of design and firmware files for the Fan Test Fixture controller powered by STM32 microcontroller. The goal of the project was to design a device that can connect to a miniature dynamometer (load cell) and measure the horsepower and torque of a small, industrial electric motor. The microcontroller processes torque and RPM data and sends the data to a PC running an Excel macro-enabled spreadsheet over USB. Excel was used to plot torque vs. RPM and calculate and plot horsepower vs. RPM. 

---------------------
Design Files: 
* PCB Files - Contains drill and artwork gerber files for final PCB design
* System block diagram
* Schematic
* STM32 pin assignments

---------------------
STM32 Firmware Files: 
* Full_Test - Final testing code used to debug ADC, MODBUS, and SPI functions as separate header files. 
* Full_code_beta1 - Final version of firmware used on project. All functions are implemented as separate header files. 
* GPIO-Test - Simple program for testing STM32 GPIO pins
* MODBUS-RS485-Test - Simple program for testing MODBUS RS485 functionality
* SPI-Test - Tests SPI communication functionality on STM32
* SPI_MODBUS_Test - Tests SPI and MODBUS interfaces implemented as header files driven by main.c
* UART-Test - Simple program for testing UART (USB) functionality on STM32
