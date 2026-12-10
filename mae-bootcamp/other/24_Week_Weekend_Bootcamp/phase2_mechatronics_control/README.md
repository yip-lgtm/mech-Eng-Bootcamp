# Phase 2: Mechatronics & Control (Week 7–12)

**Phase purpose / 階段目的.** Weeks 7–12 turn the mechanics and engineering foundations from Phase 1 into a controlled electromechanical prototype. The learning route starts with feedback and system models, then joins sensors, actuators, mechanical limits, manufacturing choices, and software states in one simulator project. / 第 7–12 週把 Phase 1 的力學與工程基礎整合成可控制的機電原型。學習路線先建立回授與系統模型，再把感測器、致動器、機械限制、製造選擇及軟件狀態整合到模擬器。

**Phase outcome / 階段成果.** Deliver a reproducible actuator or robot-axis simulation with a tuned PID loop, acceleration-limited command, force-feedback display, and guarded state machine. Report performance using rise/settling time, steady-state error, peak command, and constraint violations. / 完成可重現的致動器或機械軸模擬，包含調校後的 PID、加速度限制命令、力回授顯示及具保護條件的狀態機。以上升／穩定時間、穩態誤差、命令峰值及限制違反次數報告表現。

## Course map / 課程地圖

CUHK's MAEG course descriptions place modelling, feedback analysis and design in MAEG3050, and integrate physical modelling, sensors, actuators, data acquisition, microcontrollers, control tuning and a hands-on project in MAEG4040. The surrounding courses supply the physical design and process context for the same prototype. [1] [2] / 中大 MAEG 課程資料把系統建模、回授分析與設計列入 MAEG3050；MAEG4040 則整合物理建模、感測器、致動器、資料擷取、微控制器、控制調校及實作專題。其他課程補足同一原型所需的機械設計與製程背景。[1] [2]

| Priority | Course | Phase role | Bootcamp notes |
|---|---|---|---|
| 1 | [MAEG3050 — Introduction to Control Systems](MAEG3050_Intro_to_Control_Systems/) | Feedback, transfer functions, stability, root locus and frequency response. | Begin here; establish a model and measurable control targets. |
| 2 | [MAEG4040 — Mechatronic Systems](MAEG4040_Mechatronic_Systems/) | Bring mechanical, electronic, sensing and software subsystems together. | Main integration course for the axis / arm and gripper simulator. |
| 3 | [MAEG3040 — Mechanical Design](MAEG3040_Mechanical_Design/) | Load paths, component sizing, kinematics and design for manufacture. | Check actuator torque, travel, backlash and hard stops. |
| 4 | [MAEG3020 — Manufacturing Technology](MAEG3020_Manufacturing_Technology/) | Materials, forming, machining, additive manufacturing and process selection. | Match prototype geometry and tolerances to a feasible process. |
| 5 | [MAEG3030 — Fluid Mechanics](MAEG3030_Fluid_Mechanics/) | Pressure, conservation laws, viscous flow and drag. | Use when the build includes a pneumatic gripper, fluid actuator or flow load. |
| 6 | [MAEG4030 — Heat Transfer](MAEG4030_Heat_Transfer/) | Conduction, convection, radiation and transient thermal response. | Estimate motor / driver heating during repeated actuator cycles. |
| 7 | [MAEG1020 — Computational Design and Fabrication](MAEG1020_Computational_Design/) | Parametric geometry and digital fabrication workflow. | Produce editable parts and a documented fabrication revision. |
| 8 | [MAEG2601 — Technology, Society and Engineering Practice](MAEG2601_Tech_Society/) | Safety, responsibility and engineering context. | Include foreseeable misuse and an accessible stop / recovery path. |
| 9 | [MAEG2602 — Engineering Practicum](MAEG2602_Practicum/) | Practical teamwork, testing and communication. | Maintain a test log and a short demonstration record. |

The course codes and titles above follow CUHK's MAEG course list for the 2023–24 intake; that document identifies itself as a reference list and directs students to the handbook for formal programme requirements. This bootcamp sequence is a project-oriented study order, not an official CUHK timetable or prerequisite statement. [1] / 以上課程代碼與名稱依中大 2023–24 入學年度 MAEG 課程表列出；該表說明自身只供課程名稱參考，正式修讀要求應以學生手冊為準。此處排序是專題導向的自學次序，不代表中大的正式時間表或先修規定。[1]

## Six-week route / 六週路線

| Week | Study and build focus | Evidence to keep |
|---|---|---|
| 7 | **Model and measure.** Identify command, plant, sensor and output. Fit a first-order model from a step response. | Units, parameter estimates, response plot and modelling assumptions. |
| 8 | **Close the loop.** Tune P then PI/PID against a fixed reference and disturbance. Compare overshoot, settling and steady-state error. | Gains, test condition, metrics and a baseline-versus-tuned plot. |
| 9 | **Respect physical limits.** Add actuator saturation, acceleration limits, travel bounds and a force / current guard. | Limit-trigger counts and tests at low, nominal and high command. |
| 10 | **Integrate mechanics and sensing.** Connect load, motion, sensor scaling, noise and actuator response. Check whether the selected mechanism can supply the required torque and range. | Force / torque budget, sensor units, noise assumption and interface contract. |
| 11 | **Add operating logic.** Implement states, guarded transitions, fault latching and deliberate recovery. | State-transition tests, including sensor loss and emergency stop. |
| 12 | **Validate and communicate.** Run repeatable scenarios, summarize limitations and demonstrate one normal and one fault-recovery path. | README, configuration, runnable code, plots, test log and short demo. |

