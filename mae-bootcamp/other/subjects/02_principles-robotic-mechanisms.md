# 02 Principles of Robotic Mechanisms

> **用途 / Purpose:** Mech-Eng 自學路徑中的機器人機構學指南，涵蓋平面串聯臂建模、正逆運動學、可達性、奇異點與實作驗證。 / A self-study guide to mechanism modelling, forward and inverse kinematics, reachability, singularities, and implementation for planar serial arms.
>
> **範圍 / Scope:** 本指南以 2R、3R 平面機械臂為主，提供延伸至空間機械臂的座標變換入口。運動學只描述幾何關係，不等於動力學、力控制或安全認證。 / The guide focuses on planar 2R and 3R manipulators, with an entry point to spatial transforms. Kinematics describes geometry; it is not dynamics, force control, or a safety certification.

## Roadmap and original progress record

原筆記列出 12 週自學計劃，並記錄 Week 1 與 Week 2 的活動。以下保留其週次與日期作為 repo 內的進度記錄，不將這些日期視為外部課程日程。 / The original notes record a 12-week study plan and Week 1–2 activities. Dates below are retained as repository progress notes, not as an external course schedule.

| Weeks | Study sequence | Evidence of learning |
|---|---|---|
| 1–2 | 關節、連桿、自由度；2R/3R FK 與幾何 IK；以倉庫取放任務連接感知與動作。 / Joints, links, DOF; 2R/3R FK and geometric IK; connect perception to action in a warehouse pick-and-place task. | 手算一組 FK/IK，並以殘差驗證。 / Hand-calculate one FK/IK case and verify its residual. |
| 3–4 | 座標框架、齊次變換、DH 慣例、Jacobian 與奇異點。 / Frames, homogeneous transforms, DH convention, Jacobians, singularities. | 以兩種建模方式計算同一末端姿態。 / Compute the same end-effector pose with two models. |
| 5–6 | 軌跡、速度映射、限制條件與模擬器中的機構測試。 / Trajectories, velocity mapping, constraints, and mechanism tests in simulation. | 顯示關節限制、碰撞邊界及追蹤誤差。 / Show joint limits, collision boundaries, and tracking error. |
| 7–12 | 機構比較、校準、規劃、硬體介面與整合測試。 / Compare mechanisms, calibrate, plan, and integrate hardware interfaces. | 交付可重現的模型、測試、風險紀錄。 / Deliver a reproducible model, tests, and risk log. |

**既有進度記錄 / Recorded progress:** Week 1（2026-05-15）記錄 3R arm、warehouse scene 與 agent loop demo；Week 2（2026-06-07）記錄 kinematics、IK、sensor fusion 與 actuator selection。這是原文件的本地紀錄，不是經外部核實的課程完成證明。 / Week 1 (2026-05-15) records a 3R arm, warehouse scene, and agent-loop demo; Week 2 (2026-06-07) records kinematics, IK, sensor fusion, and actuator selection. These are local notes, not externally verified course-completion claims.

## Learning outcomes

完成本指南後，學習者應能： / After this guide, learners should be able to:

1. 區分連桿、關節、構形、任務空間、工作空間與自由度。 / Distinguish links, joints, configuration, task space, workspace, and degrees of freedom.
2. 由關節角導出平面 2R/3R 機械臂的末端位置與姿態。 / Derive end-effector position and orientation for planar 2R/3R arms from joint angles.
3. 判斷目標是否可達，並找出多解及奇異構形。 / Determine reachability and identify multiple solutions and singular configurations.
4. 用可執行 Python 實作 IK，並以 FK 殘差測試解。 / Implement IK in executable Python and test solutions using FK residuals.
5. 說明模型假設與機構選擇如何改變任務可行性。 / Explain how model assumptions and mechanism choices affect task feasibility.

## Five mental models (5MM)

### 1. 機構是受關節約束的構形空間

**EN.** A robot arm is a chain of rigid links joined by kinematic pairs. Its configuration is a vector of joint coordinates, `q`; the end-effector pose is a map from configuration space to task space, `T(q)`. A planar revolute joint contributes one coordinate. For an unconstrained planar 3R arm, `q=(θ₁,θ₂,θ₃)` and the end-effector pose has three task coordinates `(x,y,φ)`. Count coordinates only after identifying constraints and joint limits. Lynch and Park (2017) treat configuration, DOF, constraints, task space, and workspace as distinct concepts.[2]

**中.** 機械臂由剛性連桿與運動副連接。構形 `q` 是關節座標向量；末端姿態 `T(q)` 是由構形空間映射至任務空間的函數。平面轉動關節提供一個座標。無額外約束的平面 3R 臂有 `q=(θ₁,θ₂,θ₃)`，末端任務座標為 `(x,y,φ)`。計算自由度時必須同時檢查約束與關節行程。[2]

### 2. FK 是沿機構鏈依序組合變換

