ATmega32 PCB Demo
A four-layer KiCad 9 PCB project for an ATmega32A microcontroller development board. The design includes power regulation, MCU support circuitry, and an ICSP programming connector.

Project Structure
Atmega32.kicad_pro — KiCad project and board configuration
Atmega32.kicad_sch — Root schematic containing hierarchical sheets
Atmega32.kicad_pcb — Four-layer PCB layout
Microcontroller.kicad_sch — ATmega32A, crystal, reset, and decoupling circuitry
Power.kicad_sch — DC input, regulation, filtering, and power indicators
Connector.kicad_sch — ICSP header, mounting holes, and fiducials
ATMEGA32pcb.pdf — Exported PCB document
Hardware Overview
ATmega32A-A in TQFP-44 package
16 MHz crystal
9 V DC barrel-jack input
5 V and 3.3 V regulated outputs
LM1117DT-3.3 3.3 V linear regulator
Digital and analog grounds
Reset circuitry and decoupling capacitors
Six-pin ICSP/SPI-style connector
M3 mounting holes and fiducials
1.6 mm, four-layer FR4 PCB
Front and back copper, silkscreen, solder mask, and solder paste layers
Opening the Project
Install KiCad 9 or a compatible KiCad version.
Clone or download this repository.
Open Atmega32.kicad_pro.
bash
git clone https://github.com/AAFFAN-Ayoub/Atmeg32_PCB_demo.git
Manufacturing
Open Atmega32.kicad_pcb in KiCad, verify the electrical and physical design rules, and export Gerbers and drill files using the KiCad PCB plot tools.

The board layout includes a preconfigured 1.6 mm stackup:

Front copper
Inner power plane
Inner power plane
Back copper
