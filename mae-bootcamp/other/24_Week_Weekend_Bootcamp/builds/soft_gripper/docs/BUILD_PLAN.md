# 🛠️ BUILD PLAN: 2-Finger Pneumatic Soft Gripper

> **Project:** Week 3 Soft Robotics Deliverable, 24-Week Weekend Bootcamp  
> **Engineer:** KANG YIP SZE 施耿業  
> **Target:** Build and characterize a two-finger pneumatic gripper for the existing 3R arm  
> **Planning allowance:** 14–20 hands-on hours over two weekends; cure and print time may run unattended  
> **Planning budget:** HK$1,685 maximum; replace estimates with receipts in the BOM

## Build outcome and boundaries

The deliverable is a molded pair of bending silicone actuators, a guarded pneumatic circuit, a low-voltage controller, a documented arm mount, and repeatable test records. The arm and gripper are tested separately before integration. This is a laboratory prototype, not a certified medical or industrial safety device.

The actuator geometry is a first prototype, not a validated pressure-rated design. The allowable pressure is the lowest rated limit among actuator, tubing, fittings, valves, sensor, and regulator. Obtain those ratings before connecting compressed air. Start each actuator characterization at 5 kPa gauge and increase in 5 kPa steps only while inspection and the rated hardware limits permit. Do not assume that a published actuator pressure or an unrelated gripper's force applies to this build. PneuNets bend because chamber geometry and a relatively inextensible layer create differential strain; geometry, wall thickness, material and applied pressure all affect motion (Mosadegh et al., 2014; Soft Robotics Toolkit).[1] [2]

### Acceptance criteria

1. Two fingers inflate and vent repeatedly without visible leakage, delamination, or permanent deformation during 20 low-pressure cycles.
2. A calibrated pressure gauge and sensor agree within the instrument's stated accuracy or the documented calibration uncertainty.
3. Each finger bends toward its strain-limiting side when pressurized and returns when vented.
4. The 3R arm completes a slow approach, grasp, hold and release sequence with an emergency-stop test passed before unattended operation.
5. A soft test object remains undamaged in five consecutive pick-and-place trials. Record object, pressure, duration and outcome; an egg is optional and is not a force-calibration standard.
6. CAD/STL, wiring diagram, firmware, BOM, test log, photographs and portfolio summary are saved under the repository structure below. Do not claim a test passed until its record exists.

## Before building

### Skills, tools and safety

Have access to basic CAD and 3D printing, soldering, Arduino C++, silicone casting and supervised compressed-air use. Required tools: calipers, printer, soldering iron, wire cutters, multimeter, scale or graduated mixing cups, mixing sticks, nitrile-free vinyl gloves, safety glasses, ventilation, pressure gauge, regulator, and a rated relief/venting arrangement. A vacuum chamber is optional. Use the current Ecoflex technical bulletin and SDS; the bulletin specifies 1A:1B by weight or volume, a 45-minute pot life and a 4-hour room-temperature cure for Ecoflex 00-30 at 23°C. It calls for ventilation and eye/skin protection, and says latex can inhibit cure.[3] Cure at or above 18°C and leave in the mold for the specified cure period; do not use the former 1-hour-at-60°C shortcut.

Secure the workpiece and keep hands and face away from pressurized components. Never exceed the rating of any component. Depressurize before disconnecting tubing. For the first tests, use a hand syringe or a regulated low-pressure source and a physical gauge. Mount the emergency stop so a person can reach it without reaching over the moving arm. It must remove actuator energy and place valves in the chosen safe vent state; software alone is not an emergency stop.

Do not drive solenoid coils from Arduino I/O pins. Use a logic-level MOSFET driver sized for coil current and voltage, with a correctly oriented flyback diode across each DC coil, a fuse on the valve supply, common signal/power reference where the driver requires it, and separate power paths for servos and valves. Check the exact valve and board documentation before wiring. The Uno R3 is based on the ATmega328P and offers 14 digital I/O and six analog inputs; those logic pins are control signals, not valve power outputs.[4]

## Design choice: simple chambers or fast PneuNets

