# MAEG5090 Topics in Robotics

**Phase 4 — Integration and FYP | Priority: ★★★★**

MAEG5090 studies classical and current robotics through practical examples. CUHK lists linear and nonlinear control, optimization, path planning, visual servoing, robot kinematics and dynamics, and machine learning; example domains include mobile manipulation, bio-inspired and humanoid robots, walking, rehabilitation, medical robotics, cable-driven robots, and autonomous ground, water, and aerial vehicles. This guide turns that scope into a focused research-style study using the bootcamp hybrid arm and soft gripper. [1]

> 本課以實際機器人案例學習經典與前沿題目。中大列出的核心包括線性與非線性控制、最佳化、路徑規劃、視覺伺服、機器人運動學與動力學及機器學習；案例涵蓋移動操作、生物啟發與人形機器人、步行、復康、醫療、纜索驅動及自主地面／水面／空中載具。本指南把範圍落實為 bootcamp 混合機械臂與軟夾爪的研究型專題。[1]

**Use of this file:** course study guide and small-project map, not an official CUHK syllabus. Keep the course code MAEG5090. The four-phase bootcamp folder structure remains unchanged.

## Learning outcomes and project boundary

By the end, the learner should be able to:

1. Express a robot configuration and end-effector pose with consistent frames and units.
2. Formulate a visual-servoing or motion-planning problem with an explicit objective and constraints.
3. Choose a controller that accounts for contact, uncertainty, and actuator limits.
4. Compare an integrated perception–planning–control system against a fair baseline.
5. Report repeatable evaluation, failure cases, and limitations rather than only a successful demonstration.

**Research question:** For a tabletop pick-and-place task with a rigid arm and compliant gripper, does image-based visual servoing with compliant contact improve successful grasp rate or reduce peak contact force versus a fixed-pose open-loop baseline, under controlled object-pose perturbations?

**Scope and measures:** use one arm, one gripper, one object family, and a bounded reachable workspace. Record at least 30 trials per condition if resources permit. Report success proportion, position error in mm, peak measured contact force in N, cycle time in s, and failures by category. Keep object, lighting, camera, payload, and safety limits constant. Do not claim statistical significance from a small convenience sample; provide counts and uncertainty intervals.

## Five core mental models — 5MM

### 1. A robot is a chain of coordinate transformations

For a serial arm, the tool pose is the product of link transforms: `T_0e(q) = T_01(q_1) … T_(n−1)n(q_n)`. The rotation belongs to `SO(3)` and the rigid transform to `SE(3)`. Frame labels matter: `T_ab` maps coordinates expressed in frame `b` into frame `a`. Lynch and Park (2017) build robot motion on configuration spaces and rigid-body transformations. [2]

**Numerical check:** two planar links of lengths `l1 = 0.30 m`, `l2 = 0.20 m`, at `q1 = 30°`, `q2 = 60°`, have endpoint `x = l1 cos q1 + l2 cos(q1+q2) = 0.2598 m` and `y = l1 sin q1 + l2 sin(q1+q2) = 0.3500 m` (rounded). Angles are in radians in computation.

> 串聯手臂的末端位姿是各連桿變換矩陣的乘積。`T_ab` 把在 b 座標系中的座標轉換到 a 座標系；上下標不能省略。上述平面二連桿例子得末端約 `(0.2598, 0.3500) m`。計算時先把角度換成弧度。

### 2. The Jacobian is the local interface between motion and force

For small joint velocity, end-effector twist is `V = J(q) q̇`. Near singular configurations, small desired Cartesian motion may require large joint speeds. For static ideal force mapping, virtual work gives `τ = JᵀF`. This couples kinematics, control, and contact rather than making them separate modules.

> 雅可比矩陣把關節速度映射為末端速度，也把末端力映射為關節力矩。接近奇異點時，所需關節速度可能急升；因此規劃器與控制器必須共用速度、力矩限制。

### 3. Contact is a dynamics problem, not just a pose problem

A successful grasp requires compatible geometry, friction, force, and object dynamics. A position command alone does not specify safe interaction. Hogan's impedance-control work (1985) frames interaction through desired dynamic relation between motion and force. [3]

