# MAEG4040 Mechatronic Systems

**Phase 2 | Priority: ⭐⭐⭐⭐⭐**  
**Course identity:** CUHK MAEG4040 / ESTR4414, Mechatronic Systems. CUHK lists it as a depth elective in the 2024–25 MAEG course list; the list says its titles are for reference and detailed requirements belong to the student handbook. [1]  
**Bootcamp role:** Integrate the 3R arm, soft gripper, sensors, embedded controller, actuator electronics, and supervisory state machine into a tested robotic cell. This guide is a project-oriented companion, not a substitute for the official syllabus.

## Learning outcomes / 學習成果

By the end, you can define measurable system requirements; partition the design across mechanics, electronics, firmware, and control; model sensor–actuator paths; choose sample periods and interfaces; implement a safe state machine; quantify uncertainty and timing; and verify behavior through staged commissioning.

完成後，你應能制定可量度的系統需求；劃分機械、電子、韌體及控制責任；建立感測器至致動器的模型；選擇取樣週期與介面；實作安全狀態機；量化量測不確定度與時序；並以分階段測試驗證系統。

## 5 core mental models / 五個核心心智模型

### 1. Concurrent design is a dependency problem

An actuator choice constrains supply voltage, driver current, thermal path, mounting, and controller limits. Record these as coupled decisions before detailed design. For example, a 12 V DC motor drawing 1.8 A at a test point requires at least 21.6 W electrical input at that operating point, before driver and wiring losses: \(P=VI=12\times1.8\). Do not size the supply from nominal voltage alone. Systems engineering practice makes interfaces and requirements explicit; the V-model in Figure 1 maps each decomposition decision to a verification activity.

致動器選擇會限制電源電壓、驅動器電流、散熱、安裝和控制器上限。設計初期要把這些相依決策一併記錄。例如，12 V 直流馬達在測試點抽取 1.8 A，該點的電功率至少為 21.6 W，尚未計入驅動器和導線損耗：\(P=VI=12\times1.8\)。不能只憑額定電壓選電源。系統工程要求明確列出需求和介面；圖 1 把設計分解與驗證活動連起來。

### 2. Energy flow and information flow are separate paths

A robot transfers energy from supply through driver and motor into motion; it transfers information from encoder, pressure sensor, and limit switch through sampling and computation to the command. A correct energy path does not guarantee a trustworthy measurement path. For an encoder with 1024 counts/revolution on a 3:1 reduction, one output revolution corresponds to 3072 counts, or \(2\pi/3072=0.002045\) rad/count. This is quantization resolution, not absolute accuracy.

機械人沿電源、驅動器和馬達傳遞能量；編碼器、壓力感測器和限位開關則沿取樣與運算路徑傳遞資訊。能量路徑正常，不代表量測可信。若編碼器每轉 1024 計數，減速比為 3:1，輸出軸每轉有 3072 計數，即 \(2\pi/3072=0.002045\) rad/count。這是量化解析度，不是絕對準確度。

### 3. Control is hierarchical because timescales differ

A motor-current loop, joint-position loop, and grasp supervisor solve different problems at different rates. The inner loop must settle faster than its outer loop; otherwise the outer loop commands a plant whose response is still changing. A useful starting architecture is current at 1 kHz, joint position at 100 Hz, and grasp supervision at 10 Hz, then validate against actuator bandwidth and measured execution time. These are design targets for the worked project, not universal prescriptions.

控制採用分層架構，因為電流迴路、關節位置迴路和抓取監督器處理不同問題，更新速率也不同。內迴路應比外迴路快，否則外迴路面對的被控對象仍在變化。可先把電流迴路設為 1 kHz、關節位置迴路設為 100 Hz、抓取監督器設為 10 Hz，再按致動器頻寬和實測執行時間驗證。這些是本例設計目標，不是通用規定。數位控制取樣與計算延遲是控制器設計的一部分。[2]

### 4. Timing is part of correctness

A periodic task with period \(T_s=10\) ms has a 100 Hz update rate. If computation, communication, and scheduling occasionally exceed 10 ms, the controller misses deadlines even when its equations are correct. Log timestamps and worst-case execution time, not only average loop rate. A deadline that protects a collision boundary is a hard constraint; a delayed dashboard update is usually soft real-time.

