# MAEG3050 Introduction to Control Systems

**Phase 2｜24-Week Weekend Bootcamp｜Priority: 5/5**

本指南把控制課程連到混合式機械臂、夾爪與壓力迴路。學習路徑依次涵蓋動態建模、線性化、Laplace 與傳遞函數、方塊圖、閉迴路規格、Routh–Hurwitz、根軌跡、頻率響應、Nyquist，以及電腦輔助分析。這些主題對應 CUHK MAEG3050 公開課程介紹。[1]

## 5MM — 五個核心心智模型

### 1. 回授的本質是誤差驅動的因果迴路

令參考值為 `r`、輸出為 `y`、誤差 `e=r-y`、控制器為 `C(s)`、被控系統為 `G(s)`。單位負回授下，`T(s)=Y/R=CG/(1+CG)`，而擾動至輸出的關係為 `Y/D=G/(1+CG)`（若擾動加在 plant 輸入）。回授可壓低低頻擾動，但感測器噪聲也會經由 `T` 傳至輸出。這說明「回授一定改善一切」並不成立；頻率與注入點都重要。Åström 與 Murray 的教材把 feedback、modeling、stability、robustness 放在同一設計脈絡。[2]

機械臂例：位置目標 `r=1.0 rad`，量測 `y=0.92 rad`，所以 `e=0.08 rad`。若 `Kp=4 N·m/rad`，比例控制輸出是 `0.32 N·m`，不是位置本身。扭矩飽和後，線性方程只在未飽和區域適用。

### 2. 極點決定自然模態，零點塑造輸入輸出形狀

連續時間線性時不變系統的模態由特徵方程根決定。`G(s)=1/(s²+2ζωₙs+ωₙ²)` 的極點為 `-ζωₙ ± jωₙ√(1-ζ²)`。若 `ωₙ=4 rad/s`、`ζ=0.5`，極點為 `-2 ± j3.464 rad/s`；穩定且有振盪。標準二階系統的百分比超越量約 `100 exp(-πζ/√(1-ζ²))=16.3%`。Routh 於 1877 年提出的代數穩定判別，以及 Hurwitz 於 1895 年發展的判準，提供不必直接求根的穩定檢驗。[3]

### 3. 時域規格與頻率響應是同一動態的兩種測試

單位階躍測試顯示上升、超越與安定；正弦掃頻顯示增益與相位如何隨頻率變化。對線性系統，`G(jω)` 是頻率 `ω` 正弦輸入的複數穩態增益。帶寬增加通常可加快追蹤，卻也可能放大高頻感測噪聲，並降低未建模模態的安全距離。Bode 於 1945 年系統化頻率域回授設計方法；Nyquist 1932 年提出以開迴路頻率響應判斷閉迴路穩定性的繞行準則。[4][5]

### 4. 增益提高會改變閉迴路極點，不保證穩定

對 `G(s)=1/[s(s+2)]`、比例增益 `K` 和單位負回授，特徵方程為 `s²+2s+K=0`。`K=1` 時極點為 `-1±j0`，臨界重根；`K=4` 時為 `-1±j√3`。兩組均穩定，但第二組振盪。若延遲或額外相位落後存在，高增益可能把極點推至右半平面。根軌跡由 Evans 於 1948 年提出，用增益變化追蹤閉迴路極點。[6]

### 5. 模型是設計工具，也有明確有效範圍

線性化把非線性方程 `ẋ=f(x,u)` 在工作點 `(x₀,u₀)` 附近近似為 `δẋ=Aδx+Bδu`，其中 `A=∂f/∂x`、`B=∂f/∂u` 在工作點取值。它適用於小偏差，不能直接代表大角度、摩擦換向、死區或飽和。建模與設計必須記錄單位、工作點、延遲及忽略的動態。CUHK 課程明列數學建模與線性近似，以及電腦輔助分析與設計。[1]

## 3DG — 三個設計分歧與取捨

### 分歧一：先用經典方法，還是先用狀態空間？