> 抓取不只是「到達某個位置」。接觸幾何、摩擦、夾持力與物體運動都會改變結果。Hogan（1985）的阻抗控制以運動—力的動態關係描述互動，而非只追蹤位置。[3]

### 4. Perception and control must close the loop

Image-based visual servoing controls image features directly. A common local law is `ṡ = L_s v_c`, where `s` is the feature vector, `L_s` its interaction matrix, and `v_c` camera velocity. With desired feature error `e = s − s*`, one uses `v_c = −λ L_s⁺ e` in an ideal local model. Chaumette and Hutchinson (2006) explain image-based and position-based visual servoing and their trade-offs. [4]

> 視覺伺服把影像量測放進回授迴路。若特徵誤差為 `e=s−s*`，局部控制律可寫成 `v_c=−λL_s⁺e`。影像深度、遮擋、延遲及特徵追蹤錯誤都會影響收斂，不能只看理想方程。[4]

### 5. A result is only as strong as its evaluation design

A robot experiment needs a named baseline, repeated trials, operational success definition, hardware and software details, and failure reporting. ISO 9283:1998 specifies performance criteria and related test methods for manipulating industrial robots; it remains the current edition, confirmed in 2021. It is relevant when measuring industrial manipulator performance, but does not by itself define a complete research evaluation for a soft-gripper task. [5]

> 實驗結果須有明確基線、成功定義、重複試驗、硬軟體版本及失敗紀錄。ISO 9283:1998 是工業機械人性能準則與測試方法標準，ISO 頁面指出該版於 2021 年確認仍有效；它不會替軟夾爪研究自動定義完整評估方案。[5]

## Three consequential disagreements — 3DG

### 1. Image-based versus position-based visual servoing

**Image-based view:** control image error directly; this can avoid full 3-D reconstruction and may tolerate some calibration error. **Position-based view:** estimate pose in 3-D, then control Cartesian error; the task geometry is easier to interpret but depends on calibration and pose estimation. Chaumette and Hutchinson (2006) treat these as different design choices, not one universally superior method. Decide by testing task error, calibration sensitivity, feature visibility, and collision constraints. [4]

> **影像式觀點：**直接控制影像特徵誤差，可減少對完整 3D 重建的依賴。**位置式觀點：**先估計 3D 位姿，再控制笛卡兒誤差，幾何約束較直觀，但受標定與位姿估計影響。Chaumette 與 Hutchinson（2006）呈現兩種不同選擇；應按任務、標定敏感度、特徵可見性與避障需求比較。[4]

### 2. Simulation and domain randomization versus hardware-first development

**Simulation-first:** scales data and allows risky policies to be screened safely. Tobin et al. (2017) trained object localization with randomized synthetic visual domains and reported 1.5 cm accuracy in their specific real-world task. **Hardware-first:** exposes backlash, compliance, sensing delay, friction, and unmodelled contact early. Neither proves transfer by itself. Use simulation for controlled sweeps, then test on hardware with a predeclared transfer gap and safety envelope. [6]

> **先模擬：**可大量產生資料並先排除危險策略。Tobin 等人（2017）以隨機化合成影像訓練物件定位，在其特定實驗中報告 1.5 cm 準確度。**先硬體：**較早暴露背隙、柔順性、延遲及接觸誤差。兩者都不能單獨證明可轉移；可先用模擬控制變因，再在預設安全範圍內測硬體。[6]

### 3. Geometric precision versus compliant adaptation in grasping

**Precision-first:** rigid fingers and accurate pose control can yield repeatable grasps for known geometry. **Compliance-first:** soft fingers adapt to uncertain shapes and distribute contact, but deformation makes state estimation and force interpretation harder. Shintake et al. (2018) review soft-gripper principles, materials, sensing, and design trade-offs. A fair comparison fixes task and payload, reports both success and damage/contact measures, and does not equate softness with safety. [7]

> **精確幾何派：**剛性指爪配合準確位姿，可在已知形狀上重複抓取。**柔順適應派：**軟指爪可貼合不確定形狀，但變形令狀態與力的估測更困難。Shintake 等人（2018）整理軟夾爪原理、材料、感測與設計取捨。比較時須固定任務與負載，同時量度成功率及接觸／損傷指標。[7]

