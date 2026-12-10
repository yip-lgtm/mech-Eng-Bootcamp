# 07 Computer Aided Product Analysis

> **文件用途 / Purpose:** 12 週自學路線、每週進度紀錄及小型 CAE 專題指南。這是 bootcamp 自編學習地圖，不是 CUHK 正式課程，也不指定不存在的課程代碼。/ A 12-week self-study roadmap, progress log, and small CAE project guide. This is a bootcamp-authored learning map, not an official CUHK course or course code.

## 學習成果與工具 / Outcomes and tools

完成後，學習者能把設計需求轉成明確載荷與邊界條件，為簡化零件建立線彈性有限元素模型，檢查平衡、量綱與網格敏感度，並提交可重現的分析紀錄。MIT 2.092 課程涵蓋固體、結構、流體、場與熱傳問題，並包含穩態、暫態、動態及線性、非線性方法；本路線只取其入門固體靜力分析範圍。[1]

By the end, learners can translate a design requirement into explicit loads and boundary conditions, build a linear-elastic finite-element model of a simplified part, check equilibrium, units, and mesh sensitivity, and submit a reproducible analysis record. MIT 2.092 covers solid, structural, fluid, field, and heat-transfer problems, including steady, transient, dynamic, linear, and nonlinear methods; this roadmap narrows that breadth to introductory solid static analysis.[1]

**工具 / Tools:** FreeCAD FEM Workbench、其可配置的外部網格器與求解器、Python 3（NumPy 可選）。FreeCAD 文件把工作流程分為幾何準備、分析設定（材料、載荷、約束、網格）、外部求解與結果後處理。[2] 本指南的 Python 範例以解析梁方程作獨立檢核，不冒充有限元素求解器。

**安全邊界 / Scope boundary:** 教學模型不能單獨作為人身安全、法規符合性或量產放行的證據。真實產品需依適用標準、材料試驗、實物測試與具資格工程審查作決策。

## 12 週學習路線 / 12-week roadmap

| 週 / Week | 主題與活動 / Focus and activity | 可驗收成果 / Evidence |
|---|---|---|
| 1 | 需求、功能、失效模式；定義產品零件及分析問題 / Requirements, function, failure modes; choose a part | 一頁需求與假設表 / One-page requirement and assumptions sheet |
| 2 | CAD 幾何簡化、基準與單位 / CAD idealization, datums, units | 標註尺寸的簡化幾何 / Simplified dimensioned geometry |
| 3 | 靜力平衡、自由體圖、載荷路徑 / Equilibrium, free-body diagrams, load paths | 載荷與反力手算 / Hand calculation of loads and reactions |
| 4 | 材料、應力、應變、線彈性 / Materials, stress, strain, linear elasticity | 材料卡及單位稽核 / Material card and unit audit |
| 5 | 梁解析解與強度估算 / Beam solutions and strength estimate | 可執行 Python 基準計算 / Runnable Python baseline |
| 6 | FreeCAD FEM 幾何、材料、約束和載荷 / FEM geometry, material, constraints, loads | 可開啟的模型檔與設定截圖 / Native model and setup evidence |
| 7 | 網格、元素、奇異性 / Mesh, elements, singularities | 三個網格尺寸下的位移與應力 / Displacement and stress for three meshes |
| 8 | 求解、反力與平衡檢查 / Solve, reactions, equilibrium check | 求解器設定及反力表 / Solver settings and reaction table |
| 9 | 網格敏感度與模型驗證 / Mesh sensitivity and verification | 收斂圖或數據表 / Convergence plot or data table |
| 10 | 驗收：解析基準、實驗或可信參照 / Validation: analytical benchmark, experiment, or trusted reference | 誤差與用途聲明 / Error and intended-use statement |
| 11 | 設計迭代：質量、剛度與安全係數 / Design iteration: mass, stiffness, safety factor | 一項有理由的幾何修改 / One justified geometry change |
| 12 | 專題審查、重現與交付 / Project review, reproducibility, handoff | 完整分析包 / Complete analysis package |

