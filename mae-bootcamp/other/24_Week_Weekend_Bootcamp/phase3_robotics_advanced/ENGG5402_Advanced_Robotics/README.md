# ENGG5402 Advanced Robotics

**Phase 3 | Priority: ★★★★ | 課程指南 / Course guide**

本指南把進階機械人學整理成一條可實作的路徑：由剛體運動與 Jacobian，走到冗餘控制、剛體動力學、規劃、接觸及整合驗證。它是 bootcamp 自學指南，不宣稱為 CUHK 當年度官方 syllabus。教材主線採用 Lynch 與 Park 的 *Modern Robotics*（2017），其章節涵蓋 configuration space、運動學、動力學、軌跡、規劃、控制、抓取與移動機械人。[1]

**學習成果 / Learning outcomes**

完成本指南後，學習者應能將末端任務映射至關節速度與力矩；解釋 Jacobian 奇異點及冗餘自由度；建立並數值檢查機械人動力學；比較採樣規劃與軌跡最佳化；表述接觸力與柔順控制；並提交含測試證據的整合機械人功能。

## 5MM — 五個核心心智模型 / Five mental models

### 1. 位姿是群上的狀態，不是六個互不相關的數字 / Pose lives on a group

剛體位姿屬於特殊歐幾里得群 \(SE(3)\)：

\[
T=\begin{bmatrix}R&p\\0&1\end{bmatrix},\quad R\in SO(3),\quad R^TR=I,\quad\det R=1.
\]

旋轉和平移的組合不可任意逐元素相加。兩個座標框架的轉換順序也重要：\(T_{ac}=T_{ab}T_{bc}\)。例：先沿世界 x 平移 1 m 再繞原點旋轉 90°，與先旋轉再平移的末端位置不同。Lynch 與 Park 以剛體運動及指數座標建立統一表示（2017）。[1]

**檢核 / Check:** 驗證 \(R^TR\) 接近單位矩陣，並以座標框架下標追蹤乘法次序。

### 2. Jacobian 是局部速度轉換，也揭示可達方向 / Jacobian maps local velocities

\[
V=J(q)\dot q,\qquad \tau=J(q)^T F.
\]

第一式由關節速度得到末端 twist；第二式由虛功等價把末端 wrench 映到關節力矩。若 \(J\) 失秩，某些末端速度方向無法產生，或逆解對量測誤差極敏感。二連桿平面臂長 \(l_1=l_2=0.5\,m\)，在 \(q_2=0\) 伸直時，Jacobian 的行列式為零。

### 3. 冗餘自由度可做次要任務，但投影須與目標一致 / Redundancy enables secondary tasks

對 \(m<n\) 的任務，速度解可寫成

\[
\dot q=J^+V_d+(I-J^+J)z.
\]

\(J^+\) 是 Moore–Penrose 偽逆；第二項落在 Jacobian 零空間，可用來避關節限位或障礙。若使用動力學一致投影，需以慣量矩陣定義投影器，不能把任意歐氏投影當成同一控制律。Khatib 1987 將操作空間動力學與冗餘機械人控制納入統一框架。[2]

**量化例 / Numerical check:** 4 關節機械人做 3D 位置任務時，至少有 1 個局部零空間自由度（在 Jacobian 滿行秩時）。

### 4. 動力學是耦合的力矩平衡，不是逐軸獨立的馬達方程 / Dynamics couple joints

\[
M(q)\ddot q+C(q,\dot q)\dot q+g(q)+\tau_f=\tau+J(q)^TF_{ext}.
\]

\(M\) 為對稱正定慣量矩陣，\(C\dot q\) 表示速度耦合項，\(g\) 為重力項。對單一垂直平面、質量 \(m=2\,kg\) 的連桿，質心重力矩大小為 \(mgr=2\times9.81\times0.25=4.905\,N\,m\)。此值僅是靜態重力矩，不包含加速及摩擦力矩。

### 5. 可行運動同時受幾何、時間及互動力約束 / Feasibility includes geometry, time, and contact

