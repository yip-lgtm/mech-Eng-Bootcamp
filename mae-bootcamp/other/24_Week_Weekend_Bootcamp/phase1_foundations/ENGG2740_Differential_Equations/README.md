# ENGG2740 Differential Equations for Engineers

**Phase 1 foundations · Priority: ★★★ · 課程代碼：ENGG2740**

本指南把微分方程連接到工程模型的分類、初值與邊值問題、線性常係數 ODE、Fourier 級數和基本 PDE。CUHK 的課程頁把 ENGG2740/ESTR2016 列為 2-unit 本科課程，概述明列微分方程分類、線性 ODE、Fourier 級數與 PDE；排修及當年度細節應以院系公告為準。[1]

本指南的工程主線是質量—彈簧—阻尼器與一維熱傳。每次求解都要先寫清變數、單位、初始／邊界條件，再判斷解析式是否足夠。MIT OCW 的差分方程課程將數值方法、Laplace transform、Fourier series 與 PDE 分作學習單元，可作為本指南的練習補充。[2] [3]

## 5MM｜Five mental models / 五個核心心智模型

### 1. 微分方程是狀態變化的局部規則

對質量為 `m`、位移為 `x(t)` 的單自由度系統，Newton 第二定律給出 `m x'' + c x' + k x = F(t)`。若 `m=2 kg`、`c=6 N·s/m`、`k=8 N/m`，則每一項單位皆為 N；在 `F=0` 時，初值 `x(0)=0.10 m`、`x'(0)=0` 指定一條特定運動，而非只指定方程。[1]

An ODE gives a local rule for state change. In the mass–spring–damper model, `m x'' + c x' + k x = F(t)` follows from force balance. With `m=2 kg`, `c=6 N·s/m`, and `k=8 N/m`, every term has units of newtons; initial values select one trajectory.

### 2. 線性結構帶來疊加，但只在假設成立時有效

