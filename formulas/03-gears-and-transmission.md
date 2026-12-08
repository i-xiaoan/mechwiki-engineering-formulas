# Spur and Helical Gears: Geometry, Loads and a Strength Screen

Gear sizing starts with geometry, because centre distance and ratio are fixed early and are expensive to change later. Tooth loads come next, and the strength check comes last, with factors that belong to the standard rather than to a short formula.

## 1. Geometry of standard external gears

```text
Spur:    d = m · z
         a = m · (z1 + z2) / 2
         d_a = d + 2m
         d_f = d − 2.5m
         d_b = d · cos α

Helical: m_t = m_n / cos β
         d = m_n · z / cos β = m_t · z
         a = m_n · (z1 + z2) / (2 cos β)
         p_n = π · m_n      p_t = π · m_t
```

| Symbol | Meaning | Unit |
|---|---|---|
| `m` | module (spur) | mm |
| `m_n`, `m_t` | normal and transverse module (helical) | mm |
| `z`, `z1`, `z2` | tooth counts | — |
| `β` | helix angle | ° |
| `α` | pressure angle, typically 20° | ° |
| `d` | reference (pitch) diameter | mm |
| `d_a`, `d_f`, `d_b` | tip, root and base diameter | mm |
| `a` | centre distance | mm |
| `p_n`, `p_t` | normal and transverse circular pitch | mm |

These are the unshifted (zero profile shift) relations. Profile-shifted gears keep the same reference diameters but change the working pressure angle and the centre distance; do not use the formulas above for a shifted pair without the correction.

Ratio and speed follow the tooth count exactly for a single mesh:

```text
i = z2 / z1 = n1 / n2
```

### Worked example

Spur pair, `m` = 2 mm, `z1` = 20, `z2` = 60:

```text
d1 = 2 · 20 = 40 mm
d2 = 2 · 60 = 120 mm
a  = 2 · (20 + 60) / 2 = 80 mm
i  = 60 / 20 = 3
```

The same pair as a helical gear with `m_n` = 2 mm and `β` = 15°:

```text
m_t = 2 / cos 15° = 2.071 mm
d1  = 2 · 20 / cos 15° = 41.41 mm
a   = 2 · 80 / (2 · cos 15°) = 82.82 mm
```

The helix angle moves the centre distance by 2.8 mm without changing the ratio. That is the usual reason a gearbox drawing and a replacement gear do not agree.

## 2. Tooth loads

Torque at a gear converts to tangential force at the reference circle:

```text
F_t = 2000 · T / d      [N]   with T in N·m and d in mm
```

| Component | Spur | Helical |
|---|---|---|
| Tangential `F_t` | `2000 T / d` | `2000 T / d` |
| Radial `F_r` | `F_t · tan α` | `F_t · tan α / cos β` |
| Axial `F_a` | 0 | `F_t · tan β` |

For the helical pair above with `T` = 50 N·m on the pinion:

```text
F_t = 2000 · 50 / 41.41 = 2,415 N
F_r = 2,415 · tan 20° / cos 15° = 910 N
F_a = 2,415 · tan 15° = 647 N
```

The axial force has to go somewhere: a helical pinion loads its bearings in thrust, and the housing or bearing arrangement must take it. A spur gear avoids that at the cost of smoother, quieter running.

Pitch-line velocity, useful for lubrication and for the dynamic factor:

```text
v = π · d · n / 60,000   [m/s]   with d in mm and n in rpm
```

## 3. Strength screen

Bending and contact stress are checked with the ISO 6336 method, whose factors are defined by the standard and by the application. The structure is:

```text
σ_F = F_t / (b · m_n) · Y_F · Y_S · Y_β · K_A · K_V · K_Fβ
σ_H = Z_H · Z_E · Z_ε · sqrt( F_t / (b · d1) · (u + 1) / u ) · sqrt( K_A · K_V · K_Hβ )
```

where `b` is face width, `u = z2 / z1`, `Y_F` and `Y_S` are form and stress-correction factors, `Z_H`, `Z_E`, `Z_ε` are zone, elasticity and contact-ratio factors, and `K_A`, `K_V`, `K_β` are application, dynamic and face-load distribution factors.

The factors are not constants and are not reproduced here: `Y_F` depends on tooth count and profile shift, `Z_E` on the material pair, `K_V` on accuracy grade and pitch-line velocity. Take them from ISO 6336 or from the calculator, and state the standard edition used. A single assumed factor is the most common way a hand check ends up 30 % away from the real stress.

Preliminary sizing still works with a simple rule: choose the module so that `b · m_n` gives a bending stress below the allowable for the material and heat treatment, then verify contact stress. Through-hardened gears are usually limited by contact (pitting); case-hardened gears by bending at the root.

## 4. Universal joints

A single Cardan joint does not transmit constant velocity. With joint angle `β` and input rotation `θ`:

```text
ω2 / ω1 = cos β / (1 − sin² β · cos² θ)
```

The ratio varies twice per input revolution between:

```text
maximum = 1 / cos β        minimum = cos β
```

At `β` = 30° the ratio swings between 1.155 and 0.866, a fluctuation of `tan β · sin β` = 28.9 % of the mean speed. That fluctuation is what a double joint with equal, in-phase angles cancels; a single joint should be kept to a small angle or isolated from speed-sensitive loads.

Practical limits: check the allowable angle and the allowable speed together, because the bearing load inside the joint rises with both. A joint run continuously near its maximum angle at high speed is a wear problem, not a torque problem.

## 5. Online calculators

- Spur and helical gear geometry: https://mechwiki.com/en/calc/gear-geometry
- Spur and helical gear strength: https://mechwiki.com/en/calc/gear-strength
- Universal joint speed variation: https://mechwiki.com/en/calc/universal-joint

The strength calculator shows the individual factors it applies, so the result can be compared with a hand ISO 6336 check line by line.
