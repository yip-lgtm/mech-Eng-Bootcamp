# MAEG3010 Mechanics of Materials

**Phase 1 · Foundations | 24-Week Weekend Bootcamp**  
**用途：課程指南與問題導向自學地圖；不是 CUHK 官方講義。**  
**Purpose: a study guide and problem-led learning map; not an official CUHK handout.**

MAEG3010 examines how loads create internal stress and deformation, and how those responses constrain safe component design. CUHK lists linear elasticity, stress and strain, stress–strain relations, loading and deformation, statically indeterminate problems, torsion, shear-force and bending-moment diagrams, beam stress and deflection, thin-walled pressure vessels, columns, and buckling.[1]

MAEG3010 研究外力如何造成內部應力與變形，以及這些反應如何限制安全設計。中大列出的主題包括線彈性、應力與應變、應力–應變關係、載荷與變形、靜不定問題、扭轉、剪力與彎矩圖、梁應力與撓度、薄壁壓力容器、柱及屈曲。[1]

## Learning outcomes and scope

By the end of this guide, you should be able to draw a free-body diagram, recover internal resultants, calculate axial/shear/bending/torsional stresses, transform plane stress, estimate elastic displacement, distinguish determinate from indeterminate structures, check a thin-wall vessel, and estimate elastic column buckling. Each calculation requires an explicit model, unit-consistent inputs, and a statement of what the answer does not represent.

完成本指南後，你應能繪製自由體圖並求內力合力；計算軸向、剪切、彎曲和扭轉應力；轉換平面應力；估算彈性位移；分辨靜定與靜不定結構；檢查薄壁容器；估算彈性柱屈曲。每項計算均須說明模型、統一單位，以及結果的適用範圍。

The sequence follows the bootcamp's **Phase 1 foundations**; it does not assert official CUHK teaching weeks. Use one weekend per block and revisit earlier calculations after each new load case.

以下順序配合 bootcamp 的 **Phase 1 基礎階段**，並非中大官方週次安排。每個單元可用一個週末完成；每學到一種新載荷，都要回頭檢查前面的計算。

## 5MM — five mental models

### 1. Stress is traction resolved on a plane

At a point, stress describes internal force intensity and direction, not the total force alone. In a uniaxial prismatic bar, the average normal stress is \(\sigma=P/A\). For a 10 mm diameter bar carrying 5.00 kN, \(A=\pi(0.010\,m)^2/4=7.854\times10^{-5}\,m^2\), so \(\sigma=63.66\,MPa\). The same force on a smaller area produces larger stress. Cauchy's continuum formulation (1822) expresses traction on a plane with unit normal \(n\) as \(t=\sigma n\); stress is a second-order tensor, not a scalar.[2]

在一點上，應力描述內力強度及方向，而非只有總力。均勻直桿的平均正應力為 \(\sigma=P/A\)。直徑 10 mm 的桿承受 5.00 kN 時，\(A=\pi(0.010\,m)^2/4=7.854\times10^{-5}\,m^2\)，故 \(\sigma=63.66\,MPa\)。同一力作用於較小面積會產生較大應力。Cauchy 在 1822 年的連續體表述以 \(t=\sigma n\) 表示法向為 \(n\) 的平面上的牽引力；應力是二階張量，不是單一純量。[2]

### 2. Strain measures geometry; constitutive law supplies material response

Small axial strain is \(\epsilon=\Delta L/L\). For a 1.00 m steel rod with \(E=200\,GPa\), area \(100\,mm^2\), and axial force 10.0 kN, Hooke's uniaxial relation \(\sigma=E\epsilon\) gives \(\sigma=100\,MPa\), \(\epsilon=5.00\times10^{-4}\), and \(\Delta L=0.500\,mm\). Strain is dimensionless; \(E\) carries Pa. Hooke published *Lectures de potentia restitutiva* in 1678, describing elastic behavior in the context of springs.[3][4]

小變形軸向應變為 \(\epsilon=\Delta L/L\)。若鋼桿長 1.00 m、\(E=200\,GPa\)、截面積 \(100\,mm^2\)，並受 10.0 kN 軸力，Hooke 單軸關係 \(\sigma=E\epsilon\) 得 \(\sigma=100\,MPa\)、\(\epsilon=5.00\times10^{-4}\)、\(\Delta L=0.500\,mm\)。應變無因次，\(E\) 的單位是 Pa。Hooke 於 1678 年出版 *Lectures de potentia restitutiva*，在彈簧脈絡描述彈性行為。[3][4]

