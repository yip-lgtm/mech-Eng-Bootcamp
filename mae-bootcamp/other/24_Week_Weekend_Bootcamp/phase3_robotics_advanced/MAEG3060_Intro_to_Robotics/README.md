# MAEG3060 Introduction to Robotics

**Phase 3 · Robotics advanced · priority: high**  
**課程用途 / Purpose:** 以機器人操作手臂為主線的自學課程指南，連接模型、計算、模擬與 3R 實作。這不是 CUHK 的正式講義或評核文件。

CUHK MAE 將 MAEG3060 的範圍列為機器人分類、感測器與致動器、座標框架、齊次變換、Denavit–Hartenberg（DH）表示、正逆運動學、Jacobian 與靜力學、奇異點、工作空間及軌跡生成，並包括機器人應用創意專題。[1] 本指南按這些學習成果組織內容。

## 學習成果與先備知識 / Outcomes and prerequisites

完成本指南後，學生應能：

1. 描述機器人操作手臂、關節、致動器與感測器的作用，並選擇適合任務的座標框架。
2. 使用齊次變換連乘計算末端位姿，並能建立一致的 DH 表格或 PoE 模型。
3. 為平面 2R/3R 手臂推導正運動學、解析逆運動學及幾何可達條件。
4. 推導速度 Jacobian，解釋秩缺失、可操作度與靜力映射，辨別機器人奇異點與姿態參數化奇異點。
5. 規劃關節空間或任務空間軌跡，並驗證位置、速度、關節限位及碰撞等限制。
6. 以可重現程式與實驗資料完成一個有明確使用者需求的機械手臂應用提案。

先備包括向量微積分、矩陣運算、三角函數、牛頓力學及基礎 Python。Lynch 與 Park 的教材亦將線性代數、微積分、基本力學和程式能力列作背景知識。[2]

## 5MM：五個核心心智模型 / Five mental models

### 1. 變換是座標系之間的映射 / A transform maps coordinates between frames

令 \({}^{A}T_B=\begin{bmatrix}{}^{A}R_B&{}^{A}p_B\\0&1\end{bmatrix}\in SE(3)\)。它把以 B 表示的點轉成 A 表示：\({}^{A}\tilde p={}^AT_B{}^{B}\tilde p\)。旋轉矩陣須滿足 \(R^TR=I\)、\(\det R=+1\)。連乘次序不可交換：\({}^{0}T_3={}^0T_1{}^1T_2{}^2T_3\)。對平面旋轉手臂，角度以 rad 計，位置以 m 計。剛體位姿以 4×4 矩陣表示是 Lynch 與 Park 在第三章採用的形式。[2]

### 2. 正運動學把關節配置映到末端位姿 / Forward kinematics maps joints to a tool pose

對長度 \(L_1=L_2=1.0\,m\) 的平面 2R 手臂，
\[
x=L_1\cos q_1+L_2\cos(q_1+q_2),\quad y=L_1\sin q_1+L_2\sin(q_1+q_2).
\]
取 \(q_1=30^\circ\)、\(q_2=60^\circ\)，得 \((x,y)=(0.8660,1.5000)\,m\)，工具方向 \(q_1+q_2=90^\circ\)。正解對固定關節值唯一；不同關節配置仍可能落在相同末端位置。正運動學及 PoE 是 Lynch 與 Park 第四章主題。[2]

### 3. 逆運動學是受限的多解問題 / Inverse kinematics is a constrained, often multi-solution problem

對平面 2R，令 \(c_2=(x^2+y^2-L_1^2-L_2^2)/(2L_1L_2)\)，則 \(q_2=\pm\cos^{-1}(c_2)\)，\(q_1=\operatorname{atan2}(y,x)-\operatorname{atan2}(L_2\sin q_2,L_1+L_2\cos q_2)\)。可達條件為 \(|L_1-L_2|\le\sqrt{x^2+y^2}\le L_1+L_2\)。例：兩臂均 1 m、目標 (1,1) m，\(c_2=0\)，邊界解為 \(q_2=0\)，此時手臂伸直並處於奇異位形。多解、無解及冗餘解由目標與機構共同決定。[2]

### 4. Jacobian 是局部速度與力的橋樑 / The Jacobian links local velocity and force

