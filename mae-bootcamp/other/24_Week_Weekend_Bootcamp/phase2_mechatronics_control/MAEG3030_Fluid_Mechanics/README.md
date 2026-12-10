# MAEG3030 Fluid Mechanics

**Phase 2 | Priority: ★★★ | Application: pneumatic soft gripper and fluid-powered mechatronics**

本指南將 MAEG3030 的流體性質、靜水力、控制體守恆、Navier–Stokes 方程、量綱分析、管流、邊界層與升阻力，連到氣動軟夾爪的供氣、閥、管路與腔室。這是自學指南，不取代 CUHK 當年度課程大綱或授課安排。[1]

This guide maps MAEG3030 fluid properties, hydrostatics, control-volume balances, Navier–Stokes, dimensional analysis, pipe flow, boundary layers, and lift/drag to pneumatic soft-gripper supply lines, valves, and chambers. It is a self-study companion, not a substitute for CUHK’s current syllabus.[1]

## 5MM — five mental models

### 1. A fluid is a continuum only when the scale permits it

Continuum mechanics assigns fields such as pressure \(p(\mathbf{x},t)\), density \(\rho\), and velocity \(\mathbf{u}\) to every point. For a gas, check the Knudsen number \(Kn=\lambda/L\), where \(\lambda\) is molecular mean free path and \(L\) the smallest passage dimension. At ordinary pneumatic tubing scales, continuum models are usually appropriate; rarefaction becomes relevant as the passage approaches molecular scales. Treat this as a scale test, not an unconditional axiom. NIST’s fluid database provides density, viscosity, enthalpy, and related properties for specified substances and conditions.[2]

連續介質模型以場量描述流體；氣體微通道要比較平均自由程與通道尺度。用 \(Kn=\lambda/L\) 作尺度檢查。一般氣動管路可採連續介質模型，微尺度則應重新判斷。物性必須配合流體種類與狀態查表。[2]

### 2. Conservation laws are the problem-solving backbone

For a fixed control volume, continuity is \(\frac{d}{dt}\int_{CV}\rho\,dV+\oint_{CS}\rho\mathbf{u}\cdot\mathbf{n}\,dA=0\). Momentum adds pressure, viscous traction, body force, and momentum flux. The energy balance accounts for heat and shaft work. These balances remain valid when a simplified model fails; the constitutive model and boundary conditions determine what can be solved. CUHK lists integral and differential flow equations and conservation of mass, momentum, and energy in MAEG3030.[1]

Euler’s inviscid equations appeared in 1755. Claude-Louis Navier presented viscous fluid-motion equations in work publicly announced in 1822, and George Stokes published a further development in 1845.[7] These dates mark distinct contributions, not a single inventor.

控制體質量守恆描述腔室充氣或洩氣。動量平衡把壓力力、壁面剪力與流出動量連起來。能量平衡則須計入熱與軸功；三者都要配合邊界條件和流體本構關係。[1]

### 3. Dimensionless groups compare competing effects

For characteristic speed \(U\), length \(L\), density \(\rho\), dynamic viscosity \(\mu\), and sound speed \(a\), \(Re=\rho UL/\mu\) compares inertia with viscosity and \(Ma=U/a\) signals compressibility. For a 4 mm air line at \(U=5\,m/s\), using illustrative room-air values \(\rho=1.20\,kg/m^3\), \(\mu=1.81\times10^{-5}\,Pa\cdot s\), gives \(Re\approx1.33\times10^3\), and with \(a=343\,m/s\), \(Ma\approx0.015\). Reynolds’ 1883 paper experimentally investigated direct versus sinuous motion in channels and resistance laws.[3]

無因次數不是標籤，而是判斷哪些項不可忽略的尺度比。上述管路例子得到 \(Re\approx1330\)、\(Ma\approx0.015\)；低 Mach 數支持低速近似，但實際流況還受入口、粗糙度、彎頭與脈動影響。數值物性應按實際溫度與壓力更新。[2][3]

### 4. Bernoulli is a restricted energy relation, not a universal pressure rule