### 3. Equilibrium gives resultants; compatibility closes the model

A free-body cut gives \(N,V,M,T\), the axial force, shear force, bending moment, and torque. Equilibrium alone determines these in statically determinate systems. In a redundant system, equilibrium must be combined with deformation compatibility and constitutive relations. For two parallel axial bars sharing a rigid plate, force equilibrium says \(P_1+P_2=P\); equal end displacement gives \(P_1L_1/(A_1E_1)=P_2L_2/(A_2E_2)\). Euler's 1744 work on elastic curves and column stability helped establish mathematical analysis of buckling; the modern Euler load formula remains an ideal elastic-column model.[9]

截取自由體可求軸力 \(N\)、剪力 \(V\)、彎矩 \(M\) 及扭矩 \(T\)。靜定系統可由平衡方程求解。靜不定系統還須加入變形相容條件與本構關係。兩根軸桿共同承托剛性板時，平衡式為 \(P_1+P_2=P\)；端點等位移則為 \(P_1L_1/(A_1E_1)=P_2L_2/(A_2E_2)\)。Euler 於 1744 年對彈性曲線及柱穩定的研究，奠定屈曲分析的數學基礎；現代 Euler 臨界力仍是理想彈性柱模型。[9]

### 4. Geometry selects the section formula

For a circular shaft in elastic torsion, \(\tau=T\rho/J\) and \(\phi=TL/(JG)\). For a solid shaft of diameter 20 mm with \(T=100\,N\,m\), \(J=\pi d^4/32=1.571\times10^{-8}\,m^4\), and surface shear is \(63.66\,MPa\). For a slender beam under elastic bending, \(\sigma_x=-My/I\); material far from the neutral axis carries greater longitudinal stress. The formulas depend on their geometry and kinematic assumptions, not merely the label “beam” or “shaft.”

截面幾何決定可用的公式。圓軸彈性扭轉有 \(\tau=T\rho/J\) 及 \(\phi=TL/(JG)\)。直徑 20 mm 的實心軸承受 \(T=100\,N\,m\) 時，\(J=\pi d^4/32=1.571\times10^{-8}\,m^4\)，表面剪應力為 \(63.66\,MPa\)。細長梁彈性彎曲則有 \(\sigma_x=-My/I\)；離中性軸愈遠的材料承受較大縱向應力。公式取決於幾何與運動學假設，不是只要構件叫「梁」或「軸」便適用。

### 5. Failure is a limit state, not a single universal number

Ductile yielding under multiaxial stress is often screened with von Mises equivalent stress; for plane stress, \(\sigma_{vm}=\sqrt{\sigma_x^2-\sigma_x\sigma_y+\sigma_y^2+3\tau_{xy}^2}\). With \(\sigma_x=80\,MPa\), \(\sigma_y=0\), and \(\tau_{xy}=30\,MPa\), \(\sigma_{vm}=94.34\,MPa\). Compare it with an appropriate yield strength and safety factor; do not use it as a universal fracture criterion. For slender columns, stability may govern before material yield. Saint-Venant's 1855 principle concerns decay of local load-distribution effects away from the loaded region when resultants match; thin structures and nearby geometric discontinuities can extend those effects.[6]

多軸應力下的延性材料屈服，常以 von Mises 等效應力作初步判斷。平面應力公式為 \(\sigma_{vm}=\sqrt{\sigma_x^2-\sigma_x\sigma_y+\sigma_y^2+3\tau_{xy}^2}\)。當 \(\sigma_x=80\,MPa\)、\(\sigma_y=0\)、\(\tau_{xy}=30\,MPa\) 時，\(\sigma_{vm}=94.34\,MPa\)。應與合適的降伏強度及安全係數比較，不能當成通用斷裂準則。細長柱可能在材料降伏前先失穩。Saint-Venant 於 1855 年提出的原則，描述合力與合矩相同時，局部載荷分布差異如何在遠離載荷區後衰減；薄壁結構與鄰近幾何不連續會令影響延伸更遠。[6]

