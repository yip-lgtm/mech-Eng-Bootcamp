# MAEG4020 Finite Element Modelling and Analysis

**Phase 4 | Priority: ★★★★ | Mechanical Engineering**

This guide follows CUHK’s stated MAEG4020 purpose: learn the mathematical and computational methods, computational procedure, basic elements, shape functions, boundary-condition enforcement and numerical implementation of finite-element analysis, then apply FEA software to engineering projects. [1]

本指南依 CUHK 對 MAEG4020 的課程目標編排：學習有限元素分析的數學與計算方法、基本元素、形狀函數、邊界條件施加及數值實作，並以 FEA 軟件處理工程專題。[1]

## Learning outcomes | 學習成果

By the end, a learner should be able to derive a one-dimensional element from a weak form; assemble and solve a small system; distinguish essential and natural boundary conditions; select elements and idealisations for a load path; assess mesh and discretisation error; and report verification and validation evidence. These outcomes operationalise the topics explicitly stated in the official course description. [1]

完成本指南後，學習者應能由弱式推導一維元素、組裝並求解小型系統、區分本質與自然邊界條件、按載荷路徑選擇元素與理想化方式、評估網格及離散誤差，並提交驗證與確認證據。這些成果把官方課程描述轉化為可評核能力。[1]

## 1. Five mental models | 五個核心心智模型 (5MM)

### MM1 — Weak form turns local physics into element equations

For axial bar equilibrium, `-(EA u')' = b` on `0 < x < L`. Multiplying by a test function `v`, integrating and applying integration by parts gives `∫₀ᴸ EA v' u' dx = ∫₀ᴸ v b dx + [v EA u']₀ᴸ`. The boundary term carries the applied end traction; prescribed displacement is imposed separately. For a linear two-node bar with constant `E,A,L`, `Kᵉ = (EA/L)[[1,-1],[-1,1]]`. With `E=200 GPa`, `A=100 mm²`, and `L=1 m`, `EA/L=20 MN/m`. This weak-form and element-matrix viewpoint is developed systematically by Bathe (2014). [2]

軸桿平衡式 `-(EA u')' = b` 在 `0 < x < L` 上成立。乘上測試函數 `v` 並分部積分，得到 `∫₀ᴸ EA v' u' dx = ∫₀ᴸ v b dx + [v EA u']₀ᴸ`。邊界項代表端部牽引；指定位移則另行施加。常數 `E,A,L` 的二節點線性桿元素剛度矩陣為 `Kᵉ = (EA/L)[[1,-1],[-1,1]]`。若 `E=200 GPa`、`A=100 mm²`、`L=1 m`，則 `EA/L=20 MN/m`。Bathe (2014) 系統論述了弱式與元素矩陣。[2]

### MM2 — Interpolation and completeness govern what the mesh can represent

Within an element, displacement is approximated by `uʰ=Nq`; strain is `ε=Bq`, where `B=dN/dx`. A linear bar exactly represents constant strain, but not a curved displacement field in one element. Refinement (`h`) shortens elements; raising polynomial order (`p`) enriches `N`. Mesh refinement cannot repair a missing degree of freedom or a physically unsuitable element. [2]

元素內以 `uʰ=Nq` 近似位移，應變為 `ε=Bq`，其中 `B=dN/dx`。線性桿元素能精確表示常應變，卻不能以單一元素精確表示曲線位移場。`h` 細化縮短元素；`p` 細化提高插值階數。增加網格密度無法補上缺少的自由度，也不能挽救不合適的物理元素。[2]

### MM3 — Boundary conditions define the physical problem

For `K u=f`, a wrong support changes the admissible displacement space, not just the numerical accuracy. A one-dimensional bar fixed at `x=0` and loaded by `P` at `x=L` has `u(L)=PL/(EA)`. With `P=1 kN`, `L=1 m`, `E=200 GPa`, `A=100 mm²`, the extension is `0.05 mm`. Fixing both ends instead produces a different reaction problem. Essential conditions prescribe displacement; natural conditions prescribe traction or flux through the weak-form boundary term. [2]

