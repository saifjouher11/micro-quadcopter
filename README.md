# 75 mm micro quadcopter

**Concept stage** · Mechanical integration and roll control

How closely will a physical quadcopter match its CAD model? This project starts with a commercial frame and a few dimensions that matter for fit. The next stages will use CATIA to check the assembly and MATLAB to compare commanded and measured roll rates.

<p align="center">
  <img src="media/concept.png" width="540" alt="Three-quarter view of the proposed blue quadcopter with four propeller guards and a battery below the controller">
</p>

[Download the STEP concept](cad/Quad-Layout-A.step) · [Read the engineering log](docs/engineering-log.md)

## First design question

**Will the battery fit?** The proposed pack is 6.0 mm thick. The frame opening is 6.3 mm high. That leaves 0.30 mm of nominal clearance in total. Small variations in the pack or frame could use up that margin.

![Battery cross-section and nominal clearance calculations](media/battery-fit.svg)

The [frame drawing](https://betafpv.com/products/air75-ii-brushless-whoop-frame) and [480 mAh battery dimensions](https://rotorvillage.ca/betafpv-lava-ii-1s-480mah-hv-95c-lihv-battery-bt2-0-4pc/) provide the nominal values. A physical fit check is pending.

## Milestones

| Stage | Evidence | Status |
| --- | --- | --- |
| Concept | Reference assembly and clearance calculations | Draft available |
| CATIA | Constrained layout and dimensioned drawing | Next |
| MATLAB | Roll response for two controller settings | Planned |
| Assembly | Component measurements, mass and CAD comparison | Planned |
| Testing | Commanded and measured roll rates with error analysis | Planned |

## Model scope

The frame reference is the BETAFPV Air75 II. The initial STEP assembly, illustration and calculations are AI-assisted starting materials. The model simplifies the electronics, motors, guards and propellers and omits wiring. It is for layout review only. Physical measurements, independent CATIA work and flight results will be documented as they become available.