經典路徑以傳遞函數、根軌跡、Bode 與 Nyquist 分析單迴路，能直接連結增益、相位與閉迴路規格。狀態空間則用 `ẋ=Ax+Bu` 和 `y=Cx+Du` 保留內部狀態，對多輸入多輸出、狀態估測與極點配置更自然。MIT 16.30 的教材同時安排根軌跡、頻率響應、狀態空間、可控性、LQR 與數位控制，顯示兩套工具服務不同問題，而非互相取代。[7] 本課先熟悉經典單迴路，再用狀態空間說明內部狀態和多變數擴展。

### 分歧二：第一門課要先掌握標稱模型，還是立即納入不確定性？

標稱設計立場主張先學會由指定模型推導穩定性與規格，避免讓參數範圍遮蔽基本因果。魯棒設計立場指出實機的慣量、摩擦、負載與延遲會偏離模型，若只滿足標稱條件，實作可能失效。合理課程順序是先完成標稱閉迴路，再對 `J`、`b`、延遲作範圍掃描並報告裕度。裕度是模型誤差容忍性的指標，並不等於對所有非線性和飽和保證穩定。[2][7]

### 分歧三：PID 是課程終點，還是工程起點？

PID 支持者重視其結構簡單、參數可解釋，並能透過積分降低常值負載造成的穩態誤差。限制者提醒積分飽和、微分噪聲與多變數耦合不能靠單一整定規則解決。機械臂位置環可從 PI/PID 開始，再比較前饋、抗飽和或狀態回授；夾爪壓力環則須另行檢查閥門死區和壓力感測噪聲。MIT 課程也將 anti-windup 與閉迴路分析列為進階主題。[7]

## 10Q — 由基礎到設計判斷

1. **建模：** 對轉動慣量 `J`、黏滯阻尼 `b` 與輸入扭矩 `τ`，如何由 `Jθ̈+bθ̇=τ` 推出由扭矩至角度的傳遞函數？
2. **線性化：** 夾爪壓力閥的流量和閥位呈非線性時，選擇哪個工作點線性化？工作點改變會使哪些係數改變？
3. **方塊圖：** 對 `G=10/(s+2)` 與比例器 `K=3` 作單位負回授，推導 `T(s)`、閉迴路極點與直流增益。
4. **時域規格：** 欲使二階近似超越量低於 10%，阻尼比至少要多大？用超越公式解釋，而非只報數值。
5. **穩定性：** 特徵多項式 `s³+4s²+5s+K=0` 的 Routh 條件給出哪些 `K` 範圍？何處出現虛軸根？
6. **根軌跡：** 對 `K/[s(s+2)(s+5)]`，增大 `K` 如何改變主導極點？哪些判斷必須由實際根或根軌跡驗證？
7. **頻域：** 若交越頻率處相位為 `-140°`，相位裕度是多少？增加測量延遲 `T_d` 後，相位裕度如何改變？
8. **Nyquist：** 對開迴路右半平面極點數 `P=1` 的系統，為何只看 Nyquist 曲線是否通過 `-1` 不夠？需計算什麼繞行數？
9. **實作：** 離散控制器採樣時間為 `10 ms`，但感測器濾波延遲為 `30 ms`，這對相位與穩定裕度有何影響？
10. **整合：** 混合臂位置環與夾爪壓力環共享電源時，如何設計可重現的負載階躍實驗，分辨 plant 耦合與控制器飽和？

## 5DD — 五個概念深讀

### DD1｜由物理方程到傳遞函數

**English.** Consider a rotary joint with inertia `J`, viscous damping `b`, and applied torque `τ`. Newton’s rotational equation is `Jθ̈+bθ̇=τ`. With zero initial conditions, Laplace transformation gives `(Js²+bs)Θ(s)=Τ(s)`, hence `G(s)=Θ/Τ=1/[s(Js+b)]`. For `J=0.02 kg·m²` and `b=0.10 N·m·s/rad`, the poles are `0` and `-5 rad/s`. The zero pole reflects free position integration: a constant torque can keep changing angle. The model omits Coulomb friction, elasticity, and actuator limits, so it is a local engineering model rather than a complete arm description.

