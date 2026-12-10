# Phase 1: Foundations (Week 1–6)

**Purpose / 用途**：This is the six-week navigation map for Phase 1 of the 24-week weekend bootcamp. It links the foundation courses to one engineering outcome: a planar 3R arm whose pose, motion, and first-order dynamics can be reasoned about and simulated. It is a map, not a replacement for the course notes in each linked folder. / 本文件是 24 週週末訓練營第一階段的六週導覽圖。它把基礎課程連到同一工程成果：能分析並模擬平面 3R 機械臂的位置、運動與初步動力學。本文件是地圖，不取代各課程資料夾中的詳細筆記。

**Focus / 範圍**: mathematics, physics, mechanics, materials, circuits, and thermodynamics. Keep calculations in SI units; NIST lists metre (m), kilogram (kg), second (s), kelvin (K), and ampere (A) among the seven SI base units. [1] / 主題包括數學、物理、力學、材料、電路與熱力學。計算採 SI 制；NIST 列出的七個基本單位包括公尺（m）、公斤（kg）、秒（s）、克耳文（K）與安培（A）。[1]

## Phase outcome / 階段成果

By the end of Week 6, the learner should be able to:

- translate a robot-arm sketch into dimensions, joint variables, coordinate frames, and units;
- compute planar 3R forward kinematics and plot a joint-space path;
- explain a static load path and estimate a simple torque or link stress;
- distinguish kinematics (motion description) from kinetics (motion causes), then build a transparent first-order inertia/friction model;
- state which assumptions the model uses and compare simulation output with a hand calculation.

完成第 6 週後，學習者應能把機械臂草圖轉成尺寸、關節變數、座標系與單位；計算平面 3R 正運動學並繪製關節空間路徑；說明靜態荷載路徑並估算簡單力矩或桿件應力；區分描述運動的運動學與研究運動成因的動力學，建立透明的一階慣量／摩擦模型；並能說明模型假設及以手算核對模擬結果。

CUHK describes MAEG2020 as an introduction to statics and dynamics, including kinematics, kinetics, energy, and momentum for particles and rigid bodies. The simulator thread here is a project integration exercise, not a claim that every listed course teaches robotics. [2] / CUHK 將 MAEG2020 說明為靜力學與動力學入門，涵蓋質點與剛體的運動學、動力學、能量及動量。本地圖的模擬器主線是跨科整合練習，不表示每門列出的課都教授機器人學。[2]

## Six-week route / 六週路徑

| Week / 週 | Main study / 主修內容 | Course folders / 課程資料夾 | 3R arm checkpoint / 機械臂檢核點 |
|---|---|---|---|
| 1 | Programming, vectors, units, and free-body diagrams / 程式、向量、單位與自由體圖 | `ENGG1110_Programming/`, `ENGG1120_Linear_Algebra/`, `PHYS1110_Engineering_Physics/`, `MAEG2020_Engineering_Mechanics/` | Define a frame convention, link lengths, joint angles, and one reproducible test pose. / 定義座標慣例、桿長、關節角與一組可重現的測試姿勢。 |
| 2 | Single-variable calculus and planar rigid-body kinematics / 單變數微積分與平面剛體運動學 | `MATH1510_Calculus/`, `MAEG2020_Engineering_Mechanics/`, `PHYS1110_Engineering_Physics/` | Derive end-effector position and estimate velocity by a finite difference. / 推導末端位置，並用有限差分估計速度。 |
| 3 | Multivariable calculus, matrices, Jacobian intuition / 多變數微積分、矩陣與 Jacobian 直觀 | `ENGG1130_Multivariable_Calculus/`, `ENGG1120_Linear_Algebra/`, `ENGG2740_Differential_Equations/` | Compare a small joint-angle perturbation with the predicted Cartesian displacement. / 比較微小關節角變化與預測的笛卡兒位移。 |
| 4 | Statics, torque, work-energy, and material response / 靜力學、力矩、功與能、材料反應 | `MAEG2020_Engineering_Mechanics/`, `MAEG3010_Mechanics_of_Materials/`, `EEEN3030_Engineering_Materials/` | Draw a free-body diagram for a loaded link; estimate a joint torque and a nominal axial stress. / 為受載桿件畫自由體圖，估計關節力矩與名義軸向應力。 |
| 5 | Rotational inertia, friction, thermal and electrical interfaces / 轉動慣量、摩擦、熱與電氣介面 | `MAEG2020_Engineering_Mechanics/`, `MAEG2030_Thermodynamics/`, `ELEG2202_Electric_Circuits/`, `EEEN3030_Engineering_Materials/` | Add a stated lumped inertia and viscous-friction term; identify where actuator current/heat enters the system boundary. / 加入明確的集中慣量與黏性摩擦項，指出致動器電流與熱如何進入系統邊界。 |
| 6 | Differential equations, complex variables, integration and review / 微分方程、複變數、整合與複習 | `ENGG2740_Differential_Equations/`, `ENGG2720_Complex_Variables/`, all relevant folders / 相關資料夾 | Produce a validated forward-kinematics plot and a short joint-space trajectory; explain model limits. / 交付經驗證的正運動學圖與短關節空間軌跡，並交代模型限制。 |

