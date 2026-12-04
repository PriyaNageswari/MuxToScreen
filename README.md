# MuxToScreen – Verilog-Based LCD Display Controller

<p align="center">
  <b>From a 2-bit selection to an 11-character display — one MUX at a time.</b>
</p>

## 📌 Project Overview

MuxToScreen is a Verilog HDL-based LCD Display Controller that displays one of four predefined messages using a 2-bit selection input.

The design combines a Message Selection Multiplexer (MUX) and an FSM-based LCD Controller. The MUX selects the required message, while the controller handles LCD initialization, configuration, and sequential character transmission.

## ✨ Features

- Selection of four predefined messages using a 2-bit input.
- 11-character message handling using 8-bit ASCII data.
- FSM-based LCD initialization and control.
- Counter-based timing generation.
- 8-bit parallel LCD data interface.
- RS and EN control signal generation.
- Functional verification using a Verilog testbench.

## 🏗️ System Block Diagram

The overall architecture consists of a message selection MUX, an LCD controller FSM, and a 16×2 LCD interface.

<p align="center">
  <img src="images/LCD_block_dgm.png" width="850" alt="LCD Controller Block Diagram">
</p>

## ⚙️ RTL Architecture

The design consists of two major modules:

**1. Message Selection MUX (`lcd_using_mux`)**
- Accepts a 2-bit selection input `sel[1:0]`.
- Selects one of four predefined messages.
- Generates eleven 8-bit ASCII character values (A–K).

**2. LCD Controller (`lcd`)**
- Performs the LCD power-up waiting sequence.
- Sends initialization and configuration commands.
- Sets the LCD display address.
- Transmits selected characters sequentially.
- Generates RS, EN, and DATA output signals.

## 📝 Message Selection

| Selection Input | Displayed Message |
|:---:|---|
| `00` | HANUMAN |
| `01` | VIBHISHANA |
| `10` | PARASHURAMA |
| `11` | KRIPAVYALI |

Each message is represented using eleven 8-bit ASCII values. Unused character positions are filled with ASCII spaces.

## 🔌 RTL Schematic

The following image represents the RTL architecture of the LCD Display Controller generated using Xilinx Vivado.

<p align="center">
  <img src="images/LCD_sch.png" width="850" alt="Vivado RTL Schematic">
</p>

## 🧪 Simulation Results

The design was functionally verified using a Verilog testbench.

**Testbench Configuration:**
- Clock period: 10 ns.
- Simulation clock frequency: 100 MHz.
- Active-high asynchronous reset.
- Each message selection is tested for 15 ms.
- All four selection combinations are verified.

### Simulation Waveform

The waveform demonstrates message selection and the corresponding LCD data and control-signal activity.

<p align="center">
  <img src="images/LCD_sim.png" width="950" alt="LCD Controller Simulation Waveform">
</p>

## 🛠️ Tools and Technologies

| Category | Tools |
|---|---|
| Hardware Description Language | Verilog HDL |
| RTL Design | Xilinx Vivado |
| Simulation | Vivado |
| Verification | Verilog Testbench |
| Documentation | LaTeX (Overleaf) |

## 👥 Team Credits

This project was developed through teamwork, collaboration, and shared learning.

**Team Hanuman – Built for Accuracy**

| Team Member | Role |
|---|---|
| Priya Nageswari Karanam | Team Lead |
| Gayatri Galidevara | Team Member |
| Durga Umesh Arige | Team Member |
| Likhitha Paidi | Team Member |

A big thanks to every team member for their contributions, ideas, and efforts in bringing this project to life.

**Together, we turned logic into a display!** 💡

