# MAEG1020 Computational Design and Fabrication

**Phase 2｜Mechatronics and Control｜Priority: ★★★**  
**課程位置：** CUHK MAE 課程表列於 Year 1 Foundation Courses；本指南以 computational design、CAD 幾何建模、設計驗證及數位製造串成自學路徑。[1]  
**Course position:** The CUHK MAE curriculum lists MAEG1020 among Year 1 Foundation Courses. This guide connects computational design, CAD geometry, verification, and digital fabrication.[1]

## 學習成果與實作主線 | Outcomes and build thread

完成後，你應能以參數和幾何約束表達設計意圖，判斷模型表示法與交換格式的損失，建立可檢查的零件／組件模型，估算簡化梁件的剛度與質量，並交付可製造、可追溯的 CAD-to-fabrication 套件。這是本指南的學習目標，不宣稱為 CUHK 官方 syllabus 原文。

By the end, you should express design intent with parameters and constraints, choose geometry representations and exchange formats deliberately, build inspectable part and assembly models, estimate stiffness and mass for a simple beam, and deliver a traceable CAD-to-fabrication package. These are this guide’s outcomes, not a verbatim CUHK syllabus.

**Build thread:** 設計一個可安裝於混合式機械臂的 100 mm 長鋁合金連桿與伺服安裝座；同一組基準尺寸用於草圖、特徵樹、簡化分析、製程決定和檔案交付。例題只作教學估算，不可取代安全係數、疲勞、接頭或實物驗證。

**Build thread:** Design a 100 mm aluminium-alloy link and servo mount for a hybrid arm. Reuse the same datums and dimensions in the sketch, feature tree, simplified analysis, process choice, and release package. Numerical examples are teaching estimates, not substitutes for safety-factor, fatigue, joint, or physical validation.

## 5MM｜五個核心心智模型

### 1. 幾何表示法就是工程承諾 | Geometry representation is an engineering commitment

參數化特徵模型保存尺寸、約束和建模歷程；邊界表示（B-rep）描述面、邊、頂點及其拓樸；三角網格以有限個平面片近似曲面。將圓柱轉成 STL 網格後，圓柱曲面變成 facet，原本的半徑尺寸與特徵歷程通常不再是可編輯語義。Requicha 在 1980 年整理剛體表示法的理論與系統，指出表示法選擇影響可表示的幾何與有效運算。[2]

A parametric feature model preserves dimensions, constraints, and construction history. Boundary representation (B-rep) describes faces, edges, vertices, and their topology. A triangle mesh approximates surfaces with finite planar facets. When a cylinder is exported as an STL mesh, its curved surface becomes facets and the original radius and feature history are generally no longer editable semantics. Requicha’s 1980 treatment of solid representations explains why representation choices govern what geometry and operations a system can support.[2]

### 2. 參數化建模編碼「如何改」| Parameters encode how a design changes

設計意圖不是多加幾個尺寸，而是定義變更規則。若連桿孔距為 `L`、端部邊距為 `e`，兩孔中心可約束於 `x=e` 與 `x=L-e`；變更 `L` 時孔距自動成為 `L-2e`。幾何求解須有足夠且一致的約束；過度約束或欠約束都會令改尺寸後的結果不唯一或失效。Sutherland 的 Sketchpad 博士論文（1963）展示以互動圖形與約束關係支援人機幾何設計的早期系統。[3]

Design intent is not a pile of dimensions; it is a rule for change. If a link has hole spacing derived from overall length `L` and end margin `e`, constrain the hole centres to `x=e` and `x=L-e`; changing `L` then changes the spacing to `L-2e`. A sketch needs enough consistent constraints: under-constraint leaves motion, while conflicting over-constraint can make the solve fail. Sutherland’s 1963 Sketchpad dissertation documents an early interactive graphical system for geometric design and constraint relationships.[3]

### 3. 製程限制要在幾何決策前出現 | Process constraints belong upstream

同一個連桿外形，若以 CNC 銑削製作，刀具半徑、可達方向、夾持與內角半徑會限制形狀；若以熔融材料擠製（材料擠出式 AM）製作，層向、懸垂、支撐、壁厚及收縮會限制它。ISO/ASTM 52900:2021 將 AM 定義為依 3D 模型資料逐層或逐步加入材料的製程，並規範共通術語。[4] 「能建出」不等於「能以目標成本、精度和性能做出」。

