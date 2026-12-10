# EEEN3030 Engineering Materials

**Phase 1 foundations | 24-Week Weekend Bootcamp | Priority: ★★★**  
**用途：** 本頁是 Engineering Materials 的完整自學指南，支援機械連桿、軟體致動器、感測器與混合式機械人設計。校方公開頁確認 CUHK MAE 設有 Mechanical & Automation Engineering B.Eng.，但此頁不把 bootcamp 內容冒稱為校方正式大綱。[1]

材料工程的主線是「成分與製程 → 結構與缺陷 → 性質 → 元件表現」。選材時必須同時指定載荷、環境、製造方法、失效模式與量測條件；單一強度數值不能代表完整設計。[2]

## 建議學習次序

本指南按學習依賴安排，不代表 CUHK 官方週次。先學晶體、缺陷與應力應變，再學強化、相變和擴散，最後完成選材及原型驗證。每一階段均以可計算的設計問題收束。

1. 定義材料、載荷和環境；辨識金屬、陶瓷、聚合物與複合材料的差別。
2. 由鍵結、晶體結構、晶粒與缺陷連接材料微觀結構和宏觀性質。
3. 讀取應力—應變曲線，區分剛度、屈服、延性、韌性和硬度。
4. 用位錯、晶粒尺寸、固溶與熱處理解釋強化與脆化。
5. 用相圖及擴散定性、定量推理熱處理和製程。
6. 依目標性能、成本、加工與失效模式選材，建立測試計畫。

## 1. Five mental models (5MM)

### 1.1 Processing–structure–properties–performance is a causal chain

**EN.** Processing changes structure; structure changes measured properties; properties only matter through component performance. For example, cold rolling raises dislocation density in a metal, often raising yield strength while reducing ductility. A formed bracket must therefore be checked for both load capacity and remaining bendability. This framework is associated with the modern materials-science synthesis represented by William D. Callister and David G. Rethwisch (2018, 10th ed.).[2]

**中文。** 製程改變結構，結構改變可量度的性質，而性質最終要回到元件表現。冷軋增加金屬位錯密度，通常提高降伏強度但降低延性。因此彎折支架不能只檢查承載，也要檢查成形後剩餘延性。Callister 與 Rethwisch 2018 年第十版以此材料科學框架組織課程。[2]

### 1.2 Stress–strain curves answer different design questions

**EN.** Engineering stress and strain are σ=F/A₀ and ε=ΔL/L₀. In the linear elastic range, Young’s modulus is E=σ/ε. E measures stiffness, yield strength marks the onset of significant permanent deformation, and the area under a tensile curve to fracture measures tensile toughness per unit volume. These are distinct quantities.[3]

**中文。** 工程應力與應變為 σ=F/A₀、ε=ΔL/L₀；線彈性範圍內 E=σ/ε。E 代表剛度，降伏強度表示顯著永久變形開始，拉伸曲線至斷裂的面積代表單位體積吸收能量。三者不可互換。[3]

### 1.3 Defects are both barriers and carriers of deformation

**EN.** Dislocations allow crystalline metals to plastically deform at stresses far below the ideal strength of a perfect lattice. Obstacles to dislocation motion—solute atoms, precipitates, and grain boundaries—can raise yield stress. The Hall–Petch form σᵧ=σ₀+kᵧd⁻¹ᐟ² describes a common grain-size trend over a material- and regime-dependent range; it is not a universal law at every nanoscale.[4]

**中文。** 位錯令晶體金屬能在遠低於理想晶格強度的應力下塑性變形。溶質原子、析出物與晶界會阻礙位錯移動，因而可提高降伏應力。Hall–Petch 關係 σᵧ=σ₀+kᵧd⁻¹ᐟ² 描述常見晶粒尺寸趨勢，但適用範圍依材料與尺寸區間而定，並非所有奈米晶粒條件下都成立。[4]

