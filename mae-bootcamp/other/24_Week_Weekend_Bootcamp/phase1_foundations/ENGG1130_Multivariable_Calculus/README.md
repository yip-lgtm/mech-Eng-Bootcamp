# ENGG1130 Multivariable Calculus for Engineers

**Phase 1 foundations | Priority: ★★★ | 3 units**

ENGG1130 builds the calculus needed to describe changing engineering fields, geometric domains, accumulated quantities and boundary laws. CUHK lists functions of several variables, curves and surfaces, partial derivatives, Taylor’s formula, Lagrange multipliers, multiple integrals, line and surface integrals, and Green’s, Stokes’ and divergence theorems. Its stated outcomes are understanding the basic elements of multivariable calculus and applying them to simple engineering problems. [1] [2]

課程定位：ENGG1130 是 Phase 1 的數學基礎，訓練以多變數函數描述工程場、幾何區域、累積量和邊界定律。中大列出的內容包括多元函數、曲線與曲面、偏導數、泰勒公式、拉格朗日乘子、多重積分、線積分與曲面積分，以及 Green、Stokes 和散度定理。課程成果是理解多元微積分基本元素，並把方法用於簡單工程問題。[1] [2]

**Prerequisite note / 先修提醒:** CUHK’s current department course page lists ENGG1125, ESTR1007 or MATH1510 as prerequisites, while the official course record also gives a MATH1510 enrollment requirement. Confirm the applicable catalog and term with the department before enrollment. [1] [2]

## Learning route / 學習路線

Work through the subject in this dependency order. First represent points, curves and surfaces with coordinates and parameters. Then differentiate scalar and vector fields, using the chain rule and local linear approximations. Next integrate over curves, regions and surfaces. Finish by using boundary theorems to replace a difficult integral with an equivalent easier one. This sequence follows CUHK’s topic coverage and MIT OpenCourseWare’s multivariable-calculus progression. [1] [3]

按以下依賴次序學習：先用座標和參數表示點、曲線與曲面；再對純量場和向量場微分，運用鏈鎖律與局部線性近似；接著沿曲線、區域及曲面積分；最後使用邊界定理，把難算的積分換成等價而較易的積分。此路徑對應中大課程範圍與 MIT OCW 的多變數微積分編排。[1] [3]

1. **Geometry:** vectors, parametrized curves, level sets, tangent planes, coordinate systems.
2. **Differentiation:** partial and directional derivatives, gradient, Jacobian, chain rule, Taylor approximation, constrained extrema.
3. **Integration:** double/triple integrals, Jacobian determinant, line integrals, surface area and flux.
4. **Integral theorems:** fundamental theorem for line integrals, Green’s theorem, Stokes’ theorem and divergence theorem.
5. **Engineering interpretation:** work, mass, heat/flow flux, local conservation and continuum-field intuition.

## Historical landmarks / 數學史座標

George Green’s *An Essay on the Application of Mathematical Analysis to the Theories of Electricity and Magnetism* appeared in 1828. The essay develops potential methods for electrical and magnetic problems; it is not accurate to attribute the modern planar Green theorem wholesale to that essay. [7] [8] Historian Victor Katz traces this theorem family through several mathematicians and explains why theorem names can obscure the original forms.

喬治・格林（George Green）的《數學分析在電與磁理論上的應用論文》於 1828 年刊行，討論電磁問題中的位勢方法；把現代平面 Green 定理整體歸給該文並不精確。[7] [8] 數學史家 Victor Katz 追溯這組定理涉及的多位數學家，並說明定理名稱如何掩蓋早期形式。

George Gabriel Stokes set the result now bearing his name as a Smith’s Prize examination question in 1854. William Thomson’s earlier correspondence and other precursors complicate a simple “single inventor” story. James Clerk Maxwell’s *A Treatise on Electricity and Magnetism* (1873) helped establish vector-calculus formulations in field theory. [8] The practical lesson is to learn a theorem’s hypotheses and orientation convention, not rely on its eponym.