## 3DG — three consequential choices

### 1. Strength-of-materials sequence or continuum-first sequence?

**Applied route:** teach axial bars, torsion, and beams first. It gives fast design calculations for prismatic members and makes equilibrium concrete. **Continuum-first route:** begin with traction, stress/strain tensors, and constitutive laws. It handles arbitrary orientations and connects naturally to soft materials and finite elements. The trade-off is not “correct versus incorrect”: the first route is efficient in its domain; the second makes assumptions and generalization more visible. Use elementary formulas first, then derive one from the continuum field equations so the boundary of validity is explicit.[1][2]

**應用先行路線：**先教軸桿、扭轉和梁。這能快速計算稜柱構件，也讓平衡概念具體化。**連續體先行路線：**先由牽引力、應力／應變張量及本構關係開始。它能處理任意方向，並自然連接軟材料與有限元素。兩者並非「正確與錯誤」之分：前者在適用範圍內高效；後者較早揭示假設及推廣方式。先用初等公式，再由連續體場方程推導其中一式，令適用邊界清楚可見。[1][2]

### 2. Teach yielding and fracture early or after elastic analysis?

**Early failure checks:** every worked stress result is compared with a material limit, so learners see why the calculation matters. **Elastic-first sequencing:** separates equilibrium, compatibility, and deformation from material failure models, reducing cognitive load. A productive compromise is to attach a simple uniaxial yield check to the first bar example, then defer competing multiaxial criteria until stress transformation is mastered. Keep yield, fracture, fatigue, and buckling as distinct limit states.[1][7]

**早教失效檢查：**每個應力例題都與材料極限比較，學員可即時看出計算用途。**先教彈性分析：**把平衡、相容、變形和失效模型分開，減少同時處理的概念。可行的折衷是第一個軸桿例題便做簡單單軸降伏檢查，待掌握應力轉換後再比較多軸準則。降伏、斷裂、疲勞及屈曲應視為不同極限狀態。[1][7]

### 3. Hand solutions first or FEA early?

**Hand-calculation emphasis:** builds load paths, signs, scaling, and checks. **Early finite-element emphasis:** supports complex geometry and boundary conditions but can hide singularities, poor constraints, and mesh dependence. Teach verification with a simple closed-form case before trusting a solver. Saint-Venant reasoning can justify comparing stresses away from load details, but it does not excuse an incorrect resultant or justify reading singular peak stresses as physical design values.[6][8]

**手算優先：**建立載荷路徑、正負號、尺度感及檢查方法。**早期引入有限元素：**可處理複雜幾何與邊界條件，但也可能掩蓋奇異點、錯誤約束和網格依賴。使用求解器前，先用有閉式解的例題驗證。Saint-Venant 思路可解釋為何遠離載荷處可比較載荷細節差異，但不能彌補錯誤的合力，也不能把奇異峰值當作實際設計應力。[6][8]

## 10Q — questions that expose understanding

1. A rod's load doubles while its area halves. By what factor does average normal stress change, and what additional information is needed to predict deformation?
2. How can transverse strain exist when the lateral surface is traction-free? Explain Poisson coupling and distinguish zero traction from zero strain.
3. Why are there two shear-modulus terms in the relation \(G=E/[2(1+\nu)]\), and what assumptions make this isotropic relation valid?
4. A member is statically indeterminate. Which additional equations come from compatibility, and which come from the constitutive law?
5. What do the signs of \(V\) and \(M\) mean in your chosen beam convention? How do you detect an inconsistent shear-force/bending-moment diagram?
6. Why is the maximum bending stress at an extreme fibre for a homogeneous linear-elastic section, and where is that conclusion altered for a composite or unsymmetric section?
7. How does a stress tensor transform when axes rotate, and why do principal directions make shear components vanish?
8. Under what conditions may thin-wall pressure-vessel formulas \(\sigma_h=pr/t\) and \(\sigma_l=pr/(2t)\) be trusted?
9. Why does doubling a column's unsupported length reduce Euler critical force by a factor of four, and when does this ideal result cease to control?
10. For a robot arm carrying payload, how would you combine axial force, bending, torsion, deflection, joint compliance, and local stress concentration into a defensible first-pass check?