微分運動學寫成 \(\dot x=J(q)\dot q\)。平面 2R 的位置 Jacobian 為
\[
J=\begin{bmatrix}-L_1\sin q_1-L_2\sin(q_1+q_2)&-L_2\sin(q_1+q_2)\\L_1\cos q_1+L_2\cos(q_1+q_2)&L_2\cos(q_1+q_2)\end{bmatrix}.
\]
其行列式 \(\det J=L_1L_2\sin q_2\)。取兩臂長 1 m、\(q_2=90^\circ\)，行列式為 \(1\,m^2\)；當 \(q_2=0\) 時為 0，速度映射失去滿秩。靜力關係為 \(\tau=J^Tf\)（同一座標與功率符號慣例下）。Lynch 與 Park 第五章以 Jacobian 同時處理速度、奇異性、可操作度與靜力學。[2]

### 5. 軌跡把幾何目標變成可執行運動 / A trajectory turns geometric goals into executable motion

關節空間五次多項式可同時令起終點速度、加速度為零。若 \(q(0)=0\)、\(q(T)=1\,rad\)、\(T=2\,s\)，使用 \(q(t)=q_0+(q_f-q_0)(10s^3-15s^4+6s^5)\)，其中 \(s=t/T\)。在 \(t=1\,s\) 時 \(s=0.5\)，故 \(q=0.5\,rad\)。仍須檢查速度、加速度、關節限位及路徑碰撞。軌跡生成是《Modern Robotics》第九章內容。[2]

## 3DG：三個有根據的工程取捨 / Three engineering trade-offs

### 1. DH 與 PoE：教學簡潔或幾何可讀性

DH 以每節連桿四個參數表達相鄰框架，對標準串聯手臂容易建表，但框架指派規則可能帶來符號與索引錯誤。PoE 以關節螺旋軸及 home pose 表達整體正運動學，不必為每節連桿指定 DH 框架。Lynch 與 Park 將 DH 放在附錄 C，並指出 PoE 可任意選擇基座與末端框架。[2] **本課判斷：**初學者先用 DH 熟悉鏈式變換，再用 PoE 做獨立交叉檢查；沒有一種表示法在所有機構與教學目標下都必然較優。

### 2. 解析 IK 與數值 IK：精確結構或通用性

解析解能列出離散分支，運算快且可解釋；幾何結構未必允許封閉解，冗餘手臂通常需額外最佳化。數值法可處理一般鏈，但可能受初值、阻尼與局部收斂影響。Lynch 與 Park 第六章先討論特定 6-DOF 結構解析解，再推導一般開鏈數值法及冗餘情況的偽逆方法。[2] **本課判斷：**對平面 2R 先用解析解作基準，再比較 Newton / damped least squares；不要把「較一般」誤當作「任何目標都能收斂」。

### 3. 位置 Jacobian 與完整 twist Jacobian：簡化任務或完整位姿

若任務只要求筆尖在平面走線，2×n 位置 Jacobian 已足夠；若工具方向也受約束，須納入角速度或完整 6D twist。Jacobian 欄位、座標表達及末端參考點必須一致。教材採用 6 維 twist 作為三維末端速度的偏好表示，並說明奇異性對應 Jacobian 失去最大秩。[2] **本課判斷：**先明確定義 task space，再選 Jacobian 維度；不可把 Euler 角速度參數化退化直接當成機構失去自由度。

## 10Q：深度理解問題 / Questions

1. 為什麼齊次變換的乘法順序不能任意調換？請用一個旋轉加平移的數值反例說明。
2. 在 DH 表格中，\(a_i\)、\(\alpha_i\)、\(d_i\)、\(\theta_i\) 各自代表甚麼幾何量？哪些是轉動關節變數？
3. 平面 2R 手臂為何通常有肘上與肘下兩組逆解？在甚麼位置兩分支合併？
4. 對平面 2R 的 Jacobian，為何 \(\sin q_2=0\) 導致位置速度方向退化？
5. Jacobian 的奇異值及可操作度橢球如何描述方向性速度能力？
6. 為何 \(J^{-1}\) 不適用於非方陣 Jacobian，且在接近奇異位形時直接求逆會不穩定？
7. 7-DOF 手臂跟蹤 6D 位姿時，如何利用零空間偏好避開障礙或關節限位？
8. DH 與 PoE 各自的框架選取和參數優勢是甚麼？如何以同一測試姿態交叉驗證？
9. 平行閉鏈機構為何正運動學可能比逆運動學更難？請說明閉環約束的影響。
10. 靜力下 \(\tau=J^Tf\) 的物理意義是甚麼？若 Jacobian 近奇異，輸出力與關節力矩能力會如何改變？