## Ten questions for deep understanding — 10Q

1. Which coordinate frames define camera, base, tool, and object pose in your experiment?
2. What measurable event marks grasp success: lift height, hold duration, or placement tolerance?
3. What is the strongest fair baseline for the same arm, gripper, and object set?
4. How does the smallest singular value of `J(q)` change along the planned path?
5. When does image-based visual servoing fail because features leave the field of view?
6. Which quantities are directly measured, estimated, or assumed in the contact controller?
7. What source of sim-to-real mismatch is expected to dominate, and how would you isolate it?
8. How many trials support the reported success rate, and what uncertainty interval accompanies it?
9. Which negative result would falsify the proposed benefit of compliance?
10. Can another learner reproduce one result using your code, calibration, object specification, and protocol?

> **深度問題（中）：**座標系如何定義？抓取成功的操作性判準是甚麼？基線是否公平？路徑上雅可比矩陣何處接近奇異？影像特徵何時離開視野？控制器中哪些量是量測、估計或假設？模擬與實機差距最大來源為何？試驗次數及不確定區間是否足夠？甚麼反例會推翻柔順性的優勢？他人能否依照程式、標定與流程重現結果？

## Five focused dives — 5DD

### A. Frames, forward kinematics, and the Jacobian

**English.** Represent every pose with an explicit transform and frame convention. For a planar two-link arm, `x=l1 cos q1+l2 cos(q1+q2)` and `y=l1 sin q1+l2 sin(q1+q2)`. Differentiating gives `J=[[-l1 sin q1−l2 sin(q1+q2), −l2 sin(q1+q2)],[l1 cos q1+l2 cos(q1+q2), l2 cos(q1+q2)]]`. At a straight configuration, the determinant is zero: one instantaneous direction is lost. Lynch and Park (2017) provide the broader `SE(3)` framework. [2]

**中文。** 每個位姿都要註明所用座標系與變換方向。平面二連桿的正運動學如上，對關節角微分便得雅可比矩陣。手臂伸直時行列式為零，代表瞬時可動方向退化。Lynch 與 Park（2017）的 `SE(3)` 表述可延伸至三維剛體運動。[2]

### B. Visual servoing as feedback

**English.** Feature error is `e=s−s*`. A local image-based law is `v_c=−λL_s⁺e`; `λ>0` sets the nominal convergence rate. The pseudoinverse can amplify noise near rank loss, so implementations should bound velocity and monitor feature visibility. Compare against a position-based controller using identical camera and target conditions. Chaumette and Hutchinson (2006) review both forms. [4]

**中文。** 影像特徵誤差為 `e=s−s*`，局部控制律 `v_c=−λL_s⁺e` 中 `λ>0` 決定名義收斂速度。若矩陣接近降秩，偽逆會放大量測雜訊，因此程式須限制速度並監察特徵是否仍可見。與位置式控制比較時，攝影機與目標條件需一致。[4]

### C. Contact, impedance, and compliant grasping

**English.** A one-dimensional impedance target is `M_d ẍ + B_d ẋ + K_d(x−x_d)=F_ext`, where `M_d` is kg, `B_d` is N·s/m, `K_d` is N/m, displacement is m, and force is N. For a transparent example, `M_d=1 kg`, `B_d=20 N·s/m`, `K_d=100 N/m`, and a constant `F_ext=2 N` yield static deflection `x−x_d=F/K=0.02 m`. This is an illustrative model, not a safe setting for a real arm. Hogan (1985) motivates impedance as an interaction behavior. [3]

**中文。** 一維阻抗目標式為 `M_d ẍ+B_d ẋ+K_d(x−x_d)=F_ext`。其中質量單位 kg、阻尼 N·s/m、剛度 N/m、位移 m、力 N。例取 `M_d=1 kg`、`B_d=20 N·s/m`、`K_d=100 N/m`、外力 `2 N`，靜態偏移為 `F/K=0.02 m`。此為說明模型，不是實機安全參數。Hogan（1985）以阻抗描述互動行為。[3]