幾何路徑 \(q(s)\) 無碰撞，不代表時間參數化後符合速度、加速度或力矩上限。接觸任務還要滿足法向非穿透與摩擦約束。理想單側接觸常用互補條件：

\[
g_n\ge0,\quad \lambda_n\ge0,\quad g_n\lambda_n=0,
\]

其中 \(g_n\) 是間隙（m），\(\lambda_n\) 是法向力（N）。幾何規劃、動力學可行性與柔順控制須在同一工作流程中檢查。

## 3DG — 三個根本方法分歧 / Three productive disagreements

### 1. 採樣規劃與軌跡最佳化

**採樣方法：** PRM、RRT 類方法在高維、複雜障礙空間中以碰撞檢查搜尋；可處理非凸可行集，但結果成本與收斂速度依樣本及連線策略而變。Karaman 與 Frazzoli 的 2011 論文證明 PRM*、RRT* 在其假設下漸近最優，並非任何有限次執行都立即得到最優解。[3]

**最佳化方法：** CHOMP、TrajOpt 一類方法直接改良整條軌跡，容易加入平滑、力矩或接觸成本；局部初始化與障礙幾何可能令它停在局部解。實務分歧不是「哪一派永遠較好」，而是任務更受可行性搜尋、解品質、即時性或動力學限制哪一項支配。

**討論任務：** 以同一個 6-DOF 障礙場，記錄首次找到無碰撞解的時間、最終路徑長度及 10 次隨機種子的成功率。

### 2. 精確模型控制與學習補償

**模型式主張：** 逆動力學與操作空間方法把結構和限制明確化，可解釋且便於分析；但模型誤差、未量測摩擦和工具負載會破壞抵消效果。Khatib 1987 的工作顯示末端任務需要考慮等效慣量及運動—接觸力耦合。[2]

**學習式主張：** 學得的殘差或策略能吸收未建模效應，也可由示範或互動資料取得行為；但安全約束、分佈外狀態和可重現性要另外驗證。適合的比較設計是固定控制器與安全層，只替換模型補償部分，再在未訓練載荷上比較追蹤誤差與峰值接觸力。

### 3. 位置控制與柔順互動

**位置控制主張：** 自由空間到位任務以位置誤差為核心，剛性追蹤可提升精度。

**阻抗／力控制主張：** 插入、打磨或人機互動中，環境幾何與剛度存在誤差；控制器需規定力與運動之間的動態關係。Hogan 1985 提出阻抗控制的理論與應用系列，將操控視為機械阻抗調節問題。[4] Khatib 1987 則以操作空間統合運動與接觸力控制。[2]

**設計判準：** 若成功條件是「到達指定位姿」，先用位置追蹤；若成功條件涉及安全接觸力或環境順應，需量測或估計接觸並設柔順控制。兩者可在自由與接觸方向分軸混合。

## 10Q — 由淺入深的理解問題 / Questions from foundations to synthesis

1. 為何剛體位姿應用 \(SE(3)\) 轉換而非把旋轉矩陣與位置向量任意相加？
2. 對平面二連桿，如何由正運動學微分得到 Jacobian？
3. \(\tau=J^TF\) 的虛功推導需要哪些座標與符號約定？
4. 在何種條件下 \(J^+V_d\) 可精確實現任務速度？
5. 什麼現象區分運動學奇異點與動力學數值病態？
6. 為何逆動力學控制通常比由力矩積分求正向運動更直接？
7. PRM* 或 RRT* 的漸近最優性不表示什麼有限時計算保證？
8. 接觸互補式中的間隙與法向力各自的物理單位是什麼？
9. 阻抗控制如何描述末端力與位置誤差間的關係？何時還需穩定性分析？
10. 為軟夾爪搬運物件設計一個由規劃、接觸偵測、柔順控制及驗收量測組成的流程。

## 5DD — 五個中英雙語深度探討 / Five bilingual deep dives

### DD1. 座標不變的剛體運動 / Coordinate-consistent rigid motion

**English.** A pose matrix belongs to \(SE(3)\), so its rotation block must remain in \(SO(3)\). Composition is meaningful only when frame labels match: \(T_{ac}=T_{ab}T_{bc}\). This bookkeeping prevents frame-order bugs in forward kinematics and in wrench transformation. For differential motion, use a twist and specify whether it is expressed in the space or body frame; the adjoint map converts between them.