### 1.4 Failure depends on geometry, defects and loading mode

**EN.** A brittle ceramic can tolerate high compressive stress yet fail under modest tension because cracks amplify local tensile stress. Fracture mechanics expresses the mode-I stress-intensity factor as Kᴵ=Yσ√(πa); failure is expected when Kᴵ reaches the material’s fracture toughness Kᴵᶜ under the model’s assumptions. Surface finish, flaw size and residual stress therefore matter alongside nominal strength.

**中文。** 陶瓷可承受很高壓應力，卻可能在較低拉應力下因裂紋尖端應力集中而破壞。第一型應力強度因子為 Kᴵ=Yσ√(πa)；在模型假設下，當 Kᴵ 達到材料斷裂韌性 Kᴵᶜ 時預期失效。因此表面品質、缺陷尺寸和殘留應力都與名義強度同樣重要。

### 1.5 Selection is an objective-and-constraint problem

**EN.** Material selection begins with function, constraints, objective and free variables. For a stiffness-limited tie of fixed length, minimizing mass gives the material index M=E/ρ to maximize. For a bending-limited beam, the index differs because section geometry enters the stiffness equation. Ashby’s approach turns trade-offs into explicit screening and ranking rather than a “best material” without context.[5]

**中文。** 選材先定義功能、限制、目標與可變參數。固定長度、剛度受限的拉桿若要減重，應最大化材料指標 M=E/ρ。受彎曲剛度限制的樑則有不同指標，因截面幾何會進入剛度方程。Ashby 方法把取捨轉成明確篩選與排序，避免脫離情境談「最佳材料」。[5]

## 2. Three productive disagreements (3DG)

### 2.1 Is maximizing strength the right first move?

**View A — strength-first.** A compact robot arm needs high allowable stress and low mass. A high specific-strength material can reduce section area and inertia.

**View B — stiffness, fatigue and damage tolerance first.** A robot link may be limited by tip deflection, vibration, joints or fatigue rather than static yield. A stronger alloy does not automatically have a larger Young’s modulus; common aluminium alloys remain near 70 GPa while steels are near 200 GPa, although exact values depend on alloy and condition.[3]

**Resolution.** Write the constraint first. For deflection, solve beam geometry and E; for yield, compare allowable stress after safety factors; for cyclic use, obtain fatigue data for the actual surface, joint and environment. Ashby’s performance-index method formalizes this distinction.[5]

**中文。** 觀點 A 先追求比強度，以減少機械臂質量與慣量。觀點 B 認為連桿可能先受撓度、振動、接頭或疲勞限制；高強度不代表高楊氏模數。常見鋁合金的 E 約 70 GPa，鋼約 200 GPa，但數值隨合金與狀態改變。[3] 正確做法是先寫限制條件，再依撓度、降伏或循環壽命選指標與測試資料。[5]

### 2.2 Should microstructure or handbook properties lead design?

**View A — start with measured component-level properties.** Design needs traceable modulus, yield, fatigue and environmental data. Values must match product form, heat treatment, temperature and loading direction.

**View B — explain through microstructure.** A handbook number cannot safely transfer across cast, wrought, additively manufactured or heat-treated products. Microstructure explains anisotropy, defects and property scatter. NIST’s 2003 report on CMOS-processed Al–0.5% Cu thin films found tensile strength and elongation below comparable pure electron-beam-evaporated films, illustrating process-specific behavior.[6]

**Resolution.** Use verified data for preliminary sizing, then identify the processing route and validate representative coupons or components. The two views serve different stages; neither replaces the other.

**中文。** 觀點 A 從可追溯的元件性質開始，但資料必須匹配產品形態、熱處理、溫度與載荷方向。觀點 B 強調微結構，因鑄造、鍛造、積層製造和熱處理會改變缺陷、方向性與散佈。NIST 2003 年研究指出，完成 CMOS 製程的 Al–0.5% Cu 薄膜，其拉伸強度與伸長率低於相應的純鋁電子束蒸鍍薄膜，說明製程會改變性質。[6] 初步設計可用經核實的資料，定案前再用代表性試片或元件驗證。

