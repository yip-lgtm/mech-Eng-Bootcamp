# MAEG2030 Thermodynamics

**24-Week Weekend Bootcamp · Phase 1: Foundations · Priority: ★★★**

熱力學讓機械工程師追蹤能量如何跨越邊界、改變形態，以及為何真實裝置無法把所有能量轉成有用功。CUHK MAEG2030 官方課程範圍包括基本概念、熱與功、純物質、理想氣體、第一與第二定律、熵、氣體與蒸汽動力循環，以及製冷循環。[1]

本指南把這些主題串成一條可重用的工程解題路徑：先定義系統，再選狀態關係，寫質量與能量平衡，最後用熵判斷可行性。它面向 bootcamp 的基礎階段，不取代 CUHK 當學期課堂公告或指定教材。

## 課程位置與學習成果

Phase 1 的熱力學支援之後的致動器、馬達、氣動與能源系統工作。完成本指南後，學生應能：

1. 區分系統、控制體、狀態性質、熱與功，並以一致符號慣例表達能量互動。
2. 從理想氣體方程及純物質表格取得狀態，辨認壓縮液、兩相混合物與過熱蒸汽區域。
3. 對封閉系統及穩態控制體建立質量、能量平衡，並處理動能、位能與流動功。
4. 計算簡單理想氣體過程的功、熱與熵變，判斷節流與絕熱過程的差異。
5. 用第二定律、Carnot 上限及熵產生評估熱機、冰箱與熱泵。
6. 把能量效率與第二定律／火用效率分開，說明熱能等級與環境溫度的影響。
7. 以假設、單位、物性來源和量級檢查交代可重現的工程計算。

**建議節奏（本 bootcamp 的 24 週架構）**：Week 1–2 系統、狀態與單位；Week 3–4 純物質及相圖；Week 5–6 理想氣體與簡單過程；Week 7–8 封閉系統第一定律；Week 9–10 控制體與穩態裝置；Week 11–12 熵與第二定律；Week 13–14 動力循環與製冷循環；Week 15–16 火用與裝置效率。之後以 Week 17–20 做跨科應用，以 Week 21–24 完成綜合專題及複習。這是自學排序，不是 CUHK 官方週次表。

## 5MM — 五個核心心智模型

### 1. 先畫邊界，才寫能量帳

**模型**：能量守恆是帳目規則；分析者選擇系統邊界，決定熱、功、質量流在哪裡穿越。採用「熱進入系統為正、系統對外作功為正」時，封閉系統有

\[\Delta E = Q-W,\qquad E=U+KE+PE.\]

例如 2 kg 氣體吸熱 12 kJ，活塞對外作功 5 kJ，忽略動能與位能變化，則 \(\Delta U=12-5=7\) kJ，\(\Delta u=3.5\) kJ/kg。Joule 的 1840 年代實驗建立熱與機械功可互換的量化關係；工程第一定律用能量守恆表達此帳目。[2]

**English**: Choose the boundary before writing the balance. With heat into the system and work done by it positive, a closed system obeys \(\Delta E=Q-W\). Two kilograms receiving 12 kJ and delivering 5 kJ of work gain 7 kJ of internal energy, or 3.5 kJ/kg.

### 2. 狀態是點，熱與功是路徑

內能 \(U\)、焓 \(H\)、熵 \(S\) 是狀態性質；熱 \(Q\) 與功 \(W\) 是過程中的能量傳遞，不是系統「含有」的物質。微分記號用 \(dU\) 表示性質的全微分，用 \(\delta Q,\delta W\) 表示路徑相關傳遞。對理想氣體，\(\Delta u=c_v\Delta T\)；定壓活塞過程的邊界功則是 \(W_b=\int p\,dV\)，要知道路徑才能積分。Clausius 在 1850 年發表熱力學第二定律的早期表述，並於 1865 年引入「entropy」一詞。[3]

**English**: Internal energy and entropy belong to equilibrium states. Heat and work describe transfer along a process. The endpoints determine \(\Delta u\) for an ideal gas, while boundary work requires the pressure–volume path.

### 3. 物性模型必須配合相區

