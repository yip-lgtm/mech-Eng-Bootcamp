# Week 3: Soft Robotics

**24-Week Weekend Bootcamp · Mech-Eng**  
**學習路徑：**機械與材料 → 連續體運動學 → 氣動致動 → 感測與控制 → 安全抓取  
**本週系統：**單段、雙指氣動軟夾爪；選配安裝於 3R 剛性手臂

本週指南沿用 CUHK MAE 課程強調的力學、材料、控制、機電與實作脈絡。[1] 軟機器人以可變形構件與環境互動，與以離散剛體連桿為主的機器人形成不同建模挑戰；設計時應同時考慮材料、致動、感測和控制。[2]

## 學習成果與交付物

完成本週後，學習者應能：

1. 說明柔順性、連續體形變與形態計算如何影響任務能力。
2. 用弧長、曲率和彎曲平面角建立 PCC（分段常曲率）近似，並指出其適用條件。
3. 以壓力、幾何和力臂估算氣動彎曲致動器的彎矩，且明確列出簡化假設。
4. 設計接觸、夾持、保持、抬升與釋放的狀態邏輯，配置壓力、力與逾時保護。
5. 用可重現的 Python 範例計算 PCC 位姿、靈敏度與簡化抓取負載。

**應交付：**一頁系統方塊圖、PCC 數值計算、雙指夾爪草圖（標示腔室、受限層與氣路）、測試紀錄表，以及安全狀態機。模具尺寸、材料批次、操作壓力與負載必須以實際製作品的量測為準，不得把本文的示例數字當成已驗證規格。

## 5MM｜五個核心心智模型

### 1. 身體是連續形狀，不是更多離散關節

**English.** A continuum actuator is described by a shape field along arc length, not merely by a finite list of rigid joint angles. Piecewise constant curvature (PCC) compresses that field into arc segments with length \(L\), curvature \(\kappa\), and bending-plane angle \(\phi\). For one planar segment, the bend angle is \(\theta=\kappa L\). With \(L=0.10\,\mathrm{m}\), \(\kappa=8\,\mathrm{m^{-1}}\), the arc angle is \(0.8\,\mathrm{rad}\) (45.8°). This is a kinematic approximation, not a guarantee that the elastomer bends uniformly. [3]

**中文。**連續體致動器的形狀沿弧長連續變化，不能只用有限個剛性關節角完整描述。PCC 把形狀近似成若干圓弧，每段以長度 \(L\)、曲率 \(\kappa\) 和彎曲平面角 \(\phi\) 表示。單段平面彎曲滿足 \(\theta=\kappa L\)。若 \(L=0.10\,\mathrm{m}\)、\(\kappa=8\,\mathrm{m^{-1}}\)，則 \(\theta=0.8\,\mathrm{rad}\)，約為 45.8°。這是運動學近似，不代表矽膠一定均勻彎曲。[3]

### 2. 柔順性是任務設計變數

**English.** Compliance can reduce impact and allow passive conformity to object shape, but it also permits deformation under load and makes endpoint position load-dependent. The design question is therefore not simply “make it soft”; choose stiffness and contact geometry for the object, payload, and uncertainty. Rus and Tolley (2015) describe soft-bodied robots as systems whose deformable bodies change the design and control problem. [2]

**中文。**柔順性可以降低接觸衝擊，並讓手指被動貼合物體；同一柔順性也會令構件在負載下變形，使末端位置依賴外力。設計目標不是一味變軟，而是按物件、負載與不確定性選擇剛度和接觸幾何。Rus 與 Tolley（2015）指出，可變形本體會改變機器人的設計與控制問題。[2]

### 3. 結構會預先塑造控制結果

**English.** Chamber placement, wall thickness, fiber or fabric reinforcement, and an inextensible strain-limiting layer bias where deformation occurs. This is a form of morphological computation: geometry and material response passively shape motion before software corrects it. It does not eliminate sensing; manufacturing variation and contact can still alter the outcome. Fluid-driven designs and their fabrication, sensing, and control trade-offs are reviewed by Polygerinos et al. (2017). [4]

