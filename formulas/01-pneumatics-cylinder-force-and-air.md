# Pneumatic Cylinders: Force, Bore and Air Consumption

Two numbers decide most cylinder selections: the thrust available at the working pressure, and the compressed air the cylinder will consume per cycle. Both follow from the bore, the rod diameter and the pressure, and both are easy to check by hand before a supplier is contacted.

## 1. Force

For a single-rod, double-acting cylinder with bore `D` and rod diameter `d`, use the gauge pressure at the supply port and assume negligible exhaust backpressure.

```text
Extend:  F_ext = p · π D² / 4 · η
Retract: F_ret = p · π (D² − d²) / 4 · η
```

| Symbol | Meaning | Unit |
|---|---|---|
| `F_ext`, `F_ret` | available thrust after applying the load factor, extend and retract | N |
| `p` | working pressure, gauge | MPa (= N/mm²) |
| `D` | bore (piston) diameter | mm |
| `d` | rod diameter | mm |
| `η` | allowable load factor, dimensionless | — |

Because 1 MPa = 1 N/mm² and the areas are in mm², the result is already in newtons. No unit conversion factor is needed.

`η` combines piston friction and the share of thrust you are willing to use. For clamping and lifting, 0.5–0.7 is a common starting range; for a fast transfer with low friction, 0.7–0.8. It is an application choice, not a constant.

Solving the extend equation for the bore needed to produce a required force `F_req`:

```text
D_min = sqrt( 4 F_req / (π p η) )
```

Round up to the smallest standard bore that meets `D_min`. The [ISO 15552:2018](https://www.iso.org/standard/66921.html) mounting-dimension series includes 32, 40, 50, 63, 80 and 100 mm. Check the actual rod diameter in the selected cylinder's catalogue.

### Worked example

Bore 40 mm, rod 16 mm, gauge pressure 0.5 MPa, load factor 0.6:

```text
A_ext  = π · 40² / 4          = 1256.6 mm²
A_ret  = π · (40² − 16²) / 4  = 1055.6 mm²

F_ext  = 0.5 · 1256.6 · 0.6   = 377 N
F_ret  = 0.5 · 1055.6 · 0.6   = 317 N
```

The area loss relative to extension is `(A_ext − A_ret) / A_ext = (d / D)² = (16 / 40)² = 0.16`, or 16 %. With the same `p` and `η`, the retract force is also 16 % lower. Use `F_ret` to size a cylinder that works in retraction. The [SMC CP96 output table, PDF page 6](https://static.smc.eu/pdf/CP96.pdf#page=6), lists this 40 mm bore and 16 mm rod pair.

Sizing the other way: 1,000 N required at 0.6 MPa with `η` = 0.6 gives `D_min` = 59.5 mm, so the next standard bore is 63 mm.

## 2. Free-air consumption

The example expresses free-air volume in litres at 0.1013 MPa absolute and 20 °C. Assuming the cylinder air is at the reference temperature, one stroke of swept volume `A · s` uses:

```text
V_ref = A · s · (p_abs / p_ref) / 10⁶   [litres]
```

| Symbol | Meaning | Unit |
|---|---|---|
| `V_ref` | free air per stroke at the stated reference conditions | L |
| `A` | effective piston area (extend or retract) | mm² |
| `s` | stroke | mm |
| `p_abs` | cylinder absolute pressure = gauge pressure + local atmospheric pressure | MPa |
| `p_ref` | absolute reference pressure (0.1013 MPa in the example) | MPa |

[ISO 8778:2003](https://www.iso.org/standard/26559.html) uses 0.100 MPa absolute, 20 °C and 65 % relative humidity for ANR. When comparing consumption figures, use the same reference conditions.

For a double-acting cylinder, add one extend stroke and one retract stroke. Multiply by cycles per minute for the flow the valve and FRL unit must supply.

### Worked example

Same cylinder, 100 mm stroke and 0.5 MPa gauge, with local atmospheric pressure equal to `p_ref`. Then `p_abs` = 0.6013 MPa and `p_abs / p_ref` ≈ 5.94.

```text
Extend:  1256.6 · 100 · 5.94 / 10⁶  = 0.746 L
Retract: 1055.6 · 100 · 5.94 / 10⁶  = 0.627 L
Per cycle:                            ≈ 1.37 L
```

At 20 cycles per minute that is about 27 L/min at the stated reference conditions. At 60 cycles per minute, it is about 82 L/min. Size the valve, tubing and FRL for peak flow.

## 3. Assumptions and limits

- Quasi-static motion: acceleration forces and kinetic energy at the end stop are not included. Cushioning and shock absorbers are selected separately.
- Valve flow, tubing pressure drop and leakage are excluded. The pressure at the cylinder is the pressure that matters, and it is always below the compressor setting.
- `η` is a working allowance, not a measured efficiency. Confirm it against the application.
- Long strokes need a rod buckling check and a guide; a bare force calculation does not cover either.
- Vacuum ejectors and nozzles are outside these two formulas. The air-consumption calculator covers them as a separate case.

## 4. Online calculators

- Cylinder force and bore: https://mechwiki.com/en/calc/cylinder-bore
- Compressed air consumption: https://mechwiki.com/en/calc/cylinder-air-consumption

The bore calculator reports theoretical force and checks the load factor separately. The air calculator shows the pressure ratio and can include extra volume from the tubing.