For steady, incompressible, inviscid flow along a streamline with negligible elevation change and no heat/work addition, \(p+\frac12\rho U^2=constant\). More generally, elevation and machine heads matter, while viscous losses reduce mechanical energy. NASA explicitly lists the assumptions and distinguishes static and dynamic pressure; across a shock, total pressure falls, so the incompressible Bernoulli form cannot cross it.[4][5]

Bernoulli 方程只在假設成立時適用。管路摩擦、閥件、泵或壓縮性效應必須加入能量帳；不可把靜壓、動壓和總壓混為一談。[4][5]

### 5. Walls create shear, boundary layers, and practical losses

A Newtonian fluid has shear stress \(\tau=\mu\,du/dy\) in simple shear. The no-slip wall condition creates velocity gradients; boundary layers grow downstream and may separate under an adverse pressure gradient. For fully developed laminar flow in a circular tube, \(\Delta p=128\mu LQ/(\pi D^4)\). The fourth-power diameter dependence makes small tubing changes consequential. Turbulent flow requires an appropriate friction-factor model rather than the laminar Poiseuille relation. CUHK includes viscous flows, boundary layers, and lift/drag in the course scope.[1]

壁面剪切和流動分離會形成壓損及力。層流 Poiseuille 關係顯示管徑縮小會大幅提高壓降；若流況已非層流，就不能沿用這個關係。設計上先辨識流態，再選對模型。[1]

## 3DG — three engineering disagreements

### 1. Hand calculation first or CFD first?

**Position A — reduced models first.** Control-volume balances and pipe-loss estimates reveal dominant terms, expose unit errors, and provide independent checks. They are ideal for early valve and tube sizing.

**Position B — CFD early.** Three-dimensional bends, jets, moving membranes, and separation can defeat one-dimensional estimates. CFD can resolve spatial pressure and velocity patterns when geometry and boundary conditions are credible.

**Resolution.** Use a hand model to establish scales and a CFD model to answer geometry-dependent questions. Validate mesh, conservation residuals, and pressure-flow data; a colorful solution is not validation. MIT’s fluid mechanics course explicitly covers continuum balances, Navier–Stokes, similarity, boundary layers, separation, turbulence, and lift/drag, reinforcing that model choice depends on the physical question.[6]

**立場 A：**先用守恆與管路模型，快速檢查數量級。**立場 B：**遇到三維閥口、射流和膜片變形時，CFD 才能回答局部場問題。**折衷：**先做簡化估算，再用網格與實驗壓差檢查 CFD。[6]

### 2. Is incompressible air adequate for a pneumatic actuator?

**Position A — often adequate for line sizing.** If local velocity is small compared with sound speed and density changes are modest, a low-Mach approximation can simplify upstream flow estimates.

**Position B — gas compressibility controls the transient.** Chamber pressure changes alter density and stored mass; a valve can choke, and rapid exhaust can produce large local pressure/temperature changes. NASA defines Mach number as flow speed divided by local sound speed and describes increasing density effects as Mach approaches unity.[5]

**Resolution.** Separate steady line-loss calculation from chamber transient modeling. Use compressible mass/energy balances when pressure ratio, valve throat, or fast response matters; measure actual valve flow coefficients and dead volumes.

**立場 A：**低速管路初步選徑常可採低 Mach 近似。**立場 B：**充氣暫態、節流和閥口阻塞流受可壓縮性控制。將管路穩態壓損與腔室暫態分開建模，並量度真實閥流量特性。[5]

### 3. Teach laminar flow before turbulence, or start with realistic turbulence?

**Position A — laminar foundations first.** Exact solutions such as plane Couette flow and Poiseuille flow make viscosity, wall conditions, and energy dissipation visible.

**Position B — turbulence early.** Many engineering ducts and external flows are turbulent; ignoring friction factors and mixing can badly underpredict loss.

**Resolution.** Teach laminar models as controlled baselines, then use Reynolds number and inlet/roughness evidence to decide when a turbulent closure or measured loss coefficient is needed. Reynolds’ 1883 channel experiments framed transition through observed flow character and resistance, rather than a universal single threshold.[3]

**立場 A：**先掌握可解析層流，理解黏性與壁面條件。**立場 B：**工程管道常處於湍流，必須及早處理阻力。兩者的分歧在教學順序；實作仍應按 Reynolds 數、入口與粗糙度選模型。[3]

## 10Q — questions from fundamentals to design

