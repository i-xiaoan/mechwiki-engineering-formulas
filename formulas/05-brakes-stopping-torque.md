# Mechanical Brakes: Torque, Stopping Time and Energy

A brake is selected on three numbers, not one: the torque needed to stop the load in the time allowed, the energy it must absorb per stop, and the power it must dissipate per hour. A brake that passes the torque check and fails the energy check overheats, fades and glazes its friction surface.

## 1. Stopping torque

For a rotating system braked from `ω1` to `ω2` in time `t`:

```text
α = (ω1 − ω2) / t
T_brake = I · α + T_load
```

| Symbol | Meaning | Unit |
|---|---|---|
| `T_brake` | torque the brake must produce | N·m |
| `I` | total inertia reflected to the brake shaft | kg·m² |
| `ω1`, `ω2` | initial and final angular velocity | rad/s |
| `α` | angular deceleration | rad/s² |
| `t` | stopping time | s |
| `T_load` | load torque acting in the direction of motion | N·m |

`T_load` is positive when it drives the motion (a falling load, a spring, an unwinding web) and negative when it resists. Getting that sign wrong is the most common error in a brake calculation, and it errs on the unsafe side.

For a load driven through a gearbox, reflect its inertia to the motor or brake shaft:

```text
I_eq = I_motor + I_load / i²
```

with `i` the gear ratio. Load inertia falls with the square of the ratio, which is why a gearbox reduces the brake duty so sharply.

Speed conversion, if the data sheet is in rpm:

```text
ω = 2π n / 60   [rad/s]
```

### Worked example

`I` = 0.05 kg·m², `ω1` = 100 rad/s (955 rpm), stop to rest, `t` = 0.5 s, load torque 2 N·m resisting:

```text
α = (100 − 0) / 0.5 = 200 rad/s²
T_brake = 0.05 · 200 + 2 = 12 N·m
```

Select a brake whose dynamic torque rating exceeds 12 N·m with the margin your safety standard requires, then check energy below before confirming the size.

## 2. Stopping travel and friction energy

```text
θ = (ω1 + ω2) · t / 2
E = ½ · I · (ω1² − ω2²) + T_load · θ
```

| Symbol | Meaning | Unit |
|---|---|---|
| `θ` | angle travelled while stopping | rad |
| `E` | energy absorbed per stop | J |

For the example above:

```text
θ = (100 + 0) · 0.5 / 2 = 25 rad  (≈ 4.0 revolutions)
E = ½ · 0.05 · 100² + 2 · 25 = 250 + 50 = 300 J
```

300 J per stop is small, but the rate is what heats the brake. At one stop every 10 s the average dissipation is 30 W; at one stop every second it is 300 W, which is a different brake class. Always compare against the manufacturer's energy-per-hour curve, not a single-stop figure.

Peak mechanical power at the start of the stop:

```text
P_peak = T_brake · ω1 = 12 · 100 = 1,200 W
```

That number matters for the shaft, the key and the reaction bracket, not only for the friction pair.

## 3. Assumptions and limits

- The deceleration is constant, which is true only if the brake torque is constant. Friction brakes vary with speed, temperature and bedding-in.
- Air and oil drag, bearing friction and seal drag are ignored. At high speed they can be a significant part of `T_load`.
- The brake is assumed to carry the whole duty. A motor brake used as a dynamic brake, or a brake combined with regenerative braking, splits the energy and needs the drive supplier's data.
- Holding brakes are not duty brakes. A static holding brake is rated to hold a load, not to stop it repeatedly; using one as a dynamic brake is a common cause of failure.
- Vertical or gravity-loaded axes need a holding-torque margin defined by the applicable machinery safety standard. Confirm the required factor for the machine category; do not take it from this sheet.
- Friction energy wears the lining. Check the manufacturer's wear-per-megajoule figure when the stop count is high.

## 4. Online calculator

- Mechanical brake torque and stopping calculator: https://mechwiki.com/en/calc/brake-selection

The calculator reports torque, stopping angle, energy per stop and average power for the cycle time entered, so the thermal check and the torque check can be done together.
