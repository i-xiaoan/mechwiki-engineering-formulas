# Rolling Bearings and Linear Guides: Rating Life

Rating life is a statistical estimate, not a guarantee. It answers one question: at a given load and speed, how long until 10 % of a population of identical bearings has failed? That is why the result is called L10, and why the catalogue's basic dynamic load rating `C` is the only number the formula needs.

## 1. Bearing L10 life

```text
L10  = (C / P)^p × 10⁶          [revolutions]
L10h = 10⁶ / (60 n) × (C / P)^p [hours]
```

| Symbol | Meaning | Unit |
|---|---|---|
| `C` | basic dynamic load rating, from the catalogue | N or kN |
| `P` | equivalent dynamic bearing load | same unit as `C` |
| `p` | life exponent: 3 for ball, 10/3 for roller | — |
| `n` | rotational speed | rpm |
| `L10` | rating life, 90 % reliability | 10⁶ rev |
| `L10h` | rating life | h |

`C` and `P` must be in the same unit; the ratio is dimensionless, so kN/kN is fine.

The equivalent dynamic load for combined loading is:

```text
P = X · F_r + Y · F_a
```

`X` and `Y` come from the bearing catalogue and depend on the ratio `F_a / F_r` and on the bearing type. Do not assume `X = 1, Y = 0` when there is thrust.

### Worked example

Deep groove ball bearing 6205, `C` = 14.0 kN, radial load 2.5 kN, 1,500 rpm, no thrust so `P` = 2.5 kN:

```text
C / P = 14.0 / 2.5 = 5.6
L10   = 5.6³ × 10⁶ = 175.6 × 10⁶ rev
L10h  = 10⁶ / (60 · 1500) × 175.6
      = 11.11 × 175.6 ≈ 1,951 h
```

Doubling the load is expensive: at `P` = 5.0 kN the life falls to about 244 h, an eighth. A bearing chosen on static load alone usually fails this check.

### Assumptions and limits

- The load and speed are steady. A duty cycle needs a weighted equivalent load, not an average of life hours.
- Adequate lubrication, cleanliness and alignment are assumed. Contamination and poor lubrication can cut life by an order of magnitude and are not in the formula.
- `L10` is 90 % reliability at the rated conditions. Modified rating life for other reliability or contaminated lubrication uses ISO 281 adjustment factors from the bearing manufacturer; those factors are not reproduced here because they are catalogue-specific.
- Very low speeds, oscillating motion and static loads need the static safety factor `C0 / P0`, a separate check.

## 2. Linear guide rating life

Ball and roller guides use the same structure with a load factor `f_w` and a travel-based rating:

```text
Ball:   L = (C / (f_w · P))³      × 50 km
Roller: L = (C / (f_w · P))^(10/3) × 100 km
```

| Symbol | Meaning | Unit |
|---|---|---|
| `C` | basic dynamic load rating of the block | N |
| `P` | applied load per block | N |
| `f_w` | load factor for vibration and shock | — |
| `L` | rating life, 90 % reliability | km |

Typical `f_w`: 1.0–1.2 for smooth operation without shock, 1.2–1.5 for general industrial duty, 1.5–3.0 for shock, vibration or frequent reversal. The exact bands are in the guide manufacturer's catalogue; use theirs.

### Worked example

Ball guide, `C` = 20 kN per block, `P` = 2 kN, `f_w` = 1.2:

```text
C / (f_w · P) = 20 / (1.2 · 2) = 8.33
L = 8.33³ × 50 = 578.7 × 50 ≈ 28,900 km
```

At 1 m of travel per cycle, that is roughly 28.9 million cycles.

Note that a four-block carriage shares load unevenly; the worst-loaded block sets the life, and a moment load can multiply it several times. Use the manufacturer's load calculation, not a simple division by four.

## 3. Ball screw: critical speed and buckling

These two checks often limit a vertical or long-span screw before its rated life does.

Critical speed, with root diameter `d_r` in mm, support span `L` in mm and end-fixity coefficient `f`:

```text
n_allow = f · d_r / L² × 10⁷   [rpm]
```

Buckling, where `L_a` is the maximum distance from the nut to the fixed bearing and `m` is the mounting coefficient:

```text
P_allow = m · d_r⁴ / L_a² × 10⁴   [N]
```

Coefficients by end fixity, as used by common ball-screw catalogues:

| End fixity | `f` (critical speed) | `m` (buckling) |
|---|---|---|
| Fixed–free | 3.4 | 1.3 |
| Supported–supported | 9.7 | 5.0 |
| Fixed–supported | 15.1 | 10.0 |
| Fixed–fixed | 21.9 | 19.9 |

The `f` values include a 0.8 allowance; the theoretical critical speed is `n_allow / 0.8`. Buckling and critical speed are independent checks: a short, large-diameter screw can pass one and fail the other.

### Worked example

`d_r` = 16 mm, span 1,000 mm, fixed–supported:

```text
n_allow = 15.1 · 16 / 1000² × 10⁷ = 2,416 rpm
```

With a nut-to-bearing distance of 800 mm and the same mounting, buckling load is:

```text
P_allow = 10 · 16⁴ / 800² × 10⁴ = 10,240 N
```

Apply the application's safety factor on top of both values; the calculator lets you change the span independently for each check.

## 4. Online calculators

- Bearing L10 and L10h: https://mechwiki.com/en/calc/bearing-life
- Linear guide life `[Chinese]`: https://mechwiki.com/calc/linear-guide-life
- Ball screw critical speed and buckling `[Chinese]`: https://mechwiki.com/calc/ball-screw-check

The bearing calculator also resolves the support reactions of a two-bearing shaft, which is where the `P` value usually comes from.
