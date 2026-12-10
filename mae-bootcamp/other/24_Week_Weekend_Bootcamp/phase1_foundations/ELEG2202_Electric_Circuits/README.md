# ELEG2202 Fundamentals of Electric Circuits

**Phase 1 | Priority: ★★★★ | 24-Week Weekend Bootcamp**

本指南把 ELEG2202 電路基礎連到 bootcamp 的感測器、馬達驅動器、電源分配與控制硬件。CUHK 官方課程目錄將 ELEG2202 描述為 3 units 的電路入門課，涵蓋基本電路定律與定理、分析方法、運算放大器電路及線性回授系統。[1] 本文件是學習地圖及練習指南，不代替學期正式大綱；請依個別開課大綱調整進度。

**建議先備知識：**代數、複數、微分與積分、基本物理量及 SI 單位。**完成後應能：**以 KCL/KVL 建立方程、用節點/網孔法解網絡、化簡線性端口、求一階暫態、分析正弦穩態、檢驗功率，並把理想模型連到量測與硬件限制。MIT OpenCourseWare 的電路單元亦以 KCL/KVL、節點電壓及迴路電流作為核心分析工具。[2]

課程中的模型橫跨兩個層次：Kirchhoff 的 1845 年網絡定律為集總電路分析提供守恆方程；Maxwell 的《電磁學通論》（1873）則以場的觀點涵蓋更一般的電磁現象。[3] [6] Anant Agarwal 在 MIT 2007 年電路課程中講授疊加、Thévenin 與 Norton 等效，適合作為本課定理練習的公開配套材料。[4] 這些日期標示的是著作或教學資源年份，不代表課程採用單一歷史歸因。

## 1. 五個核心心智模型（5MM）

### MM1 — 電壓和電流是參考方向下的變數

電流方向可以先任意選定；若解出負值，真實方向與參考箭頭相反。被動符號慣例下，電流流入標示正端時，元件吸收功率：`p = vi`。例如 `v=5 V`、`i=−0.2 A` 時，`p=−1 W`，表示元件在該瞬間向外供能。單位必須一致：`1 A = 1 C/s`，`1 V = 1 J/C`。

**EN:** Voltage and current are signed variables defined by chosen references. A negative solution reverses the assumed direction. Under the passive sign convention, `p=vi`; negative power means the element delivers energy at that instant.

### MM2 — KCL/KVL 是集總模型中的守恆約束

節點電流代數和為零：`Σ i_k = 0`；閉合迴路電壓升降代數和為零：`Σ v_k = 0`。Kirchhoff 在 1845 年發表的電路定律常作為這些網絡約束的歷史來源。這些式子用於集總電路表示；高頻、長導線或明顯輻射情況要改用場或傳輸線模型。MIT 的準靜態教材說明，集總模型來自對 Maxwell 方程作適用於尺度與時間範圍的近似，而非所有頻率下都成立。[3]

**數值檢查：**節點有 `2 mA` 與 `−0.5 mA` 流入，第三支路若以流出為正，KCL 給 `i=1.5 mA` 流出。

**EN:** KCL and KVL impose conservation constraints on a lumped network. Their validity depends on the model; distributed propagation and field effects require a richer description.

### MM3 — 線性使疊加、等效源與比例縮放成立

線性網絡滿足齊次性與可加性。對獨立源分別求響應再相加，可求總響應；計算某一獨立源的作用時，理想電壓源設為短路、理想電流源設為開路，受控源保留。Thévenin/Norton 等效只保證從指定端口觀察的端口關係，不保留內部每一元件的電壓、功耗或故障資訊。MIT OCW 將疊加、Thévenin 與 Norton 列為同一基礎分析單元。[4]

**數值例：**端口開路電壓 `Vth=12 V`、等效電阻 `Rth=6 kΩ`，接 `RL=6 kΩ` 時，`VL=Vth RL/(Rth+RL)=6 V`，負載功率 `PL=VL²/RL=6 mW`。

