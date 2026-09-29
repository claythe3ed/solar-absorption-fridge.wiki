# Thermodynamic Model

## Purpose

The cycle model calculates a nominal steady-state NH3-H2O absorption cycle. CoolProp supplies pure-fluid properties; the repository's Ziegler-Trepp (ZT) implementation supplies mixture enthalpy/equilibrium estimates, with Patek-Klomfar (PK) bubble/dew temperature correlations. CoolProp HEOS does not provide the required NH3-H2O binary interaction data, so the mixture is not modeled by a direct CoolProp HEOS call.

## Implementations in the repository

- `src/thermo/ziegler_trepp_props.py` implements mass/mole fraction conversions, ZT excess Gibbs-energy functions, PK bubble/dew temperatures, an activity-coefficient vapor-composition estimate, and liquid/vapor enthalpy estimates.
- `src/thermo/cycle_model.py` is the baseline cycle calculation and uses the ZT module plus CoolProp for pure ammonia.
- `src/thermo/ammonia_water_iapws.py` wraps `iapws.ammonia.H2ONH3`, including a density root solve. It calls the library's private `_prop` method and is not the property path used by the baseline cycle.
- `src/thermo/alamdari_props.py` contains explicit correlations attributed to Soleimani Alamdari (2007); it is an alternate implementation, not the model used by `cycle_model.py`.
- `src/thermo/solution_properties.py` contains simpler approximate relations and is not the baseline cycle path.

## Baseline calculation

The cycle takes evaporator, condenser, generator, and absorber temperatures; cooling load; rich/poor solution mass fractions; and SHX effectiveness from `DESIGN` in `cycle_model.py`.

1. Low and high pressures are calculated from pure-ammonia saturation at the evaporator and condenser temperatures.
2. Refrigerant enthalpies are evaluated as pure-ammonia saturated liquid/vapor values. The expansion valve is treated as isenthalpic.
3. Generator vapor composition is estimated by `vapor_ammonia_at_bubble(P_high, x_poor)`.
4. Refrigerant flow follows the evaporator energy balance: `m_r = Q_evap / (h_8 - h_7)`.
5. Rich/poor solution flows follow total and ammonia component balances.
6. Rich solution outlet temperature is set by a fixed-effectiveness interpolation across the generator/absorber temperature difference.
7. Generator, absorber, condenser, and SHX duties are calculated from the resulting enthalpies and mass flows.

The current run yields COP 0.424 and closes the printed overall energy balance to 0.00 W at the displayed precision. This numerical closure is internal to the model and is not independent proof that its assumptions or properties are accurate.

## Important limitations

- ZT mixture liquid enthalpy uses a pressure estimate based on ammonia saturation pressure and composition, not a complete pressure-specific liquid-state calculation.
- The liquid enthalpy routine uses CoolProp pure-liquid values and an excess-enthalpy term; above a pure-fluid critical temperature it substitutes a 100 bar pure-fluid state. That is an approximation, not a general mixture state solver.
- The vapor enthalpy routine mixes pure-component enthalpies at partial pressures. It does not calculate a complete nonideal vapor mixture state.
- `vapor_ammonia_at_bubble` calculates equilibrium composition at a bubble-point temperature; the cycle applies that estimate at its generator pressure while using a separate fixed generator temperature for energy calculations.
- The baseline calculation uses fixed design inputs and simplified heat-exchanger/SHX assumptions. It does not solve all state temperatures, pressure drops, heat losses, or transient behavior together.
- The pure-fluid saturation comparison log reports a maximum deviation of 0.63 C for the sampled points. The logged teqp mixture-VLE attempts failed to converge, so no successful ZT-versus-teqp mixture validation is established by that log.

## Reproduce

From the repository root, with the declared dependencies installed:

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python src/thermo/cycle_model.py
python -m pytest -q
```

The cycle can also be imported as `src.thermo.cycle_model`. The model is intended for preliminary engineering analysis; have property methods and cycle assumptions independently reviewed before using the numbers for equipment procurement or fabrication.

## Data provenance

The repository stores coefficient transcriptions and extracts under `docs/datasheets/`, especially `ziegler_trepp_coefficients.md`, `kherris_tables.txt`, and `sadhukhan_tables.txt`. The sources and scope notes are listed in [References](References). Coefficient transcription agreement does not, by itself, validate the implementation or a complete cycle.
