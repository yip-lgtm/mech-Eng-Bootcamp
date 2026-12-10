# ENGG2720 Complex Variables for Engineers

**Phase 1 · Foundations · Priority: ★★**  
**課程定位 / Course role:** CUHK ENGG2720／ESTR2014「Complex Variables for Engineers」涵蓋複數、複微分、解析函數與 Cauchy–Riemann 方程、基本複函數、複積分、級數及留數積分。官方課程成果要求學生掌握複分析基礎，並辨認可用解析方法表達和解決的工程問題。[1]  
本指南以複平面、解析性、積分定理、級數與留數、保角映射為主線；另用工程情境檢查何時模型成立，不把複數運算誤當成完整的物理模型。

**Suggested path / 建議路徑:** 先完成複數幾何及 CR 條件，再處理積分與級數，最後用留數和映射解工程問題。MIT 18.04 的本科講義同樣由複數和解析性進入 Cauchy 定理、調和函數、級數、留數與保角變換。[2]

## 5MM — 五個核心心智模型 / Five mental models

### 1. 複數乘法是旋轉與縮放 / Multiplication means rotation and scaling

寫成極座標時，`z = r e^{iθ}`。乘上 `a = ρe^{iφ}` 會把模長乘以 `ρ`，把角度加上 `φ`。例如 `z=3+4i` 的模長是 `5`、幅角為 `atan2(4,3)=0.9273 rad`；乘以 `e^{iπ/6}` 後模長仍是 `5`，角度變為 `1.4509 rad`。這是相量、平面旋轉與二維線性映射的幾何底層。Euler 在 1748 年出版《Introductio in analysin infinitorum》，以指數函數等分析概念建立重要框架；其書目年份由 University of the Pacific 的 Euler Archive 記錄。[3] Cauchy 於 1825 年發表複變函數積分論文；Riemann 的複變函數博士論文完成於 1851 年。[8] [9] 工程上仍須保留實際頻率、相位與振幅的單位解讀。

### 2. 複可微是兩個方向導數一致 / Complex differentiability forces directional agreement

若 `f(z)=u(x,y)+iv(x,y)`，沿實方向及虛方向取導數必須給同一個 `f′(z)`。在一階偏導連續時，Cauchy–Riemann 條件為 `u_x=v_y`、`u_y=-v_x`。以 `f(z)=z²` 為例，`u=x²-y²`、`v=2xy`；在 `(x,y)=(1,2)`，`u_x=2=v_y`、`u_y=-4=-v_x`，故 `f′(1+2i)=2+4i`。要留意單點 CR 相等本身不取代定理所需的正則性假設。[4]

### 3. 解析函數把局部資訊傳遍整個區域 / Analyticity propagates local information

解析函數在每個點附近都有收斂 Taylor 級數。若其零點在區域內聚集，恆等定理迫使函數在連通區域內處處為零；因此非零解析函數的零點是孤立的。這種剛性解釋了為何一個圓周上的函數值能決定圓內值（Cauchy 積分公式），也提醒工程師：量測雜訊或模型不解析時，不能不加條件地外推。Cauchy 的積分公式與解析函數的高階導數由課程及權威講義作為核心結果。[2][4]

### 4. 奇點資訊集中在 Laurent 係數 / Singular behavior is encoded by Laurent coefficients

在含孤立奇點的環域，函數有 Laurent 展開 `f(z)=Σ a_n(z-z₀)^n`。留數就是 `a_{-1}`，且正向小圓上的積分為 `2πi a_{-1}`。例：`f(z)=1/[z(z-1)]` 在 `z=0` 的留數為 `-1`，在 `z=1` 的留數為 `1`；包住兩點的逆時針閉路積分為 `0`。NIST DLMF 將 Laurent 係數的積分表示列於 §1.10。[5]

### 5. 保角映射搬運調和邊界值問題 / Conformal maps transport harmonic boundary problems

