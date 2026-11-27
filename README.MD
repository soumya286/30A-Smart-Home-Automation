
# 🏠 30A Smart Home Automation System Using ESP32

*Designing an ESP32-based smart home automation controller with relay switching, optocoupler isolation, and a custom PCB designed using KiCad 10.0.5.*

---

## 📌 Table of Contents

- <a href="#overview">Overview</a>
- <a href="#business-problem">Problem Statement</a>
- <a href="#project-objectives">Project Objectives</a>
- <a href="#system-architecture">System Architecture</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#hardware-components">Hardware Components</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#circuit-design">Circuit Design</a>
- <a href="#pcb-design">PCB Design Using KiCad</a>
- <a href="#project-gallery">Project Gallery</a>
- <a href="#working-principle">Working Principle</a>
- <a href="#expected-features">Expected Features</a>
- <a href="#applications">Applications</a>
- <a href="#project-status">Project Status</a>
- <a href="#future-scope">Future Scope</a>
- <a href="#author--contact">Author & Contact</a>

---

<h2><a class="anchor" id="overview"></a>Overview</h2>

This project focuses on designing a **30A Smart Home Automation System using ESP32-WROOM-32** to control electrical loads through relay-based switching.

The system integrates an AC-DC power supply, voltage regulator, optocouplers, transistor-based relay drivers, push buttons, and LED indicators.

The complete circuit schematic and PCB layout are designed using **KiCad 10.0.5**, with an emphasis on compact PCB design, control isolation, and power distribution.

**Note:** 30A is the intended design target. The actual current-carrying capacity has not yet been verified through component-rating checks, fabrication, and load testing.

---

<h2><a class="anchor" id="business-problem"></a>Problem Statement</h2>

Traditional home automation systems often require multiple separate modules, additional wiring, and external relay boards.

This project aims to address these challenges by developing an integrated PCB-based controller that:

- Combines the microcontroller and relay driver circuits on one PCB.
- Provides an isolated control interface using optocouplers.
- Supports multiple electrical load control channels.
- Reduces external wiring and improves circuit integration.
- Provides a foundation for future IoT-based automation.

---

<h2><a class="anchor" id="project-objectives"></a>Project Objectives</h2>

- Design an ESP32-based home automation controller.
- Develop relay driver circuits using S8050 transistors.
- Implement PC817 optocoupler-based control interfaces.
- Design regulated 5V and 3.3V power supply sections.
- Develop the complete schematic and PCB layout using KiCad.
- Review electrical connections and PCB design rules.
- Prepare the design for future fabrication and hardware testing.

---

<h2><a class="anchor" id="system-architecture"></a>System Architecture</h2>

The proposed system consists of four major functional blocks:

1. **Power Supply:** HLK-PM01 AC-DC module for isolated low-voltage power conversion.
2. **Voltage Regulation:** AMS1117-3.3 regulator for the ESP32 supply.
3. **Control Unit:** ESP32-WROOM-32 for processing control inputs and generating relay-control signals.
4. **Relay Driver:** PC817 optocouplers and S8050 transistors for relay switching control.

---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

- KiCad 10.0.5 (Schematic Capture and PCB Layout)
- ESP32-WROOM-32 (Microcontroller)
- Arduino IDE / Embedded C (Planned Firmware Development)
- PCB Routing and Footprint Design
- Electrical Rules Check (ERC)
- Design Rules Check (DRC)
- GitHub (Project Documentation)

---

<h2><a class="anchor" id="hardware-components"></a>Hardware Components</h2>

| Component | Purpose |
|---|---|
| ESP32-WROOM-32 | Main microcontroller |
| HLK-PM01 | AC-DC power supply |
| AMS1117-3.3 | 3.3V voltage regulation |
| PC817 | Optocoupler interface |
| S8050 | Relay driver transistor |
| RAYEX L90AS | Relay switching |
| PR13-5V-450-1C | Relay switching |
| 1N4148 | Diode |
| LEDs | Status indication |
| Resistors | Current limiting and pull-up |
| Capacitors | Power supply filtering |
| Push Buttons | Reset and boot control |
| Screw Terminals | Power and external connections |

