# ENGG5403 Linear System Theory and Design

**Phase 3 · Robotics advanced · Priority ★★★★**  
**課程用途｜Course purpose：** 以狀態空間方法分析與設計線性系統，為機械手臂關節、柔性夾爪壓力迴路及多變數伺服控制建立可驗證的模型。CUHK 課程說明列出狀態空間表示、狀態方程解、穩定性、能控性與能觀性、狀態回授、觀測器／補償器、多變數控制、解耦與伺服控制。[1]

> 本指南是學習路線與自學講義，不代表校方當年授課週表或評分安排。請按 Phase 3 先建模、再分析、後設計。

## 學習成果與先備知識｜Learning outcomes and prerequisites

完成本指南後，你應能：

1. 將機械系統寫成連續或離散 LTI 狀態空間模型，並以矩陣指數或離散遞推求響應。
2. 用特徵值、Lyapunov 方程和可控／可觀測分解判斷穩定性與可實現性。
3. 以狀態回授配置閉迴路極點，並用觀測器重建未量測狀態。
4. 用 LQR 的代價函數解釋設計權衡，求解 Riccati 方程並檢查閉迴路。
5. 將單輸入單輸出理論延伸至耦合多變數機械系統，辨識模型誤差、致動器飽和與感測器限制。

先備：線性代數（特徵值、秩、相似變換）、常微分方程、Laplace 轉換、基礎 Python／NumPy。符號約定為 `xdot=Ax+Bu`, `y=Cx+Du`；回授採 `u=-Kx`，故閉迴路矩陣為 `A-BK`。

## 5MM｜五個核心心智模型

### MM1：狀態是足夠的預測摘要｜State is a sufficient predictive summary

對 `xdot=Ax+Bu`，初值為 `x(0)` 時，`x(t)=e^(At)x(0)+∫₀ᵗe^(A(t-τ))Bu(τ)dτ`。已知當下狀態和未來輸入，就不必重播整段過去。這並不表示狀態必然唯一；相似變換 `z=T⁻¹x` 可改變座標而保留輸入輸出行為。Rudolf E. Kalman 於 1960 年以現代狀態空間框架建立系統理論的重要結果。[2]

**數值例｜Numerical example：** `A=[[0,1],[-4,-2]]`, `B=[[0],[1]]`。自由響應由 `e^(At)x₀` 決定；加入 `u(t)=1` 後，再加上強迫響應積分。初值單位若是 `[rad, rad/s]`，矩陣各列單位須配合各狀態的尺度。

### MM2：能控性問「輸入能否到達狀態」｜Controllability asks whether inputs can reach states

`Mc=[B, AB, …, A^(n−1)B]`。若 `rank(Mc)=n`，系統完全能控。兩狀態例 `A=[[0,1],[-4,-2]]`, `B=[[0],[1]]` 得 `Mc=[[0,1],[1,-2]]`，行列式為 `−1`，秩為 2。MIT 的控制課講義給出有限時間可達性與此秩判據。[3]

完全能控不是每個控制設計都必需。穩定可控性（stabilizability）要求所有不穩定模態可控；不可控但穩定的模態仍可留在系統中。

### MM3：能觀性問「輸出能否辨識狀態」｜Observability asks whether outputs reveal states

`Mo=[C; CA; …; CA^(n−1)]`。若 `rank(Mo)=n`，初態可由輸入與輸出唯一重建。上例取 `C=[1,0]`，有 `Mo=[[1,0],[0,1]]`，故秩 2。若 `C=[0,1]`，則 `Mo=[[0,1],[-4,-2]]`，亦秩 2。MIT 將能觀性連結至初態重建，並推導離散觀測矩陣與對偶性。[4]

若不可觀模態穩定，系統可能仍可用；偵測性（detectability）要求不可觀模態皆穩定。理想秩判定對精確模型成立，數值計算應配合奇異值與量測噪聲檢查。

### MM4：回授重新安排閉迴路極點｜Feedback reshapes closed-loop poles

