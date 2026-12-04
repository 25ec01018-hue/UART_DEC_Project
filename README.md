# UART_DEC_Project
DEC Project

UART Communication System on Basys 3 FPGA

A UART (Universal Asynchronous Receiver/Transmitter) communication system designed using Verilog HDL and implemented for the Digilent Basys 3 FPGA board.

This project includes a baud-rate generator, an 8-bit UART transmitter, an 8-bit UART receiver and top-level modules.

---

📌 1. Project Overview

This project is about sending and receiving data using UART communication.

The transmitter converts 8-bit parallel data into serial data. The receiver takes the serial data and converts it back into 8-bit parallel data.

The Basys 3 FPGA board provides a 100 MHz clock. The received data is displayed using the board LEDs.

Key Features

- 8-bit UART transmitter and receiver.
- Serial communication using Verilog HDL.
- 8-N-1 UART frame format.
- Baud-rate generator.
- LSB-first data transmission.
- Internal TX-to-RX loopback.
- External UART reception.
- LED display for received data and status.
- Basys 3 FPGA implementation.

---

📁 2. Repository Structure

.
├── README.md
├── baud_gen.v
├── uart_tx.v
├── uart_rx.v
├── uart_top.v
├── basys3_top.v
└── basys3_uart.xdc

File Description

File| Description
baud_gen.v| Generates UART timing signals.
uart_tx.v| Transmits 8-bit data serially.
uart_rx.v| Receives serial data and converts it into parallel data.
uart_top.v| Connects the transmitter, receiver and baud generator.
basys3_top.v| Connects the design to the Basys 3 board.
basys3_uart.xdc| Contains FPGA pin assignments and clock constraints.
README.md| Project documentation.

---

🔢 3. UART Frame Format

This project uses the 8-N-1 UART frame format.

Field| Description
Start bit| 1 bit (logic 0)
Data bits| 8 bits
Parity bit| Not used
Stop bit| 1 bit (logic 1)

The transmission starts with a start bit, followed by eight data bits. The least significant bit (LSB) is transmitted first. Finally, a stop bit is transmitted.

One complete frame contains 10 bits.

---

⚙️ 4. RTL Architecture

The design is divided into different Verilog modules.

4.1 Baud-Rate Generator

The Basys 3 board provides a 100 MHz clock.

The baud-rate generator produces a timing tick at 16 times the selected baud rate.

The default baud rate is 115200 bits per second.

DIVIDER = CLK_FREQ / (BAUD × 16)

         = 100000000 / (115200 × 16)

         = 54

The actual baud rate is approximately 115740.74 bits per second because the divider is an integer value.

4.2 UART Transmitter

The transmitter module is named "uart_tx".

It converts 8-bit parallel input data into serial data.

The transmitter contains four states:

State| Function
IDLE| Waits for the transmission request.
START| Sends the start bit (0).
DATA| Sends eight data bits, starting from LSB.
STOP| Sends the stop bit (1).

The busy signal indicates whether transmission is in progress.

4.3 UART Receiver

The receiver module is named "uart_rx".

It receives serial data and converts it into an 8-bit parallel output.

The receiver also uses four states:

State| Function
IDLE| Waits for the start bit.
START| Checks whether the start bit is valid.
DATA| Receives and stores eight data bits.
STOP| Checks the stop bit and completes reception.

The "done" signal indicates that data reception is complete.

The "framing_error" signal indicates an invalid stop-bit level.

4.4 Top-Level Integration

The "uart_top" module connects the baud-rate generator, transmitter and receiver.

The "basys3_top" module connects the complete UART system to the Basys 3 FPGA board.

---

🛠️ 5. Tools and Technologies

Tool| Purpose
Verilog HDL| Hardware description and RTL design
Xilinx Vivado| Synthesis, implementation and bitstream generation
Digilent Basys 3| FPGA development board
Artix-7 FPGA| FPGA device used in the board

---

🔌 6. Basys 3 FPGA Implementation

The project uses the switches, push buttons, UART pins and LEDs available on the Basys 3 board.

Board Interface

Board Signal| Function
clk| 100 MHz clock
btnC| Reset
btnU| Starts transmission
sw[7:0]| Selects 8-bit input data
sw[15]| Selects receiver input
RsRx| External UART receive input
RsTx| UART transmit output
led[7:0]| Displays received data
led[14]| Transmitter busy status
led[15]| Framing-error status

Receiver Input Selection

- "sw[15] = 0": Internal loopback mode.
- "sw[15] = 1": External UART receive mode.

---

🧪 7. Testing and Verification

The UART design can be checked using internal loopback mode.

In this mode, the transmitter output is connected internally to the receiver input.

Testing Procedure

1. Set "sw[15] = 0".
2. Select an 8-bit value using "sw[7:0]".
3. Press the "btnU" button.
4. The transmitter sends the data serially.
5. The receiver receives the transmitted data.
6. Check the received value on "led[7:0]".

Suggested Test Cases

Test| Input| Expected Output
Test 1| 00| 00
Test 2| A5| A5
Test 3| FF| FF

These are expected results. Actual observations should be added after performing the tests.

---

🧰 8. Vivado Implementation Steps

1. Open Xilinx Vivado.
2. Create a new RTL project.
3. Select the Basys 3 FPGA board.
4. Add all Verilog source files.
5. Add the "basys3_uart.xdc" constraints file.
6. Set "basys3_top" as the top module.
7. Run synthesis.
8. Run implementation.
9. Generate the bitstream.
10. Program the Basys 3 FPGA board.
11. Check the received data using the LEDs.

---

🚀 9. Future Improvements

- Add parity-bit generation and checking.
- Support different baud rates.
- Add a receive FIFO buffer.
- Improve error detection.
- Display received data on the seven-segment display.
- Add more simulation test cases.

---

📝 10. Conclusion

This project implements a UART communication system using Verilog HDL on the Basys 3 FPGA board.

The design contains a baud-rate generator, an 8-bit transmitter and an 8-bit receiver. The transmitter sends parallel data in serial form, and the receiver converts it back into parallel data.

The internal loopback option helps to check the transmission and reception process. The received data and status information are displayed using the LEDs.

---

Technologies: Verilog HDL · Xilinx Vivado · Digilent Basys 3 FPGA · Artix-7
