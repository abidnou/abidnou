# Hi, I'm Nour Abid 👋

**Electronics & Embedded Systems Engineer**: PCB design, STM32/ESP32 firmware, FreeRTOS, industrial protocols.
I design hardware end to end, from schematic and layout to firmware, bring-up and validation.
Experience in Tunisia, Germany (space and energy) and Canada (robotics).

📍 Tunis, Tunisia · ✉️ abiid.nour@gmail.com · [LinkedIn](https://www.linkedin.com/in/abid-nour/) · [Portfolio](https://nourabid.netlify.app/)

---

### 🛰️ Hardware design: PCB + firmware

| Project | What it is | Stack |
|---|---|---|
| [**cubesat-eps-board**](https://github.com/abidnou/cubesat-eps-board) | CubeSat 1U power system: solar MPPT charger, 3 switchable buses with current telemetry, kill switches, watchdog, CAN, PC/104 | KiCad 4-layer · Power · STM32 · CAN |
| [**sel-latchup-protection**](https://github.com/abidnou/sel-latchup-protection) | Latching current limiter against single-event latch-up: hardware trip in a few µs, auto power-cycle, latch-up injector | KiCad 4-layer · Analog · STM32 · Space |
| [**bms-4s-can**](https://github.com/abidnou/bms-4s-can) | 4S Li-ion battery management system: BQ76920 front end, MOSFET protection, balancing, state of charge, CAN telemetry | KiCad 4-layer · Power · STM32 · CAN |
| [**ice40-fpga-dev-board**](https://github.com/abidnou/ice40-fpga-dev-board) | FPGA development board (iCE40UP5K + FT2232H, USB-C, PMOD) with VHDL demo gateware and an open-source toolchain | KiCad 4-layer · VHDL · FPGA |

### ⚙️ Embedded firmware

| Project | What it is | Stack |
|---|---|---|
| [**stm32-freertos-power-monitor**](https://github.com/abidnou/stm32-freertos-power-monitor) | Power monitor on STM32F401: register-level drivers (no HAL), 5 FreeRTOS tasks, INA226, UART CLI, watchdog, Python dashboard | C · FreeRTOS · I2C · UART · CI |
| [**esp32-modbus-mqtt-gateway**](https://github.com/abidnou/esp32-modbus-mqtt-gateway) | Reads an energy meter over RS-485 / Modbus RTU and publishes JSON over MQTT; own Modbus master, unit tests, meter simulator | C · ESP-IDF · Modbus · MQTT |
| [**cansat-stm32-freertos**](https://github.com/abidnou/cansat-stm32-freertos) | CanSat flight computer (ENSTAB capstone): GPS, temperature and pressure sensors, LoRa telemetry, Firebase, custom PCB | C++ · FreeRTOS · LoRa · PCB |

### ⚡ Power electronics and other projects

| Project | What it is | Stack |
|---|---|---|
| [**wireless-power-transfer**](https://github.com/abidnou/wireless-power-transfer) | Resonant inductive power transfer: LTspice simulation, bench prototype, design calculator | Power · LTspice |
| [**tesla-coil-power-electronics**](https://github.com/abidnou/tesla-coil-power-electronics) | High-voltage oscillating SMPS driving a Tesla coil, with PCB layout and a tuning calculator | Power · HV · PCB |
| [**lunar-base-simulation**](https://github.com/abidnou/lunar-base-simulation) | IEEE TSYP challenge: lunar base in Unreal Engine 5 with an ESP32 + LoRa link to an orbiting station | ESP32 · LoRa · UE5 |
| [**darto-pm-test-bench**](https://github.com/abidnou/darto-pm-test-bench) | Automated data acquisition and live plots for a sensor test machine, with Excel export | LabVIEW · Arduino |

### 🛠️ Tech stack

**Hardware:** KiCad · Altium Designer · LTspice · Eagle · schematic & PCB layout · DFM/BOM · power electronics (SEPIC, SMPS, DC-DC) · EMC · oscilloscope

**Embedded:** STM32 · ESP32 · FreeRTOS · bare-metal · FPGA (VHDL, Verilog) · Raspberry Pi / CM4 · JTAG/SWD

**Protocols:** CAN · Modbus RTU/TCP · SPI · I2C · UART · LoRa · MQTT · HTTP

**Software:** C · C++ · C# · Python · MATLAB · LabVIEW · ROS · Git · GitHub Actions

### 🌍 Languages

English (C1) · French (C1) · Arabic (native)
