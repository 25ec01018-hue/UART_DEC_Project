# UART_DEC_Project
DEC Project


UART Communication
An implementation of a UART (Universal Asynchronous Receiver/Transmitter) communication system using Verilog HDL code. Modules used include a baud-rate generator, 8-bit transmitter and 8-bit receiver.

1. Project Summary
This project enables data to be both transmitted and received via UART communication.
The transmitter module is responsible for parallel-to-serial data conversion. Conversely, the receiver performs the reverse, serial-to-parallel data conversion.
The Basys 3 FPGA has access to a 100MHz clock. Received data can then be viewed on the LED’s of the board.

Features
•	8-bit transmitter and receiver
•	UART serial communication
•	UART 8-N-1 data frame
•	Baud-rate generator
•	LSB first
•	Internal transmitter-to-receiver loopback
•	External UART receive capability
•	LED data and status visualisation
•	Basys 3 FPGA

2. Repository
.
├── baud_gen.v
├── uart_tx.v
├── uart_rx.v
├── uart_top.v
├── basys3_top.v
└── basys3_uart.xdc
└── README.md


File Name | Overview
baud_gen.v | UART time-keeping.
uart_tx.v | 8-bit parallel to serial data transmission.
uart_rx.v | Serial data to 8-bit parallel data conversion.
uart_top.v | Combines modules together – baud-rate generator, transmitter and receiver.
basys3_top.v | Integrates the design onto the Basys 3 board.
basys3_uart.xdc | FPGA pin and clock constraint definition.
README.md | Information relating to the project.

3. Data Frame
This project employs the UART 8-N-1 data frame. This comprises of:
Signal | Overview
Start | One logic 0 bit
Data | Eight data bits
Parity | Not used
Stop | One logic 1 bit
Initially, a start bit is transmitted. Subsequently, the data bits are sent with the least-significant-bit (LSB) being sent first. Finally, the stop bit is sent.
Therefore 10-bits in each data frame.

4. Design
The system has been separated into multiple Verilog modules.

4.1 Baud-Rate Generator
The Basys 3 board has access to a 100MHz clock.
The baud-rate generator is responsible for producing a time-keeping signal which occurs at 16 x the desired baud-rate.
By default, the baud rate is 115200 bits per second.
DIVIDER = CLK_FREQ / (BAUD x 16)
= 100000000 / (115200 x 16)
= 54
The baud-rate is actually approximately 115740.74 bits per second. This is due to the nature of the integer divider.

4.2 UART Transmitter
The transmitter is labelled as “uart_tx”.
This module is responsible for converting 8-bit parallel data to serial data.
It has 4 defined states:
State 
IDLE | Awaiting transmission.
START | Transmission of the start bit (binary 0).
DATA | Transmission of the 8 data-bits, beginning with the least-significant-bit.
STOP | Transmission of the stop bit (binary 1).
A busy flag is used to determine if transmission is currently occurring.

4.3 UART Receiver
This module is labelled as “uart_rx”.
It receives and then converts serial data into an 8-bit parallel output.
Again, there are 4 defined states for the receiver:
State 
IDLE | Waiting for a start-bit.
START | Determining if the start bit is appropriate.
DATA | Reception and storage of 8 data-bits.
STOP | Determining if the stop bit is suitable. Reception is then completed.
A “done” flag provides confirmation that data has been successfully received.
The “framing_error” flag shows that the stop bit was inappropriate.

4.4 Top Module
The “uart_top” module is used to integrate the baud-rate generator, transmitter and receiver.
The “basys3_top” module links the whole UART system to the Basys 3 board.

5. Tools
Verilog HDL | Hardware and RTL design
Xilinx Vivado | Design synthesis, integration and creation of bitstream.
Digilent Basys 3 board | FPGA development platform
Artix-7 | FPGA type

6. Basys 3 Board Integration
Various features of the Basys 3 board have been utilised in this project including switches, push-buttons, UART interface and LED’s.
Board Signal 
clk | 100MHz clock
btnC | Reset
btnU | Transmission initiation
sw[7:0] | 8-bit data input
sw[15] | Receiver input determination
RsRx | External UART data receive input
RsTx | UART data transmit output
led[7:0] | Data visualisation
led[14] | Transmission busy indication
led[15] | Framing error indication
Receiver Input Mode
sw[15] = 0 – Internal loop-back
sw[15] = 1 – External UART receive

7. Testing
The design can be tested in internal loop-back mode.
Here, the transmitter and receiver are internally linked together.
Testing Process
1. Set sw[15] to zero.
2. Determine the 8-bit data input via sw[7:0].
3. Press btnU.
4. Data is then transmitted in serial format.
5. This data is received by the receiver.
6. View the received data on led[7:0].
Example Test Inputs and Outputs
Test No | Input | Output
---|---|---
Test 1 | 00 | 00
Test 2 | A5 | A5
Test 3 | FF | FF
These are the anticipated outputs. Post-test observations should also be recorded.

8. Vivado implementation 
1. Launch Xilinx Vivado.
2. Construct a new RTL project.
3. Choose the Basys 3 board.
4. Include all Verilog files.
5. Incorporate the basys3_uart.xdc file.
6. Establish basys3_top as the top module.
7. Synthesise the design.
8. Integrate the design.
9. Produce a bitstream.
10. Load this bitstream onto the Basys 3 board.
11. Observe received data via the LED’s.

9. Conclusion
This project has developed a UART communication system using Verilog HDL code and integrated it onto a Basys 3 FPGA board.
Modules included in the design are a baud-rate generator, 8-bit transmitter and 8-bit receiver. The transmitter facilitates parallel to serial data transmission. The receiver then reverts this data to parallel format.
Internal loop-back testing is beneficial in assessing the performance of the transmitter and receiver. Received data and status can then be visualised via the board LED’s.
Technologies Used: Verilog HDL, Xilinx Vivado, Digilent Basys 3 FPGA, Artix-7