**Priority**: start with `MAEG2020_Engineering_Mechanics/` because its statics/dynamics concepts support the arm load and motion models. This priority is for this bootcamp project; it does not change CUHK prerequisites or official course sequencing. / **優先次序**：先讀 `MAEG2020_Engineering_Mechanics/`，因其靜力學與動力學概念支援機械臂荷載和運動模型。這是本訓練營專案的排序，不代表 CUHK 的先修要求或正式課程次序。

## Concept route / 概念路徑

A useful distinction throughout the phase is **model → predict → check**. The model uses geometry and physical laws; prediction gives pose, force, or response; checks expose sign, unit, and assumption errors. The MIT Engineering Dynamics course likewise organizes undergraduate work around kinematics, force-momentum, work-energy, virtual work, and Lagrange's equations. [3] / 整個階段可用「建模→預測→檢查」串連：模型使用幾何與物理定律；預測產生位置、力或系統反應；檢查則找出正負號、單位和假設的錯誤。MIT 工程動力學課程也以運動學、力－動量、功－能、虛功與 Lagrange 方程等內容組織本科學習。[3]

### Diagram 1 — phase dependency / 階段依賴圖

```mermaid
flowchart LR
  A[Week 1: units, vectors, code] --> B[Weeks 2–3: calculus, kinematics]
  B --> C[Week 4: statics, materials]
  C --> D[Week 5: inertia, friction, interfaces]
  D --> E[Week 6: ODEs and integration]
  E --> F[3R arm: pose, path, model check]
  A --> F
```

### Diagram 2 — coordinate chain / 座標鏈

```mermaid
flowchart LR
  W[World frame 0] --> J1[Joint 1: theta1]
  J1 --> L1[Link 1: length L1]
  L1 --> J2[Joint 2: theta2]
  J2 --> L2[Link 2: length L2]
  L2 --> J3[Joint 3: theta3]
  J3 --> L3[Link 3: length L3]
  L3 --> E[End effector]
```

For a planar arm with link lengths `L1,L2,L3` and relative revolute angles `q1,q2,q3`, set `s1=q1`, `s2=q1+q2`, and `s3=q1+q2+q3`. Then `x = L1 cos(s1)+L2 cos(s2)+L3 cos(s3)` and `y = L1 sin(s1)+L2 sin(s2)+L3 sin(s3)`. Angles are in radians in code. Forward kinematics is developed in Lynch and Park's *Modern Robotics* (2017), Chapter 4. [4] / 對桿長 `L1,L2,L3`、相對轉動角 `q1,q2,q3` 的平面手臂，令 `s1=q1`、`s2=q1+q2`、`s3=q1+q2+q3`，則 `x = L1 cos(s1)+L2 cos(s2)+L3 cos(s3)`、`y = L1 sin(s1)+L2 sin(s2)+L3 sin(s3)`。程式使用弧度。Lynch 與 Park 的《Modern Robotics》（2017）第 4 章介紹正運動學。[4]

### Diagram 3 — simulator model loop / 模擬器建模循環

```mermaid
flowchart TD
  G[Geometry and frames] --> K[Forward kinematics]
  K --> P[Pose and path]
  P --> V[Velocity and acceleration]
  V --> D[Inertia and friction model]
  D --> S[Simulation]
  S --> H[Hand-check units and limiting cases]
  H --> G
```

### Diagram 4 — load path / 荷載路徑

```mermaid
flowchart LR
  T[Payload force] --> E[End-effector interface]
  E --> L3[Link 3 bending and axial load]
  L3 --> J3[Joint 3 reaction torque]
  J3 --> L2[Link 2 load]
  L2 --> J2[Joint 2 reaction torque]
  J2 --> L1[Link 1 and base]
  L1 --> B[Support and ground]
```

