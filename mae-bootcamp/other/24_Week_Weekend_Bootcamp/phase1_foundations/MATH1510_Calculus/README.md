# MATH1510 Calculus for Engineers

**Phase 1 foundations | Priority: ★★★ | 24-Week Weekend Bootcamp**

本指南對應中大工程學生課程 MATH1510。官方課程大綱涵蓋 functions、limits、continuity、differentiation、applications of differentiation、integration、applications of integration 與 Taylor series；其定位強調工程計算技巧。[1] 本指南按這些主題安排概念、例題和可執行 Python，而不取代當年度課程公告及評核安排。

**歷史脈絡 | Historical anchors.** Isaac Newton’s *Principia* appeared in 1687, and his earlier work helped lay the foundations of differential and integral calculus.[4] Gottfried Wilhelm Leibniz published his differential-calculus paper in 1684 and developed the `d` notation used in modern calculus.[5] Brook Taylor’s *Methodus incrementorum* appeared in 1715 with the expansion now associated with his name.[6] These dates identify influential publications; calculus developed through contributions by multiple mathematicians.

**學習成果 | Learning outcomes.** 完成後，學習者能以函數表示工程量之間的關係；用極限、連續性和導數說明瞬時變化；用定積分表示累積量並正確使用微積分基本定理；解釋線性化及 Taylor 多項式的誤差；選擇符號解或數值近似，並檢查單位、假設和結果。

**建議路徑 | Weekend sequence.** 週 1–2 函數、反函數與三角/指數/對數；週 3–4 極限和連續；週 5–7 導數、鏈式法則與隱函數；週 8–10 導數應用及最佳化；週 11–13 積分、Riemann 和及微積分基本定理；週 14–16 積分應用；週 17–18 Taylor 多項式、誤差與級數。其餘 bootcamp 週次用於整合機械系統專題，不表示 MATH1510 官方課程週次。

## 5MM — 五個核心心智模型

### 1. 函數是帶定義域的工程映射

**Function as a domain-aware engineering map.** A model maps an input to an output only over a stated domain. For a spring in its linear range, Hooke's law is `F(x)=kx`; with `k=120 N/m` and compression `x=0.015 m`, `F=1.8 N`. The unit check is `(N/m)(m)=N`. The linear model is not automatically valid beyond the spring's elastic range.

**函數是有適用範圍的工程映射。** 彈簧在線性範圍可寫成 `F(x)=kx`。若 `k=120 N/m`、壓縮量 `x=0.015 m`，則 `F=1.8 N`。單位相乘為 `(N/m)(m)=N`。超出彈性範圍時，不能假設此線性模型仍成立。

### 2. 導數是局部變化率

**Derivative as local rate.** The derivative is the limit of difference quotients, `f'(a)=lim[h→0](f(a+h)-f(a))/h`. For position `s(t)=2t²+0.5t` metres, `v(t)=s'(t)=4t+0.5 m/s`; at `t=3 s`, `v=12.5 m/s`. Differentiability implies continuity, while continuity alone does not imply differentiability; `|x|` has a corner at zero.

**導數描述局部變化率。** 導數是差商的極限。若位移 `s(t)=2t²+0.5t` 米，速度為 `v(t)=4t+0.5 m/s`；`t=3 s` 時速度是 `12.5 m/s`。可微必連續，但連續未必可微；`|x|` 在零點有尖角。

### 3. 導數規則是局部模型的代數

**Rules encode local composition.** The chain rule follows how a small change propagates through nested mappings: `(f∘g)'(x)=f'(g(x))g'(x)`. For `T(t)=20+5sin(2t)` °C, `dT/dt=10cos(2t)` °C/s. At `t=0.2 s`, the rate is approximately `9.21 °C/s`. Product, quotient and implicit differentiation follow the same local-change logic.