**中文。**氣室位置、壁厚、纖維或織物補強，以及限制伸長層，會預先決定較容易發生形變的位置。這可視為形態計算：幾何與材料在軟件控制介入前已塑造運動。但這不會消除感測需求，因為製造差異和接觸仍會改變結果。Polygerinos 等人（2017）回顧了流體驅動裝置的製造、感測和控制取捨。[4]

### 4. 模型保真度要配合決策用途

**English.** PCC is compact and useful for quick kinematic estimates when bending is smooth and torsion is small. It becomes inaccurate when curvature varies sharply, contact dominates, or extension and twist matter. Cosserat-rod models represent distributed strain and internal force/moment; finite-element models can resolve local material deformation at greater computational cost. Model choice follows the question being asked, not a universal ranking. [3]

**中文。**當彎曲平滑且扭轉很小時，PCC 適合快速估算運動學。若曲率急變、接觸主導形狀，或軸向伸長與扭轉不可忽略，PCC 誤差會增大。Cosserat 桿模型能表示分佈式應變、內力與內力矩；有限元素法可解析局部材料形變，但計算成本較高。模型應按要回答的問題選擇，沒有適用所有情境的單一最佳模型。[3]

### 5. 混合系統把定位與接觸分工

**English.** A rigid arm can provide gross positioning while a soft gripper conforms around an object. The interface still needs a load path, collision strategy, and coordinated sensing. A soft end effector does not make the complete manipulator intrinsically safe; the arm, mount, tubing, pressure source, and software remain part of the hazard analysis. This division is an engineering option, not a universal claim that hybrid systems outperform fully soft robots.

**中文。**剛性手臂可負責大範圍定位，軟夾爪則貼合物體外形。兩者接口仍要處理載荷傳遞、碰撞策略和感測協調。裝上軟末端不會令整台機械手臂自動具備固有安全性；手臂、支架、管路、氣源和程式都要納入危害分析。這是一種工程分工，而不是混合系統必然勝過全軟機器人的定論。

## 3DG｜三個根本分歧

### A. 低階物理模型，還是資料驅動控制？

**物理模型方：**PCC、Cosserat 桿和有限元素模型讓工程師檢查幾何與力學假設，也可用於狀態估算及約束控制。遇到新樣本或資料不足時，模型提供明確外推結構。[2][3]

**資料驅動方：**矽膠遲滯、黏彈性、製程差異與接觸使精確參數模型困難；以實測資料建立壓力到形狀或抓取結果的映射，可能更貼近特定裝置。弱點是資料分佈外的行為較難保證，且訓練資料必須涵蓋材料老化與物件變化。

**課堂裁決任務：**提出一個混合方案：用模型限定可行壓力範圍，以感測器回授補償慢變誤差，並用獨立測試物件比較模型與資料映射的泛化。

### B. 全軟機器人，還是軟末端加剛性定位？

**全軟方：**減少剛性連桿可提高環境順應性，讓機器人本體透過分布式形變接觸狹窄或不規則環境。這對抓取、穿行或安全接觸有吸引力。[2]

**混合方：**在要求重複定位、長距離搬運或明確負載路徑時，剛性基座能承擔定位任務，軟末端處理接觸變異。代價是接口、線纜與剛性部分仍帶來碰撞和故障模式。

**課堂裁決任務：**依「工作空間、定位誤差、最大負載、接觸風險、可維修性」五項列出需求，再說明選型，不以「軟」或「剛」作先驗答案。

### C. 氣動還是其他致動？

**氣動方：**流體壓力可直接作用於彈性腔室，適合製作可彎曲致動器；流體驅動軟裝置已有成熟的研究脈絡，涵蓋製造、感測、控制與人機互動。[4] 但氣源、閥、管線、可壓縮性和洩漏都會進入整機設計。

**替代致動方：**介電彈性體、形狀記憶合金、離子聚合物金屬複合材料及液壓各自提供不同的電壓、速度、力、行程與封裝折衷。不能只按致動材料的單項性能比較，應計入高壓電路、熱管理、驅動器和維修條件。

**課堂裁決任務：**為桌上型原型列出氣源、可攜性、噪音、輸出力、反應時間和安全約束，再選擇致動器；沒有脫離應用需求的「最佳」方式。

## 10Q｜由理解到設計的問題

