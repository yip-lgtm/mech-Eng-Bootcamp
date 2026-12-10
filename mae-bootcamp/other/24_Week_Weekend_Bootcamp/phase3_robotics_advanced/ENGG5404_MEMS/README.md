# ENGG5404 Micromachining and MEMS

**Phase 3 — Robotics Advanced | Priority: ★★★**  
**用途 / Purpose:** 本頁是課程深讀指南，串起微製造、微結構機械、感測／致動與機器人系統整合。課程代碼及名稱沿用 bootcamp 索引；實際開課內容以 CUHK 當年課程資料為準。

MEMS（microelectromechanical systems，微機電系統）結合微型機械結構與電性轉換。設計時須同時追蹤製程、機械動態、讀出、封裝及校正。[1] [2]

## 學習路徑與成果

完成後應能估算尺度效應；區分表面／體微加工與 DRIE；以梁模型算剛度和頻率；解釋電容及壓阻讀出；將殘留應力、stiction、封裝、溫漂和噪聲列入機器人感測器選型。

**Bootcamp 自學安排（非校方週次）:** 週 1 微尺度物理與材料；週 2 微加工流程；週 3 彈性結構、感測器與讀出；週 4 致動、封裝及機器人驗證。

## 1. 五個核心心智模型（5MM）

### MM1 — 尺度比較要看量綱

相似物件的質量隨特徵長度 `L³` 變化，表面積隨 `L²` 變化，故面積／體積比約按 `1/L` 增長。從 1 mm 縮到 10 μm，該比例增加 100 倍。這提示設計者檢查表面效應，卻不能單靠比例宣稱某種力必然主導。Petersen（1982）回顧了矽作為批次製造微型機械材料的特性。[3]

對機器人而言，微型 IMU 的表面狀態、封裝應力與讀出噪聲可能限制重複性。宏觀定律仍適用，但必須重新比較各作用力的量級。

### MM2 — 製程是幾何的邊界條件

濕式晶向蝕刻受晶面各向異性影響；乾式 RIE／DRIE 可形成較陡側壁；表面微加工用薄膜堆疊及犧牲層釋放形成懸浮結構。Bosch DRIE 交替蝕刻與側壁鈍化；Lärmer 與 Urban 於 1992 年提出專利申請，1994 年獲核准。[1] [4]

設計審查時須一起檢查錨點、最小間隙、深寬比、犧牲層移除性和封裝。無法由可用製程重現的幾何，不是可製造設計。

### MM3 — 微梁同時控制靈敏度與頻寬

懸臂梁端點剛度 `k=3EI/L³`，矩形截面慣性矩 `I=wt³/12`。厚度 `t` 對剛度呈三次方影響。集中質量近似下，`f_n≈(1/2π)√(k/m_eff)`。示例：矽梁取 `E=160 GPa`、`L=200 μm`、`w=20 μm`、`t=2 μm`，`k≈0.80 N/m`；若 `m_eff=1.0 μg`，頻率約 `4.50 kHz`。這是一階估算，模式質量、錨點柔度和氣體阻尼會改變結果。[3]

軟彈簧提高同一慣性力下的位移，但降低固有頻率，也可能增加衝擊過載風險。機器人 IMU 要一併考量頻寬、量程及噪聲。

### MM4 — 從被測量追到數位碼

加速度計 proof mass 的慣性力為 `F=ma`；低頻準靜態位移近似 `x=ma/k`。電容式用 `C=εA/g` 把間隙變化轉為電容差；壓阻式則以應變改變電阻。Bosch 說明 MEMS 加速度計可採電容、壓阻或壓電轉換。[2]

機器人的資料路徑還包括前端、ADC、溫度補償、座標框架及時間戳。忽略頻寬、飽和或安裝方向，單看晶片規格不足以保證狀態估計可靠。

### MM5 — 釋放後仍需設計表面與封裝

犧牲層移除後，微結構可能因乾燥液體的毛細力、靜電力或范德華力黏到基板。Maboudian 與 Howe（1997）回顧微機械結構黏附機制及其抑制方法；釋放成功不等於可動結構能長期運作。[5]