1. **[Foundations]** What physical observation makes a continuum model useful, and what length-scale ratio warns that it may fail? / 何種尺度比提示連續介質假設可能失效？
2. **[Statics]** A water column is 0.30 m deep. What gauge pressure acts at its base if \(\rho=998\,kg/m^3\) and \(g=9.81\,m/s^2\)? / 0.30 m 水柱底部表壓是多少？
3. **[Balances]** Why must a filling chamber’s mass accumulation appear in the control-volume continuity equation? / 為何充氣腔室的質量累積不能忽略？
4. **[Momentum]** What additional force terms are required when using a momentum balance around a reducing nozzle? / 縮口噴嘴的動量平衡還需計入哪些力？
5. **[Energy]** State the assumptions behind \(p+\rho U^2/2=constant\). Which one fails across a shock? / Bernoulli 條件為何？激波跨越時哪項關鍵前提不成立？
6. **[Scaling]** For fixed fluid and speed, how does doubling tube diameter change Reynolds number? / 流體與速度固定，管徑倍增如何改變 Reynolds 數？
7. **[Viscosity]** Why does halving a laminar tube diameter at fixed flow rate greatly increase pressure drop? / 固定流量下管徑減半，層流壓降為何大增？
8. **[Compressibility]** Why can low Mach number in a supply line coexist with a compressible chamber transient? / 供氣管低 Mach 數為何仍可能有可壓縮腔室暫態？
9. **[Measurement]** How would you distinguish a weak actuator caused by low supply pressure from one caused by excessive valve/tube losses? / 如何分辨供壓不足與閥管損失過大的弱致動？
10. **[Design synthesis]** Which measured variables and model checks are necessary before claiming that a gripper’s response time is fluid-limited? / 要證明夾爪響應受流體限制，需量度甚麼並如何驗證模型？

## 5DD — five deep dives

### 1. Pressure is a field and a force per area

**English.** In a static fluid, pressure increases with depth: \(dp/dz=-\rho g\) when \(z\) points upward. For constant density, \(p_g=\rho gh\). With water at \(h=0.30\,m\), \(p_g=998\times9.81\times0.30=2.94\,kPa\). Gauge pressure is relative to ambient; absolute pressure adds local atmospheric pressure. Pneumatic sensors must be interpreted according to whether they report gauge or absolute pressure.

**中文。** 靜止流體滿足 \(dp/dz=-\rho g\)。水深 0.30 m 時表壓約 2.94 kPa。表壓以環境壓力為基準；絕對壓力則加上大氣壓。選用氣壓感測器前，先確認輸出基準。

### 2. Integral balances connect hardware to equations

**English.** For a well-mixed rigid chamber, mass conservation reduces to \(dm/dt=\dot m_{in}-\dot m_{out}\). Under an ideal-gas approximation, \(m=pV/(RT)\). If temperature is nearly constant and volume fixed, \(V/(RT)\,dp/dt=\dot m_{in}-\dot m_{out}\). This equation explains why response time depends on chamber volume, temperature, and mass-flow capacity—not pressure alone. For fast events, the constant-temperature approximation needs testing against data.

**中文。** 剛性、充分混合腔室的質量平衡為 \(dm/dt=\dot m_{in}-\dot m_{out}\)。若溫度固定，理想氣體關係給出 \(V/(RT)\,dp/dt=\dot m_{in}-\dot m_{out}\)。腔室越大或質量流率越低，壓力變化通常越慢；快速過程須檢查等溫假設。

### 3. Viscosity gives tube pressure loss

**English.** For fully developed laminar Newtonian flow in a straight circular tube, \(\Delta p=128\mu LQ/(\pi D^4)\). Take air-like \(\mu=1.81\times10^{-5}\,Pa\cdot s\), \(L=0.50\,m\), \(D=4.0\,mm\), and illustrative volumetric flow \(Q=1.0\times10^{-4}\,m^3/s\). The equation gives \(\Delta p\approx0.14\,kPa\). The corresponding mean speed is about 7.96 m/s; with \(\rho=1.20\,kg/m^3\), \(Re\approx2.11\times10^3\), near the commonly observed transition region. Treat the laminar estimate as a screening calculation, not a guaranteed prediction.

