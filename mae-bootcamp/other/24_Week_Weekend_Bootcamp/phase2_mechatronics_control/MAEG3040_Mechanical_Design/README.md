# MAEG3040 Mechanical Design

**Phase 2 | 24-Week Weekend Bootcamp | Mechanical design for a 3R robot arm**

MAEG3040 Mechanical Design connects engineering design principles with machine elements and kinematics. CUHK's official course description also names load analysis, design for manufacturing, reliability and human factors. This guide turns those topics into a traceable design workflow for the bootcamp's 3R arm. [1]

**課程定位：Phase 2 | 24 週週末 Bootcamp | 以 3R 機械手臂為機械設計案例**

MAEG3040 Mechanical Design 將工程設計原則、機械元件與運動學連起來。中大官方課程簡介亦列出載荷分析、可製造性設計、可靠度與人因。本指南把這些主題整合為 3R 手臂可追溯的設計流程。[1]

> **使用方式 / How to use:** Work from requirements to load cases, preliminary sizing, component selection, verification and design review. Values in the worked examples are explicitly teaching assumptions, not specifications for a real robot. Replace them with measured or project-approved values before fabrication.
>
> 依序完成需求、載荷工況、初步尺寸、元件選型、驗證與設計審查。例題數值均為教學假設，並非真實機器人規格；加工前須換成實測或專案核准數據。

## Course outcomes and design thread

By the end, a learner should be able to:

1. Translate a motion task into functions, constraints, interfaces and measurable acceptance criteria.
2. Draw free-body diagrams and carry forces and moments through links, joints, bearings, fasteners and base.
3. Check static strength, stiffness, fatigue risk and basic bearing life with stated assumptions.
4. Select materials and standard components using load, environment, manufacturing and maintenance constraints.
5. Compare bolted and welded joints, account for tolerance and fit, and explain the consequences for serviceability.
6. Produce a short, reviewable design package with calculations, a bill of materials, risks and test evidence.

完成後，學習者應能把運動任務化為功能、限制、介面與可量測驗收條件；繪製自由體圖並沿連桿、關節、軸承、緊固件和底座追蹤載荷；在清楚列明假設下檢查靜強度、剛度、疲勞風險及基本軸承壽命；按載荷、環境、製造和維護需求選材料及標準件；比較螺栓與焊接接頭，解釋公差配合及維修性；最後交付含計算、物料清單、風險與測試證據的設計包。

**Prerequisites / 先修能力:** statics, strength of materials, engineering materials, basic calculus, and elementary Python. Use the official course description as the scope anchor; check the current course offering and handbook for semester-specific requirements. [1] [2]

## 5MM — five mental models

### 1. Design begins with a verifiable requirement

A design is a set of decisions under constraints, not a shape made in CAD. Convert “carry a small object” into a load, reach, speed, positioning tolerance, duty cycle and interface. Pahl and Beitz's systematic design method (1984) separates task clarification, conceptual design, embodiment and detail design; the useful lesson is to keep each decision traceable to a requirement. [3]

**Example.** Assume a 3R arm carries a 0.50 kg payload at a 0.30 m horizontal reach. Payload-only shoulder moment is `M = m g r = 0.50 × 9.81 × 0.30 = 1.47 N·m`. This excludes links, gripper, acceleration and friction, so it is a lower-bound load case, not a motor rating.

設計是受限制條件約束的一連串決策，不是先在 CAD 畫出外形。把「搬起小物件」轉成負載、工作半徑、速度、定位公差、工作循環和介面需求。Pahl 與 Beitz（1984）的系統設計方法將任務澄清、概念設計、實體設計和細節設計分開；重點是每項決策都能追溯至需求。[3]

**例子。** 假設 3R 手臂在水平伸展 0.30 m 時搬運 0.50 kg 酬載。只計酬載的肩關節力矩為 `M = m g r = 0.50 × 9.81 × 0.30 = 1.47 N·m`。這沒有計入連桿、夾爪、加速和摩擦，因此只是載荷下限，不能直接當成馬達額定值。

### 2. Loads travel through a continuous path