乾燥方式、表面處理、間隙、封裝氣壓及封裝應力都會影響良率和漂移。封裝與校正是感測鏈的一部分。

## 2. 三個設計分歧（3DG）

### 分歧一：表面微加工還是體微加工？

表面微加工的支持理由是薄膜與犧牲層可形成多層可動元件，利於平面整合。體微加工可由基板取得較厚結構、深腔或較大質量。判準是目標厚度、行程、面積、讀出整合、釋放與封裝限制；沒有流程適用所有 MEMS。[1]

### 分歧二：優先提高靈敏度還是頻寬與量程？

降低剛度可增加位移與低加速度靈敏度。提高剛度通常提高共振頻率並限制位移，較能應付快速輸入或衝擊。以平台振動頻帶、最大衝擊、噪聲和飽和規格取捨，而非只比較靈敏度。[2] [3]

### 分歧三：MEMS IMU 還是較大型慣性單元？

MEMS 體積、功耗與整合便利性適合受重量成本限制的平台。較大型或高階單元可能在偏置穩定性、低頻噪聲或特定振動環境較有利，但增加成本與整合負擔。以任務姿態／位置誤差、漂移預算、環境、校正資源及總系統成本比較；尺寸不等同精度或可靠度。

## 3. 十個深度問題（10Q）

1. 特徵長度縮小 100 倍，面積／體積比改變多少？為何不能只用這個比值斷言黏附力主導？
2. 何時採表面而非體微加工？請用厚度、釋放和晶片整合說明。
3. DRIE Bosch 循環的鈍化步驟解決什麼幾何問題？側壁波紋如何影響器件？
4. 矩形懸臂梁厚度加倍，理想剛度如何變？頻率是否必然按固定倍數變化？
5. 加速度計量程、靈敏度和頻寬如何受質量、剛度與阻尼耦合？
6. 差動電容讀出如何抑制共模變化？哪些寄生電容仍造成誤差？
7. 殘留拉應力和壓應力如何改變梁的初始形狀與動態？
8. 液體乾燥如何造成 stiction？毛細力需與哪個回復量比較？
9. 機器人 IMU 除感測數值外，還需哪些座標、時間與校正資訊？
10. 如何驗證偏置、比例因子、軸不正交及振動耦合？請提出可重現測試。

## 4. 五個深度研讀（5DD）

### DD1 — 微尺度物理與表面效應 / Scaling and surface effects

**EN.** For geometrically similar objects, volume scales as `L³` and area as `L²`, so area-to-volume ratio scales as `1/L`. This does not by itself identify the dominant force. Compare inertial, viscous, electrostatic, elastic and adhesive forces for the actual device and environment. Surface condition and packaging can affect repeatability, so state the device boundary conditions and medium.[3] [5]

**中文。** 相似幾何的體積按 `L³`、面積按 `L²` 變化，因此面積／體積比按 `1/L` 增長。這不足以直接指出主導力。應依器件尺寸和環境比較慣性、黏滯、靜電、彈性與黏附作用。表面狀態和封裝會影響重複性，分析時要交代邊界條件與周圍介質。[3] [5]

### DD2 — 微加工流程 / Micromachining processes

**EN.** Bulk micromachining selectively etches the wafer. Surface micromachining builds structural films and removes sacrificial films. DRIE alternates silicon etching and sidewall passivation to form deep narrow features. These methods serve different geometry and integration needs. Selection should include crystal orientation, film stress, etch access, release holes, aspect ratio and packaging compatibility. The Stanford primer describes these families and sacrificial release; Bosch documents its DRIE history.[1] [4]

**中文。** 體微加工選擇性蝕刻晶圓；表面微加工堆疊結構薄膜，再移除犧牲層；DRIE 交替矽蝕刻與側壁鈍化，製作深窄結構。三者服務不同幾何與整合需求。選擇時需檢查晶向、薄膜應力、蝕刻通道、釋放孔、深寬比和封裝相容性。[1] [4]

