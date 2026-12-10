# MAEG4030 Heat Transfer

**Phase 2 | Priority: ★★★ | 課程指南 Course guide**

熱管理決定馬達、驅動器、電路板與軟體致動器能否在額定工作週期內運作。本指南把能量守恆、熱阻、擴散、對流與輻射連成可計算的設計流程。CUHK MAEG4030 官方課程描述涵蓋三種熱傳機制與速率方程、熱擴散方程、邊界及初始條件、穩態與暫態導熱、數值方法、邊界層、內外部強制對流、自然對流及熱輻射。[1]

## 課程目標與使用次序 | Outcomes and route

完成本指南後，讀者應能：

1. 以能量守恆建立熱源、儲熱與熱流的平衡式；使用 Fourier 定律、Newton 冷卻定律及 Stefan–Boltzmann 定律選擇熱傳模型。[2] [3]
2. 把平板、圓柱、接觸界面、對流膜及輻射表面化成適用的熱阻，估算熱點溫度。
3. 以 Biot 數判斷物體內部溫度梯度是否重要，以 Fourier 數判讀熱擴散的時間尺度。
4. 建立一階集總暫態模型，並辨識其假設何時失效。
5. 由 Reynolds、Nusselt、Prandtl 或 Rayleigh 數理解對流相關式的適用區域；知道何時需要試驗或 CFD，而不是只套一個 h 值。
6. 把計算轉化為機電系統的熱設計：明確列出損耗、工作週期、環境、熱路徑、溫度限制與驗證方法。

建議次序是先完成 5MM，接著讀 5DD，再以 10SL 手算和執行模型。10Q 可作口試或複習題；3DG 用於設計審查；5MR 展示由物理現象到工程決策的路徑。MIT OCW 的本科熱傳課程亦按導熱、暫態、對流、相變與輻射組織相關讀物。其教材由 John H. Lienhard IV 與 John H. Lienhard V 編寫，2008 年版列為課程用書。[2]

## 5MM | 五個核心心智模型

### MM1 — 熱傳是能量守恆，不是公式選擇題

對控制體，採用「流入為正」的符號慣例：

\[
\frac{dU}{dt}=\dot Q_{in}-\dot Q_{out}+\dot W_{in}+\sum \dot m h_{in}-\sum \dot m h_{out}.
\]

固定固體、無質量流且無軸功時，式子化為儲能率等於淨熱流入。穩態且只有一條熱路時，熱源功率最終等於排出的熱功率。例：驅動器損耗 12 W、環境 25 °C、總熱阻 3.0 K/W，預測穩態溫升 36 K，故節點溫度為 61 °C。這是模型預測，不是量測保證；功率、接觸熱阻及對流條件須驗證。

### MM2 — 熱阻網路是線性化的溫差—熱流關係

穩態一維平板導熱：\(R_{cond}=L/(kA)\)；表面對流：\(R_{conv}=1/(hA)\)；兩灰體表面面對大等溫環境時可用線性化輻射係數 \(h_r=\epsilon\sigma(T_s+T_{sur})(T_s^2+T_{sur}^2)\)，再令 \(R_{rad}=1/(h_rA)\)。串聯熱阻相加，平行支路的熱流相加。例：鋁板厚 2 mm、面積 0.01 m²、\(k=200\) W/(m·K)，其導熱熱阻是 0.001 K/W；若外部對流 \(h=10\) W/(m²·K)，同面積對流熱阻是 10 K/W，瓶頸在外側而非鋁板。參考值為示例材料性質，設計時須按合金、溫度與幾何查資料。[3]

### MM3 — Bi 與 Fo 分別問「內部梯度」及「擴散走多遠」

\[
Bi=\frac{hL_c}{k_s},\qquad Fo=\frac{\alpha t}{L_c^2},\qquad \alpha=\frac{k_s}{\rho c_p}.
\]