對 `K u=f` 而言，支承錯誤會改變允許的位移空間，不只是降低數值精度。桿件左端固定、右端受 `P` 時，`u(L)=PL/(EA)`。取 `P=1 kN`、`L=1 m`、`E=200 GPa`、`A=100 mm²`，伸長為 `0.05 mm`。若兩端都固定，反力問題已經不同。本質邊界條件指定位移；自然邊界條件則由弱式邊界項指定牽引或通量。[2]

### MM4 — The solver’s answer and the model’s truth are different questions

Verification asks whether the equations were implemented and solved correctly; validation asks whether those equations represent the real system for the intended use. NASA-HDBK-7009 describes credibility assessment through verification, validation, input pedigree, uncertainty and use context. A small residual alone is not validation. [3]

驗證（verification）問方程是否正確實作並求解；確認（validation）問方程對指定用途是否代表真實系統。NASA-HDBK-7009 把可信度評估連結到驗證、確認、輸入資料來源、不確定度及使用情境。殘差很小本身不等於模型已獲確認。[3]

### MM5 — Convergence belongs to a quantity of interest, not to a colourful plot

Track a declared output such as tip displacement, reaction, strain energy or stress averaged over a defined region across systematically refined meshes. For smooth solutions, displacement may converge while peak stress near a re-entrant sharp corner grows without bound; that corner can have a mathematical stress singularity. NASA’s guidance states that mesh refinement should continue until the output of interest changes insignificantly, with accuracy balanced against computational cost. Damage and crack models may require regularisation and problem-specific mesh-length control. [3] [4]

網格收斂必須針對明確輸出量，例如端點位移、支承反力、應變能或指定區域的平均應力，並在系統性細化的網格間比較。平滑解的位移可能收斂，但尖銳凹角附近的峰值應力可能持續增大，因為該處可能存在數學奇異性。NASA 指引要求細化至目標輸出量變化可忽略，同時平衡精度與計算成本。損傷與裂紋模型可能需要正則化及依問題設定的網格長度控制。[3] [4]

## 2. Three technical disagreements | 三個根本分歧 (3DG)

### DG1 — Derive elements first or learn through commercial software?

**Derivation-first:** Bathe’s formulation links interpolation, virtual work, integration and matrix assembly, so learners can diagnose locking, poor constraints and element limitations. **Software-first:** engineering projects require efficient model setup, and commercial solvers expose practical workflows early. **Resolution:** pair each solver exercise with one hand-derived element and a benchmark; use software for scale, not as an authority. [2]

**先推導：** Bathe 的方法把插值、虛功、積分及矩陣組裝連起來，學習者因而能診斷鎖死、錯誤約束及元素限制。**先用軟件：** 工程專題需要有效率地建立模型，商用求解器可及早訓練實務流程。**折衷：** 每次軟件練習都配一個手算元素及基準解；軟件負責處理規模，不是判定正確性的權威。[2]

### DG2 — Prefer simple linear analysis or introduce nonlinear behaviour early?

**Linear-first:** small-displacement, linear-elastic problems isolate assembly, constraints and error checks. **Nonlinear-early:** contact, large rotations, hyperelasticity and plasticity can dominate grippers and compliant mechanisms. **Resolution:** establish a verified linear baseline, then activate one nonlinearity at a time and document load stepping, convergence and constitutive assumptions. Bathe treats nonlinear solids, rubber-like materials and contact as distinct formulation topics. [2]

**先線性：** 小位移線彈性問題可先隔離組裝、約束及誤差檢查。**早接觸非線性：** 接觸、大轉角、超彈性及塑性可能主導夾爪與柔順機構的行為。**折衷：** 先建立通過驗證的線性基準，再一次只加入一種非線性，並記錄載荷增量、收斂狀況與本構假設。Bathe 將非線性固體、橡膠類材料及接觸作為不同的公式化主題。[2]

### DG3 — Is mesh convergence enough, or must experiments lead?

**Simulation-led:** controlled numerical studies can reduce prototype iterations and reveal internal fields that sensors cannot measure everywhere. **Test-led:** experiments expose omitted physics and uncertain material/contact inputs. NASA separates computational-model verification from validation against the real-world system or an analogous referent. **Resolution:** verify numerics first, validate against independent measurements next, and state the validation domain and uncertainty. [3]