### 進度追蹤 / Progress tracker

| 週 / Week | 日期 / Date | 狀態 / Status | 記錄 / Notes |
|---|---|---|---|
| 1 |  | ☐ |  |
| 2 |  | ☐ |  |
| 3 |  | ☐ |  |
| 4 |  | ☐ |  |
| 5 |  | ☐ |  |
| 6 |  | ☐ |  |
| 7 |  | ☐ |  |
| 8 |  | ☐ |  |
| 9 |  | ☐ |  |
| 10 |  | ☐ |  |
| 11 |  | ☐ |  |
| 12 |  | ☐ |  |

## 5 個心智模型 / Five mental models

### 1. 先定用途，再定模型 / Intended use comes before model fidelity

模型不是產品本身，而是為某個決策服務的近似。先寫出關心的量（例如自由端位移或淨截面應力）、載荷範圍與可接受誤差，再決定幾何、材料與分析假設。Babuška 與 Oden（2004）將計算工程中的驗證與確認視作建立模型可信度的基本概念。[3]

A model is an approximation built to support a decision. State the quantity of interest, such as tip displacement or net-section stress, the load range, and acceptable error before choosing geometry, material, and analysis assumptions. Babuška and Oden (2004) set out verification and validation as core concepts for credibility in computational engineering.[3]

### 2. 載荷路徑是力學骨架 / The load path is the mechanical backbone

靜力平衡要求外力與反力相抵。對懸臂梁端點向下載荷，固定端反力大小為載荷，固定端彎矩大小為載荷乘梁長。先用自由體圖驗算整體平衡，才能判斷模型是否把力傳到預期的支承。

Static equilibrium requires applied forces and reactions to balance. For a downward tip load on a cantilever, the fixed support reaction equals the load and the support moment equals load times span. Check the free-body diagram before trusting that the model transmits forces through the intended support.

### 3. 離散化帶來誤差 / Discretization introduces error

有限元素法把連續場近似為有限個元素上的插值。網格加密通常能改善平滑區域的近似，但不會修正錯誤載荷、錯誤材料或不合理約束。比較網格時要追蹤預先指定的量，例如遠離固定端的位移，而不要只看最大節點應力。

The finite-element method approximates continuous fields with interpolation over a finite mesh. Refinement can improve approximation in smooth regions, but it cannot repair wrong loads, material data, or constraints. Track a preselected quantity, such as displacement away from the fixed edge, rather than relying only on peak nodal stress.

### 4. 驗證與確認回答不同問題 / Verification and validation answer different questions

Verification 問「方程是否解對」；確認（validation）問「方程是否足以代表實物」。Anderson、Weiss 等人（2007）以「solving the equations right」和「solving the right equations」區分兩者，並指出確認需要與實驗資料比較。[4] 梁解析解可檢查數值實作；它不能取代實物測試對接觸、材料非線性或製程缺陷的確認。

Verification asks whether the equations are solved correctly; validation asks whether the equations adequately represent the physical system. Anderson, Weiss, and co-authors (2007) distinguish “solving the equations right” from “solving the right equations” and describe comparison with experimental data as part of validation.[4] A beam solution can check numerical implementation; it cannot replace physical testing for contact, material nonlinearity, or manufacturing defects.

### 5. 峰值要連同位置與物理意義閱讀 / Interpret peaks with location and physics

尖角、點載荷及完全固定邊緣可能造成應力集中或理想化奇異性。峰值隨網格增加而上升，未必代表零件整體失效；應檢視應力分布、結構尺度、平均/線性化應力，以及設計規範指定的評估位置。NASA 的 Stockwell（1995）建議以視覺檢查、分析檢查及程序化檢核來檢查 FEM 數學品質，同時指出模型品質檢查不等同判斷結構建模是否恰當。[5]