**EN.** Forward kinematics (FK) maps joint coordinates to a pose. For planar links of lengths `lᵢ`, define `αᵢ=Σⱼ₌₁ⁱ θⱼ`. Then `x=Σᵢ lᵢ cos αᵢ`, `y=Σᵢ lᵢ sin αᵢ`, and `φ=Σᵢ θᵢ`. Angles are in radians; lengths are in metres. This is a geometric model, so it does not predict torque or transient motion. MIT’s robotics notes explicitly distinguish joint coordinates from Cartesian end-effector coordinates.[1][3]

**中.** 正運動學（FK）把關節座標映射至末端姿態。平面連桿長度為 `lᵢ`，令 `αᵢ=Σⱼ₌₁ⁱ θⱼ`，則 `x=Σᵢ lᵢ cos αᵢ`、`y=Σᵢ lᵢ sin αᵢ`、`φ=Σᵢ θᵢ`。角度用弧度、長度用米。幾何模型不預測扭矩或瞬態運動。[1][3]

### 3. IK 是多值且受可達域限制的反問題

**EN.** Inverse kinematics (IK) asks which `q` satisfies a desired pose. For a 2R arm, `r²=x²+y²` and `c₂=(r²−l₁²−l₂²)/(2l₁l₂)`. A position target is reachable only if `|l₁−l₂|≤r≤l₁+l₂`; when `−1≤c₂≤1`, the elbow branches are `θ₂=±acos(c₂)`. Then `θ₁=atan2(y,x)−atan2(l₂ sin θ₂,l₁+l₂ cos θ₂)`. A 2R arm can match a point, but cannot independently select planar orientation. MIT 2.12 and MIT 6.141 cover planar and multi-link IK; Corke’s toolbox documentation notes that solutions can be absent, unique, multiple, or infinite.[1][3][4]

**中.** 逆運動學（IK）要找出滿足目標姿態的 `q`。2R 臂有 `r²=x²+y²` 及 `c₂=(r²−l₁²−l₂²)/(2l₁l₂)`。位置目標可達的必要且充分幾何條件是 `|l₁−l₂|≤r≤l₁+l₂`；若 `−1≤c₂≤1`，肘部兩分支為 `θ₂=±acos(c₂)`。再以 `θ₁=atan2(y,x)−atan2(l₂ sin θ₂,l₁+l₂ cos θ₂)` 求肩角。2R 可定位點，卻不能獨立指定平面方向。MIT 2.12、MIT 6.141 教材涵蓋平面與多連桿 IK；Corke 工具箱文件指出，解可能不存在、唯一、多個或無限多個。[1][3][4]

### 4. Jacobian 把局部關節速度映射至末端速度

**EN.** For a 2R arm, `[ẋ,ẏ]ᵀ=J(q)[θ̇₁,θ̇₂]ᵀ`, with `J=[[-l₁ sin θ₁−l₂ sin(θ₁+θ₂), −l₂ sin(θ₁+θ₂)],[l₁ cos θ₁+l₂ cos(θ₁+θ₂), l₂ cos(θ₁+θ₂)]]`. Its determinant is `l₁l₂ sin θ₂`. At `θ₂=0` or `π`, the rank drops: the arm loses instantaneous ability to move its tip in one planar direction. Near singularity, a pseudoinverse can demand large joint rates; monitor conditioning and enforce limits. The Jacobian connects differential kinematics to the rank loss visible in arm geometry.[2]

**中.** 對 2R 臂，末端速度滿足 `[ẋ,ẏ]ᵀ=J(q)[θ̇₁,θ̇₂]ᵀ`，其中 `J=[[-l₁ sin θ₁−l₂ sin(θ₁+θ₂), −l₂ sin(θ₁+θ₂)],[l₁ cos θ₁+l₂ cos(θ₁+θ₂), l₂ cos(θ₁+θ₂)]]`。其行列式是 `l₁l₂ sin θ₂`。當 `θ₂=0` 或 `π` 時秩下降，末端瞬時失去一個平面方向的速度能力。接近奇異點時，偽逆可能要求很大的關節速度；控制器須監察條件數並限制速度。[2]

### 5. 機構設計要匹配任務與姿態需求

**EN.** A mechanism is not “more capable” merely because it has more joints. A 2R arm is often adequate for point positioning in a plane. A 3R arm adds independent planar orientation control, subject to reachability and joint limits. Redundancy can help avoid obstacles or joint limits, but introduces a family of solutions that needs a secondary objective. A wrist offset is part of the geometry: if tool orientation matters, compute the wrist centre by subtracting the rotated tool offset; do not replace `l₂` by `l₂+l₃` unless the links are collinear and constrained to remain so. Denavit and Hartenberg (1955) introduced a matrix-based notation for lower-pair mechanisms; modern treatments also use product-of-exponentials and frame-based models.[2][5]