1. PCC 的三個參數 \(L,\kappa,\phi\) 各自控制甚麼幾何量？
2. 在何種觀察下，常曲率假設會失效？你會用甚麼量測來檢查？
3. 為何偏置氣室和限制伸長層會令致動器朝特定方向彎曲？
4. 以 \(M\approx pAr\) 估算氣動彎矩時，每個量的單位是甚麼？模型漏掉了甚麼？
5. 壓力命令相同，為何充氣和放氣時可能得到不同曲率？
6. 如何分開「接觸力太大」與「壓力太高」兩種安全限制？
7. 夾爪如何用最少感測器判斷物件是否滑脫？需要哪些實驗資料？
8. 混合 3R 手臂與軟夾爪時，哪一層負責定位、接觸、保持和急停？
9. 你會用何種測試比較 PCC 預測與實際端點位置？誤差如何報告？
10. 若只容許一項硬件改動以改善安全性，你會改壓力洩放、力感測、機械限位還是急停？請以失效模式說明理由。

## 5DD｜五個雙語深讀

### 1. PCC 的幾何推導

**English.** For a planar constant-curvature section with arc length \(L\) and curvature \(\kappa\), define \(\theta=\kappa L\). With the base frame tangent aligned to the \(z\)-axis, the tip position is \(x=(1-\cos\theta)/\kappa\), \(z=\sin\theta/\kappa\). As \(\kappa\to0\), the straight-section limit is \(x\to0,z\to L\). This limit is important in code because direct division by a near-zero curvature is numerically unstable. For \(L=0.12\,\mathrm m\) and \(\kappa=6\,\mathrm{m^{-1}}\), \(\theta=0.72\,\mathrm{rad}\), \(x\approx0.0414\,\mathrm m\), and \(z\approx0.1100\,\mathrm m\). The equation describes an ideal centreline, not the complete surface shape. [3]

**中文。**平面常曲率段的弧長為 \(L\)、曲率為 \(\kappa\)，定義彎角 \(\theta=\kappa L\)。若基座座標的切線沿 \(z\) 軸，末端位置為 \(x=(1-\cos\theta)/\kappa\)、\(z=\sin\theta/\kappa\)。當 \(\kappa\to0\)，直線極限為 \(x\to0,z\to L\)。程式必須處理此極限，避免除以接近零的曲率。取 \(L=0.12\,\mathrm m\)、\(\kappa=6\,\mathrm{m^{-1}}\)，則 \(\theta=0.72\,\mathrm{rad}\)、\(x\approx0.0414\,\mathrm m\)、\(z\approx0.1100\,\mathrm m\)。這只描述理想中心線，不是整個表面形狀。[3]

### 2. 壓力如何產生彎曲力矩

**English.** A first-order estimate for a pressure chamber is force \(F\approx pA\), where gauge pressure \(p\) acts over an effective area \(A\). If the force acts with offset \(r\), a moment scale is \(M\approx pAr\). For \(p=40\,\mathrm{kPa}=40{,}000\,\mathrm{Pa}\), \(A=100\,\mathrm{mm^2}=1.0\times10^{-4}\,\mathrm{m^2}\), and \(r=8\,\mathrm{mm}=0.008\,\mathrm m\), this gives \(F\approx4.0\,\mathrm N\) and \(M\approx0.032\,\mathrm{N\,m}\). This is a scale estimate: it omits elastomer stiffness, chamber deformation, end effects, friction, and pressure loss. It is not a safe working-pressure recommendation.

**中文。**對壓力腔室作一階估算，可用 \(F\approx pA\)，其中表壓 \(p\) 作用於有效面積 \(A\)。若作用線偏離中性軸距離 \(r\)，彎矩量級為 \(M\approx pAr\)。取 \(p=40\,\mathrm{kPa}=40{,}000\,\mathrm{Pa}\)、\(A=100\,\mathrm{mm^2}=1.0\times10^{-4}\,\mathrm{m^2}\)、\(r=8\,\mathrm{mm}=0.008\,\mathrm m\)，得 \(F\approx4.0\,\mathrm N\)、\(M\approx0.032\,\mathrm{N\,m}\)。這只估算量級，未計矽膠剛度、腔室變形、端部效應、摩擦和壓降，也不是安全操作壓力建議。

### 3. 受限層、材料與被動形變

