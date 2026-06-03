MacroKey Hackpad
A custom 3-key macropad built for the Hack Club Hackpad challenge, featuring a Seeed Studio XIAO RP2040 microcontroller, mechanical switches, and a 3D-printed sandwich case. 

(Insert a photo of your assembled macropad here)

📋 Overview
This project is a fully open-source macropad designed from scratch using KiCad (PCB), Fusion 360 (Case), and QMK (Firmware).  It serves as a beginner-friendly introduction to custom keyboard design, following the Hack Club DIY guide. 

Key Features:

🔢 3 Mechanical Keys (MX-style switches)
🧠 Seeed Studio XIAO RP2040 Microcontroller
🔌 USB-C Connection
📦 Sandwich-mount 3D printed case
💻 QMK Firmware with customizable keymaps 
📸 Design Previews
Schematic
(Insert screenshot of your KiCad schematic showing 3 switches connected to pins D9, D10, D11) 

PCB Layout
(Insert screenshot of your KiCad PCB layout, preferably in 3D view) 

Case Assembly
(Insert screenshot of your Fusion 360 case assembly showing top plate and bottom shell) 

🛠️ Bill of Materials (BOM)
Component	Quantity	Description	Source
Microcontroller	1	Seeed Studio XIAO RP2040	Hack Club Kit
Switches	3	MX-style Mechanical Switches	Hack Club Kit
Diodes	3	1N4148 Through-Hole Diodes	Hack Club Kit
Pin Headers	1	2x7 Female Headers (for XIAO)	Hack Club Kit
Screws	4	M3×16mm Standoffs/Screws	Hack Club Kit
Keycaps	3	Blank DSA Keycaps	Hack Club Kit

All parts sourced from the official Hack Club Hackpad kit. 

📂 Repository Structure
This repository follows the official Hackpad submission guidelines:

macrokey/
├── README.md
├── CAD/
│   └── assembled-model.STEP      # Full assembly in STEP format
├── PCB/
│   ├── macrokey.kicad_pro
│   ├── macrokey.kicad_sch
│   └── macrokey.kicad_pcb
├── Firmware/
│   ├── rules.mk                  # QMK build rules (MCU = RP2040)
│   ├── config.h                  # QMK configuration
│   ├── keymap.c                  # Key mappings (3 keys)
│   └── info.json                 # Keyboard layout definition
└── production/
    ├── gerbers.zip               # PCB manufacturing files
    ├── Top.STEP                  # Top plate for 3D printing
    ├── Bottom.STEP               # Bottom shell for 3D printing
    └── firmware.uf2              # Compiled QMK firmware

🚀 Build Instructions
1. PCB Fabrication
The production/gerbers.zip file contains all necessary files for ordering from JLCPCB or PCBWay. 

Layers: 2
Thickness: 1.6mm
Finish: HASL (Lead-Free)
Dimensions: ~58mm × 19mm (fits within 100×100mm limit)
2. Case Printing
The case files in production/ are designed for FDM 3D printing. 

Material: PLA or PETG
Infill: 20-40%
Supports: Minimal (check orientation for USB cutout)
Tolerance: 0.4mm clearance for PCB fitment
Assembly:

Insert M3 heatset inserts into the bottom case.
Place the PCB into the bottom shell.
Align the top plate and secure with M3×16mm screws. 
3. Firmware Flashing
This project uses QMK Firmware optimized for the XIAO RP2040. 

Default Keymap:

Key 1: KC_A (Letter A)
Key 2: KC_B (Letter B)
Key 3: KC_C (Letter C) 
Flashing Steps:

Hold the BOOT button on the XIAO RP2040. 
Plug in the USB-C cable while holding BOOT.
Drag and drop production/firmware.uf2 onto the RPI-RP2 drive.
The keyboard will reset and be ready to use.
To customize keys, edit Firmware/keymap.c and recompile using the QMK CLI or VS Code extension. 

🧠 Design Notes
PCB: The XIAO RP2040 is mounted on the bottom layer (flipped) to allow USB-C access from the side.  Switches are wired directly to pins D9, D10, and D11 with 1N4148 diodes for direct-pin configuration. 
Case: Designed as a sandwich mount with a 3mm thick plate and 10mm tall bottom shell (13mm total height). USB cutout ensures cable clearance.
Libraries: Uses the Hack Club KiCad Care Package for XIAO RP2040 and MX switch footprints. 
📄 License
This project is open source under the CERN Open Hardware Licence v2 (hardware) and GPL v3.0 (firmware). Feel free to modify, distribute, and build your own version! 

Submitted for the Hack Club Hackpad Challenge by @zenongod