1. 桿的外力加倍、截面積減半，平均正應力改變幾倍？預測變形還需要哪些資料？
2. 側面無牽引力時，為何仍可有橫向應變？請解釋泊松耦合，並區分零牽引力與零應變。
3. 關係式 \(G=E/[2(1+\nu)]\) 為何含有剪切模數？此各向同性關係需要甚麼假設？
4. 靜不定構件的相容條件提供甚麼方程？本構關係又提供甚麼方程？
5. 你採用的梁符號慣例中，\(V\) 與 \(M\) 的正負代表甚麼？如何找出剪力圖與彎矩圖不一致之處？
6. 均質線彈性截面為何在最外纖維有最大彎曲應力？複合或非對稱截面會如何改變這個結論？
7. 座標軸旋轉時應力張量如何轉換？主方向為何令剪應力分量消失？
8. 薄壁壓力容器公式 \(\sigma_h=pr/t\) 及 \(\sigma_l=pr/(2t)\) 在甚麼條件下可信？
9. 柱的無支撐長度加倍，Euler 臨界力為何降至四分之一？何時不再由這個理想結果控制？
10. 機械臂承載時，如何把軸力、彎曲、扭轉、撓度、關節柔度及局部應力集中合併成可信的初步檢查？

## 5DD — five deep dives

### DD1. From force to stress tensor

**English.** Stress starts with a cut: the resultant internal force divided by area is only an average. At a point, the local traction depends on the plane normal. In Cauchy's 1822 continuum mechanics, \(t(n)=\sigma n\); for a symmetric stress tensor with no couple stresses, its eigenvectors are principal directions and its eigenvalues are principal stresses. A plane-stress example \(\begin{bmatrix}80&30\\30&40\end{bmatrix}\,MPa\) has principal values \(96.05\) and \(23.95\,MPa\), as worked in MIT's Structural Mechanics notes.[2]

**中文。** 應力由截面切割開始：內力合力除以面積只得平均值。某點的局部牽引力取決於切面法向。Cauchy 於 1822 年的連續體力學以 \(t(n)=\sigma n\) 表示；在沒有偶應力的對稱應力張量中，特徵向量是主方向，特徵值是主應力。MIT 結構力學講義所示的平面應力矩陣 \(\begin{bmatrix}80&30\\30&40\end{bmatrix}\,MPa\)，其主值為 \(96.05\) 與 \(23.95\,MPa\)。[2]

### DD2. Elasticity connects measurable deformation to load

**English.** Strain is a geometric measure; stress–strain law is material data. For small isotropic linear elasticity, \(\sigma=E\epsilon\), \(\tau=G\gamma\), and \(G=E/[2(1+\nu)]\). The last identity assumes isotropy and small-strain linear elasticity. Under uniaxial stress, lateral strain is \(-\nu\sigma/E\), even if the lateral faces carry no traction. OpenStax distinguishes strain from the elastic modulus and notes that proportionality applies only in the low-stress linear range.[4]

**中文。** 應變是幾何量；應力–應變定律則來自材料資料。小變形各向同性線彈性有 \(\sigma=E\epsilon\)、\(\tau=G\gamma\) 及 \(G=E/[2(1+\nu)]\)。最後一式假設材料各向同性並處於小應變線彈性範圍。單軸應力下，橫向應變為 \(-\nu\sigma/E\)，即使側面沒有牽引力仍然如此。OpenStax 將應變與彈性模數分開定義，並指出比例關係只適用於低應力線性範圍。[4]

### DD3. Determinate versus indeterminate structures

**English.** Equilibrium is necessary but may not be sufficient. For a uniform bar with two segments in series, the common axial force is set by equilibrium and the total extension is \(\delta=\sum_i P_iL_i/(A_iE_i)\). For redundant supports, reactions are unknown beyond the available independent equilibrium equations. Add displacement compatibility, then solve with each member's force–deformation relation. A negative computed reaction may indicate that a unilateral support lifts off, so the assumed contact state must be reconsidered.

**中文。** 平衡是必要條件，但未必足夠。兩段均勻桿串聯時，軸力由平衡決定，總伸長為 \(\delta=\sum_i P_iL_i/(A_iE_i)\)。冗餘支承的反力數目超過獨立平衡方程可求範圍。加入位移相容條件，再以各構件的力–變形關係聯立求解。若算出負反力，可能代表只能受壓的單向支承已脫離，必須重新檢查接觸假設。