純物質狀態通常由兩個獨立強度性質決定。飽和混合物中，乾度 \(x=m_g/(m_f+m_g)\) 介乎 0 與 1，且 \(y=y_f+x(y_g-y_f)\)，其中 \(y\) 可為 \(v,u,h,s\)。例：若某壓力下 \(h_f=500\) kJ/kg、\(h_g=2700\) kJ/kg，而 \(x=0.25\)，則 \(h=1050\) kJ/kg。蒸汽表中焓及熵的基準值依慣例而定，狀態差與平衡計算才是物理可觀察量；NIST 的水／蒸汽表提供壓力、溫度、比容、焓與熵等數據。[4]

**English**: Select properties from the correct phase region. In a saturated mixture, quality weights the saturated-liquid and saturated-vapour values. Do not apply an ideal-gas equation to a two-phase water state.

### 4. 第二定律是可行性測試，不是另一種能量守恆

能量平衡回答「多少」；熵平衡約束「可否如此發生」。對孤立系統，\(\Delta S_{univ}=S_{gen}\ge 0\)。對封閉系統，\(\Delta S_{sys}=\int \delta Q/T_b+S_{gen}\)，且 \(S_{gen}\ge0\)。熵可在系統內減少，但系統加環境的熵不能減少。Carnot 熱機在兩個熱源間的最高效率為 \(\eta_C=1-T_C/T_H\)。若 \(T_H=800\) K、\(T_C=300\) K，則 \(\eta_C=0.625\)；真實熱機更低。[3][5]

**English**: The first law balances energy; the second law restricts direction and performance. Entropy generation is nonnegative. A 800 K/300 K reservoir pair has a Carnot ceiling of 62.5%.

### 5. 火用衡量能量做功的能力

能量守恆不表示能量的品質相同。環境溫度 \(T_0\) 下，熱量 \(Q\) 從溫度 \(T\) 可逆傳熱所含的熱火用是 \(Ex_Q=Q(1-T_0/T)\)。例如 100 kJ 熱量在 500 K、環境 300 K 時，火用為 40 kJ；其餘不是「消失的能量」，而是不能全部轉成功的能量。Gibbs 於 1873 年以熱力學函數系統化平衡分析；工程可用 Gouy–Stodola 關係 \(Ex_{dest}=T_0S_{gen}\) 連結不可逆性與火用損失。[2]

**English**: Energy is conserved, but work potential depends on the environment. Heat at 500 K has more work potential than the same heat at 320 K when the reference environment is 300 K. Irreversibility destroys exergy, not energy.

## 3DG — 三個真正的建模抉擇

### 1. 宏觀性質表還是微觀統計解釋？

**工程宏觀路線**以可量測的 \(p,T,v,u,h,s\) 直接求解裝置，速度快且適合多數本科循環題。**統計力學路線**由微觀態數 \(\Omega\) 連到 \(S=k_B\ln\Omega\)，能解釋熵的統計起源，但需要分子模型和統計假設。兩者不互斥：做渦輪能量平衡時先用表格；討論理想氣體熵或混合熵時再採統計觀點。Boltzmann 於 1877 年建立熵與機率的統計詮釋。[6]

### 2. 循環效率中心，還是物性與狀態中心？

**循環導向**能快速連結 Rankine、Brayton 與蒸汽壓縮循環，適合發電與冷凍系統設計。**物性導向**先確保相區、焓差、熵差與狀態方程正確，避免循環題「算得順但查錯表」。本課建議先掌握狀態與平衡，再用循環做整合；CUHK 官方課程同時列出純物質、第一／第二定律與動力／製冷循環。[1]

### 3. 解析理想化模型，還是直接採真實物性？

**理想氣體／可逆基準**提供閉式解、效率上限和趨勢判斷。**真實流體物性**以水蒸汽表或可靠狀態資料計算實際循環，可反映相變與非理想效應。解析模型適合校核與初步設計；需要實際性能時要用適用物性的表格或資料庫。NIST WebBook 提供多種流體的密度、比熱、焓、內能與熵資料。[4]

## 10Q — 由基本識讀到工程判斷

