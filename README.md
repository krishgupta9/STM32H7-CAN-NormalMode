# STM32H7 FDCAN Normal Mode

## Overview

This code demonstrates Classical CAN communication using the FDCAN peripheral on an STM32H7 microcontroller with STM32 HAL drivers. It includes CAN message transmission, interrupt-driven message reception, standard ID filtering, and GPIO-based reception indication.

The system periodically transmits CAN frames and listens for incoming messages using RX FIFO0 callbacks. When a new CAN frame is received, a GPIO pin is toggled to provide a simple hardware-level indication of successful reception.

---

## Hardware Used

* STM32H723ZGT Development Board
* CAN Transceiver : TJA1057 and MCP2551

---

## Software Used

* STM32CubeIDE
---

## CAN Configuration

### Pin Configuration
<img width="1321" height="1039" alt="image" src="https://github.com/user-attachments/assets/85cdfc38-a919-4ed9-86a8-f30cdf51a400" />

### Transmission

* Standard Identifier: `0x11`
* Data Length: 8 bytes
* Frame Type: Data Frame
* Format: Classical CAN
* Bit Rate Switch: Disabled
* Nominal Baud Rate: 500 Kbps

### Reception

* RX FIFO0 interrupt enabled
* Standard ID range filter configured from `0x00` to `0xFF`
* Callback function: `HAL_FDCAN_RxFifo0Callback()`

---

## Example Transmitted Data

```c
1, 2, 3, 4, 5, 6, 7, 8
```

---

## Project Structure

```text
STM32H7_NormalMode/
├── Core/
│   ├── Inc/
│   └── Src/
├── Drivers/
├── Debug/
├── .project
├── .cproject
└── README.md
```

---

## Applications

* Communication between BMS Master and Rear VCU
---

## Future Improvements

* CAN message formatting for motor controllers
* Implementing FDCAN and Bitrate switching

---

## Author

Krish Gupta

---