**中.** 關節數增加不自動等於機構更適合任務。平面點定位常可用 2R 臂；3R 臂增加獨立控制平面方向的能力，但仍受可達域與關節限制。冗餘自由度有助避障或避開關節極限，也帶來一族候選解，需要次級目標選解。腕部偏置是幾何的一部分：方向重要時，應按工具方向扣除工具偏置來求腕心；除非兩段連桿共線且受約束，否則不可把 `l₂` 簡化為 `l₂+l₃`。Denavit 與 Hartenberg（1955）提出以矩陣表示低副機構的運動學記號；現代教材亦採用指數積與座標框架模型。[2][5]

## Three engineering disagreements (3DG)

### 1. DH 表格或 product of exponentials (PoE)

**DH 主張 / DH view:** DH gives a compact, systematic transform chain for many serial manipulators and has a long engineering tradition (Denavit & Hartenberg, 1955).[5] **限制 / Limit:** frame-assignment choices and standard-versus-modified conventions can cause implementation errors. **PoE 主張 / PoE view:** screw axes describe joint motion in a chosen frame and compose into a forward-kinematics expression; Lynch and Park (2017) present it alongside rigid-body transforms.[2] **取捨 / Trade-off:** choose the representation that the team can validate and maintain; compare numerically against measured poses rather than treating either notation as a guarantee of correctness.

**DH 觀點：** DH 以緊湊、系統化的變換鏈表示許多串聯機械臂，且有工程傳統（Denavit & Hartenberg, 1955）。[5] **限制：** 座標框架指派及標準/修正版慣例容易造成實作錯誤。**PoE 觀點：** 螺旋軸描述選定框架內的關節運動，並組成正運動學式；Lynch 與 Park（2017）將其與剛體變換並列。[2] **取捨：** 選擇團隊能驗證和維護的表示法，並用實測姿態作數值比較；任何記號都不能保證模型正確。

### 2. Closed-form IK or numerical IK

**解析解 / Analytical view:** Where geometry permits, closed-form IK exposes branches, is fast, and can return all solutions. **數值解 / Numerical view:** Iterative methods cover broader robot models but depend on a seed and stopping criteria; they may converge to one branch or fail. Corke’s Robotics Toolbox for Python documents both approaches and their different solution behavior.[4] **取捨 / Trade-off:** derive an analytic solution for a simple planar arm to teach geometry; use a numerical solver for general models, then validate pose error, limits, and branch continuity. “A solver returned success” is not a complete acceptance test.

**解析解觀點：** 幾何條件允許時，閉式 IK 清楚顯示分支、速度快，亦可列出所有解。**數值解觀點：** 迭代法可涵蓋較廣機構模型，但依賴初始值與停止準則，可能收斂至單一分支或失敗。Corke 的 Robotics Toolbox for Python 文件記錄兩種方法及其解的差異。[4] **取捨：** 用簡單平面臂推導解析式以學幾何；一般模型可用數值解，再驗證姿態誤差、關節限制及分支連續性。「solver 回報成功」不是完整驗收。

### 3. Point reaching or full-pose matching

**點定位 / Position-only view:** A task may care only about `(x,y)`, so constraining orientation wastes available motion. **姿態控制 / Full-pose view:** Grasping a rectangular parcel may require a specified tool angle; matching position alone can cause collision or failed grasp. MIT 6.141 explicitly distinguishes the end-effector coordinates `(x,y,φ)` and shows multiple IK solutions.[3] **取捨 / Trade-off:** write the task specification first. Use 2R for point reach where orientation is free; use a suitable 3R or spatial mechanism when orientation is constrained. Do not silently report a point solution as a pose solution.

**點定位觀點：** 任務可能只要求 `(x,y)`，強加方向限制會減少可用運動。**完整姿態觀點：** 抓取長方形包裹可能要求工具角度；只匹配位置可能撞物或抓取失敗。MIT 6.141 明確區分末端 `(x,y,φ)`，並展示 IK 多解。[3] **取捨：** 先寫清任務規格。方向自由的點定位可用 2R；方向受限時使用合適 3R 或空間機構。不可把點解默認當成姿態解。

## Ten deep questions (10Q)

1. **EN:** What is the difference between a link and a joint? **中:** 連桿與關節有何不同？
2. **EN:** Why does a 2R arm have two elbow branches for many target points? **中:** 為何許多目標點有兩個肘部解？
3. **EN:** Derive the 2R reachability annulus. **中:** 推導 2R 的環形可達域。
4. **EN:** Why must `atan2(y,x)` be used instead of `atan(y/x)` in quadrant-sensitive IK? **中:** 象限敏感的 IK 為何用 `atan2(y,x)` 而非 `atan(y/x)`？
5. **EN:** What changes when the end-effector orientation is prescribed? **中:** 指定末端方向後，問題有何改變？
6. **EN:** Why is a straight 2R arm singular? **中:** 2R 手臂伸直時為何是奇異構形？
7. **EN:** What does a nonzero FK residual prove, and what does it not prove? **中:** FK 殘差非零能證明甚麼、不能證明甚麼？
8. **EN:** Why can an IK solution violate a joint limit even if the target is geometrically reachable? **中:** 目標幾何上可達，為何 IK 解仍可能違反關節限制？
9. **EN:** When is a 3R planar arm preferable to a 2R arm? **中:** 何時平面 3R 比 2R 合適？
10. **EN:** What must be checked before a simulation result is treated as a real robot guarantee? **中:** 把模擬結果視為真機保證前，必須檢查甚麼？

