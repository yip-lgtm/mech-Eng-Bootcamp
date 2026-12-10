# MAEG5080 Smart Materials and Structures

**Phase 3｜Robotics advanced｜Priority: ⭐⭐⭐⭐**  
**課程用途 / Purpose:** 這份指南把智慧材料物理、可計算模型、致動器選型與混合軟夾爪設計連成一條學習路徑。CUHK 課程描述涵蓋壓電致動器、形狀記憶合金（SMA）、介電彈性體（DEA）、機構設計、應用，以及靜態變形與動態／振動數學模型。[1]

## 學習成果 / Learning outcomes

完成本指南後，你可以：

1. 由場或溫度輸入建立感測—致動—結構—負載的物理鏈。
2. 用量綱一致的方程估算壓電位移、SMA 熱響應與 DEA 電致壓力。
3. 解釋遲滯、頻寬、效率、壽命與封裝如何限制材料性能。
4. 為指定軟夾爪任務選擇致動方式，並寫出可測試的驗證指標。

> 本指南是自學課程地圖與練習，不是 CUHK 正式 syllabus、材料採購規格或高壓實驗操作指引。

## 5MM｜五個核心心智模型

### 1. 材料是能量轉換器，不是孤立的「聰明」元件

**English.** Model a smart-material actuator as an energy path: electrical, thermal, magnetic, or chemical input changes a material state; constitutive coupling produces strain or force; a structure transforms that deformation into useful motion. A useful first-order actuator balance is `W_out ≤ η E_in`, where `η` depends on the entire actuator and its operating cycle, not only the active material.

**中文。** 把智慧材料致動器視為能量轉換鏈：電、熱、磁或化學輸入改變材料狀態；本構耦合產生應變或力；機構再把變形轉成有效運動。第一階估算可用 `W_out ≤ η E_in`；效率 `η` 取決於完整致動器和循環，而非單看材料。

**設計檢查。** 畫出輸入能源、材料、傳力結構、負載與熱／電／化學回路。漏掉其中一段時，性能數字通常不能直接比較。

### 2. 位移、力與頻寬構成選型三角

**English.** A free-strain material does not guarantee useful loaded stroke. A simple linear actuator approximation is `F = k_a (x_0 − x)`, where `x_0` is free stroke and `k_a` is actuator stiffness. Under load stiffness `k_L`, equilibrium gives `x = x_0 k_a/(k_a+k_L)`. Thermal SMA can produce useful force but must heat and cool; piezoelectric ceramics offer small rapid strain and high stiffness; DEA can provide large area deformation but needs high electric field and compliant electrodes.

**中文。** 自由應變不代表帶負載時仍有相同行程。線性近似為 `F = k_a (x_0 − x)`，其中 `x_0` 是自由行程、`k_a` 是致動器剛度。負載剛度 `k_L` 下，平衡位移為 `x = x_0 k_a/(k_a+k_L)`。熱驅動 SMA 可產生可用推力但需升溫與冷卻；壓電陶瓷應變小、反應快且剛度高；DEA 可大面積變形但需要高電場與柔順電極。

**算例。** `x_0=2.0 mm`、`k_a=8 N/mm`、`k_L=8 N/mm`，故 `x=1.0 mm`、負載力 `F=8 N`。這只是一個線性工作點模型，不能代替非線性或失穩分析。

### 3. 遲滯是狀態記憶，不只是測量誤差

**English.** SMA phase fraction, ferroelectric domain state, viscoelastic deformation, and ionic concentration can depend on loading history. Therefore, an input-output curve may not be single-valued. A controller that maps voltage directly to position without state estimation can show path-dependent error. NASA’s SMA guide identifies temperature, stress, hysteresis, and nonlinear behavior as control challenges.[2]