### DD3 — 懸臂梁、質量塊與共振 / Cantilever, proof mass and resonance

**EN.** A uniform rectangular cantilever has `I=wt³/12` and static tip stiffness `k=3EI/L³`. A mass-spring estimate gives `ω_n=√(k/m_eff)` and `f_n=ω_n/(2π)`. Proof-mass inertia drives accelerometer suspension deflection; resonant sensors may use frequency shift as output. These equations are estimates, not modal analysis. Distributed mass, stress, anchor compliance and squeeze-film damping can matter. Petersen's 1982 review established silicon's role as a mechanical material for batch-fabricated transducers.[3]

**中文。** 均勻矩形懸臂梁有 `I=wt³/12`、靜態端點剛度 `k=3EI/L³`。質量—彈簧估算為 `ω_n=√(k/m_eff)`、`f_n=ω_n/(2π)`。加速度計由 proof mass 慣性造成懸架變形；共振式感測器可用頻移作輸出。這些是估算式，不取代模態分析；分布質量、應力、錨點柔度和擠壓膜阻尼都可能重要。Petersen 於 1982 年回顧矽作為批次製造換能器機械材料的角色。[3]

### DD4 — 轉換、讀出與噪聲 / Transduction and readout

**EN.** A parallel-plate accelerometer has `C=εA/g`. Near nominal gap `g₀`, a small displacement produces a capacitance change of magnitude about `εA|x|/g₀²`. A differential pair moves in opposite directions, improving sensitivity and rejecting some common-mode effects. Piezoresistive sensing reads strain-dependent resistance and must manage bridge excitation and temperature. Neither method removes front-end noise, parasitic capacitance, offset, quantization or cross-axis sensitivity. Bosch summarizes proof-mass mechanisms.[2]

**中文。** 平行板加速度計滿足 `C=εA/g`。在間隙 `g₀` 附近，小位移造成的電容變化量約為 `εA|x|/g₀²`。差動電極反向變化，可提高靈敏度並抑制部分共模效應。壓阻式讀取應變造成的電阻變化，需管理電橋激勵和溫度。兩者都無法消除前端噪聲、寄生電容、零偏、量化或交叉軸敏感度。[2]

### DD5 — 釋放、stiction 與機器人封裝 / Release, stiction and packaging

**EN.** A surface-micromachined part becomes movable after sacrificial release. During wet processing a liquid meniscus can exert capillary attraction; if it exceeds restoring force, surfaces may remain in contact after drying. Electrostatic and van der Waals forces can also contribute. Release strategy, anti-stiction treatment, dry processing and package atmosphere belong in mechanical design. Robot calibration must account for temperature, mounting alignment and transmitted vibration. Maboudian and Howe reviewed adhesion in 1997.[5]

**中文。** 表面微加工元件在犧牲層釋放後才可活動。濕製程液體彎月面會產生毛細吸引；若其大於結構回復力，乾燥後表面可能仍貼合。靜電與范德華力亦會造成黏附。釋放策略、抗黏處理、乾燥流程和封裝氣氛都屬機械設計。機器人校正需考慮溫度、安裝方向及傳入振動。Maboudian 與 Howe 於 1997 年回顧此黏附問題。[5]

## 5. 十題計算與程式練習（10SL）

以下程式均可獨立以 Python 3 執行，只用標準函式庫。數值是教學假設，不代表產品規格。示範 `E=160 GPa`；實際單晶矽模數隨晶向改變。[3]

### SL1 — 尺度比例

**題目:** 相似器件由 `1 mm` 縮至 `10 μm`。求線性倍率和面積／體積比倍率。答案皆為 100。

```python
large, small = 1e-3, 10e-6
print(large / small, large / small)
```

### SL2 — 梁截面慣性矩

**題目:** `w=20 μm`、`t=2 μm`，求 `I=wt³/12`。答案 `1.33×10⁻²³ m⁴`。

```python
w, t = 20e-6, 2e-6
I = w * t**3 / 12
print(f"{I:.3e} m^4")
```

### SL3 — 懸臂梁剛度

