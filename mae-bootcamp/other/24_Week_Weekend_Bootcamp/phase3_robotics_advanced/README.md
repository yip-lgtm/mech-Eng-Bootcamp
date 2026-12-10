# Phase 3: Robotics & Advanced (Week 13–18)

**用途 / Purpose:** 這是 24 週週末 Bootcamp 的 Phase 3 課程地圖，列出六週的課程順序、先修關係、模擬器增量與完成證據；它不是任何一門課的講義。 / This is the six-week roadmap for Phase 3 of the 24-Week Weekend Bootcamp. It maps course sequence, dependencies, simulator increments, and evidence of completion; it is not a single-course lecture note.

**主題 / Focus:** 機器人運動學與實作、現代控制、機器智能、智慧材料、MEMS、進階及醫療機器人、軟體機器人。 / Robot kinematics and practice, modern control, machine intelligence, smart materials, MEMS, advanced and medical robotics, and soft robotics.

**整合目標 / Integration goal:** 建成倉庫機器人模擬器：有限狀態任務流程、感知輸入、可行軌跡、可改善的逆運動學（IK）、閉迴路控制與可重現測試。Agent loop 是高層任務協調器，不能取代低層安全與運動控制。 / Build a warehouse-robot simulator with a finite-state task flow, perception input, feasible trajectories, improvable inverse kinematics (IK), closed-loop control, and reproducible tests. The agent loop coordinates high-level tasks; it does not replace low-level safety or motion control.

CUHK MAE 對 MAEG3060 的公開描述涵蓋座標框架、齊次轉換、D-H、正逆運動學、Jacobian、奇異點、工作空間與軌跡生成；MAEG4050 涵蓋狀態空間、穩定性、可控性、可觀性、極點配置與狀態估測。[1] MIT 的機器人操作課程將感知、無碰撞規劃、軌跡生成、動力學和控制整合在同一軟體系統中。[3]

## Phase outcomes / 階段成果

完成第 18 週時，學習者應能：

1. 以座標轉換與正運動學算出末端位姿，並以數值 IK 找到符合關節界限的解。
2. 用 Jacobian 解釋末端速度、奇異性和速度可達性；產生滿足位置、速度界限的時間參數化軌跡。
3. 將倉庫任務表示為狀態機，實作感知、規劃、追蹤、故障與復歸間的明確介面。
4. 比較關節空間與任務空間控制，以及幾何規劃與即時避障的取捨；用數據說明安全、精度、延遲與穩定性限制。
5. 提交可重現的模擬器演示、測試紀錄、設計說明及一項擴展研究短報告。

By Week 18, learners should be able to compute end-effector poses, solve bounded numerical IK, interpret Jacobian singularities, generate constrained trajectories, implement a task state machine with explicit interfaces, compare control and planning choices using measurements, and submit a reproducible simulator demonstration with tests and a short extension study.

## Core courses / 核心課程

| Course | 課程 / title | Phase role / 本階段用途 | Folder / 資料夾 |
|---|---|---|---|
| **MAEG3060** | **Introduction to Robotics** | 主幹：座標、運動學、Jacobian、奇異點、工作空間、軌跡 | `MAEG3060_Intro_to_Robotics/` |
| **MAEG2050** | **Robot Development in Practice** | 機構、電子、程式與團隊原型；把模型落到可測系統 | `MAEG2050_Robot_Development_in_Practice/` |
| **MAEG4050** | **Modern Control Systems** | 狀態空間、穩定性、可控/可觀、狀態估測與回授 | `MAEG4050_Modern_Control_Systems/` |
| MAEG3080 | Fundamentals of Machine Intelligence | 感知與 Agent loop 的智能方法；以系統需求選讀 | `MAEG3080_Machine_Intelligence/` |
| **MAEG5080** | **Smart Materials and Structures** | 智慧材料致動與結構；作為機器人致動器延伸 | `MAEG5080_Smart_Materials/` |
| ENGG2020 | Digital Logic and Systems (FSM) | 狀態機、事件與數位介面基礎 | `ENGG2020_Digital_Logic/` |
| ENGG5404 | Micromachining and MEMS | 微型感測器、致動器與微製程延伸 | `ENGG5404_MEMS/` |
| ENGG5402 | Advanced Robotics | 動力學、軌跡、控制、互動力與感測延伸 | `ENGG5402_Advanced_Robotics/` |
| ENGG5403 | Linear System Theory and Design | 線性系統分析與控制設計補充 | `ENGG5403_Linear_System_Theory/` |
| BMEG3420 | Medical Robotics | 人機介面、手術與復康機器人應用選讀 | `BMEG3420_Medical_Robotics/` |
| **Soft Robotics** | Soft Robotics (PolyU MSc Core) | 柔性結構、致動與控制的跨域延伸 | `Soft_Robotics/` |

