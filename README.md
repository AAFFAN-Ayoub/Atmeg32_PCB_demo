# ATmega32A Development Board — 4-Layer KiCad 9 PCB

A four-layer KiCad 9 hardware design for an **ATmega32A** microcontroller development board. The project features dual-rail power regulation, core MCU support circuitry, separated analog/digital ground planes, and an ICSP programming interface.

---

## Hardware Specifications

### Microcontroller & Core Circuitry
* **MCU:** ATmega32A-AU (`TQFP-44` package)
* **Clock:** External 16 MHz crystal oscillator with load capacitors
* **Reset & Decoupling:** Dedicated hardware reset circuit and local decoupling capacitors across power pins
* **Programming Interface:** Standard 6-pin ICSP/SPI-style header

### Power Architecture
* **Input:** 9 V DC barrel-jack input with input filtering and power status indicators
* **Regulated Rails:** Dual 5 V and 3.3 V regulated outputs (featuring an `LM1117DT-3.3` 3.3 V linear voltage regulator)
* **Grounding:** Dedicated digital (`GND`) and analog (`AGND`) ground planes

### PCB Stackup & Mechanicals
* **Board Dimensions & Material:** 1.6 mm thickness, 4-layer FR4
* **Layer Stackup:**
  1. **F.Cu** — Front signal/component layer
  2. **In1.Cu** — Inner power/ground plane
  3. **In2.Cu** — Inner power/ground plane
  4. **B.Cu** — Back signal/routing layer
* **Manufacturing Layers:** Front/back silkscreen, solder mask, and solder paste layers
* **Mechanical:** M3 mounting holes and optical fiducial markers for automated assembly

---

## Repository Structure

| File | Description |
| :--- | :--- |
| `Atmega32.kicad_pro` | Main KiCad 9 project and board configuration file |
| `Atmega32.kicad_sch` | Top-level root schematic linking hierarchical sheets |
| `Microcontroller.kicad_sch` | Hierarchical sheet: ATmega32A, 16 MHz crystal, reset, and decoupling |
| `Power.kicad_sch` | Hierarchical sheet: Barrel-jack input, voltage regulators, filtering, and LEDs |
| `Connector.kicad_sch` | Hierarchical sheet: 6-pin ICSP header, M3 mounting holes, and fiducials |
| `Atmega32.kicad_pcb` | 4-layer PCB layout and routing |
| `ATMEGA32pcb.pdf` | Exported PDF documentation of the board design |

---

## Getting Started

### Prerequisites
* [KiCad 9](https://www.kicad.org/) (or a newer compatible release)

### Opening the Project
1. Clone the repository to your local machine:
   ```bash
   git clone [https://github.com/AAFFAN-Ayoub/Atmeg32_PCB_demo.git](https://github.com/AAFFAN-Ayoub/Atmeg32_PCB_demo.git)
Navigate to the project directory and open Atmega32.kicad_pro in KiCad.

Fabrication & Gerber Export
To prepare the board for manufacturing:

Open Atmega32.kicad_pcb in the KiCad PCB Editor.

Run the Design Rules Checker (DRC) (Inspect → Design Rules Checker) to verify electrical and physical clearances against your fabricator's capabilities.

Open Plot (File → Plot), select your output directory, and generate the Gerber files along with the Excellon drill files (Generate Drill Files...).


<ElicitationsGroup message="Would you like to refine this README further?">
  <Elicitation label="Add a Bill of Materials (BOM) section template" query="Add a clean Markdown Bill of Materials (BOM) table template to the README for the ATmega32A, LM1117DT-3.3, crystal, and connectors."/>
  <Elicitation label="Make it more concise and minimal" query="Rewrite the README in a shorter, minimal style suitable for a quick portfolio showcase."/>
  <Elicitation label="Add a pinout and jumper configuration guide" query="Add a section documenting the 6-pin ICSP header pinout and power rail details for the ATmega32A board."/>
</ElicitationsGroup>   