### D. Planning under constraints

**English.** A path planner searches collision-free configurations; a trajectory adds timing and derivative limits. A useful objective is `J = Σ_k (w_p ||p_k−p_goal||² + w_u ||u_k||²)`, subject to joint, velocity, and collision constraints. Weights have units unless normalized. Report the actual constraints and sampling resolution; a collision-free coarse path can still fail after interpolation or tracking error.

**中文。** 路徑規劃搜尋無碰撞構形；軌跡再加入時間與速度／加速度限制。可用代價函數平衡末端目標誤差與控制量，但權重需按量綱正規化。應報告關節界限、速度界限及碰撞檢查解析度；離散路徑無碰撞，不代表插值或追蹤後仍安全。

### E. Evaluation and reproducibility

**English.** Define success before collecting data. For example: object lifted at least `50 mm`, held for `2 s`, then placed within `10 mm` of the target without dropping. Record each binary outcome and all continuous metrics, including failed trials. ISO 9283:1998 offers industrial-robot performance criteria and test methods; a soft-gripper study should add task-specific force and object-integrity measures. [5]

**中文。** 收集資料前先定義成功，例如物件升高至少 `50 mm`、維持 `2 s`，並在目標 `10 mm` 內放置且未掉落。每次試驗都記錄成功／失敗與連續量測，不能只挑成功案例。ISO 9283:1998 提供工業機械人性能測試準則；軟夾爪研究還需加入任務相關的接觸力與物件完整性指標。[5]

## Ten worked studies and executable Python — 10SL

Run each block with Python 3. It uses only the standard library. Values are teaching examples, not certified robot settings.

### 1. Two-link forward kinematics

**問題：** `l1=0.30 m`、`l2=0.20 m`、`q1=30°`、`q2=60°`，求末端座標。公式為 `x=l1 cos q1+l2 cos(q1+q2)`，`y=l1 sin q1+l2 sin(q1+q2)`。

```python
import math
l1, l2 = 0.30, 0.20
q1, q2 = math.radians(30), math.radians(60)
x = l1*math.cos(q1) + l2*math.cos(q1+q2)
y = l1*math.sin(q1) + l2*math.sin(q1+q2)
print(round(x, 4), round(y, 4))  # 0.3098 0.25
```

### 2. Differential motion

**問題：** 用有限差分驗證 `x` 對 `q1` 的導數。取小擾動 `ε=10⁻⁶ rad`，比較解析式與中心差分。

```python
import math
l1, l2, q1, q2 = 0.3, 0.2, 0.4, -0.7
eps = 1e-6
def x(a): return l1*math.cos(a) + l2*math.cos(a+q2)
analytic = -l1*math.sin(q1) - l2*math.sin(q1+q2)
numeric = (x(q1+eps)-x(q1-eps))/(2*eps)
print(round(analytic, 8), round(numeric, 8))
```

### 3. Singular-value warning from determinant

**問題：** 平面二連桿伸直時 `det(J)=l1*l2*sin(q2)` 為零。驗算 `q2=0` 與 `q2=π/2`。

```python
import math
l1, l2 = 0.3, 0.2
for q2 in (0.0, math.pi/2):
    print(round(l1*l2*math.sin(q2), 4))  # 0.0, 0.06
```

### 4. Image-feature proportional control

**問題：** 特徵誤差 `e=(20,-10)` pixels，取簡化單位特徵映射與 `λ=0.5 s⁻¹`。控制量為 `v=−λe`。真實相機需用實際 interaction matrix。

```python
lam = 0.5
error_px = (20.0, -10.0)
velocity_feature = tuple(-lam*e for e in error_px)
print(velocity_feature)  # (-10.0, 5.0)
```

### 5. Static impedance deflection

**問題：** 彈簧剛度 `K=100 N/m` 受力 `F=2 N`，靜態位移 `x=F/K=0.02 m`。

```python
force_N, stiffness_N_m = 2.0, 100.0
x_m = force_N / stiffness_N_m
assert abs(x_m - 0.02) < 1e-12
print(x_m)
```

### 6. Grasp success rate and Wilson interval

