# PVEI-LTspice-Inverters-Rectifiers

LTspice simulations from the course **Converters for Renewable Energy Sources** (Преобразуватели за възобновяеми енергийни източници), Technical University of Sofia, 2026/27.

A short paper that sums up all six labs is in [`paper/pvei_labs_paper.pdf`](paper/pvei_labs_paper.pdf) (LaTeX source next to it).

| Folder | Topic | Schematics |
|---|---|---|
| `lab1_pv_and_fuel_cell_models` | PV panel model (temperature/irradiance sweeps, PV-MJT250GB, partial shading with/without bypass diodes), fuel cell model | `schema1a`–`schema1d`, `schema2a`, `schema2b` |
| `lab2_dcdc_sepic_forward` | SEPIC (40 V → 48 V, 10 A) and forward converter (120 V → 24 V) | `sepic_zad_1`, `lu2` (SEPIC), `lu2_2` (forward) |
| `lab3_pwm_control_buck` | Ramp generator, error amplifier + PWM, closed-loop buck (P and PI) | `lu3_schema1`–`3`, `lu3_schema_4.3.4` |
| `lab4_voltage_source_inverter` | Full-bridge VSI, square wave + L filter, phase-shift control | `4.1_schema`, `4.2_schema` |
| `lab5_current_source_inverter` | Current-source inverter, MOSFET and thyristor versions | `4.1_CSI_MOSFET`, `4.2_CSI_SCR` |
| `lab6_controlled_rectifiers` | Single-phase thyristor bridge: R, RL, RL + freewheeling diode, half-controlled | `4.1.1`–`4.1.4`, `4.2_asym_RL` |

## Running

Open any `.asc` in LTspice (XVII or 24). Keep each lab folder together – the thyristor schematics load the model with `.lib` and use the `.asy` symbol from the same folder.

- **Lab 2:** `coolmos.lib` is the Infineon CoolMOS C3 model (SPA11N60C3). If LTspice does not find the part, add `.lib coolmos.lib` to the schematic.
- **Labs 5, 6:** `Thyristor_SCR_Sxx65x_Sxx70x_A_SPICE_Model_lib.lib` is the Littelfuse S8065J model, cleaned of the HTML wrapper the original download had.
- `.raw` result files are not included (some are several hundred MB) – just run the simulation.

Notes for Lab 6 (in Bulgarian) are in `lab6_controlled_rectifiers/NOTES_bg.txt`.