The load-path drawing is a bookkeeping aid: identify external forces and moments, then enforce equilibrium at each chosen cut. For a uniform axial member, nominal stress is `sigma = F/A`; for a rotating rigid body about a fixed axis, `sum(tau) = I alpha`. The latter is the fixed-axis form presented by OpenStax. [5] / 荷載路徑圖是力學記帳工具：先找出外力與力矩，再對選定截面逐一套用平衡條件。均勻軸向桿件的名義應力為 `sigma = F/A`；固定軸剛體的轉動方程為 `sum(tau) = I alpha`。OpenStax 說明了此固定軸形式。[5]

### Diagram 5 — evidence and validation gates / 證據與驗證關卡

```mermaid
flowchart LR
  A[Write assumptions] --> B[Derive equation]
  B --> C[Compute one test case]
  C --> D{Units and sign consistent?}
  D -- no --> B
  D -- yes --> E[Run Python check]
  E --> F{Matches hand result?}
  F -- no --> A
  F -- yes --> G[Record limits and result]
```

## Checkpoint problem / 階段整合練習

**Problem / 題目.** A planar 3R arm has link lengths `L1=0.30 m`, `L2=0.25 m`, and `L3=0.15 m`. Its relative joint angles are `q=(30°, −20°, 10°)`. Compute the end-effector `(x,y)` and orientation `phi=q1+q2+q3`. Then use the code below to verify the result. Report the workspace assumption and explain why correct position alone does not validate a dynamic model. / 一支平面 3R 手臂的桿長為 `L1=0.30 m`、`L2=0.25 m`、`L3=0.15 m`，相對關節角為 `q=(30°, −20°, 10°)`。計算末端 `(x,y)` 及方向角 `phi=q1+q2+q3`，再用下方程式驗算。寫明工作平面假設，並解釋為何位置正確仍不足以驗證動力學模型。

```python
from math import cos, sin, pi

L = (0.30, 0.25, 0.15)  # m
q = tuple(deg * pi / 180.0 for deg in (30.0, -20.0, 10.0))  # rad
s1 = q[0]
s2 = q[0] + q[1]
s3 = q[0] + q[1] + q[2]
x = L[0] * cos(s1) + L[1] * cos(s2) + L[2] * cos(s3)
y = L[0] * sin(s1) + L[1] * sin(s2) + L[2] * sin(s3)
phi = sum(q)
print(f"x={x:.6f} m, y={y:.6f} m, phi={phi * 180 / pi:.1f} deg")
assert abs(x - 0.646963) < 0.001
assert abs(y - 0.244715) < 0.001
assert abs(phi * 180 / pi - 20.0) < 1e-9
```

Expected output is approximately `x=0.646963 m, y=0.244715 m, phi=20.0 deg`. The check uses a base-fixed planar frame, rigid links, and positive counter-clockwise angles. It tests geometry only; dynamics also needs mass distribution, inertia, applied loads, and a friction assumption. / 預期輸出約為 `x=0.646963 m, y=0.244715 m, phi=20.0 deg`。本檢查假設基座固定的平面座標系、剛性桿件及逆時針為正。它只測幾何；動力學還需要質量分布、慣量、外加負載及摩擦假設。

## Weekly practice and evidence / 每週練習與證據

Complete one small, inspectable artifact each week. Keep intermediate results in the course folder's `exercises/` or `code/` directory; this map itself does not prescribe creating new files elsewhere.

1. **Week 1:** Write a units-and-sign convention and a free-body diagram for one horizontal link. Record each force in N and each length in m. / 寫下單位與正方向慣例，並畫出一條水平桿的自由體圖；力用 N、長度用 m。
2. **Week 2:** Hand-calculate the 3R test pose above, then derive planar position from the geometry. / 手算上述測試姿勢，再由幾何推導平面末端位置。
3. **Week 3:** Perturb `q2` by `0.001 rad`; estimate `dx/dq2` and `dy/dq2` with a finite difference. Compare with the derivative of the position equations. / 將 `q2` 改變 `0.001 rad`，以有限差分估計 `dx/dq2`、`dy/dq2`，並與位置方程的導數比較。
4. **Week 4:** Apply a `2.0 N` downward tip load and estimate the base moment for a horizontal, fully extended arm. State clearly that the estimate ignores distributed link weight. / 對水平完全伸展手臂的末端施加 `2.0 N` 向下載荷，估算基座力矩，並明確指出忽略桿件分布重量。
5. **Week 5:** For a fixed-axis test rotor with `I=0.020 kg·m²`, `tau=0.10 N·m`, and opposing viscous coefficient `b=0.005 N·m·s/rad`, use `I alpha = tau-b omega` at `omega=4.0 rad/s` to calculate `alpha`. / 對固定軸測試轉子，取 `I=0.020 kg·m²`、`tau=0.10 N·m`、反向黏性係數 `b=0.005 N·m·s/rad`，在 `omega=4.0 rad/s` 時以 `I alpha=tau-b omega` 計算 `alpha`。
6. **Week 6:** Plot the checkpoint pose and a joint-space interpolation between two poses; label axes and units, and note that a straight joint-space interpolation is not generally a straight Cartesian path. / 繪出測試姿勢及兩姿勢間的關節空間插值，標示座標軸與單位，並註明直線關節空間插值通常不會形成直線笛卡兒路徑。