時序是正確性的一部分。週期 \(T_s=10\) ms 對應 100 Hz 更新率。若運算、通訊和排程偶爾超過 10 ms，即使方程正確，控制器仍會錯過期限。記錄時間戳和最壞執行時間，不只記錄平均迴圈頻率。避免碰撞的期限屬硬性限制；儀表板延遲更新通常屬軟即時。

### 5. Interfaces reduce integration ambiguity

Define a sensor interface with units, range, update rate, filtering, timeout, and fault value. Define an actuator interface with command units, saturation, enable behavior, and safe shutdown. For a 0–10 bar pressure sensor mapped to 0.5–4.5 V, linear conversion is \(p=2.5(V-0.5)\) bar; at 2.1 V, \(p=4.0\) bar. The interface also specifies what firmware does when voltage falls outside the calibrated range.

介面規格應列出感測器單位、量程、更新率、濾波、逾時和故障值。致動器介面則列出命令單位、飽和、使能行為和安全停機方式。若 0–10 bar 感測器輸出 0.5–4.5 V，線性換算為 \(p=2.5(V-0.5)\) bar；輸入 2.1 V 時，壓力為 4.0 bar。介面也要定義電壓超出校準範圍時韌體如何處理。

## 3 design disagreements / 三個設計分歧

### A. Model-first verification or prototype-first learning?

**Model-first:** Use a plant model and simulation to expose instability, saturation, and unsafe operating regions before applying power. Åström and Wittenmark’s *Computer-Controlled Systems* (2011 Dover edition) develops sampled-data control as a first-class design problem. Franklin, Powell, and Emami-Naeini’s *Feedback Control of Dynamic Systems* (2019, 8th edition) provides a complementary feedback-design treatment. [2] [4] **Prototype-first:** Novel soft grippers have hysteresis, compliance, and contact behavior that simple models may omit; early low-energy experiments identify these unknowns. **Resolution:** model what is already characterized, prototype the uncertain contact mechanics at limited energy, then update and validate the model. This is a sequencing decision tied to uncertainty and hazard, not a universal contest between simulation and hardware.

**先建模驗證：**先用被控對象模型與模擬找出不穩定、飽和和危險區，再接通功率。Åström 與 Wittenmark 的《Computer-Controlled Systems》把取樣資料控制視為設計核心。**先做原型：**新型軟夾爪可能有遲滯、柔順性和接觸效應，簡化模型容易漏掉；低能量實驗可先辨識未知行為。**折衷：**已知部分先建模，未知接觸機制以限能原型測試，再更新模型。這是依不確定度和危害安排先後，不是模擬與實物的普遍二選一。[2]

### B. Centralized or distributed control?

**Centralized:** One MCU simplifies shared state, synchronization, and debugging for a small arm. Its failure can disable the whole cell, and wiring grows with sensors. **Distributed:** Local nodes can close fast loops near actuators and isolate wiring, but introduce clock, network, configuration, and fault-diagnosis problems. CAN provides serial communication for distributed control applications. ISO 11898-1:2024 specifies the CAN data-link layer and physical coding sublayer; it is the published current edition, while the 2015 edition is withdrawn. A bus protocol does not itself guarantee end-to-end deadlines or functional safety. [3] **Resolution:** keep the prototype centralized until measured timing, wiring, or fault-containment needs justify distribution; partition only behind documented messages and watchdog behavior.

**集中式：**單一 MCU 對小型手臂較易共享狀態、同步和除錯，但 MCU 故障會令整個工作站失效，感測器增加時線束也會增長。**分散式：**本地節點可在致動器附近閉合快速迴路並簡化長線，但會增加時鐘、網路、配置和故障診斷問題。CAN 支援分散式即時控制的序列資料交換；ISO 11898-1:2024 是現行版本，2015 版頁面已標示撤銷。匯流排協定本身不保證端到端期限或功能安全。[3] **折衷：**原型先採集中式；只有量測證明時序、配線或故障隔離有需要時才拆分，並先定義訊息和看門狗行為。