### 2.3 Is a polymer actuator specified by Shore hardness or modulus?

**View A — Shore hardness is practical.** It is quick for incoming inspection and can detect batch or cure differences when geometry, temperature and test method are controlled.

**View B — use constitutive and device-level behavior.** Shore hardness is an indentation response, not a direct substitute for tensile modulus, hysteresis, tear strength, stress relaxation or cyclic fatigue. Soft-actuator performance also depends on geometry, reinforcement and operating strain.

**Resolution.** Use Shore hardness as a controlled screening measurement. Characterize tensile or compression response and cyclic actuation on the same cured material and relevant temperature. Do not infer an exact Young’s modulus from a Shore reading without a validated material-specific calibration.

**中文。** Shore 硬度適合在固定試樣、溫度與方法下快速比較批次，但它是壓痕反應，不能直接取代拉伸模數、遲滯、撕裂強度、應力鬆弛或疲勞。軟致動器還受幾何、限伸層和操作應變影響。應把硬度當作受控篩檢，再量測實際固化材料的拉壓曲線與循環致動；沒有材料專屬校正時，不可由 Shore 值直接推得精確 E。

## 3. Ten deep questions (10Q)

1. **EN:** Why does cold work usually increase the yield strength of a metal while reducing its ductility? **中：** 為何冷加工通常提高金屬降伏強度，卻降低延性？
2. **EN:** What separates Young’s modulus, yield strength, ultimate tensile strength and toughness on a tensile test? **中：** 拉伸試驗中，楊氏模數、降伏強度、抗拉強度與韌性分別代表甚麼？
3. **EN:** Why can a ceramic be strong in compression but unreliable in tension? **中：** 為何陶瓷抗壓能力高，抗拉卻較易受缺陷控制？
4. **EN:** What does a binary phase diagram predict at a specified temperature and composition, and what kinetic information does it omit? **中：** 二元相圖能在指定溫度與成分下預測甚麼？它沒有提供哪些動力學資訊？
5. **EN:** How does diffusion length scale with time, and how would this affect a heat-treatment schedule? **中：** 擴散長度如何隨時間變化？這對熱處理時程有何影響？
6. **EN:** Why can increasing strength by grain refinement or work hardening complicate forming or fatigue design? **中：** 細化晶粒或加工硬化提升強度後，為何可能令成形或疲勞設計更複雜？
7. **EN:** Choose between aluminium, titanium and CFRP for a robot link. Which constraint—stiffness, mass, joints, impact, cost or manufacturing—changes the ranking? **中：** 鋁、鈦與 CFRP 哪種適合機械臂連桿？哪些剛度、質量、接頭、撞擊、成本或製程限制會改變排名？
8. **EN:** How do welding or additive manufacturing create residual stress, and how might that stress combine with service loading? **中：** 焊接或積層製造如何形成殘留應力？它如何與服役載荷疊加？
9. **EN:** What does hardness measure, and why is it not interchangeable with tensile strength for every material and condition? **中：** 硬度量度甚麼？為何不能在所有材料與條件下與拉伸強度互換？
10. **EN:** For an Ecoflex-like soft gripper, why can operating strain, geometry and hysteresis matter more than ultimate tensile strength? **中：** 對類 Ecoflex 軟夾爪，為何操作應變、幾何與遲滯可能比極限拉伸強度更重要？

## 4. Five deep dives (5DD)

### 4.1 Crystal structure, defects and plasticity