The same link shape faces different constraints in CNC milling—tool radius, access direction, fixturing, and internal corner radius—and material-extrusion AM—layer direction, overhangs, support, wall thickness, and shrinkage. ISO/ASTM 52900:2021 defines AM around joining material from 3D model data, typically layer by layer, and standardizes shared terminology.[4] Being able to model a shape does not prove it can be made at the intended cost, accuracy, or performance.

### 4. 分析是帶假設的模型 | Analysis is a model with assumptions

對長 `L=0.10 m`、截面 `b=0.020 m`、`h=0.006 m`、受端點力 `F=20 N` 的矩形懸臂梁，若忽略剪切、接頭與應力集中，Euler–Bernoulli 梁估算端撓度 `δ=FL³/(3EI)`。取鋁合金教學值 `E=69 GPa`、`I=bh³/12=3.60×10⁻¹⁰ m⁴`，得 `δ≈0.268 mm`。實物若受力方向、支承或有效截面不同，結果也不同；這個量級估算不是完整 FEA 或認證。

For a rectangular cantilever with `L=0.10 m`, `b=0.020 m`, `h=0.006 m`, and tip force `F=20 N`, a no-shear, no-joint, no-stress-concentration Euler–Bernoulli estimate gives `δ=FL³/(3EI)`. With a teaching value `E=69 GPa` for aluminium alloy and `I=bh³/12=3.60×10⁻¹⁰ m⁴`, `δ≈0.268 mm`. Different load direction, support, or effective section changes the result. This scale estimate is not a full FEA or certification.

### 5. 數位線不是一個檔案 | A digital thread is more than one file

STEP（ISO 10303）面向產品資料交換，範圍可包含形狀、組件與產品生命週期資訊；Pratt 的 NIST 技術說明指出，STEP 比只交換純幾何的 IGES 有更廣的產品資料範圍，但不同應用協定與轉譯器支援能力不同。[5] 發佈時需連同單位、座標基準、版本、材料、製程、關鍵尺寸及驗收方式。中性格式不會自動保證語義、特徵樹或製造意圖完整保真。

STEP (ISO 10303) targets product-data exchange and can cover shape, assemblies, and lifecycle information. Pratt’s NIST technical note explains its broader product-data scope compared with geometry-focused IGES, while STEP application protocols and translators differ in what they support.[5] A release should include units, coordinate datums, revision, material, process, critical dimensions, and acceptance method. A neutral format does not automatically preserve every semantic, feature history, or manufacturing intent.

## 3DG｜三個根本分歧

### 1. 以特徵歷程為主，還是以直接幾何為主？

**特徵歷程立場：** 可追蹤設計意圖，變更孔徑或長度時能沿依賴關係更新，適合規格會演進的零件。  
**直接建模立場：** 對匯入幾何、概念造型和小幅局部修改更快，也避免脆弱的特徵依賴樹。  
**判斷：** 主設計零件用參數特徵並命名基準；匯入外形或非關鍵修整可用直接編輯。保存可重建的原生模型，再輸出交換檔。幾何表示的能力與限制可由 Requicha（1980）的 solid-representation 分析理解。[2]

**Feature-history position:** It records design intent and propagates changes through dependencies, useful for parts whose specifications evolve. **Direct-modeling position:** It is faster for imported geometry, concept shaping, and local edits, and avoids brittle dependency trees. **Decision:** Use named datums and parametric features for design-critical parts; use direct edits for imported or noncritical geometry. Retain the rebuildable native model and export an exchange file. Requicha’s 1980 analysis helps explain representation capabilities and limits.[2]

### 2. 先做可製造性，還是先做自由生成？

**先定製程：** 在製程、材料、最小壁厚、支撐及公差已知後再最佳化，輸出較容易製造與檢查。**先生成再約束：** 早期拓樸最佳化可揭示傳統直覺忽略的載荷路徑，但未納入製程限制的結果可能有細枝、封閉孔洞或難以加工表面。Sigmund 與 Maute（2013）比較拓樸最佳化方法，指出方法本身存在不同表示與數值特性。[6] **判斷：** 先明確載荷、設計域和製程，再選含製程限制的最佳化；最後重建可製造 CAD 並重新驗證。

**Manufacturing-first:** Establish process, material, minimum wall, support, and tolerance before optimizing; the result is easier to make and inspect. **Generate-first:** Early topology optimization can expose load paths missed by intuition, but unconstrained output may contain thin members, trapped cavities, or inaccessible surfaces. Sigmund and Maute (2013) compare topology-optimization approaches and their differing representations and numerical properties.[6] **Decision:** Define loads, design domain, and process first, use process-aware optimization, then rebuild manufacturable CAD and revalidate it.