1. **入門**：為何熱 \(Q\) 不能寫成系統狀態的函數？請用同一對端點、不同路徑的例子說明。
2. **入門**：開放系統、封閉系統、孤立系統分別允許哪些質量與能量交換？
3. **入門**：在 200 kPa 的水，溫度低於該壓力飽和溫度時應查哪個相區？怎樣判斷兩相混合物？
4. **基礎**：理想氣體定容加熱 1 kg，\(c_v=0.718\) kJ/(kg·K)、溫升 40 K，求 \(\Delta u\)。為何定容時邊界功為零？
5. **基礎**：穩態絕熱渦輪每公斤入口焓比出口高 120 kJ/kg，忽略速度與高度差，軸功輸出為多少？
6. **基礎**：同一裝置若熵產生為負，應檢查符號、邊界、熱交換溫度或資料中的哪一項？
7. **中階**：為何理想氣體節流時 \(h\) 不變而 \(T\) 近似不變？在真實氣體中，溫度為何可能改變？
8. **中階**：熱機從 600 K 熱源向 300 K 冷源排熱。Carnot 效率多少？若實際效率 35%，第二定律效率多少？
9. **中階**：控制體能量式中的焓 \(h=u+pv\) 為何自然包含流動功？這對壓縮機與噴嘴分析有何用？
10. **綜合**：一個氣動軟致動器用壓縮空氣做機械功並排熱。如何用能量效率與火用／熵產生分別定位主要損失？

## 5DD — 五個雙語深度剖析

### 1. 熱與功：邊界上的傳遞

Heat and work are two modes of energy transfer across a system boundary. Heat transfer requires a temperature difference; work transfer is associated with generalized forces acting through displacements, such as pressure acting through volume change. Neither is stored in a system as a property. For a closed piston–cylinder, the exact path integral \(W_b=\int_1^2p\,dV\) changes when the pressure–volume path changes, even when both endpoints stay fixed. State functions such as \(U\) do not change with that path choice. The notation \(\delta Q\) and \(\delta W\) reminds us that transfer increments are inexact differentials.

熱與功是跨越系統邊界的兩種能量傳遞方式。熱傳需要溫差；功傳遞則由力與位移等廣義力對應關係產生，例如壓力作用於體積變化。兩者都不是系統所含的狀態性質。對活塞汽缸，邊界功 \(W_b=\int_1^2p\,dV\) 會隨壓力—體積路徑改變，即使起點與終點相同。內能等狀態函數則不受路徑選擇影響。以 \(\delta Q\)、\(\delta W\) 表示不完全微分，正是提醒我們傳遞量依賴過程。

### 2. 理想氣體：狀態方程不是萬用物性表

The ideal-gas relation \(pv=RT\) closes a model when intermolecular effects are small at the state of interest. For air, using \(R=0.287\) kJ/(kg·K), a state at 100 kPa and 300 K has \(v=RT/p=0.861\) m³/kg. With constant specific heats, \(\Delta u=c_v\Delta T\) and \(\Delta h=c_p\Delta T\). These calorically perfect approximations are most useful over a moderate temperature interval; heat capacities vary with temperature, and dense vapours near saturation need real-fluid properties. A successful calculation therefore starts by checking both phase and model validity.

理想氣體關係 \(pv=RT\) 適用於分子間作用力相對不重要的狀態。以空氣 \(R=0.287\) kJ/(kg·K) 為例，100 kPa、300 K 對應 \(v=RT/p=0.861\) m³/kg。定比熱近似下，\(\Delta u=c_v\Delta T\)、\(\Delta h=c_p\Delta T\)。此近似適合中等溫度範圍；比熱會隨溫度變化，接近飽和線的高密度蒸氣應使用真實流體物性。計算前要先確認相區與模型的適用性。

### 3. 控制體：焓把流動功放進流入流出帳目

A flowing stream carries internal energy and must push neighbouring fluid into or out of a control volume. The pressure-flow contribution per unit mass is \(pv\), so the transported property is \(h=u+pv\). For a steady, one-inlet/one-outlet device, neglecting kinetic and potential energy changes, \(\dot Q-\dot W_s=\dot m(h_2-h_1)\). A turbine, compressor, nozzle, and heat exchanger share this balance, but their dominant terms differ. The device name never replaces an explicit sign convention and a stated set of neglected terms.