Sharp corners, point loads, and perfectly fixed edges can produce stress concentrations or idealized singularities. A rising peak under refinement does not by itself establish whole-part failure. Inspect the field, structural scale, averaged or linearized stress, and the location required by the design criterion. Stockwell (1995) recommends visual, analytical, and procedural checks of FEM mathematical quality, while distinguishing these checks from judging whether the structure itself was modeled appropriately.[5]

## 3 個根本分歧 / Three productive disagreements

### 梁理論 vs. 三維實體模型 / Beam theory vs. 3D solid model

**梁理論的理由：** 當長細比高、截面與載荷簡單時，Euler–Bernoulli 梁解便宜透明，適合作初始尺寸估算和 FEA 基準。**三維模型的理由：** 孔、圓角、接觸、局部載荷及厚度方向效應需要幾何細節。**裁決方式：** 以梁解核對整體剛度與反力，再為局部應力或失效位置建立更細緻模型；若兩模型比較的是不同物理量，不可把差異直接稱為求解器錯誤。

**Case for beam theory:** For a slender member with simple section and loading, Euler–Bernoulli theory is transparent and inexpensive; it gives an initial size estimate and an FEA benchmark. **Case for 3D:** Holes, fillets, contact, local loading, and through-thickness effects require geometric detail. **Resolution:** Check global stiffness and reactions against the beam solution, then refine the model for local stresses or failure locations. Do not call a difference a solver error when the models represent different quantities.

### 位移收斂 vs. 峰值應力收斂 / Displacement convergence vs. peak-stress convergence

**位移的理由：** 位移通常比局部最大應力平滑，較容易形成穩定的網格指標。**峰值的理由：** 強度或疲勞決策可能直接受局部應力控制。**裁決方式：** 事前選定具物理意義的量與容差；尖角峰值應另行檢查奇異性，並採用適用的結構應力或圓角實體幾何，而非任意忽略高值。

**Case for displacement:** Displacement is generally smoother than a local maximum stress and often provides a more stable mesh metric. **Case for peak stress:** Strength or fatigue decisions may depend on local stress. **Resolution:** Preselect a physically meaningful quantity and tolerance. For a corner peak, investigate singularity and use an appropriate structural-stress measure or a modeled fillet rather than dismissing the high value arbitrarily.

### 快速線彈性分析 vs. 高保真非線性分析 / Fast linear elasticity vs. high-fidelity nonlinear analysis

**線彈性的理由：** 小變形、彈性材料及固定接觸狀態下可快速比較概念設計。**非線性的理由：** 大變形、塑性、接觸開閉或屈曲會改變剛度與載荷路徑。**裁決方式：** 用量級估算檢查小變形前提；若載荷造成屈服、接觸狀態改變或幾何剛度效應，線性結果只能篩選，不能作最終預測。

**Case for linear elasticity:** It enables fast concept comparisons when strains are small, the material is elastic, and contact status stays fixed. **Case for nonlinear analysis:** Large deformation, plasticity, opening contact, or buckling changes stiffness and load paths. **Resolution:** Estimate magnitudes to test the small-deformation assumption. If loading causes yield, contact changes, or geometric-stiffness effects, use linear results only for screening.

## 10 個深度問題 / Ten deep questions

1. **EN:** What exact design decision will this model support? **中:** 此模型要支持哪一項具體設計決策？
2. **EN:** Draw the free-body diagram for a cantilever with a tip load. What reaction and moment must the support carry? **中:** 畫出端點載荷懸臂梁的自由體圖；支承必須承受哪些反力與力矩？
3. **EN:** Which dimensions can be idealized away without changing the quantity of interest? **中:** 哪些尺寸可簡化而不影響關心的輸出量？
4. **EN:** Why must material modulus and geometry use a consistent unit system? **中:** 為何材料模數與幾何尺寸必須採用一致單位？
5. **EN:** How does the cantilever tip deflection scale with length, load, modulus, and second moment of area? **中:** 懸臂端點撓度如何隨長度、載荷、模數及截面二次矩變化？
6. **EN:** What evidence would show that a boundary condition over-constrains the part? **中:** 哪些證據能顯示邊界條件過度約束零件？
7. **EN:** Why can maximum nodal stress fail to converge at a sharp fixed corner? **中:** 為何尖銳固定角的最大節點應力可能不收斂？
8. **EN:** Which output should be held constant when comparing meshes, and why? **中:** 比較網格時應固定追蹤哪個輸出量？為什麼？
9. **EN:** What experiment would best validate the predicted stiffness of a bracket? **中:** 哪種實驗最適合確認支架預測剛度？
10. **EN:** What uncertainty in load, material, or manufacturing most affects the design decision? **中:** 載荷、材料或製程的哪項不確定性最影響設計決策？

