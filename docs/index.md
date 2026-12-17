# Low-Dropout Regulator (LDO) for AstroPix 6

!!! warning "Work in progress"

    The design and the layout are finished. Schematic, post-layout, corner and Monte Carlo simulations of the DC behaviour are done. Start-up and stability across corners are still to be simulated.

    This documentation will be merged into the full-chip documentation of AstroPix 6.

## Overview

The LDO turns the 2 V input supply of AstroPix 6 into a stable 1.8 V supply. A large PMOS transistor sits between the input and the output, and an amplifier adjusts its gate so that the output stays at 1.8 V, whatever the load current or small variations of the input.

The output voltage is set by an on-chip voltage reference and can be adjusted after fabrication with a 4-bit code (`tune<3:0>`), to compensate for process variations.

Technology: LFoundry LF15A, 150 nm HV-CMOS.

## Main specifications

Typical corner, 27 °C, \( V_{IN} \) = 2 V, trim code 1010. "Extracted" means the layout with its parasitic resistances and capacitances.

| Parameter | Schematic | Extracted |
|---|---|---|
| Output voltage (0.5 mA) | 1.805 V | 1.795 V |
| Minimum input voltage for regulation (20 mA) | 1.83 V | 1.85 V |
| Dropout voltage (20 mA) | 26 mV | 70 mV |
| Load regulation (0.5 → 20 mA) | < 1 mV | 25 mV |
| Line regulation | 15 mV/V | 10 mV/V |
| Quiescent current | 136 µA | 134 µA |
| Trim range | 1.649 V to 1.898 V | 1.643 V to 1.891 V |
| Load step 0.5 → 20 mA, 100 nF | −130 mV / +104 mV | −156 mV / +133 mV |
| PSRR at low frequency | −38.8 dB | −39.5 dB |
| Phase margin | 50° or more | not measurable, same transient behaviour |
| Output voltage spread (Monte Carlo, 1σ) | 66 mV | |
| Chips that can be trimmed to 1.8 V | about 93 % | |
| Maximum load current | 20 mA | |
| Load capacitance | up to 100 nF | |
| Layout size | 967.17 µm × 144.24 µm | |

Details and conditions are given in [Simulation](simulation.md).

## Interface

| Pin (block) | Pin (chip top) | Description |
|---|---|---|
| `VIN` | `i_ldo_vin` | Input supply, 2 V |
| `VOUT` | `o_ldo_vout` | Regulated output, 1.8 V |
| `GND` | `io_ldo_gnd` | Ground |
| `tune<3:0>` | `i_ldo_tune<3:0>` | Trim code, 0 V or 1.8 V per bit. `tune<3>` is the most significant bit |

## Cell hierarchy

Library `AstroPix_ER_LDO_ilo`:

| Cell | Content |
|---|---|
| `SUPER_Top_LDO` | The LDO and four analog pads on `tune<3:0>` |
| `Top_LDO_v2_nic` | The LDO: pass transistor, feedback, compensation, reference and amplifier |
| `Reg_Ref_wstartup_amp_iout_nic` | Voltage reference with start-up circuit and trim |
| `Reg_DiffAmp_ilo_v2good_v2` | Error amplifier |