## Five deep dives (5DD)

### Deep dive 1 — Configuration, workspace, and DOF

**EN.** Configuration space records all independent joint coordinates permitted by the mechanism; workspace records points or poses the end effector can attain. A planar 2R arm has two configuration coordinates but a two-dimensional position task. A planar 3R arm has three coordinates and can specify the planar pose `(x,y,φ)` locally at nonsingular configurations. Joint limits carve the configuration space and can remove otherwise geometric solutions. A target inside the circular outer reach can still be invalid because of the inner hole, orientation, collision, or joint limits.[1][2]

**中.** 構形空間記錄機構允許的獨立關節座標；工作空間記錄末端可到達的位置或姿態。平面 2R 有兩個構形座標，對應二維位置任務。平面 3R 有三個座標，可在非奇異構形附近指定平面姿態 `(x,y,φ)`。關節極限會裁切構形空間，排除某些幾何上可能的解。目標即使在最大半徑內，仍可能因內孔、方向、碰撞或關節限制而無效。[1][2]

### Deep dive 2 — Deriving planar forward kinematics

**EN.** Set the base frame at joint 1, with positive `x` to the right and positive `y` upward. Joint angles are measured counter-clockwise from the preceding link. Link 1 points at `θ₁`; link 2 points at `θ₁+θ₂`. Summing their Cartesian projections gives `x=l₁cosθ₁+l₂cos(θ₁+θ₂)` and `y=l₁sinθ₁+l₂sin(θ₁+θ₂)`. If the tool has a rigid orientation offset `φ₀`, add it to the total orientation, not to the position formula unless its offset vector is modelled.

**中.** 將基座框架設在第一關節，`x` 向右、`y` 向上，正角度為逆時針。第一連桿方向是 `θ₁`；第二連桿方向是 `θ₁+θ₂`。把各連桿投影相加得 `x=l₁cosθ₁+l₂cos(θ₁+θ₂)` 及 `y=l₁sinθ₁+l₂sin(θ₁+θ₂)`。若工具有固定方向偏角 `φ₀`，應加到總方向；若工具有偏移向量，則須把該向量旋轉後加入位置式。

### Deep dive 3 — 2R inverse kinematics with a numeric case

**EN.** Let `l₁=0.40 m`, `l₂=0.30 m`, target `(x,y)=(0.50,0.20) m`. Then `r²=0.29 m²`, and `c₂=(0.29−0.16−0.09)/(2×0.40×0.30)=1/6`. The two branches are `θ₂=±acos(1/6)≈±1.403 rad`. For the positive branch, `θ₁=atan2(0.20,0.50)−atan2(0.30 sin θ₂,0.40+0.30 cos θ₂)≈−0.150 rad`. Substitution into FK returns `(0.500,0.200) m` to rounding. A real implementation must check `c₂` before `acos`; a tiny floating-point overshoot may be clamped only within a chosen numerical tolerance.

**中.** 設 `l₁=0.40 m`、`l₂=0.30 m`、目標 `(x,y)=(0.50,0.20) m`。則 `r²=0.29 m²`，`c₂=(0.29−0.16−0.09)/(2×0.40×0.30)=1/6`。兩個分支為 `θ₂=±acos(1/6)≈±1.403 rad`。取正分支時，`θ₁=atan2(0.20,0.50)−atan2(0.30 sin θ₂,0.40+0.30 cos θ₂)≈−0.150 rad`。代回 FK 得 `(0.500,0.200) m`，誤差僅來自四捨五入。程式須先檢查 `c₂` 再計算 `acos`；只有微小浮點誤差才可在明確容差內截至 `[-1,1]`。

### Deep dive 4 — 3R wrist centre and orientation

**EN.** For a planar 3R arm with a desired tool pose `(x,y,φ)` and a tool link length `l₃` along its final link, the wrist centre is `x_w=x−l₃cosφ`, `y_w=y−l₃sinφ`. Solve the 2R problem for `(x_w,y_w)` using `l₁,l₂`; then set `θ₃=φ−θ₁−θ₂`. This decomposition assumes the third link is collinear with the tool orientation and that joint offsets are included consistently. It does not reduce the arm to lengths `(l₁,l₂+l₃)` for arbitrary configurations. MIT 6.141’s 3R manipulator notes derive the separation of position geometry and final joint orientation.[3]