喬治・加百列・斯托克斯（George Gabriel Stokes）於 1854 年把如今以其命名的結果列為 Smith’s Prize 考題。威廉・湯姆森較早的通信及其他先行工作，令「單一發明者」的說法過於簡化。詹姆斯・克拉克・麥克斯韋（James Clerk Maxwell）的《電磁學論》（1873）促進向量微積分在場論中的表述。[8] 實際學習應掌握定理假設與方向慣例，而非只記人名。

## 5MM — Five core mental models / 五個核心心智模型

### 1. A gradient is a local sensitivity vector / 梯度是局部敏感度向量

For a differentiable scalar field \(f:\mathbb R^n\to\mathbb R\), the directional derivative along a unit vector \(\mathbf u\) is \(D_{\mathbf u}f=\nabla f\cdot\mathbf u\). Cauchy–Schwarz gives \(D_{\mathbf u}f\leq\|\nabla f\|\), with equality in the gradient direction. The gradient is perpendicular to a regular level set because every tangent displacement \(\mathbf v\) along \(f=c\) satisfies \(df=\nabla f\cdot\mathbf v=0\).

若純量場 \(f\) 可微，沿單位方向 \(\mathbf u\) 的方向導數為 \(D_{\mathbf u}f=\nabla f\cdot\mathbf u\)。由 Cauchy–Schwarz 不等式，最大增長率是 \(\|\nabla f\|\)，方向是梯度方向。等值面上的切向位移 \(\mathbf v\) 不改變 \(f\)，所以 \(\nabla f\cdot\mathbf v=0\)，梯度垂直等值面。

**Numerical check / 數值檢查:** Let \(T(x,y)=20+3x^2+2y\) °C. At \((1,2)\), \(\nabla T=(6,2)\) °C/m and its magnitude is \(\sqrt{40}\approx6.325\) °C/m. Along the unit vector \((3/5,4/5)\), the rate is \(6(3/5)+2(4/5)=5.2\) °C/m.

### 2. The Jacobian is the local geometry of a map / Jacobian 描述映射的局部幾何

For \(\mathbf y=\mathbf g(\mathbf x)\), the derivative matrix \(J_{ij}=\partial g_i/\partial x_j\) maps small displacements: \(d\mathbf y\approx Jd\mathbf x\). Its determinant gives signed local volume scaling. In a change of variables for integration, area or volume uses \(|\det J|\), not \(\det J\), because measure is non-negative. In polar coordinates, \(x=r\cos\theta, y=r\sin\theta\), so \(|\det J|=r\) and \(dA=r\,dr\,d\theta\).

對映射 \(\mathbf y=\mathbf g(\mathbf x)\)，導數矩陣 \(J\) 把微小位移映成 \(d\mathbf y\approx Jd\mathbf x\)，其行列式是帶符號的局部體積比例。積分換元要用 \(|\det J|\)，因面積和體積非負。極座標的 Jacobian 絕對值為 \(r\)，因此 \(dA=r\,dr\,d\theta\)。

### 3. Divergence and curl test different local effects / 散度與旋度測量不同局部效應

For velocity \(\mathbf v=(u,v,w)\), \(\nabla\cdot\mathbf v\) is local net outward flux per unit volume in the infinitesimal limit. Positive divergence indicates local expansion; zero divergence means no local volume source or sink, not necessarily zero velocity. Curl \(\nabla\times\mathbf v\) measures local circulation density and its direction by the right-hand rule. Both are coordinate expressions of local field behavior, but their values must be computed in a chosen coordinate system.

速度場 \(\mathbf v=(u,v,w)\) 的散度 \(\nabla\cdot\mathbf v\)，在微小體積極限下表示單位體積的淨外流率。散度為正表示局部膨脹；散度為零表示沒有局部體積源匯，不代表速度為零。旋度 \(\nabla\times\mathbf v\) 表示局部環流密度，方向按右手定則。兩者反映不同場性質，實際計算仍依所選座標寫分量。

### 4. Integrals accumulate a field along a geometric measure / 積分按幾何測度累積場

A scalar line integral \(\int_C f\,ds\) accumulates a scalar density along length; a vector line integral \(\int_C\mathbf F\cdot d\mathbf r\) accumulates tangential work. A scalar surface integral accumulates density over area, while \(\iint_S\mathbf F\cdot\mathbf n\,dS\) measures oriented flux. The integration element carries the geometry: \(ds\), \(dA\), \(dV\), or an oriented normal-area vector.

