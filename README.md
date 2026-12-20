# MechWiki Engineering Formulas

Short, transparent formula sheets for the sizing checks that come up most often in machine design. Each sheet gives the formula, the variables and units, one worked example, and the assumptions the number depends on. Each sheet links to related free online calculators. Compare the calculator's inputs and assumptions with the worked example when checking a result.

This is a screening reference, not a design standard. Confirm load ratings, safety factors, tolerances and mounting rules against the selected manufacturer's catalogue and the applicable standard before release.

## Contents

| Sheet | Covers | Online calculators |
|---|---|---|
| [Pneumatic cylinders](formulas/01-pneumatics-cylinder-force-and-air.md) | Cylinder force, bore sizing, free-air consumption | [Cylinder bore and force](https://mechwiki.com/en/calc/cylinder-bore) · [Air consumption](https://mechwiki.com/en/calc/cylinder-air-consumption) |
| [Bearings and linear motion](formulas/02-bearings-and-linear-motion.md) | Bearing L10 life, guide life, ball-screw critical speed and buckling | [Bearing L10 life](https://mechwiki.com/en/calc/bearing-life) · [Linear guide life](https://mechwiki.com/en/calc/linear-guide-life) · [Ball-screw check](https://mechwiki.com/en/calc/ball-screw-check) |
| [Gears and transmission](formulas/03-gears-and-transmission.md) | Spur/helical geometry, tooth loads, strength screen, universal joints | [Gear geometry](https://mechwiki.com/en/calc/gear-geometry) · [Gear strength](https://mechwiki.com/en/calc/gear-strength) · [U-joint speed](https://mechwiki.com/en/calc/universal-joint) |
| [Limits, fits and fasteners](formulas/04-limits-fits-and-fasteners.md) | ISO 286 clearances, hole/shaft basis, interference fits, metric tap drills | [Limits and fits](https://mechwiki.com/en/calc/fit-tolerance) · [Interference fit](https://mechwiki.com/en/calc/interference-fit) · [Tap drill sizes](https://mechwiki.com/en/calc/tap-drill) |
| [Brakes and stopping](formulas/05-brakes-stopping-torque.md) | Braking torque, stopping time, friction energy | [Brake sizing](https://mechwiki.com/en/calc/brake-selection) |

## Free online calculators (v207 English library)

The full calculator library is free, with no login, paywall, or email gate: **https://mechwiki.com/en/calc**

As of MechWiki **v207**, the English site provides **73 engineering calculators** across 16 design categories, an **interactive wire-duct and cable-carrier fill tool**, and **457 illustrated standard-component reference pages** (for example, [deep groove ball bearing](https://mechwiki.com/en/components/parts/deep-groove-ball-bearing) and the [components index](https://mechwiki.com/en/components)).

### Selected English calculators & tools

- **Fits, tolerances & joints**:
  - [ISO 286 Limits and Fits Calculator](https://mechwiki.com/en/calc/fit-tolerance) (forward lookup and reverse target-fit search, 1–500 mm)
  - [Interference Fit Pressure, Torque & Press-Force Calculator](https://mechwiki.com/en/calc/interference-fit) (Lamé thick-walled cylinder + DIN 7190 roughness flattening)
  - [Dimension Chain Stack-Up Calculator](https://mechwiki.com/en/calc/dimension-chain)
  - [Metric Tap Drill and Bolt Clearance Sizes](https://mechwiki.com/en/calc/tap-drill)
  - [Bolt Preload & Tightening Torque Calculator](https://mechwiki.com/en/calc/bolt-preload-torque)
  - [Flat Key Strength](https://mechwiki.com/en/calc/flat-key-strength) · [Keyless Locking Assembly Check](https://mechwiki.com/en/calc/keyless-lock-check) · [Dowel Pin Locating](https://mechwiki.com/en/calc/dowel-pin-locating)
- **Wire routing & cable carriers**:
  - [Wire Duct, Conduit & Cable Carrier Fill Tool](https://mechwiki.com/en/tools/wiring) (compartment fill %, per-cable/tube clearance checks, and bend-radius verification)
  - [Cable Carrier Sizing Calculator](https://mechwiki.com/en/calc/cable-carrier)
- **Bearings, linear motion & servo sizing**:
  - [Bearing Life Calculator (L10 and L10h)](https://mechwiki.com/en/calc/bearing-life) · [Bearing Mounting & Operating Clearance](https://mechwiki.com/en/calc/bearing-clearance)
  - [Linear Guide Rating Life Calculator](https://mechwiki.com/en/calc/linear-guide-life)
  - [Ball Screw Critical Speed & Buckling Check](https://mechwiki.com/en/calc/ball-screw-check) · [Ball Screw Servo Motor Sizing](https://mechwiki.com/en/calc/ball-screw-servo)
  - [Belt Module Servo Sizing](https://mechwiki.com/en/calc/belt-module-servo) · [Reducer Selection](https://mechwiki.com/en/calc/reducer-selection)
- **Pneumatics, vacuum & hydraulics**:
  - [Pneumatic Cylinder Force and Bore Calculator](https://mechwiki.com/en/calc/cylinder-bore) · [Compressed Air Consumption Calculator](https://mechwiki.com/en/calc/cylinder-air-consumption)
  - [Vacuum Cup Sizing](https://mechwiki.com/en/calc/vacuum-cup) · [Shock Absorber Sizing](https://mechwiki.com/en/calc/shock-absorber)
  - [Hydraulic Cylinder Sizing](https://mechwiki.com/en/calc/hydraulic-cylinder) · [O-Ring Gland Design](https://mechwiki.com/en/calc/o-ring-gland)
- **Gears, drives & brakes**:
  - [Spur and Helical Gear Geometry](https://mechwiki.com/en/calc/gear-geometry) · [Gear Strength](https://mechwiki.com/en/calc/gear-strength) · [Worm Gear Geometry](https://mechwiki.com/en/calc/worm-gear-geometry) · [Bevel Gear Geometry](https://mechwiki.com/en/calc/bevel-gear-geometry)
  - [Timing Belt Length](https://mechwiki.com/en/calc/timing-belt-length) · [Universal Joint Speed Variation](https://mechwiki.com/en/calc/universal-joint) · [Mechanical Brake Torque and Stopping](https://mechwiki.com/en/calc/brake-selection)
- **Structure, springs & quality**:
  - [Shaft Diameter](https://mechwiki.com/en/calc/shaft-diameter) · [Beam Deflection](https://mechwiki.com/en/calc/beam-deflection) · [Column Buckling](https://mechwiki.com/en/calc/column-buckling) · [Compression Spring](https://mechwiki.com/en/calc/compression-spring)
  - [Cpk / Ppk Process Capability](https://mechwiki.com/en/calc/cpk-ppk) · [Gage R&R](https://mechwiki.com/en/calc/gage-rr) · [OEE Utilization](https://mechwiki.com/en/calc/oee-utilization)

Browse all 73 calculators by engineering task at **[mechwiki.com/en/calc](https://mechwiki.com/en/calc)**.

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
