# Validation and Testing

This page separates calculations that have been reproduced from validations that are incomplete or only claimed in project notes.

## Current evidence

| Check | Repository evidence | What it establishes |
|---|---|---|
| Baseline cycle calculation | `src/thermo/cycle_model.py` runs with CoolProp and reports COP 0.424, pressures 2.361/15.545 bar, and listed flows | The current implementation reproduces its own baseline outputs in the prepared Python environment |
| Cycle regression | `tests/test_cycle_model.py` checks pressures, flows, COP, and overall energy closure | Guards selected outputs against accidental changes; does not independently validate physical accuracy |
| Automated tests | `python -m pytest -q` reported 2 passed in the validation environment | The suite currently contains a baseline regression and a trivial placeholder test |
| Solar sizing | `src/geometry/solar_collector.py` returns 1.593 m2 and 3.983 m for its configured inputs | Reproduces the algebra using assumed irradiance and efficiencies |
| Component sizing | `src/geometry/components_sizing.py` reproduces nominal geometry/sizing outputs | Reproduces code calculations from fixed assumptions; not design-code verification |
| Pure-fluid saturation comparison | `results/logs/teqp_vs_zt_20260925.txt` reports max 0.63 C over its listed pressures and two nearly-pure compositions | Sampled saturation correlation comparison only |
| Mixture VLE comparison | `results/logs/teqp_vle_20260925.txt` lists all 12 attempted mixture points as FAILED | The recorded run did not verify mixture agreement against teqp |
| Cylinder CFD | `results/logs/openfoam_cylinder_test_solver.log` reaches iteration/time 3000; notes report pressure residual did not fully converge | A single-cylinder flow calculation completed its configured loop, but this does not validate condenser performance |
| CFD heat-transfer number | `results/logs/openfoam_cylinder_test_htc.txt` reports 21.23 W/m2-K | The postprocessor estimates h using a fixed 1 mm boundary-layer thickness; it does not extract solved wall heat flux |
| Prototype test | No experimental prototype results found in the tracked project | Physical cooling capacity, COP, reliability, and safety remain unverified |

## Interpreting cycle closure

The model reports `Q_evap + Q_gen - Q_abs - Q_cond = 0.00 W` at its displayed precision. This is a useful internal accounting check. It is not an independent validation because duties are computed from the same set of model assumptions, compositions, and enthalpies.

## CFD scope and caveats

The OpenFOAM case is a two-dimensional single-cylinder crossflow study, not a full condenser coil. The saved case uses a wall temperature of 340 K and air reference temperature of 313.15 K. The HTC extraction script uses a hard-coded 340.15 K wall temperature and computes `h = rho * Cp * alpha_eff / delta` with `delta = 1 mm`. In the saved log, wall `nut` is zero, so the reported value reduces to a molecular-diffusivity estimate controlled by the chosen delta. Do not treat it as a validated U-value for the finned condenser.

## Recommended validation plan

1. Add property-level automated tests for composition conversions, correlation ranges, pure-component endpoints, and reference-state/unit behavior.
2. Independently compare liquid/vapor enthalpy and VLE at documented state points against a trusted implementation or source data; address the teqp convergence failure rather than counting it as a pass.
3. Reconcile the cycle's equilibrium composition and generator-state assumptions, then perform sensitivity and uncertainty analysis.
4. Validate exchanger UA and heat rejection with defensible correlations and/or calorimetric measurements.
5. Complete a full system prototype only after independent pressure-system and ammonia-safety review; record measured temperatures, pressures, flow rates, cooling load, solar input, and uncertainty.
6. Make every reported result reproducible from checked-in inputs and scripts.

## Run available checks

```bash
python -m pytest -q
python src/thermo/cycle_model.py
python src/geometry/solar_collector.py
python src/geometry/components_sizing.py
```

See [Thermodynamic Model](Thermodynamic-Model), [Solar Collector](Solar-Collector), and [Safety](Safety).