CUHK 官方課程頁列明 MAEG2050 為團隊實作及機器人原型課；MAEG3060 的範圍列有前述機器人基本方法；MAEG4050 著重現代控制；ENGG5402 延伸至機器人動力學、控制、軌跡、互動力及感測。[1] 本表的優先級是本 Bootcamp 的學習排序，不是 CUHK 官方評分或學分規定。

### Priority order / 優先順序

- **先完成主幹 / Core first:** MAEG3060 → MAEG4050；同步以 MAEG2050 做工程原型。三者對應模型、閉迴路控制及實作整合。
- **系統補足 / System support:** ENGG2020 支援 FSM；MAEG3080 支援智能與感知；ENGG5403 支援線性系統觀念。
- **按興趣延伸 / Choose extensions:** ENGG5402、MAEG5080、ENGG5404、BMEG3420 及 Soft Robotics。每個延伸主題都要回扣倉庫機器人一項可測需求，而非只堆疊閱讀。

## Six-week roadmap / 六週路線

每週建議安排一個概念研讀時段、一個推導或程式練習時段，以及一個整合測試時段。若每週可用時間不同，保持交付物與測試不變，調整時數即可。

| Week | Study focus / 學習焦點 | Simulator increment / 模擬器增量 | Evidence to keep / 留存證據 |
|---|---|---|---|
| 13 | 座標系、齊次轉換、D-H；核對正運動學 | 將機械臂座標鏈與倉庫地圖座標分開 | 兩個測試姿態的手算與程式位姿誤差 |
| 14 | 逆運動學、Jacobian、奇異點、關節界限 | 加入有界 IK 與失敗回報，不讓無效解進控制器 | 可達/不可達目標測試；奇異點前後速度比較 |
| 15 | 軌跡生成、離散狀態空間、回授追蹤 | 對抓取與移動片段加入時間參數化和控制器 | 追蹤誤差、最大關節速度、完成時間 |
| 16 | FSM、感測、機器智能與 Agent loop | 將感知、決策、規劃、執行拆成可測狀態/介面 | 任務狀態轉移表；感測失效注入測試 |
| 17 | 避障、視覺輸入、進階機器人選讀 | 加入相機觀測或簡化視覺目標；比較全域路徑與局部修正 | 碰撞測試集、延遲/誤差記錄、方法限制說明 |
| 18 | 系統整合、回歸測試、設計審查 | 完成倉庫取放任務與復歸流程 | 可重跑演示、測試結果、架構圖、短報告 |

週次順序是 Bootcamp 的教學安排，不代表各校課程實際授課週序。核心範圍參考 CUHK MAEG3060/4050、MIT Robotic Manipulation 與 Stanford CS223A 的公開課程內容。[1] [3] [4]

## Simulator architecture / 模擬器架構

```mermaid
flowchart LR
    O[Warehouse task / 倉庫任務] --> F[FSM / 任務狀態機]
    F --> P[Perception / 感知]
    P --> G[Goal and scene / 目標與場景]
    G --> I[IK and planning / IK與規劃]
    I --> T[Trajectory / 軌跡]
    T --> C[Feedback control / 回授控制]
    C --> R[Robot plant / 機器人模型]
    R --> S[Sensors / 感測器]
    S --> P
    C -->|fault or limit| F
```