A part is safe only when its load path reaches the ground through interfaces that can transmit the required forces and moments. For a cantilever link with end force `F`, the root bending moment is `M = F L`; for a rectangular section, nominal bending stress is `σ = M c / I`, where `I = b h³/12` and `c = h/2`. A shoulder bracket can fail at its bolt group or bearing seat even when the link itself is strong.

**Example.** A 20 N end load on a 0.25 m link gives `M = 5.0 N·m`. For a 20 mm wide by 30 mm deep rectangular section, `I = 4.50×10⁻⁸ m⁴`; `σ = 1.67 MPa` before local stress concentration and dynamic effects.

構件只有在載荷能經各介面傳到地面、且介面能承受所需力與力矩時才算安全。懸臂連桿受端部力 `F` 時，根部彎矩為 `M = F L`；矩形截面的名義彎曲應力為 `σ = M c / I`，其中 `I = b h³/12`、`c = h/2`。即使連桿本體足夠強，肩座螺栓組或軸承座仍可能先失效。

**例子。** 0.25 m 連桿末端承受 20 N，根部彎矩是 `5.0 N·m`。若截面寬 20 mm、深 30 mm，則 `I = 4.50×10⁻⁸ m⁴`，名義應力為 `1.67 MPa`；尚未計入局部應力集中與動態效應。

### 3. Failure mode chooses the calculation

Yielding, fracture, fatigue, buckling, wear and bearing damage are different mechanisms. A static von Mises check cannot establish fatigue life; an endurance-life estimate cannot establish stiffness or joint slip. Budynas and Nisbett's *Shigley's Mechanical Engineering Design* (2024 release) organizes design around materials, stress and deflection, failure prevention, and individual machine elements. Use the model that matches the credible failure mode. [4]

**Example.** A steel shaft carrying steady torque and rotating under a fixed transverse load sees approximately steady torsional shear but fully reversed bending at a surface point. That combination requires a fatigue treatment of alternating and mean stress, not a single peak-stress check.

降伏、斷裂、疲勞、挫屈、磨耗和軸承損傷是不同機制。靜態 von Mises 檢查不能證明疲勞壽命；疲勞壽命估算也不能證明剛度或接頭不滑移。Budynas 與 Nisbett 的《Shigley's Mechanical Engineering Design》（2024 年版）按材料、應力與撓度、失效預防及機械元件組織設計方法。計算模型要對應可信的失效模式。[4]

**例子。** 鋼軸在穩定扭矩下旋轉，並承受方向固定的橫向力時，扭轉剪應力近似穩定，但軸表面某點的彎曲應力會近似完全反向循環。此組合要分析交變與平均應力的疲勞，而不只是檢查單一峰值應力。

### 4. Safety factor is tied to evidence and consequences

For a simple strength check, `n = S_allow / σ_working`; the numerator and denominator must describe compatible failure modes and units. A factor is meaningful only when loads, material condition, geometry, manufacturing variation and consequence of failure are considered. Reliability is a probability of meeting a stated performance criterion over a stated time or mission, not another name for factor of safety.

**Example.** If a preliminary yield strength is 250 MPa and calculated nominal stress is 50 MPa, the nominal static yield factor is `n_y = 5`. That number says nothing by itself about fatigue, a loose fastener, a brittle defect or an uncertain load spectrum.

簡單強度檢查可寫為 `n = S_allow / σ_working`；分子與分母必須對應同一失效模式並使用相容單位。只有同時考慮載荷、材料狀態、幾何、製程變異及失效後果，安全係數才有意義。可靠度是指定期間或任務內符合性能準則的機率，不是安全係數的另一個名稱。

**例子。** 若初步屈服強度為 250 MPa、名義計算應力為 50 MPa，靜態屈服安全係數為 `n_y = 5`。這個數字本身不能說明疲勞、鬆動螺栓、脆性缺陷或不確定載荷譜是否安全。

### 5. Design is an evidence-driven iteration

A useful loop is requirement → concept → load model → sizing → component choice → verification → test → revision. Pugh's *Total Design* (1991) treats product development as an iterative, cross-functional process rather than a one-pass drawing exercise. FEA and CAD belong inside that loop; neither repairs an incorrect boundary condition, load path or acceptance criterion. [5]