純量線積分 \(\int_C f\,ds\) 沿長度累積純量密度；向量線積分 \(\int_C\mathbf F\cdot d\mathbf r\) 累積切向作功。純量曲面積分沿面積累積密度；\(\iint_S\mathbf F\cdot\mathbf n\,dS\) 則計算有方向的通量。幾何資訊由積分元素承載：\(ds,dA,dV\) 或帶方向的法向面積元素。

### 5. Integral theorems are boundary bookkeeping / 積分定理是邊界帳目守恆

The one-dimensional fundamental theorem, Green’s theorem, Stokes’ theorem and the divergence theorem share a pattern: integrate a derivative over a region, and obtain the corresponding quantity on its boundary. Green and Stokes relate curl to circulation; the divergence theorem relates divergence to outward flux. This converts geometry and orientation into a computational choice, provided smoothness and boundary conditions are satisfied. OpenStax states these relationships with their required surface and field conditions. [4] [5]

微積分基本定理、Green 定理、Stokes 定理及散度定理有共同結構：在區域內積分導數，等於在其邊界計算相應量。Green 和 Stokes 把旋度連到環流；散度定理把散度連到外向通量。只要光滑性、區域與方向條件成立，就可按計算方便選擇等價形式。[4] [5]

## 3DG — Three genuine methodological tensions / 三項真實方法取捨

### 1. Prove the theorem first, or compute examples first?

**Proof-first:** A theorem’s hypotheses and orientation conventions explain why a formula works and when it fails. This is especially useful for recognizing a non-closed surface, a non-simply-connected domain, or an inconsistent normal. **Example-first:** Repeated parametrization and integral practice builds fluency before abstraction. For this engineering course, use a cycle: compute a representative case, state the theorem precisely, then compare both methods on a second case. MIT OCW’s 18.02SC offers lecture notes, problem sets and examinations that support both modes. [3]

**先證明：** 定理的假設與方向慣例能說明公式何以成立、何時失效，對辨認非封閉曲面、非單連通區域或錯誤法向尤其有用。**先做例題：** 多次參數化和積分練習能先建立計算熟練度。這門工程課可採循環方式：先算典型例，再精確陳述定理，最後用另一例比較兩種算法。MIT OCW 18.02SC 同時提供講義、習題和考試，可配合兩種學習方式。[3]

### 2. Coordinate-free meaning, or coordinate-based execution?

**Coordinate-free:** Gradient, divergence, curl and flux are geometric objects or operations whose meaning should not depend on arbitrary labels. This perspective clarifies rotations and conservation. **Coordinate-based:** Engineering data, boundary shapes and numerical discretizations often arrive in Cartesian, cylindrical or spherical components. Compute in coordinates, but retain a geometric check: units, orientation, and invariance of the final scalar. A coordinate formula is a tool, not the definition of the physical quantity.

**座標無關觀點：** 梯度、散度、旋度和通量具有幾何意義，不應依賴任意標記；此觀點有助理解旋轉與守恆。**座標計算觀點：** 工程資料、邊界形狀和數值離散通常以直角、柱或球座標給出。實際計算可用座標公式，但要檢查單位、方向，以及最後純量是否有幾何一致性。座標公式是工具，不是物理量定義本身。

### 3. Use a boundary theorem, or integrate directly?

**Theorem reduction:** Green, Stokes and divergence can replace a complicated integral with a simpler boundary or volume integral. They reveal global conservation and can reduce computational cost. **Direct parametrization:** It keeps the exact geometry visible and provides an independent verification. The theorem can be less convenient when the replacement domain is harder, or when orientation and closure conditions are violated. Decide by comparing parameter complexity, region complexity and hypotheses, then verify one result by the other route when practical. [4] [5]

**使用定理化簡：** Green、Stokes 和散度定理可把複雜積分換成較簡單的邊界或體積積分，揭示全域守恆並減少計算。**直接參數化：** 保留原幾何可見，也能獨立核算。若替換後的區域更難，或方向及封閉條件不符，定理反而不便。應比較參數化難度、區域難度與定理假設；可行時再以另一途徑交叉驗證。[4] [5]

