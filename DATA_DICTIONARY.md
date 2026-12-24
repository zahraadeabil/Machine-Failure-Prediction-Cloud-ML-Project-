# Data dictionary

| Raw field | Unit or values |
|---|---|
| Type | L, M, H |
| Air temperature [K] | Kelvin |
| Process temperature [K] | Kelvin |
| Rotational speed [rpm] | rpm |
| Torque [Nm] | Nm |
| Tool wear [min] | minutes |
| Machine failure | 0 = no failure, 1 = failure |

Exclude UDI, Product ID, TWF, HDF, PWF, OSF and RNF.
Numeric readings remain unchanged.
Type expands to three one-hot flags.
See artifacts/feature_schema.json for the feature order.