A basic PneuNet mold is easier to fabricate and inspect, which suits this first student build. A fast PneuNet geometry can reduce inflated volume and improve actuation speed, but requires tighter control of chamber-wall geometry and fabrication quality. Mosadegh et al. (2014) measured a fast design that bent at 345 kPa in 50 ms; that result is a literature example, not a pressure target or safe limit for this gripper.[1] This plan therefore prioritizes a printable, low-pressure prototype and measured response over copying a research actuator's speed. If later tests show the simple design is too slow, change the mold geometry and retest rather than raising pressure beyond the component limit.

## Two-weekend sequence

### Weekend 1 — design, print and cast (7–10 hours plus cure)

**1. Define interfaces (45 min).** Measure the 3R arm tool flange, available clearance, object size range and tubing path. Choose an initial finger length that fits the arm; record actual CAD dimensions rather than treating the nominal sketch below as a validated design. Set a pressure ceiling from component ratings and regulator availability.

**2. CAD and print the mold (2–4 hours active; print time varies).** Model a two-part mold for two separate fingers. Begin with three connected chambers per finger and a 60 mm active length as a baseline to iterate. Include a continuous air gallery, inlet barb interface, registration features, wall thickness that the printer can reproduce, and a flat bond surface for the strain-limiting layer. Avoid trapped undercuts or add split lines that permit demolding. Print a small fit coupon first if the printer/material combination is unfamiliar. Label the revision and retain the source CAD.

The original 80 × 30 × 15 mm envelope and 4 mm chamber/8 mm pitch are only starting hypotheses. Check the drawing for actual wall thickness, chamber height, print resolution and port geometry before exporting STL. Thin walls increase compliance but also increase tear and burst risk. PneuNets literature reports geometry-dependent motion and force; it does not justify transferring a pressure limit to this part.[1]

**3. Prepare the silicone (30–60 min active).** Read the batch's current technical bulletin and SDS. Clean and dry the mold, and perform a small compatibility coupon if the printed surface or release coating is uncertain. Measure equal parts A and B by mass or volume. Mix for 3 minutes, scraping the cup sides and bottom. Vacuum-degas if available and if the cup has enough expansion headroom. Pour steadily from the lowest point. Use a compatible, thin flexible fabric or film as the strain-limiting layer, positioned flat and bonded continuously; document its material and thickness. Ecoflex guidance gives a 4-hour cure for 00-30 at 23°C; keep the specimen in the mold for that duration before demolding.[3]

**4. Inspect and leak-check (1–2 hours).** Photograph both sides. Reject sharp tears, blocked channels, uncured/tacky zones and visible delamination. Connect a hand syringe and gauge. Raise pressure in 5 kPa increments, pausing at each step. Stop at any leak, abnormal bulge, layer separation or the weakest component's rating. Record pressure, time and ambient temperature. Do not use the original 60 kPa test value unless every component and the actuator have independently established safe ratings.

### Weekend 2 — pneumatics, electronics and integration (7–10 hours)

**5. Assemble the pneumatic circuit (1–2 hours).** Use one controllable inflate/vent path per finger. A 3/2 valve per finger provides supply, actuator and exhaust ports; select a normally-venting configuration if that is the intended power-off state. Add a regulator, gauge and suitable relief device upstream. Label the two actuator lines. Test for leaks with soapy water at low pressure, then rinse and dry the exterior if needed. Do not trap pressure when the emergency stop is pressed.

**6. Wire and bench-test the controller (2–3 hours).** Use two low-side MOSFET channels for two DC valve coils, two flyback diodes, fuse, pressure sensor, optional finger force sensors, status LEDs and a hardware emergency stop. Verify sensor supply voltage and output range against the exact datasheet before connection. A resistive FSR is qualitative unless calibrated with a fixture and load cell; do not label its raw ADC reading as newtons. Use a separate servo supply sized for the arm and join grounds only as required by the driver circuit. Test outputs with valve coils disconnected first. The controller should default to valves de-energized and commands rejected when sensor readings are invalid.