**Example.** If a prototype's end-point deflection is 4 mm against a 2 mm target, identify whether the dominant compliance is link bending, bearing clearance, joint flexibility or base motion before increasing motor torque or indiscriminately thickening every link.

有效設計循環是需求 → 概念 → 載荷模型 → 尺寸初算 → 元件選型 → 驗證 → 測試 → 修訂。Pugh 的《Total Design》（1991）把產品開發視為反覆且跨職能的過程，而非一次畫圖交件。FEA 與 CAD 是循環內的工具；錯誤的邊界條件、載荷路徑或驗收準則不會因模型漂亮而被修正。[5]

**例子。** 若原型末端撓度是 4 mm，而目標為 2 mm，先判斷主要柔度來自連桿彎曲、軸承間隙、關節柔度還是底座移動，再決定是否增加連桿剛度；不要先盲目提高馬達扭矩或把所有連桿加厚。

## 3DG — three productive design disagreements

### 1. First-principles sizing or standard-component selection?

**Calculation-first view:** derive loads, stiffness and failure margins before choosing a component. This is essential for a new load path or a safety-critical interface. **Catalogue-first view:** use a documented standard component when its ratings and mounting conditions match the duty; it can be cheaper and more repeatable than inventing an equivalent. The resolution is a loop: calculate the required duty, shortlist standards, then verify installed conditions. Do not treat catalogue ratings as universal allowable loads.

**計算優先：** 遇上新載荷路徑或安全關鍵介面，先推導載荷、剛度和失效裕度。**標準件優先：** 當額定值和安裝條件符合工況時，採用有文件的標準件通常較便宜且一致。較好的流程是先計算需求，再篩選標準件，最後核實實際安裝條件。型錄額定值並非無條件適用的容許載荷。

### 2. Simplified fatigue criterion or richer life model?

**Conservative line method:** Goodman is linear and convenient for screening mean and alternating stress. **More detailed method:** material-specific S–N data, surface and size effects, notch sensitivity, variable-amplitude loading and statistical scatter can change the predicted life. The first method is suitable for a transparent preliminary comparison; it is not a substitute for test data or a validated duty spectrum when fatigue dominates the consequence.

**簡化疲勞準則：** Goodman 直線容易計算，適合初步篩查平均與交變應力。**較完整壽命模型：** 材料 S–N 數據、表面與尺寸效應、缺口敏感度、變幅載荷及統計散布都會影響壽命。簡化方法適合透明的初步比較；若疲勞失效後果重大，就不能代替試驗資料或經驗證的工作載荷譜。

### 3. CAD/FEA early or sketches and hand calculations first?

**Digital-first view:** CAD exposes packaging conflicts and FEA helps inspect complex stress fields. **Hand-first view:** a free-body diagram and beam estimate reveal the order of magnitude and catch mistaken constraints before mesh work. Both are valid at different resolution levels. Build a simple model first, compare it with a hand estimate, then refine geometry and mesh where the decision is sensitive.

**數位優先：** CAD 可及早發現空間衝突，FEA 有助觀察複雜應力場。**手算優先：** 自由體圖與梁估算能先判斷量級，也可在網格分析前找出錯誤約束。兩者適用於不同精細程度。先建立簡化模型並與手算比較，再針對影響設計決策的幾何與網格細化。

## 10Q — questions for design review

1. Which requirement is measurable, and what test demonstrates it? / 哪項需求可量測？用甚麼測試證明？
2. What complete load path transmits the worst-case payload moment to the base? / 最嚴苛酬載力矩如何沿完整路徑傳至底座？
3. How do link mass and acceleration change shoulder and elbow torque? / 連桿質量與加速度如何改變肩、肘關節扭矩？
4. Which failure mode governs the shaft: yield, fatigue, deflection or keyway damage? / 軸的主控失效是屈服、疲勞、撓度還是鍵槽損傷？
5. When does a bearing's basic rating life fail to describe the actual service life? / 軸承基本額定壽命何時不能代表實際服役壽命？
6. What makes a bolted joint resist slip under reversing load? / 反向載荷下，螺栓接頭靠甚麼抵抗滑移？
7. Which tolerance controls joint backlash, and how will it be inspected? / 哪項公差控制關節回差？如何檢驗？
8. When is a welded bracket less serviceable than a bolted bracket? / 甚麼情況下焊接支架的維修性不如螺栓支架？
9. Which design change reduces mass without making deflection or fatigue worse? / 哪種減重改動不會惡化撓度或疲勞？
10. What single test would most efficiently falsify the current design assumptions? / 哪項測試最有效地推翻目前的設計假設？