流動流體帶有內能，也必須推動相鄰流體進出控制體。單位質量的壓力流動項是 \(pv\)，因此傳輸性質寫成焓 \(h=u+pv\)。對穩態單入口／出口裝置，忽略動能與位能變化時，\(\dot Q-\dot W_s=\dot m(h_2-h_1)\)。渦輪、壓縮機、噴嘴與熱交換器都可用這條平衡式，但主導項各不相同。裝置名稱不能取代明確的正負號慣例，也不能代替列出忽略項目。

### 4. 熵平衡：以假想可逆路徑算狀態差

Entropy is a property, so \(\Delta S\) depends only on equilibrium endpoints. For an irreversible actual process, one may evaluate the endpoint difference along any convenient reversible path: \(dS=\delta Q_{rev}/T\). This does not claim the real path was reversible. The entropy balance accounts for heat transfer and internally generated entropy. A closed adiabatic system has \(\Delta S=S_{gen}\ge0\); an insulated, frictional piston cannot return all supplied work as useful work without leaving an entropy increase somewhere in the combined system and surroundings. OpenStax explains both the reversible-path definition and the nondecrease of total entropy.[3]

熵是狀態性質，因此 \(\Delta S\) 只取決於平衡端點。實際過程即使不可逆，也可沿方便的假想可逆路徑計算端點差：\(dS=\delta Q_{rev}/T\)。這不表示真實路徑可逆。熵平衡同時追蹤熱傳與內部熵產生。封閉絕熱系統滿足 \(\Delta S=S_{gen}\ge0\)；有摩擦的絕熱活塞不可能將所有輸入功無損地轉回有用功，因為系統與環境總會留下熵增。OpenStax 清楚區分可逆路徑定義與總熵不減原則。[3]

### 5. 能量效率與第二定律效率回答不同問題

Thermal efficiency \(\eta=W_{net}/Q_{in}\) compares useful work with supplied heat. It does not say how close a device comes to the reversible limit. For reservoirs at \(T_H\) and \(T_C\), the limit is \(\eta_C=1-T_C/T_H\), and the second-law efficiency of a heat engine is \(\eta_{II}=\eta_{actual}/\eta_C\). If an engine achieves 0.35 between 600 K and 300 K, its reversible ceiling is 0.50 and its second-law efficiency is 0.70. Exergy analysis then localizes the lost work potential using \(Ex_{dest}=T_0S_{gen}\). Carnot’s 1824 ideal cycle is a benchmark, not a feasible hardware specification.[5]

熱效率 \(\eta=W_{net}/Q_{in}\) 比較輸入熱量與淨輸出功，卻沒有說明裝置距離可逆極限多遠。熱源、冷源分別為 \(T_H,T_C\) 時，效率上限是 \(\eta_C=1-T_C/T_H\)，熱機第二定律效率為 \(\eta_{II}=\eta_{actual}/\eta_C\)。若裝置在 600 K、300 K 熱源間達到 0.35，理想上限是 0.50，第二定律效率為 0.70。火用分析再以 \(Ex_{dest}=T_0S_{gen}\) 定位功潛力損失。Carnot 於 1824 年提出的理想循環是比較基準，不是可直接照搬的硬體規格。[5]

## 10SL — 十個有答案的計算練習

每題先列假設與單位，再代入公式。以下 Python 片段各自可用 `python3` 執行；每段只用標準函式庫。

### SL1. 封閉系統能量帳

2 kg 氣體吸熱 12 kJ，對外作功 5 kJ，忽略動能與位能。\(\Delta U=7\) kJ、\(\Delta u=3.5\) kJ/kg。

```python
Q, W, mass = 12.0, 5.0, 2.0  # kJ, kJ, kg
Delta_U = Q - W
print(f"Delta U = {Delta_U:.1f} kJ; Delta u = {Delta_U/mass:.2f} kJ/kg")
```

### SL2. 理想氣體比容

空氣在 100 kPa、300 K，取 \(R=0.287\) kJ/(kg·K)。\(v=0.861\) m³/kg。

```python
R, T, p = 0.287, 300.0, 100.0  # kJ/(kg K), K, kPa
v = R * T / p
print(f"v = {v:.3f} m^3/kg")
```

### SL3. 定容加熱

1 kg 空氣由 300 K 升至 340 K，\(c_v=0.718\) kJ/(kg·K)。剛性容器無邊界功，所需熱量為 28.72 kJ。

