UART Communication Protocol Simulator using Verilog

This project is a simple implementation of the UART communication protocol written in Verilog. 
The aim of this project is to understand how UART transmitter and receiver work internally using RTL design.

The design includes both transmitting and receiving logic. 
It follows the standard UART frame format with one start bit, eight data bits, and one stop bit.
The communication timing is controlled using a baud rate generator.

This project is written for learning and demonstration purposes.
It does not depend on any specific FPGA board or hardware.
All verification is done through simulation and logical loopback.

# Project Description

UART is a commonly used serial communication protocol in embedded and FPGA systems.
In this project, the UART transmitter converts parallel 8-bit data into serial form.
The UART receiver samples the serial input and reconstructs the original data.

The transmitter and receiver are implemented using state machines.
A baud rate divider is used to control the bit timing.
Oversampling logic is used on the receiver side to improve data reliability.

# Features

The design supports 8-bit data transmission.
Start and stop bits are handled according to UART protocol.
Baud rate is configurable using parameters.
Both transmitter and receiver are implemented in Verilog.
Received data is stored and indicated using a ready signal.

# File Information

The repository contains a single Verilog file that includes both UART transmitter and receiver logic.
The README file explains the working of the project.

# Verification

The design was tested using simulation.
The transmitter output was connected to the receiver input using loopback logic.
The transmitted data and received data were compared to check correctness.
Waveforms were observed to verify timing and framing behavior.

# Purpose of This Project

This project was done to understand serial communication protocols.
It helps in learning RTL design, timing control, and state machine implementation.
It is suitable for FPGA learning and resume demonstration.

# Future Improvements

Parity bit support can be added.
FIFO buffering can be implemented.
Different data lengths can be supported.
Interrupt-based control can be included.

