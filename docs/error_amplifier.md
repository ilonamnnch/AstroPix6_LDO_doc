# Error amplifier

## Role

The error amplifier `Reg_DiffAmp_ilo_v2good_v2` compares the feedback voltage \( V_{FB} \) with the reference \( V_{REF} \) and drives the gate of the pass transistor. Its gain decides how precisely the output is regulated, and its sensitivity to the supply decides how much of the noise on \( V_{IN} \) reaches the output. It is supplied from `VIN` and biased with 10.5 µA (nominal trim code).

![Error amplifier](img/error_amp.svg){ width="90%" }

| Pin | Connection |
|---|---|
| `INN` | \( V_{REF} \) |
| `INP` | \( V_{FB} \) |
| `out` | Gate of the pass transistor M0 |
| `compensation` | Capacitor C0 to `VOUT` |
| `Iin` | Bias current `Isource2` |
| `vcasc`, `vcascpmos` | Cascode bias voltages |
| `VDD`, `GND` | `VIN`, `GND` |

## Circuit

The amplifier is a symmetric OTA. The input transistors convert the difference between \( V_{FB} \) and \( V_{REF} \) into two currents. Two PMOS current mirrors copy these currents to the output side, where an NMOS mirror subtracts one from the other. The result is a single-ended output with the full gain of the differential pair.

| Instances | Device | W / L | Function |
|---|---|---|---|
| M10, M2 | `nmos1v8lvti` | 40 µm / 1 µm, nf = 20 | Input transistors on `INN` |
| M11, M0 | `nmos1v8lvti` | 40 µm / 1 µm, nf = 20 | Input transistors on `INP` |
| M9, M3 | `nmos1v8lvt` | 8 µm / 2 µm | Tail current mirror (1:1 copy of `Iin`) |
| M6, M5 | `pmos1v8lvt` | 30 µm / 1 µm, nf = 3 | PMOS mirror, `INN` side |
| M1, M4 | `pmos1v8lvt` | 30 µm / 1 µm, nf = 3 | PMOS mirror, `INP` side |
| M15, M14, M16, M17 | `pmos1v8lvt` | 30 µm / 500 nm, nf = 3 | Cascodes of the PMOS mirrors |
| M8, M7 | `nmos1v8lvt` | 2 µm / 2 µm | NMOS output mirror |
| M13, M12 | `nmos1v8lvt` | 4 µm / 500 nm | Cascodes of the NMOS mirror |
| M18, M21–M24 | | | Dummies for layout matching |

**Split input transistors.** Each input is made of two transistors in series with the same gate (for example M10 and M2). This doubles the effective length, which increases the gain and improves matching.

**Cascoded mirrors.** The cascode transistors keep the drain voltage of the mirror transistors constant when \( V_{IN} \) changes. This is the main reason why supply noise is well rejected at low frequency. In each PMOS mirror, the diode connection is taken at the drain of the cascode.

**Compensation node.** The node between M12 and M7 has a low impedance. Connecting C0 there feeds output variations back into the amplifier without slowing down its high-impedance output.

**Bulks.** The input transistors are isolated NMOS (`lvti`) with their bulk on the common source node, which removes the body effect. The PMOS cascodes have their bulk on `VDD` and the NMOS cascodes on `GND`, which simplifies the layout.

## Performance in the loop

The loop gain of the complete LDO is 75 dB at 20 mA and 86 dB at 0.5 mA (see [Simulation](simulation.md#stability)).