### DD4. Torsion and bending are section-resultant problems

**English.** A circular shaft has a linear elastic shear-stress distribution \(\tau=T\rho/J\); a slender beam has longitudinal bending stress \(\sigma=-My/I\). These formulas are efficient because their geometry and deformation modes are constrained. Noncircular shafts warp; deep beams develop significant shear deformation; short members near load introduction may violate elementary assumptions. Report the section properties and loading location with each result, not just the peak stress.

**中文。** 圓軸的彈性剪應力按 \(\tau=T\rho/J\) 線性分布；細長梁的縱向彎曲應力為 \(\sigma=-My/I\)。這些公式之所以有效，是因為幾何與變形模式受到限定。非圓軸會翹曲；深梁有顯著剪切變形；載荷引入附近的短構件可能違反初等假設。報告結果時要列出截面性質與載荷位置，不應只寫最大應力。

### DD5. Stability and local load effects

**English.** Euler buckling predicts \(P_{cr}=\pi^2EI/(KL)^2\) for a straight, prismatic, elastic column with ideal end restraints and small initial imperfections. It is an eigenvalue-like bifurcation load, not a general compressive strength. Real columns have initial curvature, residual stress, eccentricity, and inelastic response. Likewise, Saint-Venant's principle says load details become less influential sufficiently far from the application region when resultants match; it is not a license to ignore stress concentrations or thin-wall load paths.[6] [9]

**中文。** Euler 屈曲公式 \(P_{cr}=\pi^2EI/(KL)^2\) 適用於筆直、等截面、彈性柱，並假設端部約束理想、初始缺陷很小。它是類似特徵值的分岔載荷，不是通用抗壓強度。實際柱有初彎曲、殘餘應力、偏心和非彈性反應。同樣地，Saint-Venant 原則指出在合力相同時，載荷施加區以外足夠遠處的應力對細節較不敏感；它不代表可以忽略應力集中或薄壁構件的載荷路徑。[5][6]

## 10SL — worked solutions with executable Python

Run each block with `python3`. The printed values use SI units unless explicitly stated. The snippets use only the Python standard library.

以下程式碼可各自以 `python3` 執行。除非另有說明，列印結果均採 SI 制。程式只使用 Python 標準函式庫。

### SL1. Axial bar stress and extension

A 1.00 m bar has area 100 mm², modulus 200 GPa, and tensile load 10 kN. Compute stress and extension. Convert area to \(1.00\times10^{-4}\,m^2\); then \(\sigma=100\,MPa\), \(\delta=PL/(AE)=0.500\,mm\).

```python
P, L, A, E = 10_000.0, 1.0, 100e-6, 200e9
sigma = P / A
delta = P * L / (A * E)
print(f"stress={sigma/1e6:.2f} MPa; extension={delta*1e3:.3f} mm")
```

### SL2. Thermal expansion restrained by a fixed support

A steel rod has \(L=0.80\,m\), \(A=200\,mm^2\), \(E=200\,GPa\), \(\alpha=12\times10^{-6}/K\), and temperature rise 40 K. Full axial restraint gives \(\sigma=-E\alpha\Delta T=-96\,MPa\) and reaction magnitude 19.2 kN. This assumes uniform temperature and linear elasticity.

```python
E, alpha, dT, A = 200e9, 12e-6, 40.0, 200e-6
sigma = -E * alpha * dT
reaction = abs(sigma) * A
print(f"stress={sigma/1e6:.1f} MPa; reaction={reaction/1e3:.1f} kN")
```

### SL3. Two bars share a rigid plate

Two parallel bars support a rigid plate under 12 kN. Bar 1: \(L_1=1.0\,m\), \(A_1=100\,mm^2\), \(E_1=200\,GPa\). Bar 2: \(L_2=0.8\,m\), \(A_2=150\,mm^2\), \(E_2=70\,GPa\). Equal extension and force equilibrium give \(P_1=7.06\,kN\), \(P_2=4.94\,kN\), and common extension \(0.353\,mm\).