**English.** A strain-limiting layer resists extension on one side of a pressurized actuator. The chamber side expands more, so the composite bends toward the constrained side. In practice, bonding, layer thickness, fiber orientation, chamber geometry, and elastomer curing affect the deformation. A drawing should identify these features; a fabricated sample must be tested before any force or pressure limit is claimed. Polygerinos et al. (2017) survey fluid-driven devices, including fabrication and sensing considerations. [4]

**中文。**限制伸長層會阻止致動器一側伸長。加壓後，氣室側伸長較多，整體便朝受限側彎曲。實際形狀也受黏合、層厚、纖維方向、氣室幾何和固化狀態影響。設計圖應標出各層；宣稱力或壓力上限前，必須測試實際製品。Polygerinos 等人（2017）整理了流體驅動裝置的製造及感測因素。[4]

### 4. 滯後令壓力不是形狀的唯一決定量

**English.** A pressure-to-curvature map may depend on loading history because elastomers are viscoelastic and pneumatic systems have flow and valve dynamics. A quasi-static experiment should record both inflation and deflation branches at the same pressure steps. Report cycle count, settling time, pressure measurement location, and curvature estimation method. A single rising-pressure curve cannot characterize hysteresis or transient behavior.

**中文。**壓力與曲率的映射可能依賴先前狀態，因為彈性體具黏彈性，氣路亦有流動和閥的動態。準靜態測試應在相同壓力階梯記錄充氣與放氣兩條曲線，並報告循環次數、穩定時間、壓力感測位置和曲率估算方法。只有升壓曲線不能描述滯後或瞬態。

### 5. 混合手臂的責任界面

**English.** The rigid arm controls approach pose; the soft gripper manages local conformity and grasp force. The controller should exchange explicit signals: arm pose, contact state, allowable gripper pressure, and lift permission. A pressure command alone cannot certify a secure grasp, while a force reading alone cannot guarantee that an object will not slip. Validate the complete chain with representative objects and a low-energy test setup before increasing payload.

**中文。**剛性手臂控制接近姿態，軟夾爪處理局部貼合和抓取力。控制器應明確交換手臂姿態、接觸狀態、夾爪允許壓力和抬升許可等訊號。只有壓力命令不能證明抓牢；只有力讀數亦不能保證物件不滑脫。提升負載前，先用具代表性的物件和低能量測試配置驗證整條控制鏈。

## 10SL｜十個 worked solutions

以下程式均使用 Python 3 標準函式庫，可逐段複製執行。數字是教學算例，不是實體夾爪的額定規格。

### SL1 — 計算 PCC 彎角

給定 \(L=0.10\,\mathrm m\)、\(\kappa=8\,\mathrm{m^{-1}}\)，\(\theta=\kappa L=0.8\,\mathrm{rad}\)。

```python
L, kappa = 0.10, 8.0
print(f"theta={kappa * L:.3f} rad")
```

### SL2 — 計算 PCC 末端座標

使用 5DD 的幾何式，並對近零曲率採用直線極限。

```python
import math

def pcc_tip(L, kappa):
    if abs(kappa) < 1e-9:
        return 0.0, L
    theta = kappa * L
    return (1 - math.cos(theta)) / kappa, math.sin(theta) / kappa

print(tuple(round(v, 4) for v in pcc_tip(0.12, 6.0)))
```

### SL3 — 求常曲率圓弧半徑

\(R=1/|\kappa|\)。若 \(\kappa=6\,\mathrm{m^{-1}}\)，半徑為 0.1667 m。

```python
kappa = 6.0
print(f"R={1 / abs(kappa):.4f} m")
```

### SL4 — 壓力力與彎矩量級

單位換算後代入 \(F=pA\)、\(M=Fr\)。

```python
p = 40_000.0       # Pa
area = 100e-6       # m^2
lever = 0.008       # m
force = p * area
moment = force * lever
print(f"F={force:.2f} N, M={moment:.3f} N m")
```

### SL5 — 估算夾持負載下限

兩指各施法向力 \(N\)；若摩擦係數為 \(\mu\)，垂直夾持面的總摩擦力上限簡化為 \(2\mu N\)。安全係數 \(S\) 要求 \(2\mu N\ge S mg\)。此式忽略接觸面壓力分佈和動態衝擊。