**問題：** 30 次有 24 次成功，點估計為 0.80。計算 95% Wilson 區間，避免只報單一比例。

```python
import math
n, x, z = 30, 24, 1.96
p = x/n
den = 1 + z*z/n
center = (p + z*z/(2*n))/den
half = z*math.sqrt(p*(1-p)/n + z*z/(4*n*n))/den
print(round(p, 3), round(center-half, 3), round(center+half, 3))
```

### 7. Paired baseline comparison

**問題：** 同一批五個物件各做兩種方法，列出配對成功差值；不要把配對資料當成互相獨立樣本。

```python
baseline = [1, 0, 1, 0, 1]
servo =    [1, 1, 1, 1, 0]
diff = [b-a for a, b in zip(baseline, servo)]
print(diff, sum(diff)/len(diff))  # [0, 1, 0, 1, -1], 0.2
```

### 8. Reproducible domain randomization

**問題：** 固定隨機種子，產生光照、摩擦係數和相機偏移。記錄範圍與種子，才可重建模擬條件。

```python
import random
rng = random.Random(5090)
for _ in range(3):
    light = rng.uniform(0.6, 1.4)
    friction = rng.uniform(0.3, 0.8)
    camera_mm = rng.uniform(-5.0, 5.0)
    print(round(light, 3), round(friction, 3), round(camera_mm, 2))
```

### 9. Two-dimensional waypoint length

**問題：** 路徑點 `(0,0)→(0.3,0)→(0.3,0.4)` 的幾何長度是 `0.7 m`。這不是完整時間軌跡，也沒有碰撞檢查。

```python
import math
path = [(0.0, 0.0), (0.3, 0.0), (0.3, 0.4)]
length = sum(math.dist(a, b) for a, b in zip(path, path[1:]))
print(round(length, 3))  # 0.7
```

### 10. Small experiment report calculation

**問題：** 由每次位置誤差計算平均值、最大值與單位。所有試次包含失敗例的有效位置讀值；若失敗沒有終點，另列失敗而不要捏造誤差。

```python
errors_mm = [8.2, 11.0, 6.5, 14.1, 9.2]
mean_mm = sum(errors_mm)/len(errors_mm)
max_mm = max(errors_mm)
print(f"mean={mean_mm:.2f} mm; max={max_mm:.1f} mm")
```

**Interpretation / 解讀：** The code blocks test equations and analysis steps; they do not drive hardware. Before connecting a controller, establish an emergency stop, low-speed mode, workspace limits, and a verified force limit with the lab supervisor.

## Five course-specific diagrams — 5MR

### 1. Hybrid arm research system

```mermaid
flowchart LR
  Cam[Camera / 攝影機] --> Per[Target pose and features / 目標位姿與特徵]
  Per --> Plan[Constrained planner / 約束規劃器]
  Plan --> Ctrl[Arm controller / 手臂控制器]
  Ctrl --> Arm[Rigid arm / 剛性手臂]
  Arm --> Grip[Soft gripper / 軟夾爪]
  Grip --> Obj[Object contact / 物件接觸]
  Obj --> Cam
  Force[Force sensor / 力感測器] --> Ctrl
```

### 2. Visual-servo feedback loop

```mermaid
sequenceDiagram
  participant C as Camera
  participant E as Feature estimator
  participant V as Visual servo
  participant R as Robot
  C->>E: image frame / 影像
  E->>V: s and confidence / 特徵與信心度
  V->>V: Compute error and bound command / 計算誤差並限幅
  V->>R: Cartesian velocity / 笛卡兒速度
  R->>C: move and acquire next frame / 移動並取得下一幀
  V-->>R: stop if stale or unsafe / 過期或不安全即停止
```

### 3. Safe grasp state machine

```mermaid
stateDiagram-v2
  [*] --> Calibrate
  Calibrate --> Observe: calibration valid
  Observe --> Approach: target confidence adequate
  Observe --> Fault: target unavailable
  Approach --> ContactCheck: low-speed approach
  ContactCheck --> Close: contact in allowed range
  ContactCheck --> Fault: force limit exceeded
  Close --> LiftTest: grip command complete
  LiftTest --> Place: object held
  LiftTest --> Recover: object slips
  Place --> Observe: release confirmed
  Recover --> Observe: safe reset
  Fault --> [*]: operator reset
```

