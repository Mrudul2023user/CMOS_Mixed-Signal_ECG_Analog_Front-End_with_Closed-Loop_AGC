# CMOS Mixed-Signal ECG Analog Front End with Closed-Loop AGC

Schematic-level design and simulation of a mixed-signal ECG analog front end
in the **GPDK 90 nm** CMOS library using **Cadence Virtuoso** (ADE L / Spectre).
The chain amplifies a microvolt-level cardiac signal, filters out 0.1 Hz
baseline wander, adapts its gain automatically with an analog feedback loop,
and digitizes the result into a clean 0 V to 1.2 V pulse train from which the
heart rate is read.

Author: Reniguntla Sai Mrudul

---

## What this project is about

- **Problem:** ECG signals are only 1 to 5 mV and ride on slow baseline wander
  (about 0.1 Hz) from breathing, motion and electrode drift. With fixed gain
  and a fixed threshold, a negative drift makes the signal sink under the
  threshold (missed beats) and a positive drift makes it saturate.
- **Why not DSP:** digital filtering and gain correction are power-hungry for
  a wearable, so this design keeps drift suppression and gain control in the
  analog domain.
- **Approach:** a differential front end, an active high-pass filter, a
  programmable gain amplifier, and a Schmitt trigger, wrapped in an
  envelope-detector AGC loop that switches the PGA gain mid-cycle.

## Architecture

```mermaid
flowchart LR
    E[Electrodes] --> INA[3 Op-Amp INA]
    INA --> HPF[Active HPF]
    HPF --> PGA["2-Bit PGA<br/>0.5x / 1x / 2x / 5x"]
    PGA --> ST[Schmitt Trigger]
    ST --> OUT[Digital output]
    PGA -. signal .-> ENV[Envelope detector]
    ENV --> CMP[Flash comparators]
    CMP --> DEC[Gain select logic]
    DEC -. gain enables .-> PGA
```

- **Instrumentation amplifier:** three 2-stage op-amps, differential sensing.
- **High-pass filter:** active HPF built around the same op-amp, targeted at
  suppressing 0.1 Hz wander.
- **PGA:** 2-bit, transmission-gate switched feedback network with four gain
  states (0.5x, 1x, 2x, 5x).
- **AGC loop:** envelope detector, two comparators (the low reference is 400 mV)
  and decoder logic that drives the PGA enable lines.
- **Schmitt trigger:** hysteresis comparator centered at 600 mV, output swings
  0 V to 1.2 V.
- **Operating point:** 1.2 V single supply, 600 mV common-mode level.
- **Stimulus:** synthetic 1.2 Hz heartbeat pulse plus a 0.1 Hz sinusoidal drift
  (see [`results/11_testbench`](results/11_testbench)).

## Key results

- **Heart rate:** the Virtuoso calculator expression on the Schmitt trigger
  output reports **72.64 BPM** over a 10 s transient, for a 1.2 Hz (72 BPM)
  synthetic input with 0.1 Hz drift.

  ![BPM result](results/10_top_level_closed_loop_agc/bpm_result.png)

- **Top-level closed-loop schematic:**

  ![Top level schematic](results/10_top_level_closed_loop_agc/schematic.png)

- **Closed-loop transient (10 s):** the PGA enable lines (`EN_0P5`, `EN_1`,
  `EN_2`, `EN_5`) switch as the drift moves the signal, and the final output
  (bottom trace) is a 0 V to 1.2 V pulse train.

  ![Closed loop transient](results/10_top_level_closed_loop_agc/transient_10s.png)

- **Without AGC, for contrast:** the same chain with fixed gain, where the
  drift pushes the amplified signal around the threshold.

  ![Open loop transient](results/09_top_level_open_loop_no_agc/transient_response.png)

- **Block-level numbers (from the Virtuoso simulations):**
  - 2-stage op-amp: 68.33 dB open-loop gain, 54.37 degrees phase margin,
    6.916 V/us slew rate
  - INA: in-band differential gain of about 9.2 V/V
  - HPF: roughly 28 dB attenuation at 0.1 Hz relative to the passband
    (read from the AC response)
  - Schmitt trigger: clean 0 V to 1.2 V output from a swinging analog input

Every other plot (DC operating points, noise, CMRR, PSRR, symbols, per-block
transients) is in [`results/`](results/README.md) and in the slides.

## Known limitations

- **Schematic-level only:** no layout, parasitic extraction or PVT corner
  analysis; the 400 mV and 600 mV thresholds have not been checked across
  corners.
- **Synthetic stimulus:** ideal pulse and sine sources, not recorded clinical
  data such as the MIT-BIH database.
- **Output dropout in the 10 s run:** in the full 10 s closed-loop transient
  the digital output pauses for roughly 1.5 s (about 1.8 s to 3.3 s) before the
  AGC recovers and the pulse train resumes. The zoomed windows in
  [`results/10_top_level_closed_loop_agc`](results/10_top_level_closed_loop_agc)
  show the recovered region.
- **Ideal bias sources:** the on-chip bandgap reference is not yet integrated;
  ideal DC voltage and current sources are used.
- **No Virtuoso library or netlists in this repo:** the design is documented
  through schematics and simulation screenshots.

## Future work

- Integrate and stabilize the on-chip bandgap reference.
- Add an on-chip digital counter to produce a BPM value without relying on the
  testbench calculator.
- Run PVT corner and noise analysis, and test with recorded ECG data.

## Repository layout

```
ecg-afe-closed-loop-agc/
├── README.md
├── .gitignore
├── docs/
│   ├── Project_Report.pdf        # full project report
│   └── Presentation_Slides.pdf   # slides with all results
└── results/                      # Virtuoso screenshots, one folder per block
    ├── README.md                 # index of every result image
    ├── 01_two_stage_opamp/
    ├── 02_instrumentation_amplifier/
    ├── 03_high_pass_filter/
    ├── 04_programmable_gain_amplifier/
    ├── 05_transmission_gate/
    ├── 06_schmitt_trigger/
    ├── 07_agc_envelope_detector/
    ├── 08_agc_comparator_logic/
    ├── 09_top_level_open_loop_no_agc/
    ├── 10_top_level_closed_loop_agc/
    └── 11_testbench/
```

## How to read this repo

- Start with this README for the idea and the headline results.
- Open [`docs/Presentation_Slides.pdf`](docs/Presentation_Slides.pdf) for the
  complete set of results, block by block.
- Open [`docs/Project_Report.pdf`](docs/Project_Report.pdf) for the literature
  review, methodology, and discussion.
- Browse [`results/`](results/README.md) for the full-resolution plots.

## Reference

Full citations are in the project report; the design draws on prior work in
low-power ECG front ends, active baseline-wander filtering, AGC loops, and
hysteretic digitization.
