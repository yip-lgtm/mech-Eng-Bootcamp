# 2-Finger Pneumatic Soft Gripper — Build

**Bootcamp:** Week 3, Soft Robotics, in the 24-Week Weekend Bootcamp  
**Engineer:** KANG YIP SZE 施耿業  
**Project status:** Planning; no physical test result is recorded in this directory  
**Build allowance:** 14–20 hands-on hours over two weekends; print and cure time may run unattended  
**Planning estimate:** HK$1,535, within the HK$1,685 planning cap; confirm actual cost from receipts in the build log.

本頁是實體建置專案的入口與操作索引，不是單一課程講義。目標是製作一對氣動彎曲矽膠手指，先獨立測試，再評估與現有 3R 手臂整合。這是教學原型，不是經認證的工業或醫療安全裝置。

## Build files

- [Week 3 Soft Robotics study page](../../Week_3_Soft_Robotics/README.md) — curriculum context and learning resources.
- [Build plan](docs/BUILD_PLAN.md) — design boundaries, staged build sequence, safety, acceptance criteria, calculations and budget.
- [Mold generator](mold/generate_gripper_mold.py) — current parametric mold source; inspect its dimensions before printing.
- [Arduino controller](firmware/soft_gripper_control.ino) — prototype firmware; check pin assignments and circuit compatibility before uploading.
- [Hybrid arm controller](firmware/hybrid_arm_gripper.ino) — integration firmware.
- [Test procedure](tests/TEST_PROCEDURE.md) — existing test checklist. Use the conservative pressure and calibration limits in the Build Plan; do not treat old example targets in the checklist as validated operating limits.
- [Hong Kong sourcing notes](docs/HK_SOURCING.md) — local sourcing information.

The directory currently contains `mold/`, `firmware/`, `docs/`, and `tests/`. Create `electronics/` and `photos/` only when the corresponding wiring evidence or build records are ready. Record completed work rather than marking planned acceptance tests as passed.

## Quick start

1. Read the [Build Plan](docs/BUILD_PLAN.md) and the current Ecoflex 00-30 technical bulletin and safety data sheet.
2. Inspect `mold/generate_gripper_mold.py`; verify dimensions, channel continuity, port fit and printable wall thickness. Generate and inspect an STL before casting.
3. Measure silicone Parts A and B at a 1:1 ratio by mass or volume. Mix thoroughly, pour, and allow the specified room-temperature cure before demolding. Smooth-On specifies mixing for 3 minutes and a 4-hour cure at 23°C for Ecoflex 00-30.[1]
4. Inspect the cast fingers and strain-limiting bond. Connect only pressure-rated tubing, fittings, regulator, gauge and relief hardware.
5. Bench-test one finger at a time using the lowest useful pressure. Increase in 5 kPa increments only while the part and every pneumatic component remain within their verified ratings. Stop at leaks, abnormal bulging or bond separation.
6. Verify the electrical driver, sensor readings, vent path and hardware emergency stop with the air supply off. Integrate the arm only after separate low-risk tests pass.
7. Log dimensions, material batch, pressure, bend response, force calibration, cycle results, defects and actual costs. Attempt the optional egg demonstration only after a soft-object grasp test passes.

## Design basis

A pneumatic network bends when pressurized chambers expand differentially against a less extensible side or layer. The bend depends on chamber and wall geometry, material response, bonding and pressure; a pressure or force figure from another actuator cannot be transferred directly to this prototype.[2] Molding and bonding are established soft-robot fabrication routes, while realized behavior remains sensitive to the selected geometry and process.[3] The build therefore treats CAD dimensions as iteration parameters and measures its own pressure-to-bend and pressure-to-force behavior.

For a first-order fixed-volume estimate, the ideal-gas relation gives:

\[
\Delta n = \frac{V\,\Delta P}{R T}
\]

Here, \(V\) is chamber volume, \(\Delta P\) is the pressure rise, \(T\) is absolute temperature, and \(R=8.314462618\;\mathrm{J\,mol^{-1}\,K^{-1}}\). For a nominal 10 mL chamber at 293.15 K and a 20 kPa pressure rise, this estimate is 0.082 mmol of added air. The silicone chamber expands in use, so this is a sizing approximation—not a pump-flow, force, burst-pressure or safety calculation.