For reference, a continuous PID law is \(u(t)=K_p e(t)+K_i\int_0^t e(\tau)d\tau+K_d\,de/dt\), where \(e=r-y\). Its digital implementation must use the actual sample interval; a finite-difference derivative is \(K_d(e_k-e_{k-1})/T_s\), not simply \(K_d(e_k-e_{k-1})\). Saturation also requires anti-windup so the integral term does not keep accumulating while the actuator is clamped. These practical implementation topics are treated explicitly by Åström and Hägglund (1995). [3] / 連續時間 PID 可寫成上式，其中誤差 \(e=r-y\)。數位實作必須使用實際取樣間隔；有限差分微分項為 \(K_d(e_k-e_{k-1})/T_s\)，不能漏掉 \(T_s\)。輸出飽和時亦要處理積分飽和，避免致動器受限期間積分值持續累積。Åström 與 Hägglund（1995）專門討論這些實務問題。[3]

## Simulator work package / 模擬器工作包

### Required changes / 必做變更

1. **PID tuning.** Make setpoint and disturbance tests repeatable. Save gains and the plant parameters with each result. Never compare tuning runs with different loads or sample times.
2. **Acceleration-limited movement.** Limit change in velocity, not only position. With time step \(T_s\), use \(v_k=\operatorname{clip}(v^*_k,v_{k-1}-a_{max}T_s,v_{k-1}+a_{max}T_s)\), then update \(x_{k+1}=x_k+v_kT_s\). Add travel limits separately.
3. **Force-feedback display and logic.** Keep the measured or simulated force in newtons, expose the threshold and filtering, and distinguish a display warning from a controller-enforced stop.
4. **State-machine core.** Define allowed states, transition guards, entry actions, fault behaviour and recovery. A fault must not silently return to motion merely because a sensor value becomes valid again.

### Acceptance checks / 驗收檢查

- A step command converges without sustained oscillation for the documented nominal plant and load.
- With a constant disturbance, the reported steady-state error is computed over the final 10% of the run; units and interval are stated.
- Every velocity change obeys \(|v_k-v_{k-1}|\leq a_{max}T_s\), and position remains inside configured travel limits.
- A force threshold crossing enters a defined safe state within one control update; reset requires the documented guard or operator action.
- Tests cover nominal motion, command reversal, saturation, sensor dropout and emergency stop.

The PID law, state-space representation \(\dot{x}=Ax+Bu,\ y=Cx+Du\), and closed-loop characteristic equation are complementary views: PID specifies a controller structure, state space exposes internal states, and stability analysis checks the interconnection. Åström and Murray's *Feedback Systems* (2008) covers these representations alongside logic combined with feedback. [4] / PID 方程、狀態空間表示 \(\dot{x}=Ax+Bu,\ y=Cx+Du\)，以及閉迴路特徵方程互補使用：PID 指定控制器形式，狀態空間呈現內部狀態，穩定性分析則檢查互連後的系統。Åström 與 Murray 的《Feedback Systems》（2008）涵蓋這些表示方式，亦說明邏輯如何與回授結合。[4]

## Design decisions worth testing / 值得實測的設計取捨

- **Fast response versus actuator margin.** Raising proportional gain can reduce response time, yet it can also increase overshoot, noise sensitivity and saturation. Select gains against the measured plant and report both tracking error and peak command; do not optimize rise time alone. / **快速響應與致動器餘量。** 提高比例增益可能縮短響應時間，也可能增加超越量、雜訊敏感度及飽和。應以實測系統調校並同時報告追蹤誤差和命令峰值，不應只追求較短上升時間。
- **Derivative action versus measurement noise.** Derivative action can damp a response, but differentiating a noisy sensor amplifies high-frequency noise. Compare filtered derivative and PI on the same noisy signal; include the filter and sample interval in the configuration. / **微分作用與量測雜訊。** 微分作用可增加阻尼，但對含雜訊的感測訊號微分會放大高頻雜訊。應以相同雜訊條件比較濾波微分與 PI，並記錄濾波器及取樣間隔。
- **Continuous controller versus hybrid state logic.** PID handles continuous tracking inside a mode; finite-state logic handles discrete events such as enable, homing, overload and fault recovery. Keep safety transitions outside the PID equation, then test mode transitions with actuator limits active. / **連續控制器與混合狀態邏輯。** PID 在單一操作模式內負責連續追蹤；有限狀態邏輯處理啟動、歸零、過載和故障復原等離散事件。安全轉移應由 PID 方程以外的邏輯管理，並在致動器限制啟用時測試狀態轉換。