**求導法則表達局部變化的傳遞。** 鏈式法則處理巢狀函數。例中溫度 `T(t)=20+5sin(2t)` 的變化率是 `10cos(2t) °C/s`；在 `0.2 s` 約為 `9.21 °C/s`。乘積、商及隱函數求導亦可從局部變化推導。

### 4. 定積分是帶符號的累積

**Definite integral as signed accumulation.** A Riemann sum adds `f(x_i*)Δx_i`; its limit gives `∫ₐᵇ f(x)dx`. If velocity is `v(t)=3t-2 m/s` from `0` to `2 s`, displacement is `∫₀²(3t-2)dt=2 m`, although part of the motion is in the negative direction. Distance instead integrates `|v|` and equals `10/3 m`.

**定積分累積帶符號的量。** Riemann 和的極限是定積分。速度積分得到位移；若速度曾為負，位移與路程便不同。例中位移為 `2 m`，而路程為 `10/3 m`。

### 5. 近似必須連同誤差使用

**Approximation requires an error statement.** Linearization near `a` is `f(x)≈f(a)+f'(a)(x-a)`. For `sqrt(4.1)`, linearizing `sqrt(x)` at `4` gives `2.025`; the exact value is about `2.024846`. Taylor's theorem bounds the remainder when the next derivative is bounded; numerical output without an error or convergence check is not a complete engineering conclusion.[3]

**近似要附上誤差判斷。** 在 `a` 附近，線性化為 `f(x)≈f(a)+f'(a)(x-a)`。`sqrt(4.1)` 在 `4` 附近的一階近似是 `2.025`，真值約 `2.024846`。若能界定下一階導數，Taylor 定理可限制餘項；單有數值而沒有誤差或收斂檢查，工程結論並不完整。[3]

## 3DG — 三個有根據的取捨

### 1. 直觀先行還是極限定義先行？

**Geometric intuition versus limit-first rigor.** A graph and secant-to-tangent animation help learners interpret a derivative; the limit definition explains exactly what “instantaneous” means and handles corners and discontinuities. For engineering work, use intuition to propose the model, then use the limit definition and theorem conditions to justify it. MATH1510 itself emphasizes computation without extensive theoretical discussion, so proof depth should support rather than displace fluency.[1]

**幾何直觀與極限定義。** 圖像能讓學生看見割線如何趨近切線；極限定義則精確說明「瞬時」，也能處理尖角和不連續。工程學習可先用直觀提出模型，再用定義和定理條件確認。中大課程描述強調計算技巧而非大量理論討論，因此證明應支援計算而非取代練習。[1]

### 2. 符號推導還是數值計算？

**Symbolic exactness versus numerical usefulness.** Symbolic antiderivatives expose parameter dependence and permit exact checks. Numerical quadrature handles integrands without elementary antiderivatives and data-driven models. Neither dominates: use `∫₀¹e^(-x²)dx` as an example—there is no elementary antiderivative, but numerical quadrature gives a controlled approximation. Report method, units and tolerance.

**符號解與數值法。** 符號原函數能保留參數關係並提供精確檢查；數值積分則適合沒有初等原函數或來自量測資料的函數。兩者各有用途。`∫₀¹e^(-x²)dx` 沒有初等原函數，可用有誤差控制的數值積分，並報告方法、單位和容差。

### 3. 解析證明要深入到哪一層？

**Proof depth versus engineering breadth.** A proof of the Fundamental Theorem of Calculus clarifies continuity assumptions and why accumulation differentiates back to its rate. Repeatedly proving routine differentiation rules can crowd out modelling and error analysis. A useful compromise is to prove the central link and Taylor error logic, state hypotheses for other theorems, and spend practice time translating physical constraints into domains and boundary conditions.[2][3]

**證明深度與工程廣度。** 微積分基本定理的證明能交代連續性條件，也解釋累積量如何微分回變化率。若反覆證明例行求導法則，可能壓縮建模和誤差分析時間。可深入證明核心連結及 Taylor 誤差邏輯，其他定理清楚列出假設，再練習把物理限制轉成定義域和邊界條件。[2][3]