```python
mu, mass, safety, g = 0.5, 0.20, 2.0, 9.81
N_each = safety * mass * g / (2 * mu)
print(f"normal force per finger >= {N_each:.2f} N")
```

### SL6 — 將位姿誤差化為百分比

若測得橫向端點誤差 4 mm，預期長度 120 mm，則相對誤差為 3.33%。

```python
error_mm, length_mm = 4.0, 120.0
print(f"relative error={100 * error_mm / length_mm:.2f}%")
```

### SL7 — 由影像端點估算曲率

對單段圓弧，若量得彎角 \(\theta\) 和弧長 \(L\)，則 \(\kappa=\theta/L\)。影像需先校正像素尺度及基座姿態。

```python
import math

theta_deg, arc_length = 45.0, 0.10
kappa = math.radians(theta_deg) / arc_length
print(f"curvature={kappa:.3f} 1/m")
```

### SL8 — 設定狀態逾時保護

範例用單調遞增時間計時；超時轉入安全停止，不在此程式直接驅動硬件。

```python
state, elapsed_s, timeout_s = "GRIP", 3.2, 3.0
if elapsed_s > timeout_s:
    state = "SAFE_STOP"
print(state)
```

### SL9 — 計算充放氣分支差值

同壓力點的兩分支曲率差可作滯後指標之一。正式測試應重複循環並報告不確定度。

```python
kappa_inflation, kappa_deflation = 5.8, 5.1
print(f"branch gap={abs(kappa_inflation - kappa_deflation):.2f} 1/m")
```

### SL10 — 壓力命令飽和

把控制器輸出限制在經實驗與器材額定值確認的範圍內。此算例的上限 35 kPa 僅供演示軟件飽和，不是實體建議值。

```python
command_kpa = 42.0
verified_limit_kpa = 35.0  # replace only after hardware validation
applied_kpa = max(0.0, min(command_kpa, verified_limit_kpa))
print(f"applied command={applied_kpa:.1f} kPa")
```

### Python 整合檢查

以下測試驗證 PCC 直線極限、曲率符號和數值輸出，執行時應印出 `PCC checks passed`。

```python
import math

def pcc_tip(L, kappa):
    if abs(kappa) < 1e-9:
        return 0.0, L
    theta = kappa * L
    return (1 - math.cos(theta)) / kappa, math.sin(theta) / kappa

assert pcc_tip(0.1, 0.0) == (0.0, 0.1)
x, z = pcc_tip(0.12, 6.0)
assert 0 < x < 0.12 and 0 < z < 0.12
assert pcc_tip(0.12, -6.0)[0] < 0
print("PCC checks passed")
```

## 5MR｜五張專屬 Mermaid 圖

### 1. 從設計需求到可測試原型

```mermaid
flowchart LR
    A[物件與負載需求] --> B[材料與腔室幾何]
    B --> C[氣動致動器原型]
    C --> D[壓力與形狀量測]
    D --> E[PCC 或資料映射]
    E --> F[抓取控制與安全界限]
    F --> G[重複性及失效測試]
    G -->|修訂| B
```

### 2. 軟致動器力與形變路徑

```mermaid
flowchart TD
    P[輸入表壓 p] --> Q[腔室壁面載荷 pA]
    Q --> G[腔室膨脹]
    R[偏置腔室幾何] --> M[不對稱軸向伸長]
    S[限制伸長層] --> M
    G --> M
    M --> K[曲率 kappa 與彎角 theta]
    K --> X[末端位置及接觸形狀]
    X -->|負載反作用| G
```

### 3. 雙指夾持狀態機

```mermaid
stateDiagram-v2
    [*] --> SAFE_IDLE
    SAFE_IDLE --> APPROACH: start and checks pass
    APPROACH --> CONTACT_CHECK: object region reached
    CONTACT_CHECK --> GRIP: contact detected
    CONTACT_CHECK --> SAFE_STOP: timeout or force limit
    GRIP --> HOLD: grasp criterion met
    GRIP --> SAFE_STOP: pressure or force limit
    HOLD --> LIFT: arm lift permission
    HOLD --> REGRIP: slip detected
    REGRIP --> HOLD: verified grasp
    REGRIP --> SAFE_STOP: retry limit
    LIFT --> RELEASE: place confirmed
    RELEASE --> SAFE_IDLE: pressure vented
    SAFE_STOP --> SAFE_IDLE: manual reset and inspection
```