**模擬優先：** 有控制的數值研究可減少原型迭代，並呈現感測器無法處處量到的內部場。**實驗優先：** 實驗能揭露模型遺漏的物理現象，也能檢驗不確定的材料與接觸輸入。NASA 將計算模型的驗證與對真實系統或類比參照物的確認分開。**折衷：** 先驗證數值，再用獨立量測確認模型，並聲明確認適用範圍及不確定度。[3]

## 3. Ten questions | 十個深度問題 (10Q)

1. How does integration by parts lower the derivative order required of the approximate displacement? / 分部積分如何降低近似位移所需的導數階數？
2. For a two-node bar, derive the entries of `Kᵉ` from `∫BᵀEA B dx`. / 如何由 `∫BᵀEA B dx` 推導二節點桿元素剛度矩陣？
3. Which rigid-body modes make an unconstrained stiffness matrix singular? / 未約束剛度矩陣中的哪些剛體模態會造成奇異？
4. When does plane stress fit better than plane strain, and what physical thickness assumption separates them? / 何時應選平面應力而非平面應變？兩者的厚度假設為何？
5. Why can a fully integrated low-order element lock in bending or near-incompressible deformation? / 為何低階全積分元素在彎曲或近不可壓縮變形時可能鎖死？
6. Which output quantity should govern a mesh-convergence study for a bracket with a sharp notch? / 有尖銳缺口的支架應以哪個輸出量作網格收斂指標？
7. How do penalty and Lagrange-multiplier methods trade conditioning against exact constraint enforcement? / 罰函數法與拉格朗日乘數法如何取捨矩陣條件性與精確約束？
8. What measurements would independently validate the stiffness of a 3R robot arm link? / 哪些獨立量測可確認 3R 機械臂連桿剛度？
9. What extra evidence is needed before replacing a linear elastic gripper model with a hyperelastic-contact model? / 把夾爪模型由線彈性改成超彈性接觸模型前，需要哪些額外證據？
10. How will uncertainty in payload, modulus and clamp compliance change the design decision? / 負載、彈性模數及夾具柔度的不確定度會如何改變設計決策？

## 4. Five deep dives | 五個深度解析 (5DD)

### DD1 — From strong form to weak form | 由強式到弱式

The strong form states equilibrium point by point and may demand second derivatives of displacement. Multiplication by an admissible test function and integration by parts transfers one derivative to the test function. The resulting weak form is suited to piecewise-polynomial approximations and naturally includes boundary traction. In a linear elastic bar, the bilinear form is `a(v,u)=∫EA v'u' dx`; the load functional is `ℓ(v)=∫vb dx + v(L)P`. [2]

強式逐點陳述平衡，可能要求位移的二階導數。乘上可容許測試函數並分部積分後，一個導數移到測試函數。弱式適合分段多項式近似，且自然納入邊界牽引。線彈性桿的雙線性形式為 `a(v,u)=∫EA v'u' dx`；載荷泛函為 `ℓ(v)=∫vb dx + v(L)P`。[2]

### DD2 — Shape functions, strain and stiffness | 形狀函數、應變與剛度

For a two-node bar on `x∈[0,L]`, `N₁=1−x/L`, `N₂=x/L`; therefore `B=[−1/L,1/L]`. The element stiffness is `Kᵉ=∫₀ᴸ BᵀEA B dx`, which gives `(EA/L)[[1,−1],[−1,1]]`. The matrix is symmetric and has a zero-energy rigid translation mode; assembly plus physical constraints removes that mode. For the numerical data in MM1, the diagonal stiffness is `20 MN/m`. [2]

二節點桿在 `x∈[0,L]` 的形狀函數為 `N₁=1−x/L`、`N₂=x/L`，因此 `B=[−1/L,1/L]`。元素剛度 `Kᵉ=∫₀ᴸ BᵀEA B dx`，積分後為 `(EA/L)[[1,−1],[-1,1]]`。矩陣對稱，且有零能量剛體平移模態；組裝後施加物理約束可消除此模態。採用 MM1 的數值，對角剛度為 `20 MN/m`。[2]