**資料流約定 / Interface contract:** 每一模組須說明座標框架、單位、時間戳或更新週期、有效範圍及錯誤狀態。控制器只接收經驗證的軌跡；感知失效或關節越界時，FSM 進入安全停止或復歸，而不是繼續執行舊命令。

## Engineering checks / 工程檢查

以下二自由度平面臂例子用來測試前向運動學和解析 IK。令連桿長度 `L1=0.30 m`、`L2=0.20 m`，關節角 `q1=30°`、`q2=−60°`。末端位置為：

\[
x=L_1\cos q_1+L_2\cos(q_1+q_2)=0.4330\;\text{m},\quad
y=L_1\sin q_1+L_2\sin(q_1+q_2)=0.0500\;\text{m}.
\]

```python
import math

L1, L2 = 0.30, 0.20
q1, q2 = math.radians(30.0), math.radians(-60.0)
x = L1 * math.cos(q1) + L2 * math.cos(q1 + q2)
y = L1 * math.sin(q1) + L2 * math.sin(q1 + q2)

r2 = x * x + y * y
c2 = (r2 - L1 * L1 - L2 * L2) / (2.0 * L1 * L2)
assert -1.0 <= c2 <= 1.0
q2_recovered = -math.acos(c2)  # elbow-down branch for this example
q1_recovered = math.atan2(y, x) - math.atan2(
    L2 * math.sin(q2_recovered), L1 + L2 * math.cos(q2_recovered)
)
assert abs(q1_recovered - q1) < 1e-10
assert abs(q2_recovered - q2) < 1e-10
print(f"x={x:.4f} m, y={y:.4f} m; IK=({math.degrees(q1_recovered):.1f}, {math.degrees(q2_recovered):.1f}) deg")
```

預期輸出：`x=0.4330 m, y=0.0500 m; IK=(30.0, -60.0) deg`。這是可達且非全伸直的平面二連桿例子，不涵蓋關節限位、碰撞或多自由度冗餘；Phase 3 的 IK 模組必須另外檢查這些條件。

### Planning and control trade-offs / 規劃與控制取捨

Khatib 於 1986 年發表的人工勢場方法把避障納入即時運動控制，並討論移動障礙物及機械臂連桿避障。[5] 對本模擬器而言，局部勢場易於連續更新，但可能陷入局部極小值；因此應把它視為局部反應層，並以全域路徑或可恢復任務狀態處理死結。課程地圖要求比較方法，而非預設單一演算法勝出。

視覺伺服可從影像特徵誤差閉迴路控制機器人；Hutchinson、Hager 與 Corke 的 1996 年教程整理了位置式（PBVS）和影像式（IBVS）等視覺伺服架構。[6] 本階段先要求模擬相機輸出目標位置或影像特徵，再測量延遲、噪聲與閉迴路誤差；不把「有相機」等同於完整視覺理解。

## Three design disagreements / 三個設計分歧

1. **D-H 表格或直接座標鏈。** D-H 參數提供一致的串聯關節表示法，CUHK MAEG3060 將其列為課程核心。[1] 直接齊次矩陣或螺旋表示可能更貼合程式資料結構。判準：對同一機械臂比對轉換結果、參數易錯點、擴展維護成本；不得把一種記號說成唯一正確表示。
2. **全域路徑或局部即時避障。** Khatib 1986 展示人工勢場對即時避障的控制觀點。[5] 全域規劃較能處理整體可達路徑，但需場景模型及重規劃策略；局部方法反應快，卻可能卡在局部極小值。判準：障礙場景通過率、碰撞率、重規劃時間及死結復歸能力。
3. **PBVS 或 IBVS。** PBVS 先估計三維姿態再控制，依賴相機標定和幾何估計；IBVS 直接以影像特徵誤差控制，避免部分三維重建步驟，但影像特徵與運動的關係可能非線性且受視野限制。[6] 判準：在指定相機模型下量測收斂、視野丟失、標定偏差敏感度和運算延遲。

## Five diagrams for the project / 五張專屬圖表

### 1. Six-week dependency map / 六週依賴圖