```python
P = 12_000.0
L1, A1, E1 = 1.0, 100e-6, 200e9
L2, A2, E2 = 0.8, 150e-6, 70e9
k1, k2 = A1 * E1 / L1, A2 * E2 / L2
P1, P2 = P * k1 / (k1 + k2), P * k2 / (k1 + k2)
delta = P1 / k1
print(f"P1={P1/1e3:.2f} kN; P2={P2/1e3:.2f} kN; delta={delta*1e3:.3f} mm")
```

### SL4. Circular shaft in torsion

A solid shaft of diameter 20 mm transmits 100 N·m. Compute the maximum elastic shear stress. \(J=\pi d^4/32\), and \(\tau_{max}=T(d/2)/J=63.66\,MPa\).

```python
from math import pi
T, d = 100.0, 0.020
J = pi * d**4 / 32
tau = T * (d / 2) / J
print(f"J={J:.4e} m^4; tau_max={tau/1e6:.2f} MPa")
```

### SL5. Simply supported beam with central point load

A 2.0 m beam carries a central 1.0 kN load. Reactions are 500 N each. With \(E=200\,GPa\) and \(I=8.0\times10^{-6}\,m^4\), maximum moment is 500 N·m and midspan deflection magnitude is \(PL^3/(48EI)=0.104\,mm\).

```python
P, L, E, I = 1_000.0, 2.0, 200e9, 8.0e-6
RA = RB = P / 2
Mmax = P * L / 4
delta = P * L**3 / (48 * E * I)
print(f"RA=RB={RA:.1f} N; Mmax={Mmax:.1f} N m; delta={delta*1e3:.3f} mm")
```

### SL6. Plane-stress principal values

For \(\sigma_x=80\,MPa\), \(\sigma_y=40\,MPa\), and \(\tau_{xy}=30\,MPa\), use the Mohr-circle center and radius. Principal stresses are 96.06 MPa and 23.94 MPa; the principal-axis angle is 28.15° from the x axis under the selected transformation convention.[2]

```python
from math import hypot, atan2, degrees
sx, sy, txy = 80.0, 40.0, 30.0  # MPa
center = (sx + sy) / 2
radius = hypot((sx - sy) / 2, txy)
s1, s2 = center + radius, center - radius
theta = 0.5 * degrees(atan2(2 * txy, sx - sy))
print(f"principal={s1:.2f}, {s2:.2f} MPa; theta={theta:.2f} deg")
```

### SL7. Combined bending and torsion with von Mises screen

A solid 20 mm diameter shaft carries bending moment 80 N·m and torque 60 N·m. At the outer surface, \(\sigma_b=32M/(\pi d^3)=101.86\,MPa\), \(\tau=16T/(\pi d^3)=38.20\,MPa\), and plane-stress von Mises value is 121.46 MPa. This is a ductile-yield screening calculation, not a fatigue or fracture assessment.

```python
from math import pi, sqrt
d, M, T = 0.020, 80.0, 60.0
sigma = 32 * M / (pi * d**3)
tau = 16 * T / (pi * d**3)
vm = sqrt(sigma**2 + 3 * tau**2)
print(f"bending={sigma/1e6:.2f} MPa; torsion={tau/1e6:.2f} MPa; von_mises={vm/1e6:.2f} MPa")
```

### SL8. Thin-walled cylindrical pressure vessel

A closed-end vessel has internal pressure 2.0 MPa, radius 0.10 m, and wall thickness 2.0 mm. Thin-wall membrane estimates are hoop stress 100 MPa and longitudinal stress 50 MPa. The thickness-to-radius ratio is 0.02; check end effects, joints, corrosion allowance, and applicable pressure-vessel code before design use.[1]

```python
p, r, t = 2.0e6, 0.10, 0.002
sigma_hoop = p * r / t
sigma_long = p * r / (2 * t)
print(f"hoop={sigma_hoop/1e6:.1f} MPa; longitudinal={sigma_long/1e6:.1f} MPa; t/r={t/r:.3f}")
```

### SL9. Euler column buckling

A pinned-pinned steel column has \(L=1.5\,m\), \(E=200\,GPa\), and \(I=1.0\times10^{-6}\,m^4\). With \(K=1\), ideal Euler critical load is 877.3 kN. Its actual capacity may be lower because of imperfections, residual stress, yielding, or eccentricity.[5]