## 5 個雙語深度解析 / Five bilingual deep dives

### A. 從需求轉成數學模型 / From requirement to mathematical model

A product requirement such as “the bracket must deflect less than 1 mm under a 100 N service load” becomes an analysis only after the load direction, support interface, load application area, temperature, material state, and measurement point are defined. The finite-element solution depends on these choices as well as on the geometry. Record them as assumptions, and identify which ones need test evidence.

「支架在 100 N 工作載荷下撓度不得超過 1 mm」只有在載荷方向、支承界面、施力面積、溫度、材料狀態及量測位置都明確後，才成為可分析的需求。有限元素結果同時受這些條件與幾何影響。應逐項記錄假設，並標示哪些需要試驗證據。

### B. 梁基準揭露尺度關係 / A beam benchmark reveals scaling

For a prismatic Euler–Bernoulli cantilever carrying an end force, the tip deflection is \(\delta=PL^3/(3EI)\), where \(P\) is force in newtons, \(L\) is span in metres, \(E\) is Young’s modulus in pascals, and \(I\) is the second moment of area in m⁴. The cubic dependence on span means a 10% increase in length multiplies deflection by \(1.1^3=1.331\), if all else stays fixed. This is a scaling estimate, not a local stress solution.

均勻 Euler–Bernoulli 懸臂梁承受端點力時，端點撓度為 \(\delta=PL^3/(3EI)\)。其中 \(P\) 以牛頓計，\(L\) 以米計，\(E\) 以帕斯卡計，\(I\) 以 m⁴ 計。撓度與跨度三次方成正比；其他條件不變時，長度增加 10%，撓度倍率為 \(1.1^3=1.331\)。這是尺度估算，不是局部應力解。

### C. 弱形式與有限元素近似 / Weak form and finite-element approximation

For linear elasticity, the continuum equilibrium equation is \(\nabla\!\cdot\!\boldsymbol{\sigma}+\mathbf{b}=0\). With constitutive relation \(\boldsymbol{\sigma}=\mathbf{C}:\boldsymbol{\varepsilon}\) and strain from displacement, discretization gives a system \(\mathbf{K}\mathbf{u}=\mathbf{f}\). The assembled stiffness matrix encodes element geometry and material; the vector \(\mathbf{f}\) encodes applied forces and boundary contributions. A plausible contour plot cannot prove that either was assembled from the intended physical problem.

線彈性連續體的平衡方程為 \(\nabla\!\cdot\!\boldsymbol{\sigma}+\mathbf{b}=0\)。配合本構式 \(\boldsymbol{\sigma}=\mathbf{C}:\boldsymbol{\varepsilon}\) 及位移應變關係，離散後得到 \(\mathbf{K}\mathbf{u}=\mathbf{f}\)。組裝剛度矩陣編碼元素幾何與材料；右側向量編碼外力及邊界貢獻。看似合理的雲圖不能證明模型代表預期的物理問題。

### D. 網格研究量化離散誤差 / A mesh study quantifies discretization effects

Choose a response \(q\), such as tip displacement, and calculate it on successively refined meshes. A relative change can be reported as \(e_i=|q_i-q_{i-1}|/|q_i|\times100\%\). For example, if a reference displacement changes from 1.82 mm to 1.79 mm, the change relative to the refined result is 1.68%. This percentage measures change between those two meshes; it is not a universal guarantee of total model accuracy.