**中文。** 考慮轉動關節的慣量 `J`、黏滯阻尼 `b` 與扭矩 `τ`。轉動方程為 `Jθ̈+bθ̇=τ`。在零初始條件下作 Laplace 轉換，得到 `(Js²+bs)Θ(s)=Τ(s)`，所以 `G(s)=Θ/Τ=1/[s(Js+b)]`。若 `J=0.02 kg·m²`、`b=0.10 N·m·s/rad`，極點為 `0` 與 `-5 rad/s`。原點極點代表位置是速度的積分；持續扭矩會持續改變角度。模型沒有納入庫侖摩擦、彈性和致動器限制，因此它是工程近似，不是完整機械臂模型。

### DD2｜閉迴路特徵方程連結穩態與瞬態

**English.** With unity negative feedback, `T=KG/(1+KG)`. Let `G=1/[s(s+2)]` and `K=4`; then `T(s)=4/(s²+2s+4)`. The poles are `-1±j√3 rad/s`, with `ωₙ=2 rad/s` and `ζ=0.5`. The step overshoot estimate is `16.3%`. The final-value theorem gives unit final output for a unit step because the closed-loop system is stable and `T(0)=1`. A stable pole pair therefore does not by itself guarantee an acceptable overshoot or actuator effort.

**中文。** 單位負回授下 `T=KG/(1+KG)`。取 `G=1/[s(s+2)]`、`K=4`，則 `T(s)=4/(s²+2s+4)`。閉迴路極點為 `-1±j√3 rad/s`，自然頻率 `ωₙ=2 rad/s`，阻尼比 `ζ=0.5`。階躍超越估算為 `16.3%`。系統穩定且 `T(0)=1`，故單位階躍的終值為 1。極點穩定仍不能保證超越量或致動器扭矩符合要求。

### DD3｜Routh 表把穩定性轉成係數條件

**English.** For `p(s)=s³+4s²+5s+K`, the Routh first column is `1, 4, (20-K)/4, K`. Strict stability requires every entry to be positive, giving `0<K<20`. At `K=20`, the `s¹` row becomes zero; the auxiliary polynomial from the `s²` row is `4s²+20`, so the marginal pair is `s=±j√5`. Routh tests polynomial roots in the closed-loop characteristic equation. It does not describe nonlinear saturation, nor does it give the transient response by itself. The algebraic criterion originates in Routh’s 1877 work and Hurwitz’s 1895 formulation.[3]

**中文。** 對 `p(s)=s³+4s²+5s+K`，Routh 表首欄為 `1, 4, (20-K)/4, K`。嚴格穩定要求首欄皆正，因此 `0<K<20`。當 `K=20`，`s¹` 列變成零；由 `s²` 列得到輔助多項式 `4s²+20`，臨界根為 `s=±j√5`。Routh 判別特徵多項式的根，不描述非線性飽和，也不能單獨給出瞬態響應。此代數判準源於 Routh 1877 年工作與 Hurwitz 1895 年表述。[3]

### DD4｜相位裕度是延遲預算，不是單一品質分數

**English.** For a unity-feedback loop, gain crossover `ω_gc` satisfies `|L(jω_gc)|=1`; phase margin is `PM=180°+∠L(jω_gc)`. If the phase there is `-140°`, `PM=40°`. A pure delay `e^{-sT_d}` contributes phase `-ωT_d` radians without changing magnitude. At `ω_gc=10 rad/s`, an added `T_d=0.02 s` costs `0.2 rad=11.46°`, reducing the approximate margin to `28.54°`. This calculation assumes the crossover does not materially move; a complete design recalculates the loop response. Nyquist’s criterion evaluates the full encirclement of `-1`, including open-loop unstable poles.[5]