### 4. 3R 手臂與軟夾爪訊號序列

```mermaid
sequenceDiagram
    participant C as Supervisor
    participant A as 3R Arm
    participant G as Soft Gripper
    participant S as Force and pressure sensors
    C->>A: Move to approach pose
    A-->>C: Pose reached
    C->>A: Slow compliant approach
    S-->>C: Contact and force status
    C->>G: Bounded pressure command
    G-->>S: Deform around object
    S-->>C: Grip and slip status
    C->>A: Lift only if grasp verified
    C->>G: Vent on release
```

### 5. 設計判斷：何時 PCC 足夠？

```mermaid
flowchart TD
    A[需要預測形狀或末端位置？] --> B{單段彎曲是否近似均勻？}
    B -->|否| C[量測形狀並考慮 Cosserat 或 FEM]
    B -->|是| D{扭轉、接觸或軸向伸長是否主導？}
    D -->|是| C
    D -->|否| E[用 PCC 建立快速幾何模型]
    E --> F[與實測端點比較]
    F --> G{誤差滿足任務需求？}
    G -->|否| C
    G -->|是| H[保留 PCC 並記錄適用條件]
```

## 實作與驗證工作單

### 設計紀錄

- 畫出兩指、氣腔、受限層、進氣口、固定座和感測位置。
- 記錄彈性體品牌與硬度標示、混合比例、固化程序、模具尺寸及批次。
- 量測壓力感測器與閥的型號、額定範圍、供電和洩壓方式。
- 先以無負載、低能量方式逐級測試；壓力上限必須由全部元件額定值及樣件測試共同決定。

### 測試表欄位

每個測試點記錄：樣件編號、循環次數、壓力（kPa）、等待時間（s）、彎角（°）、端點座標（mm）、抓取物質量（g）、滑移距離（mm）、異常及操作者。充氣與放氣都要記錄。至少比較空載彎曲、夾持穩定性和重複循環三種工況。

### 安全停止條件

出現壓力越界、力越界、管線脫落、可見裂縫、感測器失效或狀態逾時時，停止加壓並依硬件設計洩壓。急停與洩壓應能在控制器故障時發揮作用；測試者不得把手放在受壓腔室、模具或夾爪閉合區內。先做無人接觸的台架測試，再考慮操作人員附近的應用。

## 五個自測答案要點

1. \(L\) 是弧長；\(\kappa\) 決定彎曲程度及半徑 \(R=1/|\kappa|\)；\(\phi\) 指彎曲平面方向。
2. 以影像或形狀感測沿長度取樣曲率；若曲率變化遠大於量測不確定度，單段 PCC 不適用。
3. 腔室膨脹產生不對稱伸長；受限側伸長較少，故整體彎向限制層一側。
4. \(p\) 單位 Pa、\(A\) 單位 \(\mathrm m^2\)、\(r\) 單位 m；\(pAr\) 單位 \(\mathrm{N\,m}\)。它忽略材料與腔室非線性。
5. 以相同壓力下的充氣與放氣曲率差，配合重複循環及穩定時間，量化滯後。

## 延伸閱讀與來源

CUHK 官方課程頁用以定位機械與自動化工程的材料、力學、控制、機電及實作脈絡；以下論文和教材支撐軟機器人及連續體建模內容。

**References**

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK Mechanical and Automation Engineering programme"
[2]: https://pubmed.ncbi.nlm.nih.gov/26017446/ "Rus and Tolley 2015, Design, fabrication and control of soft robots"
[3]: https://www.opencontinuumrobotics.com/101/2022/12/02/cc-kinematics.html "Open Continuum Robotics, Constant Curvature Kinematics"
[4]: https://advanced.onlinelibrary.wiley.com/doi/abs/10.1002/adem.201700016 "Polygerinos et al. 2017, Review of Fluid-Driven Intrinsically Soft Devices"
[5]: https://dspace.mit.edu/handle/1721.1/100772 "MIT DSpace author manuscript record for Rus and Tolley 2015"