**中文。** 位姿矩陣屬於 \(SE(3)\)，其旋轉區塊必須維持在 \(SO(3)\)。只有座標框架下標相接時，矩陣乘法才有清楚含義：\(T_{ac}=T_{ab}T_{bc}\)。這可避免正運動學及 wrench 轉換時的框架次序錯誤。微分運動以 twist 表示，並須標明採用空間框架或本體框架；兩者由伴隨轉換互換。[1]

### DD2. Jacobian、奇異點與任務優先次序 / Jacobians, singularity, and task priority

**English.** The Jacobian is a local linear map, not a global inverse. Near a singular configuration, small task-space velocity demands may require large joint rates. Damped least squares replaces \(J^+\) with \(J^T(JJ^T+\lambda^2I)^{-1}\), bounding amplification at the cost of task error. A secondary objective belongs in the null space only to the extent that the chosen projector actually preserves the primary task.

**中文。** Jacobian 是局部線性映射，不是全域逆函數。接近奇異姿態時，微小末端速度要求也可能造成很大的關節速度。阻尼最小平方以 \(J^T(JJ^T+\lambda^2I)^{-1}\) 取代偽逆，限制誤差放大，但會引入任務誤差。次要目標只有在投影器確實保留主要任務時，才真正位於零空間內。

### DD3. 操作空間與等效慣量 / Operational space and apparent inertia

**English.** Joint-space dynamics are natural for actuators, while end-effector tasks are natural in task coordinates. Khatib’s operational-space formulation relates these descriptions and treats motion and force control together (1987). Away from singularities, a common task inertia is \(\Lambda=(JM^{-1}J^T)^{-1}\). The inverse exists only when the task Jacobian has full row rank; near singularities, conditioning and force amplification must be handled explicitly.[2]

**中文。** 關節空間動力學貼近致動器，末端任務則以任務座標描述較直接。Khatib 的操作空間公式把兩種表示連結，並統合運動與力控制（1987）。遠離奇異點時，常用任務慣量為 \(\Lambda=(JM^{-1}J^T)^{-1}\)。只有任務 Jacobian 滿行秩時此反矩陣才存在；接近奇異點時須明確處理條件數與力放大。[2]

### DD4. 規劃保證與工程可行性 / Planning guarantees versus executable motion

**English.** Probabilistic completeness asks whether the probability of finding a path approaches one as sampling grows, under stated assumptions. Asymptotic optimality asks whether solution cost converges to the optimum. Karaman and Frazzoli established the latter for PRM* and RRT* (2011), but this is not a deterministic runtime or finite-sample cost guarantee.[3] A geometric path must still be time-parameterized and checked against velocity, acceleration, torque, and collision margins.

**中文。** 機率完備性問的是在明確假設下，樣本數增加時找到路徑的機率是否趨近一。漸近最優性問的是解成本是否收斂至最優值。Karaman 與 Frazzoli（2011）為 PRM* 和 RRT* 建立後者的理論，但這不保證確定的執行時間，也不保證有限樣本成本。[3] 幾何路徑仍須加入時間參數化，並檢查速度、加速度、力矩及碰撞裕度。

### DD5. 接觸、阻抗與軟夾爪 / Contact, impedance, and soft grippers

**English.** Contact changes the equations of motion through environment forces and unilateral constraints. An impedance target such as \(M_d\ddot e+D_d\dot e+K_de=F_{ext}\) specifies a desired dynamic relation between displacement error and force; it does not by itself prove closed-loop stability for every environment. Hogan’s 1985 work develops impedance control for manipulation, while Khatib’s operational-space treatment addresses combined motion and force tasks.[2][4] A soft gripper also needs limits on squeeze force and object slip.

**中文。** 接觸會透過環境力與單側限制改變運動方程。阻抗目標 \(M_d\ddot e+D_d\dot e+K_de=F_{ext}\) 規定位移誤差與外力的期望動態關係；單寫此式並不能證明任意環境下的閉迴路穩定性。Hogan 於 1985 年發展操控用阻抗控制，Khatib 的操作空間方法則處理運動與力的聯合任務。[2][4] 軟夾爪還須限制夾持力並監測物件滑移。