**中文。** 單位回授迴路的增益交越頻率 `ω_gc` 滿足 `|L(jω_gc)|=1`；相位裕度為 `PM=180°+∠L(jω_gc)`。若該處相位是 `-140°`，裕度為 `40°`。純延遲 `e^{-sT_d}` 不改變幅值，但增加 `-ωT_d` 弧度相位。在 `ω_gc=10 rad/s` 加入 `T_d=0.02 s`，會消耗 `0.2 rad=11.46°`，裕度近似降至 `28.54°`。此估算假設交越頻率幾乎不變；完整設計要重算頻率響應。Nyquist 判準需考慮 `-1` 的完整繞行與開迴路不穩定極點。[5]

### DD5｜飽和使積分器失去線性模型的預測

**English.** An ideal PI controller is `u=Kp e+Ki∫e dt`. If the actuator clips at `u_max` while the error remains positive, the integral state keeps increasing even though the plant receives no additional input. After the reference falls, the stored integral can hold the actuator at its limit and cause long recovery. A practical anti-windup scheme feeds the difference between saturated and unsaturated commands back to the integrator. Tune first with realistic actuator limits and test both set-point steps and load disturbances. CUHK’s course page describes linear modeling and classical design topics; MIT’s lecture sequence includes anti-windup as a distinct topic.[1][7]

**中文。** 理想 PI 控制器為 `u=Kp e+Ki∫e dt`。若致動器輸出被限制在 `u_max`，而誤差仍為正，積分狀態會繼續增加，但 plant 收到的輸入不再增加。目標值下降後，累積的積分可能讓致動器長時間卡在限制值。常見 anti-windup 作法把飽和輸出與未飽和命令的差回饋至積分器。整定時應放入真實致動器限制，並測試設定值階躍與負載擾動。CUHK 課程頁列出線性建模和經典設計；MIT 講義也把 anti-windup 作為獨立主題。[1][7]

## 10SL — 十個 worked solutions

以下程式片段皆使用 Python 標準庫，可分別複製執行。角頻率單位為 `rad/s`，時間為 `s`。範例中的模型參數是假設教學數值，不代表特定實驗室機械臂規格。

### SL1｜由轉動方程求傳遞函數

`J=0.02`、`b=0.10 kg·m², N·m·s/rad` 時，`Θ/Τ=1/(0.02s²+0.10s)`，極點在 0 和 -5。

```python
import numpy as np
J, b = 0.02, 0.10
print(np.roots([J, b, 0]))
```

### SL2｜一階系統的時間常數

`G(s)=3/(0.5s+1)` 的時間常數是 `0.5 s`，直流增益是 3。階躍終值 3 的 63.2% 約在一個時間常數到達。

```python
import numpy as np
tau, gain = 0.5, 3.0
print("tau_s=", tau, "step_at_tau=", gain*(1-np.exp(-1)))
```

### SL3｜閉迴路代數化簡

若 `G=10/(s+2)`、`K=3`，則 `T=30/(s+32)`，極點 `-32`，直流增益 `30/32=0.9375`。

```python
K, plant_dc = 3.0, 10/2
print("closed_loop_dc=", K*plant_dc/(1+K*plant_dc))
print("pole=", -(2+10*K))
```

### SL4｜二階超越與安定時間估算

`ζ=0.5`、`ωₙ=4 rad/s` 時，`M_p=16.3%`；2% 安定時間近似 `4/(ζωₙ)=2 s`。

```python
import math
zeta, wn = 0.5, 4.0
Mp = 100*math.exp(-math.pi*zeta/math.sqrt(1-zeta**2))
Ts = 4/(zeta*wn)
print(f"overshoot_percent={Mp:.2f}, settling_s={Ts:.2f}")
```

### SL5｜Routh 條件

對 `s³+4s²+5s+K`，首欄為 `1,4,(20-K)/4,K`，所以 `0<K<20` 嚴格穩定。

```python
for K in (1, 10, 20, 21):
    first_column = [1, 4, (20-K)/4, K]
    print(K, all(x > 0 for x in first_column), first_column)
```