## 5DD — focused concept dives

### DD1. Load path, stiffness and precision

A robot link is not judged by stress alone. For a cantilever with end force `F`, length `L`, elastic modulus `E` and second moment `I`, small-deflection beam theory gives `δ = F L³/(3 E I)`. Deflection grows with the cube of reach, so shortening an overhung bracket can outperform a modest increase in motor size. Real joints add bearing, fastener and contact compliance. Estimate each series compliance and test the assembled arm at the end effector.

機械手臂連桿不能只看應力。懸臂端力 `F`、長度 `L`、彈性模數 `E`、截面二次矩 `I` 的小撓度梁模型為 `δ = F L³/(3 E I)`。撓度與伸距三次方成正比，因此縮短懸臂支架可能比略微加大馬達更有效。實際關節還有軸承、螺栓和接觸柔度；應估算串聯柔度，並在末端測試整機。

**數值例 / Worked value:** With `F=20 N`, `L=0.25 m`, `E=69 GPa`, `b=20 mm`, `h=30 mm`, `I=bh³/12=4.50×10⁻⁸ m⁴`, the beam estimate is `δ=0.0336 mm`. This excludes joint and base motion. A fivefold reach increase would multiply this idealized deflection by `5³=125`, if other inputs stayed fixed.

### DD2. Fatigue means stress history matters

For fluctuating normal stress, `σa = (σmax − σmin)/2` and `σm = (σmax + σmin)/2`. The modified Goodman screening relation is `σa/Se + σm/Sut ≤ 1/n`, where `Se` is the corrected endurance strength, `Sut` is ultimate tensile strength and `n` is the chosen design factor. A positive tensile mean stress reduces the available alternating-stress margin. Surface finish, size, reliability, temperature and notch effects must be represented in the selected `Se`; the simple equation does not supply those values.

對變動正應力，`σa = (σmax − σmin)/2`，`σm = (σmax + σmin)/2`。修正 Goodman 初篩式為 `σa/Se + σm/Sut ≤ 1/n`；`Se` 是修正後耐久強度，`Sut` 是抗拉極限強度，`n` 是設計係數。正拉伸平均應力會降低可用交變應力裕度。表面粗糙度、尺寸、可靠度、溫度和缺口效應須反映於 `Se`；公式本身不會替你提供這些數據。

**數值例 / Worked value:** Let `σa=80 MPa`, `σm=40 MPa`, `Se=200 MPa`, `Sut=600 MPa`. Goodman utilization is `80/200 + 40/600 = 0.467`; the corresponding screening factor is `n=1/0.467=2.14`. This result is only as credible as the chosen corrected `Se` and load history.

### DD3. Bearing life is a rating, not a promise

For a ball bearing under constant equivalent dynamic load `P`, the basic rating life model is `L10 = (C/P)^p × 10⁶ revolutions`, with exponent `p=3` for ball bearings; `C` and `P` must be in the same force units. At constant speed `n_rpm`, hours are `L10h = L10/(60 n_rpm)`. ISO 281:2007 defines basic rating life as the life associated with 90% reliability under its stated assumptions; it also provides modified life methods and excludes wear, corrosion and electrical erosion. [6]

滾珠軸承承受恆定等效動載荷 `P` 時，基本額定壽命模型為 `L10 = (C/P)^p × 10⁶` 轉，滾珠軸承指數 `p=3`；`C` 與 `P` 必須使用相同力單位。轉速 `n_rpm` 恆定時，壽命小時數為 `L10h = L10/(60 n_rpm)`。ISO 281:2007 將基本額定壽命定義為指定假設下 90% 可靠度所對應的壽命，並提供修正壽命方法；標準不涵蓋磨耗、腐蝕和電蝕。[6]