## 10SL — 十個 worked solutions / 十個完整解題

每段 Python 均可獨立執行；僅依賴 Python 標準函式庫。數值均為教學例，不代表特定機械人廠商規格。

### SL1. 平面二連桿正運動學

\(l_1=l_2=0.5\,m\)、\(q_1=30°\)、\(q_2=60°\)。則末端為 \((x,y)=(0.4330,0.7500)\,m\)。

```python
import math
l1 = l2 = 0.5
q1, q2 = map(math.radians, (30, 60))
x = l1*math.cos(q1) + l2*math.cos(q1+q2)
y = l1*math.sin(q1) + l2*math.sin(q1+q2)
print(round(x, 4), round(y, 4))
assert abs(x-0.4330127) < 1e-6 and abs(y-0.75) < 1e-9
```

### SL2. 二連桿 Jacobian 與奇異性

對上例，Jacobian 列為 \([-l_1\sin q_1-l_2\sin(q_1+q_2),-l_2\sin(q_1+q_2)]\) 及 \([l_1\cos q_1+l_2\cos(q_1+q_2),l_2\cos(q_1+q_2)]\)。行列式為 \(l_1l_2\sin q_2=0.2165\,m^2\)，故此姿態非奇異。

```python
import math
l1 = l2 = 0.5
q1, q2 = map(math.radians, (30, 60))
j11 = -l1*math.sin(q1)-l2*math.sin(q1+q2)
j12 = -l2*math.sin(q1+q2)
j21 = l1*math.cos(q1)+l2*math.cos(q1+q2)
j22 = l2*math.cos(q1+q2)
det = j11*j22-j12*j21
print(round(det, 4), "m^2")
assert abs(det-l1*l2*math.sin(q2)) < 1e-12
```

### SL3. 用 Jacobian transpose 轉換力矩

令 \(J=[[0.2,0.1],[0.3,0.4]]\,m\)，末端力 \(F=[10,5]^T\,N\)。則 \(\tau=J^TF=[3.5,3.0]^T\,N\,m\)。

```python
J = ((0.2, 0.1), (0.3, 0.4))
F = (10.0, 5.0)
tau = tuple(sum(J[r][c]*F[r] for r in range(2)) for c in range(2))
print(tau, "N m")
assert tau == (3.5, 3.0)
```

### SL4. 以解析式求平面二連桿逆運動學

同長連桿 \(0.5\,m\) 到目標 \((0.5,0.5)\,m\)。餘弦定理給 \(q_2=90°\) 的肘上解，\(q_1=0°\)。

```python
import math
l1 = l2 = 0.5
x = y = 0.5
c2 = (x*x+y*y-l1*l1-l2*l2)/(2*l1*l2)
q2 = math.acos(c2)
q1 = math.atan2(y, x)-math.atan2(l2*math.sin(q2), l1+l2*math.cos(q2))
print(tuple(round(math.degrees(q), 2) for q in (q1, q2)))
assert abs(q1) < 1e-12 and abs(q2-math.pi/2) < 1e-12
```

### SL5. 阻尼最小平方的一維檢查

奇異值 \(\sigma=0.01\)，阻尼 \(\lambda=0.1\)，需求速度 \(v=0.1\,m/s\)。阻尼解 \(\dot q=\sigma v/(\sigma^2+\lambda^2)\) 約為 \(0.0990\,rad/s\)，而未阻尼解會達 \(10\,rad/s\)。

```python
sigma, damping, v = 0.01, 0.1, 0.1
qdot_damped = sigma*v/(sigma*sigma+damping*damping)
qdot_plain = v/sigma
print(round(qdot_damped, 4), round(qdot_plain, 2))
assert qdot_damped < 0.1 and qdot_plain == 10.0
```

### SL6. 單連桿重力補償

