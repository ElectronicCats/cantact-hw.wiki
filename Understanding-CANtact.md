# CANtact Overview
<---

## Pinout

<p align="center">
<img src="https://github.com/user-attachments/assets/…***" width="1100" height="650"/>
</p>

<div align="center">
<sup><sub> CANtact V1.2</sub></sup>
</div>

(REQ_PinNModules.jpg, edited).

## Turning on the board

CANtact does not require using batteries; using the USB cable is enough to energize the main board, whereas the OBDII connector receives the CAN signals from the bus. Then, these signals are driven to the main board throughout the RJ45 connector.

## Bootloader mode

The bootloader mode is helpful to update the board’s firmware to the latest version, or in case you suspect that the firmware has been corrupted.

To enter the bootloader mode, follow these instructions:

1. Unplug the CANtact’s main board from the PC.

2. Use a cable to temporarily shortcut the boot pins, as shown in the image below. (Bootloader_mode.jpg, edited).

3. While the pins are connected, plug the CANtact into the PC using a USB cable.

4. The CANtact device is now in DFU mode.

In the next section **_Get Started_**, we will explain in detail how to update the CANtact’s firmware.

## Modules

### STM32F042C6T6

This is a versatile entry-level microcontroller from STMicroelectronics' STM32 family, powered by the ARM Cortex-M0 core.

Among its key features, we find:

**Core, Power and Performance**

* Processor: ARM® 32-bit Cortex®-M0.

* Frequency: Up to 48 MHz.

* Architecture: High-performance RISC.

* Operating Voltage: 2.0 V to 3.6 V.

**Memory**

* Flash: 16 Kbytes for program and data storage.

* SRAM: 6 Kbytes with hardware parity checking.

**Peripherals and Connectivity**

* USB 2.0 Full-Speed: Interface capable of crystal-less operation thanks to an internal 48 MHz oscillator with automatic trimming.

* CAN: Interface supporting 2.0A and B active specifications.

**Communication Interfaces**

* 1 x I2C (supports Fast Mode Plus up to 1 Mbit/s).

* 2 x USART (with ISO7816, LIN, IrDA support, and auto baud rate detection).

* 2 x SPI (up to 18 Mbit/s), one multiplexed with an I2S interface for audio.

* 1 x HDMI CEC support.

### MCP2515

The MCP2515 is a popular stand-alone CAN (Controller Area Network) controller developed by Microchip. It is widely used to add CAN communication capabilities to microcontrollers (like Arduino or basic PICs) that do not have a built-in CAN peripheral.

* **CAN Version:** 2.0B (Active)

* **Max. Bit Rate:** 1 Mbps

* **Interface:** SPI (up to 10 MHz)

* **Voltage Range:** 2.7V – 5.5V

* **Buffers:** 3 Transmit / 2 Receive

* **Filters/Masks:** 6 Filters / 2 Masks
--->