選定撓度等響應量 \(q\)，在逐漸加密的網格上計算。相對變化可寫成 \(e_i=|q_i-q_{i-1}|/|q_i|\times100\%\)。例如參考撓度由 1.82 mm 變成 1.79 mm，相對較細網格結果的變化為 1.68%。此百分比只描述這兩個網格間的變化，不保證整體模型準確度。

### E. 可信度需要多種證據 / Credibility requires multiple forms of evidence

Calculation verification can include force and moment balance, comparison with a closed-form solution, solver diagnostics, and mesh sensitivity. Validation compares predictions with observations for the intended use. Anderson et al. (2007) describe validation in relation to experimental data and model accuracy.[4] A measured load–deflection curve for a prototype bracket can test stiffness, while a separate stress measurement or failure test may be needed to assess strength.

計算驗證可包含力與力矩平衡、封閉形式解比較、求解器診斷及網格敏感度。確認則把預測與實際觀察比較，以評估該用途下的代表性。Anderson 等人（2007）將確認連結到實驗資料及模型準確度。[4] 原型支架的載荷—撓度曲線可檢查剛度；強度評估可能另需應變量測或破壞試驗。

## 10 個 worked solutions / Ten worked solutions

每段程式均可獨立以 `python3` 執行。數值例題採教學假設，不代表特定產品材料認證。

Each code block runs independently with `python3`. Numerical examples use teaching assumptions and do not certify a product material.

### 1. 端點載荷下的支承反力 / Support reaction under a tip load

**問題 / Problem:** 梁端向下施加 120 N，跨度 0.30 m。求固定端垂直反力與彎矩。/ A 120 N downward tip load acts on a 0.30 m cantilever. Find the vertical reaction and support moment.

**解 / Solution:** 平衡給出反力 120 N、固定端彎矩 36 N·m。符號方向取決於座標定義。/ Equilibrium gives a 120 N reaction and a 36 N·m support moment; signs depend on the coordinate convention.

```python
P, L = 120.0, 0.30
reaction = P
moment = P * L
assert reaction == 120.0 and abs(moment - 36.0) < 1e-12
print(f"reaction={reaction:.1f} N, moment={moment:.1f} N m")
```

### 2. 矩形截面二次矩 / Second moment of area of a rectangle

**問題 / Problem:** 寬 20 mm、沿彎曲方向深 10 mm 的矩形截面，求 \(I=bh^3/12\)。/ Find \(I=bh^3/12\) for a 20 mm by 10 mm rectangle, with depth along bending direction.

**解 / Solution:** \(I=1.667\times10^{-9}\,m^4\)。深度以三次方進入方程，方向不可顛倒。/ \(I=1.667\times10^{-9}\,m^4\). Depth enters cubically, so orientation matters.

```python
b, h = 20e-3, 10e-3
I = b * h**3 / 12
assert abs(I - 1.6666666666666668e-9) < 1e-20
print(f"I={I:.6e} m^4")
```

### 3. 懸臂端點撓度 / Cantilever tip deflection

**問題 / Problem:** 鋼的教學模數取 200 GPa，梁長 0.30 m，截面 20 mm × 10 mm，端力 120 N。計算 Euler–Bernoulli 撓度。/ Use an illustrative steel modulus of 200 GPa, span 0.30 m, section 20 mm × 10 mm, and 120 N tip load.

**解 / Solution:** \(\delta=PL^3/(3EI)=3.24\) mm。/ \(\delta=PL^3/(3EI)=3.24\) mm.

```python
P, L, E = 120.0, 0.30, 200e9
b, h = 20e-3, 10e-3
I = b * h**3 / 12
delta = P * L**3 / (3 * E * I)
assert abs(delta * 1e3 - 3.24) < 1e-12
print(f"tip deflection={delta*1e3:.3f} mm")
```

