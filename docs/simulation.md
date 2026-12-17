# Simulation

Unless stated otherwise, the results below are schematic simulations with Spectre, typical corner, 27 °C, \( V_{IN} \) = 2 V and trim code 1010, unless stated otherwise.

## Testbench

Testbench `tb_LDO_post_layout` (library `AstroPix_ER_LDO_ilo`) contains `SUPER_Top_LDO` and:

| Element | Value | Function |
|---|---|---|
| V0 | `vin` | Input supply |
| V5–V8 | `tune3` … `tune0` | Trim bits, 0 V or 1.8 V |
| R0 | `RL` | Static load (90 Ω for 20 mA, 3.6 kΩ for 0.5 mA) |
| C1 | `CL` | Load capacitor (1 pF or 100 nF) |
| I5 | `ipulse`, `i1` → `i2` | Load current step |
| V10 | 0 V | In series with the `GND` pin, to measure the quiescent current |

The same testbench is used for the post-layout simulations, with the `calibre` view added to the switch view list.

## DC operating point

| Quantity | Value |
|---|---|
| \( V_{OUT} \) | 1.805 V |
| Quiescent current (`GND` pin) | 136.2 µA |
| Bias currents `Isource`, `Isource2` | 10.5 µA |

About 50 µA of the quiescent current flows through the feedback divider (1.8 V across 36 kΩ). The quiescent current is the same at 0.5 mA and at 20 mA: all the load current goes through the pass transistor.

## Trim

DC simulation at 0.5 mA for the 16 codes:

| Code | \( V_{OUT} \) | Code | \( V_{OUT} \) |
|---|---|---|---|
| 0000 | 1.649 V | 1000 | 1.772 V |
| 0001 | 1.662 V | 1001 | 1.787 V |
| 0010 | 1.676 V | **1010** | **1.805 V** |
| 0011 | 1.689 V | 1011 | 1.821 V |
| 0100 | 1.706 V | 1100 | 1.843 V |
| 0101 | 1.720 V | 1101 | 1.860 V |
| 0110 | 1.736 V | 1110 | 1.880 V |
| 0111 | 1.750 V | 1111 | 1.898 V |

The output increases with every code step, by 13 mV to 22 mV.

## Input voltage sweep

\( V_{IN} \) swept from 1.5 V to 2.5 V:

| Quantity | 20 mA | 0.5 mA |
|---|---|---|
| Minimum \( V_{IN} \) for regulation | 1.83 V | 1.81 V |
| Dropout voltage | about 26 mV | a few mV |
| \( V_{OUT} \) from 1.83 V to 2.1 V | 1.801 V to 1.806 V | 1.803 V to 1.806 V |
| \( V_{OUT} \) from 1.83 V to 2.5 V | 1.801 V to 1.810 V | 1.803 V to 1.810 V |
| Quiescent current from 1.83 V to 2.1 V | 135.4 µA to 136.6 µA | 135.5 µA to 136.6 µA |

Below the minimum input voltage, the pass transistor is fully on and the output simply follows the input, about 26 mV lower at 20 mA.

At 2 V and 20 mA, the efficiency is about 89.6 %. This is close to the best a linear regulator can do: since the whole load current flows through the pass transistor, the efficiency can never exceed V_OUT/V_IN, which is 90.3 % at 2 V and about 98 % at 1.83 V.
## Load step

The load current steps from 0.5 mA to 20 mA at 20 µs and back at 120 µs, with 10 ns edges.

| | \( C_L \) = 1 pF | \( C_L \) = 100 nF |
|---|---|---|
| Undershoot, 0.5 → 20 mA | −148 mV, plus a spike of −316 mV shorter than 0.1 µs | −130 mV |
| Overshoot, 20 → 0.5 mA | +143 mV, plus a spike of +189 mV shorter than 0.1 µs | +104 mV |
| Settling | about 25 µs | about 70 µs, with a damped oscillation |

With 1 pF, nothing can supply the current during the first nanoseconds of the step, before the loop reacts, which causes the short spikes. In the chip, decoupling capacitors on the 1.8 V supply will reduce them. With 100 nF, the capacitor absorbs the step, and the response is slower and slightly oscillating at light load, which is the least stable case (see below).

## Power supply rejection (PSRR)

The PSRR is the ratio between a small variation on \( V_{IN} \) and the resulting variation on \( V_{OUT} \), obtained with an XF analysis. A value of −40 dB means that the variation is divided by 100.

