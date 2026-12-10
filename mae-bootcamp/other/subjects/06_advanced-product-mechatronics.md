# 06 Advanced Product Mechatronics

**Course purpose / 課程目的.** Design and validate a small product as one coupled mechanical, electrical, sensing, computation, and control system. The 12-week studio project is a benchtop geared-motor positioner with encoder feedback, a guarded moving arm, a microcontroller, and a documented test plan. The sequence follows the interdisciplinary and laboratory emphasis in MIT's 2.737 Mechatronics course and the component-to-system progression in William Bolton's *Mechatronics* [1] [2].

**Safety boundary / 安全範圍.** This is an educational low-voltage prototype, not a certified machine. Do not use mains voltage, expose moving pinch points, or treat a hobby microcontroller as a safety controller. IEC 60204-1:2016 specifies electrical-equipment requirements for machinery within its stated scope; use the current applicable standard and qualified review for real products [3].

## Learning outcomes / 學習成果

By the end, the learner can:

1. Convert a user need into measurable requirements, interfaces, and acceptance tests. / 把使用者需要轉成可量度的要求、介面與驗收測試。
2. Estimate actuator torque, speed, inertia, power, sensor range, ADC resolution, and sample timing with SI units. / 以 SI 單位估算致動器扭矩、速度、慣量、功率、感測範圍、ADC 解析度與取樣時間。
3. Design a safe low-voltage sensor-to-controller-to-actuator chain, including signal conditioning and driver selection. / 設計安全低壓的「感測器—控制器—致動器」鏈，並選擇訊號調理與驅動器。
4. Identify a simple plant model from data, implement a sampled feedback loop, and report its tracking error and limitations. / 從數據辨識簡單受控對象模型，實作取樣回授，並報告追蹤誤差及限制。
5. Integrate mechanical CAD, wiring, firmware, software, and verification evidence into a reproducible prototype. / 整合機械 CAD、接線、韌體、軟件與驗證證據，製成可重現原型。

**Prerequisites / 先修:** basic algebra, forces and moments, DC circuits, and beginner Python. Control theory and CAD are taught from working examples. MIT 2.737 assumes prior frequency-domain control and basic circuits; this self-study plan scaffolds those ideas rather than claiming equivalence to that graduate course [1].

## 12-week roadmap / 12 週路線

| Week | Focus and evidence / 主題及證據 |
|---|---|
| 1 | Product brief, user needs, measurable requirements, risk list; draw system boundary. / 產品簡介、可量度要求、風險清單及系統邊界圖。 |
| 2 | Mechanism and CAD: pivot arm, motor mount, stops, enclosure; check clearances and load path. / 機構與 CAD：擺臂、馬達座、限位及外殼；檢查間隙和受力路徑。 |
| 3 | Actuator sizing: torque-speed estimate, gear ratio, stall-current margin; choose a low-voltage geared motor. / 致動器選型：估算扭矩—轉速、齒輪比及堵轉電流裕度。 |
| 4 | Sensor selection and calibration: potentiometer or incremental encoder; record repeatability and noise. / 感測器選擇及校準：電位器或增量編碼器；記錄重複性與雜訊。 |
| 5 | Electronics: supply, motor driver, flyback/current path, grounding, connector map; review before power-on. / 電子：電源、馬達驅動、電流回路、接地及接頭表；上電前互查。 |
| 6 | Embedded I/O: ADC, digital input, PWM, serial log; verify voltage limits and pin mapping. / 嵌入式 I/O：ADC、數碼輸入、PWM、序列記錄；核對電壓上限與腳位。 |
| 7 | Plant model: step response, first-order approximation, time constant, saturation. / 受控對象模型：階躍響應、一階近似、時間常數與飽和。 |
| 8 | Feedback: proportional control, deadband, output limits, sample-time measurement. / 回授：比例控制、死區、輸出限制及取樣時間量度。 |
| 9 | Integration: mechanical assembly, cable routing, guard, homing and fault states. / 整合：機械裝配、走線、防護罩、歸零及故障狀態。 |
| 10 | Verification: repeat tests at three setpoints; quantify error, settling, and failure response. / 驗證：三個目標位置重複測試；量化誤差、穩定時間及故障反應。 |
| 11 | Design iteration: fix the largest measured cause; repeat the same test protocol. / 設計迭代：修正最大已量測誤差來源，再按相同流程測試。 |
| 12 | Final demonstration and dossier: CAD, schematic, firmware, data, risk controls, and lessons. / 最終示範及檔案：CAD、電路圖、韌體、數據、風險控制與反思。 |