`u=-Kx` 導出 `xdot=(A-BK)x`。若前述系統令 `K=[k₁,k₂]`，則 `A-BK=[[0,1],[-4-k₁,-2-k₂]]`，特徵多項式為 `s²+(2+k₂)s+(4+k₁)`。配置極點 `−2±2j` 的目標多項式是 `s²+4s+8`，所以 `k₂=2`, `k₁=4`。這只在可控條件下保證可配置；輸入幅值、雜訊與模型誤差仍限制實際表現。

### MM5：LQR 以代價函數選擇回授｜LQR chooses feedback through a cost

連續無限時域 LQR 最小化 `J=∫₀∞(xᵀQx+uᵀRu)dt`，其中 `Q⪰0`, `R≻0`。穩態解滿足 `AᵀP+PA−PBR⁻¹BᵀP+Q=0`，回授為 `u=−R⁻¹BᵀPx`。較大 `Q` 強調狀態偏差，較大 `R` 抑制控制量。Stanford EE363 課件推導 Riccati 微分方程、代數 Riccati 方程及回授律。[5]

**標量核對｜Scalar check：** `xdot=u`, `Q=1`, `R=1`。ARE 化為 `−P²+1=0`，取半正定解 `P=1`，故 `u=−x`，閉迴路極點為 `−1`。成本權重無單位通則；應先按狀態與致動器量綱縮放。

## 3DG｜三個有根據的設計分歧

### DG1：狀態空間或傳遞函數先行？｜State space first or transfer functions first?

傳遞函數 `G(s)=C(sI−A)⁻¹B+D` 便於 SISO 頻率響應與經典補償器設計；狀態空間則直接處理初值、多輸入多輸出、內部模態與觀測器。對只有一個輸入輸出的二階平台，可先用 Bode／根軌跡建立直覺，再回到狀態模型驗證隱藏模態。CUHK 對 ENGG5403 的課程範圍明確以 state-space approach 為核心。[1]

### DG2：極點配置或 LQR？｜Pole placement or LQR?

極點配置直接指定閉迴路特徵值，設計意圖容易說明；但它不自動限制控制能量或噪聲放大。LQR 以 `Q,R` 表達代價權衡，通常得到良好結構，但權重調整不能取代對模型誤差、飽和及性能規格的檢驗。對有明確暫態規格且低階的系統，可先配置極點作基準；多狀態與能量限制明確時，可比較 LQR，再量測兩者的控制峰值和魯棒性。

### DG3：連續設計或離散設計？｜Continuous or discrete design?

連續模型適合物理推導；數位控制器實際使用取樣、零階保持及離散狀態遞推。先設計連續控制再取樣並不等同直接離散設計，尤其取樣週期接近閉迴路時間尺度時。採用 `Ad=e^(ATs)`, `Bd=∫₀ᵀˢe^(Aτ)B dτ`，以實際取樣週期重新驗證穩定性、延遲與飽和。

## 10Q｜由基礎到設計的深度問題

1. 狀態為何足以預測 LTI 系統的未來？相似變換會改變哪些量，又保留哪些量？
2. 對 `A=[[0,1],[-4,-2]]`, `B=[[0],[1]]`，逐項計算 `Mc` 並說明滿秩的意義。
3. 「能控」與「穩定可控」有何差異？若不可控極點是 `−3`，是否仍可能穩定化？
4. 從 `y=Cx` 推出二階系統的 `Mo`，並用秩解釋可否辨識初始位置與速度。
5. 為何能控性與能觀性具有對偶關係？請寫出轉置後的矩陣對應。
6. 傳遞函數中極零相消為何可能遮蔽內部不穩定模態？
7. 以 `u=-Kx` 展開 `A-BK`，說明極點配置何時可行、何時會遇到限制。
8. 觀測器 `xdot_hat=A xhat+Bu+L(y-C xhat)` 的誤差方程為何？極點如何選擇？
9. LQR 的 `Q` 和 `R` 各控制哪類代價？放大 `R` 後通常會發生什麼？
10. 柔性夾爪只有壓力與單一力感測器時，如何建模並測試能觀性？哪些結果會因工作點、遲滯或感測器噪聲而失效？

