# ISO 286 Limits and Fits, and Metric Tap Drills

A fit is two deviations, not two diameters. Once the hole and shaft limits are written down, clearance, transition or interference follows from four numbers, and a dispute with a supplier becomes a calculation instead of an opinion.

## 1. Clearance, transition and interference

For a hole and shaft pair at the same nominal diameter:

```text
maximum clearance = hole_max − shaft_min
minimum clearance = hole_min − shaft_max
```

| Result | Meaning |
|---|---|
| `min clearance > 0` | clearance fit: the shaft always enters |
| `min ≤ 0 ≤ max` | transition fit: may be clearance or interference |
| `max clearance < 0` | interference fit: always pressed or shrunk |

The same four limits give the fit tolerance, which is what the shop actually has to hold:

```text
fit tolerance = max clearance − min clearance = IT_hole + IT_shaft
```

That identity is worth remembering: tightening a fit means tightening one of the two IT grades, and that is a cost decision, not a drawing preference.

## 2. How an ISO 286 designation is built

A designation such as `40 H7/g6` has three parts:

- `40` — nominal diameter in mm.
- `H7` — hole: capital letter = fundamental deviation, number = standard tolerance grade.
- `g6` — shaft: lowercase letter = fundamental deviation, number = IT grade.

The fundamental deviation fixes where the tolerance zone sits relative to the nominal size; the IT grade fixes its width. Both depend on the nominal size range, so the actual micrometres must be read from ISO 286-2 (or from the calculator) for the specific diameter. No tolerance values are reproduced in this sheet: a copied table with the wrong size range is worse than no table.

Two conventions cover most drawings:

- **Hole basis**: `H` for the hole, a lettered shaft (`g6`, `h6`, `k6`, `p6`). Preferred in general machine design because holes can be made with standard reamers and gauges.
- **Shaft basis**: `h` for the shaft, a lettered hole (`G7`, `K7`, `P7`). Used where one shaft carries several parts with different fits.

Interference fits need more than the limits: press force, temperature difference and surface finish decide whether the joint survives. `40 H7/p6` on a drawing is a starting point, not an installation procedure.

### Worked example

`40 H7/g6`, a common sliding fit for a locating spigot:

```text
Hole 40 H7: 0 / +25 µm     → 40.000 … 40.025 mm
Shaft 40 g6: −9 / −25 µm   → 39.975 … 39.991 mm

max clearance = 25 − (−25) = 50 µm
min clearance = 0 − (−9)   =  9 µm
```

So the joint is a clearance fit between 9 and 50 µm, with a fit tolerance of 41 µm (IT7 25 + IT6 16). Verify the micrometre values against ISO 286-2 for the 30–50 mm range before releasing a drawing, and confirm that 9 µm minimum clearance is enough for the expected temperature difference and surface roughness.

Thermal mismatch is easy to underestimate. For dissimilar materials:

```text
Δd = (α_shaft − α_hole) · d · ΔT
```

Steel against aluminium at a 40 °C rise moves a 40 mm fit by roughly 20 µm — more than the whole IT6 band.

## 3. Metric tap drill size

For a metric cutting tap in a through or blind hole:

```text
D_drill ≈ d − P
```

| Symbol | Meaning | Unit |
|---|---|---|
| `D_drill` | pilot drill diameter | mm |
| `d` | nominal thread diameter | mm |
| `P` | thread pitch | mm |

Calculated values for common coarse pitches, before catalogue rounding:

| Thread | Pitch `P` | `d − P` | Drill used in practice |
|---|---|---|---|
| M3 | 0.50 | 2.50 | 2.5 mm |
| M4 | 0.70 | 3.30 | 3.3 mm |
| M5 | 0.80 | 4.20 | 4.2 mm |
| M6 | 1.00 | 5.00 | 5.0 mm |
| M8 | 1.25 | 6.75 | 6.8 mm |
| M10 | 1.50 | 8.50 | 8.5 mm |
| M12 | 1.75 | 10.25 | 10.2 mm |

The last column is the value a catalogue chart gives; it rounds `d − P` to the nearest preferred drill. Treat the table as a cross-check, not as a substitute for the tap manufacturer's recommendation, which accounts for material, coating and the percentage of thread engagement.

Three cases break the simple rule:

- **Forming (roll) taps** need a larger pilot hole, typically close to the pitch diameter minus a material-dependent allowance. Do not use `d − P`.
- **Fine pitches** need the actual pitch, e.g. M10 × 1.25 gives 8.75 mm, not 8.5 mm.
- **Difficult materials** (stainless, titanium, deep holes) often need a larger hole to avoid tap breakage, at the cost of thread engagement.

A clearance hole for a bolt is a different calculation, governed by the ISO 273 series (fine, medium, coarse). It is not `d − P`, and the series should be called out on the drawing rather than left to the shop.

## 4. Online calculators

- ISO 286 limits and fits (hole basis, selected shaft zones): https://mechwiki.com/en/calc/fit-tolerance
- Metric tap drill and bolt clearance sizes: https://mechwiki.com/en/calc/tap-drill

The fits calculator prints both limit deviations and the resulting maximum and minimum clearance, so the worked example above can be reproduced for any diameter in its range.
