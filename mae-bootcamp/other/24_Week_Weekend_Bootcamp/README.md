# 24-Week Self-Study Bootcamp

## CUHK BEng Mechanical and Automation Engineering–aligned weekend curriculum

This file is the bootcamp’s **24-week index and operating map**, not a substitute for a university study scheme or an individual course note. It links mechanics, materials, energy, design, manufacturing, electronics, control and robotics through one cumulative build: a **simulated 3R rigid arm, a soft pneumatic gripper model, and a warehouse task agent**. The CUHK programme describes a balanced foundation in theory and hands-on practice across these fields [1].

本文件是訓練營的**24 週索引與執行地圖**，不是大學正式修業規定，也不取代個別課程筆記。學習主線把力學、材料、能量、設計、製造、電子、控制與機器人串連到同一項累積專案：**3R 剛性手臂模擬、軟式氣動夾爪模型，以及倉庫任務代理**。中大課程資料說明其教學兼顧理論與實作，並涵蓋以上多個領域 [1]。

## How to use the map

Plan one weekend block per week. On Saturday, spend about 2–3 hours on the named concept and solve problems by hand before coding. On Sunday, spend about 2–3 hours on the project task, write a short bilingual engineering log, and record what failed. These are planning estimates, not CUHK credit-hour requirements.

Use retrieval practice at the start of each weekend: close the notes, write the prior week’s key equations from memory, then check dimensions and assumptions. Revisit the same ideas after a delay rather than cramming them into one session. Engineering-education studies have examined spaced retrieval in calculus and thermodynamics courses; the effects depend on item and course context, so use quizzes to diagnose understanding rather than to claim guaranteed gains [2].

每週安排一個週末區塊。星期六用約 2–3 小時讀概念並先手算；星期日用約 2–3 小時做專案、寫雙語工程紀錄並記下失敗原因。這是自學時間規劃，不是中大學分或課堂時數要求。

每個週末開始時先做提取練習：合上筆記，憑記憶寫出上週方程，再檢查量綱和假設。隔一段時間重做，比把所有內容擠在一次讀完更適合檢查保留情況。工程教育研究曾在微積分與熱力學課程研究間隔提取練習；效果會受題目及課程情境影響，因此把小測當作診斷工具，不宣稱必然提升成績 [2]。

### Weekend routine / 週末節奏

1. **Recall / 回想:** 15 minutes, closed-book equations and one sketch.
2. **Study / 學習:** concept reading, derivation, and two worked examples.
3. **Build / 實作:** run or extend the week’s simulation or bench-safe prototype.
4. **Review / 回顧:** record a result, units, assumptions, one error, and next action in `progress.md`.

Create the folders in the repository structure below if they are not present. Keep course-specific explanations in their course folders; this README remains the navigation map. Do not present a self-study project as a CUHK or PolyU course, credit, or qualification.

## Four phases and 24-week sequence

The course names and identifiers below follow CUHK’s MAEG course list applicable to students admitted in 2026–27. That list is a reference list, and the University directs students to the handbook for formal requirements [1]. Week ordering is a bootcamp design choice, not the University’s semester timetable. For optional postgraduate-level comparison, PolyU’s MSc in Intelligent Robotics Engineering lists core subjects in embodied robot intelligence, robotic mechanisms, motion planning, soft robotics, advanced control and product mechatronics [3]. Weeks 12–19 touch these areas as self-study topics; they are not PolyU teaching, credit or a claim of syllabus equivalence.

以下課程名稱與代碼依中大適用於 2026–27 入學年度的 MAEG 課程清單。該清單只供課程名稱參考；正式規定以大學手冊為準 [1]。週次是本訓練營的設計，不代表大學學期課表。理大智能機械人工程理學碩士的官方頁列出具身機器人智能、機器人機構、運動規劃、軟體機械人、先進控制與產品機電整合等核心科目 [3]。第 12–19 週只把相關領域作自學對照，不代表修讀理大課程、取得學分或與其大綱等同。