**EN:** Linearity permits superposition and terminal-equivalent reduction. Equivalence preserves the chosen port behavior, not the internal state of the original circuit.

### MM4 — 電容與電感保存狀態；暫態由能量及時間常數決定

`i_C=C dv_C/dt`，`v_L=L di_L/dt`；電容電壓和電感電流不能在有限電流/電壓下瞬間跳變。儲能為 `w_C=½Cv²`、`w_L=½Li²`。一階電路常寫成 `x(t)=x(∞)+[x(0⁺)−x(∞)]e^(−t/τ)`。RC 的 `τ=RC`，RL 的 `τ=L/R_th`，其中 `R_th` 是從儲能元件端口看入、將獨立源歸零後的等效電阻。

**數值例：**`R=10 kΩ`、`C=100 μF`，故 `τ=1.0 s`。由 `0 V` 接至 `5 V`，`t=1 s` 時 `v_C=5(1−e⁻¹)=3.16 V`，單位是伏特。

**EN:** Capacitors and inductors store state. Their constitutive equations set continuity conditions, while resistance and network topology determine how quickly stored energy changes.

### MM5 — 相量把正弦穩態微分化成複數代數

採用 RMS 相量及 `e^(jωt)` 慣例時，`Z_R=R`、`Z_L=jωL`、`Z_C=1/(jωC)`，並有 `V=IZ`。串聯 RLC 的 `Z=R+j(ωL−1/(ωC))`；`|Z|=√[R²+(ωL−1/(ωC))²]`，相位 `φ=tan⁻¹[(ωL−1/(ωC))/R]`。OpenStax 以相量及阻抗推導串聯 RLC 的電流振幅與相位關係。[5]

**數值例：**`R=100 Ω`、`L=0.1 H`、`C=100 μF`、`f=50 Hz`，`ω=314.16 rad/s`，`X_L=31.42 Ω`、`X_C=31.83 Ω`，`Z≈100−j0.41 Ω`。若 `V=10 V RMS`，則 `I≈0.100∠+0.23° A RMS`。正號表示電流略超前電壓。

**EN:** Phasors replace differentiation by multiplication by `jω` in sinusoidal steady state. They do not describe switching transients; the initial-value problem remains a time-domain problem.

## 2. 三個值得分辨的觀點（3DG）

### DG1 — 先教時域還是先教相量？

**時域先行：**微分方程直接保留開關、初始條件與能量狀態，適合解釋電源啟動和感測器濾波器的瞬態。**相量先行：**正弦穩態下把 R/L/C 關係化為阻抗，方便計算頻率響應及相位。兩種是不同問題的工具，不是互斥理論；先判斷輸入與觀察量，再選域。MIT OCW 將電路建模、節點/迴路法和元件規律列作入門內容，OpenStax 以相量處理 AC RLC。[2] [5]

### DG2 — 先教運放，還是先建立被動元件直覺？

**先教運放：**感測器調理與回授控制立即有應用，理想運放的虛短/虛斷也能展示回授約束。**被動網絡先行：**電阻分壓、RC 響應及負載效應能建立有限增益、頻寬和飽和的實際直覺。CUHK 官方課程簡介把運放與線性回授列入課程主題，但沒有規定唯一教學次序。[1] 這份 bootcamp 先以被動網絡和線性分析打底，再將運放視為帶工作範圍限制的回授電路。

### DG3 — 手算、SPICE 與實測如何分工？

**手算：**揭示方程、極性、尺度及邊界條件。**SPICE：**處理較大網絡、非線性模型和參數掃描，但模型、初始條件及收斂設定可能帶來誤判。**實測：**檢查真實器件、佈線與量測儀器，但探棒負載、接地迴路和元件公差也會改變結果。工程流程應先預測，再模擬，最後量測並解釋差異；不把任一工具當成唯一裁判。此分工是本指南的工程教學主張，須以端口、功率和波形檢查互相交叉驗證。

## 3. 十個深度問題（10Q）

