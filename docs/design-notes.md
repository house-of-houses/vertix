# Vertix VCO: design notes and research reference

This document contains the circuit theory, component trade-offs, reference designs, simulation guidance, and sourcing information for the Vertix VCO design.

---

## Summary

A pure Electronotes EN1/EN2/EN3 derivation is fully buildable today with modern components. The triangle core topology (ENS-76 Option 3) is the ideal foundation for a TZFM-capable Eurorack VCO. The critical path centers on three decisions: transistor pair selection (THAT340 recommended for 2025), tempco sourcing (Akaneohm 1KΩ/2KΩ from specialty suppliers), and timing capacitor (C0G ceramic has eclipsed polystyrene).

---

## 1. Electronotes ENS-76 VCO options

Bernie Hutchins published the ENS-76 VCO Options in Electronotes #75 (March 1977), co-authored with Terry Mikulic. The Preferred Circuits Collection (292 pages, through July 1986) organized these as VCO-1 through VCO-7. The community shorthand "EN1/EN2/EN3" maps to ENS-76 Options 1, 2, and 3 respectively.

### Option 1 (EN1) — sawtooth core

An exponential current charges capacitor C1. An LM311 comparator fires at +5V, triggering a FET to rapidly discharge C1 in ~400ns. The sawtooth is the native waveform; triangle is derived via full-wave rectification with a counterglitch circuit. A **Franco compensation resistor** (R* × C1 ≈ switching time) corrects high-frequency tracking errors caused by finite reset time.

Full text available at: https://www.synthsource.com/ens76/vco.html

### Option 2 (EN2) — sawtooth core with OTA sine shaper

"Workhorse VCO" orientation with variable sawtooth PWM and a CA3080 OTA-based sine shaper. The OTA approach became a hallmark of Electronotes designs.

### Option 3 (EN3) — triangle core — **this is Vertix**

The integrator current direction alternates continuously via a Schmitt trigger/comparator. When the ramp reaches the positive threshold, the comparator reverses the current; at the negative threshold, it flips back. Triangle wave is produced natively. Square wave falls out of the comparator output for free.

The OTA (CA3080 or LM13700) is the voltage-controlled current source: the exponential converter sets its bias current (I_abc), controlling frequency, while the Schmitt trigger output controls polarity. Hutchins published a discrete transistor Schmitt trigger in AN-20 (December 1976) — preferred over op-amp triggers for switching speed at high frequencies.

**Why EN3 for Vertix**: current reversal is the native operating mechanism of a triangle core, which directly enables TZFM without architectural contortions. No reset dead time, no FET discharge pulse, no Franco compensation required.

### Electronotes materials access

- Free online collection: http://electronotes.netfirms.com/free.html
- EN129 PDF: http://electronotes.netfirms.com/EN129.pdf
- Synth DIY Wiki index: https://sdiy.info/wiki/Electronotes

---

## 2. Through-zero FM

Standard linear FM injects a modulation current creating a frequency deviation in Hz/V. When modulation swings negative enough to push net frequency below zero, a standard VCO clips at DC. TZFM allows the oscillator to reverse direction, passing smoothly through zero frequency.

### Implementation principle

On a triangle core, FM modulation current I_fm is summed with the exponential converter current I_exp at the integrator input:

```
I_total = I_exp × sign(comparator) + I_fm
```

When |I_fm| exceeds I_exp, the net current reverses polarity regardless of comparator state, and the triangle wave reverses mid-ramp.

### EN129 (Electronotes AN-129, 1981)

By Douglas Kraul and Bernie Hutchins. Listed as VCO-7 in the Preferred Circuits Collection (pp. 121–131). Uses full-wave rectification of the FM modulation signal combined with polarity switching of the output waveform, synchronized to the modulation signal's sign. Uses a CA3080 OTA with a servo technique for current control.

The Tobinski/Dannysound EN129 is the definitive modern Eurorack implementation: 12HP, all-analog triangle core with TZFM, simultaneous sine/triangle/sawtooth/square/pulse, PWM, soft sync, and LFO mode.
- Schematics: https://www.tobinski-audio.com/modules/en129
- Build thread: https://www.modwiggler.com/forum/viewtopic.php?t=203665

### Practical TZFM challenges

- DC offset in the FM signal shifts the zero-crossing asymmetrically, causing pitch shift. Include a dedicated "through-zero offset" trim control.
- Waveform quality degrades near zero frequency because comparator switching glitches become proportionally large.
- Power supply isolation is critical. Use ferrite bead isolation on frequency control lines.

### Alternative TZFM approaches

- Ian Fritz Teezer: sawtooth core TZFM using CA3280 OTA. https://ijfritz.byethost4.com/teezer_board_a_doc.pdf
- Ian Fritz non-OTA triangle core: ADG431 analog switches for current commutation, tracking better than 0.1% from 100Hz to 40kHz. http://ijfritz.byethost4.com/sy_cir4.htm

---

## 3. Exponential converter design

Exploits the BJT Ebers-Moll relationship: Ic = Is × exp(Vbe/Vt). A matched transistor pair in a current-mirror topology eliminates Is dependence. The remaining temperature dependence is in Vt = kT/q, varying at +3350 ppm/°C — compensated by a PTC tempco resistor in the CV scaling network.

