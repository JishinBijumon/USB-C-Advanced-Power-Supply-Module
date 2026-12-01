# USB-C PD Multi-Voltage Power Supply PCB

## Project Overview

This project involves the design and development of a **USB-C Power Delivery (PD) multi-voltage power supply PCB** using **EasyEDA**. The board is designed to negotiate different voltage profiles from a compatible USB-C PD power source and provide a selectable DC output voltage through DIP switches.

The PCB supports selectable voltage profiles of **5V, 9V, 12V, 20V, and 28V**, along with voltage indication LEDs, an error indicator, a 3.3V regulator circuit, and an output terminal.

The project focuses on practical PCB design, component placement, routing, power management circuitry, and hardware interface design.

---

## Features

- USB-C input interface
- USB Power Delivery (PD) voltage negotiation
- Selectable output voltage profiles:
  - 5V
  - 9V
  - 12V
  - 20V
  - 28V
- DIP switch-based voltage selection
- Dedicated LED indicators for output voltage selection
- Error indication LED circuit
- Integrated 3.3V regulator circuit
- I²C interface header
- DC output terminal connector
- PCB mounting holes
- PCB layout designed using EasyEDA

---

## Supported Output Voltage Profiles

The board is designed to request different voltage profiles from a compatible USB-C PD power source.

| Output Voltage | Selection |
|---|---|
| 5V | Default / S1 ON |
| 9V | S1 OFF, S2 OFF, S3 OFF |
| 12V | S1 OFF, S2 OFF, S3 ON |
| 20V | S1 OFF, S2 ON, S3 ON |
| 28V | S1 OFF, S2 ON, S3 OFF |

**Note:** `ON` represents a closed switch, while `OFF` represents an open switch. `X` indicates that the switch position does not affect that particular selection.

---

## Voltage Selection

The output voltage is selected using three DIP switches on the PCB.

| S1 | S2 | S3 | Selected Voltage |
|---|---|---|---|
| ON | X | X | 5V |
| OFF | OFF | OFF | 9V |
| OFF | OFF | ON | 12V |
| OFF | ON | ON | 20V |
| OFF | ON | OFF | 28V |

The DIP switches configure the voltage selection circuitry, which determines the requested USB-C PD voltage profile.

---

## PCB Design

The PCB was designed in **EasyEDA**, with functional blocks arranged to integrate the USB-C input, PD negotiation circuitry, voltage selection switches, voltage indication circuit, regulator section, and output connections.

### PCB Design Highlights

- Functional block-based component placement
- USB-C input and power management section
- DIP switch interface for voltage selection
- LED indicator circuitry
- Power routing and copper zones
- Through-hole and surface-mount components
- Output terminal interface
- Mounting holes for mechanical installation
- Silkscreen labels for voltage selection and component identification

---

## Hardware Functional Blocks

### 1. USB-C Input

The USB-C connector acts as the power input interface. A compatible USB-C Power Delivery source provides power and negotiates the requested voltage profile.

### 2. USB Power Delivery Negotiation

The PD negotiation circuitry is responsible for requesting the required voltage profile from the connected USB-C PD source.

The available output voltage depends on the capabilities of the connected charger or power source and the successful PD negotiation process.

### 3. Voltage Selection Circuit

Three DIP switches allow the user to select the desired voltage profile. The switch combinations configure the voltage selection logic.

### 4. Voltage Indicator Circuit

LED indicators are provided to indicate the selected voltage profile, making it easier to identify the intended output configuration.

### 5. Error Indicator

An error LED circuit is included to provide an indication of an error condition within the designed circuitry.

### 6. 3.3V Regulator

A dedicated regulator section provides a 3.3V supply for the circuitry requiring a lower operating voltage.

### 7. I²C Interface

An I²C header is included on the PCB for interfacing with compatible external devices or modules.

### 8. Output Connector

The output terminal provides a connection point for external circuits and electronic devices powered by the selected voltage profile.

---

## Tools Used

| Tool | Purpose |
|---|---|
| EasyEDA | Schematic capture and PCB design |
| PCB Layout Editor | Component placement, routing, copper zones and board layout |
| 3D PCB Viewer | Visual inspection of the PCB and component placement |

---

## Design Workflow

1. Defined the requirements for a USB-C PD multi-voltage power supply.
2. Designed the schematic and connected the required functional blocks.
3. Assigned component footprints.
4. Transferred the schematic into the PCB layout.
5. Arranged components based on their functional roles.
6. Routed the PCB connections.
7. Added copper zones, vias, mounting holes and silkscreen labels.
8. Reviewed the PCB layout using the 3D PCB viewer.

---

## PCB Views

### Schematic

The schematic represents the electrical connections between the USB-C input, PD negotiation circuitry, voltage selection switches, indicators, regulator section and output interfaces.

### PCB Layout

The PCB layout shows the component placement, routing, copper zones, mounting holes and overall board arrangement.

### 3D PCB View

The 3D view helps visualize the physical arrangement of components, connectors, DIP switches, LEDs and mounting holes.

---

## Applications

This PCB can be useful as a power source for electronics development and prototyping, provided the connected USB-C PD source supports the selected voltage profile and the board is appropriately rated.

Potential applications include:

- Electronics prototyping
- Embedded systems development
- PCB testing and experimentation
- DC power supply applications
- Hardware development and laboratory use

---

## Important Notes

- The output voltage depends on the capabilities of the connected USB-C PD source.
- Selecting a voltage does not guarantee that the connected source supports or successfully negotiates that voltage.
- The board should be used with a compatible USB-C PD charger or power supply.
- Maximum output current and power depend on the USB-C PD source, PCB design, components, connectors and thermal limitations.
- The design should be electrically validated before connecting sensitive or expensive equipment.
- Actual voltage, current capability, thermal performance, PD negotiation and safety compliance must be verified through testing.

---

## Project Status

**PCB Design: Completed**

The schematic and PCB layout were designed using EasyEDA. The project includes component placement, routing, voltage-selection interfaces, indication circuitry and PCB visualization.

Hardware fabrication, assembly and electrical validation should be documented separately when completed.

---

## Skills Demonstrated

- PCB Design
- Schematic Design
- EasyEDA
- Component Placement
- PCB Routing
- Power Supply Design Concepts
- USB-C Power Delivery Concepts
- Voltage Selection Circuitry
- Copper Zone Design
- Hardware Interface Design
- PCB Visualization and Design Review

---

## Author

**Jishin Bijumon George**

Electronics & Communication Engineering Graduate  
Interested in PCB Design, Embedded Systems and Hardware Development.