Bi 比較固體內導熱阻與表面對流阻；在典型集中容量分析中，\(Bi<0.1\) 常作為溫度近似均勻的篩選條件，但特徵長度應取體積/表面積，邊界條件也要符合模型。Fo 比較經過時間與熱擴散時間尺度。取鋁塊 \(L_c=0.01\) m、\(k_s=200\) W/(m·K)、\(h=20\) W/(m²·K)，則 \(Bi=0.001\)。若 \(\alpha=8.0\times10^{-5}\) m²/s、\(t=1\) s，則 \(Fo=0.8\)。前者支持小內部溫差近似，後者表示一秒內擴散尺度已可與 1 cm 尺度相比。[3]

### MM4 — 對流係數 h 是邊界層結果，不是材料常數

Newton 冷卻式 \(q''=h(T_s-T_\infty)\) 把流體流動、幾何、方向、物性及流態濃縮成 h。相似性相關式常寫成 \(Nu_L=hL/k_f=f(Re_L,Pr)\)，自由對流常另依賴 \(Ra_L\)。同一個散熱器在靜止空氣與風扇氣流中，h 不同；故必須記錄風速、姿態、入口溫度及遮蔽條件。官方課程範圍包含邊界層、內外部強制對流與自由對流。[1]

### MM5 — 溫度響應取決於熱容、熱阻與任務週期

單一集總節點滿足 \(C_{th}dT/dt=P-(T-T_\infty)/R_{th}\)，其中 \(C_{th}=mc_p\)，時間常數 \(\tau=R_{th}C_{th}\)。若功率階躍為常數，\(T(t)-T_\infty=PR_{th}[1-e^{-t/\tau}]\)。例如 \(P=8\) W、\(R_{th}=4\) K/W、\(C_{th}=15\) J/K，則 \(\tau=60\) s，穩態溫升 32 K；運行 60 s 時升溫達穩態值的 63.2%。週期負載要追蹤週期最高溫，不可只用平均功率掩蓋脈衝熱點。

## 3DG | 三個設計分歧與裁決條件

### DG1 — 經驗相關式，還是 CFD？

一方主張先用經驗相關式：成本低、可解釋，且在幾何與流態的適用範圍內，足以完成初估。另一方在強回流、狹縫、風扇交互作用或局部熱點明顯時主張 CFD。分歧不應以「精細程度」決勝：先核對相關式的幾何、Re 範圍與邊界條件；CFD 則須做網格與能量平衡檢查，並以風道/熱電偶測試校準。課程將對流邊界層與數值方法列為範圍，兩種工具服務不同的問題尺度。[1] [2]

### DG2 — 集總節點，還是分佈式暫態導熱？

若 Bi 小且材料/邊界足以採單一溫度，集總模型的透明度與快速掃描優勢大。若 Bi 不小、熱源集中、接觸面造成梯度或薄軟材料快速循環，單節點會漏掉內部熱點；應解熱擴散方程或建多節點 RC 網路。裁決方式是先估 Bi 和特徵時間，再用感測器位置及多點溫度量測檢查假設。MIT 教材以 Bi 描述固體內部導熱與表面對流相對重要性。[3]

### DG3 — 輻射可忽略，還是納入模型？

在接近室溫、低發射率、小視角的電子裝置中，對流和固體導熱常主導；但「低於某個固定溫度便忽略輻射」不是普遍準則。淨輻射通量依 \(T_s^4-T_{sur}^4\)、發射率及視角因子而變；真空、熱表面、高發射率塗層或精密測溫時可能重要。裁決方法是先算上下界：比較 \(q''_{rad}=\epsilon\sigma(T_s^4-T_{sur}^4)\) 與對流熱流，再決定保留或簡化。

## 10Q | 由基本理解至設計判斷

1. 以控制體寫出馬達外殼升溫時的能量平衡。哪些功率項是輸入，哪些是儲能或輸出？
2. Fourier 定律中的負號代表什麼？\(k\) 與熱擴散率 \(\alpha\) 的物理意義有何不同？
3. 同一總熱阻 2 K/W 下，10 W 損耗會造成多少節點溫升？若環境升高 8 K，節點絕對溫度如何改變？
4. 為何低 Bi 支持集總容量模型？請說明其特徵長度和忽略的溫度梯度。
5. 解釋 Fo=0.05 與 Fo=2 對一塊厚板在觀察時刻的熱擴散狀態有何提示。
6. 風速加倍是否必然令 h 加倍？需知道哪些流態及幾何資訊才能回答？
7. PCB 平均溫度安全，為何晶片接面仍可能過熱？請畫出結到殼、介面材料、散熱器與環境的熱路徑。
8. 軟致動器反覆充放氣時，熱源、熱容量與散熱邊界各在哪裡？如何選擇取樣頻率以捕捉峰值？
9. 如何用溫度量測辨識接觸熱阻增大，並排除風量降低造成的相似現象？
10. 何種證據會讓你從被動散熱改用風扇或液冷？請提出限制溫度、任務週期、重量、噪音與失效模式的比較準則。