**English.** Metallic bonding is nondirectional, which permits dislocation glide along crystallographic slip systems. Plastic strain accumulates as dislocations move. Work hardening occurs as dislocations interact and obstruct further motion. Grain boundaries and solute atoms add further barriers. This explains why processing history matters: two specimens with identical nominal chemistry can have different yield strength and ductility. The Hall–Petch relation σᵧ=σ₀+kᵧd⁻¹ᐟ² is a useful first model for many polycrystalline metals, with parameters measured for the material and valid range.[2] [4]

**中文。** 金屬鍵沒有強方向性，讓位錯能沿晶體滑移系移動。位錯移動累積塑性應變；位錯彼此交互作用並阻礙後續移動，形成加工硬化。晶界和溶質原子也會增加阻力。這說明製程歷史很重要：名義成分相同的試件仍可有不同降伏強度與延性。對許多多晶金屬，Hall–Petch 式 σᵧ=σ₀+kᵧd⁻¹ᐟ² 可作第一近似，但參數須按材料實測，且須確認適用範圍。[2] [4]

### 4.2 Reading a tensile curve without mixing properties

**English.** Engineering stress uses original area A₀; engineering strain uses original length L₀. In the elastic region, slope gives E. The 0.2% offset yield convention estimates the onset of permanent strain when no sharp yield point exists. Ultimate tensile strength is the maximum engineering stress; after necking it does not equal the local true stress. Elongation at fracture indicates ductility, while energy absorbed per volume to fracture indicates toughness. OpenStax’s treatment gives the definitions and emphasizes that elastic modulus is an observed, measured relation.[3]

**中文。** 工程應力用原始截面 A₀，工程應變用原始長度 L₀。彈性區斜率為 E。沒有明顯降伏點時，可用 0.2% 偏移法估計永久應變開始。抗拉強度是最大工程應力；頸縮後它不等於局部真應力。斷裂伸長率表示延性，斷裂前單位體積吸收能量則表示韌性。OpenStax 對此等定義作出說明，並指出彈性模數是實驗量度的關係。[3]

### 4.3 Phase diagrams are equilibrium maps, not time machines

**English.** A binary equilibrium diagram maps stable phases against temperature and composition. At a point inside a two-phase field, a horizontal tie line identifies the equilibrium phase compositions. The lever rule gives phase fractions by opposite tie-line segment lengths. The diagram alone does not state how quickly equilibrium is reached. Diffusion, nucleation and cooling rate determine whether a real process approaches the equilibrium prediction. This distinction prevents a common error: reading an equilibrium phase fraction as an instantaneous microstructure.

**中文。** 二元平衡相圖描述穩定相隨溫度與成分的變化。在兩相區，水平聯繫線給出兩相平衡成分；槓桿定則以聯繫線兩側的反向線段長度求相分率。相圖本身不表示達到平衡所需時間。擴散、成核與冷卻速度決定實際製程是否接近平衡，因此不能把平衡相分率直接當成即時顯微組織。

### 4.4 Diffusion sets a length scale for processing

**English.** Fick’s first law for one-dimensional steady diffusion is J=−D(dc/dx), where J is molar flux in mol·m⁻²·s⁻¹, D is diffusivity in m²·s⁻¹ and c is concentration in mol·m⁻³. The negative sign means flux points down the concentration gradient. For constant D, the characteristic diffusion distance scales as ℓ≈√(Dt); the exact coefficient depends on geometry and boundary conditions. Doubling treatment time increases this characteristic length only by √2. Diffusion therefore links temperature and time to coating, homogenization and heat-treatment depth.

**中文。** 一維穩態擴散的 Fick 第一定律為 J=−D(dc/dx)，J 單位 mol·m⁻²·s⁻¹，D 單位 m²·s⁻¹，濃度 c 單位 mol·m⁻³。負號表示通量沿濃度下降方向。D 固定時，特徵擴散距離約按 ℓ≈√(Dt) 縮放；精確係數取決於幾何和邊界條件。處理時間加倍，特徵距離只增加至 √2 倍。擴散將溫度與時間連接到塗層、均質化和熱處理深度。

