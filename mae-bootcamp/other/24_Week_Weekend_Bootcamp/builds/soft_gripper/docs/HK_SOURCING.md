# 🇭🇰 Hong Kong Sourcing List — Soft Gripper Materials

> **Project:** Week 3 IRE Bootcamp deliverable — 2-Finger Pneumatic Soft Gripper  
> **Use:** sourcing index and compatibility checklist for the build in [README](../README.md) and [BUILD_PLAN](BUILD_PLAN.md)  
> **Price policy:** prices and stock are volatile; this list records live catalogue facts only where a supplier page exposed them. Request a fresh quote before ordering.

## Buy by build stage

### Silicone and mould consumables

**Primary elastomer: Smooth-On Ecoflex 00-30.** The manufacturer specifies a 1A:1B mix ratio by weight or volume, 45-minute pot life, four-hour cure time, Shore 00-30 hardness, and specific gravity 1.07 g/cc. Mix for three minutes while scraping the container sides and bottom. Cure at room temperature; the technical bulletin says not to cure below 18°C. Do not substitute an unverified “equivalent” based on hardness alone: tear strength, elongation, cure chemistry, and bonding to the strain-limiting layer also affect actuator performance. [1] [2]

- **Where to check:** use Smooth-On’s [official distributor locator](https://www.smooth-on.com/distributors/) and ask the listed distributor about Ecoflex 00-30 kit size, local stock, shipping, shelf life, and current price. No Hong Kong agent or price is asserted here without a confirmed listing.
- **Order with it:** disposable mixing cups, flat mixing sticks, a digital scale if mixing by mass, vinyl gloves, safety glasses, and a compatible release agent only if the mould material needs one. Smooth-On warns that latex gloves can inhibit platinum-cure silicone. [1]
- **Mould compatibility:** Ecoflex is addition-cure silicone. Sulfur clay, tin-cure silicone, latex, and some uncured resins can inhibit cure. Test a small sample on the actual printed mould and strain layer before casting both fingers. [1]
- **Do not assume:** the BUILD_PLAN mentions Ecoflex 00-30 and Dragon Skin 10 as alternatives. The exact product datasheet, mix ratio, hardness scale, and cure schedule must be checked for the chosen Dragon Skin product; the shared brand name does not establish equivalence.

The original PneuNets study by Shepherd and colleagues used Ecoflex 00-30 or 00-50 for the extensible layer and PDMS as a strain-limiting layer. It explains the mechanism: inflated chambers expand more on the extensible face, so bonding that face to an inextensible layer produces bending. This supports testing the material stack, not assuming that any thin fabric or adhesive will reproduce the published result. [3]

### Mould printing and strain-limiting layer

The build plan specifies an 80 × 30 × 15 mm mould, three nominal Ø4 mm chambers per finger at 8 mm pitch, a Ø6 mm channel, and a 1 mm-deep slot for a 10 mm-wide strain-limiting layer. Confirm the CAD and tubing inlet dimensions before requesting a quote; these dimensions come from the project plan, not from a supplier’s design review.

- **Local quote:** [HK3DPrint quotation form](http://www.hk3dprint.com.hk/en/quotation) accepts STL and common CAD interchange formats, lets the customer choose units and intended use, and lists express 1–2 business days, standard 3–5 days, and economy 8–10 days. These are the supplier’s listed service modes, not a guaranteed completion date. Ask whether the selected process/material will release cured silicone cleanly and whether thin channel walls are printable. [4]
- **Before upload:** export STL in millimetres; inspect wall thickness, sealing faces, inlet alignment, and whether the mould is a one-piece or split design. Ask for a quotation for one mould and a spare if the first casting is experimental.
- **Strain layer:** the published PneuNets work used PDMS. The build plan proposes a fabric insert instead. Treat those as different design choices: document the selected material, thickness, bonding method, and an initial low-pressure bend test. [3]
- **Release agent:** Smooth-On describes Ease Release 200 as a release option and says it is not usually necessary on every surface. Check the mould material and do a small compatibility test; do not use petroleum jelly as a universal substitute. [1]

### Pneumatic circuit

The existing plan calls for two 12 V normally closed valves, tubing, connectors, and either a small pump or a syringe for initial manual tests. Buy from a catalog that exposes the manufacturer’s pressure range, fluid compatibility, port/thread type, voltage, current, and valve state. [5]

- **RS Hong Kong example to reject for this build:** RS Stock No. 255-4175 is listed as a 24 V, two-port, normally closed G1/4 valve at HK$613 each on the page checked 9 December 2026. It is not a drop-in replacement for the planned 12 V valve. The page also lists 10 mm orifice and a maximum-pressure field that is not a single numerical rating; confirm the full datasheet before any application. [6]
- **Safer prototype path:** start with a hand syringe, low-range pressure gauge, rated tubing, and a tee/isolating arrangement. Add a pump and electrically controlled valve only after the gripper and leak test are sound. Match the pump’s maximum pressure and flow to a regulator and a pressure sensor range; never use the pump’s free-flow specification as a safe working pressure.
- **Tubing/connectors:** check actual barb or push-fit outer diameter and thread standard at both ends. “4 mm tubing” is ambiguous unless it states inside diameter (ID) or outside diameter (OD). Do not force a metric tube onto an inch-thread fitting.
- **Pressure limit:** the plan’s 60 kPa test point is a project target, not a verified safe limit for the finished cast part. Start at low pressure behind a guard, raise in measured increments, and set a mechanical regulator/relief limit below the weakest component’s rating. Stop if a seam bulges, leaks, or separates.

### Electronics and instrumentation

For sensors, power supplies, connectors, MOSFETs, and test equipment, [element14 Hong Kong](https://hk.element14.com/) provides searchable product categories and BOM purchasing support. Select by datasheet and stock status rather than a generic “Arduino shop” label. [5] Its [BOM upload tool](https://hk.element14.com/bom-tool) supports parts-list upload and quote workflows. [7]

- The build plan’s 12 V solenoid coils require a driver stage sized for each coil’s steady current and inductive turn-off. An Arduino output pin must not power a coil directly. Choose a logic-level N-channel MOSFET with gate voltage compatible with the controller, adequate drain-current and voltage ratings, and a flyback path. Verify the selected transistor’s datasheet; the plan’s IRF540N suggestion is not automatically logic-level at 5 V gate drive.
- Match pressure sensor range to the intended operating range and output interface to the controller input. Confirm gauge versus absolute pressure, supply voltage, output scaling, port connection, and whether it tolerates the working fluid.
- An FSR is a qualitative contact/load trend sensor unless calibrated in the final fixture. If the build needs reproducible grip force in newtons, calibrate against a force gauge over the intended range and report uncertainty.
- Select one electrical system voltage for pump, valves, driver, and supply. The 24 V valve linked above would require a compatible 24 V supply and driver design; do not mix it into the 12 V plan by assumption.

### Tools, safety, and quote checklist

Use the [Smooth-On technical bulletin and SDS links](https://www.smooth-on.com/products/ecoflex-00-30/) before handling silicone. Smooth-On calls for room-size ventilation, eye protection, long sleeves, and rubber gloves; its instruction specifically says vinyl gloves and warns against latex. Do not treat cured-material “skin safe” status as approval for uncured Part A or Part B contact. [1]

For each supplier, save the product URL, manufacturer part number, quote date, unit price, delivery charge, tax, stock/lead-time statement, datasheet, and return terms in the project BOM. Ask the vendor to confirm that the quoted item meets the exact dimensions and electrical/pneumatic ratings below.

| Purchase group | Minimum details to record | Project check |
|---|---|---|
| Silicone | Product/kit size, batch or shelf life, ratio, cure schedule, price, delivery | Ecoflex 00-30; 1:1; small cure-inhibition test |
| Mould print | Process, material, units, quote, lead time, wall/channel feasibility | Fit to actual CAD and demould plan |
| Valves | Voltage, NC/NO state, ports, thread, pressure range, coil current | Existing plan: 12 V coils; do not substitute the 24 V example |
| Tubing/fittings | Tube ID and OD, material, fitting type/thread, pressure rating | Must seal at mould inlet and valve ports |
| Pump/regulator | Supply voltage, flow, maximum output pressure, regulation/relief | Limit pressure to weakest rated component |
| Sensors/electronics | Sensor range/output, interface, coil driver and supply ratings | Calibrate at assembled-system conditions |

## Cost and order plan

The [BUILD_PLAN budget table](BUILD_PLAN.md) is the project’s planning estimate, not a current market quotation: it lists Ecoflex 00-30 at HK$350, two solenoid valves at HK$200 total, and a total of HK$1,535 including contingency. Those valve figures do not match the RS example above, which is 24 V and HK$613 per unit; obtain a new quote for the required 12 V valve before treating the project total as achievable. Do not use the obsolete source document’s HK$300–500 headline: its own item rows add to a much larger amount and mix unverified prices.

Suggested sequence:

1. **Local quote first:** send the mould STL to HK3DPrint and check Ecoflex availability through Smooth-On’s distributor locator. Place neither order until mould dimensions and cast material are confirmed.
2. **Prototype manually:** source tubing, compatible connectors, a pressure gauge, and syringe locally or through a catalog supplier. Keep the system unpowered and test for leaks at low pressure.
3. **Automate after fit test:** buy a matched 12 V pump, normally closed valve(s), sensor, MOSFET driver, flyback components, and appropriately rated supply. Check all part numbers against datasheets and firmware pin/voltage assumptions.
4. **Record actual spend:** replace planned estimates with paid prices and delivery fees in the existing project BOM or [BUILD_PLAN cost tracker](BUILD_PLAN.md). This sourcing index does not create a second BOM file.

## Sizing check: pressure force and silicone mix

For a rough pressure-force scale, use $F=pA$. If pressure is 60 kPa and the effective projected area is 100 mm², then $F=60{,}000\,\text{Pa}\times100\times10^{-6}\,\text{m}^2=6\,\text{N}$. This is not a prediction of fingertip grip force: the chamber shape, bending geometry, contact patch, friction, and losses determine the measured force. Calibrate the completed gripper with a force gauge before handling fragile objects. [3]

For a 20 g trial batch at Ecoflex’s 1:1 mass ratio, measure 10 g Part A and 10 g Part B. Keep a spare mixing cup for the transfer step and follow the current product bulletin. [1]

```python
# Small planning calculator; all money values are HKD and must be replaced
# with current supplier quotes before purchase.
items = {
    "silicone_kit": 350.00,       # BUILD_PLAN estimate, not a live quote
    "mould_print": 50.00,         # BUILD_PLAN estimate, not a live quote
    "two_12v_valves": 200.00,     # BUILD_PLAN estimate; re-quote required
    "sensor": 120.00,             # BUILD_PLAN estimate, not a live quote
    "tubing_and_fittings": 70.00, # planning allowance, not a supplier quote
}
contingency_rate = 0.10
subtotal = sum(items.values())
print(f"Planning subtotal: HK${subtotal:.2f}")
print(f"With 10% contingency: HK${subtotal * (1 + contingency_rate):.2f}")
assert abs(subtotal - 790.0) < 1e-9
```

The calculator is a partial purchase-plan illustration, not the complete project BOM. It deliberately labels estimates and excludes the pump, controller, power supplies, driver parts, and workshop tools so readers do not mistake the result for a final total.

## Sourcing decisions and design trade-offs

Shepherd et al. (2011) showed low-pressure pneumatic networks with chambers and an inextensible layer; their system’s soft structure and simple valves enabled complex motion. That supports a soft, compliant finger for handling varied shapes, but does not make pressure-only control sufficient for safe delicate-object gripping. [3]

Mosadegh et al. (2014) studied PneuNets designed for faster actuation by reducing the gas volume needed for inflation. For this small build, there is a real trade-off: larger channels can lower flow restriction but increase chamber volume, while smaller chambers may be slower if tubing, valves, or pump flow dominate. Prioritize the assembled response-time and leakage measurements over catalogue flow numbers alone. [8]

Two valid sourcing routes differ by priority. A manual syringe, gauge, and few fittings reduce electrical cost and make first leak/bend tests simple, but do not provide repeatable automated cycling. A matched pump-and-valve system permits state-machine control and repeatability, but requires current/pressure matching, coil drivers, sensor calibration, and a pressure-limiting device. Start manually; automate after the moulded fingers pass visual and leak checks.

## Diagrams

### Supplier-to-part decision path

```mermaid
flowchart TD
    A[Freeze CAD and electrical targets] --> B{Which part group?}
    B --> C[Silicone]
    B --> D[Mould print]
    B --> E[Pneumatic circuit]
    B --> F[Electronics]
    C --> C1[Check Smooth-On distributor and datasheet]
    D --> D1[Upload STL in mm for quote]
    E --> E1[Match voltage, ports, pressure, tubing]
    F --> F1[Match sensor range and driver ratings]
    C1 --> G[Save quote and part number]
    D1 --> G
    E1 --> G
    F1 --> G
    G --> H{All ratings compatible?}
    H -->|No| I[Do not order; revise specification]
    H -->|Yes| J[Order and log actual cost]
```

### Silicone casting acceptance sequence

```mermaid
flowchart LR
    A[Inspect product and SDS] --> B[Check cure-inhibition surfaces]
    B --> C[Small compatibility sample]
    C --> D{Fully cured and non-tacky?}
    D -->|No| E[Change surface or sealer, retest]
    E --> C
    D -->|Yes| F[Mix 1A:1B for 3 min]
    F --> G[Pour and cure at room temperature]
    G --> H[Demould and inspect channels]
```

### Pressure-control chain

```mermaid
flowchart LR
    A[12 V supply] --> B[Pump]
    B --> C[Regulator and relief limit]
    C --> D[Normally closed valve]
    D --> E[Pressure sensor tee]
    E --> F[Rated tube and fittings]
    F --> G[Soft finger]
    G --> H[Leak and force test]
```

### Quote-to-order gate

```mermaid
stateDiagram-v2
    [*] --> Specification
    Specification --> QuoteRequested
    QuoteRequested --> DatasheetReview
    DatasheetReview --> Compatible: voltage, pressure, ports, material pass
    DatasheetReview --> Rework: any mismatch or missing rating
    Rework --> Specification
    Compatible --> PurchaseApproved
    PurchaseApproved --> GoodsReceived
    GoodsReceived --> IncomingInspection
    IncomingInspection --> [*]
```

### Manual-to-automated prototype path

```mermaid
flowchart TD
    A[Cast two fingers] --> B[Visual inspection]
    B --> C[Manual low-pressure leak test]
    C --> D{Stable and undamaged?}
    D -->|No| E[Repair connection or recast]
    E --> B
    D -->|Yes| F[Measure bend and force]
    F --> G[Select matched pump, valve, sensor]
    G --> H[Driver and pressure-limit review]
    H --> I[Automated cycle and emergency-stop test]
```

## Field practice

Before ordering, prepare a one-page quote request with the actual STL, units, intended use, silicone product, valve voltage, target pressure, tube dimensions, and quantity. Compare two quotes using the same specification. Reject any quote that omits a needed pressure rating, port standard, voltage, or material identification.

After the first casting, record batch ratio, room temperature, mixing start/end time, cure duration, visible bubbles, leaks, and bend under a measured pressure. A useful acceptance record includes one photo of each finger, leak-test start/end pressure over 30 seconds, and force-gauge readings at several pressure increments. Treat the build plan’s test values as proposed project criteria to verify, not supplier guarantees.

## References

[1]: https://www.smooth-on.com/products/ecoflex-00-30/ "Smooth-On Ecoflex 00-30 product page and instructions"
[2]: https://www.smooth-on.com/tb/files/ECOFLEX_SERIES_TB.pdf "Smooth-On Ecoflex Series Technical Bulletin"
[3]: https://www.pnas.org/doi/10.1073/pnas.1116564108 "Shepherd et al., Multigait soft robot, 2011"
[4]: http://www.hk3dprint.com.hk/en/quotation "HK3DPrint online quotation"
[5]: https://hk.element14.com/ "element14 Hong Kong product catalogue"
[6]: https://hken.rs-online.com/web/p/solenoid-valves/2554175 "RS Hong Kong RS PRO 24 V NC solenoid valve, stock 255-4175"
[7]: https://hk.element14.com/bom-tool "element14 Hong Kong BOM upload tool"
[8]: https://www.gmwgroup.harvard.edu/publications/pneumatic-networks-soft-robotics-actuate-rapidly "Mosadegh et al., Pneumatic Networks for Soft Robotics That Actuate Rapidly, 2014"