1. **基礎：**`−2 mA` 的支路電流代表什麼？請依參考箭頭說明方向，不能只寫「錯誤」。
2. **基礎：**理想電壓源固定電壓，為何不能單獨決定其電流？請從外部網絡約束回答。
3. **分析：**同一線性電路何時選節點法、何時選網孔法？請比較未知數數目與電流源/電壓源的位置。
4. **分析：**用節點分析時，電壓源接地與兩個非參考節點之間的處理方法有何不同？寫出超節點 KCL。
5. **分析：**求 Thévenin 電阻時為何要關閉獨立源卻保留受控源？用測試源定義求等效電阻。
6. **暫態：**`RC` 為何等於時間常數？對 `R=10 kΩ,C=100 μF` 計算到達最終值 90% 所需時間。
7. **交流：**串聯 RLC 共振時總阻抗、源電流及元件兩端電壓分別如何？說明電壓可能大於源電壓的原因。
8. **功率：**`V=120 V RMS`、`I=2 A RMS`、功率因數 `0.8` 滯後時，求視在、實功及無功功率並標示單位。
9. **模型：**何時理想集總模型不足以代表馬達驅動器？以線長與上升時間的傳播延遲比較作判斷。
10. **診斷：**如何實測未知線性雙端網絡的 `Vth` 與 `Rth`？說明何時不可直接短路端口及如何使用已知負載。

## 4. 五個深度拆解（5DD）

### DD1 — KCL/KVL、拓撲與守恆

**English.** KCL is written at a node after defining current references; the algebraic signs do the bookkeeping. KVL is written around a closed path with a consistent traversal direction. In a lumped model, these constraints express charge and energy accounting. They do not say that every wire is at zero voltage under every frequency: a real conductor has resistance, inductance and propagation delay. Kirchhoff's 1845 circuit laws are historically associated with this network formulation; circuit approximations are justified by field and scale assumptions, as MIT's quasistatic treatment explains.[3] [6]

**中文。**先為每條支路定義方向，再按流入/流出寫 KCL；符號本身負責記帳。沿閉合路徑固定巡行方向寫 KVL。集總模型用這兩條約束表示電荷與能量收支，但不表示真實導線在任何頻率下都等電位。導線仍有電阻、電感和傳播延遲。Kirchhoff 於 1845 年發表的電路定律是網絡表述的歷史來源；集總近似則依賴電磁場與尺度條件。[3] [6]

### DD2 — 節點分析與線性代數

**English.** For each non-reference node, sum currents leaving through admittances and set the result equal to injected source current. A network becomes `Gv=i`; diagonal terms are total conductance connected to each node and off-diagonal terms are negative shared conductances. A voltage source between two unknown nodes creates a supernode: write KCL around its boundary and add the source voltage constraint. This organization makes sign errors visible and scales better than writing arbitrary loop equations for many nodes.[2]

**中文。**對每個非參考節點，將經導納流出的電流相加，等於注入電流，形成 `Gv=i`。對角項是該節點連接的總電導，非對角項是兩節點間共用電導的負值。若理想電壓源接在兩個未知節點之間，將兩節點視為超節點，先寫其邊界 KCL，再加上電壓源約束式。這種矩陣組織能凸顯符號錯誤，也適合節點較多的網絡。[2]

### DD3 — 一階暫態與狀態連續

**English.** A first-order response has one independent energy-storage state. The general solution is the final forced value plus an exponential natural term. For a capacitor, `v_C(0⁺)=v_C(0⁻)` if current remains finite; for an inductor, `i_L(0⁺)=i_L(0⁻)` if voltage remains finite. The time constant is found from the resistance seen by the storage element after independent sources are set to zero, while dependent sources remain active. A Thévenin resistance found at the wrong terminals gives the wrong decay rate.