## 5DD | 五個雙語深讀

### DD1 — Fourier 定律與熱擴散方程 | Fourier law and diffusion equation

**English.** For an isotropic solid, Fourier’s law is \(\mathbf q''=-k\nabla T\). The minus sign makes heat flow down the temperature gradient. Combining this constitutive law with local energy conservation gives \(\rho c_p\partial T/\partial t=\nabla\cdot(k\nabla T)+\dot q'''\) when properties are constant in time and bulk motion is absent. The equation needs initial temperature and boundary conditions; a numerical solution is only as meaningful as those inputs. CUHK lists the heat diffusion equation, boundary and initial conditions, and numerical methods in MAEG4030.[1] MIT OCW presents the one-dimensional Fourier law, attributes its bar-conduction generalization to Joseph Fourier (1807), and tabulates room-temperature conductivities as illustrative data.[3]

**中文。** 各向同性固體的傅立葉定律為 \(\mathbf q''=-k\nabla T\)，負號表示熱流沿溫度下降方向。把本構關係代入局部能量守恆，在物體不移動且性質固定時得到 \(\rho c_p\partial T/\partial t=\nabla\cdot(k\nabla T)+\dot q'''\)。解題還需初始溫度及邊界條件；數值解不能補救錯誤的輸入。CUHK 將擴散方程、初始/邊界條件及數值方法列入 MAEG4030。[1] MIT OCW 說明一維傅立葉定律，將其桿件導熱推廣歸於 Joseph Fourier（1807），並提供室溫導熱係數作示例資料。[3]

### DD2 — Biot 數不是任意的「小就安全」標籤 | Biot number is a model test

**English.** For a lumped solid, compare internal conduction resistance with external convection resistance using \(Bi=hL_c/k_s\), where \(L_c=V/A_s\) for the conventional lumped-capacitance criterion. A small value indicates small internal gradients relative to the surface-to-fluid temperature drop. The familiar 0.1 threshold is a screening rule, not a universal error bound; geometry, time, contact resistance, internal generation, and the required accuracy matter. Do not mix the characteristic length used in a particular chart with the lumped criterion without checking its definition. MIT’s notes explain that Bi distinguishes regimes where the solid’s internal temperature variation is small or large.[3]

**中文。** 集總模型以 \(Bi=hL_c/k_s\) 比較固體內導熱與外部對流，傳統集總容量判準取 \(L_c=V/A_s\)。Bi 小代表內部溫差相對於表面至流體的溫差小。常見的 0.1 是篩選門檻，不是適用所有幾何與精度需求的誤差保證；內部熱源、接觸熱阻與觀察時間亦會影響結果。查圖表時要確認它採用的特徵長度。MIT 講義以 Bi 說明固體內部溫度變化相對大小。[3]

### DD3 — 對流係數來自流場 | Convection coefficient comes from the flow

**English.** Newton’s cooling relation defines an area-averaged or local heat-transfer coefficient through \(q''=h(T_s-T_\infty)\). It does not state that h is a fluid property. For forced convection, dimensionless correlations often take \(Nu_L=f(Re_L,Pr)\); geometry, boundary condition, and transition/turbulence regime select the correlation. Internal duct flow also requires a hydraulic diameter and a decision about developing or fully developed flow. MAEG4030 explicitly includes boundary-layer equations, internal/external forced convection, and free convection.[1]

**中文。** Newton 冷卻式 \(q''=h(T_s-T_\infty)\) 以局部或面積平均係數描述表面熱流；它不表示 h 是流體的固定物性。強制對流相關式常寫作 \(Nu_L=f(Re_L,Pr)\)，幾何、邊界條件及轉捩/紊流狀態決定可用形式。管道還須定義水力直徑，並判斷流動是否發展完成。MAEG4030 明列邊界層、內外部強制對流及自由對流。[1]