### 4.5 Select a material for the actual robot link

**English.** Begin with a free-body diagram and decide whether the arm is limited by bending stiffness, yield, buckling, fatigue or impact. For a slender cantilever with end load F, small-deflection theory gives δ=FL³/(3EI), where I is the second moment of area. The same material can be made much stiffer by changing section geometry because I depends strongly on section depth. Then compare density, joining, corrosion, repair and cost. A CFRP laminate adds direction-dependent stiffness and joint-design issues; an isotropic metal may be easier to machine and inspect. Ashby’s charts help screen candidates, but coupon tests and a prototype settle process-specific uncertainty.[5]

**中文。** 先畫自由體圖，判斷機械臂受彎曲剛度、降伏、挫屈、疲勞或撞擊限制。端載荷 F 下的細長懸臂梁小撓度為 δ=FL³/(3EI)，I 是截面二次矩。因 I 強烈依賴截面深度，改變幾何往往比換材料更有效。接著比較密度、接合、腐蝕、維修與成本。CFRP 疊層有方向性剛度和接頭設計問題；各向同性金屬通常較易加工和檢查。Ashby 圖適合篩選，製程相關不確定性則由試片與原型測試確認。[5]

## 5. Ten worked solutions (10SL)

每題提供可直接以 `python3` 執行的計算。程式只用 Python 標準函式庫；工程例題數值是明示假設，不是材料認證值。

### 5.1 Tensile stress and elastic extension

A steel test bar has A₀=20 mm², L₀=100 mm, F=4.0 kN and E=200 GPa. Compute engineering stress, elastic strain and extension. Assume uniaxial linear elasticity. 

一鋼試棒截面 A₀=20 mm²、長 L₀=100 mm，受拉力 F=4.0 kN，假設 E=200 GPa 且仍在線彈性範圍。求工程應力、應變與伸長量。

```python
F, A, L, E = 4000.0, 20e-6, 0.100, 200e9
stress = F / A
strain = stress / E
extension = strain * L
print(f"stress={stress/1e6:.1f} MPa, strain={strain:.5f}, extension={extension*1e3:.3f} mm")
```

**Answer / 答案:** σ=200 MPa, ε=0.00100, ΔL=0.100 mm. The calculation is valid only if the bar remains elastic and the area/force assumptions hold. / 若材料仍在線彈性範圍且截面、載荷假設成立，此計算適用。

### 5.2 Check yielding with a safety factor

A link carries 6 kN through a 30 mm² net section. Its specified yield strength is 300 MPa. Find yield factor of safety n=σᵧ/σ and determine whether n≥2.0.

連桿以 30 mm² 淨截面承受 6 kN，指定降伏強度 300 MPa。計算 n=σᵧ/σ，檢查是否達到 2.0。

```python
F, A, yield_strength = 6000.0, 30e-6, 300e6
stress = F / A
n = yield_strength / stress
print(f"stress={stress/1e6:.1f} MPa, n={n:.2f}, pass={n >= 2.0}")
```

**Answer / 答案:** σ=200 MPa and n=1.50; it fails the stated n≥2.0 criterion. Increase net area to at least 40 mm² under the same uniaxial assumptions, then check holes, fatigue and buckling. / n=1.50，未達標；同一單軸假設下淨面積至少 40 mm²，之後仍須檢查孔洞、疲勞與挫屈。

### 5.3 Grain refinement trend

Use σᵧ=σ₀+kᵧd⁻¹ᐟ² with σ₀=50 MPa, kᵧ=0.70 MPa·m¹ᐟ². Estimate yield stress at d=25 μm and d=6.25 μm. These are illustrative fitted parameters, not universal constants.

使用 σᵧ=σ₀+kᵧd⁻¹ᐟ²，σ₀=50 MPa、kᵧ=0.70 MPa·m¹ᐟ²，估算 d=25 μm 及 6.25 μm 的降伏應力。參數僅作示例擬合值。