## 5DD：五個雙語深度解析 / Five bilingual deep dives

### DD1 — 座標框架與齊次變換 / Frames and homogeneous transforms

**English.** A frame is a coordinate convention attached to a base, link, or tool. A homogeneous transform contains both orientation and origin position. Its superscript and subscript state the mapping direction, so frame labels should be carried through every multiplication. A point is not a transform: transform the point's homogeneous coordinates, and do not add translations to direction vectors.

**中文。** 座標框架是附在基座、連桿或工具上的座標約定。齊次變換同時編碼方向與原點位置。上標和下標表示轉換方向，所以每次相乘都要追蹤框架標籤。點不是變換矩陣；點的齊次座標會受平移影響，純方向向量的齊次末項則為 0。

### DD2 — DH 與 PoE 建模 / DH and PoE modeling

**English.** DH compresses a serial chain into repeated adjacent-frame transforms. The benefit is a compact parameter table. The cost is that a mistaken frame assignment changes signs or offsets throughout the chain. PoE instead records each joint's screw axis in a common space frame and the home configuration. Both describe the same rigid-body kinematics when conventions and data are consistent. Lynch and Park present PoE in Chapter 4 and DH in Appendix C.[2]

**中文。**DH 將串聯鏈壓縮為重複的相鄰框架變換，優點是參數表簡潔；代價是框架放錯會使整條鏈的符號或偏移出錯。PoE 則記錄各關節在共同空間框架中的螺旋軸，以及零位姿。只要慣例與資料一致，兩者描述的是同一剛體運動學。Lynch 與 Park 在第四章介紹 PoE，附錄 C 介紹 DH。[2]

### DD3 — 逆運動學與解分支 / Inverse kinematics and solution branches

**English.** IK asks for joint values that realize a task-space target. A target can have multiple configurations, no configuration, or a continuum of configurations for a redundant arm. Analytic planar 2R solutions expose the elbow branches through the sign of \(\sin q_2\). Numerical solvers trade explicit branch enumeration for local iteration. A practical solver should check the final pose error, joint bounds, and collision state rather than accepting an optimizer's status alone.[2]

**中文。**逆運動學尋找能達成任務空間目標的關節值。一個目標可能對應多個配置、沒有可行配置，或在冗餘手臂上對應連續配置。平面 2R 解析解以 \(\sin q_2\) 的正負呈現肘部解支；數值解法則以局部迭代取代明確列舉分支。實作時須檢查末端誤差、關節界限和碰撞狀態，不能只看最佳化器回報成功。[2]

### DD4 — 奇異性、可操作度與力 / Singularity, manipulability, and force

**English.** A kinematic singularity occurs when the Jacobian loses rank. Some end-effector velocity directions then require unbounded joint rates, while other directions may be unavailable. The singular values quantify the local stretching of joint velocity into task velocity. Static duality uses \(\tau=J^Tf\), derived from equal instantaneous power \(\tau^T\dot q=f^T\dot x\). Thus velocity and force capability are coupled, but the exact wrench depends on the chosen frame and point of application.[2]

**中文。**運動學奇異點是 Jacobian 降秩的位置。此時某些末端速度方向需要無界關節速度，另一些方向則無法產生。奇異值量化關節速度映射到任務速度時的局部伸縮。靜力對偶關係 \(\tau=J^Tf\) 可由瞬時功率相等 \(\tau^T\dot q=f^T\dot x\) 推得。因此速度能力與施力能力相連，但 wrench 數值取決於所用框架及施力點。[2]

### DD5 — 軌跡、感測與安全驗證 / Trajectories, sensing, and safety checks

**English.** A path specifies geometric configurations; a trajectory adds timing. A smooth joint trajectory does not guarantee a collision-free tool path, and a collision-free path does not guarantee actuator feasibility. Encoders estimate joint motion, while task-specific sensors can detect contact or objects. Validate units, sampling time, velocity and acceleration limits, workspace, and emergency-stop behavior before running hardware. Trajectory generation is treated in Chapter 9 of Modern Robotics.[2]

**中文。**路徑描述幾何配置；軌跡再加入時間參數。平滑的關節軌跡不保證工具路徑無碰撞，無碰撞路徑也不保證致動器可實現。編碼器估計關節運動，任務感測器則可偵測接觸或物件。上機前要檢查單位、取樣時間、速度與加速度上限、工作空間和急停行為。《Modern Robotics》第九章討論軌跡生成。[2]