## 10Q — 深度問題

1. **Domain / 定義域:** A displacement model contains `sqrt(1-t²)`. What time interval is physically and mathematically allowed, and which assumption sets it?
2. **Limit / 極限:** Why does `lim[h→0]((a+h)²-a²)/h=2a` establish the slope without setting `h=0` in the quotient?
3. **Continuity / 連續:** Why is `f(x)=|x|` continuous at zero but not differentiable there? Identify the unequal one-sided slopes.
4. **Chain rule / 鏈式法則:** If `x(t)=0.02t² m`, `t` in seconds, what does `dx/dt` measure at `t=4 s`, and how do units verify the result?
5. **Extrema / 極值:** A stationary point satisfies `f'(c)=0`; why is that condition not enough to label it a minimum? Give a counterexample.
6. **Linearization / 線性化:** For `sqrt(4.1)`, why is expansion at `4` accurate? Bound the first-order remainder using a bound on `|f''|` over `[4,4.1]`.
7. **Integral sign / 積分正負:** If velocity is negative during part of a trip, what does `∫v dt` measure, and what integral measures total distance?
8. **FTC / 微積分基本定理:** For `G(x)=∫₁ˣ sin(t²)dt`, find `G'(x)`; why is an elementary antiderivative of `sin(x²)` unnecessary?
9. **Choice of integration method / 積分方法:** How do substitution and integration by parts correspond to reversing the chain and product rules? Illustrate each with an integral.
10. **Taylor / 泰勒級數:** A polynomial fits the first four derivatives at a point. Why does that alone not prove its infinite Taylor series converges to the original function elsewhere?

## 5DD — 五個雙語深度探討

### DD1. 極限定義如何產生導數 | How the limit definition produces a derivative

For `f(x)=x²`, the difference quotient at `a` is `[(a+h)²-a²]/h=2a+h`. Taking `h→0` gives `f'(a)=2a`. The operation does not substitute zero into the original quotient; it finds the limit of defined values for nonzero `h`. This matters in measurement: finite differences estimate a derivative, but the limiting derivative is the mathematical model of instantaneous rate.

對 `f(x)=x²`，在 `a` 的差商為 `[(a+h)²-a²]/h=2a+h`。令 `h→0` 得 `f'(a)=2a`。這不是把零代入原本分母，而是求非零 `h` 對應函數值的極限。量測中的有限差分只是導數估計；瞬時變化率由極限定義描述。

### DD2. 連續性和可微性 | Continuity and differentiability

If `f` is differentiable at `a`, then `f(a+h)-f(a)=h·q(h)`, where `q(h)` approaches the finite value `f'(a)`. Hence the product tends to zero and `f` is continuous at `a`. The converse fails: for `|x|`, left and right slopes at zero are `-1` and `+1`. In applications, a discontinuity may signal a switched operating regime; a continuous corner may instead represent an idealized contact or saturation boundary.

若 `f` 在 `a` 可微，則 `f(a+h)-f(a)=h·q(h)`，其中 `q(h)` 趨近有限值 `f'(a)`。因此乘積趨近零，函數在 `a` 連續。反向不成立：`|x|` 在零點左、右斜率分別為 `-1` 和 `+1`。工程模型的跳躍可能代表操作區間切換；連續尖角則可能是接觸或飽和邊界的理想化。

### DD3. 鏈式法則和單位傳遞 | Chain rule and units

Let a sensor calibration be `T=20+5sin(2t)` °C. The inner argument `2t` is dimensionless when the coefficient has units `s⁻¹`; the chain rule gives `dT/dt=10cos(2t) °C/s`. Omitting the inner derivative would give the wrong rate by a factor of two. In a physical model, unit tracking is a practical way to detect a missing chain factor or an inconsistent input scale.