**中文。** SMA 相分率、鐵電畴狀態、黏彈變形與離子濃度都可能依賴載入歷史，所以輸入—輸出曲線未必是單值函數。若控制器只把電壓映射成位置而不估計內部狀態，誤差便會隨路徑改變。NASA 的 SMA 教材明確指出溫度、應力、遲滯及非線性會增加控制難度。[2]

**工程含意。** 記錄加載與卸載曲線、溫度和循環次數；再決定用查表、內部狀態模型或閉迴路感測補償。

### 4. 材料數據必須連同邊界條件與尺度報告

**English.** Strain, force, energy density, bandwidth, and lifetime depend on geometry, preload, thermal path, electrode design, and test protocol. For DEA, Pelrine, Kornbluh, and Joseph’s 2000 model gives effective pressure `p = ε_r ε_0 E²`; the small-strain thickness response under free boundary conditions is `s_z = −p/Y`.[3] The simple formula assumes an idealized elastic response and does not predict breakdown or constrained-load performance.

**中文。** 應變、推力、能量密度、頻寬與壽命都受幾何、預載、散熱、電極設計及測試程序影響。對 DEA，Pelrine、Kornbluh 與 Joseph 的 2000 年模型給出有效壓力 `p = ε_r ε_0 E²`；自由邊界的小應變厚度響應為 `s_z = −p/Y`。[3] 此簡式採理想化彈性假設，不能預測擊穿或受限負載下的性能。

**數值核對。** `ε_r=4`、`E=50 MV/m` 時，`p ≈ 88.5 kPa`（採 `ε_0=8.854×10⁻¹² F/m`）。若 `Y=1.0 MPa`，簡化厚度應變約 `−0.0885`，即 `−8.85%`。

### 5. 系統整合往往決定可用性能

**English.** The actuator’s real behavior includes electrodes, thermal management, encapsulation, wiring, preload, mechanics, sensing, and control. A technically impressive material can fail at system level through overheating, electrical breakdown, creep, moisture loss, fatigue, or poor force transmission. The course’s comparison with conventional actuators should therefore use the actual task envelope, not a single peak metric.[1][2][3]

**中文。** 實際致動器還包括電極、散熱、封裝、導線、預載、機構、感測與控制。材料數據再亮眼，也可能因過熱、電擊穿、蠕變、失水、疲勞或傳力不良而在系統層面失效。因此與傳統致動器比較時，應看任務所需的完整工作範圍，而不是單一峰值指標。[1][2][3]

## 3DG｜三個有根據的設計分歧

### 分歧一：SMA 還是電活性聚合物作為軟夾爪主致動器？

**SMA 優先的理由。** 線材或彈簧封裝簡單，能在小體積內輸出可用拉力，也不需氣管。NASA 教材列出 NiTi 的相變、熱驅動與整合案例；同一教材也提醒遲滯、多變數依賴與熱管理是控制挑戰。[2]

**DEA 優先的理由。** DEA 的膜狀幾何適合分布式變形；Pelrine 等人 2000 年展示以順應電極驅動彈性體的設計路徑，並指出其性能比較涉及應變、壓力、效率、響應時間與可靠性。[3]

**裁決方法。** 若任務需要高夾持力、低電壓介面且容許較慢熱循環，先測 SMA。若需要大面積柔順變形且系統能安全提供高電壓，測 DEA。以相同抓取物、外形包絡、供能與循環測試比較峰值力、閉合時間、溫升、失效數與每次抓取能耗。

### 分歧二：先追求新材料，還是先解決工程整合？

**材料優先。** 新材料可改變可達工作溫度、場強、應變或循環耐久度；若本構限制是主瓶頸，機構最佳化不會消除它。

**整合優先。** NASA SMA 指南把功能變數、熱與機械變數、量測、致動架構及機構設計列為連續工程工作；這支持先量清現有材料的散熱、預載及控制瓶頸，再決定要不要換材。[2]

**裁決方法。** 建立誤差預算：分別量出材料本體、傳力機構、封裝、感測與控制對行程及響應時間的貢獻。只有材料本體支配失效時，才把材料探索列為首要路線。

