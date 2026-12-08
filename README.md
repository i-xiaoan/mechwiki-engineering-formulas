# MechWiki Engineering Formulas

Short, transparent formula sheets for the sizing checks that come up most often in machine design. Each sheet gives the formula, the variables and units, one worked example, and the assumptions the number depends on. Every sheet ends with a link to the free online calculator that applies the same formula and prints the intermediate values, so a result can be checked by hand.

This is a screening reference, not a design standard. Confirm load ratings, safety factors, tolerances and mounting rules against the selected manufacturer's catalogue and the applicable standard before release.

## Contents

| Sheet | Covers | Online calculator |
|---|---|---|
| [Pneumatic cylinders](formulas/01-pneumatics-cylinder-force-and-air.md) | Cylinder force, bore sizing, free-air consumption | [Cylinder bore and force](https://mechwiki.com/en/calc/cylinder-bore) · [Air consumption](https://mechwiki.com/en/calc/cylinder-air-consumption) |
| [Bearings and linear motion](formulas/02-bearings-and-linear-motion.md) | Bearing L10 life, guide life, ball-screw critical speed and buckling | [Bearing L10 life](https://mechwiki.com/en/calc/bearing-life) |
| [Gears and transmission](formulas/03-gears-and-transmission.md) | Spur/helical geometry, tooth loads, strength screen, universal joints | [Gear geometry](https://mechwiki.com/en/calc/gear-geometry) · [Gear strength](https://mechwiki.com/en/calc/gear-strength) · [U-joint speed](https://mechwiki.com/en/calc/universal-joint) |
| [Limits, fits and fasteners](formulas/04-limits-fits-and-fasteners.md) | ISO 286 clearances, hole/shaft basis, metric tap drills | [Limits and fits](https://mechwiki.com/en/calc/fit-tolerance) · [Tap drill sizes](https://mechwiki.com/en/calc/tap-drill) |
| [Brakes and stopping](formulas/05-brakes-stopping-torque.md) | Braking torque, stopping time, friction energy | [Brake sizing](https://mechwiki.com/en/calc/brake-selection) |

## Free online calculators

The calculator library is free, with no login, paywall or email gate: **https://mechwiki.com/en/calc**

Nine calculators are currently available with reviewed English copy:

1. [Pneumatic Cylinder Force and Bore Calculator](https://mechwiki.com/en/calc/cylinder-bore)
2. [Compressed Air Consumption Calculator](https://mechwiki.com/en/calc/cylinder-air-consumption)
3. [Bearing Life Calculator (L10 and L10h)](https://mechwiki.com/en/calc/bearing-life)
4. [Limits and Fits Calculator](https://mechwiki.com/en/calc/fit-tolerance)
5. [Spur and Helical Gear Geometry Calculator](https://mechwiki.com/en/calc/gear-geometry)
6. [Spur and Helical Gear Strength Calculator](https://mechwiki.com/en/calc/gear-strength)
7. [Metric Tap Drill and Bolt Clearance Sizes](https://mechwiki.com/en/calc/tap-drill)
8. [Universal Joint Speed Variation Calculator](https://mechwiki.com/en/calc/universal-joint)
9. [Mechanical Brake Torque and Stopping Calculator](https://mechwiki.com/en/calc/brake-selection)

The same site also carries illustrated pages for standard components, for example the [deep groove ball bearing](https://mechwiki.com/en/components/parts/deep-groove-ball-bearing) entry. Pages that exist only in Chinese are linked from the sheets and marked `[Chinese]`.

## Conventions used in these sheets

- Pressure in MPa (gauge unless stated), which equals N/mm²; force in N; length in mm; torque in N·m; rotational speed in rpm unless stated otherwise.
- `η` is an allowable load factor (friction and load ratio combined), not a thermodynamic efficiency.
- Material values, where used, are the defaults stated in the sheet; change them if your application differs.
- Results are first-pass sizing values. Duty cycle, shock, lubrication, alignment and installation practice are not in a two-line formula; they are in the catalogue.

## Contributing

Corrections with a source are welcome: a standard clause, a catalogue page, or a worked example that reproduces the number. Open an issue with the formula, the sheet, and the evidence. Please do not add a formula without units and an assumption note.

## License

MIT. See [LICENSE](LICENSE). You may copy, adapt and redistribute these sheets, including commercially, provided the copyright notice is retained.

## Disclaimer

These formulas are provided for preliminary engineering estimates. They are not a substitute for a manufacturer catalogue, a certified design check, or a compliance statement. Verify every result against the selected supplier's data and your own engineering review.