## Short exercises / 短練習

1. A simulated axis is approximated by \(G(s)=1/(0.5s+1)\). What is its time constant, and what speed does a unit step approach? **Answer:** \(\tau=0.5\,s\); final value is 1 unit/signal, using the stated unity DC gain. / 軸的模型為 \(G(s)=1/(0.5s+1)\)。時間常數及單位階躍的終值為何？**答案：** \(\tau=0.5\,s\)；依此模型的單位直流增益，終值為 1 個輸出單位。
2. At \(T_s=0.02\,s\) and \(a_{max}=3\,m/s^2\), what is the largest permitted velocity increment per update? **Answer:** \(3\times0.02=0.06\,m/s\). / 若 \(T_s=0.02\,s\)、\(a_{max}=3\,m/s^2\)，每次更新允許的最大速度增量是多少？**答案：** \(3\times0.02=0.06\,m/s\)。
3. A force sensor reads 18 N against a 15 N threshold. Name one safe state transition and one condition for reset. **Example:** enter `FAULT_FORCE`; permit reset only after force remains below 12 N for 0.5 s and the operator requests reset. The 12 N and 0.5 s are design choices for this exercise, not universal safety limits. / 力感測器讀值為 18 N，門檻為 15 N。請寫出安全狀態轉換及復位條件。**例：** 進入 `FAULT_FORCE`；只有當力值低於 12 N 持續 0.5 s，且操作員提出復位，才允許清除故障。12 N 和 0.5 s 是本練習的設計值，不是通用安全界限。

## Five phase diagrams / 五張階段專屬圖

### 1. Course dependency and project flow / 課程依賴與專題流程

```mermaid
flowchart LR
    C[MAEG3050 Control] --> M[MAEG4040 Mechatronics]
    D[MAEG3040 Mechanical Design] --> M
    F[MAEG3020 Manufacturing] --> M
    M --> I[Integrated simulator]
    H[MAEG3030 Fluids / MAEG4030 Heat] -. optional physical loads .-> I
    I --> P[MAEG2602 Practicum evidence]
    E[MAEG1020 Fabrication] --> P
    S[MAEG2601 Safety and practice] --> P
```

### 2. Feedback signal path / 回授訊號路徑

```mermaid
flowchart LR
    R[Reference r] --> SUM((r - y))
    Y[Sensor measurement y] --> SUM
    SUM --> PID[PID controller]
    PID --> SAT[Command and actuator limits]
    SAT --> PLANT[Motor and mechanical load]
    PLANT --> Y
    DIST[Load disturbance] --> PLANT
```

### 3. Safe operating state machine / 安全操作狀態機

```mermaid
stateDiagram-v2
    [*] --> DISABLED
    DISABLED --> READY: enable and checks pass
    READY --> MOVING: valid target
    MOVING --> READY: target reached
    MOVING --> FAULT: force or sensor fault
    READY --> FAULT: watchdog or sensor fault
    FAULT --> DISABLED: fault cleared and operator reset
    MOVING --> DISABLED: emergency stop
    READY --> DISABLED: disable
```

### 4. Model-to-tuning test loop / 模型至調校測試循環

```mermaid
flowchart TD
    A[Choose measured input and output] --> B[Apply bounded step]
    B --> C[Estimate gain and time constant]
    C --> D[Run baseline P or PI]
    D --> E[Measure error, settling and peak command]
    E --> F{Limits and tracking pass?}
    F -- no --> G[Adjust model or gains]
    G --> D
    F -- yes --> H[Save configuration and test record]
```

### 5. Mechatronic interface and fault path / 機電介面與故障路徑

```mermaid
flowchart LR
    REF[Reference generator] --> CTRL[Controller]
    SENSE[Encoder and force sensor] --> EST[Scaling and plausibility checks]
    EST --> CTRL
    CTRL --> DRIVER[Motor driver]
    DRIVER --> ACT[Actuator]
    ACT --> LOAD[Mechanism and gripper]
    LOAD --> SENSE
    EST --> GUARD[State and safety guard]
    DRIVER --> GUARD
    GUARD -->|fault inhibit| DRIVER
    GUARD -->|latched fault| LOG[Fault record and reset request]
```

## References / 參考資料

[1]: https://www4.mae.cuhk.edu.hk/wp-content/uploads/2023/06/MAEG_Course-List_20230315.pdf "CUHK MAEG Course List for 2023–24 Admissions"
[2]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK Mechanical and Automation Engineering Course Descriptions"
[3]: https://www.wiley.com/en-us/shop/general-introductory-industrial-engineering/pid-controllers-theory-design-and-tuning-2nd-edition-p-9781394441075 "PID Controllers: Theory, Design, and Tuning, Second Edition"
[4]: https://www.cds.caltech.edu/~murray/books/AM08/pdf/fbs-public_24Jul2020.pdf "Feedback Systems by Karl J. Åström and Richard M. Murray"