### DD3 — Boundary conditions and reactions | 邊界條件與反力

Partition degrees of freedom into prescribed `u_c` and unknown `u_f`. Solve `K_ff u_f = f_f − K_fc u_c`, then recover reactions from `r=Ku−f`. This partitioning preserves the exact prescribed displacement. Penalty enforcement adds a large stiffness and can worsen conditioning; multiplier enforcement adds unknown reactions and a saddle-point system. Choose based on accuracy and solver properties, then check equilibrium: applied force plus reaction should balance. [2]

將自由度分為指定位移 `u_c` 及未知位移 `u_f`，求解 `K_ff u_f = f_f − K_fc u_c`，再由 `r=Ku−f` 求反力。分割法精確維持指定位移。罰函數法會加入很大的剛度，可能使條件數惡化；乘數法增加未知反力，形成鞍點系統。按精度與求解器特性選擇，並檢查外力與反力是否平衡。[2]

### DD4 — Mesh error, singularities and meaningful stress | 網格誤差、奇異點與有意義的應力

A mesh study is an experiment on numerical discretisation: keep geometry, loads, material law and constraints fixed while varying element size or order. Compare the same output definition at each level. Smooth-field displacement and energy often converge more cleanly than local peak stress. At an ideal sharp re-entrant corner, stress may be singular, so a peak value can rise as the mesh is refined; report a structural stress, a finite-distance value or a physically rounded geometry instead. NASA’s handbook documents mesh refinement as a verification activity; Davila (2016) explains that damage models can add length-scale and regularisation issues. [3] [4]

網格研究是對數值離散化進行實驗：固定幾何、載荷、材料律及約束，只改變元素尺寸或階數。每一層網格都比較同一定義的輸出。平滑場的位移與能量通常比局部峰值應力更容易收斂。理想尖銳凹角的應力可能奇異，因此細化網格時峰值可能持續上升；此時應報告結構應力、有限距離應力或具有實際圓角的幾何。NASA 手冊把網格細化列為驗證活動；Davila (2016) 說明損傷模型另有長度尺度與正則化問題。[3] [4]

### DD5 — A model earns credibility through V&V | 透過 V&V 建立模型可信度

Verification includes code checks, equilibrium and energy checks, benchmark comparisons, element tests and mesh studies. Validation compares model outputs with measurements that were not used merely to tune the model, and states the conditions under which the comparison applies. Record sensor uncertainty, material-data provenance and fixture compliance. NASA-HDBK-7009 frames credibility assessment around intended use, verification, validation, uncertainty and input pedigree. [3]

驗證包括程式檢查、平衡與能量檢查、基準題比較、元素測試及網格研究。確認則把模型輸出與量測比較，並說明比較適用的條件；量測不應只用來調參。記錄感測器不確定度、材料資料來源及夾具柔度。NASA-HDBK-7009 以預定用途、驗證、確認、不確定度及輸入資料來源建立可信度評估架構。[3]

## 5. Ten worked solutions | 十個解題範例 (10SL)

Each Python block is standalone and uses only the Python standard library. Run with `python3`; each prints a numerical result or assertion. / 每段 Python 程式都可獨立執行，只使用 Python 標準函式庫。以 `python3` 執行，每段均會列印數值或進行斷言檢查。

### SL1 — One-element axial bar | 單元素軸桿

Use `u=PL/(EA)` with SI units. `E=200 GPa`, `A=100 mm²`, `L=1 m`, `P=1 kN` gives `0.05 mm` extension. / 用 SI 單位代入 `u=PL/(EA)`，所得伸長為 `0.05 mm`。

```python
E, A, L, P = 200e9, 100e-6, 1.0, 1000.0
u = P * L / (E * A)
print(f"extension = {u*1e3:.3f} mm")
assert abs(u*1e3 - 0.05) < 1e-12
```

### SL2 — Assemble two bar elements | 組裝兩個桿元素

Two equal bars in series, each `L=0.5 m`, use global stiffness `EA/L [[1,-1,0],[-1,2,-1],[0,-1,1]]`. With the same material and load, middle displacement is `0.025 mm`, tip displacement `0.05 mm`. / 兩支等長串聯桿的中點位移為 `0.025 mm`，末端位移為 `0.05 mm`。

