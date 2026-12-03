# STM32 Digital Desk Clock

A KiCad hardware design for a digital desk clock built around an STM32 microcontroller, including schematic, PCB layout, 3D STEP model, drill file, and Gerber package[cite: 6].

---

## Specifications

| Parameter | Value |
| :--- | :--- |
| Microcontroller | STM32 family (STM32L031K6T6 / STM32) |
| Power Rail | Regulated 3.3V via MCP1700 from system_vcc / battery input |
| Boot Configuration | BOOT0 pulled to GND via 10k resistor |
| Design Tool | KiCad (schematic, PCB, drill, STEP, and Gerbers included)[cite: 6] |


## Repository Contents

```text
STM-BASED-DIGITAL-CLOCK-SCHEMATIC-main/
├── digital desk clock.kicad_sch    # KiCad schematic
├── digital desk clock.kicad_pcb    # KiCad PCB layout
├── digital desk clock.kicad_pro    # KiCad project file
├── digital desk clock.drl          # NC drill file
├── digital desk clock.step         # 3D mechanical model
├── digital desk clock.png          # Board render
├── gerbers.zip                     # Fabrication Gerber archive
├── .gitignore                      # Ignored files
└── README.md                       # Project documentation
```[cite: 6]

---

## Notes & Verification Checklist

- [ ] Verify schematic component values, footprints, and net connections in `digital desk clock.kicad_sch` against `digital desk clock.kicad_pcb`[cite: 6].
- [ ] Run Design Rule Check (DRC) in KiCad and confirm clearances, trace widths, and via sizes match fabricator capabilities.
- [ ] Confirm `gerbers.zip` and `digital desk clock.drl` are regenerated after any final PCB edits[cite: 6].
- [ ] Check `digital desk clock.step` clearance inside the desk enclosure or housing[cite: 6].

---

## License

Add a `LICENSE` file (such as MIT or CERN-OHL-P v2) before publishing.
