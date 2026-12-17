# Layout

## Overview

| Parameter | Value |
|---|---|
| Size | 967.17 µm × 144.24 µm |
| Technology | LFoundry LF15A, 150 nm HV-CMOS (PDK `cmos150`) |
| Area available on the chip | 1.8 mm × 1.8 mm |
| Verification of `Top_LDO_v2` | DRC and LVS clean (27 November 2026) |

<!-- TODO: add a screenshot of the layout with the main blocks labelled -->

## Blocks

The layout was built bottom-up, each block being verified before integration:

1. **Error amplifier** (`Reg_DiffAmp_ilo_v2good`): DRC and LVS clean on 20 November 2026. Dummies were added to the current mirrors in version 2.
2. **Voltage reference**: the first layout (`Reg_Ref_wstartup_iout_ilo`) was adapted from the MightyPix3 regulator reference and was DRC and LVS clean on 23 November 2026. Version 2 uses the new reference with the drain-equalizing amplifier.
3. **Top level** (`Top_LDO_v2`): pass device, compensation network, feedback divider, bias and the two blocks above.

## Main elements

- **Pass device M0:** 200 fingers of 10 µm in total (2 mm). The routing between `VIN`, the pass device and `VOUT` uses wide metal tracks and many vias to keep the series resistance, and therefore the dropout, low.
- **Miller capacitor C1:** 100 pF made of 25 MIM units (`cmims`) of 70 µm × 59.42 µm. It is the largest element of the layout.
- **Capacitor C0:** 5 pF made of 2 MIM units of 70 µm × 37.05 µm.
- **Resistors:** R0, R4 and R5 are `rppolyl` poly resistors, split into series segments.

## Extraction

The parasitic extraction is done with Calibre xRC on `SUPER_Top_LDO` (LDO and tune pads):

| Setting | Value |
|---|---|
| Extraction type | Gate level, RCC (resistance and coupling capacitance) |
| Output | `CALIBREVIEW` |
| Naming | Source names |

!!! info "Pad cells and LVS"

    In a first version of the `SUPER_Top_LDO` layout, the NISO and PSUB layers were drawn on top of each other at two places (also flagged by DRC). The extraction then found a forward-biased P-well/N-isolation diode between `VIN` and `GND`, which drew about 7.8 mA. This has been corrected.

    The remaining LVS discrepancies of `SUPER_Top_LDO` alone (an extra deep N-well net, area differences of parasitic diodes and of C0) do not affect the simulation results and do not appear at full-chip level.