```python
import numpy as np
E, A, Le, P = 200e9, 100e-6, 0.5, 1000.0
k = E*A/Le
K = k*np.array([[1.,-1.,0.],[-1.,2.,-1.],[0.,-1.,1.]])
u = np.zeros(3)
u[1:] = np.linalg.solve(K[1:,1:], np.array([0.,P]))
print("nodal displacement mm:", u*1e3)
assert np.allclose(u*1e3, [0., 0.025, 0.05])
```

### SL3 — Recover a support reaction | 求支承反力

For a fixed-free bar, equilibrium requires the support reaction to oppose the `1 kN` tip force. / 固定—自由桿的支承反力須與 `1 kN` 端力方向相反。

```python
import numpy as np
K = np.array([[20e6,-20e6],[-20e6,20e6]])
f = np.array([0.,1000.])
u = np.array([0., 1000/20e6])
r = K@u-f
print("reaction N:", r[0])
assert abs(r[0] + 1000) < 1e-9
```

### SL4 — Linear triangular plane-stress element | 線性三角形平面應力元素

For nodes `(0,0),(1,0),(0,1)`, area is `0.5`; with `E=200 GPa`, `ν=0.3`, thickness `t=0.01 m`, the CST matrix has six degrees of freedom. This script checks symmetry and three rigid-body modes. / 三節點座標形成面積 `0.5 m²`；程式檢查六自由度 CST 剛度矩陣的對稱性與三個剛體模態。

```python
import numpy as np
E, nu, t = 200e9, 0.3, 0.01
xy = np.array([[0.,0.],[1.,0.],[0.,1.]])
x, y = xy[:,0], xy[:,1]
area = 0.5*np.linalg.det(np.array([[1,x[0],y[0]],[1,x[1],y[1]],[1,x[2],y[2]]]))
b = np.array([y[1]-y[2],y[2]-y[0],y[0]-y[1]])/(2*area)
c = np.array([x[2]-x[1],x[0]-x[2],x[1]-x[0]])/(2*area)
B = np.zeros((3,6)); B[0,0::2]=b; B[1,1::2]=c; B[2,0::2]=c; B[2,1::2]=b
D = E/(1-nu**2)*np.array([[1,nu,0],[nu,1,0],[0,0,(1-nu)/2]])
Ke = t*area*B.T@D@B
eig = np.linalg.eigvalsh(Ke)
print("area m^2:", area, "near-zero eigenvalues:", sum(abs(eig)<1e-3))
assert np.allclose(Ke,Ke.T) and sum(abs(eig)<1e-3)==3
```

### SL5 — Plane stress versus plane strain | 平面應力與平面應變

For isotropic elasticity, the in-plane plane-stress matrix is `E/(1−ν²)[[1,ν,0],[ν,1,0],[0,0,(1−ν)/2]]`. At `εx=0.001`, `εy=0`, `E=70 GPa`, `ν=0.33`, compute `σx,σy`. / 對薄板平面應力，代入指定應變可求得面內應力。

```python
import numpy as np
E, nu = 70e9, 0.33
D = E/(1-nu**2)*np.array([[1,nu,0],[nu,1,0],[0,0,(1-nu)/2]])
eps = np.array([1e-3,0.,0.])
sigma = D@eps
print("sigma_x, sigma_y MPa:", sigma[:2]/1e6)
assert np.allclose(sigma[:2]/1e6, [78.5546,25.9230], atol=0.001)
```

### SL6 — Gauss integration of a linear bar | 線性桿的高斯積分

The two-point Gauss rule exactly integrates this constant bar stiffness integrand. / 二點高斯積分可精確積分此常數桿剛度被積函數。

```python
import numpy as np
E, A, L = 200e9, 100e-6, 1.0
xi = np.array([-1/np.sqrt(3),1/np.sqrt(3)])
w = np.array([1.,1.])
B = np.array([-1/L,1/L])
J = L/2
K = sum(wi*(B[:,None]@B[None,:])*E*A*J for wi in w)
print("K N/m:\n", K)
assert np.allclose(K, E*A/L*np.array([[1.,-1.],[-1.,1.]]))
```