| Week | Phase / focus | Course anchors | Saturday theory | Sunday output / deliverable |
|---:|---|---|---|---|
| 1 | Foundations: modelling & computation | ENGG1110; MAEG1020 | Python arrays, coordinate frames, uncertainty and units | Repository setup; baseline 3R arm sketch and parameter file |
| 2 | Linear algebra & geometry | ENGG1120 | Vectors, matrices, rotation and homogeneous transforms | Transform-chain function with unit tests |
| 3 | Calculus & rates | ENGG1125; ENGG1130 | Derivatives, gradients, Jacobian intuition | Numerical Jacobian check for planar 3R arm |
| 4 | Differential equations & dynamics | ENGG2740; PHYS1110 | Initial-value problems, Newton’s laws, energy | Integrate a point-mass or single-link model; compare step sizes |
| 5 | Statics & rigid-body motion | MAEG2020 | Free-body diagrams, equilibrium, kinematics and momentum | 3R forward-kinematics derivation with a reachable target |
| 6 | Materials & stress | EEEN3030; MAEG3010 | Stress–strain, elastic modulus, bending and failure assumptions | Select an arm-link material; estimate axial and bending stress |
| 7 | Manufacturing & design | MAEG3020; MAEG3040 | Process limits, tolerances, load paths, design for manufacture | CAD-ready link and gripper mount; tolerance/risk note |
| 8 | Thermodynamics & heat | MAEG2030; MAEG4030 | First law, ideal gas, conduction and thermal limits | Estimate pneumatic air energy and motor/driver heat path |
| 9 | Fluid mechanics | MAEG3030 | Continuity, pressure, viscous flow and dimensional reasoning | Pressure-to-force estimate for a soft finger; state assumptions |
| 10 | Circuits & sensing | ELEG2202 | Ohm/Kirchhoff laws, voltage dividers, sensor signal conditioning | Sensor wiring diagram and simulated noisy distance reading |
| 11 | Control foundations | MAEG3050 | Transfer functions, feedback, stability and transient response | Simulate a first-order motor model and closed-loop response |
| 12 | Mechatronic integration | MAEG4040 | Sensors, actuators, sampling, interfaces and failure modes | Interface specification: arm, gripper, sensors and controller |
| 13 | Robot geometry | MAEG3060 | Forward/inverse kinematics, workspace and singularity | Reachability map and inverse-kinematics test cases |
| 14 | Robot dynamics & trajectory | MAEG2020; MAEG3060 | Joint-space motion, torque limits and smooth trajectories | Time-parameterized pick trajectory with limit checks |
| 15 | Modern control | MAEG4050 | State-space view, frequency response and robust trade-offs | Compare PID tuning against one explicit performance criterion |
| 16 | Embedded intelligence | MAEG3080; ELEG3701 | State estimation, sampling and rule-based decisions | Sensor-to-state pipeline; document latency and stale-data behavior |
| 17 | Soft robotics | MAEG5080; MAEG3030 | Pneumatic actuation, compliance and pressure/force limits | Soft-gripper reduced-order model and safe pressure envelope |
| 18 | Perception & uncertainty | MAEG3080; ENGG2760 | Probability, sensor noise and decision thresholds | Noisy-object pose experiment with false-positive/negative counts |
| 19 | Planning & warehouse tasks | MAEG3060; MAEG4070 | Graph search, cost functions and constrained motion | Route planner with collision-free waypoint list |
| 20 | System integration I | MAEG4040; MAEG3050 | Timing, interface contracts and state-machine design | Integrate approach → contact → grasp → lift sequence |
| 21 | System integration II | MAEG3020; MAEG3040 | Verification, tolerance stack and fault containment | Hardware/prototype plan, test matrix and failure response |
| 22 | FYP-style investigation | MAEG4998 | Question, literature map, method, baseline and reproducibility | One-page proposal; frozen baseline and experiment protocol |
| 23 | Validation & iteration | MAEG4999 | Metrics, ablation, uncertainty and evidence-based revision | Test report with repeatable plots, failures and changed design |
| 24 | Demonstration & portfolio | MAEG4998/4999 | Technical communication, limitations and handover | Final demo, bilingual README, video or GIF, and portfolio entry |

### Phase gates / 階段驗收

- **Week 6 — physical foundation:** explain a load path, calculate one stress, and show a kinematic model with checked units.
- **Week 12 — mechatronics:** demonstrate a stable simulated feedback loop and a complete sensor–controller–actuator interface.
- **Week 18 — robot capability:** show reachable poses, a trajectory, and a perception result with measured error.
- **Week 24 — integrated evidence:** run the warehouse task end-to-end, report test outcomes, and state known limitations.

每個階段均須交付可檢查的證據：第 6 週完成物理模型，第 12 週完成閉迴路介面，第 18 週完成機器人運動與感知測試，第 24 週提交端到端展示及限制說明。

## Project system and design logic

Use a single, explicitly scoped prototype. The arm is a simulated 3R serial manipulator. The soft gripper is a simplified pressure-driven compliant actuator, not a validated medical or industrial device. The warehouse agent issues discrete task commands; it does not bypass collision, force, pressure, or emergency-stop limits. Keep each model’s assumptions visible in its README.

