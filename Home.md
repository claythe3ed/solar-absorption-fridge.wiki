# Solar Absorption Fridge Wiki

This wiki documents the current engineering study for a solar-heated ammonia-water absorption refrigerator intended for off-grid household cooling in Sudan. It is a design and modeling project, not a construction-approved pressure-vessel package.

## Navigation

| Page | Covers |
|---|---|
| [Design Overview](Design-Overview) | Purpose, cycle arrangement, baseline targets, project layout |
| [Thermodynamic Model](Thermodynamic-Model) | Property models, cycle equations, validation limits |
| [Component Specifications](Component-Specifications) | Published dimensions and manufacturing targets |
| [Solar Collector](Solar-Collector) | CPC sizing assumptions and unresolved optical/thermal questions |
| [CAD Models](CAD-Models) | FreeCAD scripts, exports, and current model gaps |
| [Build Guide](Build-Guide) | Reproducible software workflow and engineering hold points |
| [Bill of Materials](Bill-of-Materials) | Current quantities, indicative prices, and conflicts |
| [Validation](Validation) | What has been run, what passed, and what remains unverified |
| [Safety](Safety) | Ammonia and pressure-system hazards and required review |
| [References](References) | Literature cited by the repository |
| [FAQ](FAQ) | Scope and common questions |

## Baseline at a glance

| Parameter | Repository baseline |
|---|---:|
| Cooling load | 200 W |
| Cold-box volume | 150 L |
| Target box temperature | 2-8 C |
| Evaporator temperature | -15 C |
| Condenser temperature | 40 C |
| Generator temperature | 135 C |
| Absorber temperature | 30 C |
| Working pair | NH3 refrigerant / water absorbent |
| High / low pressure | 15.545 / 2.361 bar |
| Cycle COP | 0.424 |
| Solar aperture area | 1.593 m2 (calculated target) |

These are model/design values from `src/thermo/cycle_model.py`, `src/geometry/solar_collector.py`, and `docs/DESIGN_SUMMARY.md`. They are not measured prototype performance.

## Current status

The cycle script reproduces the documented baseline in the project validation environment, and a baseline regression test exists. The recorded comparison supports the pure-fluid saturation check to a maximum temperature difference of 0.63 C at the sampled pressures. The saved teqp mixture-VLE run did not converge at the tested points. No prototype or experimental performance result is present in the repository.

The tracked CAD builder does not yet produce the CPC model expected by the assembly script, and the tracked CAD coils are simple rings rather than continuous helical tubing. Some newer FreeCAD drawing and OpenFOAM files may exist only in a developer's local worktree; they are not automatically part of the tracked design baseline.

## Source of truth

For calculated cycle inputs and outputs, see `src/thermo/cycle_model.py`. For component targets, see `docs/DESIGN_SUMMARY.md` and `docs/COMPONENT_SPECS.md`. If this wiki and those files disagree, record the discrepancy and resolve the source documents rather than silently treating either value as verified.