### SL7 — Mesh refinement for a smooth bar | 平滑桿件的網格細化

For a uniform bar under end load, every linear element predicts the same exact extension; the test checks the solution for 1, 2, 4 and 8 elements. / 均勻桿受端力時，各線性元素網格都應得到相同伸長。

```python
import numpy as np
E, A, L, P = 200e9, 100e-6, 1., 1000.
for n in (1,2,4,8):
    le=L/n; ke=E*A/le
    K=np.zeros((n+1,n+1))
    for e in range(n):
        K[e:e+2,e:e+2]+=ke*np.array([[1.,-1.],[-1.,1.]])
    u=np.zeros(n+1); u[1:]=np.linalg.solve(K[1:,1:],np.r_[np.zeros(n-1),P])
    print(n, "elements:", u[-1]*1e3, "mm")
    assert abs(u[-1]-P*L/(E*A))<1e-12
```

### SL8 — First natural frequency of a single-DOF system | 單自由度系統固有頻率

For `m=2 kg` and `k=8000 N/m`, `ωₙ=√(k/m)=63.25 rad/s`, or `10.07 Hz`. This illustrates the generalized eigenproblem `Kφ=ω²Mφ`. / 這展示廣義特徵值問題 `Kφ=ω²Mφ` 的單自由度特例。

```python
import math
m,k=2.0,8000.0
omega=math.sqrt(k/m); f=omega/(2*math.pi)
print(f"omega={omega:.2f} rad/s, f={f:.2f} Hz")
assert abs(f-10.0658)<0.001
```

### SL9 — Quantify mesh-output change | 量化網格輸出變化

If a declared output changes from `1.82 mm` to `1.80 mm`, relative change against the refined result is `1.11%`. A tolerance must be set for the design use; it is not universal. / 輸出由 `1.82 mm` 變為 `1.80 mm` 時，相對於細網格結果的變化為 `1.11%`。可接受門檻須按設計用途設定。

```python
coarse, fine = 1.82, 1.80
change = abs(coarse-fine)/abs(fine)*100
print(f"relative change = {change:.2f}%")
assert abs(change-1.111111)<1e-5
```

### SL10 — Quantify experiment-model agreement | 量化實驗與模型差異

If measured tip deflection is `2.10±0.05 mm` and FEA predicts `2.02 mm`, the nominal relative error is `3.81%`. Compare uncertainties and test conditions before accepting agreement. / 實驗位移為 `2.10±0.05 mm`、FEA 預測 `2.02 mm` 時，名義相對誤差為 `3.81%`；判斷一致性前須比較不確定度與測試條件。

```python
measured, predicted, uncertainty = 2.10, 2.02, 0.05
error=abs(predicted-measured)/measured*100
print(f"relative error={error:.2f}%; measurement uncertainty={uncertainty:.2f} mm")
assert abs(error-3.8095238)<1e-5
```

## 6. Five course-specific diagrams | 五張本課專屬圖表 (5MR)

### MR1 — From continuum equation to assembled system | 從連續體方程到組裝系統

```mermaid
flowchart LR
  A[Strong form: equilibrium] --> B[Weighted residual]
  B --> C[Integration by parts]
  C --> D[Weak form and boundary traction]
  D --> E[Choose N and B]
  E --> F[Element matrix integral]
  F --> G[Assemble global K and f]
  G --> H[Apply constraints]
  H --> I[Solve and recover stress]
```

### MR2 — Essential and natural boundary data | 本質與自然邊界資料

```mermaid
flowchart TD
  A[Boundary segment] --> B{Known physical quantity?}
  B -->|Displacement u| C[Essential condition]
  C --> D[Prescribe DOF or enforce constraint]
  B -->|Traction t or flux q| E[Natural condition]
  E --> F[Add boundary term to load vector]
  D --> G[Check reactions and equilibrium]
  F --> G
```

### MR3 — Mesh study for a quantity of interest | 目標輸出量的網格研究

```mermaid
flowchart LR
  A[Define output and tolerance] --> B[Freeze physics and BCs]
  B --> C[Coarse mesh solve]
  C --> D[Refine h or raise p]
  D --> E[Compare same output]
  E --> F{Change below stated tolerance?}
  F -->|No| D
  F -->|Yes| G[Report trend, cost, and limitations]
```