感測器校準式為 `T=20+5sin(2t)` °C 時，若係數 `2` 的單位為 `s⁻¹`，內層 `2t` 無量綱。鏈式法則得 `dT/dt=10cos(2t) °C/s`。若漏掉內層導數，速率會錯一倍。物理模型中的單位追蹤有助找出漏乘鏈式因子或輸入尺度不一致。

### DD4. 微積分基本定理把速率和累積接起來 | FTC links rate and accumulation

For continuous `f`, define `A(x)=∫ₐˣ f(t)dt`. The Fundamental Theorem of Calculus gives `A'(x)=f(x)`; if `F'=f`, then `∫ₐᵇ f(x)dx=F(b)-F(a)`.[2] For velocity `v=3t-2 m/s`, displacement from `0` to `2 s` equals `[1.5t²-2t]₀²=2 m`. Reversing limits changes the sign because the orientation of accumulation changes.

若 `f` 連續，定義 `A(x)=∫ₐˣf(t)dt`，則微積分基本定理給出 `A'(x)=f(x)`；若 `F'=f`，則 `∫ₐᵇf(x)dx=F(b)-F(a)`。[2] 速度 `v=3t-2 m/s` 在 `0` 至 `2 s` 的位移是 `[1.5t²-2t]₀²=2 m`。上下限交換會改變符號，因為累積方向反轉。

### DD5. Taylor 展開及誤差 | Taylor expansion and its error

The degree-`n` Taylor polynomial at `a` is `pₙ(x)=Σₖ₌₀ⁿ f⁽ᵏ⁾(a)(x-a)ᵏ/k!`. Taylor's theorem states a remainder of the form `Rₙ=f⁽ⁿ⁺¹⁾(c)(x-a)ⁿ⁺¹/(n+1)!` for some `c` between `a` and `x`; if `|f⁽ⁿ⁺¹⁾|≤M`, then `|Rₙ|≤M|x-a|ⁿ⁺¹/(n+1)!`.[3] Matching derivatives determines the polynomial but does not by itself establish convergence of the infinite series to `f`.

在 `a` 的 `n` 次 Taylor 多項式為 `pₙ(x)=Σₖ₌₀ⁿ f⁽ᵏ⁾(a)(x-a)ᵏ/k!`。Taylor 定理的餘項可寫成 `Rₙ=f⁽ⁿ⁺¹⁾(c)(x-a)ⁿ⁺¹/(n+1)!`，其中 `c` 位於 `a` 和 `x` 之間；若 `|f⁽ⁿ⁺¹⁾|≤M`，則 `|Rₙ|≤M|x-a|ⁿ⁺¹/(n+1)!`。[3] 導數相同可決定多項式，卻不自動證明無窮級數在其他位置收斂至原函數。

## 10SL — 十題完整解答及 Python

每段程式可獨立以 Python 3 執行，只使用標準函式庫。

### SL1. 導數定義 | Difference quotient

**題目。** 由差商求 `f(x)=x²` 在 `a=3` 的導數。**解答。** `(3+h)²-9` 除以 `h` 得 `6+h`，極限為 `6`。

```python
a = 3.0
for h in (0.1, 0.01, 0.001):
    quotient = ((a + h)**2 - a**2) / h
    print(f"h={h:g}, quotient={quotient:.6f}")
assert abs(2*a - 6) < 1e-12
```

輸出逼近 `6`。前向差商有截斷誤差；不能把某個有限 `h` 的值當成精確導數。

### SL2. 乘積法則 | Product rule

**題目。** 求 `y=x²sin x` 在 `x=π/2` 的導數。**解答。** `y'=2x sin x+x² cos x`，代入得 `π`。

```python
import math
x = math.pi / 2
value = 2*x*math.sin(x) + x*x*math.cos(x)
print(value)
assert abs(value - math.pi) < 1e-12
```

### SL3. 鏈式法則 | Chain rule

**題目。** `T=20+5sin(2t)`，求 `t=0.2 s` 時 `dT/dt`。**解答。** 導數為 `10cos(2t)`，數值約 `9.2106 °C/s`。

