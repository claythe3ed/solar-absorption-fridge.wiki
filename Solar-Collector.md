# Solar Collector (CPC)

## Sizing calculation

`src/geometry/solar_collector.py` sizes an ideal two-dimensional compound parabolic concentrator (CPC) from the cycle model's generator heat input. Its baseline inputs are:

| Input | Value | Source/status |
|---|---:|---|
| Generator duty | 471.5 W | Current cycle model output |
| Solar irradiance | 850 W/m2 | Labeled peak Sudan value in code; not an annual or daily site resource series |
| Optical efficiency | 0.75 | Assumed |
| Thermal efficiency | 0.65 | Assumed |
| Design margin | 1.40 | Assumed |
| Receiver diameter | 200 mm | Geometry target |
| Acceptance half-angle | 30 degrees | Design input |

The code calculates useful flux as `850 * 0.75 * 0.65 = 414.4 W/m2` and required aperture area as `471.5 * 1.40 / 414.4 = 1.593 m2`. The ideal concentration ratio is `1 / sin(30 degrees) = 2`, so an aperture width of 0.400 m follows for a 0.200 m receiver diameter. Dividing area by width gives a nominal length of 3.983 m.

## Interpreting the result

This is an algebraic sizing estimate, not an optical or thermal simulation. The code does not model sun position, incidence-angle modifier, reflector errors, shading, glass transmission over time, receiver absorptance/emittance, wind, thermal storage, piping loss, startup, clouds, or hourly/monthly weather. The irradiance and efficiencies are assumptions to be replaced by site measurements or defensible data and component performance tests.

The collector sizing is tied to `Q_gen_W = 471.5` as a copied baseline input; it does not call the cycle solver automatically. If cycle inputs change, update and revalidate the sizing input.

## Geometry targets

`docs/COMPONENT_SPECS.md` describes an aperture 400 mm wide, 3,980 mm long, 80 mm deep, with a 30-degree acceptance half-angle and 1.59 m2 aperture area. It also lists polished aluminum or acrylic reflector material, a 4 mm low-iron cover, and a galvanized support frame.

## CAD status

The tracked `cad/scripts/all_components.py` builds the condenser rings, evaporator rings, and cold box. It does not create a CPC mirror STEP/STL. The assembly script expects `cad/stl/cpc_mirror.stl`, which is not produced by the tracked scripts. Thus the saved `results/plots/cpc_mirror.png` and assembly renders do not make the CPC generation workflow reproducible by themselves.

## Next validation steps

1. Replace the peak-irradiance assumption with location-specific hourly or monthly data.
2. Document the source and test method for optical and thermal efficiencies.
3. Model CPC geometry and ray/thermal performance, including receiver and cover losses.
4. Measure useful heat delivered to the generator at relevant ambient conditions.
5. Re-run collector sizing whenever the cycle heat input changes.