**中.** 平面 3R 臂若目標工具姿態為 `(x,y,φ)`，第三段長 `l₃` 沿末端連桿方向，腕心為 `x_w=x−l₃cosφ`、`y_w=y−l₃sinφ`。以 `l₁,l₂` 對 `(x_w,y_w)` 解 2R，再用 `θ₃=φ−θ₁−θ₂`。此分解假設第三段與工具方向共線，且關節偏移的定義一致。對任意關節構形，不能把它改成長度 `(l₁,l₂+l₃)` 的兩連桿。[3]

### Deep dive 5 — Singularity, numerical conditioning, and safe interpretation

**EN.** The Jacobian maps small joint motions to first-order end-effector motion. At a singularity, at least one task-space direction cannot be produced instantaneously. Near-singular configurations amplify some requested Cartesian velocities into large joint velocities. A damped least-squares update, `Δq=Jᵀ(JJᵀ+λ²I)⁻¹e`, limits this amplification at the cost of residual error. This is a numerical technique, not a substitute for collision checking, actuator limits, force limits, or a safety-rated stop. Industrial robot requirements belong to applicable standards and system risk assessment; this study note makes no compliance claim.

**中.** Jacobian 把小幅關節運動映射為末端一階近似運動。奇異點會令至少一個任務空間方向無法瞬時產生。接近奇異點時，某些笛卡兒速度會被放大成很大的關節速度。阻尼最小平方更新 `Δq=Jᵀ(JJᵀ+λ²I)⁻¹e` 可抑制放大，但會容許殘差。這是數值方法，不能代替碰撞檢查、致動器極限、力限制或安全額定停止功能。工業機械人要求須依適用標準和系統風險評估處理；本筆記不宣稱符合任何標準。

## Ten worked solutions with executable Python (10SL)

以下五段程式各自可用 `python3` 執行，只使用 Python 標準函式庫。每段都包含數值驗證。 / Each of the five self-contained programs below runs with `python3` and the standard library only. Each includes a numeric check.

### Solution 1 — 2R FK and pose angle

**Question / 題目:** `l₁=0.40 m`, `l₂=0.30 m`, `θ₁=30°`, `θ₂=60°`. Compute `(x,y,φ)`.

```python
import math
l1, l2 = 0.40, 0.30
q1, q2 = math.radians(30), math.radians(60)
x = l1 * math.cos(q1) + l2 * math.cos(q1 + q2)
y = l1 * math.sin(q1) + l2 * math.sin(q1 + q2)
phi = q1 + q2
assert math.isclose(x, 0.40 * math.sqrt(3) / 2, abs_tol=1e-12)
assert math.isclose(y, 0.50, abs_tol=1e-12)
print(f"x={x:.6f} m, y={y:.6f} m, phi={math.degrees(phi):.1f} deg")
```

**Answer / 答案:** `(x,y)=(0.346,0.500) m`, `φ=90°`. 第二連桿方向是 `θ₁+θ₂=90°`，因此其水平投影為零。 / Link 2 points at `θ₁+θ₂=90°`, so its horizontal projection is zero.

### Solution 2 — Both 2R IK branches and FK residual

**Question / 題目:** Solve the numeric target in Deep dive 3 and verify both branches.

```python
import math
l1, l2, x, y = 0.40, 0.30, 0.50, 0.20
c2 = (x*x + y*y - l1*l1 - l2*l2) / (2*l1*l2)
if not -1.0 <= c2 <= 1.0:
    raise ValueError("target is unreachable")
for sign in (1.0, -1.0):
    q2 = sign * math.acos(c2)
    q1 = math.atan2(y, x) - math.atan2(l2 * math.sin(q2), l1 + l2 * math.cos(q2))
    xf = l1 * math.cos(q1) + l2 * math.cos(q1 + q2)
    yf = l1 * math.sin(q1) + l2 * math.sin(q1 + q2)
    err = math.hypot(xf - x, yf - y)
    assert err < 1e-12
    print(f"q1={q1:.6f} rad, q2={q2:.6f} rad, FK error={err:.2e} m")
```

**Answer / 答案:** 兩個肘部分支都重建同一末端位置，FK 誤差低於 `10⁻¹² m`。真機使用時還須檢查關節限制及碰撞。 / Both elbow branches reconstruct the same tip position with FK error below `10⁻¹² m`. Real-robot use also requires limit and collision checks.

### Solution 3 — Reachability without `acos` failure

**Question / 題目:** For `l₁=0.40 m`, `l₂=0.30 m`, test points at radii `0.09`, `0.10`, `0.70`, and `0.71 m`.

```python
l1, l2 = 0.40, 0.30
tol = 1e-12  # metres
for r, expected in ((0.09, False), (0.10, True), (0.70, True), (0.71, False)):
    reachable = abs(l1 - l2) - tol <= r <= l1 + l2 + tol
    assert reachable == expected
    print(f"r={r:.2f} m, reachable={reachable}")
```

