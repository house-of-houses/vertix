# Vertix VCO

**A discrete triangle core VCO derived from the Electronotes ENS-76 tradition, with through-zero FM, hard and soft sync, and voltage-controlled waveshaping.**

> Status: **Design phase** — simulation and schematic in progress.

---

## Overview

Vertix is an original Eurorack VCO design based on the Electronotes ENS-76 Option 3 triangle core topology (Bernie Hutchins, 1977). The core architecture uses a discrete matched transistor pair exponential converter, LM13700 OTA integrator, and discrete Schmitt trigger — all following the ENS-76 design tradition.

Target format: 8–10HP Eurorack, ±12V power.

### Feature targets

- Triangle core topology (ENS-76 Option 3 derivation)
- Outputs: triangle, sine, pulse (sawtooth TBD)
- Through-zero FM (EN129-style current reversal)
- Hard sync and soft sync
- Voltage-controlled waveshaping / morphing
- 1V/oct, linear FM, exponential FM, PWM CV inputs
- Attenuators on modulation inputs

---

## Repository structure

```
vertix-vco/
├── hardware/           KiCad schematic and PCB files
│   ├── kicad/          Project files (.kicad_sch, .kicad_pcb, .kicad_pro)
│   ├── bom/            Bill of materials (CSV + interactive HTML)
│   └── gerbers/        Production Gerber files (per revision)
├── panel/              Panel design (KiCad PCB + SVG)
├── simulation/         LTspice simulation files
│   ├── ltspice/        .asc schematic files per circuit block
│   └── results/        Simulation screenshots and data
├── docs/               Design documentation
│   ├── design-notes.md Full design reference and circuit theory
│   ├── build-guide.md  Assembly guide (populated when PCB is ready)
│   └── calibration.md  Calibration procedure
├── README.md
├── CHANGELOG.md
└── LICENSE
```

---

## Design philosophy

Vertix does not use a VCO chip (CEM3340/AS3340). Every circuit block is discrete or built from generic op-amps and transistors. The goal is a well-understood, fully transparent design that can be modified, studied, and repaired indefinitely.

The Electronotes ENS-76 topology was chosen because:
- The triangle core has no capacitor reset transient, giving cleaner high-frequency tracking
- The OTA-based current source makes through-zero FM architecturally natural (current reversal rather than frequency clamping)
- The exponential converter design is extensively documented and well understood
- Proven lineage: CEM3340, Buchla 258/259, Roland SH-101, Oberheim OB-Xa all share this fundamental approach

---

## License

Hardware: [CERN-OHL-S-2.0](LICENSE)  
Documentation: [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/)

---

## References

See [docs/design-notes.md](docs/design-notes.md) for the full design reference, circuit theory, component sourcing, and reference design links.