線性算子 `L[x]=m x''+c x'+kx` 滿足 `L[a x₁+b x₂]=aL[x₁]+bL[x₂]`。因此零輸入響應與外力響應可以相加。若阻力改成 `c x' + q|x'|x'`，便失去線性疊加；平衡點與穩定性仍可分析，但不能套用線性通解直接相加。Euler（1748）在《Introductio in analysin infinitorum》中系統處理指數函數與微分方程方法的發展，原書資訊可由 [Euler Archive](https://scholarlycommons.pacific.edu/euler-works/) 查閱。[4]

Linearity permits superposition only when the governing operator and conditions are linear. A quadratic drag term `q|x'|x'` breaks that property. Euler's 1748 work is a primary historical reference for the development of analysis and differential-equation methods.[4]

### 3. 特徵根編碼自由響應的時間尺度與形狀

對 `m x''+c x'+kx=0`，特徵式為 `m r²+c r+k=0`。上述數值給出 `2r²+6r+8=0`，所以 `r=-1.5±1.3229i s⁻¹`，解呈衰減振盪，振幅包絡按 `e^{-1.5t}` 衰減。根的實部、虛部各自對應衰減率與角頻率；它們不是抽象代數答案，而是可與量測比較的動態指標。

For a constant-coefficient linear ODE, characteristic roots encode decay or growth and oscillation. Here `r=-1.5±1.3229i s⁻¹`, so the free response oscillates with an exponentially decaying envelope.

### 4. 邊界條件與初始條件決定不同的物理問題

初值問題（IVP）在時間起點給 `x(0), x'(0)`，求未來響應；邊值問題（BVP）在空間區間兩端給條件，例如桿兩端固定 `u(0)=u(L)=0`。熱方程 `u_t=αu_{xx}` 還需要初始溫度分布和空間邊界條件。缺條件通常代表問題未封閉；條件過多或互相衝突則可能無解。

An IVP specifies a state at an initial time. A BVP specifies conditions at spatial boundaries. The heat equation needs both an initial temperature profile and boundary conditions; these are not interchangeable data.

### 5. Fourier 模態把空間耦合拆成可解的時間方程

對長 `L`、兩端維持零溫度的均勻細桿，`u_t=αu_{xx}` 的分離解包含 `sin(nπx/L)e^{-α(nπ/L)²t}`。第 `n` 模態衰減率為 `α(nπ/L)²`；若 `α=1.0×10⁻⁵ m²/s`、`L=0.50 m`，基頻率衰減率為 `3.95×10⁻⁴ s⁻¹`。Fourier 於 1822 年出版《Théorie analytique de la chaleur》，以熱傳問題推進三角級數方法。[5]

Fourier modes turn a spatial PDE into independent temporal decay laws. For a rod with `α=1.0×10⁻⁵ m²/s` and `L=0.50 m`, the first-mode decay rate is `α(π/L)²=3.95×10⁻⁴ s⁻¹`. Fourier's 1822 *Théorie analytique de la chaleur* is the historical source for this heat-and-series connection.[5]

## 3DG｜Three productive disagreements / 三個有根據的取捨

### 1. 解析解優先，還是數值解優先？

**解析優先**：封閉形式能直接呈現參數如何影響衰減、共振或穩態，也方便檢查量綱與極限。線性、常係數、簡單激勵時，先求解析基準最有效。

**數值優先**：真實幾何、非線性接觸、變係數及複雜輸入通常沒有初等閉式解。MIT OCW 將 Euler 法作為數值近似入門，並明確指出許多方程須靠數值法求近似解。[2]

**本課判準**：先找可解的基準解，之後用數值法處理不可解析的部分；以步長收斂、守恆或已知極限核對結果。Runge–Kutta 方法的早期發展可追溯至 Carl Runge 1895、Wilhelm Kutta 1901；Butcher 的歷史回顧詳述其沿革與階數理論。[6]

### 2. Fourier 分離變數是物理洞見，還是計算工具？

**物理解讀**：每個正弦模態代表一種空間形狀及其獨立衰減率，能說明細節尺度愈短，熱擴散消除愈快。

**計算解讀**：若初始形狀不規則，Fourier 係數把它展成可逐項演化的模態和；截斷後仍須檢查誤差及邊界相容性。MIT 的本科單元把 Fourier series、PDE 與熱方程並列為進階單元內容。[3]

**本課判準**：先用單模態建立物理直覺，再用多模態處理初始場；不要把截斷級數誤當精確解。

### 3. 顯式方法容易理解，還是隱式方法更實用？

**顯式立場**：每步只用已知狀態計算，例如 Euler；程式直觀，非剛性問題成本低。

**隱式立場**：遇到剛性衰減模態時，顯式法可能被穩定性限制迫使使用極小步長。Butcher 的回顧說明隱式 Runge–Kutta 法及 A-stability 在剛性方程上的角色。[6]

**本課判準**：以時間步長減半做穩定性與收斂檢查；若解的物理時間尺度與穩定步長差距很大，改測試適合剛性問題的方法，並報告容差、步數和誤差。

## 10Q｜Questions that test understanding / 十個深度問題

1. **分類**：`y''+t y=sin(t)` 是幾階、線性或非線性、ODE 或 PDE？答案：二階線性非齊次 ODE，因未知函數只依賴 `t`，且 `y` 與其導數只以一次方出現。
2. **條件**：為何 `x''+4x=0` 的通解仍不是唯一運動？答案：通解 `C₁cos2t+C₂sin2t` 有兩個自由常數；需兩個獨立初值決定常數。
3. **阻尼**：對 `m=1 kg, c=4 N·s/m, k=4 N/m`，系統屬何種阻尼？答案：判別式 `c²−4mk=0`，臨界阻尼。
4. **穩態與暫態**：`x''+2x'+5x=3cos(2t)` 的穩態振幅為何？答案：頻率響應振幅 `3/√((5−4)²+(4)²)=3/√17≈0.728 m`（若右側力以 N、質量係數為 1 kg）。
5. **Laplace**：何時用 Laplace transform 比直接解更方便？答案：初值明確且輸入包含階躍、脈衝或分段訊號時，微分轉成代數式，初值自然進入變換方程；MIT OCW 將其列為獨立教學單元。[3]
6. **Fourier**：為什麼固定端熱桿選正弦基底？答案：`sin(nπx/L)` 在 `x=0,L` 為零，逐項滿足固定溫度邊界。
7. **PDE**：`u_t=αu_{xx}` 中 `α` 的單位為何？答案：`m²/s`，使 `u_t` 與 `αu_{xx}` 單位一致。
8. **數值誤差**：Euler 法步長減半後，總誤差通常如何改變？答案：在解平滑且固定終點的典型問題，Euler 全域誤差為一階，步長減半約使誤差減半；這不是對所有非光滑問題的保證。[2]
9. **非線性**：機械臂模型中 `sin θ`、庫侖摩擦 `sign(θ̇)` 或 `θ̇²` 會造成什麼差異？答案：這些項使原方程非線性或分段非光滑，疊加原理失效，通常需數值積分或局部線性化。
10. **穩定性**：`x'=Ax` 的特徵值如何連到漸近穩定？答案：有限維線性自治系統若所有特徵值實部皆負，平衡點漸近穩定；存在正實部則不穩定，純虛軸情況需檢查 Jordan 結構。

## 5DD｜Five deep dives / 五段中英對照深讀

### DD1. 從力平衡到狀態空間

**English.** For a translational mass, Newton's law gives `m x''=ΣF`. A spring contributes `−kx`, a viscous damper contributes `−cx'`, and an applied force contributes `F(t)`. Dividing by `m` produces a second-order ODE. Defining `z₁=x` and `z₂=x'` converts it to `z₁'=z₂`, `z₂'=(F−cz₂−kz₁)/m`. The state form is useful for simulation and feedback design because position and velocity appear as explicit states.

**中文。** 平移質量遵守 `m x''=ΣF`。彈簧力為 `−kx`，黏性阻尼力為 `−cx'`，外力為 `F(t)`。除以質量得到二階 ODE。令 `z₁=x`、`z₂=x'`，可寫成 `z₁'=z₂`、`z₂'=(F−cz₂−kz₁)/m`。狀態形式把位置與速度明確列出，適合模擬及控制設計。

### DD2. 線性解、特徵根與阻尼

**English.** The homogeneous equation `m x''+c x'+kx=0` has characteristic polynomial `mr²+cr+k`. With `m=2 kg`, `c=6 N·s/m`, `k=8 N/m`, the roots are `−1.5±1.3229i s⁻¹`. Thus `x=e^{−1.5t}(A cos1.3229t+B sin1.3229t)`. The envelope time constant is `1/1.5=0.667 s`. The damping ratio is `ζ=c/(2√mk)=0.75`, so the system is underdamped.

**中文。** 齊次式 `m x''+c x'+kx=0` 對應特徵多項式 `mr²+cr+k`。取 `m=2 kg`、`c=6 N·s/m`、`k=8 N/m`，根為 `−1.5±1.3229i s⁻¹`。因此 `x=e^{−1.5t}(A cos1.3229t+B sin1.3229t)`，包絡時間常數為 `0.667 s`。阻尼比 `ζ=0.75`，屬欠阻尼。

### DD3. Laplace transform 與初值

**English.** With `X(s)=L{x(t)}`, `L{x'}=sX−x(0)` and `L{x''}=s²X−s x(0)−x'(0)`. For `x''+2x'+5x=0`, `x(0)=1`, `x'(0)=0`, the transformed equation is `(s²+2s+5)X=s+2`. Partial fractions or inverse transformation yields `x=e^{−t}(cos2t+0.5 sin2t)`. The transform is particularly effective when inputs are piecewise or impulsive, as shown in MIT OCW's Laplace unit.[3]

**中文。** 設 `X(s)=L{x(t)}`，則 `L{x'}=sX−x(0)`、`L{x''}=s²X−s x(0)−x'(0)`。對 `x''+2x'+5x=0`、`x(0)=1`、`x'(0)=0`，變換後 `(s²+2s+5)X=s+2`，反變換得 `x=e^{−t}(cos2t+0.5 sin2t)`。輸入為分段訊號或脈衝時，此法尤其方便。[3]

### DD4. Fourier 分離與熱方程

**English.** For `u_t=αu_{xx}` on `0<x<L`, with `u(0,t)=u(L,t)=0`, separation `u=X(x)T(t)` gives `T'/(αT)=X''/X=−λ`. The boundary conditions allow `λₙ=(nπ/L)²` and `Xₙ=sin(nπx/L)`. Each temperature mode decays as `exp[−α(nπ/L)²t]`. For initial field `u(x,0)=100 sin(πx/L) °C`, the exact solution is `100 sin(πx/L) exp[−απ²t/L²] °C`.

**中文。** 在 `0<x<L` 上解 `u_t=αu_{xx}`，並設 `u(0,t)=u(L,t)=0`。令 `u=X(x)T(t)`，可得 `T'/(αT)=X''/X=−λ`。邊界條件導出 `λₙ=(nπ/L)²` 及 `Xₙ=sin(nπx/L)`。各溫度模態按 `exp[−α(nπ/L)²t]` 衰減。若初始場為 `100 sin(πx/L) °C`，精確解為 `100 sin(πx/L) exp[−απ²t/L²] °C`。

### DD5. 數值積分不是黑箱

**English.** Explicit Euler advances `y_{n+1}=y_n+h f(t_n,y_n)`. Its simplicity hides truncation and stability limits. For `y'=-2y`, `y(0)=1`, exact value at `t=1` is `e^{-2}=0.135335`. Euler with `h=0.1` gives `0.107374`; the error is about `0.02796`. Classical RK4 uses four slope samples per step and has fourth-order global accuracy on smooth problems; Butcher's historical survey traces the method family to Runge's 1895 and Kutta's 1901 contributions.[6]

**中文。** 顯式 Euler 用 `y_{n+1}=y_n+h f(t_n,y_n)` 前進。公式簡單，但有截斷誤差與穩定步長限制。對 `y'=-2y`、`y(0)=1`，`t=1` 精確值為 `e^{-2}=0.135335`；步長 `h=0.1` 的 Euler 結果為 `0.107374`，誤差約 `0.02796`。經典 RK4 每步取四個斜率，對平滑問題有四階全域精度；Butcher 回顧 Runge 1895 與 Kutta 1901 的方法發展。[6]

## 10SL｜Ten worked solutions / 十個完整解題與可執行 Python

以下每段程式可獨立以 Python 3 執行，只用標準函式庫。解析數值以浮點近似呈現。

### SL1. 一階可分離方程

解 `y'=−2y`、`y(0)=3`。分離得 `dy/y=−2dt`，所以 `y=3e^{−2t}`；`y(1)=0.406006`。

```python
import math
y0, t = 3.0, 1.0
value = y0 * math.exp(-2.0 * t)
print(f"y(1)={value:.6f}")
assert abs(value - 0.406006) < 1e-6
```

### SL2. 一階線性方程與積分因子

解 `y'+2y=4`、`y(0)=0`。積分因子 `e^{2t}` 得 `y=2(1−e^{−2t})`，所以 `y(1)=1.729329`。

```python
import math
y = 2.0 * (1.0 - math.exp(-2.0))
print(f"y(1)={y:.6f}")
assert abs(y - 1.729329) < 1e-6
```

### SL3. 二階常係數齊次方程

解 `x''+4x=0`、`x(0)=0.1 m`、`x'(0)=0`。通解 `x=A cos2t+B sin2t`，初值給 `A=0.1, B=0`；`x(1)=−0.041615 m`。

```python
import math
x = 0.1 * math.cos(2.0)
print(f"x(1)={x:.6f} m")
assert abs(x - (-0.041615) ) < 1e-6
```

### SL4. 阻尼自由振動

使用 DD2 的參數和初值 `x(0)=0.1 m, x'(0)=0`。由通解得 `A=0.1`、`B=(1.5/1.322876)A`；在 `t=1 s` 位移約 `0.03000 m`。

```python
import math
alpha, omega, x0, t = 1.5, math.sqrt(1.75), 0.1, 1.0
B = alpha * x0 / omega
x = math.exp(-alpha*t) * (x0*math.cos(omega*t) + B*math.sin(omega*t))
print(f"x(1)={x:.6f} m")
assert abs(x - 0.030002) < 2e-5
```

### SL5. 正弦外力穩態響應

對 `x''+2x'+5x=3cos2t`，試 `x_p=A cos2t+B sin2t`。係數方程給 `A=3/17`、`B=12/17`，振幅 `3/√17=0.727607`。

```python
import math
A, B = 3.0/17.0, 12.0/17.0
amplitude = math.hypot(A, B)
print(f"A={A:.6f}, B={B:.6f}, amplitude={amplitude:.6f}")
assert abs(amplitude - 3/math.sqrt(17)) < 1e-12
```

### SL6. Laplace 變換帶初值

解 `x''+2x'+5x=0`、`x(0)=1`、`x'(0)=0`。`X(s)=(s+2)/(s²+2s+5)`，反變換 `x=e^{−t}(cos2t+0.5sin2t)`。

```python
import math
def x(t):
    return math.exp(-t) * (math.cos(2*t) + 0.5*math.sin(2*t))
print(f"x(0)={x(0):.6f}, x(1)={x(1):.6f}")
assert abs(x(0)-1.0) < 1e-12
```

### SL7. Euler 法一步與終點誤差

對 `y'=−2y`、`y(0)=1`，取 `h=0.1` 共 10 步，得到 `y₁₀=0.107374`；精確值 `0.135335`。誤差來自每步以起點斜率近似整段變化。

```python
import math
y, h = 1.0, 0.1
for _ in range(10):
    y += h * (-2.0*y)
exact = math.exp(-2.0)
print(f"Euler={y:.6f}, exact={exact:.6f}, abs_error={abs(y-exact):.6f}")
assert abs(y - 0.1073741824) < 1e-12
```

### SL8. 經典 RK4 積分

將相同方程以 RK4、步長 `0.1` 積分；近似值為 `0.135340`，誤差約 `4.5×10⁻⁶`。

```python
import math
def f(t, y): return -2.0*y
y, t, h = 1.0, 0.0, 0.1
for _ in range(10):
    k1 = f(t, y)
    k2 = f(t+h/2, y+h*k1/2)
    k3 = f(t+h/2, y+h*k2/2)
    k4 = f(t+h, y+h*k3)
    y += h*(k1+2*k2+2*k3+k4)/6
    t += h
print(f"RK4={y:.8f}, exact={math.exp(-2):.8f}")
assert abs(y-math.exp(-2)) < 1e-5
```

### SL9. 熱桿第一 Fourier 模態

取 `α=10⁻⁵ m²/s`、`L=0.5 m`，初始溫度 `u=100sin(πx/L) °C`。在中心位置及 `t=600 s`，`u=100e^{−απ²t/L²}=78.91 °C`（約）。

```python
import math
alpha, L, t = 1e-5, 0.5, 600.0
center_temperature = 100.0 * math.exp(-alpha*(math.pi/L)**2*t)
print(f"u(L/2, 600 s)={center_temperature:.2f} C")
assert 78.8 < center_temperature < 79.0
```

### SL10. 由狀態矩陣求線性穩定性

系統 `z'=Az`，其中 `A=[[0,1],[-4,-2]] s⁻¹` 的特徵值為 `−1±√3 i`？計算判別式 `(-2)²−16=−12`，故根為 `−1±√3 i`，實部負，原點漸近穩定。

```python
import cmath
# Characteristic equation: lambda^2 + 2 lambda + 4 = 0
roots = [(-2 + cmath.sqrt(4-16))/2, (-2 - cmath.sqrt(4-16))/2]
print("eigenvalues:", roots)
assert all(root.real < 0 for root in roots)
```

## 5MR｜Five course-specific diagrams / 五張本課專屬圖

### 1. 工程建模到 ODE

```mermaid
flowchart LR
    A["Free-body diagram"] --> B["Force balance: m x'' = sum F"]
    B --> C["Choose sign convention"]
    C --> D["Form ODE: m x'' + c x' + k x = F(t)"]
    D --> E["Attach x(0), x'(0)"]
    E --> F["Predict displacement and velocity"]
    F --> G["Check units and measured response"]
```

### 2. 依方程性質選解法

```mermaid
flowchart TD
    A["Given differential equation"] --> B{ODE or PDE?}
    B -->|ODE| C{Linear with constant coefficients?}
    C -->|Yes| D["Characteristic roots"]
    C -->|Forced with initial data| E["Laplace transform"]
    C -->|No or complex model| F["Numerical IVP solver"]
    B -->|PDE| G{Simple geometry and separable BCs?}
    G -->|Yes| H["Separation of variables and Fourier modes"]
    G -->|No| I["Discretization and numerical PDE method"]
```

### 3. 阻尼二階系統相圖判讀

```mermaid
flowchart LR
    A["Characteristic roots"] --> B{Discriminant c^2 - 4mk}
    B -->|Positive| C["Two real roots: overdamped"]
    B -->|Zero| D["Repeated root: critical damping"]
    B -->|Negative| E["Complex pair: underdamped"]
    C --> F["Return without oscillation"]
    D --> F
    E --> G["Decaying oscillation if c > 0"]
```

### 4. 熱方程的 Fourier 模態分解

```mermaid
flowchart TD
    A["Initial temperature u(x,0)"] --> B["Project onto sin(n pi x/L)"]
    B --> C["Fourier coefficients b_n"]
    C --> D["Mode n decays as exp(-alpha (n pi/L)^2 t)"]
    D --> E["Sum modes to reconstruct u(x,t)"]
    E --> F["Check u(0,t)=u(L,t)=0"]
```

### 5. 數值結果的可信度檢查

```mermaid
flowchart LR
    A["Choose solver and tolerances"] --> B["Compute solution"]
    B --> C["Halve time step or tighten tolerance"]
    C --> D{Output converges?}
    D -->|No| E["Inspect stability, units, coding, model"]
    E --> A
    D -->|Yes| F["Compare analytic limit or conservation law"]
    F --> G["Report method, step, error and units"]
```

## Practice and completion / 練習與完成條件

完成後應能分類常微分與偏微分方程，從物理定律建立狀態模型，解一階線性與二階常係數 ODE，使用初值條件求唯一響應，解讀特徵值與阻尼，並以分離變數連接 Fourier 模態與簡單熱方程。這些範圍對應 CUHK 官方課程概述列出的 ODE、Fourier series 與 PDE 主題。[1]

- [ ] 手算一題一階線性 ODE，並代回原式檢查。
- [ ] 解一題阻尼自由振動，標示根、阻尼比與單位。
- [ ] 用 Laplace 處理含階躍輸入的初值問題。
- [ ] 以至少兩個 Fourier 模態近似非正弦初始溫度。
- [ ] 對一題 ODE 比較 Euler 與 RK4，報告終點誤差及步長依賴。
- [ ] 把此課程連到機械臂關節的慣量—阻尼—剛度模型，並指出模型線性化的工作點。

## References

[1]: https://www.ie.cuhk.edu.hk/courses/engg2740-estr2016-differential-equations-for-engineers/ "CUHK ENGG2740/ESTR2016 course description"
[2]: https://ocw.mit.edu/courses/18-03sc-differential-equations-fall-2011/pages/unit-i-first-order-differential-equations/numerical-methods/ "MIT OCW numerical methods"
[3]: https://ocw.mit.edu/courses/18-03sc-differential-equations-fall-2011/pages/unit-iii-fourier-series-and-laplace-transform/laplace-transform-basics/ "MIT OCW Laplace transform basics"
[4]: https://scholarlycommons.pacific.edu/euler-works/ "Euler Archive: Leonhard Euler's works"
[5]: https://archive.org/details/thorieanalytiq00four "Joseph Fourier, Théorie analytique de la chaleur, 1822"
[6]: https://doi.org/10.1016/0168-9274(95)00108-5 "J. C. Butcher, A history of Runge-Kutta methods, 1996"
[7]: https://ocw.mit.edu/courses/es-1803-differential-equations-spring-2024/pages/unit-4-impulses-fourier-series-partial-differential-equations/ "MIT OCW Fourier series and PDE unit, Spring 2024"
