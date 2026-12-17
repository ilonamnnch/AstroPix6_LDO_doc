# Architecture

## How the LDO works

![LDO top level](img/ldo_top.svg){ width="100%" }

The output voltage is divided by two resistors, R4 and R5. The amplifier compares this fraction, \( V_{FB} \), with the reference voltage \( V_{REF} \) and drives the gate of the PMOS pass transistor M0. If the output drops, for example because the load draws more current, \( V_{FB} \) drops below \( V_{REF} \), the amplifier lowers the gate voltage of M0, and M0 delivers more current until the output is back at its nominal value.

In steady state \( V_{FB} = V_{REF} \), which gives:

\[
V_{OUT} = V_{REF}\left(1 + \frac{R_4}{R_5}\right) = V_{REF}\left(1 + \frac{26\ \text{k}\Omega}{9.998\ \text{k}\Omega}\right) = 3.60 \cdot V_{REF}
\]

A reference of 0.50 V therefore gives 1.80 V at the output.

## Components

| Instance | Device | Value | Size | Function |
|---|---|---|---|---|
| M0 | `pmos1v8lvt` | W = 2 mm | 100 µm / 150 nm, nf = 10, m = 20 | Pass transistor |
| R4 | `rppolyl` | 26 kΩ | 1 µm / 18.56 µm, 4 segments | Feedback divider |
| R5 | `rppolyl` | 9.998 kΩ | 1 µm / 14.27 µm, 2 segments | Feedback divider |
| C1 | `cmims` | 100 pF | 25 units of 70 µm × 59.42 µm | Miller capacitor |
| R0 | `rppolyl` | 15 kΩ | 1 µm / 21.41 µm, 2 segments | Miller resistor |
| C0 | `cmims` | 5 pF | 2 units of 70 µm × 37.05 µm | Compensation capacitor |
| M19, M18 | `nmos1v8lvt` | | 1 µm / 5 µm | Bias of the NMOS cascodes (`vcasc`) |
| M20 | `pmos1v8lvt` | | 4 µm / 2 µm | Bias of the PMOS cascodes (`vcascpmos`) |
| I5 | `Reg_Ref_wstartup_amp_iout_nic` | | | Voltage reference and bias currents |
| I7 | `Reg_DiffAmp_ilo_v2good_v2` | | | Error amplifier |
| IPRB0 | `iprobe` | | | Simulation probe for the stability analysis, not in the layout |

## Pass transistor

M0 is a low-threshold PMOS with a total width of 2 mm and the minimum length. A PMOS is used because it can work with a very small difference between input and output: at 20 mA, the LDO still regulates with only about 26 mV between \( V_{IN} \) and \( V_{OUT} \). This difference is called the dropout voltage. The large width is what keeps it this small.

The drawback of such a large transistor is its large gate capacitance, which slows down the amplifier output and makes the regulation loop harder to stabilize.

## Stability and compensation

The regulation loop contains two slow nodes: the gate of M0, because of its large capacitance, and the output, because of the load capacitor (up to 100 nF). Without compensation, these two nodes would make the loop oscillate. Two elements prevent this:

- **C1 and R0** connect the gate of M0 to the output. The capacitor separates the two slow nodes in frequency so that one of them dominates (Miller compensation). The resistor in series improves the phase margin.
- **C0** connects the output to an internal low-impedance node of the amplifier (`compensation` pin). Output variations are fed back into the amplifier through this path, which takes part in the compensation without loading the high-impedance output of the amplifier.

A first stable version needed 200 pF for C1, which was too large for the chip. Lowering the bias current of the amplifier reduced its bandwidth and allowed C1 to be halved to 100 pF.

## Voltage reference and trim

The reference block provides \( V_{REF} \) and two bias currents, `Isource` and `Isource2` (10.5 µA each with the nominal code). `Isource2` sets the tail current of the amplifier, `Isource` feeds M19 to generate the cascode bias voltages.

The reference current is set by a resistor, R2 = 30.82 kΩ, in series with four trim resistors. Each trim resistor can be shorted by an NMOS switch (`nmos1v8hvti`, 10 µm / 150 nm) controlled by one bit of the trim code:

| Bit | Resistor | Effect on \( V_{OUT} \) (from code 0000) |
|---|---|---|
| `tune<3>` | 3.853 kΩ | +123 mV |
| `tune<2>` | 1.927 kΩ | +57 mV |
| `tune<1>` | 963.2 Ω | +27 mV |
| `tune<0>` | 481.6 Ω | +13 mV |

A bit set to 1 (1.8 V) shorts its resistor and raises \( V_{OUT} \). The 16 codes cover 1.649 V (0000) to 1.898 V (1111). The nominal code is **1010**, which gives 1.805 V. Since the nominal code is not in the middle of the range, the output can be corrected by about −156 mV downwards but only by about +93 mV upwards.

The output voltage depends strongly on the process (see [Simulation](simulation.md#process-corners)): from about 1.63 V in the fast corner to 2.0 V in the slow corner with the nominal code. With the current trim range, about 93 % of the chips can be set to 1.8 V. A wider range, centred on the nominal code (about ±200 mV), would cover the full process spread.

The trim also changes the reference current, so the bias of the amplifier and the quiescent current change slightly with the code (120 µA to 146 µA over the 16 codes).

The reference also contains a start-up circuit made of long high-threshold transistors (320 nm / 10 µm) and an amplifier that equalizes the drain voltages of its PMOS current mirror. This amplifier improves the rejection of supply variations: the low-frequency PSRR of the LDO went from −20 dB with the first reference to −39 dB with this one.

## Pad cells

In `SUPER_Top_LDO`, each trim bit enters through an analog pad cell (`1v8_p_ana_io_100u_ll_ISOLATED`) with ESD diodes to `VIN` and `GND`. A trim input should therefore not be driven above \( V_{IN} \), otherwise current flows through the ESD diode into `VIN`.