```python
m, cv, T1, T2 = 1.0, 0.718, 300.0, 340.0
Q = m * cv * (T2 - T1)
W_boundary = 0.0
print(f"Q = {Q:.2f} kJ; W_boundary = {W_boundary:.1f} kJ")
```

### SL4. 定壓邊界功

氣體在 200 kPa 下由 0.10 m³ 膨脹至 0.16 m³。\(W_b=p\Delta V=12\) kJ。

```python
p, V1, V2 = 200.0, 0.10, 0.16  # kPa, m^3
W = p * (V2 - V1)  # kPa m^3 = kJ
print(f"Boundary work = {W:.1f} kJ")
```

### SL5. 飽和混合物焓

給定同壓力飽和水 \(h_f=500\)、\(h_g=2700\) kJ/kg，乾度 \(x=0.25\)。\(h=1050\) kJ/kg。數值是示例輸入，實際作業須按壓力查表。

```python
hf, hg, x = 500.0, 2700.0, 0.25
h = hf + x * (hg - hf)
print(f"Mixture enthalpy = {h:.1f} kJ/kg")
```

### SL6. 穩態絕熱渦輪

入口焓 1200 kJ/kg、出口焓 1080 kJ/kg，流率 2 kg/s；忽略速度與高度差。渦輪輸出功率 240 kW。

```python
h1, h2, mdot = 1200.0, 1080.0, 2.0
power_out = mdot * (h1 - h2)  # kJ/s = kW
print(f"Turbine power = {power_out:.1f} kW")
```

### SL7. 理想氣體等溫壓縮功

1 mol 理想氣體在 300 K 下由 0.010 m³ 可逆等溫壓縮至 0.005 m³。氣體作功 \(W=nRT\ln(V_2/V_1)=-1.73\) kJ；輸入功為 1.73 kJ。

```python
import math
n, R, T, V1, V2 = 1.0, 8.314e-3, 300.0, 0.010, 0.005
W_by_gas = n * R * T * math.log(V2 / V1)  # kJ
print(f"Work by gas = {W_by_gas:.3f} kJ; input = {-W_by_gas:.3f} kJ")
```

### SL8. Carnot 上限與第二定律效率

\(T_H=600\) K、\(T_C=300\) K，\(\eta_C=0.50\)。實際效率 0.35，故 \(\eta_{II}=0.70\)。

```python
Th, Tc, eta_actual = 600.0, 300.0, 0.35
eta_carnot = 1.0 - Tc / Th
eta_II = eta_actual / eta_carnot
print(f"Carnot limit = {eta_carnot:.2f}; second-law efficiency = {eta_II:.2f}")
```

### SL9. 熵產生與火用毀滅

某絕熱控制質量熵增加 0.20 kJ/K，環境溫度 300 K。熵產生為 0.20 kJ/K，火用毀滅為 60 kJ。

```python
T0, S_gen = 300.0, 0.20  # K, kJ/K
Ex_destroyed = T0 * S_gen
print(f"Exergy destroyed = {Ex_destroyed:.1f} kJ")
```

### SL10. 熱火用

100 kJ 熱由 500 K 熱源可逆提供，環境為 300 K。其熱火用為 40 kJ。

```python
Q, T, T0 = 100.0, 500.0, 300.0  # kJ, K, K
exergy_heat = Q * (1.0 - T0 / T)
print(f"Heat exergy = {exergy_heat:.1f} kJ")
```

## 5MR — 五張本課專屬圖

### 圖 1：熱力學解題決策樹

```mermaid
flowchart TD
    A[定義裝置與問題] --> B{質量穿越邊界?}
    B -->|否| C[封閉系統]
    B -->|是| D[控制體]
    C --> E[標示 Q W 與狀態]
    D --> F[寫質量平衡]
    E --> G[選物性模型]
    F --> G
    G --> H{單相或兩相?}
    H -->|理想氣體適用| I[pv = RT 與比熱]
    H -->|純物質表格| J[判定相區後查表]
    I --> K[第一定律能量平衡]
    J --> K
    K --> L[第二定律與熵產生檢查]
    L --> M[單位及量級校核]
```

### 圖 2：狀態、過程與邊界傳遞