## 5DD｜五段深入講解｜Five deep dives

### DD1：相似變換保留輸入輸出，不保留座標數值｜Similarity preserves input-output behavior, not coordinates

For an invertible matrix `T`, let `z=T⁻¹x`. Then `Ad=T⁻¹AT`, `Bd=T⁻¹B`, and `Cd=CT`; the transfer function is unchanged because `(sI−Ad)⁻¹=T⁻¹(sI−A)⁻¹T`. Eigenvalues and controllability/observability ranks are invariant. Individual state entries, their units, and the apparent sparsity of matrices are not invariant. A state coordinate is a model choice, not automatically a directly measurable physical quantity.

對可逆矩陣 `T`，令 `z=T⁻¹x`，便得 `Ad=T⁻¹AT`, `Bd=T⁻¹B`, `Cd=CT`。傳遞函數不變，因為 `(sI−Ad)⁻¹=T⁻¹(sI−A)⁻¹T`。特徵值及能控、能觀的秩保持不變，但狀態分量、單位和矩陣稀疏形狀會改變。狀態座標是建模選擇，不必然是感測器直接量到的物理量。

### DD2：秩測試是結構條件，數值設計還要看尺度｜Rank is structural; numerical design also needs scale

The Kalman rank tests are exact algebraic criteria. In floating-point computation, nearly dependent columns can make a formally full-rank matrix practically ineffective. For instance, `Mc=[[1,1],[1,1+1e-10]]` has determinant `1e-10`; a small modeling perturbation may change its effective rank. Inspect singular values, normalize states and inputs, and use controllability/observability Gramians or balanced realization for numerical assessment. Kalman’s 1960 paper established the foundational realization and state-space viewpoint; MIT course material develops the practical rank tests.[2] [3] [4]

Kalman 秩判據是精確代數條件。浮點計算中，近乎線性相依的欄可能令形式上的滿秩失去實際效用。例如 `Mc=[[1,1],[1,1+1e-10]]` 的行列式僅 `1e-10`，微小模型擾動便可能改變有效秩。應檢查奇異值、縮放狀態與輸入，並用 Gramian 或平衡實現評估數值條件。[2] [3] [4]

### DD3：能控與能觀定義不同，計算結構互為對偶｜Controllability and observability are dual, not identical

For `(A,B)`, controllability uses columns `[B,AB,…]`. The dual pair `(Aᵀ,Cᵀ)` has controllability matrix `[Cᵀ,AᵀCᵀ,…]`, which is `Moᵀ`. Thus its rank equals the observability rank of `(C,A)`. This algebraic duality connects actuator placement to sensor placement, but it does not mean a physical actuator and sensor are interchangeable. The associated Gramian equations and their energy interpretations also differ by whether one injects inputs or measures outputs.[4]

對 `(A,B)`，能控矩陣由 `[B,AB,…]` 組成。對偶系統 `(Aᵀ,Cᵀ)` 的能控矩陣為 `[Cᵀ,AᵀCᵀ,…]`，即 `Moᵀ`，秩與 `(C,A)` 的能觀矩陣相同。這個代數對偶把致動器配置與感測器配置連起來，但兩者在物理上並不能互換。Gramian 的能量解讀亦分別涉及輸入注入與輸出量測。[4]

### DD4：觀測器估計的是內部狀態，不是額外感測器｜An observer estimates hidden state; it is not another sensor

With `xhat` as the estimate, use `xdot_hat=A xhat+Bu+L(y−C xhat)`. For error `e=x−xhat`, `edot=(A−LC)e`; choose `L` so this error matrix decays. By duality, observer pole placement uses observability of `(C,A)`. Very fast observer poles can amplify sensor noise and discretization effects. For a robot joint, encoder position may be measured while velocity is estimated; encoder quantization and sampling must be included in validation.

