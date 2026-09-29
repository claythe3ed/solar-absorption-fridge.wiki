# FAQ

## Is the refrigerator built?

No prototype or experimental run is documented in the repository. The project contains calculations, drawings/models, a BOM draft, and a limited cylinder CFD study.

## Does it deliver 200 W of cooling?

That is the cycle model's design input, not a measured result. The code sets `Q_evap_W` to 200 W and calculates the other cycle values around that target.

## Is the COP of 0.424 measured?

No. It is the baseline calculated COP, `Q_evap / Q_gen`, in `src/thermo/cycle_model.py`. No prototype data is present.

## Can it operate without electricity?

The modeled thermodynamic cycle uses heat rather than a mechanical refrigerant compressor. The repository does not define or validate all controls, instrumentation, solution circulation, startup, or auxiliary electrical requirements, so a fully electricity-free operating claim is not established.

## Why not call CoolProp for the NH3-H2O mixture?

The project documents that CoolProp HEOS lacks the required binary interaction data for this pair. The cycle instead combines CoolProp pure-fluid calls with a separate Ziegler-Trepp mixture model.

## Is the mixture model validated against teqp?

Not by the saved mixture-VLE run. The log records failed convergence for all attempted points. A separate logged check compares near-pure saturation temperatures against CoolProp and reports a maximum 0.63 C difference over its sample.

## Can I fabricate from the CAD and component table?

No. The geometry is incomplete and contains known mismatches; neither the model nor this wiki is a code-compliant fabrication package. Pressure equipment and ammonia circuits need professional engineering review and local approvals.

## Why does the CAD assembly fail to regenerate?

The assembly expects `cpc_mirror.stl`, but the tracked `all_components.py` script does not create the CPC. It also represents coils as disconnected torus rings rather than continuous tubing.

## Why do paths in the scripts mention `/root/fridge`?

Some older `__main__` blocks use an absolute path from the author's historical Linux environment. These outputs are not portable without changing the paths to repository-relative locations.

## Where should I start?

Read [Design Overview](Design-Overview), then [Thermodynamic Model](Thermodynamic-Model) and [Validation](Validation). Review [Safety](Safety) before considering any physical work.