若 `f` 解析且 `f′(z₀)≠0`，它在 `z₀` 附近保角：局部角度保持，局部尺度乘以 `|f′(z₀)|`。若 `φ=u+iv` 解析，CR 方程推出 `u`、`v` 均滿足 `∇²u=∇²v=0`。例如 `w=z²` 在 `z=1+i` 的導數是 `2+2i`，局部長度倍率 `2√2`，但在 `z=0` 導數為零，不能稱為局部保角。Olver 的講義展示調和函數與保角座標轉換如何用於 Laplace 邊界值問題。[4]

## 3DG — 三項有根據的教學取捨 / Three defensible teaching choices

### 1. 先證明，還是先做工程案例？ / Proof-first or application-first?

**A：先建立嚴謹定理。** 從 CR、Cauchy 定理到留數定理逐步證明，可以清楚看到假設何時被使用，也較不會把公式套錯。Brown 與 Churchill 的工程複變教材、MIT 18.04 的課程順序都保留定理推演。[2][6]

**B：先用流體、電勢或頻域例子建立動機。** MIT 18.04 把二維流體力學及複勢放在調和函數之後，令抽象工具較快連回工程問題。[2] 代價是讀者可能只記得算式而忽略單連通性、解析域和邊界條件。**本指南選擇交錯安排**：每個定理先給適用條件，再給一個帶數值的工程讀法。

### 2. CR 方程應作為檢查器，還是解析性的定義？ / Is CR a test or the definition?

**A：把 CR 當局部檢查器。** 偏導連續且滿足 CR，足以推出複可微；這是高效率的計算入口。[4] **B：從差商方向獨立出發。** 複導數必須對所有接近方向給同一極限，直接呈現複可微遠強於實變可微的原因。兩者不是數學結論相斥，而是證明和教學入口不同；錯誤做法是只在一點代入 CR，就宣稱某鄰域解析。

### 3. 留數法或數值積分，哪個先用？ / Residues or numerical quadrature first?

**A：留數法提供封閉形式與結構。** 若被積函數、閉路和極點條件合適，留數定理把積分化為有限個局部係數。[5][7] **B：數值積分提供可直接檢驗的近似。** 真實工程頻譜常含有限頻帶、離散量測與非理想模型，未必有方便的閉路。選擇依問題而定：解析解用來理解參數依賴，數值法用來驗算或處理無封閉解的模型，不把兩者包裝成互斥陣營。

## 10Q — 由辨識到建模的深度問題 / Ten questions from recognition to modeling

1. 為何 `|z|`、`arg z` 能將複數乘法化成尺度和相位相加？請用 `z=1+i`、`a=2e^{iπ/3}` 算出乘積的模與幅角。
2. 函數 `f(z)=\bar z` 在哪些點滿足 CR？為何它仍不會在任何開集上解析？
3. 由 CR 方程推導 `u_xx+u_yy=0`，並指出推導所需的二階光滑條件。
4. `∮_C dz/z` 在單位圓逆時針時為何是 `2πi`，順時針又為何變號？
5. 對 `f(z)=e^z/z²`，求 `z=0` 的留數。請從 Taylor 展開取出 `z^{-1}` 項，而非只報答案。
6. `f(z)=1/(z²+1)` 在 `z=±i` 的留數各是多少？半徑 `2` 的逆時針圓積分是多少？
7. `∮_C f′(z)/f(z) dz` 何時可用來計算零點數？若 `f` 同時有極點，計數如何改變？
8. `w=z²` 對哪些點局部保角？沿 `z=1+i` 的小線段長度倍率是多少？
9. 複勢 `W=φ+iψ` 如何同時表達二維無旋、不可壓流的速度勢與流函數？至少列出一個成立假設。
10. 一個頻域工程模型有極點 `s=-2±3i`。它們對應的自然衰減率與振盪角頻率為何？若採用 `e^{st}` 慣例，如何判斷穩定性？

## 5DD — 五個深度講解 / Five deep dives

### DD1. CR 條件與調和共軛 / Cauchy–Riemann equations and harmonic conjugates