## 10SL：可執行練習與解答 / Runnable exercises and solutions

每段程式可獨立儲存或直接貼入 Python 3 執行，只使用標準函式庫。角度輸入以度表示時，程式明確轉為 rad。

### SL1 — 平面 2R 正運動學 / Planar 2R forward kinematics

給定 \(L_1=L_2=1\,m\)、\(q=(30^\circ,60^\circ)\)，求末端位置。

```python
import math
L1 = L2 = 1.0
q1, q2 = map(math.radians, (30.0, 60.0))
x = L1 * math.cos(q1) + L2 * math.cos(q1 + q2)
y = L1 * math.sin(q1) + L2 * math.sin(q1 + q2)
print(f"x={x:.4f} m, y={y:.4f} m")
assert abs(x - 0.8660254) < 1e-6 and abs(y - 1.5) < 1e-6
```

**答案 / Answer:** \((x,y)=(0.8660,1.5000)\,m\)。此處末端方向為 \(90^\circ\)。

### SL2 — 2R 解析逆運動學 / Analytic 2R inverse kinematics

求兩個長 1 m 的連桿到達 (1,1) m 的肘部解。

```python
import math
L1 = L2 = 1.0
x, y = 1.0, 1.0
c2 = (x*x + y*y - L1*L1 - L2*L2) / (2*L1*L2)
assert -1.0 <= c2 <= 1.0
for sign in (1.0, -1.0):
    q2 = sign * math.acos(c2)
    q1 = math.atan2(y, x) - math.atan2(L2*math.sin(q2), L1 + L2*math.cos(q2))
    print(f"q1={math.degrees(q1):.2f} deg, q2={math.degrees(q2):.2f} deg")
```

**答案 / Answer:** \(q_2=0^\circ\)，兩個分支在伸直邊界合併；\(q_1=45^\circ\)。

### SL3 — 可達性檢查 / Reachability check

判斷長 0.8 m 與 0.6 m 的 2R 手臂能否到達距基座 1.5 m 的點。

```python
L1, L2, radius = 0.8, 0.6, 1.5
minimum, maximum = abs(L1-L2), L1+L2
reachable = minimum <= radius <= maximum
print(f"reachable={reachable}; range=[{minimum:.1f}, {maximum:.1f}] m")
assert not reachable
```

**答案 / Answer:** 不可達，最大伸展半徑為 1.4 m。

### SL4 — 位置 Jacobian 與行列式 / Position Jacobian and determinant

驗證 2R 手臂 \(\det J=L_1L_2\sin q_2\)。

```python
import math
L1, L2 = 0.7, 0.5
q1, q2 = math.radians(20), math.radians(50)
a = -L1*math.sin(q1)-L2*math.sin(q1+q2)
b = -L2*math.sin(q1+q2)
c = L1*math.cos(q1)+L2*math.cos(q1+q2)
d = L2*math.cos(q1+q2)
det = a*d - b*c
expected = L1*L2*math.sin(q2)
print(f"det(J)={det:.6f} m^2")
assert abs(det-expected) < 1e-12
```

**答案 / Answer:** 行列式約 \(0.2681\,m^2\)，等於解析式。

### SL5 — 奇異位形檢查 / Singularity check

檢查 \(q_2=0\) 與 \(q_2=90^\circ\) 的 2R Jacobian 行列式。

```python
import math
L1 = L2 = 1.0
for deg in (0.0, 90.0):
    determinant = L1*L2*math.sin(math.radians(deg))
    print(f"q2={deg:.0f} deg: det(J)={determinant:.1f} m^2")
assert abs(math.sin(0.0)) < 1e-12
assert abs(math.sin(math.pi/2)-1.0) < 1e-12
```

**答案 / Answer:** 0° 時降秩；90° 時行列式為 1 m²。這是位置 Jacobian 的平面模型結論。

### SL6 — 末端速度計算 / End-effector velocity

在 \(L_1=L_2=1\,m\)、\(q_1=0\)、\(q_2=90^\circ\)、\(\dot q=(0.2,0.1)\,rad/s\) 計算 \((\dot x,\dot y)\)。