\(m=2\,kg\)、質心距軸 \(r=0.25\,m\)、\(g=9.81\,m/s^2\)、水平連桿 \(q=90°\)。重力矩大小為 \(mgr\cos q=0\)；垂直向下連桿 \(q=0°\) 時為 \(4.905\,N\,m\)，依角度定義符號可取正負。

```python
import math
m, r, g = 2.0, 0.25, 9.81
for q_deg in (0, 90):
    torque = m*g*r*math.cos(math.radians(q_deg))
    print(q_deg, round(torque, 3), "N m")
assert abs(m*g*r-4.905) < 1e-12
```

### SL7. 二次軌跡的端點條件

令 \(q(0)=0\,rad\)、\(q(2)=1\,rad\)，且兩端速度為零。\(q(t)=a_0+a_1t+a_2t^2+a_3t^3\) 得 \(q(t)=0.75t^2-0.25t^3\)，中點位置為 \(0.5\,rad\)。

```python
def q(t):
    return 0.75*t*t-0.25*t*t*t

def qdot(t):
    return 1.5*t-0.75*t*t
print(q(0), q(1), q(2), qdot(0), qdot(2))
assert abs(q(1)-0.5) < 1e-12 and abs(qdot(2)) < 1e-12
```

### SL8. 點障礙物的線段碰撞檢查

機械人點由 \((0,0)\) 移至 \((1,0)\)，障礙圓心 \((0.5,0.2)\)，半徑 \(0.1\,m\)。點到線段距離為 \(0.2\,m\)，所以不碰撞。

```python
import math
p, a, b = (0.5, 0.2), (0.0, 0.0), (1.0, 0.0)
ab = (b[0]-a[0], b[1]-a[1])
t = max(0.0, min(1.0, ((p[0]-a[0])*ab[0]+(p[1]-a[1])*ab[1])/(ab[0]**2+ab[1]**2)))
closest = (a[0]+t*ab[0], a[1]+t*ab[1])
d = math.dist(p, closest)
print(round(d, 3), "m; collision:", d <= 0.1)
assert abs(d-0.2) < 1e-12 and d > 0.1
```

### SL9. 單側接觸的互補條件

若物體離面間隙 \(g_n=0.002\,m\)，法向力 \(\lambda_n=0\,N\)，則乘積為零且兩量皆非負，符合開離狀態的互補條件。

```python
gap, normal_force = 0.002, 0.0
assert gap >= 0 and normal_force >= 0
assert abs(gap*normal_force) < 1e-12
print("separated contact state is complementarity-feasible")
```

### SL10. 用二維力封閉檢查夾持裕度

兩指各施法向力 \(N=8\,N\)，摩擦係數 \(\mu=0.4\)。理想對稱夾持可抵抗的垂直總力上限約 \(2\mu N=6.4\,N\)。若物件重力為 \(mg=4.905\,N\)，理想模型安全係數為 \(1.30\)。實物還須留裕度處理力分佈、振動及感測誤差。

```python
mu, normal_per_finger, mass, g = 0.4, 8.0, 0.5, 9.81
friction_capacity = 2*mu*normal_per_finger
weight = mass*g
margin = friction_capacity/weight
print(round(friction_capacity, 2), "N; margin", round(margin, 2))
assert friction_capacity > weight and abs(margin-1.304791) < 1e-5
```

## 5MR — 五張 Mermaid 圖 / Five course-specific diagrams

### MR1. 從任務到關節力矩的映射

```mermaid
flowchart LR
    A[Task pose and wrench] --> B[SE3 frame check]
    B --> C[Forward kinematics from q]
    C --> D[Jacobian at q]
    D --> E[Task error and desired twist]
    E --> F[Redundancy resolution]
    F --> G[Inverse dynamics]
    G --> H[Joint torque command]
    H --> I[Robot and sensors]
    I --> C
```

### MR2. 奇異值感知的冗餘速度控制

```mermaid
flowchart TD
    A[Desired end-effector twist] --> B[Compute Jacobian]
    B --> C{Smallest singular value below threshold?}
    C -->|No| D[Use pseudoinverse]
    C -->|Yes| E[Use damped least squares]
    D --> F[Add projected secondary objective]
    E --> F
    F --> G[Check joint velocity limits]
    G --> H[Send feasible joint velocity]
```

