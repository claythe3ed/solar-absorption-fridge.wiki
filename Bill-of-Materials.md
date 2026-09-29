# Bill of Materials

## Current snapshot

`results/bom.csv` is the current checked-in BOM snapshot. `src/geometry/bom_generator.py` defines 35 line items in eight categories and uses an exchange-rate constant of 600 SDG per USD. Its prices are explicitly indicative and carry a stated local-variation estimate of about +/-30%; they are not quotations or a procurement commitment.

The committed CSV lists a total of USD 2,184 (about 1,310,400 SDG using the script's configured rate). Confirm supplier quotes, delivery, duty, taxes, certification, transport, and the exchange rate before budgeting or purchase.

## Categories in the current CSV

- Steel pipes and vessels
- Solar collector
- Insulation
- Valves
- Instruments
- Working fluids
- Fabrication services
- Consumables

The script contains local procurement notes for Sudan. Availability, vendor names, prices, and lead times must be checked at the time of purchase.

## Generate a new snapshot

```bash
python src/geometry/bom_generator.py
```

The script writes to `/root/fridge/results/bom.csv` in its current main block. That absolute path is specific to the author's historical environment; change it to a repository-relative path before regenerating on another machine. Do not overwrite the checked-in snapshot until prices, quantities, currency conversion, and specifications have been reviewed.

## Reconciliation needed

- The README says quantities only and no prices, but both the BOM script and checked-in CSV contain unit prices and subtotals.
- The BOM generator's V-101 note states a 16 bar design pressure, while `docs/COMPONENT_SPECS.md` specifies 25 bar. Resolve the design basis before requesting quotes.
- The BOM's relief valves, pipe fittings, copper-steel joining consumables, ammonia grade, and test services require specialist compatibility and code review. In particular, do not infer suitability from the BOM wording alone.
- BOM quantities describe procurement assumptions, not a verified takeoff from complete CAD geometry.

See [Component Specifications](Component-Specifications), [Safety](Safety), and [Build Guide](Build-Guide) before using the list.