**中文。**一階響應只有一個獨立儲能狀態，解由最終受迫值和指數衰減的自然項組成。若電流有限，電容電壓滿足 `v_C(0⁺)=v_C(0⁻)`；若電壓有限，電感電流滿足 `i_L(0⁺)=i_L(0⁻)`。求時間常數時，要從儲能元件端口看入；獨立源歸零，受控源保留。若在錯誤端口求 Thévenin 電阻，衰減速率也會錯。

### DD4 — 相量、阻抗與共振

**English.** With sinusoidal steady state and the `e^(jωt)` convention, differentiation maps to multiplication by `jω`. Thus an inductor has impedance `jωL`, while a capacitor has `1/(jωC)`. At series resonance, `ω₀=1/√(LC)`, the reactances cancel and the source sees `R`; large circulating current can create large, opposite-phase voltages across L and C. RMS phasors make average power `P=VI cosφ` and reactive power `Q=VI sinφ`. OpenStax derives the RLC impedance and phase relation using phasors.[5]

**中文。**正弦穩態採 `e^(jωt)` 慣例時，微分對應乘上 `jω`。因此電感阻抗為 `jωL`，電容阻抗為 `1/(jωC)`。串聯共振頻率 `ω₀=1/√(LC)` 時，兩種電抗互相抵消，電源只看見 `R`；大環流可能使 L、C 各自兩端出現幅值很大但相位相反的電壓。使用 RMS 相量時，平均功率為 `P=VI cosφ`，無功功率為 `Q=VI sinφ`。[5]

### DD5 — 模型、回授與真實硬件

**English.** A circuit diagram is a model with assumptions: lumped elements, ideal interconnects, specified source behavior, and a defined operating range. An op-amp's ideal rules—zero input current and equal input voltages under negative feedback—are approximations valid only when the amplifier remains in its linear bandwidth and output range. A motor driver can violate the lumped assumption when wiring delay or parasitic inductance matters; switching edges may produce overshoot even if DC calculations are correct. Start with a simple model, identify its assumptions, and escalate to parasitic or transmission-line models when measurements expose the gap.[1] [3]

**中文。**電路圖是帶假設的模型，包含集總元件、理想連線、已定義的電源行為及工作範圍。運放的理想規則——輸入電流為零、負回授下兩輸入端電壓近似相等——只在放大器處於線性頻寬及輸出範圍內才成立。馬達驅動器的線長延遲或寄生電感可能破壞集總假設；即使直流計算正確，切換邊沿仍可能出現過衝。先用簡單模型，再在量測揭示差異時加入寄生或傳輸線模型。[1] [3]

## 5. 十個 worked solutions（10SL）

以下每題附計算步驟。程式碼放在同一個 Python 區塊，執行時會逐題驗算並輸出結果；只使用 Python 標準函式庫。符號和數值以 SI 為準。

1. **KCL 節點。**流入節點 `2.0 mA`、`0.5 mA`，流出 `0.8 mA` 及未知 `i`。`i=2.0+0.5−0.8=1.7 mA` 流出。負值則代表實際方向相反。
2. **串聯電阻分壓。**`12 V` 加在 `2 kΩ` 與 `4 kΩ` 串聯，流量 `I=12/6000=2 mA`；`4 kΩ` 上電壓為 `8 V`。
3. **兩電阻並聯。**`6 Ω || 3 Ω = (6×3)/(6+3)=2 Ω`。接 `12 V` 時，總電流 `6 A`。
4. **Thévenin 帶載。**`Vth=12 V,Rth=6 kΩ,RL=6 kΩ`，`VL=6 V`，`IL=1 mA`，`PL=6 mW`。
5. **疊加。**同一節點透過 `1 kΩ` 接 `10 V`，並有 `2 mA` 電流源注入節點。單由電壓源貢獻 `10 V`；單由電流源貢獻 `2 mA×1 kΩ=2 V`；總節點電壓 `12 V`。
6. **RC 充電。**`R=10 kΩ,C=100 μF,V_s=5 V`，`τ=RC=1 s`。`t=1 s` 時 `v_C=5(1−e⁻¹)=3.16 V`。
7. **RL 時間常數。**`L=20 mH` 串 `R=10 Ω`，`τ=L/R=0.002 s=2 ms`。若電流由 0 升至 1 A，`t=2 ms` 時 `i=0.632 A`。
8. **正弦 RC。**`R=1 kΩ,C=1 μF,f=100 Hz`。`X_C=1/(2πfC)=1591.5 Ω`，`|Z|=1880 Ω`，若 `V=10 V RMS`，`I=5.32 mA RMS`，電流超前 `atan(X_C/R)=57.9°`。
9. **串聯 RLC 共振。**`L=10 mH,C=100 μF`，`f₀=1/(2π√LC)=159.15 Hz`。若 `R=20 Ω,V=10 V RMS`，共振時 `I=0.5 A RMS`。
10. **交流功率。**`V=120 V RMS,I=2 A RMS,pf=0.8` 滯後，`S=VI=240 VA`，`P=VI pf=192 W`，`Q=VI√(1−pf²)=144 var`。

