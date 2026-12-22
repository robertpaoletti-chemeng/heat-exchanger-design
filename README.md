# Heat exchanger design

Design and lab test of a cooling system for a 5 L vessel heated at 100 W, using water at 1 to 4 °C. The target was to hold the vessel at 20 °C, give or take 2 °C.

**Main result:** the vessel stayed between **19.7 and 20.7 °C** for the 10-minute test, with about **95 W** removed from the hot water.

![Vessel temperature](results/vessel_temperature.png)

**Team:** Robert Paoletti, Sinéad Nolan and Cormac Morris. Second-year Laboratory 1 project, University College Dublin, autumn 2025.

---

## Choosing the exchanger

| Option | Decision |
|---|---|
| Tube in tube | Rejected: needed over 1,200 L/h, far more than the pump could give |
| Plate | Rejected: much more area than 100 W needs, so flows would be too low to control |
| Shell and tube (B55, 0.15 m²) | **Chosen**, in counter-current flow |

## The design

- Calculated the heat transfer coefficient for laminar flow, 105 W/m²K
- Scaled it by 0.47, using our own data from the week before, to get a realistic 49.7 W/m²K
- Used Excel Solver to find the flow that removes 100 W: **21 L/h on each side**

## Limitations

- The cold side readings suggested about 300 W, which does not match the hot side. We used the hot side, as the cold side measurements were less reliable
- Heat loss to the room was ignored in the design
- The pump was hard to hold steady at such a low flow

## Project structure

| File | What it is |
|---|---|
| `excel/heat_exchanger_design.xlsx` | Design calculations and test data |
| `report/design_report.pdf` | Team design report |