以範圍清楚的單一原型貫穿課程。手臂是模擬的 3R 串聯機構；軟夾爪是簡化的壓力驅動柔順致動器，不是經認證的醫療或工業裝置。倉庫代理只發出離散任務命令，安全限制不能被代理略過。各模型的假設必須寫在對應 README。

For a planar arm with link lengths \(L_i\) and joint angles \(q_i\), the end-point position is

\[
x=\sum_{i=1}^{3}L_i\cos\left(\sum_{j=1}^{i}q_j\right),\qquad
 y=\sum_{i=1}^{3}L_i\sin\left(\sum_{j=1}^{i}q_j\right).
\]

For a piston-like soft actuator, the idealized pressure force is \(F=\Delta p A\). At \(\Delta p=20\,\mathrm{kPa}=20{,}000\,\mathrm{Pa}\) and effective area \(A=2.0\times10^{-4}\,\mathrm{m^2}\), the ideal force is \(F=4.0\,\mathrm{N}\). Real output differs because of membrane geometry, losses and contact; measure it before claiming a gripper payload.

平面手臂端點的位置由上式計算。對活塞近似的軟致動器，理想壓力力為 \(F=\Delta pA\)。若壓差為 \(20\,\mathrm{kPa}=20{,}000\,\mathrm{Pa}\)，有效面積為 \(2.0\times10^{-4}\,\mathrm{m^2}\)，理想力為 \(4.0\,\mathrm{N}\)。膜片幾何、損耗與接觸會改變實際輸出；夾爪負載能力須以量測驗證。

## Five project maps / 五張專案圖

### 1. Learning-to-build dependency / 學習至實作依賴

```mermaid
flowchart LR
  Math[Calculus and linear algebra] --> Kinematics[Robot kinematics]
  Physics[Mechanics and dynamics] --> Kinematics
  Materials[Materials and stress] --> Design[Mechanical design]
  Fluids[Fluid mechanics] --> Gripper[Soft gripper model]
  Circuits[Circuits and sensing] --> Control[Feedback control]
  Kinematics --> Control
  Design --> Integration[System integration]
  Gripper --> Integration
  Control --> Integration
  Integration --> Demo[Warehouse demonstration]
```

### 2. Four phase gates / 四階段驗收流程

```mermaid
flowchart TD
  P1[Weeks 1-6: model and mechanics] --> G1{Units and model checked?}
  G1 -->|Yes| P2[Weeks 7-12: design and control]
  G1 -->|No| Fix1[Repair derivation or test] --> P1
  P2 --> G2{Feedback and interfaces work?}
  G2 -->|Yes| P3[Weeks 13-18: robotics and sensing]
  G2 -->|No| Fix2[Revise model or wiring] --> P2
  P3 --> G3{Motion and sensing validated?}
  G3 -->|Yes| P4[Weeks 19-24: integration and portfolio]
  G3 -->|No| Fix3[Repeat measured test] --> P3
```

### 3. Retrieval and project loop / 提取練習與專案迴圈

```mermaid
flowchart LR
  Recall[Closed-book recall] --> Derive[Derive and solve]
  Derive --> Predict[Predict project behavior]
  Predict --> Run[Run simulation or test]
  Run --> Compare[Compare prediction with result]
  Compare --> Log[Log error and assumptions]
  Log --> Recall
```

### 4. Hybrid pick-and-place state machine / 混合式抓取狀態機

```mermaid
stateDiagram-v2
  [*] --> IDLE
  IDLE --> APPROACH: task accepted
  APPROACH --> SOFT_CONTACT: target pose reached
  SOFT_CONTACT --> GRIP: contact confirmed
  GRIP --> HOLD: grasp check passes
  HOLD --> LIFT: object stable
  LIFT --> RELEASE: destination reached
  RELEASE --> IDLE: object released
  APPROACH --> SAFE_STOP: collision or timeout
  SOFT_CONTACT --> SAFE_STOP: force limit exceeded
  GRIP --> SAFE_STOP: pressure limit exceeded
  HOLD --> SAFE_STOP: grasp lost
  SAFE_STOP --> IDLE: operator reset and check
```

### 5. Verification and evidence path / 驗證與證據流程