### DD4 — 輻射的非線性及線性化 | Nonlinear radiation and linearization

**English.** A diffuse-gray surface exchanging radiation with a large isothermal enclosure has \(q''_{rad}=\epsilon\sigma(T_s^4-T_{sur}^4)\), with absolute temperatures in kelvin. Factoring the fourth-power difference produces an effective coefficient \(h_r=\epsilon\sigma(T_s+T_{sur})(T_s^2+T_{sur}^2)\). This permits a local resistance-network approximation, but h_r changes with temperatures and emissivity. For several surfaces, view factors and surface-to-surface exchange can matter; a single surrounding temperature is then inadequate. CUHK includes thermal radiation, while MIT OCW teaches black-body, view-factor and gray-body network topics.[1] [2]

**中文。** 灰體漫射表面對大型等溫圍壁的淨輻射為 \(q''_{rad}=\epsilon\sigma(T_s^4-T_{sur}^4)\)，溫度必須用 K。把四次方差因式分解，可定義等效係數 \(h_r=\epsilon\sigma(T_s+T_{sur})(T_s^2+T_{sur}^2)\)，用於局部熱阻估算；但 h_r 會隨溫度及發射率改變。多表面腔體還需視角因子，單一環境溫度未必充分。CUHK 課程涵蓋熱輻射；MIT OCW 涵蓋黑體、視角因子及灰體網路。[1] [2]

### DD5 — 簡化模型必須帶著可驗證假設 | A useful model carries testable assumptions

**English.** A thermal model should state its control volume, loss map, material properties, contact interfaces, convection boundary, radiation treatment, and duty cycle. A motor-driver estimate can start with \(T_j=T_\infty+P_{loss}R_{j-a}\), but this collapses a multi-layer path into one resistance. Improve it by separating junction-to-case, interface, sink, and sink-to-air resistances, then measure at defined locations. Compare the predicted transient and steady-state temperatures against sensor data over the actual operating cycle. The correct level of detail is the simplest model that predicts the design quantity within the required tolerance.

**中文。** 熱模型應交代控制體、損耗分布、材料性質、接觸面、對流邊界、輻射處理及任務週期。驅動器初估可用 \(T_j=T_\infty+P_{loss}R_{j-a}\)，但這把多層熱路合成單一熱阻。之後分拆晶粒至封裝、介面材料、散熱器及散熱器至空氣的熱阻，並指定量測點。以實際工作週期的暫態及穩態溫度驗證模型。合適的複雜度，是能在需求精度內預測設計量的最簡模型。

## 10SL | 十題 worked solutions 與可執行 Python

每題的程式皆為獨立 Python 3 片段，只使用標準函式庫。輸入值是明確的教學案例，不代表所有設備的通用規格。

### SL1 — 平板導熱

**題目 / Problem.** 一維平板厚 0.02 m、面積 0.10 m²、\(k=15\) W/(m·K)，兩面溫差 30 K。求熱流率。/ Find the heat rate.

**解 / Solution.** \(\dot Q=kA\Delta T/L=15(0.10)(30)/0.02=2250\) W。

```python
k, area, delta_t, thickness = 15.0, 0.10, 30.0, 0.02
q = k * area * delta_t / thickness
print(f"heat rate = {q:.0f} W")
```

### SL2 — 串聯熱阻與節點溫度

**題目 / Problem.** 5 W 經過兩層 1.2 與 2.8 K/W 熱阻至 25 °C 環境。求節點溫度。/ Find node temperature.

**解 / Solution.** \(R=4.0\) K/W，\(T=25+5(4)=45\) °C。

```python
power, resistances, ambient = 5.0, [1.2, 2.8], 25.0
node_temp = ambient + power * sum(resistances)
print(f"node temperature = {node_temp:.1f} C")
```

### SL3 — 集總暫態升溫

**題目 / Problem.** \(P=6\) W、\(R=3\) K/W、\(C=20\) J/K、環境 22 °C。求 30 s 後溫度。/ Find temperature after 30 s.