### MR3. 採樣規劃到可執行軌跡

```mermaid
flowchart LR
    A[Start and goal configurations] --> B[Sample configuration space]
    B --> C[Collision checking]
    C --> D[Build or rewire roadmap tree]
    D --> E[Extract geometric path]
    E --> F[Time parameterization]
    F --> G[Velocity acceleration torque checks]
    G -->|Pass| H[Execute with feedback]
    G -->|Fail| E
```

### MR4. 單側接觸的混合狀態

```mermaid
stateDiagram-v2
    [*] --> FreeMotion
    FreeMotion --> ContactApproach: gap reaches zero
    ContactApproach --> ForceRegulation: contact detected
    ForceRegulation --> CompliantMove: tangential motion requested
    CompliantMove --> ForceRegulation: normal force deviates
    ForceRegulation --> Release: release command
    Release --> FreeMotion: force returns to zero
```

### MR5. 軟夾爪整合測試序列

```mermaid
sequenceDiagram
    participant P as Planner
    participant C as Arm controller
    participant G as Soft gripper
    participant S as Force and vision sensors
    P->>C: Collision-free approach trajectory
    C->>S: Check object pose and clearance
    S-->>C: Pose estimate and confidence
    C->>G: Close with force limit
    G->>S: Report force and slip cues
    S-->>C: Contact state
    C->>P: Confirm grasp or request replan
    P-->>C: Lift and transport trajectory
    C->>S: Verify object retention
```

## 課程實作 / Course deliverable: 軟夾爪搬運任務

**目標 / Objective.** 在桌面障礙場中抓取一件已知尺寸物件，搬至指定放置區；以限力方式閉合軟夾爪，並在搬運期間監測物件滑移。

**交付物 / Deliverables.** 提交座標框架圖與正運動學驗證；一個避障規劃器及碰撞檢查測試；時間參數化軌跡及速度／加速度／力矩上限表；接觸狀態機與夾持力設定；可重現的程式、依賴版本、執行指令及至少 10 次重複測試紀錄。

**驗收 / Acceptance tests.** 10 次中至少 9 次完成抓取與放置；規劃軌跡零碰撞；峰值夾持力低於設定上限；記錄末端位置均方根誤差、最大接觸力及滑移事件。任何閾值都須依實際夾爪與物件規格調整，並在報告中列明感測器與量測單位。

**與前置系統的連結 / Link to the hybrid system.** 此專題延伸 MAEG3060 的基礎機械人功能，將運動學、動力學、規劃和軟夾爪接觸整合成可測試的系統。先在模擬器驗證座標與碰撞，再於硬體以低速度、低接觸力測試；設置急停，並先確認機械人工作區與工具負載。

## 建議學習次序 / Suggested study sequence

1. 先修正線性代數、微分方程、剛體自由體圖及 Python 數值運算；Lynch 與 Park 列出向量、矩陣、特徵值、微分及基礎 ODE 為建議背景。[1]
2. 研讀 *Modern Robotics* 第 2–6 章，完成位姿、正逆運動學及 Jacobian 練習。
3. 研讀第 8–9 章，實作正向與逆向動力學及軌跡生成。
4. 研讀第 10–12 章，加入碰撞規劃、控制及抓取；以第 13 章作移動平台延伸。[1]
5. 完成 SL 程式及軟夾爪交付物，逐項記錄測試結果和失敗條件。

## References

[1]: https://hades.mech.northwestern.edu/index.php/Modern_Robotics "Modern Robotics by Kevin M. Lynch and Frank C. Park, Northwestern Mechatronics Wiki"
[2]: https://khatib.stanford.edu/publications/pdfs/Khatib_1987_RA.pdf "A Unified Approach for Motion and Force Control of Robot Manipulators: The Operational Space Formulation"
[3]: https://arxiv.org/abs/1105.1186 "Sampling-based Algorithms for Optimal Motion Planning"
[4]: https://doi.org/10.1115/1.3140701 "Impedance Control: An Approach to Manipulation: Part III—Applications"