```mermaid
sequenceDiagram
  participant A as Agent
  participant C as Controller
  participant R as 3R Arm
  participant G as Soft Gripper
  participant T as Test Log
  A->>C: request pick(target, limits)
  C->>R: move to pre-grasp pose
  R-->>C: pose and limit status
  C->>G: command bounded pressure
  G-->>C: contact and pressure status
  C->>R: lift only if grasp check passes
  R-->>C: measured lift result
  C->>T: record command, outcome, units, timestamp
  T-->>A: success or fault reason
```

## Portfolio deliverables and acceptance tests

Keep these outputs under the existing project directories. Store plots, source code, configuration and concise run instructions with each demo. If no code or physical build is safe or available, a reproducible simulation is an acceptable project artifact; label it as simulation.

- `demos/`: forward/inverse kinematics, trajectory, feedback response, soft-gripper model and integrated warehouse scenario.
- `builds/`: CAD or drawings, bill of materials, mold and firmware notes where applicable. Clearly distinguish fabricated parts from planned parts.
- `skill/`: optional automation helpers. Commands must respect state-machine and safety limits.
- `progress.md`: weekly log with date, study question, evidence, blockers and next task.
- Final portfolio: system diagram, assumptions, test matrix, measured or simulated results, failure analysis and bilingual run guide.

A minimum acceptance run uses a fixed seed or fixed input scene and records: target pose error in metres, joint-limit violations (count), successful grasps / attempted grasps, task completion time in seconds, and safe-stop count. Report numerator and denominator for rates. Do not compare results across different scenes without describing the difference.

最終驗收採用固定隨機種子或固定輸入場景，記錄目標位置誤差（m）、關節限位違規次數、成功抓取／嘗試抓取、任務時間（s）及安全停止次數。成功率須同時報分子與分母；不同場景不可不加說明便直接比較。

## Repository structure

```text
24_Week_Weekend_Bootcamp/
├── phase1_foundations/          # Weeks 1–6: mathematics, physics, mechanics, materials
├── phase2_mechatronics_control/ # Weeks 7–12: design, manufacturing, thermal/fluid, control
├── phase3_robotics_advanced/    # Weeks 13–18: robotics, soft actuation, sensing, intelligence
├── phase4_integration_fyp/      # Weeks 19–24: planning, integration, investigation, portfolio
├── demos/                       # Runnable simulations and result snapshots
├── builds/                      # Physical-build documentation and firmware, if built
├── skill/                       # Optional automation helpers
├── progress.md                  # Weekly evidence log
└── README.md                    # This map
```

Course folders should retain the repo’s **Deep Study Format (5MM/3DG/10Q/5DD/10SL/5MR)**. This map itself is an index, so its equivalent learning checks are the week-by-week outputs, phase gates, five system diagrams and final acceptance run. Do not copy the course-note format into every weekly entry.

課程資料夾沿用 repo 的 **Deep Study Format（5MM/3DG/10Q/5DD/10SL/5MR）**。本索引以每週成果、階段驗收、五張系統圖和最終測試作為相應的學習檢核；不必把課程講義格式重複貼進每個週次。

## Priority anchors and links

Start with the required-course sequence, then add electives that support the chosen build. CUHK’s 2026–27 MAEG list includes the required anchors used above, including MAEG2020, MAEG3010–3050, MAEG4030, MAEG4998/4999 and electives such as MAEG3060, MAEG4040, MAEG4050 and MAEG5080 [1]. Course offerings and requirements can change; verify the relevant cohort handbook before using this map for formal academic planning.

先按必修核心建立基礎，再挑選直接支援專案的選修。中大 2026–27 MAEG 清單列有本地圖引用的核心課程，包括 MAEG2020、MAEG3010–3050、MAEG4030、MAEG4998/4999，以及 MAEG3060、MAEG4040、MAEG4050 和 MAEG5080 等選修 [1]。課程開設與規定可能調整；正式修業規劃以所屬入學年度手冊為準。

## References

[1]: https://www4.mae.cuhk.edu.hk/wp-content/uploads/2026/07/MAEG_Course-List_20260710.pdf "CUHK MAEG Course List Applicable to 2026–27 Admission"
[2]: https://peer.asee.org/spaced-retrieval-practice-in-undergraduate-engineering-courses-psychometric-considerations.pdf "Ralston and Bego, Spaced Retrieval Practice in Undergraduate Engineering Courses, 2022"
[3]: https://www.polyu.edu.hk/me/study/taught-postgraduate-programmes/msc-in-intelligent-robotics-engineering/ "PolyU MSc in Intelligent Robotics Engineering"
[4]: https://admission.cuhk.edu.hk/programme/maegn/ "CUHK Undergraduate Admissions: Mechanical and Automation Engineering"