### 4. 固定端最大名義彎曲應力 / Nominal maximum bending stress

**問題 / Problem:** 使用上一例的幾何與載荷，求 \(\sigma=Mc/I\)。/ Find \(\sigma=Mc/I\) for the preceding geometry and load.

**解 / Solution:** \(M=36\) N·m、\(c=5\) mm，名義彎曲應力為 108 MPa。/ With \(M=36\) N·m and \(c=5\) mm, nominal bending stress is 108 MPa.

```python
P, L = 120.0, 0.30
b, h = 20e-3, 10e-3
I = b * h**3 / 12
M, c = P * L, h / 2
sigma = M * c / I
assert abs(sigma / 1e6 - 108.0) < 1e-10
print(f"nominal bending stress={sigma/1e6:.1f} MPa")
```

### 5. 量綱檢查 / Dimensional check

**問題 / Problem:** 證明 \(PL^3/(EI)\) 是長度。/ Show that \(PL^3/(EI)\) has units of length.

**解 / Solution:** 分子單位 N·m³；分母 Pa·m⁴ = (N/m²)m⁴ = N·m²，商為 m。/ Numerator is N·m³; denominator is Pa·m⁴ = (N/m²)m⁴ = N·m², giving metres.

```python
# Reduce exponents in base dimensions: N is force, m is length, Pa=N/m^2.
num = (1, 3)       # powers of (N, m) in P*L^3
den = (1, -2 + 4)  # powers of (N, m) in E*I
result = (num[0] - den[0], num[1] - den[1])
assert result == (0, 1)
print("PL^3/(EI) has dimensions of length")
```

### 6. 三網格相對變化 / Relative change across three meshes

**問題 / Problem:** 撓度為 1.95、1.82、1.79 mm。計算最後兩網格的相對變化。/ Deflections are 1.95, 1.82, and 1.79 mm. Find the relative change between the last two meshes.

**解 / Solution:** \(|1.79-1.82|/1.79\times100=1.68\%\)。這是網格差異，不是模型總誤差。/ The change is 1.68%; it is a mesh-to-mesh difference, not total model error.

```python
q_coarse, q_fine = 1.82, 1.79  # mm
change_pct = abs(q_fine - q_coarse) / abs(q_fine) * 100
assert abs(change_pct - 1.6759776536313) < 1e-10
print(f"relative change={change_pct:.2f}%")
```

### 7. 由安全係數估算工作載荷 / Estimate allowable load from a safety factor

**問題 / Problem:** 僅作教學例，屈服強度取 250 MPa，名義應力 108 MPa。求靜態屈服安全係數。/ For illustration only, use 250 MPa yield strength and 108 MPa nominal stress. Find the static yield factor of safety.

**解 / Solution:** \(n=S_y/\sigma=2.31\)。真實設計須確認材料狀態、應力集中及適用規範。/ \(n=S_y/\sigma=2.31\). Real design must establish material condition, stress concentration, and applicable criteria.

```python
yield_strength = 250e6
nominal_stress = 108e6
fos = yield_strength / nominal_stress
assert abs(fos - 2.314814814814815) < 1e-12
print(f"yield factor of safety={fos:.2f}")
```

### 8. 撓度限制下的跨度估算 / Span estimate under a deflection limit

**問題 / Problem:** 保持上一例截面、模數及 120 N 載荷，求撓度限 0.50 mm 時的最大跨度。/ Keep the section, modulus, and 120 N load; find span at a 0.50 mm deflection limit.

**解 / Solution:** 由 \(L=(3EI\delta/P)^{1/3}\)，得到約 0.161 m。/ From \(L=(3EI\delta/P)^{1/3}\), the span is about 0.161 m.

```python
P, E, b, h, limit = 120.0, 200e9, 20e-3, 10e-3, 0.50e-3
I = b * h**3 / 12
Lmax = (3 * E * I * limit / P) ** (1/3)
assert abs(Lmax - 0.16091489743427165) < 1e-12
print(f"maximum span={Lmax:.3f} m")
```