```python
from math import exp, pi, sqrt, atan, degrees

# 1 KCL, mA
assert abs((2.0 + 0.5 - 0.8) - 1.7) < 1e-12
# 2 divider
assert abs(12 * 4000 / (2000 + 4000) - 8.0) < 1e-12
# 3 parallel equivalent and source current
r_eq = 6 * 3 / (6 + 3)
assert abs(r_eq - 2.0) < 1e-12 and abs(12 / r_eq - 6.0) < 1e-12
# 4 Thevenin load
v_load = 12 * 6000 / (6000 + 6000)
i_load = v_load / 6000
assert abs(v_load - 6.0) < 1e-12 and abs(i_load - 0.001) < 1e-12
# 5 superposition
assert abs((10.0 + 0.002 * 1000) - 12.0) < 1e-12
# 6 RC charge
v_rc = 5 * (1 - exp(-1))
assert abs(v_rc - 3.160602794) < 1e-8
# 7 RL rise
current_rl = 1 - exp(-1)
assert abs(current_rl - 0.632120559) < 1e-8
# 8 series RC AC
R, C, f, Vac = 1000.0, 1e-6, 100.0, 10.0
xc = 1 / (2 * pi * f * C)
zmag = sqrt(R**2 + xc**2)
irc = Vac / zmag
phase_rc = degrees(atan(xc / R))  # current leads voltage
assert abs(irc - 0.005318) < 1e-5 and abs(phase_rc - 57.858) < 0.01
# 9 resonance
L, C, R, Vac = 10e-3, 100e-6, 20.0, 10.0
f0 = 1 / (2 * pi * sqrt(L * C))
i0 = Vac / R
assert abs(f0 - 159.154943) < 1e-5 and abs(i0 - 0.5) < 1e-12
# 10 AC power
V, I, pf = 120.0, 2.0, 0.8
S = V * I
P = S * pf
Q = S * sqrt(1 - pf**2)
assert abs(S - 240.0) < 1e-12 and abs(P - 192.0) < 1e-12 and abs(Q - 144.0) < 1e-12

print(f"Q1 KCL: 1.7 mA leaving")
print(f"Q2 divider: 8.00 V")
print(f"Q3 parallel: {r_eq:.2f} ohm, 6.00 A")
print(f"Q4 load: {v_load:.2f} V, {i_load*1000:.2f} mA")
print(f"Q5 superposition: 12.00 V")
print(f"Q6 RC at 1 s: {v_rc:.3f} V")
print(f"Q7 RL at 2 ms: {current_rl:.3f} A")
print(f"Q8 AC RC: {irc*1000:.3f} mA, lead {phase_rc:.2f} deg")
print(f"Q9 resonance: {f0:.2f} Hz, {i0:.2f} A")
print(f"Q10 power: {S:.0f} VA, {P:.0f} W, {Q:.0f} var")
```

