# Custom High-Speed System Board: Cyclone IV GX FPGA & STM32H7 MCU

![Hardware](https://img.shields.io/badge/Hardware-Custom%20PCB-blue)
![FPGA](https://img.shields.io/badge/FPGA-Altera%20Cyclone%20IV%20GX-orange)
![MCU](https://img.shields.io/badge/MCU-STM32H7-red)
![Tool](https://img.shields.io/badge/Tool-KiCad%206-green)

A sophisticated high-speed system-on-board featuring the **Altera Cyclone IV GX (EP4CGX150)** FPGA and the high-performance **STM32H7** microcontroller. This project represents a complete hardware design cycle, from advanced schematic capture to multi-layer high-speed PCB layout.

## 🚀 Project Highlights

- **Core Components**: Integration of **EP4CGX150DF31C7N** (FPGA) and **STM32H7** (MCU), enabling a powerful hybrid processing environment.
- **High-Speed PCB Design**:
  - Multi-layer stackup optimization for signal integrity and power delivery.
  - Differential pair routing for high-speed communication interfaces.
  - Precise length matching and impedance control for DDR memory and high-speed I/O.
- **Hybrid Architecture**: STM32H7 acts as the master controller for system management, user interface, and FPGA configuration, while the Cyclone IV GX handles intensive parallel logic and high-speed data acquisition.
- **Robust Power Delivery Network (PDN)**: Complex multi-rail power system designed to meet the stringent requirements of high-end FPGAs.

## 🛠 Design Specifications

- **Toolchain**: KiCad 6.0
- **FPGA**: Intel/Altera Cyclone IV GX (F31 BGA package)
- **MCU**: STMicroelectronics STM32H7 Series
- **Memory Interfaces**: Supported external memory (SDRAM/Flash) with high-speed routing.
- **I/O Ports**: Comprehensive GPIO breakout, high-speed communication headers.

## 📂 Repository Structure

- `/Linh_Kien`: Custom KiCad library components, symbols, and footprints.
- `FPGA.kicad_sch`: Main system schematic.
- `FPGA.kicad_pcb`: Multi-layer high-speed PCB layout.
- `High-Speed PCB Design Guide.pdf`: Reference guide followed during the design process.

## 🔧 Future Work

- [ ] Firmware development for STM32H7 system management.
- [ ] Logic design for high-speed data bridging between MCU and FPGA.
- [ ] Hardware verification and signal integrity testing.

---
*This is my most advanced hardware project, demonstrating my capability to design complex, professional-grade electronic systems.*

**Designed by Pham Van Minh - Hanoi University of Science and Technology.**