### SL6｜二階閉迴路極點

`G=1/[s(s+2)]` 且 `K=4` 時，特徵方程 `s²+2s+4=0`，根為 `-1±j√3`。

```python
import numpy as np
print(np.roots([1, 2, 4]))
```

### SL7｜根軌跡的數值掃描

對 `K/[s(s+2)(s+5)]`，每個 K 的閉迴路特徵式是 `s³+7s²+10s+K=0`。根的數值掃描能展示極點移動；密集掃描可再作根軌跡圖。

```python
import numpy as np
for K in (1, 10, 50, 100):
    print(K, np.roots([1, 7, 10, K]))
```

### SL8｜交越點的相位裕度

若開迴路交越處相位是 `-140°`，相位裕度為 `40°`。在 10 rad/s 增加 20 ms 純延遲約消耗 `11.46°`。

```python
import math
phase_deg, w, delay = -140.0, 10.0, 0.020
loss_deg = math.degrees(w*delay)
print("PM_before_deg=", 180+phase_deg)
print("PM_after_approx_deg=", 180+phase_deg-loss_deg)
```

### SL9｜離散取樣與 Nyquist 頻率

取樣週期 `T_s=0.01 s`，取樣頻率 `100 Hz`，Nyquist 頻率 `50 Hz` 或 `314.16 rad/s`。實際可用控制頻寬還受延遲、噪聲與零階保持限制。

```python
import math
Ts = 0.010
fs = 1/Ts
print("fs_Hz=", fs, "nyquist_Hz=", fs/2, "nyquist_rad_s=", math.pi/Ts)
```

### SL10｜夾爪壓力負載階躍試驗

固定控制參數，先記錄無負載壓力，再於 `t=2 s` 加入已知 `0.10` 歸一化流量擾動。以相同取樣週期重複開環與閉環試驗；比較峰值偏差與恢復時間。下列可執行程式產生一階 plant 的可重現模擬資料。

```python
import numpy as np
Ts, duration, tau = 0.01, 5.0, 0.25
Kp, disturbance = 2.0, 0.10
t = np.arange(0, duration, Ts)
y = np.zeros_like(t)
for i in range(1, len(t)):
    d = disturbance if t[i] >= 2.0 else 0.0
    u = -Kp*y[i-1]
    y[i] = y[i-1] + Ts*(-y[i-1]/tau + (u+d)/tau)
print("max_abs_deviation=", round(float(np.max(np.abs(y))), 4))
print("final_deviation=", round(float(y[-1]), 4))
```

## 5MR — 五張課程專屬 Mermaid 圖

### 圖一：混合機械臂閉迴路與擾動注入點

```mermaid
flowchart LR
    R["位置目標 r"] --> S((比較器))
    S -->|誤差 e| C["控制器 C(s)"]
    C --> A["扭矩致動器"]
    A --> P["機械臂 plant G(s)"]
    D["負載擾動 d"] --> P
    P --> Y["關節位置 y"]
    Y --> H["編碼器 H(s)"]
    H --> S
```

### 圖二：由物理建模到規格驗收

```mermaid
flowchart TD
    M["列出慣量 阻尼 致動器"] --> E["寫出運動方程"]
    E --> L["選工作點並線性化"]
    L --> F["Laplace 與傳遞函數"]
    F --> B["閉迴路方塊圖"]
    B --> S["穩定性與性能分析"]
    S --> V["模擬和硬體試驗"]
    V -->|不符規格| M
    V -->|符合規格| A["保存模型與參數"]
```

### 圖三：根軌跡增益掃描所代表的極點遷移

```mermaid
flowchart LR
    K0[K 接近 0] --> R1["起點為 plant 開迴路極點"]
    R1 -->|增大 K| R2["閉迴路根沿根軌跡移動"]
    R2 --> Q{"所有根在左半平面？"}
    Q -->|是| ST["漸近穩定"]
    Q -->|否或穿越虛軸| UN["不穩定或臨界穩定"]
    Q -->|是但阻尼不足| OS["穩定但超越可能過大"]
```