```mermaid
flowchart TD
    W13[W13 Frames and FK / 座標與正解] --> W14[W14 IK and Jacobian / 逆解與Jacobian]
    W14 --> W15[W15 Trajectory and control / 軌跡與控制]
    W13 --> W16[W16 FSM and sensing / 狀態機與感測]
    W15 --> W17[W17 Vision and avoidance / 視覺與避障]
    W16 --> W17
    W17 --> W18[W18 Integration review / 整合審查]
```

### 2. Warehouse task state machine / 倉庫任務狀態機

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Localize: task accepted
    Localize --> Plan: pose valid
    Localize --> Recover: pose invalid
    Plan --> Execute: path and IK valid
    Plan --> Recover: no feasible path
    Execute --> VerifyPickup: grasp action complete
    VerifyPickup --> Deliver: object detected
    VerifyPickup --> Recover: grasp failed
    Deliver --> VerifyDrop: drop action complete
    VerifyDrop --> Idle: destination confirmed
    Execute --> SafeStop: limit or collision risk
    SafeStop --> Recover: operator or test reset
    Recover --> Localize: retry allowed
```

### 3. Manipulator model-to-command chain / 機械臂模型至命令鏈

```mermaid
flowchart LR
    q[Joint state q] --> FK[Forward kinematics]
    FK --> pose[End-effector pose]
    goal[Task goal] --> IK[Bounded inverse kinematics]
    IK --> qc[Joint target]
    qc --> traj[Time-scaled trajectory]
    traj --> ctrl[Feedback controller]
    ctrl --> q
    FK --> J[Jacobian and singularity check]
    J --> IK
```

### 4. Perception-agent-control responsibility boundary / 感知、Agent 與控制責任邊界

```mermaid
sequenceDiagram
    participant Cam as Camera
    participant Per as Perception
    participant Ag as Agent/FSM
    participant Plan as Planner/IK
    participant Ctrl as Controller
    Cam->>Per: timestamped observation
    Per-->>Ag: target estimate plus confidence
    Ag->>Ag: validate task and safety state
    Ag->>Plan: bounded goal request
    Plan-->>Ag: feasible trajectory or failure
    Ag->>Ctrl: validated trajectory
    Ctrl-->>Ag: tracking and limit status
    Ag->>Cam: request next observation
```

## Phase completion package / 階段交付物

- **Simulator:** 影片或可重跑操作紀錄，展示由任務接受到取放完成的完整 FSM；另展示至少一種感測失敗或規劃失敗後的安全復歸。
- **Technical note:** 座標慣例、FK/IK 方程、關節界限、軌跡假設、控制器設定及模組介面；以一組可重現參數報告末端誤差、碰撞數、完成時間與最大關節速度。
- **Verification:** 執行正常、不可達目標、近奇異姿態、障礙阻擋、感測逾時五類測試；記錄預期結果與實際結果。安全停止須優先於任務完成率。
- **Extension brief:** 從智能感知、智慧材料/MEMS、進階或醫療機器人、軟體機器人中選一項，說明它改變哪個系統需求，並提出一個可量測實驗。

## Repository links / 資料夾導覽

- [Phase 3 parent: 24-Week Weekend Bootcamp](../README.md)
- [Phase 1–4 bootcamp directory](../)
- 主幹課程資料夾依 Core courses 表中的相對路徑進入；本 README 不新增或推定尚未列出的檔案。
- [Week plans](../../week-plans/)
- [Demos](../../demos/)

## References / 參考資料

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK MAE course descriptions"
[3]: https://manipulation.csail.mit.edu/Fall2021/ "MIT Robotic Manipulation Fall 2021"
[4]: https://see.stanford.edu/Course/CS223A/31 "Stanford CS223A Introduction to Robotics"
[5]: https://journals.sagepub.com/doi/10.1177/027836498600500106 "Khatib 1986 Real-Time Obstacle Avoidance"
[6]: https://faculty.cc.gatech.edu/~seth/ResPages/pdfs/HutHagCor96.pdf "Hutchinson, Hager, and Corke 1996 A Tutorial on Visual Servo Control"