## 10Q — Questions that test understanding / 深度問題

1. Why does \(\nabla f\) point normal to a regular level surface, and what fails at a critical point where \(\nabla f=0\)?
2. How does \(D_{\mathbf u}f=\nabla f\cdot\mathbf u\) distinguish rate of change from the gradient’s maximum rate?
3. When does a zero divergence velocity field represent incompressibility, and what additional physical assumptions are needed?
4. Why is the absolute value of a Jacobian determinant used for area and volume change, while orientation-sensitive flux keeps a signed normal?
5. How do you select the positive direction of a boundary curve from an oriented surface normal?
6. What conditions let a vector line integral be evaluated using a potential, and how can a hole in the domain invalidate a curl-only test?
7. What engineering quantity is represented by \(\int_C\mathbf F\cdot d\mathbf r\) when \(\mathbf F\) is force, and which units should the result have?
8. Why does the divergence theorem require a closed surface, and how can an open surface be completed for a flux calculation?
9. How does the chain rule produce the material derivative \(D\phi/Dt=\partial\phi/\partial t+\mathbf v\cdot\nabla\phi\)?
10. For a robot arm or soft continuum body, which quantities are naturally scalar fields, vector fields and surface fluxes? Give one example of each.

1. 為甚麼 \(\nabla f\) 垂直於正則等值面？在 \(\nabla f=0\) 的臨界點，哪個推論會失效？
2. \(D_{\mathbf u}f=\nabla f\cdot\mathbf u\) 如何區分任意方向的變化率與最大變化率？
3. 速度場散度為零何時代表不可壓縮？還需要哪些物理假設？
4. 面積和體積換元為何用 Jacobian 行列式絕對值，而有向通量保留有號法向？
5. 如何由曲面定向的法向決定正向邊界曲線？
6. 何種條件容許用位勢函數計算向量線積分？區域有洞時，為何只測旋度可能不足？
7. 力場下的 \(\int_C\mathbf F\cdot d\mathbf r\) 代表甚麼工程量？答案單位為何？
8. 散度定理為何要求封閉曲面？若給定開曲面，如何補成封閉面求通量？
9. 鏈鎖律如何導出物質導數 \(D\phi/Dt=\partial\phi/\partial t+\mathbf v\cdot\nabla\phi\)？
10. 對機械臂或柔性連續體，哪些量自然表示為純量場、向量場及曲面通量？各舉一例。

## 5DD — Five deep dives / 五個深入概念

### DD1. Directional derivative and tangent geometry / 方向導數與切向幾何

**English.** For \(f(x,y)=x^2+3y\), at \((1,2)\) the gradient is \((2,3)\). The unit direction \(\mathbf u=(3/5,4/5)\) gives rate \(\nabla f\cdot\mathbf u=18/5=3.6\). The largest possible rate is \(\sqrt{13}\approx3.606\). A tangent vector to the level curve must be perpendicular to \((2,3)\); for example, \((3,-2)\) gives zero first-order change. This is the local linear approximation \(df=\nabla f\cdot d\mathbf x\), not a claim that the finite change is exactly linear.

**中文。** 對 \(f(x,y)=x^2+3y\)，在 \((1,2)\) 的梯度為 \((2,3)\)。沿單位方向 \((3/5,4/5)\) 的變化率是 \(18/5=3.6\)，最大變化率為 \(\sqrt{13}\approx3.606\)。等值曲線切向量必與梯度垂直；例如 \((3,-2)\) 的一階變化為零。這是局部線性近似 \(df=\nabla f\cdot d\mathbf x\)，不是有限位移下的精確線性關係。

### DD2. Chain rule and material rate / 鏈鎖律與物質變化率

**English.** Let temperature be \(T(x,y,t)=20+0.5x+0.2y+2t\) °C and a moving sensor follow \(x(t)=t\) m, \(y(t)=2t\) m. Then \(dT/dt=0.5(1)+0.2(2)+2=2.9\) °C/s. The first two terms are transport through a spatial gradient; the final term is local time change. In a flow field, replacing sensor velocity by fluid velocity \(\mathbf v\) yields \(D T/Dt=\partial T/\partial t+\mathbf v\cdot\nabla T\). This separates what a fixed instrument observes from what a moving fluid parcel experiences.