### C. Domain-specialist depth or systems-level breadth?

**Specialist-first:** Motor, power-electronics, and control expertise determines whether a subsystem can meet torque, thermal, and stability limits. **Systems-first:** Integration failures often arise from contradictory requirements, unspecified ownership, and untested interfaces. **Resolution:** use a systems-level interface and hazard review to reveal where specialist analysis is needed; do not use a systems diagram as a substitute for motor thermal calculations or control analysis.

**先深耕專業：**馬達、電力電子和控制專業決定子系統能否符合扭矩、熱和穩定度限制。**先看系統：**整合失敗常由需求互相矛盾、責任不明和介面未測試引起。**折衷：**先做系統介面與危害審查，據此指出需要專業分析的位置；系統圖不能取代馬達熱計算或控制分析。

## 10 questions / 十個深度問題

1. Why must motor stall current shape driver and supply selection? / 為何馬達堵轉電流會左右驅動器和電源選型？
2. How do encoder counts, gear ratio, backlash, and compliance affect output-position uncertainty? / 編碼器計數、減速比、背隙和柔順性如何影響輸出位置不確定度？
3. Derive the pressure conversion for a 0.5–4.5 V sensor over 0–10 bar. / 推導 0–10 bar、0.5–4.5 V 感測器的換算式。
4. What evidence justifies a 100 Hz outer position loop with a 1 kHz current loop? / 什麼證據支持 1 kHz 電流迴路配 100 Hz 位置迴路？
5. Which task in a grasping cell is hard real-time, and what is its deadline evidence? / 抓取工作站哪項任務屬硬即時？期限依據為何？
6. When does a digital low-pass filter reduce noise but add unacceptable phase lag? / 數位低通濾波何時能降噪，卻加入不可接受的相位延遲？
7. How does the state machine prevent a stale pressure reading from causing a squeeze? / 狀態機如何防止過期壓力讀數觸發夾緊？
8. What failure modes require a physical interlock rather than software alone? / 哪些故障需要實體互鎖，而不能只靠軟體？
9. Which measured constraint would justify moving from one MCU to distributed nodes? / 哪一項實測限制足以支持由單一 MCU 改為分散式節點？
10. Which arm–gripper decisions must be concurrent, and which can be sequenced after interface freeze? / 手臂與夾爪哪些決策必須同步，哪些可在介面凍結後依序處理？

## 5 deep dives / 五個中英對照深入概念

### 1. Sampled feedback and delay

A controller observes \(y[k]=y(kT_s)\), computes \(u[k]\), and holds that output until the next update. The zero-order hold and computation delay change the closed-loop response. The Nyquist sampling condition says a band-limited signal with highest frequency \(f_{max}\) requires sampling above \(2f_{max}\) for ideal reconstruction; it is not a sufficient rule for stable control. Control design must also account for phase margin, sensor filtering, actuator bandwidth, and worst-case delay. Åström and Wittenmark treat computer-controlled systems through this sampled-data lens in the 2011 Dover edition. Franklin, Powell, and Emami-Naeini’s 2019 eighth edition develops complementary feedback-design methods. [2] [4]

控制器只在離散時刻觀察 \(y[k]=y(kT_s)\)，算出 \(u[k]\)，並把輸出保持到下次更新。零階保持和運算延遲會改變閉迴路響應。Nyquist 取樣條件指出，若頻寬受限訊號最高頻率為 \(f_{max}\)，理想重建需以高於 \(2f_{max}\) 的速率取樣；這不是穩定控制的充分條件。控制設計還要考慮相位裕度、感測器濾波、致動器頻寬和最壞延遲。Åström 與 Wittenmark 以取樣資料觀點處理電腦控制系統。[2]

### 2. Sensor calibration and uncertainty

Calibration maps an electrical reading to a physical quantity using known references. For the worked pressure sensor, \(p=2.5(V-0.5)\) bar. If voltage measurement uncertainty is ±0.01 V and calibration is linear, propagated pressure uncertainty from voltage alone is \(2.5\times0.01=0.025\) bar. This excludes reference, drift, and nonlinearity errors. Report the measurement range, calibration date, and uncertainty rather than presenting display resolution as accuracy.

