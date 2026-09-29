# Build Guide

## Important scope note

This page describes how to reproduce software outputs and what must be resolved before a physical build. It is not a pressure-vessel fabrication procedure. The listed pressure, hydrotest, weld, and material values are preliminary design statements and must be reviewed and approved by qualified professionals under the applicable local codes before any pressure-system work.

## Software environment

The root `requirements.txt` declares NumPy, SciPy, Matplotlib, pandas, CoolProp, Jupyter, and pytest. Use Python 3.12 or newer as stated in the README; the project does not pin exact dependency versions.

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
```

The shell setup command uses `.` so it works in common POSIX shells. Run commands from the repository root.

## Reproduce core outputs

```bash
python src/thermo/cycle_model.py
python -m pytest -q
python src/geometry/solar_collector.py
python src/geometry/components_sizing.py
python src/geometry/bom_generator.py
python src/geometry/pid_diagram.py
```

The BOM and P&ID scripts write output under absolute `/root/fridge/...` paths in their current `__main__` blocks. On another machine, including a typical Ubuntu home directory, those paths must be changed before running or the scripts refactored to derive paths from the repository root. The cycle script itself is importable as a package and runnable directly.

The root `Makefile` offers `make install`, `make run`, `make test`, and `make clean`; `make run` only runs the placeholder `src/main.py`, not the full engineering workflow.

## Optional tools

- FreeCAD is needed for the CAD scripts, with its Python modules available in the invoked FreeCAD environment. See [CAD Models](CAD-Models).
- OpenFOAM and a compatible environment setup are needed for the CFD case. The local `Allrun` file sources `~/.openfoam_env`; this setup is machine-specific and is not a portable installation recipe.
- teqp is used by an optional comparison script but is not declared in `requirements.txt`. The saved mixture-VLE comparison reports nonconvergence.
- `ammonia_water_iapws.py` imports the `iapws` package, which is also not declared in the root requirements.

## Before physical fabrication

Do not treat scripts or this wiki as a release package. At minimum, resolve the pressure/design contradictions, complete code-compliant vessel calculations, verify ammonia compatibility for every wetted material/seal, size relief devices, approve weld procedures/inspection and pressure tests, validate thermal performance, and document emergency procedures. See [Safety](Safety), [Component Specifications](Component-Specifications), and [Validation](Validation).