**English.** Let `f=u+iv` be analytic with continuous second partial derivatives. The Cauchy–Riemann equations give `u_x=v_y` and `u_y=-v_x`. Differentiate the first by `x` and the second by `y`: `u_xx=v_yx` and `u_yy=-v_xy`. Equality of mixed partials yields `u_xx+u_yy=0`. Interchanging the roles of `u` and `v` gives the same Laplace equation for `v`. Thus an analytic potential has a harmonic conjugate locally; a globally single-valued conjugate can require domain conditions. For `f=z²`, `u=x²-y²` and `v=2xy`; both Laplacians are zero.

**中文。** 設 `f=u+iv` 解析且二階偏導連續。CR 方程為 `u_x=v_y`、`u_y=-v_x`。第一式對 `x` 微分得 `u_xx=v_yx`，第二式對 `y` 微分得 `u_yy=-v_xy`。混合偏導相等，所以 `u_xx+u_yy=0`。交換 `u,v` 也得 `v_xx+v_yy=0`。因此解析函數的實部與虛部都是調和函數；全域單值的調和共軛仍受區域拓撲限制。以 `z²` 為例，`u=x²-y²`、`v=2xy`，兩者 Laplacian 都為零。[4]

### DD2. Cauchy 公式把邊界變成內部資訊 / Cauchy’s formula turns boundary data into interior values

**English.** If `f` is analytic on and inside a positively oriented simple contour `C`, then `f(a)=(1/2πi)∮_C f(z)/(z-a) dz` for `a` inside `C`. Differentiation gives `f⁽ⁿ⁾(a)=n!/(2πi)∮_C f(z)/(z-a)ⁿ⁺¹ dz`. The result explains analytic rigidity: nearby values and derivatives are not independently adjustable. It also gives error-sensitive estimates through the contour distance. The hypotheses matter: a pole on or inside `C` invalidates the direct formula unless the singular contribution is handled separately. MIT’s course places the Cauchy integral formula after Cauchy’s theorem.[2]

**中文。** 若 `f` 在正向簡單閉曲線 `C` 及其內部解析，且 `a` 位於內部，則 `f(a)=(1/2πi)∮_C f(z)/(z-a) dz`。微分後得到 `f⁽ⁿ⁾(a)=n!/(2πi)∮_C f(z)/(z-a)ⁿ⁺¹ dz`。邊界值因此約束內部值和導數，這是解析函數剛性的來源之一。若閉路上或內部有極點，不能直接套用此式，必須先分離奇點貢獻。MIT 課程在 Cauchy 定理後安排積分公式。[2]

### DD3. 留數是局部係數，積分是全域總和 / A residue is local; the contour integral is global

**English.** For isolated singularities `a_k` inside a positively oriented contour, `∮_C f(z)dz=2πi Σ Res(f,a_k)`. The coefficient form matters: for a simple pole `a`, `Res(f,a)=lim_{z→a}(z-a)f(z)`; for a pole of order `m`, `Res(f,a)=(1/(m-1)!) lim_{z→a} d^{m-1}/dz^{m-1}[(z-a)^m f(z)]`. Example: `f(z)=1/(z²+1)` has residues `1/(2i)` at `i` and `-1/(2i)` at `-i`. A radius-2 circle encloses both, so its integral is `2πi(0)=0`. NIST records Laurent coefficients and MIT develops the residue theorem and definite-integral applications.[5][7]

**中文。** 若正向閉路內有孤立奇點 `a_k`，則 `∮_C f(z)dz=2πi Σ Res(f,a_k)`。簡單極點的留數為 `lim_{z→a}(z-a)f(z)`；`m` 階極點則可用 `Res(f,a)=(1/(m-1)!) lim_{z→a} d^{m-1}/dz^{m-1}[(z-a)^m f(z)]`。例如 `1/(z²+1)` 在 `i` 和 `-i` 的留數分別為 `1/(2i)` 和 `-1/(2i)`。半徑 2 圓同時包住兩極點，留數和為零，因此積分為零。[5][7]

### DD4. 保角不是處處可逆 / Conformality is local, not automatic everywhere