Ecoflex 00-30 is a two-part platinum-cure silicone. Manufacturer instructions specify 1A:1B by weight or volume, ventilation, eye protection and vinyl gloves; latex can inhibit cure.[1] Follow the current product bulletin and SDS for the actual batch and conditions.

## Build and evidence gates

```mermaid
flowchart LR
    A[Check interfaces and component ratings] --> B[Inspect mold CAD and print]
    B --> C[Mix and cast silicone]
    C --> D[Room-temperature cure]
    D --> E{Inspect: cured, bonded, undamaged?}
    E -- No --> X[Reject part; record defect]
    E -- Yes --> F[Low-pressure leak and bend test]
    F --> G{Within all verified ratings?}
    G -- No --> X
    G -- Yes --> H[Bench-test sensors, drivers and vent]
    H --> I[Verify hardware emergency stop]
    I --> J[Slow soft-object grasp trials]
    J --> K[Archive measurements and actual cost]
```

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> APPROACH: valid start and safety checks
    APPROACH --> CONTACT: measured contact threshold
    CONTACT --> GRIP: valid grip request
    GRIP --> HOLD: measured pressure in tested band
    HOLD --> RELEASE: release request
    RELEASE --> IDLE: vent confirmed
    APPROACH --> FAULT: timeout or invalid sensor
    CONTACT --> FAULT: overpressure or emergency stop
    GRIP --> FAULT: fault or timeout
    HOLD --> FAULT: sensor fault or emergency stop
    FAULT --> IDLE: safe condition checked and deliberate reset
```

The state diagram describes the intended commissioning logic, not proof that every transition is implemented in the checked-in sketches. The standalone sketch currently defines six states (`APPROACH`, `SOFT_CONTACT`, `GRIP`, `HOLD`, `LIFT`, `RELEASE`) and uses a nominal 60 kPa software target. That constant is not an approved pressure limit. Its emergency-stop routine de-energizes outputs in software; verify an independent hardware stop and a safe physical vent arrangement before applying pressure.

## Acceptance evidence

The project is ready to report as complete only when the corresponding records are saved under this build directory:

- Both fingers complete 20 low-pressure inflate/vent cycles without visible leakage, delamination or permanent deformation.
- Pressure readings are compared with a calibrated gauge and reported with instrument accuracy or calibration uncertainty.
- Each finger bends toward its strain-limiting side and returns when vented. Record bend angle or tip displacement against measured pressure.
- Force is measured on this gripper with a calibrated force gauge or load cell. Record the fixture, contact point, pressure and repeated readings. An uncalibrated FSR is not a force measurement in newtons.
- The arm performs a slow approach, grasp, hold and release only after the hardware stop and vent behavior pass separate checks.
- Five consecutive soft-object pick-and-place trials succeed without damage. An egg is an optional qualitative demonstration, not a force calibration standard.

Use [the test procedure](tests/TEST_PROCEDURE.md) to structure records, but replace assumptions with observations. Preserve failed trials and note the object, pressure, hold duration and outcome.

## Useful checks before each session

- Confirm the weakest pneumatic component's working-pressure rating; use a regulator and a suitable relief device. Never infer a safe limit from a published actuator result.
- Depressurize before disconnecting tubing. Keep face and hands away from pressurized parts during initial tests.
- Do not connect valve coils directly to Arduino I/O pins. Use a correctly rated driver, flyback protection and fused supply as detailed in the [Build Plan](docs/BUILD_PLAN.md).
- Keep actuator venting and arm motion in a defined safe state on stop or fault. A software state or LED alone is not an emergency stop.
- Keep cost and schedule figures as estimates until receipts and time logs are entered.

## References

[1]: https://www.smooth-on.com/products/ecoflex-00-30/ "Ecoflex 00-30 product information and instructions"
[2]: https://dash.harvard.edu/entities/publication/73120379-1102-6bd4-e053-0100007fdf3b "Mosadegh et al. 2014, Pneumatic Networks for Soft Robotics That Actuate Rapidly"
[3]: https://pmc.ncbi.nlm.nih.gov/articles/PMC7805834/ "Schmitt et al. 2018, Soft Robots Manufacturing: A Review"