### 分歧三：單材料多功能感測致動，還是分離感測器？

**共用元件。** 共用元件可減少零件及封裝體積，也可能利用 SMA 電阻或壓電電荷回讀狀態。

**分離元件。** 致動訊號可能污染感測訊號；材料溫度、載荷與老化又會改變校準。分離式感測器通常便於獨立校準及故障診斷。

**裁決方法。** 以位置估計誤差、漂移、訊號頻寬、線束數與故障可診斷性做 A/B 試驗。沒有在實際負載和溫度範圍通過校準的共用感測，不應視為閉迴路量測。

## 10Q｜由基礎到設計的深度問題

1. **基礎：** 智慧材料中的「耦合」具體指哪兩個物理量互相影響？請以壓電方程舉例。
2. **SMA：** 為什麼加熱與冷卻的相變溫度不相同？對單純比例控制造成甚麼後果？
3. **SMA：** 在定力條件下，如何由線材幾何、電阻與電流估算升溫時間？哪些熱損失尚未納入？
4. **壓電：** 已知自由行程、剛度與負載剛度，如何估算實際行程與阻擋力？
5. **DEA：** `p = ε_r ε_0 E²` 中場強加倍時壓力如何改變？厚度減半而電壓固定又如何改變？
6. **DEA：** 為何靜態電場方程不能單獨預測擊穿電壓、循環壽命及大變形？
7. **選型：** 哪些條件令壓電致動器勝過電磁馬達？請說明位移、頻寬、負載和傳動機構。
8. **多功能：** SMA 電阻可否作為位置感測器？列出至少兩個會令映射漂移的狀態變數。
9. **整合：** 對含水離子聚合物金屬複合材料（IPMC），水分管理、電化學漂移與阻擋力如何影響戶外部署？
10. **設計：** 對本 bootcamp 混合手臂的氣動軟夾爪，提出一個加入 SMA 或 DEA 的設計。寫出可證偽的性能指標與對照實驗。

## 5DD｜五個雙語深讀

### DD1｜壓電耦合：位移很小，但閉迴路頻寬可很高

**English.** In linear piezoelectricity, strain `S` couples to stress `T` and electric field `E`. A one-dimensional, stress-charge form is `S = s^E T + d E` and `D = d T + ε^T E`, where `s^E` is compliance at constant field, `d` is the piezoelectric coefficient, and `D` is electric displacement. The National Physical Laboratory defines `d_ij` as charge per applied stress or equivalently strain per applied voltage, while noting that displacement predictions depend on real operating conditions.[4] With an unloaded `d₃₃` stack, `ΔL ≈ d₃₃ V`; for `d₃₃ = 400 pm/V`, `V = 100 V`, and `L = 10 mm`, free extension is approximately `40 nm`. Under load, stiffness and boundary conditions reduce travel. Use manufacturer-specific coefficients and operating limits for hardware design.

**中文。** 線性壓電中，應變 `S` 同時受應力 `T` 與電場 `E` 影響。一維應力—電荷形式為 `S = s^E T + d E`、`D = d T + ε^T E`；`s^E` 是定電場柔量，`d` 是壓電係數，`D` 是電位移。英國國家物理實驗室將 `d_ij` 定義為單位應力產生的電荷，或等價地視為單位電壓產生的應變，並指出實際位移預測受工作條件影響。[4] 未載入的 `d₃₃` 疊堆可用 `ΔL ≈ d₃₃ V` 初估。若 `d₃₃ = 400 pm/V`、`V = 100 V`、`L = 10 mm`，自由伸長約 `40 nm`。負載、剛度與邊界條件會降低行程；實作必須使用該元件廠商數據與限制。

### DD2｜SMA 相變：相分率、應力與溫度共同決定位移