估計值 `xhat` 可按 `xdot_hat=A xhat+Bu+L(y−C xhat)` 更新。誤差 `e=x−xhat` 滿足 `edot=(A−LC)e`，應選擇令誤差衰減的 `L`。依對偶性，觀測器極點配置要求 `(C,A)` 可觀。極快的觀測器極點會放大感測噪聲和離散化效應。機械手臂可量到編碼器位置並估計速度，但驗證時要納入量化與取樣。

### DD5：LQR 解的是明確成本，不是通用最佳控制｜LQR optimizes a stated cost, not every notion of best

For `Q⪰0` and `R≻0`, the quadratic cost penalizes state deviation and control effort. Under standard stabilizability/detectability assumptions, the stabilizing solution of the continuous algebraic Riccati equation gives `K=R⁻¹BᵀP`. The scalar example `xdot=u`, `Q=R=1` gives `P=1`, `u=−x`, and pole `−1`. Multiplying `R` by 4 changes the ARE to `−P²/4+1=0`, so `P=2` and `K=P/4=0.5`; the pole becomes `−0.5`, with gentler actuation but slower decay. This shows the cost trade-off numerically, not a universal robustness guarantee.[5]

`Q⪰0` 與 `R≻0` 分別懲罰狀態偏差及控制努力。在標準穩定可控／可觀條件下，連續代數 Riccati 方程的穩定化解給出 `K=R⁻¹BᵀP`。標量例 `xdot=u`, `Q=R=1` 得 `P=1`, `u=−x`，極點為 `−1`。若 `R` 放大四倍，ARE 變成 `−P²/4+1=0`，因此 `P=2`, `K=0.5`，極點為 `−0.5`；控制較溫和，但衰減較慢。這是成本權衡的數值例，不是普遍的魯棒性保證。[5]

## 10SL｜十個 worked solutions｜Worked solutions

各 Python 區塊可分別存成 `.py` 執行；依賴 `numpy`、`scipy`。矩陣狀態採 SI 量或明確標註的縮放量。

### SL1：建立彈簧阻尼質量模型

對質量 `m=2 kg`、阻尼 `c=3 N·s/m`、剛度 `k=10 N/m`，`m xddot+c xdot+kx=f`。取 `x=[position,velocity]ᵀ`，得 `A=[[0,1],[-5,-1.5]]`, `B=[[0],[0.5]]`。Python 驗證數值並求特徵值：

```python
import numpy as np
A = np.array([[0., 1.], [-5., -1.5]])
B = np.array([[0.], [0.5]])
print(np.linalg.eigvals(A))
print("B shape", B.shape)
```

特徵值實部為負，故自由響應漸近穩定。此模型忽略摩擦非線性與彈簧非線性。

### SL2：求連續自由響應

對 `xdot=-2x`, `x(0)=3`，解析解 `x(t)=3e^(−2t)`；`t=1 s` 時為約 `0.4060`。用矩陣指數核對：

```python
import numpy as np
from scipy.linalg import expm
A = np.array([[-2.]])
x0 = np.array([3.])
print((expm(A * 1.0) @ x0)[0])
```

### SL3：能控矩陣秩

`A=[[0,1],[-4,-2]]`, `B=[[0],[1]]`。`AB=[[1],[-2]]`，故 `Mc=[[0,1],[1,-2]]`，行列式 `−1`，秩為 2。

```python
import numpy as np
A = np.array([[0., 1.], [-4., -2.]])
B = np.array([[0.], [1.]])
Mc = np.hstack([B, A @ B])
print(Mc)
print("rank", np.linalg.matrix_rank(Mc))
```

### SL4：能觀矩陣秩

取相同 `A` 及位置輸出 `C=[1,0]`，`CA=[0,1]`，故 `Mo` 為單位矩陣且秩為 2。

```python
import numpy as np
A = np.array([[0., 1.], [-4., -2.]])
C = np.array([[1., 0.]])
Mo = np.vstack([C, C @ A])
print(Mo)
print("rank", np.linalg.matrix_rank(Mo))
```

### SL5：狀態回授配置極點

對前述 `A,B`，目標極點 `−2±2j` 對應係數 `[1,4,8]`。由 `A−BK` 特徵多項式得 `K=[4,2]`。