**中文。** 設溫度場 \(T(x,y,t)=20+0.5x+0.2y+2t\) °C，感測器軌跡為 \(x(t)=t\) m、\(y(t)=2t\) m，則 \(dT/dt=0.5+0.4+2=2.9\) °C/s。前兩項來自穿越空間溫度梯度，最後一項是該位置的局部時間變化。流場中把感測器速度換成流體速度 \(\mathbf v\)，得到 \(DT/Dt=\partial T/\partial t+\mathbf v\cdot\nabla T\)，區分固定感測器讀數與移動流體微團經歷的變化。

### DD3. Jacobian and conservation of measure / Jacobian 與測度守恆

**English.** Map the rectangle \(0\leq r\leq2\), \(0\leq\theta\leq\pi/2\) to the first-quadrant quarter disk by \((x,y)=(r\cos\theta,r\sin\theta)\). The Jacobian magnitude is \(r\), so its area is \(\int_0^{\pi/2}\int_0^2r\,dr\,d\theta=\pi\) m². Omitting \(r\) would give \(\pi\) with the wrong derivation and wrong dimensional scaling under a change of coordinates. The determinant records local stretching; the absolute value converts signed orientation into positive area measure.

**中文。** 將矩形 \(0\leq r\leq2,0\leq\theta\leq\pi/2\) 以 \((x,y)=(r\cos\theta,r\sin\theta)\) 映到第一象限四分之一圓盤。Jacobian 絕對值為 \(r\)，故面積為 \(\int_0^{\pi/2}\int_0^2r\,dr\,d\theta=\pi\) m²。漏掉 \(r\) 會破壞換元的局部尺度關係。行列式記錄局部伸縮；取絕對值則把帶符號方向轉為正面積測度。

### DD4. Potential fields, topology and work / 位勢場、拓撲與作功

**English.** If \(\mathbf F=\nabla\phi\) on a domain, the fundamental theorem for line integrals gives \(\int_C\mathbf F\cdot d\mathbf r=\phi(B)-\phi(A)\). For \(\phi=x^2+y^2\) J and a path from \((0,0)\) to \((1,2)\), the work is \(5\) J regardless of path. A common sufficient test is zero curl on a simply connected domain. The domain condition matters: on the punctured plane, \(\mathbf F=(-y/(x^2+y^2),x/(x^2+y^2))\) has zero curl away from the origin, but its integral around the unit circle is \(2\pi\), so it has no single-valued potential there.

**中文。** 若區域內 \(\mathbf F=\nabla\phi\)，線積分基本定理給出 \(\int_C\mathbf F\cdot d\mathbf r=\phi(B)-\phi(A)\)。例如 \(\phi=x^2+y^2\) J，由 \((0,0)\) 到 \((1,2)\) 的作功為 5 J，與路徑無關。單連通區域上的零旋度是常用充分條件。區域條件不可省略：去掉原點的平面上，\(\mathbf F=(-y/(x^2+y^2),x/(x^2+y^2))\) 在原點以外旋度為零，但沿單位圓積分為 \(2\pi\)，因此沒有全域單值位勢。

### DD5. Orientation, flux and conservation / 定向、通量與守恆

**English.** For \(\mathbf F=(x,y,z)\) m/s through the sphere of radius \(R=0.5\) m, outward flux is \(\iint_S\mathbf F\cdot\mathbf n\,dS=4\pi R^3=\pi/2\) m³/s. The divergence theorem gives the same result because \(\nabla\cdot\mathbf F=3\) s⁻¹ and the enclosed volume is \(4\pi R^3/3\). Reversing the normal changes flux to \(-\pi/2\) m³/s. The theorem is a global conservation balance: internal fluxes cancel and only the external boundary remains. [5]