### Classic Electronotes topology

- Tempco (1KΩ or 2KΩ, +3300 ppm/°C) as lower leg of a voltage divider with ~54KΩ scale trimmer
- Multiple 100KΩ 1% input resistors feeding a summing amplifier with 2KΩ feedback
- Servo op-amp forces 5–10µA reference current through the reference transistor via 1–1.5MΩ resistor to positive rail

### Transistor pair options (2025)

| Part | Type | Vos | Package | Status | Source |
|------|------|-----|---------|--------|--------|
| **THAT340P14-U** | 2×NPN + 2×PNP matched array | ±0.5mV typ | DIP-14, SOIC-14 | Active | KA Electronics, SynthCube, Mouser |
| SSM2212RZ | Matched NPN pair | <100µV | SOIC-8 only | Active | DigiKey ~$10 |
| BCM847DS/857DS | Matched NPN/PNP pair | ≤2mV | SOT-457 | Active | DigiKey ~$0.55 |
| AS3046 | 5×NPN array | up to 5mV | DIP-14 | Active | Electric Druid |
| Discrete 2N3904/3906 | Single BJT | manual match | TO-92 | Active | Universal |

**Recommendation: THAT340P14-U.** Only option combining high performance, active production, and DIP availability for prototyping. PNP pair for expo converter, NPN pair for sine shaper — both on one thermally coupled die, one tempco resistor manages both.

Reference: https://thatcorp.com/that-300-series-low-noise-matched-transistor-arrays/

---

## 4. Hard and soft sync

A triangle core has two simultaneous sync requirements: reset the integrator to a known voltage AND force the ramp direction into the correct state. Simply shorting the capacitor resets voltage but leaves direction undefined.

### Hard sync

Use an analog switch or FET to force the integrator output to the negative peak while simultaneously forcing the comparator into the state that commands an upward ramp.

Ian Fritz's approach using ADG431 analog switches provides clean sync with accurate and stable threshold voltages derived from ±6.9V references.

### Soft sync

Most common approach: inject the sync signal into the comparator threshold, momentarily shifting the trip point and causing an early direction reversal.

**Reversing soft sync** simply reverses current direction rather than resetting to a peak — uniquely suited to triangle cores, produces a "wobbling" sync sound.

### Implementation plan for Vertix

- Comparator-based sync detector (AC-coupled input, edge detection)
- Analog switch for hard reset (force integrator to negative peak + set direction)
- Separate injection path into the Schmitt trigger for soft sync

---

## 5. Waveshaping

### Triangle-to-sine

Best achieved with a differential pair waveshaper. Two matched BJTs in a long-tailed pair have a natural tanh transfer function.

- Basic differential pair: ~3% THD
- With emitter degeneration resistors: ~0.2% THD (Meyer/Sansen/Lui/Peeters, IEEE 1976)
- J. Donald Tillman improved method (2020): subtract β×triangle (β≈0.710) from tanh output, <0.028% error, 3 op-amps + matched pair

Reference: https://till.com/articles/sineshaper/index.html

The THAT340's NPN pair is ideal for the sine shaper, sharing the same die as the expo converter transistors.

### Triangle-to-sawtooth

Sum the triangle with the square wave from the core at the correct amplitude ratio. The square wave lifts one half of the triangle to create a continuous ramp. A trim pot nulls offsets.

### Pulse width modulation

Compare the triangle against a variable DC threshold (comparator). Triangle-core PWM moves both edges symmetrically, eliminating the slight vibrato artifact present during rapid modulation on saw-core designs.

### Self-modulation (NLC approach)

Route the VCO's own output through an internal FM VCA back to the FM input. Creates voltage-controlled waveshaping: sine and triangle morph toward pulse shapes as self-modulation depth increases.

Reference: https://www.nonlinearcircuits.com/modules/p/kareishuu-vco

---

## 6. Modulation inputs and CV architecture

### 1V/oct input

- 100KΩ 0.1% metal film resistors feeding an inverting summing amplifier
- 2KΩ feedback resistor incorporating the tempco, providing gain -0.02 (scaling 1V to ~20mV)
- Scale trimmer adjusts to precise 17.9mV/V needed at 25°C

### Exponential FM

Connects to the same summing node as 1V/oct through a 100KΩ resistor with an attenuverter for depth and polarity control.

### Linear FM / TZFM

Must inject current directly into the integrator's current source, not the expo converter input. AC coupling (series capacitor) blocks DC to prevent detuning. For TZFM the FM signal drives the bipolar input of the OTA.

### PWM CV

Sums a variable DC level with the CV input at one terminal of the pulse-width comparator. Knob sets base pulse width; CV input modulates around this setpoint.

### Attenuverters

For 10HP, 2–3 on-board attenuverters are practical using half a TL074. Center-detented linear pot: at center no signal, CW = non-inverted unity, CCW = inverted unity.

---

## 7. Component sourcing (2025)

### Tempco resistors