```python
import numpy as np
from scipy.signal import place_poles
A = np.array([[0., 1.], [-4., -2.]])
B = np.array([[0.], [1.]])
K = place_poles(A, B, [-2+2j, -2-2j]).gain_matrix
print(K)
print(np.linalg.eigvals(A - B @ K))
```

### SL6：用觀測器估計速度

`A=[[0,1],[-4,-2]]`, `C=[1,0]`，將觀測器極點設為 `−5,−6`。設計 `L` 使 `A−LC` 具有這些極點。

```python
import numpy as np
from scipy.signal import place_poles
A = np.array([[0., 1.], [-4., -2.]])
C = np.array([[1., 0.]])
L = place_poles(A.T, C.T, [-5., -6.]).gain_matrix.T
print(L.ravel())
print(np.linalg.eigvals(A - L @ C))
```

### SL7：連續轉離散模型

`xdot=−2x+u`，零階保持取樣 `Ts=0.1 s`。則 `Ad=e^(−0.2)=0.81873`, `Bd=(1−e^(−0.2))/2=0.09063`。

```python
import numpy as np
from scipy.signal import cont2discrete
A = np.array([[-2.]])
B = np.array([[1.]])
C = np.array([[1.]])
D = np.array([[0.]])
Ad, Bd, Cd, Dd, dt = cont2discrete((A, B, C, D), 0.1)
print(Ad[0, 0], Bd[0, 0])
```

### SL8：求 LQR 增益並驗證穩定性

用彈簧阻尼模型和 `Q=diag(100,1)`, `R=[[1]]`。`solve_continuous_are` 回傳 `P`，增益 `K=R⁻¹BᵀP`。檢查閉迴路特徵值實部皆小於零。

```python
import numpy as np
from scipy.linalg import solve_continuous_are
A = np.array([[0., 1.], [-5., -1.5]])
B = np.array([[0.], [0.5]])
Q = np.diag([100., 1.])
R = np.array([[1.]])
P = solve_continuous_are(A, B, Q, R)
K = np.linalg.solve(R, B.T @ P)
print("K", K)
print("closed-loop poles", np.linalg.eigvals(A - B @ K))
```

### SL9：以 Lyapunov 方程檢查穩定系統

對 `A=[[-2,0],[0,-3]]`, `Q=I`，求 `AᵀP+PA=−Q`。正定 `P` 可作漸近穩定的 Lyapunov 證明。

```python
import numpy as np
from scipy.linalg import solve_continuous_lyapunov
A = np.diag([-2., -3.])
Q = np.eye(2)
P = solve_continuous_lyapunov(A.T, -Q)
print(P)
print(np.linalg.eigvalsh(P))
```

### SL10：以模擬檢查輸入飽和風險

以下使用 SL8 增益，對初始位置 `0.1 m` 模擬 2 秒，並計算未限幅控制峰值。若實際致動器只有 `±2 N`，需另做限幅非線性模擬；線性極點不能證明限幅後仍符合性能。

```python
import numpy as np
from scipy.integrate import solve_ivp
from scipy.linalg import solve_continuous_are
A = np.array([[0., 1.], [-5., -1.5]])
B = np.array([[0.], [0.5]])
Q = np.diag([100., 1.])
R = np.array([[1.]])
P = solve_continuous_are(A, B, Q, R)
K = np.linalg.solve(R, B.T @ P)
def rhs(t, x):
    return (A - B @ K) @ x
sol = solve_ivp(rhs, (0., 2.), [0.1, 0.], max_step=0.005)
u = -(K @ sol.y).ravel()
print("max |u| N", np.max(np.abs(u)))
print("final state", sol.y[:, -1])
```

## 5MR｜五張課程專屬圖｜Five course-specific diagrams

### MR1：由物理模型到狀態空間設計

```mermaid
flowchart LR
  P[質量彈簧阻尼物理模型] --> S[定義狀態 x 與輸入 u]
  S --> M[建立 A B C D]
  M --> V[驗證單位與工作點]
  V --> R[能控與能觀分析]
  R --> D[回授與觀測器設計]
  D --> T[離散化並測試飽和與噪聲]
```