```mermaid
flowchart LR
    S1[平衡狀態 1: p1 T1 U1 S1] -->|過程路徑 A| S2[平衡狀態 2: p2 T2 U2 S2]
    S1 -->|過程路徑 B| S2
    H[熱 Q] -.跨越邊界.-> SYS[系統邊界]
    SYS -->|功 W| ENV[環境]
    S1 ---|Delta U 與 Delta S 只由端點決定| S2
```

### 圖 3：穩態渦輪控制體能量流

```mermaid
flowchart LR
    IN[入口 mdot, h1, V1, z1] --> CV[穩態控制體]
    CV --> OUT[出口 mdot, h2, V2, z2]
    CV -->|軸功輸出 Wdot_s| LOAD[負載]
    HOT[熱源] -->|Qdot 進入為正| CV
    CV -->|Qdot 離開| COLD[周圍環境]
    EQ["能量率: Qdot - Wdot_s = mdot Delta(h + V2/2 + gz)"] -.適用時.-> CV
```

### 圖 4：Carnot 熱機與冷凍機的方向

```mermaid
flowchart TB
    subgraph E[熱機方向]
      TH[熱源 TH] -->|QH| ENG[循環裝置]
      ENG -->|Wout| WORK[有用功]
      ENG -->|QC| TC[冷源 TC]
    end
    subgraph R[冷凍方向]
      LOW[低溫空間 TC] -->|QC| REF[反向循環裝置]
      INPUT[Win] --> REF
      REF -->|QH| HIGH[高溫環境 TH]
    end
```

### 圖 5：軟致動器的能量與火用損失追蹤

```mermaid
flowchart LR
    AIR[壓縮空氣: 質量流與焓] --> ACT[軟致動器控制體]
    ACT -->|機械輸出功| LOAD[負載位移]
    ACT -->|排氣焓| EXHAUST[排氣]
    ACT -->|熱傳| AMB[環境]
    FRICTION[黏性與材料遲滯] -->|熵產生 Sgen| ACT
    THROTTLE[閥節流與混合] -->|不可逆性| ACT
    SGEN["火用毀滅 Exdest = T0 Sgen"] -.評估不可逆損失.-> ACT
    BAL[第一定律: 能量守恆] -.能量帳.-> ACT
```

## 混合系統實作：從馬達與氣缸量測損失

為每次測試記錄入口壓力、入口溫度、質量流率、負載力、位移、循環時間和表面溫度。先把氣缸與負載劃為控制體，使用質量與能量平衡估算輸入、軸／機械輸出、排氣及熱傳。再比較理想等溫壓縮所需功與實際供氣功，並用 \(T_0S_{gen}\) 解讀不可逆損失。若電動馬達同時驅動壓縮機，將電功率、機械輸出與氣動輸出分開量測，避免把電機損失誤算成氣缸效率。測試報告須寫明系統邊界、感測器精度、穩態區間、空氣視作理想氣體的條件，以及熱量是否由直接量測或能量殘差取得。

## 自我檢核與完成條件

- [ ] 能對一題說清楚系統邊界、正負號、已知與忽略項。
- [ ] 能在狀態圖或物性表上辨認液體、兩相與過熱區。
- [ ] 能完成 SL1–SL10，程式輸出與手算量級一致。
- [ ] 能以熵平衡指出可行方向，而不是把熵當成能量。
- [ ] 能區分熱效率、Carnot 上限、第二定律效率與火用毀滅。
- [ ] 能提交一頁致動器能量路徑圖、量測表及一個可重現計算。

## References

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK Mechanical and Automation Engineering course descriptions"
[2]: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=918377 "NIST thermodynamics overview for engineering and materials science"
[3]: https://openstax.org/books/university-physics-volume-2/pages/4-6-entropy "OpenStax University Physics Volume 2, Section 4.6 Entropy"
[4]: https://webbook.nist.gov/chemistry/fluid/ "NIST Chemistry WebBook Thermophysical Properties of Fluid Systems"
[5]: https://openstax.org/books/university-physics-volume-2/pages/4-5-the-carnot-cycle "OpenStax University Physics Volume 2, Section 4.5 The Carnot Cycle"
[6]: https://www.britannica.com/science/entropy-physics "Encyclopaedia Britannica, Entropy in thermodynamics"