校準以已知參考值把電訊號映射為物理量。本例壓力感測器為 \(p=2.5(V-0.5)\) bar。若電壓量測不確定度為 ±0.01 V，線性傳遞後單由電壓造成的壓力不確定度為 \(2.5\times0.01=0.025\) bar，尚未包括參考標準、漂移和非線性誤差。應列出量程、校準日期和不確定度，不能把顯示解析度當準確度。

### 3. Saturation, anti-windup, and actuator limits

A PI controller computes \(u=K_pe+K_i\int e\,dt\). If a motor command saturates at ±1.0 normalized duty while the integral continues accumulating, the controller may overshoot after the error changes sign. A basic clamp freezes integration when saturation and error push further into saturation; back-calculation feeds the difference between saturated and unsaturated commands into the integrator. The hardware current and thermal limits must also bound the command.

PI 控制器計算 \(u=K_pe+K_i\int e\,dt\)。若馬達命令飽和在 ±1.0 正規化佔空比，而積分項仍累加，誤差反向後可能嚴重超越。簡單積分鉗位會在飽和且誤差仍推向飽和時凍結積分；回算法則把飽和與未飽和命令的差值回饋至積分器。命令還必須受硬體電流和溫度上限約束。

### 4. Supervisory state machines and safety

A state machine makes allowed transitions explicit: approach, contact, grasp, lift, release, fault. Each transition has a guard based on fresh measurements and each state defines outputs. A timeout must move the system to a defined safe state rather than waiting indefinitely. A software fault state is not an energy-isolating device; emergency stop and power isolation need suitable hardware implementation and risk assessment.

狀態機把允許的轉移明確化：接近、接觸、夾持、抬升、釋放和故障。每個轉移都由新鮮量測作為條件，每個狀態都定義輸出。逾時必須轉至明確安全狀態，不能無限等待。軟體故障狀態不是隔離能量的裝置；緊急停止和電源隔離須依風險評估採用合適硬體。

### 5. Integration is verified at interfaces

A subsystem passes its bench test only under stated boundary conditions. Verify the pressure sensor with a calibrated pressure reference; verify the motor driver with a current-limited supply and unloaded motor; verify the arm encoder direction at low speed; then test the combined sequence with a payload and guarded workspace. For networked nodes, ISO 11898-1 describes CAN data-link behavior, but message freshness, node timeout, and safe fallback remain application responsibilities. [3]

子系統只有在明確邊界條件下通過台架測試才算驗證。以校準壓力參考器驗證壓力感測器；以限流電源和空載馬達驗證驅動器；低速確認手臂編碼器方向；最後在有防護的工作區以負載測試完整序列。若使用網路節點，ISO 11898-1 規定 CAN 資料鏈路行為，但訊息新鮮度、節點逾時和安全退回仍由應用負責。[3]

## 10 worked solutions with runnable Python / 十個含可執行 Python 的解題

Each block is independent and uses only Python's standard library. Run the blocks with `python3`; printed values are included as checks.

每段程式均可獨立執行，只使用 Python 標準函式庫。以 `python3` 執行，輸出值可作核對。

### 1. Convert motor voltage and current to power

```python
voltage_v, current_a = 12.0, 1.8
power_w = voltage_v * current_a
print(f"{power_w:.1f} W")  # 21.6 W
```

### 2. Convert encoder counts to output angle

```python
import math
counts, counts_per_motor_rev, reduction = 768, 1024, 3
angle_rad = counts * 2 * math.pi / (counts_per_motor_rev * reduction)
print(f"{angle_rad:.6f} rad")  # 1.570796 rad
```

### 3. Convert sensor voltage to pressure

```python
voltage_v = 2.1
pressure_bar = (voltage_v - 0.5) * 10.0 / (4.5 - 0.5)
print(f"{pressure_bar:.2f} bar")  # 4.00 bar
```

### 4. Check sample-rate ratio