MIT's 2014 2.737 labs progress through real-time control, analog feedback, electronic scale instrumentation, and brushless motor control. The roadmap adapts that progression to a single accessible product build [1] [4].

## 5 mental models / 五個心智模型 (5MM)

### MM1 — Mechatronics is co-design, not component stacking
A product's behavior emerges at interfaces: mechanical compliance changes sensor readings; supply droop changes motor torque; computation delay changes stability. Define interfaces early: units, voltage levels, update rates, mounting datums, and failure states. NIST describes cyber-physical systems as interacting digital, analog, physical, and human components engineered through integrated physics and logic [5].

**Worked number.** A 12 V motor drawing 0.8 A at a chosen operating point takes electrical input power `P = VI = 12 × 0.8 = 9.6 W`. This is not shaft output power: motor and driver losses make mechanical output lower. Measure current and speed under load rather than equating rated voltage with useful torque.

### MM2 — Measurement is a model plus uncertainty
A sensor never reports the physical quantity directly. A calibration model maps raw counts to units, and uncertainty includes quantization, noise, alignment, and repeatability. An Arduino Uno example uses a 10-bit ADC over 0–5 V: its code range is 0–1023 and nominal step is `5/1024 ≈ 4.88 mV` [6]. That step is not a guarantee of absolute accuracy.

**Worked number.** A 10-bit ADC spanning 0–5 V gives nominal voltage quantum `q = 5/1024 = 0.0048828 V`. At a 2.50 V input, the ideal code is approximately `2.50/5 × 1023 = 511.5`; real conversion includes reference and noise errors.

### MM3 — Actuators need energy, current, and thermal paths
A motor driver switches current; the microcontroller pin does not supply motor power. For a rotating load, `τ = Jα + τ_load`, while mechanical power is `P_mech = τω`. Check startup/stall current against the driver, wiring, supply, and thermal limits. Include a physical stop and a safe disabled state in the design.

**Worked number.** A 0.020 kg·m² arm assembly accelerating at 2 rad/s² needs `Jα = 0.040 N·m` before friction and external load. A 2:1 ideal reduction halves required motor torque in this simplified estimate, but halves output speed; actual gear losses increase required input torque.

### MM4 — Feedback quality depends on the full loop
For a sampled controller, sensor calibration, actuator saturation, loop timing, and plant dynamics all affect the result. A proportional controller is `u[k] = sat(Kp(r[k] − y[k]))`. Large `Kp` can reduce error but amplify noise or excite unmodelled dynamics. Measure overshoot, settling, and steady-state error rather than judging a plot by appearance.

**Worked number.** For a first-order response `y(t)=1−e^(−t/τ)`, `τ=0.40 s` gives `y(τ)=0.632` of the final change. At `t=1.20 s = 3τ`, the response is `1−e^(−3)=0.950` or 95.0%.

### MM5 — Verification closes the design loop
Requirements become tests with conditions, instruments, thresholds, and recorded results. Change one major factor at a time where practical. Retain raw data, firmware version, wiring revision, and test date so another person can reproduce the outcome. The CPS Framework at NIST explicitly treats conceptualization, realization, and assurance as linked engineering facets [5].

**Worked number.** If an arm target is 30.0° and the measured final position is 28.4°, absolute error is `|30.0−28.4| = 1.6°`; percent-of-target error is `1.6/30.0 × 100 = 5.33%`. State which metric is used in the acceptance criterion.