**題目:** `E=160 GPa`、`L=200 μm`，使用 SL2 的截面。`k=3EI/L³≈0.080 N/m`。

```python
E, L = 160e9, 200e-6
w, t = 20e-6, 2e-6
I = w * t**3 / 12
k = 3 * E * I / L**3
print(f"{k:.3f} N/m")
```

### SL4 — 自然頻率

**題目:** 等效質量 `1.0 μg`，由 `f=√(k/m)/(2π)` 算頻率，約 `1.43 kHz`。

```python
import math
E, L, w, t, m = 160e9, 200e-6, 20e-6, 2e-6, 1e-9
I = w * t**3 / 12
k = 3 * E * I / L**3
fn = math.sqrt(k / m) / (2 * math.pi)
print(f"{fn:.0f} Hz")
```

### SL5 — 一重力位移

**題目:** 用 `g=9.80665 m/s²`，由 `x=mg/k` 算準靜態位移，約 `0.0123 μm`。

```python
E, L, w, t, m = 160e9, 200e-6, 20e-6, 2e-6, 1e-9
k = 3 * E * (w*t**3/12) / L**3
g = 9.80665
x = m * g / k
print(f"{x*1e6:.3f} um")
```

### SL6 — 電容與位移靈敏度

**題目:** 平行板 `A=(100 μm)²`、`g₀=2 μm`、`ε₀=8.8541878128×10⁻¹² F/m`。求 `C₀` 與 `dC/dx≈ε₀A/g₀²`。答案約 `44.3 fF`、`22.1 pF/m`。

```python
eps0 = 8.8541878128e-12
A, gap = (100e-6)**2, 2e-6
C0, dCdx = eps0*A/gap, eps0*A/gap**2
print(f"{C0*1e15:.2f} fF, {dCdx*1e12:.2f} pF/m")
```

### SL7 — 阻尼常數

**題目:** `m=1 μg`、`k=0.800 N/m`、阻尼比 `ζ=0.05`。求 `c=2ζ√(km)`，約 `2.83×10⁻⁶ N·s/m`。

```python
import math
E, L, w, t, m = 160e9, 200e-6, 20e-6, 2e-6, 1e-9
k = 3 * E * (w*t**3/12) / L**3
zeta = 0.05
c = 2*zeta*math.sqrt(k*m)
print(f"{c:.3e} N s/m")
```

### SL8 — 質量造成的頻移

**題目:** 質量增加至原來的 1.21 倍，剛度固定。`f∝m⁻¹/²`，頻率比為 0.909。

```python
import math
print(f"{1/math.sqrt(1.21):.3f}")
```

### SL9 — 三軸加速度範數

**題目:** `(0.12,-0.08,9.79) m/s²`，求範數約 `9.791 m/s²`。單次範數不能估出所有偏置與軸誤差。

```python
import math
ax, ay, az = 0.12, -0.08, 9.79
print(f"{math.sqrt(ax**2+ay**2+az**2):.3f} m/s^2")
```

### SL10 — 離散低通濾波

**題目:** `α=0.2`、初值 0、輸入 `[1,0,0]`，用 `y[n]=αx[n]+(1−α)y[n−1]`。輸出 `[0.2,0.16,0.128]`。

```python
alpha, y = 0.2, 0.0
out = []
for sample in [1.0, 0.0, 0.0]:
    y = alpha*sample + (1-alpha)*y
    out.append(round(y, 3))
print(out)
```

## 6. 五張本課專屬圖（5MR）

### 圖一：製程選擇與釋放

```mermaid
flowchart TD
  A[需求：幾何、量程、整合] --> B{結構來源}
  B -->|基板挖蝕| C[體微加工]
  B -->|薄膜堆疊| D[表面微加工]
  C --> E[晶向蝕刻或 DRIE]
  D --> F[結構層與犧牲層圖案化]
  F --> G[犧牲層釋放]
  E --> H[清洗乾燥與檢查]
  G --> H
  H --> I{黏附翹曲尺寸合格}
  I -->|是| J[封裝測試校正]
  I -->|否| K[回查蝕刻應力乾燥]
```