**中文。** 直圓管充分發展層流可用 Poiseuille 式。上述示例估算壓降約 1.44 kPa，但 Reynolds 數約 2110，已接近轉捩範圍，因此須用實測或適當摩擦模型確認。管徑、流量和入口擾動都會影響結果。

### 4. Mach number flags density change, not whether a gas exists

**English.** \(Ma=U/a\), with local sound speed \(a\). NASA explains that density changes become increasingly important as Mach number approaches one; its normal-shock page describes abrupt static pressure, temperature, and density increases and a total-pressure loss across the shock.[5] A gripper may have low-Mach tubing but still need a compressible chamber model because pressure determines gas density and stored mass.

**中文。** Mach 數是速度與當地音速之比。接近音速時密度變化不能忽略；激波還會造成總壓損失。夾爪供氣管即使低 Mach，腔室充氣仍因壓力改變密度而需用可壓縮質量平衡。[5]

### 5. Similarity turns testing into prediction

**English.** Dimensional analysis groups variables into dimensionless combinations. For inertial-viscous similarity, match \(Re=\rho UL/\mu\); for compressibility, also compare \(Ma=U/a\). A tabletop prototype and a full-size gripper with different lengths cannot generally match both by changing speed alone. State which effect matters most, preserve that group, and report the mismatch in the others. CUHK’s course description includes dimensional analysis and internal/external flows.[1]

**中文。** 模型試驗要用無因次數描述相似性。若主要研究黏性與慣性，匹配 Reynolds 數；若密度變化重要，也要比較 Mach 數。尺寸不同時單靠調速度通常不能同時匹配多個群組，因此須說明優先保留哪個物理效應。[1]

## 10SL — worked solutions and executable Python

### 1. Hydrostatic pressure

**Problem / 題目：** Find gauge pressure 0.30 m below water surface. / 求水面下 0.30 m 表壓。

**Solution / 解答：** \(p_g=\rho gh=998(9.81)(0.30)=2937\,Pa=2.94\,kPa\).

```python
rho, g, h = 998.0, 9.81, 0.30
p_gauge = rho * g * h
print(f"{p_gauge:.0f} Pa = {p_gauge/1000:.2f} kPa")
```

### 2. Continuity and mean speed

**Problem / 題目：** Find speed for \(Q=1.0e-4\,m^3/s\) in a 4 mm tube. / 求 4 mm 管內平均流速。

**Solution / 解答：** \(A=\pi D^2/4\), so \(U=Q/A=7.96\,m/s\).

```python
import math
Q, D = 1.0e-4, 0.004
U = Q / (math.pi * D**2 / 4)
print(f"Mean speed = {U:.2f} m/s")
```

### 3. Reynolds number

**Problem / 題目：** Use the flow above with \(\rho=1.20\,kg/m^3\), \(\mu=1.81e-5\,Pa\cdot s\). / 計算 Reynolds 數。

**Solution / 解答：** \(Re=\rho UD/\mu\approx2110\). Flow-regime interpretation requires care near transition.

```python
rho, mu, D, U = 1.20, 1.81e-5, 0.004, 7.9577
Re = rho * U * D / mu
print(f"Re = {Re:.0f}")
```

### 4. Laminar tube pressure drop

**Problem / 題目：** Estimate Poiseuille pressure loss for \(L=0.50\,m\) and previous \(Q,D,\mu\). / 估算層流壓降。

**Solution / 解答：** \(\Delta p=128\mu LQ/(\pi D^4)\approx0.144\,kPa\). Check the regime before relying on the result.

```python
import math
mu, L, Q, D = 1.81e-5, 0.50, 1.0e-4, 0.004
dp = 128 * mu * L * Q / (math.pi * D**4)
print(f"Laminar estimate = {dp/1000:.2f} kPa")
```

### 5. Bernoulli pressure conversion

**Problem / 題目：** For water accelerated from 2 to 5 m/s at equal elevation, find ideal static-pressure change. / 同高水流由 2 加速至 5 m/s，求理想靜壓變化。

**Solution / 解答：** \(p_2-p_1=\frac12\rho(U_1^2-U_2^2)=-10.5\,kPa\) for \(\rho=1000\,kg/m^3\), neglecting losses.