**數值例 / Worked value:** If `C=2.0 kN`, `P=0.50 kN`, `L10=64×10⁶` revolutions. At 300 rpm, `L10h≈3,556 h`. This does not account for contamination, misalignment, lubrication or shock unless the applicable modified-life method includes them.

### DD4. Joint choice is a lifecycle decision

A bolted joint is demountable and can support adjustment, inspection and replacement. Its design depends on preload, friction, bolt-group geometry, separation and fatigue; a bolt's nominal tensile capacity alone does not prove that the joint will not slip. A welded joint can reduce part count and package size, but creates a permanent joint and a heat-affected region that changes inspection and repair. Choose using load direction, access, environment, production method and maintenance plan. The correct choice may differ between a prototype and a production arm.

螺栓接頭可拆卸，便於調整、檢查與更換。設計要考慮預緊力、摩擦、螺栓組幾何、接合面分離和疲勞；只看螺栓名義抗拉能力，不能證明接頭不滑移。焊接接頭可減少零件和空間，但屬永久接合，熱影響區亦會改變檢查與修理方式。選擇時要看載荷方向、維修空間、環境、製程和維護計劃。原型機與量產手臂的最佳選擇可能不同。

**選擇檢查 / Decision check:** For a shoulder bracket that must be re-aligned after bearing replacement, specify a bolted interface with locating features. For a sealed, low-service base weldment, welding may reduce assembly interfaces. In both cases, calculate the actual load transfer and define an inspection method.

### DD5. Tolerances turn nominal geometry into real assembly

A CAD model shows ideal dimensions; manufactured parts have size, form and position variation. A clearance fit permits relative motion; an interference fit creates contact pressure and can transmit torque, but changes assembly force and residual stress. A robot joint also needs controlled bearing seats, shoulder faces, shaft runout and coaxiality. Specify tolerances only where function needs them, choose a datum scheme that reflects assembly, and plan a measurable inspection.

CAD 模型顯示理想尺寸；實際製件存在尺寸、形狀和位置偏差。間隙配合容許相對運動；過盈配合會產生接觸壓力並能傳遞扭矩，但也改變裝配力和殘留應力。機器人關節還須控制軸承座、軸肩端面、軸跳動與同軸度。只在功能需要處標註公差，基準系統要反映裝配方式，並安排可量測的檢驗方法。

**Design check / 設計檢查:** State whether the joint is intended to rotate, locate or transmit torque. Then identify the mating feature, fit class or explicit limits, datum, inspection instrument and acceptable backlash. A tolerance without a function or verification method is not a complete design instruction.

## 10SL — worked solutions and runnable Python

Each block is a standalone Python 3 program using only the standard library. Run with `python3`; outputs are printed for comparison with the hand calculation. All dimensions and strengths in these exercises are teaching assumptions.

每段程式均可獨立以 Python 3 執行，只使用標準函式庫，並列印結果供手算核對。題目所用尺寸與材料強度均為教學假設。

### SL1. Payload moment / 酬載力矩

**Problem:** A 0.50 kg payload is 0.30 m from the shoulder. Find the gravity moment using `g=9.81 m/s²`. **Answer:** `1.4715 N·m`, payload only.

```python
m_kg, r_m, g = 0.50, 0.30, 9.81
moment_nm = m_kg * g * r_m
print(f"payload moment = {moment_nm:.4f} N m")
```

### SL2. Cantilever root stress / 懸臂根部應力

**Problem:** An end force of 20 N acts 0.25 m from the root. A rectangular link is 20 mm wide and 30 mm deep. Find nominal bending stress. **Answer:** `1.67 MPa`.

```python
force_n, length_m = 20.0, 0.25
width_m, depth_m = 0.020, 0.030
moment_nm = force_n * length_m
I_m4 = width_m * depth_m**3 / 12
c_m = depth_m / 2
stress_pa = moment_nm * c_m / I_m4
print(f"M = {moment_nm:.3f} N m; I = {I_m4:.3e} m^4")
print(f"nominal bending stress = {stress_pa / 1e6:.3f} MPa")
```