### 圖二：加速度計轉換鏈

```mermaid
flowchart LR
  A[基座加速度 a] --> B[proof mass 慣性力 F=ma]
  B --> C[懸架位移 x≈ma/k]
  C --> D{轉換方式}
  D -->|間隙變化| E[差動電容 ΔC]
  D -->|梁應變| F[壓阻 ΔR]
  E --> G[前端與 ADC]
  F --> G
  G --> H[溫補校正]
  H --> I[機器人座標與狀態估計]
```

### 圖三：梁模型與系統取捨

```mermaid
flowchart TB
  A[錨點] --> B[懸臂梁 長L 寬w 厚t]
  B --> C[端部質量 m]
  B --> D[I=wt³/12]
  D --> E[k=3EI/L³]
  C --> F[fn≈√k/meff ÷ 2π]
  E --> F
  F --> G[頻寬 靈敏度 抗衝擊]
```

### 圖四：失效與控制策略

```mermaid
flowchart TD
  A[製程與使用風險] --> B[殘留應力]
  A --> C[釋放後 stiction]
  A --> D[封裝應力與阻尼]
  A --> E[溫度振動電噪聲]
  B --> F[量翹曲調薄膜退火]
  C --> G[改乾燥表面間隙]
  D --> H[封裝與壓力控制]
  E --> I[溫補屏蔽頻帶測試]
  F --> J[良率與偏置驗證]
  G --> J
  H --> J
  I --> J
```

### 圖五：機器人感測器驗證狀態

```mermaid
stateDiagram-v2
  [*] --> BenchCheck
  BenchCheck --> StaticCalibration: 零偏與六面測試
  StaticCalibration --> DynamicSweep: 頻率掃描
  DynamicSweep --> MountingTest: 固定方向與扭矩
  MountingTest --> RobotTrial: 時戳座標檢查
  RobotTrial --> Accept: 誤差符合預算
  RobotTrial --> Diagnose: 漂移或振動超標
  Diagnose --> StaticCalibration: 重校零偏比例因子
  Diagnose --> DynamicSweep: 重測響應
  Accept --> [*]
```

## 7. 與混合機器人系統的連結

盤點 IMU、壓力、觸覺／微力及馬達位置回授。逐項記錄物理量、安裝座標、取樣率、量程、頻寬、偏置／噪聲和校正方式。標記使用 MEMS 的晶片或封裝，但不可把「採用 MEMS」當成性能保證。

**交付物 / Deliverable:** 一頁 sensor selection brief，包含器件方塊圖、一項尺寸／頻率估算、製程與封裝風險清單，以及可重現的機器人台架測試。比較現有感測器與一個 MEMS 候選器件，並以任務規格說明取捨。

## References

[1]: https://web.stanford.edu/class/cs114/readings/KD-Prime.pdf "An Introduction to MEMS, Prime Faraday Technology Watch"
[2]: https://www.bosch-semiconductors.com/glossary/mems-accelerometer/ "MEMS accelerometer, Bosch Semiconductors"
[3]: https://ieeexplore.ieee.org/abstract/document/1456599/ "Silicon as a Mechanical Material, Petersen 1982"
[4]: https://www.bosch-semiconductors.com/stories-and-events/the-success-story-behind-bosch-mems-sensors/ "The Success Story Behind Bosch MEMS Sensors"
[5]: https://pubs.aip.org/avs/jvb/article-abstract/15/1/1/470760 "Critical Review: Adhesion in Surface Micromechanical Structures, Maboudian and Howe 1997"

## 自我檢核 / Study checklist

- [ ] 我能算出 `I`、`k` 與頻率，並檢查 SI 單位。
- [ ] 我能解釋製程如何限制可實現幾何。
- [ ] 我能比較電容與壓阻讀出及誤差來源。
- [ ] 我能提出降低 stiction、殘留應力與封裝漂移的驗證步驟。
- [ ] 我已完成 selection brief，並以機器人任務規格支持選型。
