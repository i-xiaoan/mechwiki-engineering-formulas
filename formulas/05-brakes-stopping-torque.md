# Mechanical Brakes: Torque, Stopping Time and Energy

A brake is selected on three numbers, not one: the torque needed to stop the load in the time allowed, the energy it must absorb per stop, and the average power it must dissipate at the expected stop rate. A brake that passes the torque check and fails the energy check overheats, fades and glazes its friction surface.

## 1. Stopping torque

Take the direction of motion as positive. Assume no reversal, constant load torque and constant brake torque while reducing speed from `ω1` to `ω2` in time `t`.

```text
α = (ω1 − ω2) / t
T_brake = I · α + T_load
```

| Symbol | Meaning | Unit |
|---|---|---|
| `T_brake` | magnitude of the brake torque acting against the motion | N·m |
| `I` | total inertia reflected to the brake shaft | kg·m² |
| `ω1`, `ω2` | initial and final angular speed along the direction of motion | rad/s |
| `α` | magnitude of angular deceleration | rad/s² |
| `t` | stopping time | s |
| `T_load` | signed load torque reflected to the brake shaft | N·m |

An aiding or overhauling load (for example, gravity on a falling load) has `T_load > 0`. An opposing or resistive load has `T_load < 0`. The torque balance is `T_load − T_brake = −I · α`. If the result for `T_brake` is zero or negative, the opposing load alone meets or exceeds the specified deceleration. See [KEB brake sizing guidance](https://www.keb-automation.com/en-uk/technology/brakes-clutches/topics/dimensioning-and-calculations-of-brakes).

For a load driven through a gearbox, reflect its inertia to the motor or brake shaft:

```text
I_eq = I_motor + I_load / i²
```

Here `i = ω_brake / ω_load` is the speed ratio. The reflected inertia follows from equating the load's kinetic energy on the two shafts: `½ I_load · ω_load² = ½ (I_load / i²) · ω_brake²`.

Speed conversion, if the data sheet is in rpm:

```text
ω = 2π n / 60   [rad/s]
```

### Worked example

`I` = 0.05 kg·m², `ω1` = 100 rad/s (955 rpm), stop to rest, `t` = 0.5 s, an aiding (overhauling) load torque of `+2 N·m` in the direction of motion:

```text
α = (100 − 0) / 0.5 = 200 rad/s²
T_brake = 0.05 · 200 + (+2) = 12 N·m
```

With the same inertia, speeds and stop time, an opposing (resistive) load has `T_load = −2 N·m`. The brake then supplies `0.05 · 200 − 2 = 8 N·m`.

For the aiding case, select a brake whose dynamic torque rating exceeds 12 N·m with the margin your safety standard requires, then check energy below before confirming the size.

## 2. Stopping travel and friction energy

```text
θ = (ω1 + ω2) · t / 2
E = ½ · I · (ω1² − ω2²) + T_load · θ
```

| Symbol | Meaning | Unit |
|---|---|---|
| `θ` | angle travelled while stopping | rad |
| `E` | energy absorbed per stop | J |

With constant deceleration, the average angular speed times `t` gives `θ`. The brake absorbs the drop in rotational kinetic energy plus the signed work of the load. Equivalently, `E = T_brake · θ` while the brake torque is constant.

For the aiding load:

```text
θ = (100 + 0) · 0.5 / 2 = 25 rad  (≈ 4.0 revolutions)
E = ½ · 0.05 · 100² + 2 · 25 = 250 + 50 = 300 J
```

For the opposing load, `θ` is still 25 rad and the load absorbs 50 J. The brake absorbs `250 − 2 · 25 = 200 J` per stop, which also equals `8 · 25`.

Average friction power is energy per stop divided by the time between stops. For the aiding load, one stop every 10 s gives 30 W and one stop every second gives 300 W. Check both the manufacturer's single-stop energy limit and its permissible stopping rate.

Peak mechanical power for the aiding load occurs at the start of the stop:

```text
P_peak = T_brake · ω1 = 12 · 100 = 1,200 W
```

That number matters for the shaft, the key and the reaction bracket, not only for the friction pair.

## 3. Assumptions and limits

- Constant deceleration requires constant net torque. Friction brake torque can vary with speed, temperature and bedding-in.
- Air and oil drag, bearing friction and seal drag are ignored. At high speed they can be a significant part of `T_load`.
- The brake is assumed to carry the whole duty. A motor brake used as a dynamic brake, or a brake combined with regenerative braking, splits the energy and needs the drive supplier's data.
- Holding brakes are not duty brakes. A static holding brake is rated to hold a load, not to stop it repeatedly; using one as a dynamic brake is a common cause of failure.
- Vertical or gravity-loaded axes need a holding-torque margin defined by the applicable machinery safety standard. Confirm the required factor for the machine category; do not take it from this sheet.
- Friction energy wears the lining. Check the manufacturer's wear-per-megajoule figure when the stop count is high.

## 4. Online calculator

- Mechanical brake torque and stopping calculator: https://mechwiki.com/en/calc/brake-selection

The calculator reports torque, stopping angle, energy per stop and average power at the entered stop rate. Its load torque input accepts constant aiding torque only.