```python
sigma0, ky = 50.0, 0.70  # MPa, MPa*sqrt(m)
for d_um in (25.0, 6.25):
    d_m = d_um * 1e-6
    sigma = sigma0 + ky / (d_m ** 0.5)
    print(f"d={d_um:g} um: sigma_y={sigma:.1f} MPa")
```

**Answer / 答案:** 190 MPa at 25 μm and 330 MPa at 6.25 μm. Quartering d doubles d⁻¹ᐟ², but this trend must be checked against measured material behavior and the model’s valid grain-size regime.[4]

### 5.4 Diffusion length estimate

For a constant diffusivity D=1.0×10⁻¹⁴ m²/s and treatment time t=4 h, estimate ℓ=√(Dt). Repeat for 16 h.

固定擴散係數 D=1.0×10⁻¹⁴ m²/s，處理 4 小時，估算 ℓ=√(Dt)，並比較 16 小時。

```python
from math import sqrt
D = 1.0e-14
for hours in (4.0, 16.0):
    length = sqrt(D * hours * 3600.0)
    print(f"t={hours:g} h: length={length*1e6:.2f} um")
```

**Answer / 答案:** 12.0 μm at 4 h and 24.0 μm at 16 h. This is a characteristic scale, not a complete concentration profile; D commonly varies strongly with temperature.

### 5.5 Lever rule in a two-phase field

At a selected temperature, a hypothetical alloy of overall composition C₀=40 wt% B lies in an α+β field. Tie-line endpoints are Cα=20 and Cβ=70 wt% B. Find phase fractions.

某假設合金於指定溫度處於 α+β 區，整體成分 C₀=40 wt% B，聯繫線端點 Cα=20、Cβ=70 wt% B。求兩相質量分率。

```python
C0, Ca, Cb = 40.0, 20.0, 70.0
f_alpha = (Cb - C0) / (Cb - Ca)
f_beta = (C0 - Ca) / (Cb - Ca)
print(f"alpha={f_alpha:.2f}, beta={f_beta:.2f}, sum={f_alpha+f_beta:.2f}")
```

**Answer / 答案:** fα=0.60 and fβ=0.40; fractions sum to one. Read Cα and Cβ from the relevant equilibrium tie line, not from the overall composition alone.

### 5.6 Cantilever link deflection

A steel rectangular link is approximated as a cantilever, L=0.30 m, width b=20 mm, depth h=10 mm, end load F=15 N. With E=200 GPa and I=bh³/12, estimate δ=FL³/(3EI).

鋼製矩形連桿視為懸臂梁，L=0.30 m、寬 b=20 mm、深 h=10 mm，端載 15 N。取 E=200 GPa、I=bh³/12，估算撓度。

```python
F, L, E = 15.0, 0.30, 200e9
b, h = 0.020, 0.010
I = b * h**3 / 12
delta = F * L**3 / (3 * E * I)
print(f"I={I:.3e} m^4, tip_deflection={delta*1e3:.2f} mm")
```

**Answer / 答案:** I=1.67×10⁻⁹ m⁴ and δ≈0.405 mm. Small-deflection Euler–Bernoulli theory omits shear deformation, joint compliance and dynamic effects; a real robot link needs boundary-condition validation.

### 5.7 Thermal expansion and clearance

An aluminium bar of length 0.50 m experiences ΔT=60 K. With α=23×10⁻⁶ K⁻¹, find free expansion ΔL=αLΔT.

鋁桿長 0.50 m，升溫 60 K，取 α=23×10⁻⁶ K⁻¹，求自由膨脹量。

```python
alpha, L, delta_T = 23e-6, 0.50, 60.0
expansion = alpha * L * delta_T
print(f"expansion={expansion*1e3:.3f} mm")
```