**7. Integrate and commission (2–4 hours).** Attach the printed mount and check that tubing cannot snag through the arm's full range. Start with the arm stationary and one actuator at a time. Confirm inflate, hold, vent and emergency-stop behavior. Then jog the arm at low speed with a non-fragile test object. Add egg handling only after the lower-risk trials pass. A pressure-to-force calibration must come from measured force data on this exact gripper; force depends on contact area, curvature, object compliance and finger configuration.

## Control sequence and safe states

Use explicit states: `IDLE`, `APPROACH`, `CONTACT`, `GRIP`, `HOLD`, `RELEASE`, `FAULT`. Transitions require valid commands and sensor readings. Timeout, overpressure, sensor out-of-range, disconnected sensor or emergency stop enters `FAULT`; valve outputs go to the selected safe vent state, arm motion stops, and restart requires a deliberate reset. `HOLD` must have a defined policy: maintain regulated pressure only while the safety circuit is healthy, or vent and report loss of grasp. Do not describe a de-energized closed valve as a pressure release.

| Input or condition | Action | Evidence to log |
|---|---|---|
| Start command while `IDLE` | Move arm slowly to approach pose | Pose, command and time |
| Contact threshold crossed | Stop or slow arm; enter `CONTACT` | Sensor channel and raw/calibrated value |
| Grip command and valid pressure | Inflate both fingers or test each separately | Gauge and sensor pressure versus time |
| Hold timeout or pressure fault | Vent safely and stop arm | Fault code and pressure trace |
| Release command | Vent actuator, then retreat arm | Release time and object result |
| Emergency stop | Remove actuator energy, vent, inhibit motion | Measured stop/vent behavior |

## Verification protocol

### Pneumatic and actuator characterization

1. **Leak/pressure decay:** At the lowest useful pressure, isolate the supply only if the valve arrangement permits safe isolation. Record initial and final gauge readings over 30 seconds. Report pressure change in kPa and percent. The pass threshold is set before testing from the gauge resolution and intended task; do not reuse an arbitrary 5% limit without accounting for instrument uncertainty.
2. **Bending response:** At each permitted 5 kPa increment, record pressure, finger-tip displacement or bend angle, inflation time, vent time and any visible defect. Stop at the selected maximum rated working pressure or any warning sign, whichever comes first.
3. **Force calibration:** Fix the actuator base and measure tip force with a calibrated load cell or force gauge. Use the same fixture, orientation and contact point at each pressure. Take three repeats per point, report mean and range, and keep force in newtons with pressure in kPa. Never infer 10 N at 60 kPa from a simulation or from a different actuator.
4. **Cycle durability:** After low-pressure leak and motion checks, run 20 cycles and inspect the chamber walls and bond line every five cycles. Record failure mode rather than increasing pressure to force a pass.
5. **Grasp trials:** Use a documented soft object first. Run five trials with the same object and approach; record slips, damage and release success. The egg trial is an optional qualitative demonstration, not a safety or calibrated-force test.

### Electrical and state-machine checks

With pneumatic supply off, verify emergency-stop input, each valve driver, sensor plausibility checks, state transitions and startup defaults. Then test valves at the lowest regulator setting. Confirm the hardware stop acts independently of firmware. Measure the actual time from command to pressure threshold; do not promise 1–2 seconds before pump flow, tubing volume and sensor response are measured.

## Working calculations and runnable sizing check

For a first-order estimate, the ideal-gas relation is `P_abs V = nRT`. At approximately constant temperature and fixed volume, a pressure change requires `Δn = V ΔP_abs / (RT)`. Gauge pressure is not absolute pressure: `P_abs = P_gauge + P_atm`. For example, a 10 mL chamber raised from atmospheric pressure by 20 kPa at 293 K requires approximately 0.082 mmol of additional air under this idealized fixed-volume model. A soft chamber expands, so this estimate omits its changing volume, line volume, leakage and flow restriction. Use the measured pressure-time curve to select a pump or valve.

The following Python 3 snippet calculates that idealized air amount and converts a simple chamber estimate. It is a sizing aid, not a burst-pressure or actuator-force model.