## 3 design disagreements / 三個設計分歧 (3DG)

### DG1 — Open-loop command or closed-loop feedback?
**Open-loop case:** fewer sensors and less tuning; suitable when load and supply remain predictable. **Closed-loop case:** corrects disturbance and component variation, but depends on sensor quality, timing, and stability analysis. Åström and Murray's *Feedback Systems* (2008) develops feedback as a way to shape system behavior and manage uncertainty, while also emphasizing loop stability and performance trade-offs [7]. **Decision:** use closed-loop position control for the arm because the load can vary; use open-loop PWM only for initial motor characterization.

### DG2 — More mechanical precision or more calibration?
**Precision-first case:** stiff mounts, accurate bearings, and low backlash can reduce repeatability error at the source. **Calibration-first case:** software compensation can be cheaper and can correct repeatable systematic error. Calibration cannot remove random backlash, wear, or changing loads. Bolton's 7th edition treats sensors, signal conditioning, actuation, system models, and feedback within one mechatronics text [2]. **Decision:** reduce mechanical play first, then calibrate residual systematic offset; record both before and after.

### DG3 — One general-purpose computer or separated controller layers?
**Single-board computer case:** easier high-level interface, data logging, and networking. **Microcontroller case:** direct deterministic I/O and simpler real-time loop; keep supervisory functions on a host if needed. NIST's CPS framework highlights timing, boundaries, data, composition, and lifecycle concerns rather than treating computation as a single undifferentiated block [5]. **Decision:** keep the safety-relevant motion stop and sampled actuator loop local; let a host display logs and setpoints. A hobby controller is not a certified safety controller.

## 10 deep questions / 十個深度問題 (10Q)

1. What measurable user need does the positioner satisfy, and how will the test reveal failure? / 產品滿足哪個可量度需要？測試如何揭示失敗？
2. Which mechanical load dominates the required motor torque: inertia, gravity, friction, or contact force? Show the free-body diagram. / 哪種負載主導馬達扭矩？畫出受力圖並列出假設。
3. How does a sensor's range and resolution constrain the smallest detectable angle? / 感測器量程與解析度如何限制可辨識的最小角度？
4. Why must motor current flow through a driver rather than a GPIO pin? / 為何馬達電流必須經驅動器，而非 GPIO 腳位？
5. What calibration data distinguish offset error from scale-factor error? / 哪些校準數據可分辨零位誤差與比例誤差？
6. How would a doubled sample interval change the discrete controller's response and fault-detection delay? / 取樣間隔加倍會如何改變離散控制器響應與故障偵測延遲？
7. When can raising proportional gain make a real mechanism less safe or less accurate? / 何時提高比例增益反而降低安全性或準確度？
8. How can you tell whether measured overshoot comes from controller tuning, sensor filtering, backlash, or flexible structure? / 如何判斷超越量來自控制器、感測濾波、背隙或結構柔性？
9. Which single test would best demonstrate that the prototype returns to a safe state after sensor disconnection? / 哪個測試最能證明感測器斷線後原型會進入安全狀態？
10. What evidence is required before claiming the design meets its angle, repeatability, and response-time requirements? / 要宣稱設計符合角度、重複性與響應時間要求，需要甚麼證據？

## 5 deep dives / 五個深度解析 (5DD)

### DD1 — Requirements become interfaces
**English.** A requirement such as “move to 30 degrees” is incomplete until it names tolerance, load, approach direction, settling criterion, and measurement method. Interface definitions connect that requirement to mechanism geometry, sensor scale, control units, and test fixtures. Maintain one source of truth for units and sign conventions; a positive encoder count must mean the same direction as positive commanded torque.

**中文。** 「移到 30 度」並非完整要求，還要列明公差、負載、接近方向、穩定判準及量度方法。介面定義把要求連到機構幾何、感測器比例、控制單位與測試夾具。單位及正負方向要一致；編碼器正計數應與正扭矩命令代表同一方向。

