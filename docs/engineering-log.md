# Engineering log

[Project overview](../README.md) · [Reference assembly](../cad/Quad-Layout-A.step)

## 01 · Battery and propeller clearance

**Status** — Concept review, 27 December 2026. Physical measurements pending.

The first version uses a purchased frame. The design task is to select parts that fit, model their interfaces and compare the resulting assembly with the physical build.

| Check | Calculation from published dimensions | Interpretation |
| --- | --- | --- |
| Battery width | 16.3 − 15.5 = 0.80 mm | Total gap across the slot |
| Battery height | 6.3 − 6.0 = 0.30 mm | Total gap above and below the pack |
| Propeller tip | (42 − 40) ÷ 2 = 1.00 mm | Radial gap for a centred propeller |
| Motor centres | 75 ÷ √2 ≈ 53.03 mm | Adjacent spacing for a square layout |

**Open question** — What happens if the actual opening is smaller and the battery is thicker? Suppose the slot is 0.10 mm smaller and the pack is 0.20 mm thicker. The remaining gap would be (6.3 − 0.10) − (6.0 + 0.20) = 0.00 mm. These are hypothetical changes. The actual manufacturing tolerances still need to be checked.

**Decision** — Keep the battery selection provisional. Verify the available space, including wrap and cable routing, before accepting the fit.

### Measurements to collect

| Quantity | Nominal (mm) | Measured (mm) | Instrument and resolution |
| --- | ---: | ---: | --- |
| Slot width | 16.3 | Pending | Pending |
| Slot height | 6.3 | Pending | Pending |
| Pack width | 15.5 | Pending | Pending |
| Pack thickness | 6.0 | Pending | Pending |

### Next check in CATIA

- [ ] Build a square construction sketch with a 75 mm diagonal. Confirm the side length with the measurement tool.
- [ ] Add the 40 mm propeller sweep and 42 mm guard opening at each motor centre.
- [ ] Save a dimensioned top view. Compare your sketch with the reference STEP file.
- [ ] Note one assumption that still needs a physical check.

### Sources

- [BETAFPV Air75 II frame specifications and drawing](https://betafpv.com/products/air75-ii-brushless-whoop-frame)
- [LAVA II 480 mAh pack dimensions](https://rotorvillage.ca/betafpv-lava-ii-1s-480mah-hv-95c-lihv-battery-bt2-0-4pc/)
- [Gemfan 40 mm propeller dimensions](https://rotorvillage.ca/gemfan-1610-2-1mm-hub-40mm-bi-blade-prop-4cw-4ccw/)

## Format for the next entry

Copy this section for each milestone. Keep the original prediction when you add measurements.

- **Question** — What were you trying to decide?
- **Prediction** — What did you expect and why?
- **Evidence** — Link a drawing, script, graph or test photo. Label assumptions and measurements.
- **Decision** — What changed because of the evidence?
- **Next check** — What still needs to be verified?