**中文。** 對 \(\mathbf F=(x,y,z)\) m/s，半徑 \(R=0.5\) m 球面的外向通量為 \(\iint_S\mathbf F\cdot\mathbf n\,dS=4\pi R^3=\pi/2\) m³/s。散度定理給出相同結果，因 \(\nabla\cdot\mathbf F=3\) s⁻¹，球體積為 \(4\pi R^3/3\)。反轉法向後通量變為 \(-\pi/2\) m³/s。定理表達全域守恆：內部通量互相抵消，只留下外邊界通量。[5]

## 10SL — Worked solutions with executable Python / 十個附完整解答的例題

Each Python block runs independently with Python 3 and NumPy. Install NumPy with `python3 -m pip install numpy` if it is not present. The analytic calculation is shown first; the code checks its numerical value. 每段 Python 程式均可獨立以 Python 3 和 NumPy 執行。若尚未安裝 NumPy，可執行 `python3 -m pip install numpy`。先列解析計算，再用程式核對數值。

### SL1. Gradient and directional derivative / 梯度與方向導數

For \(f=x^2y+3y\), \(\nabla f=(2xy,x^2+3)\). At \((1,2)\), gradient is \((4,4)\). Along unit direction \((3/5,4/5)\), derivative is \(5.6\).

```python
import numpy as np
x, y = 1.0, 2.0
grad = np.array([2*x*y, x*x + 3])
u = np.array([3.0, 4.0]) / 5.0
rate = grad @ u
assert np.allclose(grad, [4, 4]) and np.isclose(rate, 5.6)
print(grad, rate)
```

### SL2. Tangent plane / 切平面

Surface \(z=x^2+2y^2\) at \((1,1,3)\) has linearization \(z-3=2(x-1)+4(y-1)\). At \((1.1,0.9)\), predicted \(z=3.0\); the exact value is \(2.83\), showing the approximation error is second-order locally.

```python
import numpy as np
x0, y0 = 1.0, 1.0
x, y = 1.1, 0.9
z_linear = 3 + 2*(x-x0) + 4*(y-y0)
z_exact = x*x + 2*y*y
assert np.isclose(z_linear, 2.8) and np.isclose(z_exact, 2.83)
print(z_linear, z_exact)
```

### SL3. Chain rule along a path / 曲線上的鏈鎖律

For \(f=x^2+y\), path \(x=t,y=t^2\), the composite is \(f(t)=2t^2\). At \(t=1\), its derivative is 4. The chain rule gives \(f_xx'+f_yy'=2(1)(1)+1(2)=4\).

```python
import numpy as np
t = 1.0
x, y = t, t*t
fx, fy = 2*x, 1.0
dx, dy = 1.0, 2*t
rate = fx*dx + fy*dy
assert np.isclose(rate, 4.0)
print(rate)
```

### SL4. Lagrange multiplier constrained maximum / 拉格朗日乘子約束極值

Maximize \(f=xy\) subject to \(x^2+y^2=1\). From \(\nabla f=\lambda\nabla g\), symmetry gives maxima at \((\pm1/\sqrt2,\pm1/\sqrt2)\) with matching signs, and \(f_{max}=1/2\).

```python
import numpy as np
x = y = 1 / np.sqrt(2)
value = x*y
assert np.isclose(x*x + y*y, 1.0) and np.isclose(value, 0.5)
print(x, y, value)
```

### SL5. Double integral as mass / 二重積分求質量

A rectangular plate \(0\le x\le2,0\le y\le1\) has areal density \(\rho=1+x\) kg/m². Its mass is \(\int_0^2\int_0^1(1+x)\,dy\,dx=4\) kg.

```python
import numpy as np
x = np.linspace(0, 2, 1001)
mass = np.trapezoid(1 + x, x) * 1.0
assert np.isclose(mass, 4.0, atol=1e-6)
print(mass)
```

### SL6. Polar-coordinate area integral / 極座標面積積分

For quarter disk radius 2, area is \(\int_0^{\pi/2}\int_0^2r\,dr\,d\theta=\pi\). The factor \(r\) is the polar Jacobian.

```python
import numpy as np
r = np.linspace(0, 2, 2001)
theta = np.linspace(0, np.pi/2, 2001)
radial = np.trapezoid(r, r)
area = radial * (theta[-1] - theta[0])
assert np.isclose(area, np.pi, atol=1e-5)
print(area)
```