### 9. 從試驗載荷—位移斜率求剛度 / Estimate stiffness from test slope

**問題 / Problem:** 試驗載荷由 40 N 增至 100 N，位移由 0.12 mm 增至 0.30 mm。求割線剛度。/ Load rises from 40 N to 100 N while displacement rises from 0.12 mm to 0.30 mm. Find secant stiffness.

**解 / Solution:** \(k=\Delta P/\Delta\delta=333333\) N/m，亦即 333 N/mm。/ \(k=333333\) N/m, or 333 N/mm.

```python
p1, p2 = 40.0, 100.0
x1, x2 = 0.12e-3, 0.30e-3
stiffness = (p2 - p1) / (x2 - x1)
assert abs(stiffness - 333333.3333333333) < 1e-6
print(f"secant stiffness={stiffness:.0f} N/m")
```

### 10. 反力總和與外力平衡 / Check total reaction against applied load

**問題 / Problem:** 求解結果給出兩個垂直支承反力 71 N 與 49 N，向下載荷 120 N。檢查力平衡殘差。/ A solution reports vertical support reactions of 71 N and 49 N against a 120 N downward load. Check force residual.

**解 / Solution:** 殘差為 0 N。此檢查不取代力矩平衡或邊界條件審核。/ Residual is zero. This check does not replace moment balance or boundary-condition review.

```python
reactions = [71.0, 49.0]
applied_load = 120.0
residual = sum(reactions) - applied_load
assert abs(residual) < 1e-12
print(f"vertical force residual={residual:.1f} N")
```

## 5 張專屬圖 / Five course-specific diagrams

### 1. 產品需求到分析問題 / From product requirement to analysis

```mermaid
flowchart TD
    A[Design requirement / 設計需求] --> B[Quantity of interest / 關心輸出量]
    B --> C[Loads and supports / 載荷與支承]
    C --> D[Idealized geometry and material / 理想化幾何與材料]
    D --> E[Assumptions and units / 假設與單位]
    E --> F[Analysis plan / 分析計畫]
    F --> G{Evidence adequate? / 證據足夠?}
    G -->|No / 否| C
    G -->|Yes / 是| H[Model ready / 模型就緒]
```

### 2. CAD 至 FreeCAD FEM 求解 / CAD-to-solution workflow

```mermaid
flowchart LR
    A[CAD part / CAD 零件] --> B[Suppress irrelevant details / 移除無關細節]
    B --> C[Assign material / 指定材料]
    C --> D[Apply loads and constraints / 載荷與約束]
    D --> E[Generate mesh / 建立網格]
    E --> F[Run external solver / 執行外部求解器]
    F --> G[Inspect displacement and stress / 檢查位移與應力]
    G --> H[Export setup and results / 匯出設定與結果]
```

### 3. 計算驗證與實驗確認 / Verification and validation loop

```mermaid
flowchart TD
    A[Conceptual model / 概念模型] --> B[Code and solver checks / 程式與求解器檢查]
    B --> C[Calculation verification / 計算驗證]
    C --> D[Analytical benchmark / 解析基準]
    C --> E[Mesh sensitivity / 網格敏感度]
    D --> F[Prediction / 預測]
    E --> F
    F --> G[Compare with experiment / 與實驗比較]
    G --> H[Validation for intended use / 目標用途確認]
    H -->|Mismatch / 不符| A
    H -->|Acceptable / 可接受| I[Document limits / 記錄限制]
```

### 4. 網格敏感度檢查 / Mesh-sensitivity check

```mermaid
flowchart TD
    A[Choose response q / 選定響應量 q] --> B[Run coarse mesh / 粗網格]
    B --> C[Refine mesh / 加密網格]
    C --> D[Compare q and reactions / 比較 q 與反力]
    D --> E{Change below stated tolerance? / 變化低於指定容差?}
    E -->|No / 否| C
    E -->|Yes / 是| F[Report convergence evidence / 報告收斂證據]
    D --> G{Peak at singular feature? / 峰值位於奇異特徵?}
    G -->|Yes / 是| H[Assess structural quantity / 評估結構量]
    G -->|No / 否| E
```