```python
R = 8.314462618  # J/(mol K)
T_K = 293.15
V_m3 = 10e-6       # 10 mL
P_gauge_Pa = 20_000
P_atm_Pa = 101_325

delta_n_mol = V_m3 * P_gauge_Pa / (R * T_K)
P_abs_Pa = P_atm_Pa + P_gauge_Pa
print(f"added air (fixed-volume estimate): {delta_n_mol * 1e3:.3f} mmol")
print(f"final absolute pressure: {P_abs_Pa / 1000:.3f} kPa")

# Three cylindrical chamber sections, each 4 mm diameter and 8 mm long.
import math
chambers = 3
radius_m = 0.004 / 2
length_m = 0.008
V_chambers_m3 = chambers * math.pi * radius_m**2 * length_m
print(f"nominal chamber volume: {V_chambers_m3 * 1e6:.3f} mL")
```

## Budget tracking

The original planning cap is HK$1,685. The following estimates are planning values only; record actual purchase price and mark items already owned as HK$0 cash expense. Recalculate the total after purchases.

| Item | Estimate (HK$) | Actual (HK$) | Notes |
|---|---:|---:|---|
| Ecoflex 00-30, 1 kg | 350 |  | Supplier and batch noted in BOM |
| Mold printing | 50 |  | Record material and print time |
| Silicone tubing, 2 m | 40 |  | Verify pressure rating |
| Two 12 V solenoid valves | 200 |  | Select 3/2 type and safe vent state |
| Arduino Uno | 80 |  | Zero cash cost if already owned |
| Pressure sensor and gauge | 120 |  | Verify range and accuracy |
| FSR and divider resistor | 80 |  | Optional; not force-calibrated without load cell |
| MOSFETs, diodes and fuse | 25 |  | Rate for measured coil current |
| Resistors and LEDs | 20 |  |  |
| 12 V supply | 80 |  | Verify current capacity |
| Regulated air source or pump | 250 |  | Hand syringe may reduce initial cost |
| Breadboard and wires | 50 |  |  |
| Stop button and connectors | 20 |  | Emergency stop must be hardware-wired |
| Printed arm mount | 30 |  |  |
| **Estimated subtotal** | **1,395** |  |  |
| **10% contingency** | **140** |  | Round up |
| **Estimated total** | **1,535** |  | Below HK$1,685 cap by HK$150 |

## Deliverables and repository layout

Keep the established build directory. Create or update only these project outputs as work proceeds; this plan does not authorize changes to other repository files.

```text
builds/soft_gripper/
├── mold/
│   ├── gripper_mold_v1.f3d
│   ├── gripper_mold_v1.stl
│   └── PRINT_INSTRUCTIONS.md
├── electronics/
│   ├── wiring_diagram.png
│   ├── schematic.png
│   └── BOM.md
├── firmware/
│   ├── soft_gripper_control.ino
│   └── README.md
├── tests/
│   ├── test_results.md
│   ├── grip_force_data.csv
│   └── egg_test_photos/
├── docs/
│   ├── BUILD_PLAN.md
│   ├── LESSONS_LEARNT.md
│   └── PORTFOLIO_SUMMARY.md
└── photos/
    ├── step_01_mold_design.png
    ├── step_02_silicone_pour.png
    ├── step_03_demolded.png
    ├── step_04_wired.png
    ├── step_05_integrated.png
    └── step_06_grasp_test.png
```

Capture mold CAD and print, material labels and batch, mixing/pour, demold inspection, pneumatic setup and gauge, wiring, controller serial log, arm integration, and test object before/after. Keep failed trials with the same evidence as successful ones. The portfolio summary should state what was measured, test conditions, actual cost and one design change justified by results.

## Risk register

| Risk | Prevention and response |
|---|---|
| Actuator or fitting bursts | Identify every pressure rating, use a regulator and relief, shield initial tests, increase pressure in small increments and stop at the lowest rating. |
| Silicone cure inhibition | Read the bulletin, avoid latex and incompatible residues, test a coupon, and reject tacky or uncured parts. |
| Trapped pressure during stop | Choose a venting valve state, provide a physical exhaust path, and verify pressure falls after the stop. |
| Coil, driver or wiring overheats | Check coil current and MOSFET rating, use a fuse and flyback diode, and test one channel at a time. |
| Arm collision or tube snag | Test the mount and routing with air off, jog slowly, and set a clear exclusion zone. |
| Delicate object damaged | Begin with compliant low-value objects, characterize force with a gauge, and increase pressure only within ratings. |
| False sensor readings | Check plausible range and disconnected-sensor behavior; stop rather than continuing with invalid data. |