```python
import math
L1 = L2 = 1.0
q1, q2 = 0.0, math.pi/2
qd1, qd2 = 0.2, 0.1
j11 = -L1*math.sin(q1)-L2*math.sin(q1+q2)
j12 = -L2*math.sin(q1+q2)
j21 = L1*math.cos(q1)+L2*math.cos(q1+q2)
j22 = L2*math.cos(q1+q2)
xd = j11*qd1 + j12*qd2
yd = j21*qd1 + j22*qd2
print(f"xdot={xd:.3f} m/s, ydot={yd:.3f} m/s")
assert abs(xd + 0.3) < 1e-12 and abs(yd - 0.2) < 1e-12
```

**答案 / Answer:** \((-0.300,0.200)\,m/s\)。

### SL7 — 靜力映射 / Static force mapping

工具在平面承受 \(f=(10,0)\,N\)。以 SL6 姿態計算關節力矩。

```python
import math
L1 = L2 = 1.0
q1, q2 = 0.0, math.pi/2
fx, fy = 10.0, 0.0
j11 = -L1*math.sin(q1)-L2*math.sin(q1+q2)
j12 = -L2*math.sin(q1+q2)
j21 = L1*math.cos(q1)+L2*math.cos(q1+q2)
j22 = L2*math.cos(q1+q2)
tau1 = j11*fx + j21*fy
tau2 = j12*fx + j22*fy
print(f"tau=({tau1:.1f}, {tau2:.1f}) N m")
assert abs(tau1 + 10.0) < 1e-12 and abs(tau2 + 10.0) < 1e-12
```

**答案 / Answer:** \(\tau=(-10,-10)\,N\,m\)，負號按定義的正關節方向而定。

### SL8 — 五次時間標定 / Quintic time scaling

由 0 到 1 rad，歷時 2 s；求中點位置及端點速度。

```python
def q(t, T=2.0, q0=0.0, qf=1.0):
    s = t / T
    return q0 + (qf-q0)*(10*s**3 - 15*s**4 + 6*s**5)
def qdot(t, T=2.0, q0=0.0, qf=1.0):
    s = t / T
    return (qf-q0)/T*(30*s**2 - 60*s**3 + 30*s**4)
print(f"q(1)={q(1):.3f} rad; qdot(0)={qdot(0):.1f}; qdot(2)={qdot(2):.1f} rad/s")
assert abs(q(1)-0.5) < 1e-12 and abs(qdot(0))+abs(qdot(2)) < 1e-12
```

**答案 / Answer:** 中點 0.5 rad；兩端速度均為 0 rad/s。

### SL9 — 齊次變換連乘 / Homogeneous transform composition

先繞 z 軸旋轉 90°，再沿第一座標系 x 軸平移 1 m；求原點映射。

```python
import math
c, s = math.cos(math.pi/2), math.sin(math.pi/2)
R = ((c,-s,0.0),(s,c,0.0),(0.0,0.0,1.0))
p = (1.0,0.0,0.0)
# Transform the point (1, 0, 0) expressed in the rotated frame.
point_B = (1.0,0.0,0.0)
point_A = tuple(sum(R[i][j]*point_B[j] for j in range(3))+p[i] for i in range(3))
print(tuple(round(v, 3) for v in point_A))
assert all(abs(a-b)<1e-12 for a,b in zip(point_A,(1.0,1.0,0.0)))
```

**答案 / Answer:** \((1,1,0)\,m\)。框架標記決定平移是在旋轉前或旋轉後表達。

### SL10 — Jacobian 阻尼最小平方 / Damped least-squares step

以 \(J=\operatorname{diag}(1,0.01)\)、誤差 \(e=(0.1,0.1)\)、阻尼 \(\lambda=0.1\) 計算 \(\Delta q=J^T(JJ^T+\lambda^2I)^{-1}e\)。

```python
J = ((1.0,0.0),(0.0,0.01))
e = (0.1,0.1)
lam = 0.1
# Diagonal J makes the damped least-squares solution elementwise.
dq = tuple(J[i][i]*e[i]/(J[i][i]**2+lam**2) for i in range(2))
print(f"delta_q=({dq[0]:.4f}, {dq[1]:.4f})")
assert abs(dq[0]-0.09900990099)<1e-9 and abs(dq[1]-0.09900990099)<1e-9
```

**答案 / Answer:** \(\Delta q\approx(0.09901,0.09901)\)。阻尼限制弱方向的更新幅度；正式實作仍需計算非對角一般矩陣並檢查任務誤差。

