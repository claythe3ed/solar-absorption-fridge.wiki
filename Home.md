# Solar Absorption Fridge — Wiki

Welcome. This wiki documents the design, theory, and construction of a 
solar-powered NH₃-H₂O absorption refrigerator for off-grid household use 
in Sudan and similar climates.

## Quick Navigation

| Page | Purpose |
|---|---|
| [1. Design Overview](Design-Overview) | What we're building and why |
| [2. Thermodynamic Model](Thermodynamic-Model) | The physics behind the cycle |
| [3. Component Specifications](Component-Specifications) | Dimensions and specs |
| [4. Solar Collector (CPC)](Solar-Collector) | Non-tracking concentrator design |
| [5. CAD Models](CAD-Models) | 3D models and scripts |
| [6. Build Guide](Build-Guide) | Step-by-step construction |
| [7. Bill of Materials](Bill-of-Materials) | Procurement list with prices |
| [8. Validation & Testing](Validation) | Numerical and experimental checks |
| [9. Safety](Safety) | Ammonia handling protocols |
| [10. References](References) | Papers and books |
| [11. FAQ](FAQ) | Common questions |

## At a Glance

| Parameter | Value |
|---|---|
| Cooling capacity | 200 W |
| Cold box | 150 L, 2–8 °C |
| COP | 0.424 |
| Working pair | NH₃ (refrigerant) + H₂O (absorbent) |
| Generator temperature | 135 °C (solar) |
| Condenser temperature | 40 °C (air) |
| High-side pressure | 15.55 bar |
| Low-side pressure | 2.36 bar |
| Solar collector | CPC, 1.59 m² aperture |
| Location target | Sudan, 15°N |

## Key Achievement

CoolProp does not include a binary interaction pair for NH₃-H₂O. 
This project documents the gap and provides a validated 
Ziegler-Trepp alternative:

- [CoolProp Issue #341 comment](https://github.com/CoolProp/CoolProp/issues/341#issuecomment-5782035587)
- `src/thermo/ziegler_trepp_props.py` in the repository

## Status

**Design: Complete** — CAD, P&ID, thermodynamics, and BOM ready. 
**Prototype: Not yet built** — awaiting workshop phase.