| Source | Part | Value | Price |
|--------|------|-------|-------|
| Thonk | Akaneohm LT16S | 1KΩ ±1%, +3300ppm/°C | £0.90 |
| Modular Addict | Various | 1KΩ or 2KΩ | ~$1–2 |
| SAMODULAR | Various | incl. 1.87KΩ | various |

Note: Akaneohm production status uncertain. SMD alternative: two Panasonic ERA-S33 series 500Ω resistors in series.

### Timing capacitor

C0G/NP0 ceramic 1nF is the recommended choice over polystyrene.
- Temperature coefficient: ±30 ppm/°C (better than polystyrene)
- Confirmed by Tony Oakley and Ian Fritz as equivalent or superior
- Polystyrene is largely discontinued by major manufacturers

### Key ICs

| Part | Purpose | Status | Price (approx) |
|------|---------|--------|----------------|
| THAT340P14-U | Matched quad transistor array | Active | ~$7 |
| LM13700 | Dual OTA | Active | ~$1.50 |
| TL074 | Quad JFET op-amp | Active | ~$0.80 |
| LF356 / CA3140 | Integrator op-amp (low bias current) | Active | ~$1–3 |
| LM319 | Dual comparator | Active | ~$0.60 |
| ADG431 | Quad analog switch (sync) | Active | ~$5 |

Estimated BOM cost for expo converter and core: **under €25–30**.

---

## 8. Reference designs

### Electronotes-derived

| Design | Core | TZFM | Open source | URL |
|--------|------|------|-------------|-----|
| NLC Kareishuu | EN3 OTA | No | PCBs + PDF | https://nonlinearcircuits.com/modules/p/kareishuu-vco |
| Tobinski EN129 | EN129 OTA | Yes | Schematics via Thonk | https://tobinski-audio.com/modules/en129 |
| Dunnington 258D | EN3 OTA | No | Full KiCad on GitHub | https://github.com/DunningtonAudio/258D |
| Thomas Henry VCO-1 | EN3 CA3080 | No | PDF personal use | https://birthofasynth.com/Thomas_Henry/Pages/VCO-1.html |
| René Schmitz VCO6 | EN129-style | Yes | Schematic online | https://schmitzbits.de/vco6.html |

### Advanced reference

| Design | URL |
|--------|-----|
| Ian Fritz triangle VCO | http://ijfritz.byethost4.com/sy_cir4.htm |
| Electric Noodle Box Prism | https://electricnoodlebox.com/diy-pages/prism-triangle-core-voltage-controlled-oscillator/ |
| North Coast MSK-013 | https://northcoastsynthesis.com/products/msk-013-middle-path-vco-sdiy-kit.html |
| Kassutronics VCO series | https://kassu2000.blogspot.com/2015/12/vco-part-1-core.html |
| North Coast expo converter article | https://northcoastsynthesis.com/news/exponential-converters-and-how-they-work/ |

---

## 9. LTspice simulation strategy

### Triangle core setup

- Model integrator as a real op-amp (TL072 or LF356) with 1nF feedback capacitor
- Use `.ic V(tri_out)=0.1` to break symmetry and start oscillation
- Use `.tran startup` to ramp supply voltages from 0V over ~20µs

### Expo converter verification

- Model matched pair with two identical BJT instances (2N3906 for PNP)
- Include reference transistor in servo op-amp feedback loop
- Use `.step param Vcv 0 5 1` to verify frequency doubling per volt
- Use `.four 1000 V(sine_out)` to measure THD

### Temperature sweep

```spice
.step temp 0 50 5
R_tempco node1 node2 2k tc=0.0035
```

Target: <50 ppm/°C drift.

### Convergence tips

- `.options method=gear` for oscillator circuits
- `TRTOL=40` for relaxed tolerance
- 1pF parasitic capacitances across transistor junctions if convergence fails
- `.tran 0 20m 0 1u` for a 1kHz oscillator

### Simulation file plan

```
simulation/ltspice/
├── 01-expo-converter.asc       Exponential converter, 1V/oct verification
├── 02-triangle-core.asc        Triangle core oscillator, bare
├── 03-tzfm.asc                 Through-zero FM behavior
├── 04-sine-shaper.asc          Differential pair sine conversion, THD
├── 05-pwm.asc                  Pulse width modulation
└── 06-full-vco.asc             Integrated design
```

Reference simulations: https://github.com/laura-regan/Voltage-Controlled-Oscillator

---

## 10. Open design decisions

These must be resolved during the simulation phase before committing to a schematic:

- **OTA vs. analog-switch core**: LM13700 is simpler and proven; ADG431 (Fritz) gives better performance but adds complexity.
- **TZFM technique**: EN129 full-wave-rectification vs. direct current injection.
- **Panel density at 8–10HP**: whether to include a sawtooth output and how many attenuverters fit.
- **Self-modulation**: include NLC-style internal FM VCA feedback loop, or keep FM input strictly external.

---

## Community resources

- Synth DIY Wiki: https://sdiy.info
- ModWiggler: https://modwiggler.com
- Electronotes free materials: http://electronotes.netfirms.com/free.html
- NLC Builders Guild on Facebook
- Birth of a Synth: https://www.birthofasynth.com