```python
rho, u1, u2 = 1000.0, 2.0, 5.0
dp = 0.5 * rho * (u1**2 - u2**2)
print(f"Ideal static pressure change = {dp/1000:.1f} kPa")
```

### 6. Dynamic pressure and Mach number

**Problem / 題目：** At \(U=5\,m/s\), calculate air dynamic pressure and Mach number using \(\rho=1.20\,kg/m^3\), \(a=343\,m/s\). / 計算動壓和 Mach 數。

**Solution / 解答：** \(q=\rho U^2/2=15.0\,Pa\), \(Ma=0.0146\).

```python
rho, U, a = 1.20, 5.0, 343.0
q = 0.5 * rho * U**2
Ma = U / a
print(f"q = {q:.1f} Pa; Ma = {Ma:.4f}")
```

### 7. Chamber pressure-rise time

**Problem / 題目：** A rigid 0.10 L chamber receives constant \(1.0e-4\,kg/s\) air at 293 K. Estimate time for a 20 kPa pressure rise, assuming ideal gas and isothermal filling. Use \(R=287\,J/(kg K)\). / 估算等溫充氣時間。

**Solution / 解答：** \(\Delta m=V\Delta p/(RT)=2.38e-5\,kg\), so \(t=\Delta m/\dot m=0.238\,s\). This constant-flow estimate ignores valve flow variation.

```python
V, dp, R, T, mdot = 1.0e-4, 20_000.0, 287.0, 293.0, 1.0e-4
mass_added = V * dp / (R * T)
time = mass_added / mdot
print(f"Added mass = {mass_added:.3e} kg; time = {time:.3f} s")
```

### 8. Tube-diameter sensitivity

**Problem / 題目：** At fixed laminar flow rate, compare pressure loss after reducing diameter from 4 mm to 3 mm. / 比較管徑由 4 mm 降至 3 mm 的壓降倍率。

**Solution / 解答：** Since \(\Delta p\propto D^{-4}\), ratio is \((4/3)^4=3.16\).

```python
D1, D2 = 0.004, 0.003
ratio = (D1 / D2)**4
print(f"Pressure-drop ratio = {ratio:.2f}")
```

### 9. Nozzle momentum force

**Problem / 題目：** Water exits a horizontal nozzle at \(Q=2e-4\,m^3/s\), \(U_2=10\,m/s\), from inlet speed \(U_1=2\,m/s\). Estimate momentum-flux change for \(\rho=1000\,kg/m^3\), neglecting pressure forces. / 忽略壓力力，估算動量流率變化。

**Solution / 解答：** \(F_x=\rho Q(U_2-U_1)=1.6\,N\). The actual support load also includes pressure forces and the opposite reaction direction.

```python
rho, Q, u1, u2 = 1000.0, 2e-4, 2.0, 10.0
force = rho * Q * (u2 - u1)
print(f"Momentum-flux force = {force:.2f} N")
```

### 10. Similarity check

**Problem / 題目：** Compare Reynolds numbers for a 1:2 scale model and full device if the model speed is doubled and same fluid is used. / 模型長度為實物一半、速度加倍，求 Re 比值。

**Solution / 解答：** \(Re_m/Re_p=(U_mL_m)/(U_pL_p)=2(1/2)=1\). Reynolds similarity is preserved, but Mach number doubles.

```python
U_model, U_full = 2.0, 1.0
L_model, L_full = 0.05, 0.10
Re_ratio = U_model * L_model / (U_full * L_full)
Ma_ratio = U_model / U_full  # same gas and sound speed
print(f"Re ratio = {Re_ratio:.1f}; Mach ratio = {Ma_ratio:.1f}")
```

Run a solution block with `python3` to reproduce its stated result. Values are illustrative calculations, not measured CUHK lab results.

逐段執行 Python 程式即可重現計算。所列數值是示例，不是 CUHK 實驗量測值。

## 5MR — five course-specific diagrams

### 1. Pressure-to-actuation system map

```mermaid
flowchart LR
  S[Compressor or reservoir] --> R[Regulator]
  R --> V[Valve and orifice]
  V --> T[Tube: friction and fittings]
  T --> C[Chamber: mass accumulation]
  C --> A[Soft actuator force and deformation]
  A --> G[Grasp load]
  C -->|pressure sensor| M[Measured response]
```