**答案檢核：**Q8 相角為 `atan(XC/R)=57.9°`，電流超前電壓。Q10 浮點驗證允許數值誤差，輸出 `240 VA, 192 W, 144 var`。其餘程式斷言會檢查計算結果。

## 6. 五張專屬 Mermaid 圖（5MR）

### MR1 — 分析工具選擇路徑

```mermaid
flowchart TD
    A[定義輸入、輸出與參考方向] --> B{線性集總電路？}
    B -->|否| X[評估非線性或分佈參數模型]
    B -->|是| C{要求開關暫態？}
    C -->|是| D[時域微分方程與初始狀態]
    C -->|否| E{正弦穩態？}
    E -->|是| F[相量、阻抗與功率]
    E -->|否| G[直流工作點或節點網孔法]
    D --> H[以 KCL KVL 驗算]
    F --> H
    G --> H
```

### MR2 — 節點法與超節點

```mermaid
flowchart LR
    A[選參考地] --> B[標記非參考節點電壓]
    B --> C{電壓源連接兩個未知節點？}
    C -->|否| D[逐節點寫 KCL]
    C -->|是| E[圈成超節點]
    E --> F[寫超節點邊界 KCL]
    F --> G[加入電壓源約束式]
    D --> H[形成 Gv=i 並求解]
    G --> H
    H --> I[回代各支路電流並檢查 KCL]
```

### MR3 — Thévenin 等效的端口程序

```mermaid
sequenceDiagram
    participant N as 線性網絡
    participant P as 指定端口
    participant L as 負載
    N->>P: 移除負載並量開路電壓
    P-->>N: Vth = Voc
    N->>P: 歸零獨立源或接測試源
    P-->>N: 求 Rth = Vtest / Itest
    N->>L: 用 Vth 串聯 Rth 接回負載
    L-->>N: 驗證端口電壓與負載電流
```

### MR4 — 一階暫態計算步驟

```mermaid
flowchart TD
    A[辨識電容或電感狀態] --> B[求 t=0- 初始值]
    B --> C[用狀態連續性求 t=0+]
    C --> D[求 t 趨近無限的直流終值]
    D --> E[從儲能元件端口求 Rth]
    E --> F{元件種類}
    F -->|RC| G[τ = Rth C]
    F -->|RL| H[τ = L / Rth]
    G --> I[套用終值加自然指數項]
    H --> I
    I --> J[檢查初值、終值及單位]
```

### MR5 — 混合系統硬件驗證閉環

```mermaid
flowchart LR
    A[感測器或馬達驅動需求] --> B[建立集總電路模型]
    B --> C[手算偏壓 暫態與功率]
    C --> D[SPICE 掃描元件容差]
    D --> E[原型量測電壓 電流 波形]
    E --> F{與預測相符？}
    F -->|是| G[記錄版本與工作範圍]
    F -->|否| H[檢查接線 探棒與寄生參數]
    H --> I{傳播延遲或分佈效應明顯？}
    I -->|否| B
    I -->|是| J[升級傳輸線或場模型]
    J --> D
```

## 7. 24 週 bootcamp 的使用安排

本指南是 Phase 1 基礎科目，不指定 CUHK 的課程週次。建議用兩個週末完成：第一個週末處理參考方向、KCL/KVL、串並聯、節點/網孔與等效源；第二個週末處理 RC/RL 暫態、相量、RLC、功率及實測。每個週末完成至少兩題手算，並把其中一題以程式或電路模擬交叉檢查。

**連到混合系統的交付物：**畫出一個感測器分壓或調理電路，標上供電、地、輸入阻抗和輸出範圍；畫出馬達驅動器供電回路，標出回流路徑、電流量級及可能的寄生電感；對至少一條 RC 輸入濾波支路計算截止頻率 `f_c=1/(2πRC)`，再以示波器確認階躍響應。紀錄預測與量測的差值，並指出差異來自元件公差、負載或量測配置哪一項。

## 8. 自我檢核