**Answer / 答案:** ΔL=0.690 mm. If restrained, thermal stress may arise; this free-expansion result is not a restrained-member stress calculation.

### 5.8 Specific stiffness screening

For an illustrative stiffness-limited tie, compare E/ρ for aluminium (E=70 GPa, ρ=2700 kg/m³) and steel (E=200 GPa, ρ=7850 kg/m³). Larger E/ρ is favored only for this stated objective and geometry class.

以剛度受限拉桿作示例，比較鋁 E=70 GPa、ρ=2700 kg/m³ 與鋼 E=200 GPa、ρ=7850 kg/m³ 的 E/ρ。較大者只在此目標與幾何條件下較有利。

```python
materials = {"Al": (70e9, 2700.0), "Steel": (200e9, 7850.0)}
for name, (E, rho) in materials.items():
    print(f"{name}: E/rho={E/rho/1e6:.2f} MJ/kg")
```

**Answer / 答案:** Al≈25.93 MJ/kg; steel≈25.48 MJ/kg. The close result does not decide the design: joints, section shape, fatigue, corrosion, cost and actual product data remain constraints.[5]

### 5.9 Fracture screening for a surface flaw

For a plate with Y=1.12, tensile stress σ=80 MPa and flaw half-length a=0.50 mm, calculate Kᴵ=Yσ√(πa). Compare with a hypothetical Kᴵᶜ=25 MPa√m.

取 Y=1.12、拉應力 80 MPa、表面裂紋半長 a=0.50 mm，計算 Kᴵ=Yσ√(πa)，與假設 Kᴵᶜ=25 MPa√m 比較。

```python
from math import pi, sqrt
Y, sigma, a = 1.12, 80.0, 0.50e-3
K = Y * sigma * sqrt(pi * a)
KIC = 25.0
print(f"K_I={K:.2f} MPa*sqrt(m), below_KIC={K < KIC}")
```

**Answer / 答案:** Kᴵ≈3.55 MPa√m, below the hypothetical toughness. Geometry factor, crack orientation, residual stress and plane-strain validity must be checked before using this as a safety decision.

### 5.10 Soft actuator cyclic strain

A silicone actuator section has gauge length 40 mm and cycles between 40 and 52 mm. Compute engineering strain range and amplitude relative to the original length. This is kinematic only; it does not establish fatigue life.

矽膠致動器標距 40 mm，在 40 至 52 mm 間循環。計算工程應變範圍與相對原長的最大應變。此題只算幾何應變，不代表疲勞壽命。

```python
L0, Lmin, Lmax = 40e-3, 40e-3, 52e-3
eps_min = (Lmin - L0) / L0
eps_max = (Lmax - L0) / L0
print(f"strain_min={eps_min:.3f}, strain_max={eps_max:.3f}, range={eps_max-eps_min:.3f}")
```

**Answer / 答案:** εmin=0, εmax=0.30, range=0.30 (30 percentage points). Test the actual cured elastomer, reinforcement and bonded interfaces over the target cycle count and temperature.

## 6. Five course-specific diagrams (5MR)

### 6.1 Processing to robot performance

```mermaid
flowchart LR
    P[Processing: cast, roll, cure] --> S[Structure: grains, phases, network]
    S --> D[Defects: pores, dislocations, cracks]
    D --> M[Measured properties]
    M --> C[Component response]
    C --> R[Robot performance]
    R -->|test and revise process| P
```

### 6.2 Tensile test interpretation

```mermaid
flowchart TD
    A[Measure force and extension] --> B[Use original area A0 and length L0]
    B --> C[Engineering stress sigma = F/A0]
    B --> D[Engineering strain epsilon = deltaL/L0]
    C --> E[Plot sigma against epsilon]
    D --> E
    E --> F[Elastic slope gives E]
    E --> G[Yield convention estimates permanent strain onset]
    E --> H[Peak engineering stress is UTS]
    E --> I[Fracture strain and curve area describe ductility and toughness]
```