### DD2 — Sensor calibration and resolution
**English.** For a linear sensor model `θ = aN + b`, use calibration points spanning the working range to estimate slope `a` and offset `b`. Repeated readings at each reference angle estimate repeatability. A 10-bit ADC on an Uno has nominal 0–1023 codes over its configured reference range; it does not imply 1024 equally accurate physical measurements [6]. Keep the reference voltage stable, avoid floating inputs, and report the residuals of the fitted calibration.

**中文。** 線性感測模型 `θ = aN + b` 可用涵蓋工作範圍的校準點估算斜率 `a` 及偏移 `b`。每個角度重複讀數可估算重複性。Uno 的 10 位 ADC 在設定參考範圍內名義上輸出 0–1023；這不代表 1024 個實際量值都同樣準確 [6]。保持參考電壓穩定，避免浮接輸入，並報告校準殘差。

### DD3 — Sampling is part of the physical design
**English.** A controller only sees measurements at sample instants. The zero-order hold keeps a command between updates. If sampling is too slow relative to the plant, delay and aliasing can hide motion or destabilize the loop. Select the interval from the plant time scale, then measure actual jitter under logging and communications load. Do not claim hard real-time behavior from a desktop script without timing evidence.

**中文。** 控制器只在取樣時刻讀到量測值，零階保持器則在更新之間維持命令。若取樣相對受控對象太慢，延遲與混疊會掩蓋動態或令迴路不穩。先按受控對象時間尺度選擇間隔，再在記錄與通訊負載下量度實際抖動。未有時序證據，不應宣稱桌面程式具硬即時能力。

### DD4 — PWM is a switching command, not a motor supply
**English.** Arduino documents `analogWrite()` as producing a pulse-width-modulated rectangular signal; supported pins and behavior depend on the board [8]. Duty cycle changes average applied voltage in a suitable driver circuit, but motor inductance, back EMF, load, and driver losses determine current and speed. A motor must use a correctly rated driver and supply. Never connect a motor directly to a logic pin.

**中文。** Arduino 說明 `analogWrite()` 會輸出脈寬調變方波；支援腳位和行為取決於開發板 [8]。在合適驅動電路中，佔空比改變平均施加電壓，但電流與速度還取決於馬達電感、反電動勢、負載及驅動損耗。馬達必須接額定合適的驅動器與電源，不能直接接邏輯腳位。

### DD5 — Safety and verification are product features
**English.** A safe design anticipates foreseeable faults: jammed mechanism, disconnected sensor, reset during movement, overheated driver, and power interruption. Separate ordinary functional control from protective measures such as a physical stop, guarded mechanism, current limit, and power isolation. IEC 60204-1:2016 covers electrical, electronic, and programmable electronic equipment for machinery within its described scope and includes provisions concerning drive systems and emergency stop [3]. A class prototype does not demonstrate compliance.

**中文。** 安全設計要預想可預見故障：機構卡死、感測器斷線、移動時重設、驅動器過熱及電源中斷。一般功能控制與保護措施要分清，例如實體限位、防護罩、限流及電源隔離。IEC 60204-1:2016 涵蓋其範圍內機械的電氣、電子及可程式電子設備，並包含驅動系統與急停相關要求 [3]。課堂原型不能證明符合標準。

## 10 worked solutions / 十個解題示範 (10SL)

Each Python block is standalone and uses only the Python 3 standard library. / 每段程式均可獨立以 Python 3 執行，只用標準函式庫。

### SL1 — ADC code to voltage
For a 10-bit Uno example, convert code 512 over 5.0 V with 1023 as the maximum code. This follows Arduino's documented Uno range [6]. / 以 Arduino 文件的 Uno 例子，將 512 碼換算為 5.0 V 範圍內電壓。

```python
bits, vref, code = 10, 5.0, 512
voltage = code * vref / ((1 << bits) - 1)
print(f"{voltage:.4f} V")
```