## 5MR：五張機器人學專屬圖 / Five robotics-specific diagrams

### MR1 — 變換連乘與機器人鏈 / Transform chain

```mermaid
flowchart LR
    B[Base frame 0] -->|T01 q1| L1[Link 1]
    L1 -->|T12 q2| L2[Link 2]
    L2 -->|T23 q3| E[End-effector frame 3]
    B -.->|T03 = T01 T12 T23| E
```

### MR2 — 2R 逆運動學的可達與分支 / 2R reachability and branches

```mermaid
flowchart TD
    G[Target x,y] --> R{Radius within abs L1-L2 and L1+L2?}
    R -->|No| N[Unreachable: reject target]
    R -->|Yes| C[Compute c2 from cosine rule]
    C --> P[q2 = +acos c2: elbow branch A]
    C --> M[q2 = -acos c2: elbow branch B]
    P --> V[Check limits and FK residual]
    M --> V
```

### MR3 — Jacobian 微分運動學與奇異性 / Jacobian velocity and singularity

```mermaid
flowchart LR
    Q[Joint configuration q] --> J[Evaluate Jacobian J q]
    D[Joint rate qdot] --> MAP[Twist or task velocity = J qdot]
    J --> MAP
    J --> RANK{Full task rank?}
    RANK -->|Yes| OK[Local task directions available]
    RANK -->|No| S[Singularity: lost direction or unbounded rate]
```

### MR4 — 數值逆運動學閉環 / Numerical IK loop

```mermaid
flowchart TD
    A[Desired pose Xd and initial q] --> E[Compute pose error e]
    E --> T{Error below tolerance?}
    T -->|Yes| F[Return q after limits and collision checks]
    T -->|No| J[Compute Jacobian at q]
    J --> D[Compute damped least-squares step]
    D --> U[Update q and enforce bounds]
    U --> E
```

### MR5 — 由任務到安全軌跡 / From task to validated trajectory

```mermaid
flowchart LR
    NEED[Community need] --> TASK[Define end-effector task]
    TASK --> IK[IK and branch selection]
    IK --> PATH[Generate joint or Cartesian path]
    PATH --> CHECK[Check limits, velocity, acceleration, collisions]
    CHECK -->|Pass| SIM[Simulate and measure error]
    CHECK -->|Fail| PATH
    SIM --> DEMO[Prototype demo and evidence]
```

## 3R 手臂與 24 週 Bootcamp 對接 / Link to the 3R arm and bootcamp

先依實際連桿長度及零位定義寫出 3R 正運動學，再以幾組關節角與模擬器末端讀值比對。3R 平面手臂只控制位置時通常有冗餘自由度；若另將工具方向納入，任務維度可能增加至三。需明確聲明任務空間後再建立 Jacobian。

對每個姿態，記錄 Jacobian 的秩或最小奇異值，標出工作空間邊界與近奇異區。數值 IK 使用多個初始值測試，輸出末端殘差、關節限位狀態與求解耗時。上機前在模擬器測試速度、加速度和碰撞；實物測試設置低速、急停和安全工作區。

**專題交付物 / Project deliverables:** 一頁問題陳述與使用者需求；有標註尺寸及關節限位的機構草圖；DH 或 PoE 模型與正運動學測試；IK/Jacobian 程式及測試案例；工作空間或奇異性圖；模擬或原型影片；一份包含效能、限制及安全風險的短報告。CUHK 課程頁指出 MAEG3060 包含為社區或全球用途設計機器人操作手臂新應用的創意專題。[1]

## 完成檢核 / Completion checklist

- [ ] 以至少三組關節值核對 3R 正運動學與模擬器。
- [ ] 對可達及不可達目標各執行一次 IK，並驗證 forward-kinematics residual。
- [ ] 畫出工作空間與至少一個奇異位形，說明 Jacobian 秩。
- [ ] 執行本指南十個 Python 練習，結果符合斷言。
- [ ] 專題資料包含設計需求、限制、驗證證據與安全措施。

## References

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK MAE Mechanical and Automation Engineering — MAEG3060 course description"
[2]: https://hades.mech.northwestern.edu/index.php/modern_Robotics "Lynch and Park, Modern Robotics — Northwestern textbook resource page"
[3]: https://hades.mech.northwestern.edu/images/7/7f/MR.pdf "Lynch and Park, Modern Robotics, 2017 preprint"
