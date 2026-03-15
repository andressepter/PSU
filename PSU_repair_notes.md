# Thermaltake Toughpower 850 AP – Q12 repair notes

## Board
- **Model:** Thermaltake Toughpower 850 AP (W0172)
- **PCB:** Green, solder side in photos. Markings: `94V-0`, `0745` (likely date/week).

## Damaged part – identified
- **Ref:** Q12
- **Part:** **PDTC114YT** (Nexperia/NXP) – NPN resistor-equipped transistor (RET)
- **Marking:** Top line `77` (date/batch); bottom/vertical `W27` (part code). Third character can look like M/N when damaged – it is **7**.
- **Package:** SOT-23 (TO-236AB). Measured 3 mm × 1.2 mm (matches SOT-23).
- **Condition:** Burned/cratered; must be replaced. PCB shows discoloration around Q12 (thermal damage).

### PDTC114YT details
| Parameter        | Value |
|------------------|--------|
| Type             | NPN, with built-in base resistors R1 = 10 kΩ, R2 = 47 kΩ |
| Vce max          | 50 V   |
| Ic max           | 100 mA |
| Pd (SOT-23)      | 250 mW |
| **Pinout (SOT-23)** | 1 = Base, 2 = Emitter (GND), 3 = Collector |

### Replacement
- **Direct:** PDTC114YT, PDTC114YT-Q (Nexperia). Check: Nexperia, NXP, Mouser, Digi-Key, LCSC.
- **Alternatives:** Same RET type with 10 kΩ / 47 kΩ (e.g. DTC114Y series). Do not substitute a plain NPN without adding external 10 kΩ and 47 kΩ to match.

## Components near Q12 (for tracing)
| Ref   | Marking | Likely value (SMD) |
|-------|---------|---------------------|
| R75   | 2553    | 255kΩ (E96)         |
| R77   | 684     | 680kΩ               |
| R75A  | 684     | 680kΩ               |
| R165  | —       | —                   |
| P20   | 472     | 4.7kΩ               |
| R21   | 201     | 200Ω                |
| R83   | 100     | 10Ω                 |
| R113  | 183     | 18kΩ                |
| R90   | —       | —                   |

Other refs visible in area: R20, R22, R23, R127.

## Next steps
1. **Replace Q12** with PDTC114YT or equivalent RET (see Replacement above). Observe pin 1 orientation.
2. **Cause:** Check nearby diodes, caps, and other transistors for shorts or leakage before re-powering.
3. **Circuit:** If needed, trace Q12 pins to confirm it’s in a logic/driver role (typical for this part).

## Safety
- Disconnect PSU from mains and load.
- Discharge main (bulk) capacitors before working on the board.
