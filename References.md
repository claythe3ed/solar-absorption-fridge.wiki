# References

This page lists sources named in the repository. It does not independently establish that each source supports every implementation detail. Consult the original publication and verify bibliographic details before formal citation.

## Thermodynamic properties and cycle analysis

- Ziegler, B. and Trepp, C. (1984). "Equation of state for ammonia-water mixtures." *International Journal of Refrigeration*, 7(2), 101-106.
- Patek, J. and Klomfar, J. (1995). "Simple functions for fast calculations of selected thermodynamic properties of the ammonia-water system." *International Journal of Refrigeration*, 18(4), 228-234.
- Tillner-Roth, R. and Friend, D. G. (1998). "A Helmholtz free energy formulation of the thermodynamic properties of the mixture {water + ammonia}." *Journal of Physical and Chemical Reference Data*, 27(1), 63-96.
- Kherris, S., Makhlouf, M., Zebbar, D., and Sebbane, O. (2013). "Contribution study of the thermodynamics properties of the ammonia-water mixtures." *Thermal Science*, 17(3), 891-902. DOI recorded in the local extract: 10.2298/TSCI110206083K.
- Sadhukhan, K., Chowdhuri, A. K., and Mandal, B. K. (2012). "Computer Based Thermodynamic Properties of Ammonia-Water Mixture for the Analysis of Power and Refrigeration Cycles." *International Journal of Thermodynamics*, 15(3), 133-139. DOI recorded in the local extract: 10.5541/ijot.375.
- Soleimani Alamdari, G. (2007). "Simple Functions for Predicting the Thermodynamic Properties of Ammonia-Water Mixture." *International Journal of Engineering*, 20(1), 94-104, as cited by `src/thermo/alamdari_props.py` and the local text extract.
- Herold, K. E., Radermacher, R., and Klein, S. A. *Absorption Chillers and Heat Pumps*. CRC Press. Edition/year are not specified in this repository.

## Software and issue references

- CoolProp issue #341, cited by the README for the NH3-H2O binary interaction data gap: https://github.com/CoolProp/CoolProp/issues/341
- teqp issue #193, cited by the README for reported NH3-H2O VLE solver convergence problems: https://github.com/usnistgov/teqp/issues/193
- IAPWS (2001), *Guideline on the IAPWS Formulation 2001 for the Thermodynamic Properties of Ammonia-Water Mixtures*, as cited in the repository source notes.

## Local source material

The repository stores extracts/transcriptions under `docs/datasheets/`:

- `ziegler_trepp_coefficients.md`
- `kherris_tables.txt`
- `sadhukhan_tables.txt`
- `alamdari_tables.txt`

Coefficient agreement between transcriptions helps trace the code inputs but is not a substitute for checking equations, units, validity ranges, and the original publication. See [Thermodynamic Model](Thermodynamic-Model) and [Validation](Validation).