**English.** NiTi commonly uses a high-temperature austenite phase and a lower-temperature martensite phase. Heating and cooling have distinct start and finish temperatures (`A_s`, `A_f`, `M_s`, `M_f`), so the transformation path has thermal hysteresis. The NASA guide documents this phase sequence and the history of NiTi shape memory, including Buehler’s 1963 paper and later applications.[2] A compact actuator model can use a phase fraction `ξ ∈ [0,1]` and a mixture law `ε = ξ ε_A + (1−ξ) ε_M + ε_el`; a useful controller must estimate or measure both thermal state and phase-dependent response.

**中文。** NiTi 常以高溫奧氏體和較低溫馬氏體工作。加熱與冷卻各有起始和完成溫度（`A_s`、`A_f`、`M_s`、`M_f`），所以相變路徑具有熱遲滯。NASA 教材說明此相變序列及 NiTi 形狀記憶發展，並列出 Buehler 於 1963 年發表的論文及其後續應用。[2] 簡化致動器模型可設相分率 `ξ ∈ [0,1]`，並用混合律 `ε = ξ ε_A + (1−ξ) ε_M + ε_el`；控制器必須估計或量測熱狀態及相分率相關響應。

### DD3｜DEA：電場轉成膜內 Maxwell 壓力

**English.** A DEA places a compliant electrode on each side of a dielectric elastomer. Applied voltage creates electric field through the film; the effective pressure compresses thickness and expands area. Pelrine, Kornbluh, and Joseph (2000) give `p = ε_r ε_0 E²` and the small-strain relation `s_z = −p/Y` for free boundary conditions.[3] Example: with `ε_r=4`, `E=50 MV/m`, and `Y=1 MPa`, the ideal estimate is `p≈88.5 kPa`, `s_z≈−0.0885`. This is a scale estimate, not a safe operating point: defects, edge fields, prestretch, load constraint, and dielectric breakdown change behavior.

**中文。** DEA 在介電彈性膜兩側配置柔順電極。加電後，膜內形成電場；有效壓力壓薄膜厚並令面積擴張。Pelrine、Kornbluh 與 Joseph（2000）提出 `p = ε_r ε_0 E²`，並在自由邊界小應變假設下給出 `s_z = −p/Y`。[3] 例：`ε_r=4`、`E=50 MV/m`、`Y=1 MPa`，理想估算為 `p≈88.5 kPa`、`s_z≈−0.0885`。此值只作尺度估算，不是安全工作點；缺陷、邊緣電場、預拉伸、負載約束及介電擊穿都會改變結果。

### DD4｜力—行程匹配：材料的自由行程不是負載行程

**English.** A first-order actuator stiffness model is `F = k_a(x_0−x)`. A linear load spring gives `F = k_L x`; solving both equations yields `x = k_a x_0/(k_a+k_L)`. For `k_a=8 N/mm`, `x_0=2 mm`, and `k_L=8 N/mm`, the load receives `x=1 mm` and `F=8 N`. This construction applies to small-signal local behavior; SMA and DEA need nonlinear, temperature- or field-dependent characterization for a full design.

**中文。** 一階致動器剛度模型為 `F = k_a(x_0−x)`。線性彈簧負載為 `F = k_L x`；聯立可得 `x = k_a x_0/(k_a+k_L)`。若 `k_a=8 N/mm`、`x_0=2 mm`、`k_L=8 N/mm`，負載位移為 `1 mm`，負載力為 `8 N`。這只描述局部小訊號行為；完整設計需對 SMA 與 DEA 作非線性、溫度或電場依賴的量測。

### DD5｜感測與致動共用：節省元件，但必須處理狀態混淆

**English.** A piezoelectric element can generate charge under mechanical loading and deform under an applied field. An SMA wire’s resistance can also change with temperature, phase, and strain. These dual effects enable compact self-sensing, but a single measured electrical signal may not uniquely identify displacement when temperature, stress, and phase fraction vary together. A practical self-sensing study should compare inferred position with an independent encoder across heating/cooling cycles, loads, and ageing; report bias, repeatability, bandwidth, and recalibration frequency.