---

<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

```text
30A-Smart-Home-Automation/
│
├── .history/                  # KiCad file history and backups
│
├── Footprint/                 # Custom PCB footprints
│
├── Images/                    # Project images and screenshots
│
├── kicad file/                # Main KiCad project files
│
└── README.md                  # Project documentation
```

---

<h2><a class="anchor" id="circuit-design"></a>Circuit Design</h2>

The complete schematic is divided into the following sections:

- AC-DC Power Supply
- ESP32 Microcontroller Interface
- UART Programming Interface
- Relay Driver Circuits
- PC817 Optocoupler Interface
- Reset and Boot Circuit
- LED Status Indicators
- External Switch Inputs

---

<h2><a class="anchor" id="pcb-design"></a>PCB Design Using KiCad</h2>

The PCB design process includes:

- Schematic capture and component selection.
- Footprint assignment.
- Component placement and board outline creation.
- Track routing and copper zone configuration.
- High-voltage and low-voltage separation considerations.
- ESP32 antenna keep-out consideration.
- 3D PCB visualization.
- Electrical Rules Check (ERC).
- Design Rules Check (DRC).

**ERC Report (07 November 2026):**

- Total messages: 35
- Errors: 1
- Warnings: 34

The reported issues include an undriven ESP32 EN pin, unconnected wire endpoints, isolated labels, and a relay symbol library mismatch. Corrections and re-verification are pending.

---

<h2><a class="anchor" id="project-gallery"></a>📸 Project Gallery</h2>

### 1. Circuit Schematic

![Circuit Schematic](circuit_schematic.jpg)

### 2. 3D PCB View

![3D PCB View](pcb_3d_view.png)

---

<h2><a class="anchor" id="working-principle"></a>Working Principle</h2>

1. AC mains is supplied to the HLK-PM01 power module.
2. The module provides an isolated low-voltage DC output.
3. The AMS1117-3.3 regulator supplies the ESP32.
4. The ESP32 processes the intended control inputs.
5. Control signals pass through the PC817 optocouplers.
6. S8050 transistors drive the relay coils.
7. The relays switch the connected electrical loads.

---

<h2><a class="anchor" id="expected-features"></a>Expected Features</h2>

- ESP32-based smart load control.
- Two relay-control channels.
- Optocoupler-based control interface.
- Manual switching through external inputs.
- LED-based status indication.
- UART programming and debugging interface.
- Integrated custom PCB design.

---

<h2><a class="anchor" id="applications"></a>Applications</h2>

- Residential lighting automation.
- Electrical appliance control.
- Smart building automation.
- IoT-based home automation development.
- Embedded systems and relay-control applications.

---

<h2><a class="anchor" id="project-status"></a>Project Status</h2>

**Current Stage: Schematic and PCB Design**

The circuit schematic and PCB layout have been developed using KiCad 10.0.5.

Fabrication, hardware assembly, firmware testing, and validation of the intended 30A current capacity are pending.

---

<h2><a class="anchor" id="future-scope"></a>Future Scope</h2>

- Develop ESP32 firmware for automated load control.
- Integrate Wi-Fi-based remote switching.
- Develop a mobile application or web dashboard.
- Add power and energy monitoring.
- Implement overcurrent and surge protection.
- Perform thermal and load testing.
- Verify relay, connector, and PCB current ratings.
- Validate electrical isolation and safety.

---

<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

**Soumya Ranjan Dash**  
Electronics & Communication Engineering  
Embedded Systems | PCB Design | IoT

📧 Email: [dashsoumyaranjan58@gmail.com](mailto:dashsoumyaranjan58@gmail.com)

🔗 [LinkedIn](https://www.linkedin.com/in/soumya-ranjan-dash-70077a349/)

---

⭐ If you find this project interesting, feel free to explore the repository!