Expected / 預期: `2.5024 V`. Real ADC reference and linearity errors remain outside this ideal conversion.

### SL2 — PWM duty ratio
A requested 40% duty cycle on a 0–255 command maps to a rounded command of 102. / 0–255 PWM 命令的 40% 佔空比約為 102。

```python
fraction = 0.40
maximum = 255
command = round(fraction * maximum)
print(command, command / maximum)
```

Expected / 預期: `102 0.4`. Arduino documents `analogWrite()` as PWM on supported pins; it is not a true analog voltage on ordinary PWM pins [8].

### SL3 — Torque for angular acceleration
For `J = 0.020 kg·m²` and `α = 2 rad/s²`, ignore friction and gravity for the inertial term. / 忽略摩擦與重力，計算慣性扭矩。

```python
inertia = 0.020
alpha = 2.0
torque = inertia * alpha
print(f"{torque:.3f} N m")
```

Expected / 預期: `0.040 N m`. Add external load and losses before selecting a motor.

### SL4 — Rotational mechanical power
At `τ = 0.040 N·m` and `ω = 5 rad/s`, compute shaft power `P = τω`. / 計算軸功率 `P = τω`。

```python
torque = 0.040
omega = 5.0
power = torque * omega
print(f"{power:.3f} W")
```

Expected / 預期: `0.200 W`. Electrical input must be greater when conversion losses are present.

### SL5 — First-order time constant from a step response
A measured response reaches 63.2% of its final change at 0.40 s. For a first-order model, that time is `τ`. / 一階系統達最終變化 63.2% 的時間即時間常數。

```python
import math
response_fraction = 0.632
measured_time_s = 0.40
estimated_tau = measured_time_s
model_fraction_at_tau = 1 - math.exp(-1)
print(f"tau={estimated_tau:.2f} s, model={model_fraction_at_tau:.3f}")
```

Expected / 預期: `tau=0.40 s, model=0.632`.

### SL6 — Encoder counts to angle
A 600-count-per-revolution encoder reports 150 counts over one quarter turn. / 600 計數每轉的編碼器，150 計數代表四分之一轉。

```python
counts = 150
counts_per_rev = 600
angle_deg = counts / counts_per_rev * 360
print(f"{angle_deg:.1f} deg")
```

Expected / 預期: `90.0 deg`. Confirm whether the manufacturer's count rating includes quadrature multiplication.

### SL7 — Proportional control command
With `Kp = 3.0 PWM-counts/degree`, target `30°`, and measured `24°`, calculate the unsaturated command. / 按比例控制計算未飽和 PWM 命令。

```python
kp = 3.0
error_deg = 30.0 - 24.0
u = kp * error_deg
print(f"error={error_deg:.1f} deg, command={u:.1f}")
```

Expected / 預期: `error=6.0 deg, command=18.0`. A real output must be saturated to the valid driver range and tested for stability.

### SL8 — Steady-state tracking error
The target is `30.0°`; the mean of five final readings is `29.2°`. / 目標角為 30.0°，五次最終讀數平均為 29.2°。

```python
target = 30.0
readings = [29.1, 29.3, 29.2, 29.0, 29.4]
mean = sum(readings) / len(readings)
error = target - mean
print(f"mean={mean:.2f} deg, error={error:.2f} deg")
```

Expected / 預期: `mean=29.20 deg, error=0.80 deg`. Report scatter separately from mean bias.

### SL9 — RC low-pass cutoff
For `R = 10 kΩ` and `C = 10 μF`, `fc = 1/(2πRC)`. / 計算一階 RC 低通截止頻率。

```python
import math
r_ohm = 10_000
c_f = 10e-6
fc_hz = 1 / (2 * math.pi * r_ohm * c_f)
print(f"{fc_hz:.2f} Hz")
```

Expected / 預期: `1.59 Hz`. Check that filtering does not add unacceptable feedback delay.