```python
from math import pi
E, I, L, K = 200e9, 1.0e-6, 1.5, 1.0
Pcr = pi**2 * E * I / (K * L)**2
print(f"Euler critical load={Pcr/1e3:.1f} kN")
```

### SL10. Robot-link first-pass bending check

A cantilever robot link is 0.40 m long and carries a 20 N tip load. For a rectangular section 20 mm wide by 10 mm deep, with the 10 mm dimension along the bending depth, \(I=bh^3/12\). Root moment is 8.0 N·m, peak elastic bending stress is 24 MPa, and tip deflection for \(E=70\,GPa\) is 3.657 mm. This excludes joint compliance, stress concentrations, shear deformation, and dynamic amplification.

```python
P, L, b, h, E = 20.0, 0.40, 0.020, 0.010, 70e9
I = b * h**3 / 12
M = P * L
sigma = M * (h / 2) / I
delta = P * L**3 / (3 * E * I)
print(f"root moment={M:.2f} N m; stress={sigma/1e6:.2f} MPa; tip deflection={delta*1e3:.3f} mm")
```

## 5MR — five Mechanics of Materials diagrams

### 1. From external loading to section stress

```mermaid
flowchart LR
    A[External loads and supports] --> B[Free-body diagram]
    B --> C[Equilibrium reactions]
    C --> D[Cut section]
    D --> E[Internal resultants N V M T]
    E --> F[Section geometry A I J]
    F --> G[Stress field]
    G --> H[Material limit and design check]
```

### 2. Linear-elastic uniaxial response

```mermaid
xychart-beta
    title "Linear elastic bar: stress versus strain"
    x-axis "Strain (microstrain)" [0, 100, 200, 300, 400, 500]
    y-axis "Stress (MPa)" 0 --> 100
    line [0, 20, 40, 60, 80, 100]
```

### 3. Simply supported beam: load, shear, and moment

```mermaid
flowchart TB
    subgraph Beam[Simply supported beam with centre load P]
      L[Pin A] --- X[Midspan load P downward] --- R[Roller B]
    end
    L --> S[Reaction A = P/2]
    R --> T[Reaction B = P/2]
    S --> V[Shear: +P/2 then -P/2]
    T --> V
    V --> M[Moment: triangular; maximum PL/4 at midspan]
```

### 4. Stress transformation and principal axes

```mermaid
flowchart LR
    A[Stress components sigma_x sigma_y tau_xy] --> B[Rotate axes by theta]
    B --> C[Mohr circle rotates by 2 theta]
    C --> D[Principal direction]
    D --> E[Shear component equals zero]
    E --> F[Principal stresses sigma_1 and sigma_2]
```

### 5. Column stability decision path

```mermaid
flowchart TD
    A[Compression member] --> B{Slender member and elastic range?}
    B -->|Yes| C[Estimate Euler Pcr = pi^2 E I / KL squared]
    B -->|No| D[Use inelastic column or material-strength model]
    C --> E[Check end restraint K and effective length]
    E --> F[Account for crookedness eccentricity and residual stress]
    D --> F
    F --> G[Compare factored demand and resistance]
```

## Applied link: robot arm and soft gripper

For a rigid robot arm, begin with the tool payload and gravity. Resolve the resulting joint reactions and root bending moment. At a candidate section, calculate axial stress and bending stress, then include torsional shear if the payload is offset. Check combined stress against an appropriate material model, and check deflection against positioning tolerance. For a first-pass static cantilever, \(M_{root}=PL\), \(\sigma_{max}=Mc/I\), and \(\delta_{tip}=PL^3/(3EI)\).

剛性機械臂先由工具端載荷及重力開始，求關節反力與根部彎矩。在候選截面計算軸向和彎曲應力；若載荷偏心，再加入扭轉剪應力。合併應力須與適當材料模型比較，撓度則須對照定位公差。靜態懸臂初估可用 \(M_{root}=PL\)、\(\sigma_{max}=Mc/I\) 及 \(\delta_{tip}=PL^3/(3EI)\)。