### MR2：狀態回授閉迴路訊號圖

```mermaid
flowchart LR
  r[參考 r] --> E[誤差與伺服器]
  y[量測 y] --> E
  E --> C[控制器 u]
  C --> A["致動器與植物狀態模型"]
  A --> S["感測器輸出模型"]
  S --> y
  X[狀態估計 xhat] --> C
  S --> O["觀測器狀態更新"]
  C --> O
```

### MR3：Kalman 分解視角

```mermaid
flowchart TB
  X[全部狀態空間] --> C[可控子空間]
  X --> U[不可控子空間]
  C --> O[可控且可觀]
  C --> N[可控但不可觀]
  U --> H[不可控但可觀]
  U --> Z[不可控且不可觀]
  O --> G[最小實現候選]
  N --> R[輸出不見此模態]
  H --> R2[輸入不能激發此模態]
  Z --> R3[輸入輸出皆不可見]
```

### MR4：LQR 的設計迴圈

```mermaid
flowchart LR
  A[線性化 A B] --> W[選定 Q R 與量綱]
  W --> ARE[解代數 Riccati 方程]
  ARE --> K[K=R^-1 B^T P]
  K --> CL[A-BK 極點與暫態]
  CL --> U[檢查控制峰值與飽和]
  U --> N[加入噪聲與參數擾動測試]
  N -->|不合規| W
  N -->|合規| D[記錄設計與驗證結果]
```

### MR5：柔性夾爪的壓力—變形—接觸力模型路徑

```mermaid
flowchart TD
  P[閥門命令 u_p] --> V[腔體壓力狀態 p]
  V --> D[膜片形變狀態 q]
  D --> F[接觸力狀態 f]
  P --> Yp[壓力感測器 y_p]
  F --> Yf[力感測器 y_f]
  Yp --> O[狀態估計與能觀性檢查]
  Yf --> O
  O --> K[壓力與力回授控制]
  K --> P
```

## Robotics advanced 實作交付｜Project deliverables

以「單一機械手臂關節＋柔性夾爪」作兩個相連但不同的工作點模型。先量測或說明質量、阻尼、剛度、壓力時間常數與感測器尺度，再列出 `A,B,C,D` 和狀態單位。對每個模型計算特徵值、`Mc`、`Mo` 及最小奇異值；如秩不足，解釋不可控／不可觀模態的物理意義。

再比較極點配置、LQR 與觀測器設計。交付可執行 Python、未飽和和限幅下的時域圖、控制峰值、感測噪聲測試，以及連續與離散模型的差異。建議以 `Ts=0.01 s` 作初始模擬設定，不把它視為任何硬體的既定取樣率。報告必須說明模型參數來源與單位。

## References

[1]: https://www.ee.cuhk.edu.hk/en-gb/curriculum/msc-programme/course-list/19-curriculum/mphil-phd-programme "CUHK ENGG5403 Linear System Theory and Design course description"
[2]: https://doi.org/10.1109/TAC.1960.1102563 "Rudolf E. Kalman, On the General Theory of Control Systems, 1960"
[3]: https://ocw.mit.edu/courses/16-30-feedback-control-systems-fall-2010/4bebd71d575bdde1384713e9efb400cc_MIT16_30F10_lec10.pdf "MIT OCW 16.30 Feedback Control Systems, Topic 10: Controllability, 2010"
[4]: https://ocw.mit.edu/courses/6-241j-dynamic-systems-and-control-spring-2011/2f03f88e1a714f3ccdb0b7b3f05a2c55_MIT6_241JS11_chap24.pdf "Mohammed Dahleh, Munther A. Dahleh, and George Verghese, Dynamic Systems and Control, Chapter 24: Observability"
[5]: https://ee363.stanford.edu/lectures/018_clqr.pdf "Sanjay Lall, Stanford EE363: Continuous-Time Linear Quadratic Regulator"