### SL10 — Verification pass/fail
Requirement: absolute final angle error no greater than 2.0°. The measured values are 29.1°, 29.4°, and 28.8° for a 30° target. / 驗收要求：最終角度絕對誤差不大於 2.0°。

```python
target_deg = 30.0
limit_deg = 2.0
measurements_deg = [29.1, 29.4, 28.8]
errors = [abs(target_deg - value) for value in measurements_deg]
passed = all(error <= limit_deg for error in errors)
print("errors:", errors, "PASS" if passed else "FAIL")
```

Expected / 預期: errors `[0.9, 0.6, 1.2] PASS`. This verifies only the stated angle criterion under the stated test conditions.

## Five course-specific diagrams / 五張本課專屬圖 (5MR)

### MR1 — Product system boundary and interfaces
```mermaid
flowchart LR
    User[User setpoint] --> Host[Host logger and UI]
    Host --> MCU[Microcontroller]
    Sensor[Encoder or potentiometer] -->|angle feedback| MCU
    MCU -->|PWM and direction| Driver[Motor driver]
    Supply[Low-voltage supply] --> Driver
    Driver --> Motor[Geared motor]
    Motor --> Arm[Guarded pivot arm]
    Arm --> Sensor
    Stop[Physical stop and power isolation] -. protection .-> Arm
```

### MR2 — Requirements-to-test trace
```mermaid
flowchart TD
    Need[User need: position arm] --> Req[Requirement: reach target angle]
    Req --> Metric[Metric: absolute final angle error]
    Metric --> Fixture[Reference angle and test fixture]
    Fixture --> Run[Run 3 setpoints and 5 repeats]
    Run --> Data[Save raw readings and firmware version]
    Data --> Gate{Every error within limit?}
    Gate -->|Yes| Accept[Accept this criterion]
    Gate -->|No| Diagnose[Find dominant error source]
    Diagnose --> Design[Change one design factor]
    Design --> Run
```

### MR3 — Sampled feedback and fault response
```mermaid
stateDiagram-v2
    [*] --> Disabled
    Disabled --> Homing: enable after inspection
    Homing --> Tracking: valid sensor and limit clear
    Tracking --> Tracking: sample, calculate error, update PWM
    Tracking --> Fault: sensor invalid or timeout
    Homing --> Fault: homing timeout
    Fault --> Disabled: remove drive and acknowledge
    Tracking --> Disabled: stop requested
    Disabled --> [*]
```

### MR4 — Sensor-to-angle calibration
```mermaid
flowchart LR
    Ref[Reference angle in degrees] --> Measure[Collect ADC counts]
    Measure --> Repeat[Repeat at each angle]
    Repeat --> Fit[Fit angle = slope × count + offset]
    Fit --> Residual[Compute residual and repeatability]
    Residual --> Decision{Error acceptable across range?}
    Decision -->|Yes| Store[Version calibration constants]
    Decision -->|No| Inspect[Check mounting, range, wiring, noise]
    Inspect --> Measure
```

### MR5 — Prototype build and assurance gates
```mermaid
flowchart TD
    CAD[CAD and load estimate] --> Review1{Clearance and torque check}
    Review1 -->|Pass| Circuit[Driver and sensor schematic]
    Review1 -->|Fail| CAD
    Circuit --> Review2{Voltage and current review}
    Review2 -->|Pass| Firmware[Sampled controller and fault state]
    Review2 -->|Fail| Circuit
    Firmware --> Bench[Bench test with guarded mechanism]
    Bench --> Verify{Requirements pass?}
    Verify -->|Pass| Demo[Demonstrate and archive evidence]
    Verify -->|Fail| Iterate[Correct measured failure]
    Iterate --> CAD
```

## Weekly progress record / 每週進度記錄

| Week | Date completed | Evidence link or filename | Status |
|---|---|---|---|
| 1 |  |  | Not started |
| 2 |  |  | Not started |
| 3 |  |  | Not started |
| 4 |  |  | Not started |
| 5 |  |  | Not started |
| 6 |  |  | Not started |
| 7 |  |  | Not started |
| 8 |  |  | Not started |
| 9 |  |  | Not started |
| 10 |  |  | Not started |
| 11 |  |  | Not started |
| 12 |  |  | Not started |

