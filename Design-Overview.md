# Design Overview

## Purpose and scope

The repository studies a household-scale refrigerator using an NH3-H2O absorption cycle and solar heat input. The target application is off-grid cooling in Sudan and similar climates. The nominal target is 200 W of cooling for a 150 L cold box held at 2-8 C.

This is a preliminary engineering design/model. The repository does not contain a prototype test, a complete validated system model, or a pressure-vessel design approved for fabrication. The phrase "design-complete" in older project materials should be read as referring to a documented concept and baseline calculations, not a construction release.

## Cycle in brief

1. Heat is supplied to the generator, driving ammonia-rich vapor from the aqueous solution.
2. The ammonia-rich vapor rejects heat and condenses at the high-side pressure.
3. A throttling device reduces refrigerant pressure before the evaporator.
4. Liquid ammonia evaporates at low pressure and removes heat from the cold box.
5. Ammonia vapor is absorbed into the weak solution in the absorber.
6. Rich and poor solution streams exchange heat in the solution heat exchanger (SHX) and return to the generator and absorber.

The model does not include shaft work or a mechanical compressor. That does not establish that the physical system needs no moving equipment: solution circulation and the proposed pressure/head arrangement have not been demonstrated experimentally.

## Baseline values

| Quantity | Value |
|---|---:|
| Q_evap | 200 W |
| T_evap / T_cond | -15 / 40 C |
| T_gen / T_abs | 135 / 30 C |
| P_low / P_high | 2.361 / 15.545 bar |
| Rich / poor liquid NH3 mass fraction | 0.40 / 0.25 |
| Generator vapor NH3 mass fraction | 0.9059 |
| Refrigerant flow | 0.6834 kg/h |
| Rich / poor solution flow | 2.9882 / 2.3048 kg/h |
| Circulation ratio | 4.37 |
| Q_gen / Q_abs / Q_cond | 471.5 / 396.7 / 274.8 W |
| COP | 0.424 |

These are outputs from the current baseline model, not independently measured values.

## Main components

- V-101 is modeled as the generator and solar receiver: a 200 mm OD, 4 m long steel shell.
- E-101 is a nominal compound parabolic concentrator (CPC), with a 400 mm aperture and about 3.98 m length in the collector-sizing calculation.
- E-102 is the air-cooled condenser; E-103 is the solution heat exchanger; E-104 is the evaporator inside the cold box.
- V-102 is described as an absorber integrated with V-101 in the design summary, although the physical integration and heat-rejection area need further engineering.
- V-103 and V-104 are rich- and poor-solution buffer tanks in the component specification.

The P&ID is a concept drawing. It should not be used alone to fabricate or assemble a pressure system.

## Project map

- `src/thermo/`: property models and cycle calculations.
- `src/geometry/`: solar sizing, component sizing, P&ID, and BOM generation.
- `cad/scripts/`: FreeCAD geometry generation and mesh assembly utilities.
- `sim/openfoam/`: a single-cylinder external-flow CFD study and a tutorial case.
- `docs/`: design summary, component specifications, literature extracts, and report source.
- `results/`: saved logs, plots, and a BOM snapshot.

## Main open engineering questions

The mixture-property implementation and its uncertainty need deeper validation; the teqp mixture VLE comparison in the saved log failed to converge. The absorber, solution circulation, startup/control behavior, heat losses, collector output over daily conditions, and full-system performance have not been experimentally demonstrated. See [Validation](Validation) and [Build Guide](Build-Guide).