### 3. 網格「夠用」還是必須保留語義？

**網格優先：** AM 切片與外形掃描常以三角網格工作；網格可直接表示複雜自由曲面。**語義優先：** 尺寸、公差、材料、基準與特徵關係支援工程變更和檢驗，不能只靠外觀相似。**判斷：** 以目的決定交換格式；展示／列印交網格和切片設定，後續設計交原生 CAD 或具適用 AP 的 STEP，並附工程圖與版本紀錄。ISO/ASTM 52900:2021 規範 AM 術語，不替特定設備的精度背書。[4]

**Mesh-first:** AM slicing and scanned shapes commonly use triangle meshes, which represent complex freeform surfaces directly. **Semantics-first:** Dimensions, tolerances, materials, datums, and feature relationships support engineering change and inspection; visual similarity alone is insufficient. **Decision:** Select exchange data for the job. Send mesh plus slicing settings for display/printing; retain native CAD or an applicable STEP AP for design continuation, with drawing and revision record. ISO/ASTM 52900:2021 standardizes AM terminology, not the accuracy of a particular machine.[4]

## 10Q｜由理解到判斷的問題

1. **辨識表示：** 在一個含圓柱孔的 STL 裡，哪些幾何與設計語義可見？哪些已遺失或需外部資料？
2. **約束草圖：** 為何「尺寸都標完」仍可能欠約束？用連桿的兩孔中心作例，寫出至少一組穩定的約束關係。
3. **設計意圖：** 若連桿長度由 100 mm 改為 120 mm，哪些孔位應固定邊距、哪些應維持中心對稱？你的參數方程是什麼？
4. **可製造性：** 指出這個 6 mm 厚連桿以 3 軸銑削和材料擠出式 AM 製作時，各有兩項幾何風險。
5. **簡化分析：** 以 `δ=FL³/(3EI)` 說明 `L` 增加 10% 時撓度如何變化，其他條件不變。
6. **邊界條件：** 為何把螺栓孔整圈固定可能高估連桿剛度？如何建立較合理的簡化支承？
7. **拓樸最佳化：** 設計域、載荷、支承、體積率與製程限制各錯一項時，輸出會如何誤導設計者？
8. **格式交換：** 何時選原生 CAD、STEP 或 STL？列出每種格式最重要的保留資訊與風險。
9. **尺寸鏈：** 若孔中心距要求 `50.00 ±0.10 mm`，如何分配兩孔位置公差，並用量測確認組件功能？
10. **設計審查：** 伺服座與連桿交付前，你會用哪些模型檢查、工程圖、材料／製程資料與實物試驗作為放行證據？

## 5DD｜五個深入概念

### DD1｜設計意圖是可測試的變更規則 | Design intent is a testable change rule

**English.** A good parametric model makes a planned change produce a planned geometric response. For a symmetric two-hole link of length `L=100 mm` with end margin `e=10 mm`, define `x₁=e` and `x₂=L−e`; the pitch is `p=L−2e=80 mm`. If `L` changes to `120 mm`, the pitch becomes `100 mm` while each end margin stays `10 mm`. That is explicit intent. A model that happens to look right at one dimension but breaks under this perturbation has not encoded the intended rule. Sutherland’s 1963 Sketchpad work is an early documented example of constraint-based interactive geometry.[3]

**中文。** 好的參數模型會令指定的變更產生預期幾何反應。對長 `L=100 mm`、端邊距 `e=10 mm` 的對稱雙孔連桿，定義 `x₁=e`、`x₂=L−e`，孔距為 `p=L−2e=80 mm`。若 `L` 改成 `120 mm`，孔距變成 `100 mm`，兩端邊距仍為 `10 mm`。這是清楚的設計意圖。若模型只在單一尺寸下外觀正確，受到這種尺寸擾動就失效，代表規則沒有被編入模型。Sutherland 於 1963 年的 Sketchpad 是早期有文獻紀錄的互動約束幾何系統。[3]

### DD2｜網格誤差不是只有檔案大小 | Mesh error is more than file size

**English.** A triangle mesh replaces an analytic surface with planar facets. For a circular arc of radius `R` approximated by a chord spanning angle `θ`, the radial sagitta error is `s=R[1−cos(θ/2)]`. With `R=10 mm` and `θ=10°`, `s≈0.0381 mm`; reducing facet angle lowers geometric error but increases triangles and file size. This approximation error is separate from printer dimensional error, shrinkage, and measurement uncertainty. Choose tessellation by the drawing tolerance and downstream use, then inspect the manufactured feature independently.