### SL3. Link deflection / 連桿撓度

**Problem:** Use the same geometry and force as SL2, with `E=69 GPa`. Find ideal cantilever tip deflection. **Answer:** `0.0336 mm` approximately.

```python
force_n, length_m, E_pa = 20.0, 0.25, 69e9
width_m, depth_m = 0.020, 0.030
I_m4 = width_m * depth_m**3 / 12
deflection_m = force_n * length_m**3 / (3 * E_pa * I_m4)
print(f"ideal beam deflection = {deflection_m * 1000:.3f} mm")
```

### SL4. Yield factor / 屈服安全係數

**Problem:** A steel coupon has assumed yield strength 250 MPa; nominal working stress is 50 MPa. Find the static yield factor. **Answer:** `5.00`.

```python
Sy_pa, sigma_pa = 250e6, 50e6
yield_factor = Sy_pa / sigma_pa
print(f"static yield factor = {yield_factor:.2f}")
```

### SL5. Goodman screening / Goodman 初篩

**Problem:** `σa=80 MPa`, `σm=40 MPa`, `Se=200 MPa`, `Sut=600 MPa`. Find utilization and screening factor. **Answer:** utilization `0.4667`; factor `2.14`.

```python
sigma_a, sigma_m = 80.0, 40.0  # MPa
Se, Sut = 200.0, 600.0         # MPa
utilization = sigma_a / Se + sigma_m / Sut
factor = 1.0 / utilization
print(f"Goodman utilization = {utilization:.4f}")
print(f"screening factor = {factor:.3f}")
```

### SL6. Ball-bearing L10 life / 滾珠軸承 L10 壽命

**Problem:** `C=2.0 kN`, `P=0.50 kN`, speed `300 rpm`; use `p=3`. Find basic L10 in hours. **Answer:** about `3,556 h`.

```python
C_kn, P_kn, speed_rpm, p = 2.0, 0.50, 300.0, 3
life_mrev = (C_kn / P_kn) ** p
life_revolutions = life_mrev * 1e6
life_hours = life_revolutions / (60 * speed_rpm)
print(f"L10 = {life_mrev:.2f} million revolutions")
print(f"L10 = {life_hours:.1f} hours")
```

### SL7. Gear ratio and output torque / 齒輪比與輸出扭矩

**Problem:** An ideal reduction is `4:1`, motor torque is `0.40 N·m`, and efficiency is assumed `0.85`. Estimate output torque. **Answer:** `1.36 N·m`; this is not a rating check.

```python
ratio, motor_nm, efficiency = 4.0, 0.40, 0.85
output_nm = motor_nm * ratio * efficiency
print(f"estimated output torque = {output_nm:.3f} N m")
```

### SL8. Two-bolt direct shear / 雙螺栓直接剪力

**Problem:** A 600 N in-plane force is shared equally by two identical bolts. Find average shear force per bolt. **Answer:** `300 N` per bolt. This ideal sharing ignores eccentricity and joint slip.

```python
force_n, bolt_count = 600.0, 2
shear_per_bolt_n = force_n / bolt_count
print(f"average shear per bolt = {shear_per_bolt_n:.1f} N")
```

### SL9. Factor chain for a design load / 設計載荷放大

**Problem:** A measured 40 N quasi-static force is multiplied by an explicitly assumed dynamic multiplier of 1.5. Find the design force. **Answer:** `60 N`; the multiplier must be justified for a real duty cycle.

```python
measured_force_n, dynamic_multiplier = 40.0, 1.5
design_force_n = measured_force_n * dynamic_multiplier
print(f"screening design force = {design_force_n:.1f} N")
```

### SL10. Design selection by scored criteria / 按準則評分選型

**Problem:** Score concepts from 1 (poor) to 5 (good). Weights are stiffness 0.40, serviceability 0.35 and low cost 0.25. Compare bolted concept `[4,5,3]` with welded `[5,2,4]`. **Answer:** bolted `4.10`, welded `3.70`; scores are a transparent preference model, not physical proof.