**中文。** 壓電元件受力時可產生電荷，施加電場時也會變形。SMA 線的電阻亦會隨溫度、相態與應變改變。這些雙向效應可實現緊湊的自感測，但當溫度、應力和相分率同時變動時，單一電訊號未必能唯一對應位移。實用驗證應在加熱／冷卻循環、不同負載及老化後，以獨立編碼器對照估測位置，並報告偏差、重複性、頻寬與重新校準頻率。

## 10SL｜十個解題與可執行 Python 練習

每段程式均可獨立以 `python3` 執行。所用數值是教學算例，不是特定元件規格。

### SL1｜壓電自由位移

**題目。** `d₃₃=400 pm/V`、驅動電壓 `100 V`、堆疊長度 `10 mm`，估算自由位移。

**解答。** `ΔL=d₃₃V=40 nm=0.040 μm`。此係數的定義及由 `d₃₃` 預測實際位移的限制見 NPL 量測指南。[4] 線性公式忽略遲滯、負載與電壓限制。

```python
d33 = 400e-12      # m/V
voltage = 100.0    # V
length = 10e-3     # m
strain = d33 * voltage / length
extension = strain * length
print(f"strain={strain:.6f}, extension={extension*1e6:.3f} um")
```

### SL2｜DEA 有效壓力

**題目。** `ε_r=4`、`E=50 MV/m`，估算有效 Maxwell 壓力。

**解答。** `p=ε_r ε_0 E²≈88.5 kPa`。此公式採 Pelrine 等人提出的有效壓力模型。[3]

```python
epsilon0 = 8.8541878128e-12  # F/m
epsilon_r = 4.0
field = 50e6                 # V/m
pressure = epsilon_r * epsilon0 * field**2
print(f"effective pressure={pressure/1e3:.1f} kPa")
```

### SL3｜DEA 小應變厚度變化

**題目。** 承接 SL2，假設彈性模數 `Y=1 MPa`、膜厚 `z=100 μm`，估算厚度應變與變化。

**解答。** `s_z=−p/Y≈−0.0885`，`Δz≈−8.85 μm`。不可把理想小應變值當作高場安全設計。

```python
pressure = 4.0 * 8.8541878128e-12 * (50e6)**2
young_modulus = 1.0e6  # Pa
thickness = 100e-6     # m
strain_z = -pressure / young_modulus
delta_z = strain_z * thickness
print(f"strain_z={strain_z:.4f}, delta_z={delta_z*1e6:.2f} um")
```

### SL4｜致動器與線性負載剛度匹配

**題目。** `x₀=2 mm`、`k_a=k_L=8 N/mm`，求平衡位移和力。

**解答。** `x=k_a x₀/(k_a+k_L)=1 mm`，`F=k_L x=8 N`。

```python
x0 = 2.0       # mm
ka = 8.0       # N/mm
k_load = 8.0   # N/mm
x = ka * x0 / (ka + k_load)
force = k_load * x
print(f"loaded travel={x:.2f} mm, force={force:.1f} N")
```

### SL5｜SMA 線的焦耳加熱功率與理想能量

**題目。** 電阻 `R=4 Ω`、電流 `I=0.5 A`、通電 `3 s`。求功率與輸入電能。

**解答。** `P=I²R=1 W`，`Q_in=Pt=3 J`。這不是溫升預測，因為未計熱容、相變潛熱和對流散熱。

```python
current = 0.5  # A
resistance = 4.0  # ohm
duration = 3.0  # s
power = current**2 * resistance
energy = power * duration
print(f"power={power:.2f} W, electrical energy={energy:.2f} J")
```

### SL6｜SMA 集總熱模型的一步積分

**題目。** 假設 `m=0.20 g`、`c_p=450 J/(kg K)`、`I=0.5 A`、`R=4 Ω`，忽略散熱和相變，估算 `1 s` 溫升。