**Answer / 答案:** 可達環域包含內外邊界，`0.10≤r≤0.70 m`。先做可達性檢查，避免對超出 `[-1,1]` 的 `c₂` 呼叫 `acos`。 / The reachable annulus includes both boundaries, `0.10≤r≤0.70 m`. Test reachability before calling `acos` on `c₂`.

### Solution 4 — 3R orientation-preserving wrist-centre IK

**Question / 題目:** With `l₁=0.40 m`, `l₂=0.30 m`, `l₃=0.10 m`, target pose `(0.50,0.20,90°)`, solve one elbow branch and verify all pose coordinates.

```python
import math
l1, l2, l3 = 0.40, 0.30, 0.10
x, y, phi = 0.50, 0.20, math.pi / 2
xw, yw = x - l3 * math.cos(phi), y - l3 * math.sin(phi)
c2 = (xw*xw + yw*yw - l1*l1 - l2*l2) / (2*l1*l2)
if not -1.0 <= c2 <= 1.0:
    raise ValueError("wrist centre is unreachable")
q2 = math.acos(c2)
q1 = math.atan2(yw, xw) - math.atan2(l2 * math.sin(q2), l1 + l2 * math.cos(q2))
q3 = phi - q1 - q2
xf = l1*math.cos(q1) + l2*math.cos(q1+q2) + l3*math.cos(phi)
yf = l1*math.sin(q1) + l2*math.sin(q1+q2) + l3*math.sin(phi)
assert math.hypot(xf-x, yf-y) < 1e-12
assert math.isclose(q1+q2+q3, phi, abs_tol=1e-12)
print(f"q=({q1:.6f},{q2:.6f},{q3:.6f}) rad; pose=({xf:.3f},{yf:.3f},{math.degrees(q1+q2+q3):.1f} deg)")
```

**Answer / 答案:** 腕心為 `(0.50,0.10) m`。程式選取正肘分支，再由 `q₃=φ−q₁−q₂` 補足方向；FK 同時驗證位置與方向。 / The wrist centre is `(0.50,0.10) m`. The code selects the positive elbow branch and sets `q₃=φ−q₁−q₂`; FK verifies both position and orientation.

### Solution 5 — Jacobian determinant and singularity test

**Question / 題目:** Show that a 2R arm with `l₁=0.40 m`, `l₂=0.30 m` loses rank at `θ₂=0`.

```python
import math
l1, l2 = 0.40, 0.30
for q2 in (math.pi / 2, 0.0):
    det_j = l1 * l2 * math.sin(q2)
    print(f"theta2={q2:.6f} rad, det(J)={det_j:.6f} m^2")
assert math.isclose(l1*l2*math.sin(math.pi/2), 0.12, abs_tol=1e-12)
assert math.isclose(l1*l2*math.sin(0.0), 0.0, abs_tol=1e-12)
```

**Answer / 答案:** `θ₂=π/2` 時 `det(J)=0.12 m²`；伸直的 `θ₂=0` 時行列式為零。此結果指出局部速度映射失秩，不表示機械臂完全不能移動。 / At `θ₂=π/2`, `det(J)=0.12 m²`; at the straight configuration `θ₂=0`, the determinant is zero. This indicates rank loss in the local velocity map, not that the arm cannot move at all.

### Solution 6 — Reject an unreachable target before inverse trigonometry

**Question / 題目:** For `l₁=0.40 m`, `l₂=0.30 m`, test whether `(0.71,0) m` is reachable and report the margin beyond maximum extension.

```python
import math
l1, l2, x, y = 0.40, 0.30, 0.71, 0.0
r = math.hypot(x, y)
maximum = l1 + l2
reachable = r <= maximum
assert not reachable
print(f"distance={r:.2f} m; maximum={maximum:.2f} m; excess={r-maximum:.2f} m")
```

**Answer / 答案:** 目標距離 `0.71 m`，最大伸展 `0.70 m`，超出 `0.01 m`，故應回報不可達，而不是呼叫 `acos`。 / The target is `0.71 m` away, exceeding the `0.70 m` maximum by `0.01 m`; reject it instead of calling `acos`.

### Solution 7 — Transform a point from tool frame to base frame

**Question / 題目:** A tool-frame point is `(0.10,0) m`; the tool origin is `(0.40,0.20) m` and its angle is `90°`. Find the point in the base frame.

```python
import math
px, py = 0.10, 0.0
tx, ty, phi = 0.40, 0.20, math.pi / 2
xb = tx + math.cos(phi)*px - math.sin(phi)*py
yb = ty + math.sin(phi)*px + math.cos(phi)*py
assert math.isclose(xb, 0.40, abs_tol=1e-12)
assert math.isclose(yb, 0.30, abs_tol=1e-12)
print(f"base point=({xb:.2f},{yb:.2f}) m")
```

**Answer / 答案:** `(0.40,0.30) m`。工具座標中的正 x 軸經逆時針轉 `90°` 後指向基座正 y 軸。 / The base-frame point is `(0.40,0.30) m`; the tool’s positive x axis rotates onto the base’s positive y axis.