```python
weights = [0.40, 0.35, 0.25]
concepts = {"bolted": [4, 5, 3], "welded": [5, 2, 4]}
for name, scores in concepts.items():
    total = sum(w * s for w, s in zip(weights, scores))
    print(f"{name}: weighted score = {total:.2f}")
```

## 5MR — five course-specific Mermaid diagrams

### MR1. Requirement-to-verification loop / 需求至驗證循環

```mermaid
flowchart LR
    R[Task and measurable requirements] --> C[Concept and interfaces]
    C --> L[Load cases and free-body diagrams]
    L --> S[Size links joints and shafts]
    S --> P[Select materials and standard parts]
    P --> V[Strength stiffness fatigue and life checks]
    V --> T[Prototype test and inspection]
    T -->|evidence meets criteria| D[Release design package]
    T -->|failure or unmet criterion| R
```

### MR2. 3R arm load path / 3R 手臂載荷路徑

```mermaid
flowchart TD
    G[Payload and gripper] --> W[Wrist joint and bearings]
    W --> L2[Forearm link]
    L2 --> E[Elbow shaft and bearing seats]
    E --> L1[Upper-arm link]
    L1 --> S[Shoulder bearings and bracket]
    S --> B[Base plate and fasteners]
    B --> F[Ground or test fixture]
    A[Motor torque] --> W
    A --> E
    A --> S
```

### MR3. Failure-mode selection / 失效模式與分析方法

```mermaid
flowchart TD
    Q[Define load history and function] --> Y{Static peak governs?}
    Y -->|yes| ST[Yield fracture and contact checks]
    Y -->|no| CYC{Repeated or reversing load?}
    CYC -->|yes| FA[Mean alternating stress and fatigue data]
    CYC -->|no| D{Deflection or instability limits function?}
    D -->|deflection| DF[Stiffness and alignment analysis]
    D -->|instability| BU[Buckling and support conditions]
    Q --> BR{Rolling bearing present?}
    BR -->|yes| BL[Equivalent load and bearing life]
    ST --> RV[Review assumptions and consequence]
    FA --> RV
    DF --> RV
    BU --> RV
    BL --> RV
```

### MR4. 3R joint selection and fit / 3R 關節選型與配合

```mermaid
flowchart LR
    F[Joint function: rotate locate or transmit torque] --> M{Service removal required?}
    M -->|yes| J[Bolted interface with locating feature]
    M -->|no| W[Consider weld or permanent joint]
    J --> T[Specify bearing seat shaft fit and datums]
    W --> H[Check weld load path and inspection access]
    T --> I[Measure runout backlash and alignment]
    H --> I
    I --> A{Acceptance criteria met?}
    A -->|yes| R[Release assembly drawing]
    A -->|no| F
```

### MR5. Bootcamp design-review gate / Bootcamp 設計審查關卡

```mermaid
stateDiagram-v2
    [*] --> Requirements
    Requirements --> LoadModel: load cases and interfaces stated
    LoadModel --> PreliminaryDesign: reactions and moments checked
    PreliminaryDesign --> Verification: strength stiffness and component ratings
    Verification --> Prototype: margins and assumptions reviewed
    Prototype --> Test: inspection plan approved
    Test --> Release: criteria pass and evidence recorded
    Test --> Redesign: criterion fails or model is falsified
    Redesign --> LoadModel
    Release --> [*]
```

## 3R arm design mini-project and deliverables

Design a single 3R arm configuration to lift an assumed 0.50 kg payload at a 0.30 m horizontal reach. Treat these as exercise inputs, not a build specification. State the link and gripper masses you assume, the maximum acceleration, duty cycle, target positioning error and operating environment. The calculations must distinguish the payload-only lower bound from the complete arm load case.

為單一 3R 手臂配置設計搬運方案：假設在水平伸距 0.30 m 處提升 0.50 kg 酬載。這些是練習輸入，不是製造規格。自行明列連桿與夾爪質量、最大加速度、工作循環、定位誤差目標及操作環境。計算時須分清僅酬載下限與完整手臂載荷工況。