**解答。** `ΔT=I²R Δt/(m c_p)≈11.1 K`。實際相變時需加入潛熱與熱損失。

```python
mass = 0.20e-3       # kg
cp = 450.0           # J/(kg K)
current = 0.5        # A
resistance = 4.0     # ohm
dt = 1.0             # s
delta_T = current**2 * resistance * dt / (mass * cp)
print(f"ideal temperature rise={delta_T:.2f} K")
```

### SL7｜SMA 冷卻的一階時間常數

**題目。** 若環境 `T∞=25°C`、初始 `T₀=80°C`、熱時間常數 `τ=12 s`，用一階模型求 `t=12 s` 溫度。

**解答。** `T=T∞+(T₀−T∞)e^(−t/τ)≈45.2°C`。此模型不含相變潛熱或負載造成的熱差異。

```python
import math
ambient = 25.0  # deg C
initial = 80.0  # deg C
tau = 12.0      # s
time = 12.0     # s
temperature = ambient + (initial - ambient) * math.exp(-time / tau)
print(f"temperature after one time constant={temperature:.1f} deg C")
```

### SL8｜週期功率與能量預算

**題目。** 一次抓取消耗 `3 J`，每分鐘作 `10` 次，平均功率多少？

**解答。** `P_avg=3×10/60=0.5 W`。瞬時峰值功率仍需另行估算。

```python
energy_per_cycle = 3.0  # J
cycles_per_minute = 10
average_power = energy_per_cycle * cycles_per_minute / 60.0
print(f"average power={average_power:.2f} W")
```

### SL9｜材料選擇的加權評分

**題目。** 依任務給定權重：力 0.4、行程 0.3、頻寬 0.2、整合簡易度 0.1。對候選方案逐欄以 0–5 分評分，計算加權分。

**解答。** 範例分數只示範決策方法，不能代替實測或安全審查。

```python
weights = {"force": 0.4, "stroke": 0.3, "bandwidth": 0.2, "integration": 0.1}
candidates = {
    "SMA": {"force": 5, "stroke": 3, "bandwidth": 1, "integration": 4},
    "piezo": {"force": 3, "stroke": 1, "bandwidth": 5, "integration": 3},
    "DEA": {"force": 2, "stroke": 5, "bandwidth": 3, "integration": 2},
}
for name, scores in candidates.items():
    total = sum(weights[key] * scores[key] for key in weights)
    print(f"{name}: {total:.2f}/5")
```

### SL10｜以閉迴路比例控制追蹤位移

**題目。** 對時間常數 `τ=0.2 s` 的一階位置系統，以比例控制 `u=K_p(r−x)`、`K_p=4 s⁻¹` 追蹤 `r=1 mm`。以 `dt=1 ms` 模擬一秒。

**解答。** Euler 積分的簡化模型為 `dx/dt=(u−x)/τ`。加入致動飽和、遲滯和感測噪聲後才接近真實裝置。

```python
tau = 0.2
kp = 4.0
reference = 1.0  # mm
dt = 0.001
x = 0.0
for _ in range(int(1.0 / dt)):
    control = kp * (reference - x)
    dx = (control - x) / tau
    x += dt * dx
print(f"position after 1 s={x:.3f} mm")
```

## 5MR｜五張本課專屬 Mermaid 圖

### MR1｜智慧材料能量與訊號鏈

```mermaid
flowchart LR
    IN[電／熱／磁／化學輸入] --> MAT[活性材料狀態]
    MAT --> STR[應變與輸出力]
    STR --> MECH[機構與傳力]
    MECH --> LOAD[負載／軟夾爪]
    LOAD --> SENSE[位置／力／溫度量測]
    SENSE --> CTRL[狀態估計與控制器]
    CTRL --> IN
    MAT --> LOSS[熱損失／遲滯／老化]
```

### MR2｜SMA 加熱—冷卻相變狀態

