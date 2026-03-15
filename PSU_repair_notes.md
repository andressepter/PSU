# Thermaltake Toughpower 850 AP – Q12 repair notes

## Board
- **Model:** Thermaltake Toughpower 850 AP (W0172)
- **PCB:** Green, solder side in photos. Markings: `94V-0`, `0745` (likely date/week).

## Damaged part
- **Ref:** Q12
- **Type:** 3-pad SMD transistor (likely bipolar or small MOSFET). “Q” = transistor.
- **Condition:** Burned/cratered; must be replaced. PCB shows discoloration around Q12 (thermal damage).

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
1. **Package:** Confirm Q12 package (e.g. SOT-23, SOT-89, SOT-223) with calipers or by comparison to known parts.
2. **Circuit:** Trace Q12 pins to nearby parts and to a rail (e.g. 5VSB, 12V, or feedback). That will narrow down NPN/PNP or N/P‑channel and voltage rating.
3. **Replacement:** Same ref from a donor Toughpower 850 AP board is ideal. Otherwise choose a part with same package and compatible voltage/current for that circuit.
4. **Cause:** Check nearby diodes, caps, and other transistors for shorts or leakage before re-powering.

## Safety
- Disconnect PSU from mains and load.
- Discharge main (bulk) capacitors before working on the board.
