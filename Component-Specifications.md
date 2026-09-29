# Component Specifications

This page summarizes the current repository targets. They are preliminary design values, not certified manufacturing drawings. Pressure-boundary design, materials compatibility, weld details, relief sizing, test pressure, and applicable code requirements require review by qualified pressure-vessel and refrigeration professionals.

## Primary equipment

| Tag | Component | Repository target |
|---|---|---|
| V-101 | Generator / receiver | 200 mm OD x 4,000 mm long; nominal 2.5 mm wall; 195 mm derived ID; 5 mm end closures; 25 bar stated design pressure |
| V-102 | Absorber | Described as integrated with V-101; additional manufacturing detail is explicitly incomplete |
| E-101 | CPC collector | 400 mm aperture, 3,980 mm nominal length, 80 mm depth in component spec; 30 degree acceptance half-angle |
| E-102 | Condenser | 15 mm OD tube; 7.5 m total in the design summary; 5 passes/rings; air-cooled |
| E-103 | SHX | Tube-in-tube, 2 m; stated 70% effectiveness and about 277 W duty |
| E-104 | Evaporator | 10 mm OD tube; 6.37 m; 7 turns/rings; inside the cold box |
| V-103 | Rich solution tank | 3.0 L target; 40% NH3 by mass |
| V-104 | Poor solution tank | 2.3 L target; 25% NH3 by mass |
| BOX-01 | Cold box | 700 x 700 x 800 mm external; 500 x 500 x 600 mm internal; nominal 150 L; 100 mm insulation |
| FRAME-01 | Support frame | 40 x 40 x 3 mm galvanized angle; 12 m total stated length; adjustable tilt target 0-30 degrees |

## Process baseline

- Cooling load: 200 W.
- Evaporator / condenser temperatures: -15 C / 40 C.
- Generator / absorber temperatures: 135 C / 30 C.
- Low / high pressures: 2.361 / 15.545 bar from the cycle model.
- Rich / poor solution compositions: 0.40 / 0.25 NH3 mass fraction.

The values appear in `docs/DESIGN_SUMMARY.md` and `docs/COMPONENT_SPECS.md`; see those files for details and the instrument, valve, and piping schedules.

## Known inconsistencies to resolve

- The component specification lists a 25 bar design pressure and a 25 bar hydro test. The BOM note for the generator instead says design pressure 16 bar. The value must be resolved by an engineer before procurement or testing.
- The generator geometry script creates 25 mm diameter port holes. The component specification calls for 25 mm OD ports with 2 mm wall and a 21 mm bore. The model therefore does not reflect the stated bore.
- The BOM describes the absorber and generator materials/pressures differently from some of the specification text; reconcile the controlled material and pressure schedule.
- The 3.97 m2 absorber figure is calculated as an area required using assumed `U` and temperature approach in `components_sizing.py`; the design summary describes 3.97 m2 as area available. Those are not interchangeable statements.
- The CAD builder's 300 mm torus rings are not continuous coils and do not verify the specified tube path, total length, joins, or fin geometry.

## Safety boundary

The listed dimensions and test values must not be used as instructions to fabricate or pressurize a vessel. This wiki does not establish code compliance, minimum wall thickness, corrosion allowance, nozzle reinforcement, material certification, weld procedure qualification, relief capacity, or safe hydrotest procedure. See [Safety](Safety) and [Build Guide](Build-Guide).