### 2. Choose a model by dominant physics

```mermaid
flowchart TD
  Q[Define question and scale] --> K{Gas rarefaction important?}
  K -->|Yes| R[Use rarefied-gas model]
  K -->|No| C[Continuum balance]
  C --> M{Mach number or density change important?}
  M -->|Yes| X[Compressible mass and energy]
  M -->|No| I[Low-Mach approximation]
  I --> V{Viscous losses important?}
  X --> V
  V -->|Yes| L[Pipe friction and valve losses]
  V -->|No| E[Idealized energy relation]
```

### 3. Chamber pressure transient state diagram

```mermaid
stateDiagram-v2
  [*] --> Vented
  Vented --> Filling: valve opens
  Filling --> Hold: target pressure reached
  Filling --> Exhausting: command release
  Hold --> Exhausting: valve switches
  Exhausting --> Vented: pressure near ambient
  Hold --> Filling: pressure undershoot
```

### 4. Control-volume accounting for a nozzle

```mermaid
flowchart LR
  subgraph CV[Fixed nozzle control volume]
    P[Pressure forces]
    W[Wall shear]
    B[Body force]
  end
  I[Inlet mass flow and momentum] --> CV
  CV --> O[Outlet mass flow and momentum]
  CV --> N[Net force balance]
  N --> F[Nozzle support reaction]
```

### 5. Measurement and diagnosis sequence

```mermaid
sequenceDiagram
  participant S as Supply sensor
  participant U as Upstream tube sensor
  participant C as Chamber sensor
  participant D as Data logger
  participant A as Actuator
  D->>S: sample supply pressure
  D->>U: sample valve inlet pressure
  D->>C: sample chamber pressure
  D->>A: record displacement or force
  A-->>D: return response trace
  D->>D: compare pressure drop and rise time
```

## Learning path and bootcamp deliverable

Study in this order: fluid properties and pressure; control-volume mass/momentum/energy; Bernoulli and head loss; Reynolds/Mach and dimensional analysis; viscous pipe flow; boundary layers and drag; compressible filling and valve behavior. This sequence follows the MAEG3030 scope published by CUHK.[1]

**Mini-project / 小專題：** instrument one pneumatic gripper. Record supply pressure, pressure immediately downstream of the valve, chamber pressure, actuator displacement, and time stamps during repeated fill/hold/exhaust cycles. Plot pressure versus time and displacement versus time. Estimate tube/valve pressure drop and chamber pressure-rise time. Compare an isothermal mass-balance estimate with the measured trace; explain discrepancies using changing valve flow, leakage, temperature, or actuator volume change. State sensor range, sample rate, units, and uncertainty.

**Completion checklist / 完成檢核：**
- [ ] Derive continuity and distinguish gauge from absolute pressure.
- [ ] State Bernoulli assumptions and identify omitted head losses.
- [ ] Calculate Reynolds and Mach numbers with units.
- [ ] Select laminar, turbulent, or compressible models from flow conditions.
- [ ] Deliver the mini-project plot, calculations, sensor details, and model comparison.

## References

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK MAE Mechanical and Automation Engineering course descriptions"
[2]: https://webbook.nist.gov/chemistry/fluid/ "NIST Chemistry WebBook Thermophysical Properties of Fluid Systems"
[3]: https://royalsocietypublishing.org/rstl/article/doi/10.1098/rstl.1883.0029/119225/XXIX-An-experimental-investigation-of-the "Osborne Reynolds, experimental investigation of flow in channels, 1883"
[4]: https://www1.grc.nasa.gov/beginners-guide-to-aeronautics/bernoullis-equation/ "NASA Glenn Bernoulli’s Equation"
[5]: https://www1.grc.nasa.gov/beginners-guide-to-aeronautics/role-of-the-mach-number/ "NASA Glenn Role of the Mach Number"
[6]: https://ocw.mit.edu/courses/2-25-advanced-fluid-mechanics-fall-2013/ "MIT OpenCourseWare Advanced Fluid Mechanics, Fall 2013"
[7]: https://arxiv.org/pdf/2401.13669 "Sylvio R. Bistafa, 200 Years of the Navier-Stokes Equation"