**中文。** 三角網格以平面 facet 近似解析曲面。半徑 `R` 的圓弧以夾角 `θ` 的弦近似時，弓高誤差為 `s=R[1−cos(θ/2)]`。取 `R=10 mm`、`θ=10°`，得 `s≈0.0381 mm`；縮小 facet 角度會降低幾何近似誤差，但增加三角形數與檔案大小。這項誤差與打印尺寸誤差、收縮及量測不確定度不同。應依工程圖公差和下游用途選網格精度，再獨立檢查實物尺寸。

### DD3｜交換格式的保真度由任務定義 | Fidelity depends on the exchange task

**English.** A native feature model is best suited to continuing edits in the same CAD ecosystem. STEP is a standardized product-data exchange family; its actual fidelity depends on the chosen application protocol and translator implementation. NIST’s Pratt describes STEP as broader than pure-geometry exchange and notes that AP 203 included shape and assembly/configuration information, while its shape representations were not the same as a feature-history model.[5] STL is a faceted surface representation commonly used in printing workflows, not a complete product definition. For release, pair geometry with units, revision, material, critical dimensions, and acceptance criteria.

**中文。** 原生特徵模型適合在同一 CAD 生態系繼續修改。STEP 是標準化產品資料交換系列；實際保真度取決於選用的應用協定與轉譯器。NIST 的 Pratt 說明 STEP 涵蓋範圍廣於純幾何交換，並指出 AP 203 包含形狀及組件／組態資訊，但其形狀表示不等同特徵歷程模型。[5] STL 是打印流程常見的 facet 表面表示，不是完整產品定義。正式交付須連同單位、版次、材料、關鍵尺寸及驗收準則。

### DD4｜最佳化輸出仍須成為工程零件 | An optimized shape still needs engineering definition

**English.** Structural topology optimization distributes material inside a defined domain to meet an objective under loads, supports, and constraints. A low-compliance or low-mass mathematical result does not itself specify machinable radii, minimum wall, surface finish, tolerances, fastener access, or inspection. Sigmund and Maute’s 2013 review compares method families; it is a reminder that formulation and numerical method affect results, not a guarantee that every optimum is buildable.[6] Convert the result into a manufacturable geometry, rerun the analysis on that geometry, and test the joints and load path.

**中文。** 結構拓樸最佳化是在已定義的設計域內，按載荷、支承和限制分配材料，以達成目標。低柔度或低質量的數學解不會自動給出可銑削圓角、最小壁厚、表面粗糙度、公差、螺絲工具空間或檢驗方式。Sigmund 與 Maute 於 2013 年的回顧比較不同方法族，提醒我們問題定式與數值方法會影響結果；它不保證任意最佳解都能製造。[6] 將結果重建為可製造幾何，再對該幾何重做分析，並驗證接頭和載荷路徑。

### DD5｜公差要形成可驗證的功能鏈 | Tolerance must form a verifiable functional chain

**English.** A tolerance belongs to a function, datum scheme, process capability, and inspection plan. Suppose a bracket requires two pin axes `50.00 ±0.10 mm` apart. If both hole centres are independently located from one datum with `±0.05 mm` worst-case errors in opposite directions, the centre distance can deviate by `±0.10 mm` before adding datum or measurement uncertainty. A drawing must therefore define the datum and geometric controls that match the assembly function. A nominally accurate CAD model cannot prove the manufactured part meets that requirement.

**中文。** 公差須連結功能、基準系統、製程能力及檢驗計畫。假設支架要求兩銷軸距 `50.00 ±0.10 mm`。若兩孔中心分別由同一基準定位，各有 `±0.05 mm` 極限誤差且方向相反，中心距在計入基準與量測不確定度前已可能偏差 `±0.10 mm`。工程圖必須以符合組裝功能的基準和幾何控制定義要求。CAD 名義尺寸正確，不能證明實物合格。

## 10SL｜十個 worked solutions：方程、數值與可執行 Python

每段程式只用 Python 標準函式庫。將各段獨立複製執行；答案由程式印出。數字是教學設計值，實際設計應使用已確認的材料、設備能力與安全要求。

Each snippet uses only the Python standard library. Run each independently; it prints the worked result. Values are teaching inputs; real designs require confirmed material properties, process capability, and safety requirements.

### SL1｜參數式孔距 | Parametric hole pitch