**Deliverables / 交付物**

1. **Requirement sheet:** measurable reach, payload, speed, accuracy, duty and interface requirements; identify assumptions and acceptance tests.
2. **Kinematic and load sketch:** label the three joint axes, link lengths, centre of mass, payload and gravity direction. Draw a separate free-body diagram for each link and joint.
3. **Load table:** list static hold, acceleration, emergency stop and foreseeable collision cases. Show forces, moments, directions and combinations.
4. **Preliminary calculations:** shoulder/elbow torque, one link's bending stress and deflection, one shaft's static or fatigue screen, and bearing-life estimate if a rolling bearing is selected. State units and excluded effects.
5. **Component and material rationale:** compare at least two feasible concepts for one joint or bracket. Include standard part source, material/process choice, fit, fastener access and maintenance.
6. **Verification record:** executable Python calculations or a tested notebook, drawing with datums and critical tolerances, inspection method, test results and open risks. Do not claim a validated rating from a screening calculation.

1. **需求表：** 列出可量測伸距、酬載、速度、精度、工作循環和介面；標明假設與驗收測試。
2. **運動學及載荷草圖：** 標出三個關節軸、連桿長度、質心、酬載和重力方向。每個連桿與關節分別繪製自由體圖。
3. **載荷表：** 列出靜態保持、加速、急停及可預見碰撞工況，說明力、力矩、方向和載荷組合。
4. **初步計算：** 計算肩／肘扭矩、一條連桿的彎曲應力與撓度、一根軸的靜態或疲勞篩查；選用滾動軸承時估算壽命。寫明單位及未計效應。
5. **元件與材料理由：** 比較一個關節或支架的至少兩個可行概念。附標準件來源、材料／製程選擇、配合、緊固工具空間與維護考量。
6. **驗證紀錄：** 提供可執行 Python 計算或測試過的 notebook、標註基準與關鍵公差的圖面、檢驗方法、測試結果及未解風險。不要把初篩計算宣稱為已驗證額定值。

## Source notes and recommended reading

The official CUHK course page supplies the stated MAEG3040 scope. The 2024-25 course list identifies the course as MAEG3040 Mechanical Design and says its course list is a title reference; the current student handbook governs detailed programme requirements. [1] [2] Use Budynas and Nisbett for standard machine-design treatment and component calculations, Pahl and Beitz for systematic design, and Pugh for iterative total design. [3] [4] [5]

中大官方課程頁提供本指南採用的 MAEG3040 範圍。2024-25 課程清單列出 MAEG3040 Mechanical Design，並註明課程清單僅供課名參考，詳細要求以學生手冊為準。[1] [2] 機械設計與元件計算可參考 Budynas 與 Nisbett；系統設計可讀 Pahl 與 Beitz；迭代式整體設計可讀 Pugh。[3] [4] [5]

**Suggested study order / 建議閱讀順序:** requirements and concept selection; materials and load/stress; deflection and failure prevention; shafts, fasteners and joints; rolling bearings; then manufacturing, tolerances and design review. McGraw Hill's 2024 release contents explicitly include these fundamentals, failure prevention, shafts, fasteners, bearings, FEA and geometric dimensioning and tolerancing. [4]

## References

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK Mechanical and Automation Engineering — course descriptions"
[2]: https://www4.mae.cuhk.edu.hk/wp-content/uploads/2024/07/MAEG_Course-List_20240724.pdf "CUHK MAEG Course List for 2024-25"
[3]: https://books.google.com/books/about/Engineering_Design.html?id=vZG-knC-70MC "Pahl, Beitz, Feldhusen and Grote, Engineering Design: A Systematic Approach"
[4]: https://www.mheducation.com/highered/product/shigleys-mechanical-engineering-design-nisbett.html "Budynas and Nisbett, Shigley's Mechanical Engineering Design, 2024 release"
[5]: https://searchworks.stanford.edu/view/669498 "Stuart Pugh, Total Design"
[6]: https://www.iso.org/standard/38102.html "ISO 281:2007 Rolling bearings — Dynamic load ratings and rating life"