### 5. 工程交付的證據鏈 / Evidence chain for engineering handoff

```mermaid
sequenceDiagram
    participant D as Designer / 設計者
    participant A as Analyst / 分析者
    participant S as Solver / 求解器
    participant R as Reviewer / 審查者
    D->>A: Requirement, CAD, load case / 需求、CAD、載荷工況
    A->>A: State assumptions and units / 記錄假設與單位
    A->>S: Mesh, material, constraints / 網格、材料、約束
    S-->>A: Displacements, stresses, reactions / 位移、應力、反力
    A->>A: Check equilibrium and benchmark / 檢查平衡與基準
    A->>R: Model, convergence, limits / 模型、收斂、限制
    R-->>A: Accept, revise, or request test / 接受、修改或要求試驗
```

## 專題交付物 / Project deliverables

選一個低風險零件，例如機器人支架或軟夾爪剛性骨架，並清楚區分剛性骨架與軟體本體的材料模型。交付資料應包含：問題陳述、尺寸化 CAD、材料來源與單位、自由體圖、載荷與約束理由、至少三個網格的指定輸出量、反力平衡、解析基準比較、結果圖、模型假設與限制、可重跑的檔案及一頁結論。若測試件可取得，記錄載荷—位移試驗方法與感測器量程；不可用未驗證的材料數值宣稱產品安全。

Choose a low-risk part such as a robot bracket or a soft-gripper backbone, and distinguish the rigid backbone from the compliant body’s material model. Deliver a problem statement, dimensioned CAD, sourced material data and units, free-body diagram, rationale for loads and constraints, a named response on at least three meshes, reaction balance, analytical benchmark, result plots, assumptions and limits, rerunnable files, and a one-page conclusion. If a test part is available, document the load–deflection procedure and sensor range. Do not claim product safety from unverified material values.

## Resources

- [MIT OpenCourseWare 2.092: Finite Element Analysis of Solids and Fluids I](https://ocw.mit.edu/courses/2-092-finite-element-analysis-of-solids-and-fluids-i-fall-2009/) — official course page, lecture notes, assignments, exams.[1]
- [FreeCAD FEM Workbench](https://wiki.freecad.org/FEM_Workbench) — official documentation for preprocessing, solver execution, and postprocessing.[2]
- [NASA Contractor Report 4675 by Alan E. Stockwell](https://ntrs.nasa.gov/api/citations/19950020950/downloads/19950020950.pdf) — 1995 finite-element model verification procedure.[5]
- [Anderson et al. 2007, Verification, Validation and Sensitivity Studies in Computational Biomechanics](https://pmc.ncbi.nlm.nih.gov/articles/PMC3361760/) — peer-reviewed V&V discussion.[4]
- [Babuška and Oden 2004, Verification and Validation in Computational Engineering and Science: Basic Concepts](https://doi.org/10.1016/j.cma.2004.03.002) — computational engineering concepts.[3]

## References

[1]: https://ocw.mit.edu/courses/2-092-finite-element-analysis-of-solids-and-fluids-i-fall-2009/ "MIT OpenCourseWare 2.092 Finite Element Analysis of Solids and Fluids I"
[2]: https://wiki.freecad.org/FEM_Workbench "FreeCAD FEM Workbench"
[3]: https://doi.org/10.1016/j.cma.2004.03.002 "Verification and Validation in Computational Engineering and Science: Basic Concepts"
[4]: https://pmc.ncbi.nlm.nih.gov/articles/PMC3361760/ "Verification, Validation and Sensitivity Studies in Computational Biomechanics"
[5]: https://ntrs.nasa.gov/api/citations/19950020950/downloads/19950020950.pdf "A Verification Procedure for MSC NASTRAN Finite Element Models"