```python
import math
t = 0.2
rate = 10 * math.cos(2*t)
print(f"dT/dt={rate:.4f} degC/s")
assert abs(rate - 10*math.cos(0.4)) < 1e-12
```

### SL4. 隱函數微分 | Implicit differentiation

**題目。** 圓 `x²+y²=25` 在 `(3,4)` 的切線斜率為何？**解答。** 微分得 `2x+2y y'=0`，所以 `y'=-x/y=-3/4`。

```python
x, y = 3.0, 4.0
slope = -x / y
print(f"slope={slope:.2f}")
assert x*x + y*y == 25 and slope == -0.75
```

### SL5. 最佳化 | Optimization

**題目。** 周長 `20 m` 的矩形，何時面積最大？**解答。** `A=x(10-x)`，`A'=10-2x=0` 給 `x=5 m`，另一邊亦為 `5 m`；`A''=-2<0`，面積最大為 `25 m²`。

```python
perimeter = 20.0
x = perimeter / 4
area = x*x
print(f"side={x:.1f} m, max area={area:.1f} m^2")
assert area == 25.0
```

### SL6. 微積分基本定理 | Fundamental Theorem

**題目。** 求 `∫₀²(3t-2)dt`。**解答。** 原函數 `1.5t²-2t`，端點相減得 `2 m`。

```python
def antiderivative(t):
    return 1.5*t*t - 2*t
result = antiderivative(2) - antiderivative(0)
print(f"displacement={result:.1f} m")
assert result == 2.0
```

### SL7. 代換積分 | Substitution

**題目。** 求 `∫₀¹2x cos(x²)dx`。**解答。** 設 `u=x²`，得 `sin(1)-sin(0)=sin(1)`。

```python
import math
result = math.sin(1) - math.sin(0)
print(f"integral={result:.8f}")
assert abs(result - 0.8414709848) < 1e-9
```

### SL8. 分部積分 | Integration by parts

**題目。** 求 `∫₀¹ x eˣ dx`。**解答。** 取 `u=x`, `dv=eˣdx`，得原函數 `(x-1)eˣ`，定積分為 `1`。

```python
import math
result = (1-1)*math.exp(1) - (0-1)*math.exp(0)
print(f"integral={result:.1f}")
assert result == 1.0
```

### SL9. 線性化與誤差界 | Linearization and error bound

**題目。** 以 `sqrt(4.1)` 展示一階近似，並界定誤差。**解答。** `f(4)=2`, `f'(4)=1/4`，近似值 `2.025`。在 `[4,4.1]`，`|f''(x)|=1/(4x^(3/2))≤1/32`，故誤差不超過 `(1/32)(0.1²)/2=0.00015625`。[3]

```python
import math
x = 4.1
approx = 2 + (x-4)/4
bound = (1/32) * (x-4)**2 / 2
error = abs(math.sqrt(x) - approx)
print(f"approx={approx:.6f}, actual={math.sqrt(x):.6f}")
print(f"error={error:.8f}, bound={bound:.8f}")
assert error <= bound
```

### SL10. Simpson 數值積分 | Simpson quadrature

**題目。** 以複合 Simpson 法近似 `∫₀¹e^(-x²)dx`，取偶數分段 `n=100`。**解答。** 加權和為 `h/3 [f₀+fₙ+4Σf_odd+2Σf_even]`，近似 `0.746824`；與高精度參考值相比誤差小於 `10⁻⁷`。這個積分沒有初等原函數。

```python
import math

def simpson(f, a, b, n):
    if n <= 0 or n % 2:
        raise ValueError("n must be a positive even integer")
    h = (b-a)/n
    total = f(a) + f(b)
    total += 4*sum(f(a+i*h) for i in range(1, n, 2))
    total += 2*sum(f(a+i*h) for i in range(2, n, 2))
    return total*h/3

value = simpson(lambda x: math.exp(-x*x), 0.0, 1.0, 100)
reference = 0.7468241328124271
print(f"Simpson={value:.10f}, abs error={abs(value-reference):.3e}")
assert abs(value-reference) < 1e-7
```