## Final deliverable / 最終交付物

Submit a concise engineering dossier with: (1) one-page need statement and requirements-to-test trace; (2) dimensioned CAD and assembly photographs; (3) schematic, connector/pin map, and power budget; (4) calibration data and fitted equation; (5) firmware plus a Python analysis script; (6) test data for at least three setpoints and five repeats; (7) measured tracking error, settling time, and sample interval; (8) a fault-response demonstration; and (9) risk controls and known limitations. Include units and revision identifiers on every drawing and data file.

## 10-question answer key / 十題答案要點

1. State an observable function, numeric tolerance, operating load, and pass/fail procedure. A user need without an observable test cannot be verified. / 寫出可觀察功能、數值公差、負載與判定程序。
2. Draw the mechanism free-body diagram. Use `τ = Jα` for inertia, then add gravity and friction torques with consistent signs. / 先用 `τ = Jα` 計慣性，再按一致正負號加入重力與摩擦。
3. Convert sensor counts per degree or ADC volts per degree. Include noise and repeatability; nominal quantization alone is insufficient. / 換算每度計數或每度電壓，並計入雜訊和重複性。
4. GPIO pins are logic interfaces. A motor's current exceeds their intended drive capability and inductive switching needs a suitable driver path. / GPIO 是邏輯介面；馬達電流與感性負載需合適驅動回路。
5. Fit offset and slope from multiple known reference values. A constant residual pattern indicates model inadequacy; repeated spread estimates repeatability. / 以多個已知基準值擬合偏移與斜率，並用重複讀數估算離散程度。
6. Larger interval means fewer corrections and longer detection delay. It may also increase phase lag; remeasure stability and response. / 間隔變大會減少修正、延長偵測延遲並可能增加相位延遲。
7. High gain can cause saturation, oscillation, noise amplification, and high motor heating. / 高增益可造成飽和、振盪、雜訊放大及馬達發熱。
8. Compare open-loop step data, raw and filtered sensor traces, motor command, and mechanical deflection. Isolate one cause at a time. / 對照開迴路階躍、原始與濾波數據、馬達命令和結構變形。
9. Disconnect the sensor with the arm unloaded and guarded. Confirm timeout detection, drive disable, and manual recovery procedure. / 在無負載及有防護下拔除感測器，確認逾時偵測、停驅動及復原程序。
10. Preserve calibrated measurement records, test conditions, repeated trials, firmware/build revisions, and uncertainty statement. / 保存校準量測、測試條件、重複試驗、韌體版本及不確定度說明。

## References

[1]: https://ocw.mit.edu/courses/2-737-mechatronics-fall-2014/pages/syllabus/ "MIT OpenCourseWare 2.737 Mechatronics syllabus"
[2]: https://www.pearson.com/en-gb/subject-catalog/p/mechatronics-electronic-control-systems-in-mechanical-and-electrical-engineering/P200000003775 "William Bolton, Mechatronics, seventh edition"
[3]: https://webstore.iec.ch/en/publication/26037 "IEC 60204-1 Safety of machinery electrical equipment"
[4]: https://ocw.mit.edu/courses/2-737-mechatronics-fall-2014/pages/labs/ "MIT OpenCourseWare 2.737 laboratory assignments"
[5]: https://www.nist.gov/programs-projects/cyber-physical-systems-and-internet-things-foundations "NIST Cyber-Physical Systems and Internet of Things Foundations"
[6]: https://docs.arduino.cc/language-reference/en/functions/analog-io/analogRead/ "Arduino analogRead language reference"
[7]: https://fbsbook.org/ "Karl J. Åström and Richard M. Murray, Feedback Systems, 2008"
[8]: https://docs.arduino.cc/language-reference/en/functions/analog-io/analogWrite/ "Arduino analogWrite language reference"