- [ ] 能依明確方向寫出 KCL/KVL，並解讀負號。
- [ ] 能選節點或網孔法，含超節點/超網孔情況。
- [ ] 能正確求疊加、Thévenin/Norton 等效及負載響應。
- [ ] 能使用初始條件、終值與時間常數求一階暫態。
- [ ] 能由阻抗計算交流電流、相位、實功與無功。
- [ ] 已執行第 5 節 Python 驗算，並完成至少一項硬件交付物。

## 9. 實驗記錄與故障排查

量測前先寫下電源電壓、元件標稱值、預測輸出和允許範圍。電阻以斷電後量測為宜；在帶電節點量電壓時，先確認儀表量程、共地位置與探棒額定值。電流表串接在支路中，不能把電流檔直接跨接理想電壓源。

若節點電壓偏離計算，先檢查接線與參考地，再檢查負載是否改變分壓比。若 RC 邊沿比預測慢，確認探棒電容、訊號源輸出阻抗及電容實際值；低通支路的總等效電阻可能包含訊號源內阻。若馬達切換造成尖峰，檢查回流路徑、去耦電容位置及探棒接地長度，並量測開關節點與電源軌的波形。

每次實驗至少記錄三組量：模型預測值、模擬值、實測值。計算相對差異 `ε=(measured−predicted)/predicted × 100%`；當預測值接近零時，改用絕對差值而非相對百分比。標明萬用表或示波器型號、探棒倍率、元件容差和供電條件，讓結果能重做。

交付物需有可讀電路圖及每個元件的數值和單位。電流方向與電壓極性須畫在圖上。波形截圖須標示時間尺度、垂直尺度及觸發條件。最後用一句話寫出模型在哪個假設下失準，以及下一輪要改測哪個量。

## 10. 單元練習與完成標準

**直流網絡：**選一個包含至少四個電阻與兩個獨立源的網絡。先列節點方程，再以另一種方法核對一個支路結果。若兩種答案不同，檢查參考方向、源歸零方式及單位換算。

**線性端口：**選定負載端子，先算開路電壓，再求等效電阻。接回兩種不同負載，計算輸出電壓與電流。確認等效網絡和原網絡在該端口給出相同結果。

**儲能元件：**對一個 RC 或 RL 開關電路，列出初值、終值與時間常數。求 `t=0⁺`、`t=τ` 及 `t=5τ` 的響應，並說明每一點對應的物理狀態。

**交流網絡：**在兩個頻率下計算阻抗幅值和相位。比較電容支路電流和電源電流，並分清峰值相量與 RMS 相量。以 RMS 數值計算功率時，不要再額外除以 `√2`。

**完成標準：**答案需附變數定義、方程、代入數值和單位。程式的斷言通過，Mermaid 圖可渲染，交付物能讓同學按圖重做量測。若結果無法重現，先記錄差異與可能原因，不以單次符合預測代替模型檢查。

## References

[1]: https://www.ee.cuhk.edu.hk/en-gb/people/academic-staff/133-curriculum/undergraduate-programmes/course-list/major-required-courses/747-eleg2202-fundamental-of-electric-circuits "CUHK ELEG2202 course description"
[2]: https://ocw.mit.edu/courses/6-01sc-introduction-to-electrical-engineering-and-computer-science-i-spring-2011/pages/unit-3-circuits/circuits/ "MIT OCW circuits and Kirchhoff laws"
[3]: https://web.mit.edu/6.013_book/www/chapter3/chap3.html "MIT electromagnetic fields quasistatic approximations"
[4]: https://ocw.mit.edu/courses/6-002-circuits-and-electronics-spring-2007/resources/lecture-3/ "MIT OCW superposition Thevenin and Norton"
[5]: https://openstax.org/books/university-physics-volume-2/pages/15-3-rlc-series-circuits-with-ac "OpenStax University Physics RLC series circuits"
[6]: https://archive.org/details/electricandmagne01maxwrich "James Clerk Maxwell A Treatise on Electricity and Magnetism 1873"