## 5MR — 五張本課專屬 Mermaid 圖

### MR1. 函數到工程模型 | From function to engineering model

```mermaid
flowchart LR
    P[Physical quantity and assumptions] --> D[Define domain and units]
    D --> F[Choose function model]
    F --> C[Check calibration and boundaries]
    C -->|valid| U[Use model for prediction]
    C -->|invalid| R[Revise assumptions or model]
```

### MR2. 導數定義與連續性 | Derivative and continuity

```mermaid
flowchart TD
    A[Choose point a] --> B[Form difference quotient]
    B --> C{Finite limit as h tends to 0?}
    C -->|Yes| E[Derivative exists at a]
    E --> F[Continuity follows]
    C -->|No| G[Check corner, cusp, jump, or vertical tangent]
    G --> H[Continuity may still hold]
```

### MR3. 工程最佳化流程 | Engineering optimization

```mermaid
flowchart LR
    S[State objective and constraints] --> V[Reduce to one variable]
    V --> D[Find derivative and critical points]
    D --> B[Check endpoints and admissible domain]
    B --> T[Use second derivative or value comparison]
    T --> Q[Report optimum with units and assumptions]
```

### MR4. 定積分方法選擇 | Choosing an integration method

```mermaid
flowchart TD
    I[Identify integrand and interval] --> A{Recognize derivative pattern?}
    A -->|Yes| U[Substitution]
    A -->|No| P{Product with simpler derivative?}
    P -->|Yes| B[Integration by parts]
    P -->|No| E{Elementary antiderivative available?}
    E -->|Yes| S[Find antiderivative and apply FTC]
    E -->|No| N[Numerical quadrature with error check]
```

### MR5. Taylor 近似及誤差驗證 | Taylor approximation and error check

```mermaid
flowchart TD
    X[Select expansion point a near x] --> P[Build Taylor polynomial p_n]
    P --> M[Bound next derivative on interval]
    M --> R[Compute remainder bound]
    R --> C{Bound meets engineering tolerance?}
    C -->|Yes| O[Use approximation and state tolerance]
    C -->|No| H[Increase degree or use numerical method]
    H --> M
```

## Hybrid system 連結與交付

對機械臂關節角 `θ(t)`，角速度 `ω=dθ/dt`，角加速度 `α=d²θ/dt²`；若齒輪半徑 `r` 固定，切向速度為 `v=rω`。對氣壓系統，壓力曲線 `p(t)` 的導數表示壓力變化率；壓力對時間的積分則是壓力時間累積量，不應誤稱為力或能量。把每個模型的變數、單位、時間範圍和假設列清楚，再做微分或積分。

**Phase 1 完成檢核：** 能正確求常見函數導數並核對單位；能用 FTC 計算定積分並說明正負號；能建立一個有定義域的機械或熱學模型；能以 Taylor 餘項或數值誤差解釋近似可信度；能獨立執行以上十段程式並解釋輸出。

## References

[1]: https://www.math.cuhk.edu.hk/~math1510/ "CUHK MATH1510 Calculus for Engineers course website"
[2]: https://openstax.org/books/calculus-volume-1/pages/5-3-the-fundamental-theorem-of-calculus "OpenStax Calculus Volume 1 section 5.3"
[3]: https://openstax.org/books/calculus-volume-2/pages/6-3-taylor-and-maclaurin-series "OpenStax Calculus Volume 2 section 6.3"
[4]: https://mathshistory.st-andrews.ac.uk/Biographies/Newton/ "MacTutor biography of Isaac Newton"
[5]: https://mathshistory.st-andrews.ac.uk/Biographies/Leibniz/ "MacTutor biography of Gottfried Wilhelm Leibniz"
[6]: https://mathshistory.st-andrews.ac.uk/Biographies/Taylor/ "MacTutor biography of Brook Taylor"