**解 / Solution.** \(\tau=RC=60\) s，\(\Delta T=PR(1-e^{-30/60})=7.08\) K，故 \(T=29.08\) °C。

```python
import math
power, rth, cth, ambient, time = 6.0, 3.0, 20.0, 22.0, 30.0
tau = rth * cth
temp = ambient + power * rth * (1.0 - math.exp(-time / tau))
print(f"tau = {tau:.1f} s; T = {temp:.2f} C")
```

### SL4 — Biot 數篩選

**題目 / Problem.** 板的 \(h=25\) W/(m²·K)、\(L_c=0.004\) m、\(k_s=0.8\) W/(m·K)。算 Bi 並判斷是否通過 Bi<0.1 篩選。/ Calculate Bi.

**解 / Solution.** \(Bi=25(0.004)/0.8=0.125\)，不通過此篩選，應考慮內部梯度。

```python
h, lc, ks = 25.0, 0.004, 0.8
bi = h * lc / ks
print(f"Bi = {bi:.3f}; lumped screening = {'pass' if bi < 0.1 else 'fail'}")
```

### SL5 — Fourier 數

**題目 / Problem.** \(\alpha=1.2\times10^{-5}\) m²/s、\(t=40\) s、\(L=0.03\) m。求 Fo。/ Calculate Fo.

**解 / Solution.** \(Fo=\alpha t/L^2=0.533\)。

```python
alpha, time, length = 1.2e-5, 40.0, 0.03
fo = alpha * time / length**2
print(f"Fo = {fo:.3f}")
```

### SL6 — 圓柱導熱熱阻

**題目 / Problem.** 圓柱壁內外半徑 0.01、0.02 m，長 0.10 m，\(k=16\) W/(m·K)，徑向溫差 40 K。求熱流率。/ Find radial heat rate.

**解 / Solution.** \(R=\ln(r_o/r_i)/(2\pi kL)=0.06895\) K/W，\(\dot Q=40/R=580\) W。

```python
import math
ri, ro, length, k, delta_t = 0.01, 0.02, 0.10, 16.0, 40.0
rth = math.log(ro / ri) / (2.0 * math.pi * k * length)
print(f"R = {rth:.5f} K/W; Q = {delta_t / rth:.0f} W")
```

### SL7 — 對流與 Nusselt 數

**題目 / Problem.** 平板長 0.20 m，\(h=35\) W/(m²·K)、流體 \(k_f=0.028\) W/(m·K)。求 Nu。/ Find Nusselt number.

**解 / Solution.** \(Nu_L=hL/k_f=250\)。此處只計算無因次數，並未宣稱 h 適用於任意風速或幾何。

```python
h, length, kfluid = 35.0, 0.20, 0.028
nu = h * length / kfluid
print(f"Nu_L = {nu:.1f}")
```

### SL8 — 灰體對大圍壁輻射

**題目 / Problem.** \(\epsilon=0.8\)、表面 350 K、圍壁 300 K、面積 0.02 m²。用 \(\sigma=5.670374419\times10^{-8}\) W/(m²·K⁴) 求淨輻射功率。/ Find net radiation.

**解 / Solution.** \(\dot Q=\epsilon\sigma A(T_s^4-T_{sur}^4)=6.27\) W。

```python
sigma, emissivity, area = 5.670374419e-8, 0.8, 0.02
ts, tsur = 350.0, 300.0
qrad = emissivity * sigma * area * (ts**4 - tsur**4)
print(f"net radiation = {qrad:.2f} W")
```

### SL9 — 週期占空比平均損耗

**題目 / Problem.** 致動器運轉 8 W 共 15 s，接著停機 25 s。求週期平均功率。/ Find cycle-average power.

**解 / Solution.** 占空比 \(D=15/(15+25)=0.375\)，平均功率 \(\bar P=8D=3.0\) W。峰值溫度仍須用暫態模型求出。

```python
on_power, on_time, off_time = 8.0, 15.0, 25.0
duty = on_time / (on_time + off_time)
print(f"duty = {duty:.3f}; average power = {on_power * duty:.2f} W")
```

### SL10 — 熱擴散率與材料參數