**English.** An analytic map is conformal at points where `f′(z)≠0`; its differential is multiplication by the complex number `f′(z)`, a rotation combined with uniform local scaling. For `f(z)=z²`, `f′(z)=2z`. At `z=1+i`, the scale is `|2+2i|=2√2`; at `z=0`, the derivative vanishes and local angles need not be preserved. A map can also fail global one-to-one behavior even when locally conformal. For instance, `z²` maps distinct points `z` and `-z` to the same image. Conformal mapping can simplify planar Laplace problems, but boundary conditions must be transformed with the map.[4]

**中文。** 解析映射只在 `f′(z)≠0` 的點保角。微分等同乘上 `f′(z)`，也就是旋轉加上均勻局部縮放。對 `f(z)=z²`，`f′(z)=2z`；在 `1+i` 處倍率為 `|2+2i|=2√2`，在原點導數為零，不保證角度保持。局部保角也不代表全域一對一，因為 `z` 與 `-z` 的平方相同。用映射簡化平面 Laplace 問題時，邊界條件也必須跟著轉換。[4]

### DD5. 複頻率連接穩定性與振盪 / Complex frequency links stability and oscillation

**English.** Under the convention `x(t)=Re{X e^{st}}`, a pole `s=σ+iω` contributes a mode proportional to `e^{σt}` with oscillation angular frequency `|ω| rad/s`. A pole pair `-2±3i s⁻¹` gives an envelope `e^{-2t}` and frequency `3 rad/s` (about `0.477 Hz`). Since the real part is negative, this mode decays. This interpretation assumes a linear time-invariant model and the stated exponential convention; another Fourier sign convention changes signs in intermediate formulas. Complex analysis supplies tools for poles and transforms, while physical stability conclusions still depend on the system model and pole locations.[1][2]

**中文。** 採用 `x(t)=Re{X e^{st}}` 慣例時，極點 `s=σ+iω` 對應包絡 `e^{σt}`，振盪角頻率為 `|ω| rad/s`。極點 `-2±3i s⁻¹` 對應衰減包絡 `e^{-2t}`，角頻率 `3 rad/s`，即約 `0.477 Hz`。實部為負，故此模態衰減。這個判讀假設線性時不變模型並固定了指數慣例；改用不同 Fourier 符號時，中間式的正負號會改變。複分析提供極點與變換工具，穩定性仍由實際模型及極點位置決定。[1][2]

## 10SL — 十個完整解答與可執行 Python / Ten worked solutions with executable Python

以下每段程式皆可獨立用 `python3` 執行。`cmath` 的角度單位為弧度。

### SL1. 極式乘法 / Polar multiplication

`(1+i)(2e^{iπ/3})` 的模長是 `2√2`，幅角為 `π/4+π/3=7π/12`。

```python
import cmath, math
z = 1 + 1j
a = 2 * cmath.exp(1j * math.pi / 3)
w = z * a
assert abs(abs(w) - 2 * math.sqrt(2)) < 1e-12
assert abs(cmath.phase(w) - 7 * math.pi / 12) < 1e-12
print(f"w={w.real:.6f}{w.imag:+.6f}j, |w|={abs(w):.6f}, arg={cmath.phase(w):.6f}")
```

### SL2. 用 CR 條件驗證平方函數 / Check CR for the square map

`u=x²-y²`、`v=2xy`，且 `f′(z)=2z`。在 `(1,2)` 得 `2+4i`。

```python
x, y = 1.0, 2.0
ux, uy = 2*x, -2*y
vx, vy = 2*y, 2*x
assert ux == vy and uy == -vx
print("CR holds; f'(1+2i) =", complex(2*x, 2*y))
```

### SL3. 調和函數及其共軛 / A harmonic conjugate

`u=x²-y²` 的共軛可取 `v=2xy`，兩者的 Laplacian 都是零。

```python
# Second derivatives are constants for u=x^2-y^2 and v=2xy.
u_laplacian = 2 + (-2)
v_laplacian = 0 + 0
assert u_laplacian == v_laplacian == 0
print("Both Laplacians:", u_laplacian, v_laplacian)
```

### SL4. 單位圓積分 / Unit-circle integral

