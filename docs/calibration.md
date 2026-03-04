# Vertix VCO: calibration procedure

> This document will be finalized once the first prototype is tested.

---

## Required equipment

- Calibrated voltage source (1V/oct steps, e.g. well-tuned MIDI-to-CV converter)
- Frequency counter or spectrum analyser
- Oscilloscope
- Trimmer tool (non-conductive preferred)

---

## Trim controls

| Trimmer | Function | Target |
|---------|----------|--------|
| SCALE | Sets 1V/oct slope | Exact octave doubling per volt |
| HIGH FREQ | Franco-style HF correction | Octave tracking at C6 matches C2 |
| SINE SHAPE | Differential pair bias point | Minimum THD on sine output |
| TZ OFFSET | Through-zero null | No pitch shift at FM=0 |

---

## Procedure (draft)

1. Set all CV inputs to 0V. Confirm VCO oscillates at approximately 130 Hz (C3).
2. Adjust SCALE trimmer: apply 1V, 2V, 3V in sequence. Each step should double the frequency.
3. Verify tracking at high frequencies using the HIGH FREQ trimmer.
4. Adjust SINE SHAPE for cleanest sine output (use FFT on oscilloscope or spectrum analyser).
5. Apply 0V to FM input with TZFM enabled. Adjust TZ OFFSET until pitch is stable.

---

*Procedure will be updated after first prototype testing.*