**題目 / Problem.** 固體 \(k=45\) W/(m·K)、\(\rho=7800\) kg/m³、\(c_p=470\) J/(kg·K)。求 \(\alpha\)。/ Find thermal diffusivity.

**解 / Solution.** \(\alpha=k/(\rho c_p)=1.226\times10^{-5}\) m²/s。

```python
k, rho, cp = 45.0, 7800.0, 470.0
alpha = k / (rho * cp)
print(f"thermal diffusivity = {alpha:.3e} m^2/s")
```

## 5MR | 五張本課專屬 Mermaid 圖

### MR1 — 三種熱傳模式與速率式

```mermaid
flowchart LR
  H[熱源 Heat source] --> S[固體內部 Solid]
  S -->|導熱 Conduction: q'' = -k grad T| I[界面 Surface]
  I -->|對流 Convection: q'' = h Ts-Tinf| F[流體 Fluid]
  I -->|輻射 Radiation: epsilon sigma Ts^4-Tsur^4| E[周圍表面 Surroundings]
```

### MR2 — 馬達至環境的熱阻網路

```mermaid
flowchart LR
  P[馬達損耗 P_loss] --> J[繞組熱點 T_w]
  J -->|R_winding-case| C[外殼 T_case]
  C -->|R_contact| S[散熱片 T_sink]
  S -->|R_conv| A[環境 T_inf]
  S -->|R_rad| R[周圍表面 T_sur]
```

### MR3 — 集總模型有效性檢查

```mermaid
flowchart TD
  A[定義幾何與材料] --> B[算 Lc = V/As]
  B --> C[算 Bi = h Lc / ks]
  C --> D{Bi < 0.1?}
  D -->|是| E[可先試集總容量模型]
  D -->|否| F[建分佈式或多節點模型]
  E --> G[以暫態量測驗證]
  F --> G
```

### MR4 — 熱設計計算與驗證循環

```mermaid
flowchart TD
  A[量測電損與任務週期] --> B[畫熱源與散熱路徑]
  B --> C[估熱阻與熱容量]
  C --> D[求穩態與暫態峰值]
  D --> E{低於元件限制?}
  E -->|是 Yes| F[在代表工況測試]
  E -->|否 No| G[減損耗或改善散熱]
  G --> C
  F --> H[記錄感測位置與環境]
```

### MR5 — 驅動器的跨尺度能量流程

```mermaid
sequenceDiagram
  participant PWM as PWM功率級
  participant Chip as 半導體接面
  participant PCB as PCB銅箔
  participant Sink as 散熱器
  participant Air as 空氣與圍壁
  PWM->>Chip: 導通與切換損耗
  Chip->>PCB: 封裝導熱
  PCB->>Sink: 板材與介面熱流
  Sink->>Air: 強制或自然對流
  Sink->>Air: 表面熱輻射
  Air-->>Chip: 環境升溫改變熱端溫差
```

## 專題練習 | Mechatronics design exercise

以本週末 bootcamp 的馬達驅動器或軟致動器為對象，提交一頁熱設計紀錄。標出損耗來源與功率，畫出從熱源到環境的熱路徑，列出每個接觸面與散熱邊界。先用串並聯熱阻求穩態熱點，再用至少一個熱容量節點計算任務週期內的峰值。列明材料性質、環境溫度、工作/停機時間、風扇狀態及最大允許溫度。最後提出兩個感測器位置，說明它們可辨認哪一種模型誤差。

**交付物 / Deliverables:** (1) 標註單位的熱路徑圖；(2) 可重算的功率、熱阻、Bi/Fo 與暫態估算；(3) 一張溫度—時間曲線；(4) 至少一次代表工況的量測與預測比較；(5) 若超限，提出一項可量測驗證的改善方案。

## References

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK Mechanical and Automation Engineering programme and course descriptions"
[2]: https://ocw.mit.edu/courses/2-51-intermediate-heat-and-mass-transfer-fall-2008/pages/readings/ "MIT OpenCourseWare Intermediate Heat and Mass Transfer readings"
[3]: https://ocw.mit.edu/courses/16-050-thermal-energy-fall-2002/87d9f4544b7fd64a77201382500d057c_10_part3.pdf "MIT 16.050 Thermal Energy lecture notes on conduction and Biot number"
