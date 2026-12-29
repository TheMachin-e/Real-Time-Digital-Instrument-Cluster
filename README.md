# ARM-Based Real-Time Digital Automotive Instrument Cluster

A real-time automotive digital instrument cluster prototype built using **dual ARM7 (LPC2129) microcontrollers** communicating over a **CAN 2.0A bus at 125 kbps**. Node A acquires vehicle telemetry (speed, engine temperature, fuel level) and driver control switches, packaging and transmitting them as CAN frames. Node B receives these frames via interrupt-driven CAN reception, updates physical status LEDs, and streams formatted telemetry to a UART serial terminal.

---

## Table of Contents

- [Features](#features)
- [System Architecture](#system-architecture)
- [Hardware & Software Requirements](#hardware--software-requirements)
- [Pinout & Peripheral Configuration](#pinout--peripheral-configuration)
- [CAN Bus Protocol & Message Specification](#can-bus-protocol--message-specification)
- [Repository Structure](#repository-structure)
- [How It Works](#how-it-works)
- [Build, Flash & Simulation](#build-flash--simulation)
- [Sample Serial Output](#sample-serial-output)
- [Future Enhancements](#future-enhancements)

---

## Features

- **Dual-Node Distributed Architecture:** Separates sensor acquisition (**Node A**) from instrument display/indication (**Node B**) over a shared Controller Area Network (CAN) bus, modeling real-world automotive ECU communication.
- **CAN 2.0A Communication (125 kbps):** Standard 11-bit identifiers with non-destructive bitwise arbitration (`0x100` higher priority than `0x101`) and acceptance filter configured to accept all frames (`AFMR = 2`).
- **Multi-Sensor Data Acquisition (Node A):**
  - **Vehicle Speed:** Simulated via a potentiometer connected to 10-bit ADC channel 2, scaled to `0–100 KM/H`.
  - **Engine Temperature:** Measured via an **LM35** sensor on ADC channel 0 using 20-sample software averaging to smooth noise.
  - **Fuel Level:** Simulated using an **HC-SR04** ultrasonic sensor measuring distance via Timer0 echo-pulse timing.
- **Interrupt-Driven Driver Controls (Node A):** External interrupts (`EINT0`, `EINT1`, `EINT2`) toggle **Headlight**, **Indicator**, and **Central Lock** states immediately on falling-edge triggers.
- **Real-Time Monitoring & Warnings (Node B):**
  - Interrupt-driven CAN reception (`can1_rx_handler`) and periodic **Timer1** interrupt refresh.
  - Physical status LEDs for **Headlight**, **Indicator**, **Central Lock**, and **Over-Temperature Warning** (active when temperature ≥ 50°C).
  - Live formatted telemetry output over **UART0 at 9600 baud**.
- **Keil Debugger Simulation Support:** Includes `p1_nodeB.ini` with preconfigured simulator buttons (`SW1`–`SW4`) to inject CAN test frames for standalone Node B verification.

---

## System Architecture

```text
+-----------------------------------+                     +-----------------------------------+
|        NODE A (TX Node)           |                     |        NODE B (RX Node)           |
|        LPC2129 (ARM7TDMI-S)       |                     |        LPC2129 (ARM7TDMI-S)       |
|                                   |                     |                                   |
|  - LM35 Temp Sensor   -> ADC0.0   |    CAN Bus          |  - CAN1 RX ISR      <- P0.25      |
|  - Speed Potentiometer-> ADC0.2   |   (125 kbps)        |  - Timer1 ISR       -> Display    |
|  - HC-SR04 Ultrasonic -> P0.8/9   |   CAN_H / CAN_L     |  - UART0 Terminal   -> 9600 bps   |
|  - Headlight Switch   -> EINT0    | ==================> |  - Status LEDs      -> P0.2–P0.4  |
|  - Indicator Switch   -> EINT1    |  (120Ω Terminated)  |  - Temp Alert LED   -> P0.11      |
|  - Central Lock Sw.   -> EINT2    |                     |                                   |
+-----------------------------------+                     +-----------------------------------+
```

---

## Hardware & Software Requirements

### Hardware
| Component | Quantity | Purpose |
| :--- | :---: | :--- |
| **LPC2129 Development Board** | 2 | ARM7TDMI-S MCU nodes (Node A & Node B) |
| **LM35 Temperature Sensor** | 1 | Engine temperature monitoring (`10 mV/°C`) |
| **Potentiometer** | 1 | Analog input for vehicle speed simulation |
| **HC-SR04 Ultrasonic Module** | 1 | Distance-based fuel level simulation |
| **Push-Button Switches** | 3 | Headlight, Indicator, and Central Lock toggles |
| **LEDs & Resistors** | 4 | Status indicators and over-temperature warning |
| **CAN Transceiver / Termination** | 1 bus | `CAN_H` / `CAN_L` differential bus with termination |
| **5V Regulated Power Supply** | 2 | Node power supply |

### Software & Tools
- **IDE & Compiler:** Keil µVision (ARM toolchain with `LPC21xx.h` headers)
- **Language:** Embedded C
- **Flashing Tool:** Flash Magic (transfers compiled `.hex` firmware to LPC2129)
- **Monitoring Tool:** UART Serial Terminal (9600 baud, 8N1)

---

## Pinout & Peripheral Configuration

### Node A (Transmitter / Acquisition Node)
| Peripheral / Function | Pin | Configuration / Notes |
| :--- | :--- | :--- |
| **CAN1 Bus** | `P0.25` (RD1) | `C1BTR = 0x001C001D` (125 kbps @ PCLK = 60 MHz) |
| **UART0 Debug** | `P0.0` / `P0.1` | 9600 baud (`VPBDIV = 1`, PCLK = 60 MHz) |
| **LM35 Temp Sensor** | `ADC0.0` | 10-bit ADC, 20-sample average |
| **Speed Potentiometer** | `ADC0.2` | 10-bit ADC, scaled to `0–100 KM/H` |
| **HC-SR04 TRIG / ECHO** | `P0.8` / `P0.9` | 10 µs trigger pulse; Timer0 measures echo width |
| **Headlight Switch** | `P0.16` (`EINT0`) | Falling-edge triggered external interrupt |
| **Indicator Switch** | `P0.14` (`EINT1`) | Falling-edge triggered external interrupt |
| **Central Lock Switch** | `P0.15` (`EINT2`) | Falling-edge triggered external interrupt |

### Node B (Receiver / Display Node)
| Peripheral / Function | Pin | Configuration / Notes |
| :--- | :--- | :--- |
| **CAN1 RX** | `P0.25` (RD1) | Interrupt-driven reception (`VIC` slot 2, channel 26) |
| **UART0 Terminal** | `P0.0` / `P0.1` | 9600 baud telemetry output |
| **Headlight LED** | `P0.2` | Active-low status LED |
| **Indicator LED** | `P0.3` | Active-low status LED |
| **Central Lock LED** | `P0.4` | Active-low status LED |
| **Temp Warning LED** | `P0.11` | Active-low warning (ON when `temp >= 50°C`) |

---

## CAN Bus Protocol & Message Specification

- **Bus Speed:** 125 kbps (`C1BTR = 0x001C001D` at `PCLK = 60 MHz`)
- **Frame Format:** Standard 11-bit Data Frame (`RTR = 0`, `DLC = 8`)
- **Transmission Cycle:** Every `200 ms` from Node A

| CAN ID | Priority | Payload Byte(s) | Signal | Range / Encoding |
| :---: | :---: | :--- | :--- | :--- |
| **`0x100`** | High | `byteA` | Vehicle Speed | `0 – 100` (KM/H) |
| **`0x100`** | High | `byteB` (Bit 0) | Headlight State | `1` = ON, `0` = OFF |
| **`0x100`** | High | `byteB` (Bit 1) | Indicator State | `1` = ON, `0` = OFF |
| **`0x100`** | High | `byteB` (Bit 2) | Central Lock State | `1` = ON, `0` = OFF |
| **`0x101`** | Normal | `byteA` | Fuel Distance | `cm` (`0` = FULL, `≤10` = 75%, `≤20` = 50%, `≤30` = 25%, `>30` = EMPTY) |
| **`0x101`** | Normal | `byteB` | Engine Temperature | `°C` (Warning LED ON if `>= 50°C`) |

---

## Repository Structure

```text
Real-Time-Digital-Instrument-Cluster/
├── Node_A/
│   ├── Node A_main.c          # Main acquisition loop & CAN TX scheduling
│   ├── adc_driver_A.c         # 10-bit ADC initialization & channel read
│   ├── can1_driver_A.c        # CAN1 initialization & polling transmit
│   ├── delay_A.c              # Timer0 blocking delays (s, ms, us)
│   ├── ext_intr_A.c           # EINT0–EINT2 ISRs for driver control switches
│   ├── fuel_sensor_A.c        # HC-SR04 ultrasonic trigger & echo timing
│   ├── uart0_driver_A.c       # UART0 driver (9600 bps debug output)
│   └── header.h               # Shared declarations, macros & CAN1 struct
├── Node_B/
│   ├── node_B_main_revised.c  # Main CAN RX processing, LEDs & UART output
│   ├── can1_driver_rx_B.c     # CAN1 RX ISR & VIC setup
│   ├── timer_intr_B.c         # Timer1 periodic interrupt for display refresh
│   ├── delay_B.c              # Timer0 blocking delays (s, ms, us)
│   ├── uart0_driver_B.c       # UART0 driver for serial cluster display
│   ├── p1_nodeB.ini           # Keil Debugger script for CAN frame simulation
│   └── header.h               # Shared declarations, macros & CAN1 struct
└── README.md
```

---

## How It Works

### Node A (Sensor & Switch Node)
1. Initializes `CAN1`, `UART0`, `ADC`, and external interrupts (`EINT0`–`EINT2`).
2. Checks switch interrupt flags (`hl`, `il`, `cl`) and toggles the corresponding bits in frame `0x100` (`byteB`).
3. Reads the potentiometer on `ADC0.2` and computes speed:
   ```c
   v1.byteA = (adc_value * 100) / 1023;
   ```
4. Triggers the HC-SR04 ultrasonic sensor with a 10 µs pulse, times the echo pulse with Timer0, and computes distance in cm: `dist = pw / 58`.
5. Samples the LM35 temperature sensor 20 times on `ADC0.0`, averages the result, and converts it to °C:
   ```c
   vout = (avg * 3.3) / 1023;
   temp = vout * 100;
   ```
6. Transmits CAN frames `0x100` and `0x101`, then waits `200 ms`.

### Node B (Instrument Cluster Node)
1. Initializes `CAN1`, `Timer1`, VIC interrupts, `UART0`, and GPIO pins for status/warning LEDs.
2. When a CAN frame arrives, `can1_rx_handler()` extracts `id`, `dlc`, `rtr`, `byteA`, and `byteB`, releases the receive buffer (`C1CMR = 1<<2`), and sets `flag = 1`.
3. Updates local telemetry variables based on CAN ID (`0x100` or `0x101`) and drives the over-temperature LED (`P0.11`) if `temp >= 50°C`.
4. On each `Timer1` interrupt toggle (`t_flag`), updates Headlight (`P0.2`), Indicator (`P0.3`), and Central Lock (`P0.4`) LEDs and prints formatted telemetry over `UART0`.

---

## Build, Flash & Simulation

### Hardware Deployment (Keil µVision + Flash Magic)
1. Create two separate **Keil µVision** projects targeting **NXP LPC2129**: one for `Node_A/` and one for `Node_B/`.
2. Add all `.c` files from each folder and ensure `header.h` is in the same directory (rename `header_A.h` / `header_B.h` to `header.h` if needed).
3. Build both targets to generate `.hex` files.
4. Flash each `.hex` file onto its respective LPC2129 board using **Flash Magic**.
5. Connect `CAN_H` and `CAN_L` between both nodes with termination resistors, and open a **UART Serial Terminal** at `9600 baud` on Node B.

### Standalone Simulation (Keil Debugger)
You can test **Node B** without physical CAN hardware using the included `p1_nodeB.ini` script:
1. Open the Node B project in Keil µVision and enter **Debug Mode**.
2. Load `p1_nodeB.ini` under *Debug → Options for Target → Initialization File*.
3. Use the generated toolbox buttons (`SW1`–`SW4`) to inject CAN frames:
   - **SW1:** `0x100` — Headlight ON (`byteB = 1`)
   - **SW2:** `0x101` — Fuel (`0x12`) & Over-Temp (`50°C`)
   - **SW3:** `0x100` — Indicator ON (`byteB = 2`)
   - **SW4:** `0x100` — Central Lock ON (`byteB = 4`)

---

## Sample Serial Output

```text
in nodeB

Headlight OFF
Indicator ON
Central Lock OFF
SPEED: 16 KM/H
Fuel level : 25% 
Temp : 35
```

---

## Future Enhancements

- Add a graphical TFT/LCD display interface for Node B instead of a UART serial terminal.
- Implement CAN acceptance filtering using hardware acceptance filter lookup tables instead of `AFMR = 2`.
- Add fault detection / bus-off recovery and timeout handling for stale sensor frames.
- Expand telemetry with RPM, battery voltage, and odometer logging.

---
  
*ARM-Based Real-Time Digital Automotive Instrument Cluster*