A soft-gripper wall needs a different constitutive model when strains are large, the response is nonlinear, or the material is viscoelastic. The small-strain linear-elastic equations remain useful as a deliberately limited baseline, not as a substitute for hyperelastic or time-dependent characterization. At gripper attachments, local load transfer and geometry may dominate the nominal membrane stress.

軟夾爪壁若有大應變、非線性反應或黏彈性，便需要不同本構模型。小應變線彈性方程可作有限定的基線，但不能取代超彈性或時間相依材料測試。夾爪連接處的局部載荷傳遞與幾何，可能比名義膜應力更具控制性。

## Study sequence and deliverables

1. **Load paths and axial response:** draw three free-body diagrams; solve one stepped bar and one thermal-restraint case. Deliver a one-page calculation with units and sign convention.
2. **Stress transformation and material response:** calculate principal stresses for one plane-stress state; compare maximum shear and von Mises screens for a ductile material. Deliver a short bilingual explanation of the assumptions.
3. **Torsion and beam actions:** draw torque, shear-force, and bending-moment diagrams for a motor shaft and a simply supported beam. Verify at least one result by hand and Python.
4. **Deflection and indeterminacy:** solve one beam-deflection problem and one redundant axial member by compatibility. Deliver a check that equilibrium, compatibility, and force–deformation relations all hold.
5. **Pressure vessels and buckling:** calculate membrane stresses for a thin cylinder and Euler load for a column. State thickness/slenderness assumptions and name the failure mode that could supersede each estimate.
6. **Capstone robot link:** submit a 2–4 page design note for one 3R arm link under self-weight and payload. Include a dimensioned free-body diagram, internal resultants, combined-stress screen, tip-deflection estimate, factor-of-safety statement, and a paragraph on omitted joint, fatigue, dynamic, and local effects.

1. **載荷路徑與軸向反應：**繪製三張自由體圖；求解一個變截面桿及一個受熱約束問題。交一頁計算，列明單位與正負號慣例。
2. **應力轉換與材料反應：**求一組平面應力的主應力；比較延性材料的最大剪應力與 von Mises 判斷。以中英雙語簡述假設。
3. **扭轉與梁內力：**為馬達軸與簡支梁繪製扭矩、剪力及彎矩圖。至少以手算及 Python 各核對一項結果。
4. **撓度與靜不定：**求一個梁撓度問題及一個冗餘軸桿相容問題。交代平衡、相容和力–變形關係均成立的檢查。
5. **壓力容器與屈曲：**計算薄壁圓筒膜應力及柱 Euler 載荷。列明壁厚／細長假設，並指出可能取代該估算的失效模式。
6. **機械臂連桿總結作業：**提交 2–4 頁的單一 3R 機械臂連桿設計說明，考慮自重及載荷。內容包括標尺寸的自由體圖、內力合力、組合應力初檢、末端撓度估算、安全係數陳述，以及關於關節、疲勞、動態和局部效應的遺漏說明。

## References

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK Mechanical and Automation Engineering course descriptions"
[2]: https://ocw.mit.edu/courses/2-080j-structural-mechanics-fall-2013/a2e1b809154b9ea913e5a79896cd9943_MIT2_080JF13_Recitation2.pdf "MIT Structural Mechanics stress transformations and Mohr circle"
[3]: https://digitalcollections.library.cmu.edu/node/68323 "Carnegie Mellon University digital collection of Hooke 1678"
[4]: https://openstax.org/books/university-physics-volume-1/pages/12-3-stress-strain-and-elastic-modulus "OpenStax stress strain and elastic modulus"
[5]: https://archive.org/details/bim_early-english-books-1641-1700_lectures-de-potentia-res_hooke-robert_1678 "Robert Hooke Lectures de potentia restitutiva 1678"
[6]: https://www.comsol.com/blogs/applying-and-interpreting-saint-venants-principle "Applying and interpreting Saint-Venant's principle"
[7]: https://web.stanford.edu/class/me111/handouts/lecture_21.pdf "Stanford lecture on von Mises yield criterion"
[8]: https://ocw.mit.edu/courses/2-080j-structural-mechanics-fall-2013/ "MIT OpenCourseWare Structural Mechanics"
[9]: https://boulderschool.yale.edu/sites/default/files/files/euler_1744.pdf "W. A. Oldfather on Euler 1744 elastic curves"
