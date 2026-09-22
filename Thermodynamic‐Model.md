# Thermodynamic Model

## Why a Custom Model

CoolProp does not include binary interaction parameters for the 
NH₃-H₂O pair (CAS 7664-41-7 + 7732-18-5). A direct call like:

```python
from CoolProp.CoolProp import AbstractState
state = AbstractState("HEOS", "Ammonia&Water")