| Frequency | 1 pF, 20 mA | 1 pF, 0.5 mA | 100 nF, 20 mA | 100 nF, 0.5 mA |
|---|---|---|---|---|
| up to 100 Hz | −38.8 dB | −39.3 dB | −38.8 dB | −39.3 dB |
| 1 kHz | −27.8 dB | −33.1 dB | −27.8 dB | −33.1 dB |
| 10 kHz | −9.1 dB | −14.7 dB | −9.1 dB | −13.9 dB |
| 100 kHz | −2.4 dB | −4.1 dB | −2.3 dB | −12.9 dB |
| 1 MHz | −2.7 dB | −4.4 dB | −9.9 dB | −33.7 dB |
| 1 GHz | −0.6 dB | −4.0 dB | −72.5 dB | −95.5 dB |

At low frequency, supply variations are attenuated by about 39 dB. Above about 100 Hz the loop gain decreases and the rejection gets weaker. With 100 nF, the load capacitor filters the output above about 100 kHz; the worst value is then −2 dB to −4 dB between 30 kHz and 100 kHz. With only 1 pF, there is almost no rejection above 100 kHz. No value is above 0 dB: the LDO never amplifies supply noise.

## Stability

STB analysis with the probe IPRB0 between the feedback divider and the amplifier input.

| | DC loop gain | Unity-gain frequency | Phase margin |
|---|---|---|---|
| 1 pF, 20 mA | 75 dB | 41 kHz | about 110° |
| 1 pF, 0.5 mA | 86 dB | 55 kHz | about 115° |
| 100 nF, 20 mA | 75 dB | 40 kHz | about 102° |
| 100 nF, 0.5 mA | 86 dB | 30 kHz | about 50° |

The loop-gain phase starts at 180° in this setup, so the phase margin is the phase read at the unity-gain frequency (the `phaseMargin` function of the calculator returns these values minus 180°). The worst case is a large load capacitor with a light load, which matches the damped oscillation seen in the load-step simulation. The gain margin is above 25 dB in all cases.

## Post-layout

The same simulations were run on the extracted view of `SUPER_Top_LDO` (Calibre xRC, R + C + coupling C), with the `calibre` view first in the switch view list.

### DC

| Quantity | Schematic | Extracted |
|---|---|---|
| \( V_{OUT} \), 0.5 mA | 1.805 V | 1.795 V |
| \( V_{OUT} \), 20 mA | 1.805 V | 1.770 V |
| Minimum \( V_{IN} \) for regulation, 20 mA | 1.83 V | 1.85 V |
| Dropout voltage, 20 mA | 26 mV | 70 mV |
| \( V_{OUT} \) from 1.85 V to 2.5 V, 20 mA | 1.803 V to 1.810 V | 1.768 V to 1.775 V |
| Quiescent current | 136.2 µA | 134.4 µA |
| Trim code 0000 / 1111 | 1.649 V / 1.898 V | 1.643 V / 1.891 V |

The main difference is the resistance of the metal tracks. The feedback divider senses the output at a point inside the layout, and the loop keeps this point at the nominal voltage. Between this point and the `VOUT` pin, about 1.3 Ω of metal causes a drop of 25 mV at 20 mA. In the same way, the tracks between `VIN`, the pass transistor and `VOUT` add about 2 Ω to the on-resistance of M0, which raises the dropout voltage from 26 mV to about 70 mV.

As a consequence, at 20 mA the LDO starts regulating at \( V_{IN} \) ≈ 1.85 V instead of 1.83 V. Between 1.83 V and 1.85 V at full load, the output follows the input (1.759 V at 1.83 V).

Code 1010 remains the best trim code after extraction (1.795 V; code 1011 would give about 1.811 V).

### Load step

Deviations are given relative to the output voltage just before each step (1.795 V before the rising step, 1.770 V before the falling step).

| | Schematic | Extracted |
|---|---|---|
| 100 nF, 0.5 → 20 mA | −130 mV | −156 mV |
| 100 nF, 20 → 0.5 mA | +104 mV | +133 mV |
| 1 pF, 0.5 → 20 mA, main dip | −148 mV | about −185 mV |
| 1 pF, 20 → 0.5 mA, main overshoot | +143 mV | about +175 mV |
| 1 pF, short spikes (< 0.1 µs) | −316 mV / +189 mV | −313 mV / +224 mV |

The shape of the response and the settling times (about 25 µs with 1 pF, about 70 µs with 100 nF) are the same as in the schematic, including the damped oscillation with 100 nF at light load. The extraction does not degrade the stability. Since the STB probe is not part of the layout, this transient comparison is the stability check for the extracted view.