### 4. Experiment and evidence pipeline

```mermaid
flowchart TD
  Q[Research question / 研究問題] --> H[Operational hypothesis / 可操作假設]
  H --> B[Baseline and treatment / 基線與處理組]
  B --> P[Freeze protocol / 凍結流程]
  P --> T[Repeated trials / 重複試驗]
  T --> D[Raw log: pose, force, time, outcome / 原始紀錄]
  D --> A[Metrics and uncertainty / 指標與不確定性]
  A --> F[Failure analysis / 失敗分析]
  F --> R[Reproducible report / 可重現報告]
```

### 5. Failure diagnosis across the stack

```mermaid
flowchart LR
  Fail[Missed or failed grasp / 抓取失敗] --> Vis{Feature valid? / 特徵有效？}
  Vis -- no --> V[Lighting, occlusion, calibration / 光照、遮擋、標定]
  Vis -- yes --> Reach{Reachable and nonsingular? / 可達且非奇異？}
  Reach -- no --> M[Path, limits, Jacobian / 路徑、界限、雅可比]
  Reach -- yes --> Cont{Contact within limit? / 接觸在界限內？}
  Cont -- no --> C[Compliance, force, friction / 柔順、力、摩擦]
  Cont -- yes --> Eval[Check success definition and logging / 檢查成功定義與紀錄]
```

## Project sequence and deliverables

This MAEG5090 study follows the Phase 4 integration/FYP role: connect prior robotics and control knowledge to one defensible experiment. It does not assign official CUHK teaching weeks or assessments.

1. **Scope note:** one research question, task, hardware configuration, measurable hypothesis, and safety limits.
2. **Evidence map:** read the relevant course material and primary sources; explain why each source informs a design choice. Start with the CUHK course description, Modern Robotics, visual-servoing review, and soft-gripper review. [1] [2] [4] [7]
3. **System model:** coordinate-frame diagram, forward kinematics, camera calibration record, actuator limits, gripper characterization, and uncertainty sources.
4. **Protocol:** baseline and proposed method, randomized trial order where feasible, object set, operational success definition, sample count, metrics, and stop conditions.
5. **Implementation:** versioned code, configuration, data schema, and a dry-run in simulation or safe low-speed mode. Keep random seeds and calibration files with logs.
6. **Results:** raw trial table, success counts, position error, contact-force summary, cycle time, confidence interval, and categorized failures.
7. **Research memo:** claim, evidence, comparison, limitations, reproducibility instructions, and next experiment. State what the data does not establish.

**Completion checklist**

- [ ] Topic and scope are approved by the project supervisor.
- [ ] Key primary/authoritative sources have been read beyond abstracts.
- [ ] Baseline and proposed method differ in one clearly stated factor.
- [ ] Code and protocol pass a dry run; safety stop has been tested.
- [ ] Trial records include unsuccessful outcomes and units.
- [ ] Results include uncertainty and failure analysis.
- [ ] Another learner can reproduce a selected result from the supplied artifacts.

## References

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK Mechanical and Automation Engineering — MAEG5090 course description"
[2]: https://modernrobotics.northwestern.edu/nu-gm-book-resource/foundations-of-robot-motion/ "Lynch and Park, Modern Robotics — Foundations of Robot Motion"
[3]: https://doi.org/10.1115/1.3140702 "Neville Hogan, Impedance Control: An Approach to Manipulation, Part I—Theory, 1985"
[4]: https://doi.org/10.1109/MRA.2006.250573 "François Chaumette and Seth Hutchinson, Visual Servo Control, Part I: Basic Approaches, 2006"
[5]: https://www.iso.org/standard/22244.html "ISO 9283:1998 — Manipulating industrial robots: Performance criteria and related test methods"
[6]: https://arxiv.org/abs/1703.06907 "Josh Tobin et al., Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World, 2017"
[7]: https://doi.org/10.1002/adma.201707035 "Jun Shintake et al., Soft Robotic Grippers, 2018"