```mermaid
stateDiagram-v2
    [*] --> Martensite
    Martensite --> Heating: I²R 加熱
    Heating --> Austenite: T reaches Af
    Austenite --> Cooling: 切斷電流／散熱
    Cooling --> Martensite: T below Mf
    Austenite --> Martensite: 外載卸載與冷卻路徑
```

### MR3｜DEA 電場到面內伸展的因果鏈

```mermaid
flowchart TD
    V[施加電壓 V] --> E[電場 E = V/z]
    E --> P[有效壓力 p = εr ε0 E²]
    P --> Z[膜厚方向壓縮]
    Z --> A[面內面積擴張]
    A --> PRE[預拉伸與邊界條件]
    PRE --> OUT[輸出位移與負載力]
    E --> BD[缺陷／高場導致擊穿風險]
```

### MR4｜材料—負載靜態匹配

```mermaid
flowchart LR
    X0[自由行程 x0] --> ACT[致動器剛度 ka]
    ACT --> EQ[平衡：ka x0 = ka x + kL x]
    LOAD[負載剛度 kL] --> EQ
    EQ --> X["實際行程 x = ka*x0/(ka+kL)"]
    X --> F[負載力 F = kL x]
```

### MR5｜混合氣動夾爪的選型與驗證流程

```mermaid
flowchart TD
    TASK[定義物件、行程、夾力、週期] --> BASE[量測氣動基準]
    BASE --> REQ[設定同一包絡與供能限制]
    REQ --> SMA{SMA：熱循環可接受？}
    SMA -->|是| TES[SMA 原型與溫升／力測試]
    SMA -->|否| DEA{DEA 高壓供電與封裝可行？}
    DEA -->|是| TED[DEA 原型與場強／位移測試]
    DEA -->|否| PNE[保留氣動或混合方案]
    TES --> COMP[比較抓取成功率、時間、能耗、壽命]
    TED --> COMP
    PNE --> COMP
    COMP --> DEC[按應用權重作決策]
```

## 交付物｜混合軟夾爪小專題

**任務。** 為現有氣動軟夾爪提出 SMA 輔助閉合、DEA 膜片輔助包覆，或保留純氣動的設計。用一個固定、可重複的物件作測試，另選不同表面材質的物件檢查泛化性。

**提交內容。** 一頁系統方塊圖；含電、熱與力路徑的裝配草圖；選型矩陣及所有權重；一段可執行的模型程式；實驗記錄表；以及對照氣動基準的結論。

**最低量測。** 每種方案至少記錄自由行程、帶載行程、峰值夾持力、閉合時間、一次循環電／氣能耗、表面溫度、成功抓取率及測試循環數。報告幾何尺寸、負載、環境溫度、控制輸入與感測器位置。

**判定規則。** 事先訂出任務門檻，例如至少 `8 N` 夾力、`2 s` 內閉合、抓取成功率至少 `95%`、表面低於所選物件的容許溫度。門檻屬本專題假設，需依真實使用情境調整。任何高壓方案須使用合適隔離、限流、放電及防護設備；未經風險評估不得接觸帶電電極。

## 參考資料

[1]: https://www.cuhk.edu.cn/en/course/19968 "CUHK-Shenzhen Smart Material and Structures course description"
[2]: https://ntrs.nasa.gov/api/citations/20205009686/downloads/Shape-Memory-Alloys_Book_Final.pdf "Othmane Benafan, Shape Memory Alloys – Not Your Ordinary Metal, NASA Glenn Research Center, 2020"
[3]: https://www.sciencedirect.com/science/article/pii/S0928493100001284 "Ronald E. Pelrine, Roy D. Kornbluh, and Jose P. Joseph, High-field deformation of elastomeric dielectrics for actuators, 2000"
[4]: https://eprintspublications.npl.co.uk/2768/1/mgpg44.pdf "Mark Stewart, Will Battrick, and Markys Cain, Measuring Piezoelectric d33 Coefficients Using the Direct Method, NPL Measurement Good Practice Guide No. 44, 2001"