參數化 `z=e^{it}`，`dz=ie^{it}dt`，所以 `∮ dz/z=∫₀²π i dt=2πi`。

```python
import cmath, math
n = 20000
dt = 2 * math.pi / n
integral = sum((1 / cmath.exp(1j*t)) * (1j*cmath.exp(1j*t)) * dt
               for t in ((k + 0.5) * dt for k in range(n)))
assert abs(integral - 2j*math.pi) < 1e-10
print(integral)
```

### SL5. Laurent 係數求 `e^z/z²` 的留數 / Extract the residue

`e^z/z²=z⁻²+z⁻¹+1/2+…`，所以留數為 `1`。

```python
import math
# exp(z) = sum z^n/n!; division by z^2 makes z^-1 come from n=1.
residue = 1 / math.factorial(1)
assert residue == 1
print("Res(exp(z)/z^2, 0) =", residue)
```

### SL6. 兩個簡單極點 / Two simple poles

`1/(z²+1)` 在 `±i` 的留數相反，半徑 2 逆時針積分因此為零。

```python
import cmath, math
poles = [1j, -1j]
residues = [1/(2*p) for p in poles]  # derivative of z^2+1 is 2z
integral = 2j * math.pi * sum(residues)
assert abs(integral) < 1e-12
print("residues:", residues, "integral:", integral)
```

### SL7. Argument principle 計數 / Count zeros with the argument principle

多項式 `p(z)=z³-1/8` 的三個零點皆在半徑 `1/2` 圓內且無極點；單位圓上無零點，因此 `1/(2πi)∮p′/p dz=3`。

```python
import cmath, math
n = 30000
dt = 2 * math.pi / n
acc = 0j
for k in range(n):
    t = (k + 0.5) * dt
    z = cmath.exp(1j*t)
    p = z**3 - 0.125
    dp = 3*z**2
    acc += (dp/p) * (1j*z) * dt
count = acc / (2j*math.pi)
assert abs(count.real - 3) < 1e-8 and abs(count.imag) < 1e-8
print("zero count ≈", count)
```

### SL8. 映射局部倍率 / Local scale of a map

對 `f(z)=z²`，在 `1+i` 的導數為 `2+2i`，局部倍率 `2√2`。

```python
z = 1 + 1j
derivative = 2*z
scale = abs(derivative)
assert abs(scale - 2*(2**0.5)) < 1e-12
print("f'(1+i)=", derivative, "local scale=", scale)
```

### SL9. 均勻流複勢 / Complex potential of uniform flow

均勻速度 `U=2 m/s` 沿 `x` 方向的複勢為 `W(z)=Uz`；速度勢 `φ=2x`，流函數 `ψ=2y`。

```python
U = 2.0  # m/s
x, y = 1.5, -0.4  # m
W = U * complex(x, y)
phi, psi = W.real, W.imag
assert phi == U*x and psi == U*y
print(f"phi={phi:.1f} m^2/s, psi={psi:.1f} m^2/s")
```

### SL10. 極點轉換為衰減與頻率 / Read a pole pair

`-2±3i s⁻¹` 表示每秒衰減率 `2 s⁻¹`、角頻率 `3 rad/s`，頻率為 `3/(2π) Hz`。

```python
import math
sigma, omega = -2.0, 3.0  # s^-1, rad/s
frequency = abs(omega) / (2*math.pi)
assert sigma < 0 and abs(frequency - 0.4774648293) < 1e-9
print(f"decay rate={-sigma:.1f} 1/s; frequency={frequency:.6f} Hz")
```

## 5MR — 五張 ENGG2720 專屬圖 / Five course-specific diagrams

### 圖 1：從複數到工程問題 / From complex numbers to engineering use

```mermaid
flowchart LR
    A[複數平面 z=x+iy] --> B[極式 r exp i theta]
    B --> C[複函數 w=f z]
    C --> D[解析性與 CR]
    D --> E[積分與級數]
    E --> F[留數與極點]
    D --> G[調和勢函數]
    G --> H[保角映射]
    F --> I[頻域積分與系統模態]
    H --> J[二維 Laplace 邊界值問題]
```