```python
sample_hz, crossover_hz = 1000.0, 20.0
print(f"{sample_hz / crossover_hz:.1f} samples per crossover cycle")  # 50.0
```

This ratio is a diagnostic, not a proof of closed-loop stability. / 此比值只是診斷資訊，不能證明閉迴路穩定。

### 5. Estimate first-order low-pass response

```python
import math
cutoff_hz, signal_hz = 20.0, 5.0
ratio = 1.0 / math.sqrt(1.0 + (signal_hz / cutoff_hz) ** 2)
print(f"{ratio:.3f}")  # 0.970
```

### 6. Propagate voltage uncertainty

```python
dp_dv = 10.0 / (4.5 - 0.5)
voltage_uncertainty_v = 0.01
print(f"±{dp_dv * voltage_uncertainty_v:.3f} bar")  # ±0.025 bar
```

### 7. Apply command saturation

```python
command, limit = 1.35, 1.0
saturated = max(-limit, min(limit, command))
print(f"{saturated:.1f}")  # 1.0
```

### 8. Detect stale sensor data

```python
now_s, sample_time_s, timeout_s = 2.40, 2.31, 0.05
fresh = (now_s - sample_time_s) <= timeout_s
print(fresh)  # False
```

### 9. Compute a conservative deadline budget

```python
period_ms = 10.0
compute_ms, communication_ms, jitter_ms = 3.2, 1.1, 0.8
used_ms = compute_ms + communication_ms + jitter_ms
print(f"margin={period_ms - used_ms:.1f} ms")  # margin=4.9 ms
```

The budget is acceptable only if worst-case measurements stay within it. / 只有最壞情況實測仍低於預算，該預算才可接受。

### 10. Simulate a proportional position step

```python
reference_rad, measured_rad, kp = 1.0, 0.7, 2.0
command = kp * (reference_rad - measured_rad)
print(f"{command:.1f} normalized units")  # 0.6 normalized units
```

## Five course-specific diagrams / 五張本課專屬圖

### Figure 1. Requirements-to-test V-cycle / 需求至測試 V 循環

```mermaid
flowchart LR
    A[Stakeholder needs] --> B[System requirements]
    B --> C[Architecture and interfaces]
    C --> D[Subsystem design]
    D --> E[Build and integrate]
    E --> F[Subsystem verification]
    F --> G[System validation]
    G --> H[Operational acceptance]
    D -. test plan .-> F
    C -. integration test .-> E
    B -. acceptance criteria .-> G
```

### Figure 2. Hybrid arm and soft-gripper signal and energy path / 混合手臂與軟夾爪訊號及能量路徑

```mermaid
flowchart LR
    PSU[12 V supply] --> DRV[Motor drivers]
    DRV --> ARM[3R arm motors]
    DRV --> PUMP[Gripper pump or valve]
    ARM --> ENC[Joint encoders]
    PUMP --> PRES[Pressure sensor]
    ENC --> MCU[Embedded controller]
    PRES --> MCU
    LIMIT[Limit switches] --> MCU
    MCU --> DRV
    MCU --> LOG[Timestamped logger]
    STOP[Emergency stop] -. hardware enable cut .-> DRV
```

### Figure 3. Nested control loops / 巢狀控制迴路

```mermaid
flowchart LR
    REF[Position reference] --> POS[Position controller 100 Hz]
    ENC[Encoder] --> POS
    POS --> CUR[Current or torque reference]
    CUR --> PI[Current controller 1 kHz]
    IS[Current sensor] --> PI
    PI --> PWM[PWM and driver]
    PWM --> MOTOR[Motor and gearbox]
    MOTOR --> ENC
    SAT[Current and duty limits] --> PI
```

### Figure 4. Safe grasp state machine / 安全抓取狀態機

```mermaid
stateDiagram-v2
    [*] --> SelfCheck
    SelfCheck --> Approach: sensors fresh and interlock closed
    SelfCheck --> Fault: failed check
    Approach --> Contact: object detected
    Approach --> Fault: motion timeout
    Contact --> Grasp: pressure sensor valid
    Contact --> Fault: sensor stale
    Grasp --> Lift: pressure within grasp band
    Grasp --> Fault: pressure timeout
    Lift --> Release: target reached
    Lift --> Fault: limit or overload
    Release --> Approach: release confirmed
    Fault --> SelfCheck: manual reset and safe outputs
```