### 圖四：Bode、Nyquist 與延遲裕度檢查

```mermaid
flowchart TD
    L["建立開迴路 L(s)"] --> B["Bode 幅值與相位"]
    B --> C["求增益交越與相位裕度"]
    C --> D["加入感測與計算延遲模型"]
    D --> N["Nyquist 曲線檢查 -1 繞行"]
    N --> R{"裕度與穩定條件滿足？"}
    R -->|否| T["降低頻寬或補償相位"]
    T --> L
    R -->|是| X["進行閉迴路時域驗證"]
```

### 圖五：壓力迴路 PID 飽和與 anti-windup

```mermaid
flowchart LR
    E["壓力誤差"] --> PID["PI 控制器與積分器"]
    PID --> LIM["閥門輸出限制"]
    LIM --> VALVE["比例閥與氣路"]
    VALVE --> SENSOR["壓力感測器"]
    SENSOR --> E
    LIM -->|飽和輸出| AW["anti-windup 回算"]
    PID -->|未飽和命令| AW
    AW -->|修正積分狀態| PID
```

## 本課與 24 週建置的連接

- 混合式機械臂：由實測慣量與阻尼建立位置 plant，分析 PID、穩定裕度與軌跡跟隨。
- 夾爪壓力：辨識壓力至閥門命令的動態，測試負載擾動、輸出限制與積分飽和。
- 交付物：一份有單位的模型與假設；一份根軌跡或頻率響應分析；一份含參數、取樣時間、設定值與擾動的可重現試驗紀錄。
- 驗收：報告極點位置、超越量、安定時間、相位裕度及飽和時恢復表現，並說明每項數字如何由模型或資料取得。

## 實驗紀錄應包含的欄位

每次模型或控制器比較都保存以下資料，讓另一位同學可重做測試。

- **Plant / 被控系統：** 馬達、關節或氣路的型號與接線方式。
- **工作點 / Operating point：** 靜態位置、負載、壓力與環境狀態。
- **模型 / Model：** 傳遞函數或狀態方程、參數、單位與辨識日期。
- **控制器 / Controller：** 結構、增益、濾波器、取樣週期與飽和值。
- **試驗輸入 / Input:** 設定值變化或負載擾動的大小與開始時間。
- **量測 / Measurements：** 原始時間戳、輸出、誤差與控制命令。
- **結果 / Results：** 峰值、超越量、安定時間、穩態誤差及裕度。
- **重現資訊 / Reproduction:** 軟體版本、程式碼、資料檔與計算步驟。

位置結果以 `rad` 或 `deg` 報告；壓力使用感測器標定單位；扭矩用 `N·m`。所有百分比須註明分母，例如以設定值變化量計算超越量。頻率圖須標明 `rad/s` 或 `Hz`，不可混用。若曲線達到致動器限制，應同時列出飽和持續時間與積分器處理方式。

## References

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK MAE programme and MAEG3050 course description"
[2]: https://fbsbook.org/ "Åström and Murray, Feedback Systems second edition"
[3]: https://archive.org/details/criterionofstabi00routrich "Edward John Routh, A Treatise on the Stability of a Given State of Motion, 1877"
[4]: https://ieeexplore.ieee.org/document/1697763 "Hendrik W. Bode, Network Analysis and Feedback Amplifier Design, 1945"
[5]: https://doi.org/10.1109/T-AIEE.1932.5056193 "Harry Nyquist, Regeneration Theory, 1932"
[6]: https://doi.org/10.1109/JRPROC.1948.231200 "Walter R. Evans, Graphical Analysis of Control Systems, 1948"
[7]: https://ocw.mit.edu/courses/16-30-feedback-control-systems-fall-2010/pages/lecture-notes/ "MIT OpenCourseWare 16.30 Feedback Control Systems lecture notes"
