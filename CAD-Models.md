# CAD Models

## Purpose

FreeCAD scripts are intended to create basic component geometry and STEP/STL exports. These are concept/sizing models, not controlled production drawings or certified pressure equipment models.

## Tracked generation scripts

- `cad/scripts/generator.py` creates a hollow 200 mm OD, 2.5 mm wall, 4 m cylinder with 5 mm end plates and four 25 mm diameter port stubs/holes. It exports `cad/step/generator.step` and `cad/stl/generator.stl`.
- `cad/scripts/all_components.py` exports a condenser made from five torus rings, an evaporator made from seven torus rings, and a hollow rectangular cold box. It exports STEP and coarse STL for those three shapes.
- `cad/scripts/assembly.py` loads five STL files, applies fixed placements/rotation, and renders three Matplotlib views.
- `cad/scripts/render_stl.py` renders one STL for inspection.

The intended coordinate convention is X = width, Y = height, Z = length along the receiver. Geometry dimensions are entered in millimeters.

## Run on Linux with FreeCAD

FreeCAD's Python modules are usually available through its own executable, not necessarily the system Python. From the repository root, use an installed `freecadcmd` executable appropriate to your FreeCAD package, for example:

```bash
freecadcmd cad/scripts/generator.py
freecadcmd cad/scripts/all_components.py
```

Then render/assemble with the Python environment containing NumPy, SciPy, trimesh, and Matplotlib:

```bash
python3 cad/scripts/assembly.py
python3 cad/scripts/render_stl.py cad/stl/generator.stl /tmp/generator.png iso
```

Check executable names and Python bindings for the installed FreeCAD version before relying on these example commands. The repository does not pin FreeCAD or provide an automated compatibility test.

## Known gaps

- `all_components.py` does not create a CPC mirror, while `assembly.py` tries to load `cpc_mirror.stl`. A clean regeneration therefore cannot build the full five-component render as written.
- The condenser and evaporator are disconnected torus rings, not continuous tube coils. Their total centerline length is not the listed 7.5 m and 6.37 m.
- Fins, headers, weldments, nozzle bore/wall geometry, supports, seals, and pressure-boundary details are not modeled.
- `generator.py` cuts holes equal to the 25 mm port OD, but the component specification says a 21 mm port bore.
- The assembly script has hard-coded placements and a 15-degree rotation; it is not a constrained mechanical assembly and does not establish clearances, supports, piping, or solar alignment.
- Existing render images and STEP/STL files are outputs; their presence does not guarantee they can be recreated with the currently tracked scripts.

## Engineering drawing

A V-101 TechDraw drawing script and native FreeCAD/PDF files may be present in the developer's local workspace, but they are not part of the tracked baseline described here. The drawing itself requires review for scale, legibility, dimensions, title-block metadata, and agreement with the released material/nozzle specification before it is used for fabrication. See [Component Specifications](Component-Specifications).