### Solution 8 — Compute a 2R Jacobian velocity

**Question / 題目:** For `l₁=0.40 m`, `l₂=0.30 m`, `θ₁=0`, `θ₂=90°`, and joint rates `(0.5,−0.2) rad/s`, calculate `(ẋ,ẏ)`.

```python
import math
l1, l2 = 0.40, 0.30
q1, q2 = 0.0, math.pi / 2
dq1, dq2 = 0.5, -0.2
j11 = -l1*math.sin(q1) - l2*math.sin(q1+q2)
j12 = -l2*math.sin(q1+q2)
j21 = l1*math.cos(q1) + l2*math.cos(q1+q2)
j22 = l2*math.cos(q1+q2)
vx, vy = j11*dq1 + j12*dq2, j21*dq1 + j22*dq2
assert math.isclose(vx, -0.09, abs_tol=1e-12)
assert math.isclose(vy, 0.20, abs_tol=1e-12)
print(f"tip velocity=({vx:.2f},{vy:.2f}) m/s")
```

**Answer / 答案:** `(ẋ,ẏ)=(-0.09,0.20) m/s`。速度單位由 Jacobian 的長度單位與關節角速度相乘得到。 / The tip velocity is `(-0.09,0.20) m/s`; Jacobian length units multiplied by joint angular rates give velocity units.

### Solution 9 — Verify a 3R pose from joint angles

**Question / 題目:** For lengths `(0.20,0.15,0.05) m` and joint angles `(0°,90°,−90°)`, calculate position and orientation.

```python
import math
lengths = (0.20, 0.15, 0.05)
angles = tuple(map(math.radians, (0, 90, -90)))
total = 0.0
x = y = 0.0
for length, angle in zip(lengths, angles):
    total += angle
    x += length * math.cos(total)
    y += length * math.sin(total)
assert math.isclose(x, 0.25, abs_tol=1e-12)
assert math.isclose(y, 0.15, abs_tol=1e-12)
assert math.isclose(total, 0.0, abs_tol=1e-12)
print(f"pose=({x:.2f},{y:.2f}) m, phi={math.degrees(total):.0f} deg")
```

**Answer / 答案:** `(x,y)=(0.25,0.15) m`，`φ=0°`。第三連桿抵消第二關節的方向轉角。 / The pose is `(0.25,0.15) m` with `φ=0°`; the third link cancels the second joint’s orientation change.

### Solution 10 — Choose the closer elbow branch to a seed

**Question / 題目:** Find both IK branches for `(0.50,0.20) m`, then select the one closest in squared joint distance to seed `(0,1.2) rad`.

```python
import math
l1, l2, x, y = 0.40, 0.30, 0.50, 0.20
seed = (0.0, 1.2)
c2 = (x*x+y*y-l1*l1-l2*l2)/(2*l1*l2)
solutions = []
for sign in (1.0, -1.0):
    q2 = sign * math.acos(c2)
    q1 = math.atan2(y, x) - math.atan2(l2*math.sin(q2), l1+l2*math.cos(q2))
    solutions.append((q1, q2))
best = min(solutions, key=lambda q: (q[0]-seed[0])**2 + (q[1]-seed[1])**2)
assert best == solutions[0]
print(f"selected q=({best[0]:.6f},{best[1]:.6f}) rad")
```

**Answer / 答案:** 選 `θ₂>0` 分支，因其相對種子關節角的平方距離較小。實際連續運動還須處理角度週期、關節限制與障礙物。 / The positive-`θ₂` branch is closer to the seed in squared joint distance. Continuous motion also requires angle wrapping, joint-limit, and obstacle checks.

## Five course-specific diagrams (5MR)

### Diagram 1 — Model the mechanism before solving it

```mermaid
flowchart LR
    A[Task specification: point or pose] --> B[Choose mechanism: 2R / 3R]
    B --> C[Define base and tool frames]
    C --> D[Record link lengths and joint limits]
    D --> E[Write q and FK map]
    E --> F[Validate against geometry or measurement]
```

### Diagram 2 — Planar 2R elbow branches

```mermaid
flowchart TD
    A[Desired point x,y] --> B{Within annulus?}
    B -->|No| X[Reject: unreachable]
    B -->|Yes| C[Compute c2]
    C --> D[theta2 = +acos c2]
    C --> E[theta2 = -acos c2]
    D --> F[Compute theta1 with atan2]
    E --> G[Compute theta1 with atan2]
    F --> H[Check limits and collisions]
    G --> H
    H --> I[FK residual test]
```

### Diagram 3 — 3R pose IK through wrist-centre decomposition