MIT's dynamics materials include particle/rigid-body force-momentum and energy methods, while Modern Robotics treats kinematics and robot motion planning in a robotics-specific sequence; this route deliberately starts with geometry and introduces dynamics only after statics and physical properties. [3] [4] / MIT 動力學教材涵蓋質點／剛體的力－動量及能量方法；《Modern Robotics》則以機器人特有順序處理運動學與運動規劃。本路徑刻意先學幾何，再於靜力學和物理性質之後引入動力學。[3] [4]

## Course directory index / 課程資料夾索引

Priority stars indicate this bootcamp's project relevance, not official CUHK credit weight or prerequisite status.

| Course | Course title / 課程名稱 | Project priority | Folder / 資料夾 |
|---|---|---:|---|
| ENGG1110 | Problem Solving By Programming | ★★★ | `ENGG1110_Programming/` |
| ENGG1120 | Linear Algebra for Engineers | ★★★ | `ENGG1120_Linear_Algebra/` |
| ENGG1130 | Multivariable Calculus for Engineers | ★★★ | `ENGG1130_Multivariable_Calculus/` |
| MATH1510 | Calculus for Engineers | ★★★ | `MATH1510_Calculus/` |
| PHYS1110 | Engineering Physics | ★★★ | `PHYS1110_Engineering_Physics/` |
| **MAEG2020** | **Engineering Mechanics** | ★★★★★ | `MAEG2020_Engineering_Mechanics/` |
| MAEG3010 | Mechanics of Materials | ★★★★ | `MAEG3010_Mechanics_of_Materials/` |
| MAEG2030 | Thermodynamics | ★★★ | `MAEG2030_Thermodynamics/` |
| EEEN3030 | Engineering Materials | ★★★ | `EEEN3030_Engineering_Materials/` |
| ELEG2202 | Fundamentals of Electric Circuits | ★★★★ | `ELEG2202_Electric_Circuits/` |
| ENGG2720 | Complex Variables for Engineers | ★★ | `ENGG2720_Complex_Variables/` |
| ENGG2740 | Differential Equations for Engineers | ★★★ | `ENGG2740_Differential_Equations/` |

CUHK's current MAE programme page describes MAEG2030 as covering heat, work, first and second laws, entropy, cycles, and refrigeration; MAEG3010 covers elasticity, stress/strain, torsion, beam stresses/deflection, pressure vessels, columns, and buckling. These links support the sequencing above. Check the department's current page for course offerings and any later curriculum changes. [2] / CUHK 現行 MAE 課程頁指出 MAEG2030 涵蓋熱、功、熱力學第一與第二定律、熵、循環及冷凍；MAEG3010 涵蓋彈性、應力／應變、扭轉、樑應力／撓度、壓力容器、柱及挫屈。這些課程內容支援上述排序。開課狀況與日後課程變更請以學系最新頁面為準。[2]

## Existing course-folder convention / 課程資料夾既有慣例

Each course folder should contain, as it is developed, its own `README.md` with 5 Mental Models, 3 Expert Disagreements, and 10 Deep Questions; `notes.md` for detailed notes; `exercises/` for practice; and `code/` for runnable Python or simulation. This phase index stays an index and does not duplicate those course-level deliverables. / 各課程資料夾逐步建立自己的 `README.md`（5 個心智模型、3 個專家分歧、10 個深度問題）、詳細筆記 `notes.md`、練習目錄 `exercises/`，以及可執行 Python 或模擬程式目錄 `code/`。本階段索引維持索引用途，不重複代寫各課程層級交付物。

## References / 參考資料

[1]: https://www.nist.gov/pml/owm/metric-si/si-units "NIST SI Units"
[2]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK MAE course descriptions"
[3]: https://ocw.mit.edu/courses/2-003sc-engineering-dynamics-fall-2011/ "MIT OpenCourseWare Engineering Dynamics Fall 2011"
[4]: https://hades.mech.northwestern.edu/images/7/7f/MR.pdf "Lynch and Park Modern Robotics preprint 2017"
[5]: https://openstax.org/books/university-physics-volume-1/pages/10-7-newtons-second-law-for-rotation "OpenStax University Physics Newton's Second Law for Rotation"