由 `L=100 mm`、兩端邊距 `e=10 mm` 求孔距 `p=L−2e`。答案 `80 mm`。

```python
L, e = 100.0, 10.0  # mm
p = L - 2 * e
assert p == 80.0
print(f"hole pitch = {p:.1f} mm")
```

### SL2｜圓弧網格弓高 | Arc tessellation sagitta

`R=10 mm`、facet 夾角 `θ=10°`，`s=R(1−cos(θ/2))≈0.0381 mm`。這是幾何離散誤差，不是打印公差。

```python
import math
R, theta_deg = 10.0, 10.0
s = R * (1 - math.cos(math.radians(theta_deg / 2)))
assert 0.0380 < s < 0.0382
print(f"sagitta = {s:.4f} mm")
```

### SL3｜圓孔周長與面積 | Circular hole perimeter and area

直徑 `d=6 mm` 的孔，周長 `πd=18.850 mm`，面積 `πd²/4=28.274 mm²`。

```python
import math
d = 6.0  # mm
perimeter = math.pi * d
area = math.pi * d**2 / 4
print(f"perimeter={perimeter:.3f} mm, area={area:.3f} mm^2")
```

### SL4｜梁截面慣性矩 | Beam second moment of area

矩形截面 `b=20 mm`、彎曲方向高度 `h=6 mm`，`I=bh³/12=360 mm⁴=3.60×10⁻¹⁰ m⁴`。

```python
b, h = 0.020, 0.006  # m
I = b * h**3 / 12
assert abs(I - 3.60e-10) < 1e-15
print(f"I={I:.3e} m^4")
```

### SL5｜懸臂端撓度 | Cantilever tip deflection

取 `F=20 N`、`L=0.10 m`、`E=69 GPa` 及 SL4 截面，`δ=FL³/(3EI)≈2.68 mm`。

```python
F, L, E, I = 20.0, 0.10, 69e9, 3.60e-10
delta = F * L**3 / (3 * E * I)
print(f"tip deflection={delta*1000:.2f} mm")
```

### SL6｜截面名義彎曲應力 | Nominal bending stress

根部彎矩 `M=FL=2 N·m`，`σ=Mc/I`，`c=h/2=0.003 m`，故名義應力約 `16.7 MPa`。忽略應力集中。

```python
F, L, h, I = 20.0, 0.10, 0.006, 3.60e-10
M = F * L
sigma = M * (h / 2) / I
print(f"nominal root stress={sigma/1e6:.1f} MPa")
```

### SL7｜材料體積與質量 | Material volume and mass

忽略孔、圓角與支架，連桿包絡長方體 `100×20×6 mm`，體積 `12 cm³`。以 `ρ=2700 kg/m³` 教學密度估算，質量 `32.4 g`。

```python
L, b, h = 0.100, 0.020, 0.006  # m
rho = 2700.0  # kg/m^3
volume = L * b * h
mass = rho * volume
print(f"volume={volume*1e6:.1f} cm^3, mass={mass*1000:.1f} g")
```

### SL8｜最壞情況尺寸鏈 | Worst-case tolerance stack

兩個獨立孔位置誤差均為 `±0.05 mm`，孔距最壞情況為 `±0.10 mm`。RSS 統計估算約 `±0.0707 mm`，只在獨立、適用統計假設下使用，不能替代最壞情況保證。

```python
import math
t1 = t2 = 0.05  # mm
worst_case = t1 + t2
rss = math.sqrt(t1**2 + t2**2)
print(f"worst case=±{worst_case:.3f} mm; RSS=±{rss:.4f} mm")
```

### SL9｜簡化材料量最佳化 | Simple material-removal estimate

若拓樸設計概念去除包絡體積的 `30%`，質量比例在同材料下為 `0.70`；32.4 g 變成 `22.68 g`。此比例估算不評估剛度或強度。

```python
mass0, removed_fraction = 32.4, 0.30  # g
mass1 = mass0 * (1 - removed_fraction)
assert abs(mass1 - 22.68) < 1e-12
print(f"estimated mass={mass1:.2f} g; reduction={removed_fraction:.0%}")
```

### SL10｜製程交付前的數值閘門 | Numeric release gate

示範檢查模型尺寸、公差與設計估算是否在設定界限內；這不是正式工程放行。設計輸入：`L=100 mm`、孔距 `80 mm`、名義根部應力 `16.7 MPa`，教學許用上限 `40 MPa`。