```mermaid
sequenceDiagram
    participant User as Task pose (x,y,phi)
    participant Model as 3R kinematic model
    participant IK as 2R geometric solver
    participant Check as FK validator
    User->>Model: Specify l1,l2,l3 and tool convention
    Model->>IK: Wrist centre (x-l3 cos phi, y-l3 sin phi)
    IK-->>Model: Candidate theta1, theta2 branch(es)
    Model->>Model: theta3 = phi - theta1 - theta2
    Model->>Check: Recompute end-effector pose
    Check-->>User: Residual, limit status, candidate pose
```

### Diagram 4 — Configuration, task space, and singularity

```mermaid
flowchart TB
    Q[Joint configuration q] -->|FK| P[Task-space pose p]
    Q --> J[Jacobian matrix]
    V[Joint velocity q-dot] --> J
    J -->|p-dot = J q-dot| W[End-effector velocity]
    J --> R{Rank and conditioning}
    R -->|Full rank| N[Locally controllable task directions]
    R -->|Rank loss or poor conditioning| S[Singularity warning: limit speed and re-plan]
```

### Diagram 5 — Warehouse reach-and-grasp verification loop

```mermaid
stateDiagram-v2
    [*] --> Observe
    Observe --> SelectTarget: target detected
    Observe --> Done: no targets remain
    SelectTarget --> SolvePose: specify grasp point and tool angle
    SolvePose --> RejectTarget: unreachable or violates limits
    RejectTarget --> SelectTarget: choose another grasp or target
    SolvePose --> Move: IK candidate passes checks
    Move --> VerifyPose: measured joint state available
    VerifyPose --> Grasp: position and orientation tolerances pass
    VerifyPose --> Move: tracking error remains and motion is safe
    Grasp --> VerifyGrip: contact or gripper evidence
    VerifyGrip --> Deliver: grip confirmed
    VerifyGrip --> SelectTarget: grip failed; recover safely
    Deliver --> Observe: release confirmed
    Done --> [*]
```

## Practice and deliverables

1. **手算題 / Hand calculation:** 使用 `l₁=0.25 m`, `l₂=0.20 m`，求 `q=(30°,−45°)` 的末端 `(x,y)`，再求 IK 的兩個肘部分支。 / Compute the tip for `q=(30°,−45°)`, then find both IK branches.
2. **模型實驗 / Model experiment:** 將目標方向 `φ` 固定，改變腕長 `l₃`，比較 3R 腕心可達性。記錄每個候選解的 `q`, FK pose error, limit status。 / Fix `φ`, vary `l₃`, and compare wrist-centre reachability. Record `q`, FK pose error, and limit status for each candidate.
3. **奇異點實驗 / Singularity experiment:** 對 `θ₂` 從 `−5°` 到 `5°` 每隔 `1°` 計算 `|det J|`。繪圖並說明速度放大風險。 / Sweep `θ₂` from `−5°` to `5°` in `1°` increments, compute `|det J|`, plot it, and explain velocity amplification risk.
4. **提交物 / Submission:** 一頁機構圖（尺寸、座標框架、正方向、關節範圍）、可執行 Python 檔、至少四個單元測試、FK/IK 對照結果，以及一段列明假設與失敗情況的雙語說明。 / Submit a one-page mechanism drawing (dimensions, frames, positive directions, joint ranges), executable Python, at least four unit tests, FK/IK comparisons, and a bilingual note on assumptions and failure cases.

## Reading and references

推薦學習順序是 MIT 2.12 Chapter 4 平面機構，接著 MIT 6.141 Lecture 14 的 3R IK，再讀 Lynch 與 Park 的構形空間、剛體運動及運動學章節。John J. Craig 的教材可作 DH 與經典機械臂建模補充。Corke 的 Python 工具箱適合在解析推導後比較數值與解析 IK。 / Study MIT 2.12 Chapter 4 on planar mechanisms, then MIT 6.141 Lecture 14 on 3R IK, followed by Lynch and Park on configuration spaces, rigid-body motion, and kinematics. Craig is a supplementary reference for DH and classical manipulator modelling. Corke’s Python toolbox is useful for comparing numerical and analytical IK after deriving the geometry.

## References

[1]: https://ocw.mit.edu/courses/2-12-introduction-to-robotics-fall-2005/resources/chapter4/ "MIT 2.12 Introduction to Robotics Chapter 4 Planar Kinematics"
[2]: https://modernrobotics.northwestern.edu/nu-gm-book-resource/ "Lynch and Park Modern Robotics video supplements"
[3]: https://courses.csail.mit.edu/6.141/spring2011/pub/lectures/Lec14-Manipulation-II.pdf "MIT 6.141 Lecture 14 Forward and Inverse Kinematics"
[4]: https://petercorke.github.io/robotics-toolbox-python/IK/ik.html "Robotics Toolbox for Python Inverse Kinematics"
[5]: https://scixplorer.org/abs/1955JAM....22..215D/abstract "Denavit and Hartenberg 1955 Kinematic Notation"
[6]: https://books.google.com/books/about/Introduction_to_Robotics.html?id=uDNSAAAAMAAJ "Craig Introduction to Robotics Mechanics and Control"