### MR4 — FEA verification and validation evidence | FEA 驗證與確認證據

```mermaid
flowchart TD
  A[Intended engineering use] --> B[Conceptual model and assumptions]
  B --> C[Implementation and solver]
  C --> D[Verification: equations solved correctly?]
  D --> E[Benchmark, equilibrium, mesh, sensitivity]
  E --> F[Validation against independent test]
  F --> G[Uncertainty and domain of validity]
  G --> H[Decision with stated confidence]
```

### MR5 — Linear link model to robot-system decision | 由線性連桿模型到機械人系統決策

```mermaid
flowchart LR
  A[Payload and 3R pose] --> B[Link free-body loads]
  B --> C[Beam or solid idealisation]
  C --> D[Material and supports]
  D --> E[FEA displacement and stress]
  E --> F[Mesh and reaction checks]
  F --> G[Compare measured link stiffness]
  G --> H{Deflection affects task accuracy?}
  H -->|Yes| I[Change section or material]
  H -->|No| J[Record margin and assumptions]
```

## 7. Hybrid-system application | 混合系統應用

For a 3R robot arm, begin with a single link and a free-body diagram at the worst payload pose. Model the load path through the link, mounting flange and fasteners. A beam model is efficient for global bending stiffness; a solid or shell model is more appropriate when local joint geometry, wall thickness or stress concentrations control the design. The output should include tip deflection and interface reactions, not only a von Mises contour. Compare predicted stiffness with an independently measured load-deflection curve. For a soft gripper, linear static analysis is only a baseline; large deformation, contact and hyperelastic constitutive behaviour may be necessary. [1] [2] [3]

對 3R 機械臂，先選最不利負載姿態，以單一連桿及自由體圖開始。建模時沿載荷路徑追蹤連桿、安裝法蘭與螺栓。若關心整體彎曲剛度，梁模型較有效率；若局部接頭幾何、壁厚或應力集中控制設計，則採用實體或殼元素。輸出應包括端點撓度與介面反力，不能只交 von Mises 雲圖。以獨立量得的載荷—位移曲線比較預測剛度。軟夾爪的線性靜力分析只作基準；大變形、接觸與超彈性本構可能都需要加入。[1] [2] [3]

## 8. Project submission checklist | 專題交付檢核

Submit a concise model card with intended use, geometry idealisation, element type/order, material source, units, loads and supports. Include one hand calculation or benchmark, at least three systematically related mesh levels for a declared output, a reaction-equilibrium check, solver settings and convergence status. For a validation claim, report test setup, sensor uncertainty, comparison metric and the conditions over which the claim applies. Archive the input deck or script and enough result data for another learner to reproduce the study. NASA-HDBK-7009 recommends reporting model purpose, assumptions, results, uncertainty and credibility evidence in context. [3]

提交簡明模型卡，說明預定用途、幾何理想化、元素種類與階數、材料來源、單位、載荷及支承。附上手算或基準題、至少三個有系統關聯的網格層級及其目標輸出量，並檢查反力平衡、求解器設定與收斂狀態。若聲稱模型已獲確認，須交代測試架設、感測器不確定度、比較指標及適用條件。保存輸入檔或程式及足夠結果資料，讓其他學習者能重現分析。NASA-HDBK-7009 建議依使用情境交代模型目的、假設、結果、不確定度及可信度證據。[3]

## References | 參考資料

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK Mechanical and Automation Engineering course descriptions"
[2]: https://web.mit.edu/kjb/www/Principal_Publications/FEP_Binder.2nd_Edition_7th_Printing%20_1-2021.hybrid.pdf "Klaus-Jürgen Bathe, Finite Element Procedures, Second Edition, 2014"
[3]: https://ntrs.nasa.gov/api/citations/20140002378/downloads/20140002378.pdf "NASA-HDBK-7009 implementation guide, 2013"
[4]: https://ntrs.nasa.gov/citations/20160007808 "Carlos G. Davila, Mesh Convergence Requirements for Composite Damage Models, 2016"