```python
L_mm, pitch_mm, stress_MPa, limit_MPa = 100.0, 80.0, 16.7, 40.0
checks = {
    "length": 99.9 <= L_mm <= 100.1,
    "pitch": 79.9 <= pitch_mm <= 80.1,
    "stress_estimate": stress_MPa < limit_MPa,
}
for name, passed in checks.items():
    print(f"{name}: {'PASS' if passed else 'FAIL'}")
assert all(checks.values())
```

## 5MR｜五張本課專屬 Mermaid 圖

### 1. 參數模型的依賴鏈 | Parametric dependency chain

```mermaid
flowchart LR
  A[Design parameters L e t] --> B[Constrained sketch]
  B --> C[Extrude link]
  C --> D[Hole pattern]
  D --> E[Mass and drawing checks]
  A -. change propagates .-> B
```

### 2. 需求到製造交付 | Requirements-to-fabrication flow

```mermaid
flowchart TD
  R[Load and assembly requirements] --> D[Datums and dimensions]
  D --> C[Parametric CAD]
  C --> V[Geometry and analysis checks]
  V --> P{Process selected?}
  P -->|CNC| M[Tool access and fixture review]
  P -->|AM| A[Orientation support wall review]
  M --> Q[Drawing inspection plan]
  A --> Q
  Q --> X[Released package and revision]
```

### 3. CAD 表示法選擇 | CAD representation decision

```mermaid
flowchart TD
  S[What must downstream users do?] --> E{Continue design edits?}
  E -->|Yes same CAD system| N[Native feature model]
  E -->|Yes across systems| T[STEP with AP and translator check]
  E -->|Print or visualize shape| STL[Mesh with units and tessellation check]
  T --> I[Inspect critical geometry and semantics]
  STL --> I
  N --> I
```

### 4. 簡化分析的迭代 | Simplified analysis iteration

```mermaid
flowchart LR
  G[Link geometry and material] --> B[Loads and supports]
  B --> A[Beam estimate or FEA]
  A --> C{Deflection and stress acceptable?}
  C -->|No| U[Revise section or load path]
  U --> G
  C -->|Yes| D[Manufacturing review]
  D --> T[Prototype and measure]
  T --> V[Compare model with test]
```

### 5. 伺服座組裝介面 | Servo-mount assembly interface

```mermaid
classDiagram
  class Link {
    +length_mm: 100
    +thickness_mm: 6
    +datum_A: mounting_face
  }
  class ServoMount {
    +hole_pitch_mm: 80
    +datum_B: shaft_axis
  }
  class FastenerSet {
    +nominal_diameter_mm: 3
    +clearance_check()
  }
  Link "1" --> "1" ServoMount : locating datums
  ServoMount "1" --> "2" FastenerSet : clamped joint
```

## Hybrid arm 連結與交付檢查

本課模型直接連到混合機械臂的 link、伺服座、軟夾爪模具與打印治具。先定義基準與接口，再做可改參數模型；對承載件計算負載路徑並標出分析假設；按加工／打印方向檢查可達性、支撐與最小特徵；最後把 CAD、交換檔、工程圖、製程設定和實測結果以同一版次歸檔。

The course model connects directly to hybrid-arm links, servo mounts, soft-gripper molds, and print fixtures. Define datums and interfaces before building editable parameters. For load-bearing parts, record the load path and analysis assumptions. Check machining access or print orientation, support, and minimum features. Archive CAD, exchange files, drawings, process settings, and measured results under one revision.

## References

[1]: https://www4.mae.cuhk.edu.hk/wp-content/uploads/2023/10/MAEG-4-Year-Curriculum-2024-Entry.pdf "CUHK MAE Four-Year Curriculum for 2024 Entry"
[2]: https://dl.acm.org/doi/10.1145/356827.356833 "Representations for Rigid Solids: Theory, Methods, and Systems"
[3]: https://dspace.mit.edu/entities/publication/b5e8025c-c8b2-4843-84e0-76db824e07e6 "Sketchpad, a Man-Machine Graphical Communication System"
[4]: https://cdn.standards.iteh.ai/sist-preview/74514/aa9c4ef281ff48cea23757dbb8b5bb07/ISO-ASTM-52900-2021.pdf "ISO/ASTM 52900:2021 Additive Manufacturing Vocabulary"
[5]: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=821600 "Introduction to ISO 10303: The STEP Standard for Product Data Exchange"
[6]: https://doi.org/10.1007/s00158-013-0978-6 "Topology Optimization Approaches: A Comparative Review"