### Figure 5. Bring-up and evidence gates / 上電調試與證據關卡

```mermaid
flowchart TD
    A[Inspect wiring and mechanical travel] --> B[Verify supply rails with actuators disabled]
    B --> C[Read sensors and check units]
    C --> D[Exercise each actuator at limited power]
    D --> E[Measure loop timing and direction]
    E --> F[Run guarded dry cycle]
    F --> G[Run payload test and log evidence]
    C --> X{Sensor invalid?}
    X -->|yes| H[Disable motion and diagnose]
    X -->|no| D
    G --> I{Acceptance criteria met?}
    I -->|no| H
    I -->|yes| J[Release for supervised operation]
```

## Hybrid arm + soft gripper project / 混合手臂與軟夾爪專題

Use one requirements record per observable behavior. The following are testable starting targets for the bootcamp prototype; revise them only after recording the design rationale and safety review.

每項可觀察行為各自建立一筆需求。以下是 bootcamp 原型可測試的起始目標；只有記錄設計理由並完成安全審查後才修改。

- **Position:** reach a commanded joint angle within ±2° under a stated payload; log reference and measured angles.
- **Grasp:** maintain a chosen pressure band, for example 3.5–4.5 bar, for 2 s without crossing the gripper rating.
- **Freshness:** reject a sensor sample older than 50 ms before entering `GRASP`.
- **Timing:** measure the 1 kHz inner-loop deadline and 100 Hz outer-loop deadline under maximum logging and communication load.
- **Safety:** hardware emergency stop removes actuator enable; software fault state commands zero motion and requires deliberate reset.
- **Repeatability:** perform 10 guarded cycles and report failures, final position error, peak pressure, and cycle time.

## Interface and verification record / 介面與驗證紀錄

For each interface, record owner, connector or message, voltage/current or units, range, update period, timeout, fault response, and test evidence. Freeze the interface only after both connected subsystems pass independent bench tests. Keep electrical ground and power return paths documented; check switching-noise coupling with motors both disabled and running.

每個介面均記錄負責人、接頭或訊息、電壓／電流或單位、量程、更新週期、逾時、故障反應和測試證據。相連子系統各自通過台架測試後才凍結介面。記錄訊號地和電源回流路徑；分別在馬達關閉及運轉時檢查開關雜訊耦合。

## Suggested completion evidence / 完成證據

- [ ] Requirements include units, acceptance limits, and verification method. / 需求包含單位、驗收界限和驗證方法。
- [ ] Current architecture and power/signal paths are documented. / 已記錄現行架構及電源／訊號路徑。
- [ ] Sensor and actuator interface records are tested independently. / 感測器及致動器介面已獨立測試。
- [ ] Safe state transitions, timeouts, and reset conditions are tested. / 安全狀態轉移、逾時和重設條件已測試。
- [ ] Timing logs demonstrate loop deadlines under worst tested load. / 時序紀錄證明迴路在最嚴苛測試負載下符合期限。
- [ ] Ten-cycle guarded trial includes pressure, position, failures, and cycle-time evidence. / 十次防護測試包含壓力、位置、故障和循環時間證據。

## References

[1]: https://www4.mae.cuhk.edu.hk/wp-content/uploads/2024/07/MAEG_Course-List_20240724.pdf "CUHK MAEG Course List Applicable for Students Admitted in 2024-25"
[2]: https://www.lunduniversity.lu.se/publication/9ab3f271-75ea-44eb-bab4-0896bd347ca3 "Åström and Wittenmark Computer-Controlled Systems Publication Record"
[3]: https://www.iso.org/standard/86384.html "ISO 11898-1:2024 Road Vehicles Controller Area Network"
[4]: https://api.pageplace.de/preview/DT0400.9781292274546_A37747472/preview-9781292274546_A37747472.pdf "Franklin Powell and Emami-Naeini Feedback Control of Dynamic Systems Eighth Edition"