### PSRR

| Frequency | 1 pF, 20 mA | 1 pF, 0.5 mA | 100 nF, 20 mA | 100 nF, 0.5 mA |
|---|---|---|---|---|
| up to 100 Hz | −39.5 dB | −39.4 dB | −39.5 dB | −39.4 dB |
| 1 kHz | −26.7 dB | −33.1 dB | −26.7 dB | −33.1 dB |
| 10 kHz | −8.2 dB | −14.6 dB | −8.1 dB | −13.9 dB |
| 100 kHz | −2.3 dB | −4.2 dB | −2.4 dB | −13.4 dB |
| 1 MHz | −2.6 dB | −4.7 dB | −13.2 dB | −34.4 dB |
| 10 MHz | −3.0 dB | −5.5 dB | −34.7 dB | −57.4 dB |
| 1 GHz | −0.6 dB | −2.1 dB | −73.9 dB | −87.7 dB |

The PSRR after extraction is practically the same as in the schematic. Small differences appear only above 10 MHz, due to parasitic capacitances. No value is above 0 dB.

## Process corners

DC simulation (schematic) with the trim code 1010, for five process corners of the 1.8 V low-threshold transistors (`1v8lvt_tt`, `_ff`, `_ss`, `_fs`, `_sf`, the high-threshold transistors following the same corner), at −40 °C, 27 °C and 80 °C, and \( V_{IN} \) = 1.83 V, 2.0 V and 2.1 V. Resistors, MIM capacitors and diodes are kept typical. In the corner names, the first letter refers to the NMOS and the second to the PMOS transistors (F = fast, S = slow, T = typical).

| Corner | \( V_{OUT} \) at \( V_{IN} \) = 2.0 V and 2.1 V | Quiescent current |
|---|---|---|
| TT | 1.805 V to 1.819 V | 117 µA to 151 µA |
| FF | 1.630 V to 1.642 V | 112 µA to 146 µA |
| FS | 1.651 V to 1.663 V | 112 µA to 147 µA |
| SF | 1.960 V to 1.978 V | 122 µA to 156 µA |
| SS | 1.957 V to 2.001 V | 122 µA to 157 µA |

Each range covers the three temperatures and both loads (0.5 mA and 20 mA).

- The output voltage appears to follow mainly the NMOS threshold voltage of the reference : it is low when the NMOS transistors are fast and high when they are slow. This is the variation the trim is meant to correct.
- Temperature has little effect: about +12 mV between −40 °C and 80 °C in the typical corner. The quiescent current increases with temperature, from about 115 µA at −40 °C to about 150 µA at 80 °C.
- With the trim range of −156 mV / +93 mV around code 1010, the fast corners (FF, FS) cannot reach 1.8 V (about 1.72 V to 1.74 V with code 1111), and the slow corners only just reach it (about 1.81 V to 1.83 V with code 0000).
- In the slow corners at \( V_{IN} \) = 1.83 V, the untrimmed LDO is in dropout, since it tries to regulate close to 2 V.

## Monte Carlo

200 samples, process and mismatch variations, schematic, \( V_{IN} \) = 2 V, trim code 1010, typical model sections (they include the statistical parameters).

| Quantity | Mean | Standard deviation | Min | Max |
|---|---|---|---|---|
| \( V_{OUT} \), 20 mA | 1.814 V | 65.8 mV | 1.652 V | 1.976 V |
| \( V_{OUT} \), 0.5 mA | 1.814 V | 66.6 mV | 1.652 V | 1.999 V |
| Quiescent current | 136.5 µA | 9.5 µA | 112.4 µA | 162.7 µA |

The ±3σ range of the output voltage (1.62 V to 2.01 V) matches the FF and SS corners. The trim can bring a chip to 1.8 V if its untrimmed output is between about 1.71 V and 1.96 V, that is between −1.6σ and +2.2σ. This corresponds to about 93 % of the chips. The remaining chips mostly have a too low output voltage and would stay between about 1.72 V and 1.78 V with the highest code.

## To do

- Start-up: \( V_{IN} \) ramp from 0 V to 2 V, in the extreme corners and at −40 °C.
- Stability across corners: STB and load step with 100 nF at light load.
- Monte Carlo with process and mismatch separately, to identify the main source of the output voltage spread.
- PSRR across corners, line transient (\( V_{IN} \) step) and output noise.