### 圖 2：複可微的方向一致性 / Directional test for complex differentiability

```mermaid
flowchart TD
    A[定義 f=u+iv] --> B[計算 u_x, u_y, v_x, v_y]
    B --> C{CR 成立且偏導連續？}
    C -->|否| D[此條件下不可宣稱複可微]
    C -->|是| E[複可微，f'=u_x+i v_x]
    E --> F{在鄰域每點成立？}
    F -->|是| G[解析函數]
    F -->|否| H[僅局部或單點結論]
    G --> I[可用 Cauchy 定理與冪級數]
```

### 圖 3：留數法解閉路積分 / Residue workflow

```mermaid
flowchart TD
    A[給定 f z 與閉路 C] --> B[確認 C 方向及解析域]
    B --> C[列出 C 內孤立奇點]
    C --> D[分類極點並求 Res]
    D --> E[加總 S=sum Res]
    E --> F[積分=2 pi i S]
    F --> G[用參數化積分或數值結果交叉檢查]
```

### 圖 4：Laurent 級數與奇點分類 / Laurent series and singularity classification

```mermaid
flowchart LR
    A[環域內 Laurent 展開] --> B{負次方項數量}
    B -->|沒有| C[可去奇點]
    B -->|有限個| D[極點，最高負次決定階數]
    B -->|無限多個| E[本性奇點]
    D --> F[z^-1 係數就是留數]
    E --> F
    C --> G[留數為 0]
    F --> H[乘上 2 pi i 得小圓積分]
```

### 圖 5：保角映射搬運 Laplace 問題 / Mapping a Laplace boundary problem

```mermaid
flowchart LR
    A[原域 Omega 的邊界資料 h] --> B[解析映射 w=g z]
    B --> C[確認 g' 不為零及映射一對一]
    C --> D[轉成簡單域 D]
    D --> E[在 D 解 Laplace 方程及邊界值]
    E --> F[逆映射或複合映回 Omega]
    F --> G[核對原域邊界值與單位]
```

## 工程連結與限制 / Engineering connection and limits

複數在交流相量中把正弦穩態運算化成代數；在二維不可壓、無旋流中，解析複勢把速度勢和流函數合在一起；在控制及訊號系統中，複極點顯示衰減率和振盪頻率。這些是不同模型中的複數表示，不能把穩態相量直接當成瞬態訊號，也不能只憑解析性斷言真實流體滿足理想流假設。CUHK 官方學習成果要求的是辨認並建模簡單工程問題，而非取代領域方程與邊界條件。[1]

## References

[1]: https://www.cse.cuhk.edu.hk/wp-content/uploads/academics/ug/Courses/ENGG2720.pdf "CUHK ENGG2720 Course Catalog"
[2]: https://ocw.mit.edu/courses/18-04-complex-variables-with-applications-spring-2018/pages/lecture-notes/ "MIT OpenCourseWare 18.04 Lecture Notes, Spring 2018"
[3]: https://scholarlycommons.pacific.edu/euler-works/101/ "Euler Archive, Introductio in analysin infinitorum, volume 1"
[4]: https://www-users.cse.umn.edu/~olver/ln_/cml.pdf "Peter J. Olver, Complex Analysis and Conformal Mapping"
[5]: https://dlmf.nist.gov/1.10 "NIST Digital Library of Mathematical Functions, Section 1.10"
[6]: https://www.mheducation.com/highered/product/complex-variables-applications-brown-churchill/M9780073383170.html "Brown and Churchill, Complex Variables and Applications, 8th edition"
[7]: https://ocw.mit.edu/courses/18-04-complex-variables-with-applications-spring-2018/resources/mit18_04s18_topic8/ "MIT 18.04 Topic 8: Residue Theorem"
[8]: https://www.cambridge.org/core/books/cauchy-and-the-creation-of-complex-function-theory/1825-memoir-and-associated-articles/6C8BC415C0464913CA4D26DC684DE850 "Frank Smithies, The 1825 memoir and associated articles"
[9]: https://eudml.org/doc/144444 "B. Bernhard Riemann's Dissertation, 1851"