### SL7. Work along a straight path / 直線路徑作功

For force \(\mathbf F=(2x,y)\) N from \((0,0)\) to \((1,2)\), take \(\mathbf r(t)=(t,2t)\), \(0\le t\le1\). Then \(\mathbf F\cdot\mathbf r'=4t+4t=8t\), so work is 4 J.

```python
import numpy as np
t = np.linspace(0, 1, 1001)
work = np.trapezoid(8*t, t)
assert np.isclose(work, 4.0, atol=1e-6)
print(work)
```

### SL8. Fundamental theorem for line integrals / 線積分基本定理

Let \(\phi=x^2+y^2\) J and \(\mathbf F=\nabla\phi=(2x,2y)\) N. From \((0,0)\) to \((1,2)\), work is \(\phi(1,2)-\phi(0,0)=5\) J.

```python
import numpy as np
start = np.array([0.0, 0.0])
end = np.array([1.0, 2.0])
phi = lambda p: p[0]**2 + p[1]**2
work = phi(end) - phi(start)
assert np.isclose(work, 5.0)
print(work)
```

### SL9. Stokes theorem for a planar disk / 平面圓盤的 Stokes 定理

For \(\mathbf F=(-y/2,x/2,0)\), \(\nabla\times\mathbf F=(0,0,1)\). On the unit disk with upward normal, surface integral is \(\pi\). The positively oriented boundary circle also gives circulation \(\pi\).

```python
import numpy as np
theta = np.linspace(0, 2*np.pi, 20001)
x, y = np.cos(theta), np.sin(theta)
dx, dy = np.diff(x), np.diff(y)
work = np.sum((-y[:-1]/2)*dx + (x[:-1]/2)*dy)
assert np.isclose(work, np.pi, atol=1e-6)
print(work, np.pi)
```

### SL10. Divergence theorem in a cube / 立方體散度定理

For \(\mathbf F=(x,y,z)\) and cube \([-1,1]^3\), divergence is 3. The volume integral is \(3\times8=24\). Each of six faces contributes 4 outward flux units, also totaling 24.

```python
import numpy as np
faces = []
for axis in range(3):
    for sign in (-1, 1):
        # On this face F dot outward normal equals 1.
        faces.append(1.0 * (2.0 * 2.0))
flux = sum(faces)
volume_integral = 3.0 * (2.0**3)
assert np.isclose(flux, 24.0) and np.isclose(flux, volume_integral)
print(flux, volume_integral)
```

## 5MR — Five course-specific Mermaid diagrams / 五張本課專屬 Mermaid 圖

### MR1. From geometry to field integrals / 從幾何到場積分

```mermaid
flowchart TD
    A[Points and vectors] --> B[Curves and surfaces]
    B --> C[Scalar and vector fields]
    C --> D[Derivatives: gradient, Jacobian, divergence, curl]
    D --> E[Integrals: line, area, volume, flux]
    E --> F[Boundary theorems]
    F --> G[Engineering interpretation]
```

### MR2. Selecting a boundary theorem / 選擇邊界定理

```mermaid
flowchart TD
    A[What is being integrated?] --> B{Line integral around boundary?}
    B -->|Planar closed curve| C[Green theorem]
    B -->|Boundary of oriented surface| D[Stokes theorem]
    A --> E{Flux through closed surface?}
    E -->|Yes| F[Divergence theorem]
    E -->|No| G[Parametrize surface directly]
    C --> H[Check orientation and smoothness]
    D --> H
    F --> H
    G --> H
```

### MR3. Chain rule along a moving particle / 移動粒子的鏈鎖律

```mermaid
flowchart LR
    A[Field phi of position and time] --> C[Evaluate at particle path x of t]
    B[Particle velocity dx/dt] --> C
    C --> D[Total rate dphi/dt]
    D --> E[Local rate partial phi over partial t]
    D --> F[Transport rate velocity dot gradient phi]
    E --> G[Material derivative]
    F --> G
```

### MR4. Coordinate transformation and Jacobian / 座標變換與 Jacobian

```mermaid
flowchart TD
    A[Choose new coordinates] --> B[Write map x equals g of u]
    B --> C[Compute derivative matrix J]
    C --> D[Compute absolute determinant]
    D --> E[Transform integration limits]
    E --> F[Replace measure d x by abs det J d u]
    F --> G[Check mapped region and units]
```

### MR5. Flux balance over a control volume / 控制體通量平衡

```mermaid
flowchart TD
    A[Velocity field v] --> B[Compute divergence div v]
    B --> C[Integrate div v over volume]
    C --> D[Net outward flux through closed boundary]
    D --> E{Flux balance}
    E -->|Positive| F[Net source or expansion]
    E -->|Zero| G[Equal inward and outward flux]
    E -->|Negative| H[Net sink or contraction]
    I[Choose outward normal] --> D
```

## Engineering bridge: robotics and continuum mechanics / 工程連結：機械人與連續體力學

A robot configuration-dependent potential \(V(q_1,\ldots,q_n)\) has generalized force related to its gradient, with sign determined by the energy convention: \(\boldsymbol\tau=-\nabla_q V\). A continuum displacement field \(\mathbf u(x,y,z)\) uses spatial derivatives to describe local deformation; a temperature or pressure field uses gradients to represent driving directions for heat or flow. Flux integrals quantify transport across a control surface. These are mathematical entry points, not a substitute for the constitutive laws and boundary conditions of mechanics.

機械人構形位能 \(V(q_1,\ldots,q_n)\) 的廣義力與梯度相關，符號由能量慣例決定：\(\boldsymbol\tau=-\nabla_qV\)。連續體位移場 \(\mathbf u(x,y,z)\) 以空間導數描述局部變形；溫度或壓力場則以梯度表示熱傳或流動的驅動方向。通量積分計算穿越控制面的傳輸量。這些只是數學入口，不能取代力學本構定律與邊界條件。

## Suggested practice and completion criteria / 建議練習與完成準則

- **Geometry:** Parametrize a helix and a sphere patch; identify tangent and normal vectors with orientations.
- **Differentiation:** Compute a gradient, Jacobian, directional derivative and second-order Taylor approximation; state units for each.
- **Optimization:** Solve one Lagrange multiplier problem and classify candidate extrema on the constraint.
- **Integration:** Evaluate one double integral in Cartesian and polar coordinates, including the Jacobian; compute one work integral.
- **Theorems:** Verify one Green or Stokes example and one divergence-theorem example by direct integration on both sides.
- **Engineering application:** Write a short control-volume explanation of a velocity field, including what positive and zero divergence mean.

完成以下練習作為自學檢核：參數化螺旋線及球面片並標示切向與法向；計算梯度、Jacobian、方向導數及二階 Taylor 近似並註明單位；解一題拉格朗日乘子問題並分類候選極值；以直角與極座標計算二重積分並保留 Jacobian，再算一題作功；直接計算等式兩側核驗一題 Green 或 Stokes 定理及一題散度定理；最後以控制體解釋速度場的正散度和零散度。

## References

[1]: https://www.ie.cuhk.edu.hk/courses/engg1130-estr1006-multivariable-calculus-for-engineers/ "CUHK ENGG1130 and ESTR1006 course description"
[2]: https://www.cse.cuhk.edu.hk/wp-content/uploads/academics/ug/Courses/ENGG1130.pdf "CUHK ENGG1130 official course record"
[3]: https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/resources/lecture-notes/ "MIT OpenCourseWare 18.02SC lecture notes"
[4]: https://openstax.org/books/calculus-volume-3/pages/6-7-stokes-theorem "OpenStax Calculus Volume 3: Stokes’ theorem"
[5]: https://openstax.org/books/calculus-volume-3/pages/6-8-the-divergence-theorem "OpenStax Calculus Volume 3: The divergence theorem"
[6]: https://www.macmillanlearning.com/ed/au/product/Vector-Calculus-6th-edition/p/1429215089 "Marsden and Tromba, Vector Calculus, sixth edition"
[7]: https://arxiv.org/abs/0807.0088 "George Green, An Essay on the Application of Mathematical Analysis"
[8]: https://legacy-www.math.harvard.edu/archive/21a_fall_11/exhibits/katz/katz.pdf "Victor Katz, The History of Stokes’ Theorem"