### 6.3 Heat-treatment reasoning

```mermaid
flowchart LR
    A[Choose alloy composition] --> B[Read equilibrium phase field]
    B --> C[Select temperature and hold time]
    C --> D[Diffusion and transformation kinetics]
    D --> E[Cooling path]
    E --> F[Final phases and defects]
    F --> G[Hardness, strength, ductility tests]
    G -->|adjust route| C
```

### 6.4 Multi-constraint material selection

```mermaid
flowchart TD
    A[Define function: robot link] --> B[State constraints: load, deflection, mass]
    B --> C[Add environment, joints, process and cost]
    C --> D[Derive performance index]
    D --> E[Screen candidate families]
    E --> F[Check product-form data and failure modes]
    F --> G[Coupon and prototype tests]
    G --> H{All constraints pass?}
    H -->|yes| I[Document material and process]
    H -->|no| D
```

### 6.5 Soft gripper material validation

```mermaid
sequenceDiagram
    participant M as Material batch
    participant C as Cure process
    participant T as Coupon tests
    participant A as Actuator prototype
    participant R as Robot task
    M->>C: Record mix ratio and cure schedule
    C->>T: Prepare hardness and tensile coupons
    T->>A: Set modulus and strain limits
    A->>A: Cycle at target temperature and pressure
    A->>R: Measure grip force and repeatability
    R-->>M: Feed failure and drift observations back to selection
```

## 7. Hybrid system application and deliverables

Apply this sequence to a specific arm link, joint, sensor mount or soft gripper. Record the load case and its units. For a rigid link, calculate stress and deflection from the actual geometry before selecting a material. For a soft gripper, define actuator pressure, target strain, cycle count, temperature and required grip force. Record the material grade, supplier batch, processing and test method so results can be reproduced.

本指南應用於指定連桿、關節、感測器座或軟夾爪。記錄載荷及單位；剛性連桿先按實際幾何計算應力與撓度，軟夾爪先定義壓力、目標應變、循環數、溫度與夾持力。記錄牌號、批次、製程及測試方法，確保結果可重現。

### End-of-study hand-in

- **Material selection note:** function, constraints, candidates, objective, selection index and reason for final choice.
- **Calculation sheet:** stress, deflection, safety factor and assumptions with SI units.
- **Evidence record:** datasheet or standard test method, source date, material condition and limitations.
- **Validation plan:** tensile or compression coupons, hardness screening, cyclic test and component-level acceptance criteria.
- **Reflection:** one predicted property–performance link that the prototype confirmed, and one that it contradicted.

**完成交付：** 選材說明、含 SI 單位與假設的應力／撓度／安全係數計算表、可追溯資料來源及限制、試片與元件驗證計畫，以及原型確認或推翻的性質—表現預測。

## References

[1]: https://www4.mae.cuhk.edu.hk/undergraduate-programmes/ "CUHK MAE Undergraduate Programmes"
[2]: https://www.wiley.com/en-us/Materials+Science+and+Engineering%3A+An+Introduction%2C+10th+Edition-p-9781119405498 "Callister and Rethwisch Materials Science and Engineering: An Introduction 10th Edition"
[3]: https://openstax.org/books/university-physics-volume-1/pages/12-3-stress-strain-and-elastic-modulus "OpenStax University Physics Volume 1 Section 12.3"
[4]: https://www.sciencedirect.com/science/article/abs/pii/S0079642523000634 "Figueiredo et al. Seventy years of Hall-Petch, ninety years of superplasticity and a few more"
[5]: https://www.sciencedirect.com/book/9780128206990/materials-selection-in-mechanical-design "Michael F. Ashby Materials Selection in Mechanical Design"
[6]: https://www.nist.gov/publications/mechanical-behavior-contact-aluminum-alloy "Read et al. Mechanical Behavior of Contact Aluminum Alloy, NIST"