## Project-specific diagrams

### 1. Build dependency and weekend plan
```mermaid
flowchart LR
    A[Weekend 1: measure interfaces] --> B[CAD mold and print]
    B --> C[Mix and cast silicone]
    C --> D[Room-temperature cure]
    D --> E[Inspect and low-pressure leak check]
    E --> F[Weekend 2: assemble circuits]
    F --> G[Bench-test safety and sensors]
    G --> H[Integrate arm and test object]
    H --> I[Log evidence and cost]
```

### 2. Pneumatic path
```mermaid
flowchart LR
    S[Regulated air source] --> G[Gauge and relief]
    G --> V1[3/2 valve: finger 1]
    G --> V2[3/2 valve: finger 2]
    V1 --> F1[Finger 1 chamber]
    V2 --> F2[Finger 2 chamber]
    V1 --> E[Safe exhaust]
    V2 --> E
    P[Pressure sensor] --> C[Controller interlock]
    C --> V1
    C --> V2
```

### 3. State machine
```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> APPROACH: start and checks valid
    APPROACH --> CONTACT: contact threshold
    CONTACT --> GRIP: grip command
    GRIP --> HOLD: pressure in target band
    HOLD --> RELEASE: release command
    RELEASE --> IDLE: vent confirmed
    APPROACH --> FAULT: timeout or invalid sensor
    CONTACT --> FAULT: overpressure or E-stop
    GRIP --> FAULT: overpressure or timeout
    HOLD --> FAULT: E-stop or sensor fault
    FAULT --> IDLE: reset after safe check
```

### 4. Electrical channel concept
```mermaid
flowchart TD
    MCU[Arduino logic output] --> Rg[Gate resistor]
    Rg --> Q[Logic-level N-MOSFET]
    CoilP[12 V fused supply] --> Coil[DC valve coil]
    Coil --> Q
    Q --> GND[Power ground]
    D[Flyback diode] -. cathode to coil positive .-> CoilP
    D -. anode to MOSFET drain .-> Coil
    ESTOP[Hardware stop] --> SAFE[Remove valve energy and enable vent]
```

### 5. Test and release gate
```mermaid
flowchart TD
    A[Inspect mold and actuator] --> B{Cured and undamaged?}
    B -- no --> X[Reject or recast]
    B -- yes --> C[Low-pressure leak check]
    C --> D{Leak or abnormal bulge?}
    D -- yes --> X
    D -- no --> E[Increment pressure within ratings]
    E --> F[Record bend, time and pressure]
    F --> G{20 cycles and E-stop pass?}
    G -- no --> H[Document failure and revise]
    G -- yes --> I[Slow arm trial with soft object]
    I --> J{Five safe trials?}
    J -- no --> H
    J -- yes --> K[Archive evidence and portfolio summary]
```

## Next iteration

Use measured bend-versus-pressure and force-versus-pressure curves to choose the next chamber geometry. If bending is asymmetric, inspect mold dimensions and strain-layer placement before increasing pressure. Add tactile sensors only after baseline force testing; an uncalibrated FSR is not a force measurement. A third finger or learned grasp controller belongs in a later iteration after the two-finger mechanism has repeatable baseline results.

## References

[1]: https://www.acsu.buffalo.edu/~jshim/pdfs/UB/2014AFM_Mosadegh_etal.pdf "Pneumatic Networks for Soft Robotics that Actuate Rapidly"
[2]: https://softroboticstoolkit.com/book/pneunets-bending-actuator "Soft Robotics Toolkit PneuNets Bending Actuators"
[3]: https://www.smooth-on.com/tb/files/ECOFLEX_SERIES_TB.pdf "Ecoflex Series Technical Bulletin"
[4]: https://docs.arduino.cc/hardware/uno-rev3/ "Arduino UNO R3 Documentation"
