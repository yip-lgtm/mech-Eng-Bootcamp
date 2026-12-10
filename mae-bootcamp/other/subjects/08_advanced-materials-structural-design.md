# 08 Advanced Materials and Structural Design

## 主題定位 / Subject scope

本頁是機械工程自學主題索引與專題路線圖，不是 CUHK 正式課程大綱，也不取代工程師簽核或適用法規。它把材料選擇、結構力學、製程、失效與驗證串成一條可實作的學習路徑。建議先具備材料力學、工程材料和基本微積分；每週約投入 4–6 小時，完成下方 12 週專題。

This page is a self-study subject map, not an official CUHK course syllabus or a substitute for engineering approval and applicable codes. It connects material selection, structural mechanics, manufacturing, failure analysis, and verification. Prior study in mechanics of materials, engineering materials, and basic calculus is recommended. Allow 4–6 hours per week for the 12-week project.

## 學習成果 / Learning outcomes

完成路線後，學習者應能：

1. 將載荷、環境、成本、壽命和製造要求寫成材料選擇的功能、限制、目標與可變設計量。
2. 以量綱正確的性能指標篩選材料，並解釋材料、形狀與製程如何共同決定構件表現。
3. 估算靜態強度、剛度、屈曲、疲勞或裂紋風險，清楚說明每個模型的假設。
4. 區分各向同性金屬與方向性複合材料的失效、測試及可檢查性問題。
5. 用可重現的計算、測試計畫和設計紀錄支持選材，而不把材料資料表中的單一數字直接當作設計允許值。

By the end, learners should be able to translate requirements into function, constraints, objectives, and free variables; rank candidates with dimensionally sound indices; estimate strength, stiffness, buckling, fatigue, and crack risks while stating assumptions; distinguish metallic and composite failure and inspection issues; and support choices with reproducible calculations and a verification plan.

## 路線概覽 / Roadmap

| 週次 / Week | 主題 / Focus | 可交付成果 / Output |
|---|---|---|
| 1 | 需求、載荷案例、失效後果 / Requirements, load cases, consequences | 一頁需求與載荷表 / Requirements and load-case sheet |
| 2 | 材料家族、微結構、資料品質 / Material families, microstructure, data quality | 候選材料資料表及來源 / Sourced candidate-property sheet |
| 3 | 材料選擇：翻譯與篩選 / Selection: translation and screening | 功能—限制—目標矩陣 / Function-constraint-objective matrix |
| 4 | 材料指數與 Pareto 排序 / Indices and Pareto ranking | 可重現排名試算表或程式 / Reproducible ranking |
| 5 | 構件剛度與截面形狀 / Component stiffness and section geometry | 拉桿或懸臂樑尺寸計算 / Tie or cantilever sizing |
| 6 | 強度、屈曲與安全係數 / Strength, buckling, safety factors | 失效模式篩查 / Failure-mode screen |
| 7 | 複合材料層合板與方向性 / Composite laminates and anisotropy | 層合方向與載荷路徑草圖 / Layup and load-path sketch |
| 8 | 疲勞、裂紋與損傷容限 / Fatigue, cracks, damage tolerance | 檢查／試驗需求草案 / Inspection and test needs |
| 9 | 製程、接合、可檢查性 / Process, joining, inspectability | 製程與維修風險清單 / Process and maintenance risks |
| 10 | 環境、壽命週期、成本 / Environment, life cycle, cost | 多準則比較與敏感度 / Multi-criteria sensitivity study |
| 11 | 驗證矩陣與測試規劃 / Verification matrix and test plan | 分層試驗計畫 / Building-block test plan |
| 12 | 設計審查與技術報告 / Design review and report | 最終選材檔案 / Final selection dossier |

## 學習主幹 / Learning spine

### 需求先於材料名稱 / Requirements before material names

先記錄構件功能、載荷方向與時間歷程、幾何邊界、溫度、濕度／腐蝕介質、目標壽命、維修方式、製造批量與成本限制。將「要堅固」改寫成可驗證的條件，例如指定載荷下應力低於材料容許值，或撓度低於明確上限。載荷譜、缺口、接頭和環境會令試片資料與實際零件性能不同。

Start with function, load direction and history, geometric envelope, temperature, corrosive environment, target life, maintenance, production volume, and cost. Replace “make it strong” with a testable condition, such as a stress limit at a stated load or a maximum deflection. Load spectra, notches, joints, and environment can make coupon properties differ from component performance.

### 材料選擇的四步法 / Four steps for material selection

Ashby 式選材流程把需求轉成設計條件，再篩選不可行材料、按目標排序，最後查證高排名候選的支援資料。MIT 的課堂講義以拉桿例子說明：若長度固定、以截面積作自由變數、承受軸向拉力且以質量最小化為目標，則

\[
 m=AL\rho,\qquad \sigma=F/A\leq \sigma_y,
 \qquad m_{min}=\frac{FL\rho}{\sigma_y}.
\]

因此最大化 \(M=\sigma_y/\rho\) 可降低質量；這個指標只在上述假設下成立。實際設計還須納入接頭效率、疲勞、腐蝕、製程、材料方向性和適用規範。[1]

The Ashby-style workflow translates needs into constraints, screens out infeasible materials, ranks survivors, then checks supporting data for leading candidates. MIT’s lecture derives a tie example. For fixed length, a free cross-sectional area, axial tension, and minimum mass, the equations above yield the index \(M=\sigma_y/\rho\). This index is valid only under those assumptions. Real designs must also consider joints, fatigue, corrosion, process, anisotropy, and governing requirements.[1]

### 材料、形狀、製程不可分割 / Material, shape, and process are coupled

相同材料可因截面形狀不同而有顯著不同的彎曲剛度。對簡支梁中央點載荷，Euler–Bernoulli 梁模型給出 \(\delta=FL^3/(48EI)\)；矩形截面有 \(I=bh^3/12\)。公式假設小撓度、線彈性、均質梁和理想支承。薄壁截面可能因局部屈曲或製造限制而無法達到理想性能。MIT 的第二份講義特別把形狀與材料並列，並指出製程會限制可行幾何。[2]

Section geometry can change bending stiffness even when the material is fixed. For a simply supported beam with a central point load, Euler–Bernoulli theory gives \(\delta=FL^3/(48EI)\), with \(I=bh^3/12\) for a rectangular section. The model assumes small deflection, linear elasticity, a homogeneous beam, and ideal supports. Thin sections may be limited by local buckling and manufacturing. MIT’s second lecture treats shape and material jointly and notes process constraints on feasible geometry.[2]

### 複材設計以載荷路徑和損傷為中心 / Composite design centers on load paths and damage

纖維複材的剛度與強度依纖維方向改變；層合板的鋪層、樹脂、孔隙、自由邊、接頭和製程缺陷都可能影響破壞。不能把各向同性金屬的單一屈服強度思路直接套用。Harris、Starnes 與 Shuart 的 NASA 技術備忘錄指出，複材損傷容限需要考慮疲勞等造成的微觀損傷，並依賴試驗、分析與結構認證的建構式驗證。[3]

Fiber composites have direction-dependent stiffness and strength. Layup, matrix, voids, free edges, joints, and process defects can affect failure. A single isotropic-metal yield-strength check is not sufficient. NASA authors Harris, Starnes, and Shuart describe composite damage tolerance as requiring attention to fatigue-induced microdamage and a building-block approach linking tests, analysis, and structural certification.[3]

### 失效與試驗須對應使用情境 / Failure tests must match service conditions

線彈性斷裂力學常用 \(K_I=Y\sigma\sqrt{\pi a}\) 作裂紋尖端應力強度因子估算。當材料、幾何、裂紋方向和高約束條件滿足適用前提時，可用 \(K_I\) 與 \(K_{IC}\) 比較；ASTM E399 對金屬材料的平面應變斷裂韌度測試規定試片及有效性條件，且提醒殘留應力、循環載荷與服役環境會影響應用。[4]

ASTM E466-21 覆蓋室溫空氣中、金屬未缺口或缺口試片的軸向定幅力控制疲勞試驗，並明確說明它不涵蓋全尺寸零件或結構。把材料試片數據用於設計，必須證明試驗條件能代表服役，或明確建立轉換方法。[5]

Linear-elastic fracture mechanics often estimates crack-tip intensity with \(K_I=Y\sigma\sqrt{\pi a}\). Comparing \(K_I\) with \(K_{IC}\) is meaningful only when material, geometry, crack orientation, and high-constraint assumptions are suitable. ASTM E399 specifies specimen and validity requirements for metallic plane-strain fracture toughness testing. It also notes that residual stress, cyclic loading, and service environment affect application.[4]

ASTM E466-21 covers constant-amplitude, force-controlled axial fatigue tests on metallic unnotched or notched specimens in room-temperature air. It does not cover full-scale parts or structures. Before applying coupon results to design, show that test conditions simulate service or define a method to account for the differences.[5]

## 五個設計心智模型 / Five design mental models

1. **約束先行 / Constraints first.** 不可行方案先剔除，再比較偏好；低密度不會補償無法承載的硬性失效。
2. **性能指標是條件式結論 / Indices are conditional.** \(\sigma_y/\rho\) 用於拉伸強度受限的輕量拉桿；\(\sqrt{E}/\rho\) 可出現在剛度受限構件問題。指標依載荷、幾何自由度及目標函數而變。
3. **尺度與方向性改變答案 / Scale and direction matter.** 試片、子構件與整體結構不是同一尺度；複材還要記錄纖維方向與鋪層。
4. **製程即設計變數 / Process is a design variable.** 可製造性、接合、殘留應力、表面品質和檢查能力會改變可用性能與壽命。
5. **驗證閉環 / Verification closes the loop.** 模型預測、材料批次資料、試片測試、子構件測試與維修策略要彼此對照，不能用單一安全係數掩蓋未知失效模式。

## 有根據的設計分歧 / Three defensible design trade-offs

### 金屬還是纖維複材？ / Metal or fiber composite?

金屬具成熟的塑性變形、接合與損傷評估經驗，且各向同性近似常可簡化初步分析。複材可沿載荷方向調整剛度，卻增加層間、缺陷、檢查與修理問題。NASA 2003 報告指出，複材的各向異性及較低延性令其失效預測和維修認證不同於金屬。[3] 最佳選擇取決於零件載荷、重量價值、批量、維護資源與驗證成本。

Metals benefit from mature plasticity, joining, and damage-assessment practice; isotropic approximations often simplify preliminary analysis. Composites allow directional tailoring but introduce interlaminar, defect, inspection, and repair concerns. NASA’s 2003 report explains why anisotropy and lower ductility make composite failure prediction and maintenance distinct from metals.[3] The choice depends on part loads, weight value, production volume, maintenance capability, and verification cost.

### 解析模型還是有限元素分析？ / Closed-form model or finite elements?

解析梁、板與柱模型可快速揭示尺寸關係並檢查量級；有限元素法可表示複雜幾何、接觸與材料非線性，但網格收斂不等於模型正確。先以自由體圖和解析極限解核對邊界條件，再用網格收斂、能量平衡與獨立測試驗證 FEA。

Closed-form beam, plate, and column models expose sizing relationships and check scale quickly. Finite elements represent complex geometry, contact, and nonlinear behavior, but mesh convergence does not prove that the model is correct. Check boundary conditions against free-body diagrams and analytical limits; then verify FEA with mesh convergence, energy balance, and independent tests.

### 單一加權分數還是 Pareto 前緣？ / Weighted score or Pareto frontier?

加權分數把成本、重量和耐蝕性折成一個數，方便排序但結果受權重影響。Pareto 前緣保留無法彼此支配的候選方案，更適合顯示取捨。MIT 的 2.994 課程把多準則決策、屬性權重、排名穩定度與不確定性列為材料可靠選擇的主題。[6] 對權重做敏感度分析，避免用任意權重製造虛假的唯一答案。

A weighted score compresses cost, mass, and corrosion resistance into one number, but the ranking depends on chosen weights. A Pareto frontier preserves candidates that are not dominated by another option and makes trade-offs visible. MIT’s 2.994 course explicitly covers multi-attribute decision methods, weighting, rank stability, and uncertainty in reliable material selection.[6] Test whether the ranking survives plausible changes in weights.

## 核心方程與量綱 / Core equations and units

| 用途 / Use | 方程 / Equation | SI 單位與條件 / SI units and conditions |
|---|---|---|
| 軸向應力 / Axial stress | \(\sigma=F/A\) | Pa = N·m⁻²；均勻軸向載荷 / uniform axial loading |
| 線彈性應變 / Linear elastic strain | \(\epsilon=\sigma/E\) | 無量綱；一維線彈性 / dimensionless; uniaxial linear elasticity |
| 軸向伸長 / Axial extension | \(\delta=FL/(AE)\) | m；均質、等截面桿 / homogeneous prismatic tie |
| 彎曲正應力 / Bending stress | \(\sigma=My/I\) | Pa；Euler–Bernoulli 梁假設 / beam assumptions |
| 簡支梁中央點載荷撓度 / Simply supported beam deflection | \(\delta=FL^3/(48EI)\) | m；小撓度、線彈性 / small-deflection linear elasticity |
| Euler 柱臨界力 / Euler column load | \(P_{cr}=\pi^2EI/(KL)^2\) | N；細長直柱、彈性屈曲 / slender straight elastic column |
| 線彈性裂紋強度 / LEFM crack intensity | \(K_I=Y\sigma\sqrt{\pi a}\) | Pa·m^1/2；幾何因子 \(Y\) 無量綱 / dimensionless geometry factor |

例如，鋼材彈性模數取 \(E=200\,\text{GPa}\)，拉應力 \(\sigma=100\,\text{MPa}\)，則線彈性應變為 \(5.0\times10^{-4}\)。此值只示範計算，不是特定鋼種的設計容許值。

For example, with steel modulus \(E=200\,\text{GPa}\) and tensile stress \(\sigma=100\,\text{MPa}\), the linear-elastic strain is \(5.0\times10^{-4}\). This illustrates the calculation; it is not an allowable design value for any particular grade.

## 專題練習 / Project exercises

### 練習 A：輕量拉桿 / Exercise A: Lightweight tie

一根長 \(L=0.50\,\text{m}\) 的拉桿承受 \(F=10\,\text{kN}\)。假設鋁合金候選的密度為 \(2700\,\text{kg/m}^3\)、屈服強度為 \(250\,\text{MPa}\)。以屈服強度作初步限制，忽略接頭、疲勞與安全係數，求最小面積及質量。

A tie of length \(0.50\,\text{m}\) carries \(10\,\text{kN}\). For an aluminum candidate with density \(2700\,\text{kg/m}^3\) and yield strength \(250\,\text{MPa}\), estimate area and mass using yield strength as the preliminary limit. Ignore joints, fatigue, and safety factors.

解：\(A=F/\sigma_y=10{,}000/(250\times10^6)=4.0\times10^{-5}\,\text{m}^2=40\,\text{mm}^2\)。質量 \(m=AL\rho=0.054\,\text{kg}\)。這是理想化的下限估算，實際尺寸須按適用設計基準重新確定。

Solution: \(A=F/\sigma_y=4.0\times10^{-5}\,\text{m}^2=40\,\text{mm}^2\). The mass is \(m=AL\rho=0.054\,\text{kg}\). This idealized lower-bound estimate must be replaced by sizing under the governing design basis.

### 練習 B：材料指數排名 / Exercise B: Rank by material index

用下方程式比較示例候選材料的比屈服強度 \(\sigma_y/\rho\) 與比剛度 \(E/\rho\)。請說明這兩個排名對應不同設計目標，且不可由此直接得出安全設計。

Run the code below to compare specific yield strength \(\sigma_y/\rho\) and specific modulus \(E/\rho\) for example candidates. Explain why the rankings answer different questions and do not establish a safe design.

```python
materials = {
    "Al-6061-T6": {"rho": 2700.0, "yield_MPa": 276.0, "E_GPa": 69.0},
    "Ti-6Al-4V": {"rho": 4430.0, "yield_MPa": 880.0, "E_GPa": 114.0},
    "Steel": {"rho": 7850.0, "yield_MPa": 350.0, "E_GPa": 200.0},
}

for name, p in materials.items():
    specific_strength = p["yield_MPa"] * 1e6 / p["rho"]  # J/kg
    specific_modulus = p["E_GPa"] * 1e9 / p["rho"]       # J/kg
    print(f"{name:12s} strength/rho={specific_strength:,.0f} J/kg; "
          f"E/rho={specific_modulus:,.0f} J/kg")
```

程式資料是示範用的名義值，不代表特定供應商、熱處理狀態或產品形態的保證值。比強度高不等於耐疲勞、耐裂紋、易製造或成本低。使用實際材料資料時，記下牌號、狀態、測試方向、溫度、資料來源及統計下限。

The values are illustrative nominal inputs, not guarantees for a supplier, heat treatment, or product form. High specific strength does not imply fatigue resistance, fracture resistance, manufacturability, or low cost. For real data, record grade, condition, test direction, temperature, source, and statistical basis.

### 練習 C：驗證路徑 / Exercise C: Verification path

選一件自行設計的零件，列出三個可能失效模式。為每個模式指定模型、材料數據、試片或子構件測試，以及檢查／維修方法。指出 ASTM E399 或 E466 的試片範圍與零件驗證之間有何差異。

Choose a component and list three plausible failure modes. For each, specify a model, property data, coupon or subcomponent test, and inspection or repair method. Explain the difference between the specimen scope of ASTM E399 or E466 and component-level verification.

## 五張專屬圖 / Five subject-specific diagrams

### 1. 需求到材料候選 / From requirements to candidates

```mermaid
flowchart LR
    A[功能與使用情境 / Function and service] --> B[載荷與環境 / Loads and environment]
    B --> C[限制與目標 / Constraints and objectives]
    C --> D[材料家族篩選 / Screen material families]
    D --> E[性能指標排序 / Rank by indices]
    E --> F[製程與接合檢查 / Process and joining check]
    F --> G[候選方案與不確定性 / Candidates and uncertainty]
    G -->|不符合 / Fails| C
```

### 2. 載荷案例決定控制方程 / Load case selects governing model

```mermaid
flowchart TD
    A[載荷案例 / Load case] --> B{主導效應 / Dominant effect}
    B -->|軸向拉壓 / Axial| C[σ=F/A; δ=FL/AE]
    B -->|彎曲 / Bending| D[σ=My/I; δ from EI]
    B -->|細長柱 / Slender column| E["Pcr = pi^2 E I / (K L)^2"]
    B -->|循環載荷 / Cyclic| F[S-N or ε-N test data]
    B -->|裂紋 / Crack| G["KI = Y sigma sqrt(pi a)"]
    C --> H[假設與邊界條件 / Assumptions and boundaries]
    D --> H
    E --> H
    F --> H
    G --> H
```

### 3. 複材驗證的建構式層級 / Building-block composite verification

```mermaid
flowchart TB
    A[材料與製程 coupons / Material and process coupons] --> B[層合板 coupons / Laminate coupons]
    B --> C[接頭與細節 specimens / Joint and detail specimens]
    C --> D[子構件 tests / Subcomponent tests]
    D --> E[全尺寸結構 / Full-scale structure]
    F[缺陷假設與檢查能力 / Defect assumptions and inspectability] --> C
    F --> D
    E --> G[分析與試驗對照 / Correlate analysis and test]
    G -->|需修訂 / Revise| A
    G -->|證據充分 / Evidence adequate| H[設計基礎紀錄 / Design-basis record]
```

### 4. 疲勞與裂紋決策 / Fatigue and crack decision

```mermaid
stateDiagram-v2
    [*] --> Baseline: 記錄材料狀態 / Record material condition
    Baseline --> Cyclic: 有循環載荷 / Cyclic loading
    Cyclic --> CrackCheck: 評估裂紋假設 / Assess crack scenario
    CrackCheck --> Test: 選擇適用試驗 / Select applicable test
    Test --> Service: 對照服役環境 / Relate to service
    Service --> Inspect: 規劃檢查間隔 / Plan inspection
    Inspect --> CrackCheck: 發現或預期損傷 / Damage indication
    Inspect --> Service: 未達維修門檻 / Below action threshold
    Service --> Repair: 超過可接受限值 / Exceeds limit
    Repair --> Baseline: 修理後重新評估 / Reassess after repair
```

### 5. 多準則選材審查 / Multi-criteria selection review

```mermaid
flowchart LR
    A[硬性限制 / Hard constraints] --> B[可行候選 / Feasible candidates]
    B --> C[成本與質量 / Cost and mass]
    B --> D[壽命與耐蝕 / Life and corrosion]
    B --> E[製程與可檢查 / Process and inspectability]
    C --> F[Pareto 前緣 / Pareto frontier]
    D --> F
    E --> F
    F --> G[權重敏感度 / Weight sensitivity]
    G --> H[設計審查與決策紀錄 / Review and decision record]
```

## 建議資源 / Recommended resources

- MIT OpenCourseWare, [Materials Selection for Mechanical Design I](https://ocw.mit.edu/courses/3-080-economic-environmental-issues-in-materials-selection-fall-2005/bbc588d06a5dcaf0a3e156e2108a69ce_lec_ms1.pdf)：材料選擇的系統流程、限制與拉桿指標。[1]
- MIT OpenCourseWare, [Materials Selection for Mechanical Design II](https://ocw.mit.edu/courses/3-080-economic-environmental-issues-in-materials-selection-fall-2005/0a9684aa33bdabd205be6eb0635d6dcf_lec_ms2.pdf)：形狀因子、材料與幾何的共同選擇。[2]
- Harris, Starnes & Shuart, [NASA/TM-2003-212420](https://ntrs.nasa.gov/api/citations/20030059016/downloads/20030059016.pdf)：複材耐久性、損傷容限和建構式驗證。[3]
- ASTM International, [E399-22](https://store.astm.org/e0399-22.html)：金屬線彈性平面應變斷裂韌度試驗範圍。[4]
- ASTM International, [E466-21](https://store.astm.org/e0466-21.html)：金屬軸向定幅疲勞試片試驗範圍。[5]
- MIT OpenCourseWare, [2.994 MADM with Applications in Material Selection and Optimal Design](https://ocw.mit.edu/courses/2-994-madm-with-applications-in-material-selection-and-optimal-design-january-iap-2007/)：多準則決策、權重、不確定性與排名穩定度。[6]
- Ashby, *Materials Selection in Mechanical Design*, 3rd ed. (2005)：材料指數與系統選材方法。MIT 3.080 講義引用本書作為 Ashby 方法來源。[1]

## 完成標準 / Completion criteria

提交一份可重現的選材檔案，至少包含：需求和載荷案例、排除候選的理由、材料數據來源及狀態、材料／形狀／製程的取捨、至少一個明列假設的結構計算、失效模式與驗證矩陣、多準則敏感度結果，以及限制與後續工作。任何數值結論都須標出單位、材料狀態和適用假設。

Submit a reproducible selection dossier with requirements and load cases, rejection reasons, sourced material data and condition, material/shape/process trade-offs, at least one structural calculation with stated assumptions, a failure-mode and verification matrix, multi-criteria sensitivity results, and limitations with next steps. Every numerical conclusion must state units, material condition, and assumptions.

## References

[1]: https://ocw.mit.edu/courses/3-080-economic-environmental-issues-in-materials-selection-fall-2005/bbc588d06a5dcaf0a3e156e2108a69ce_lec_ms1.pdf "MIT Materials Selection for Mechanical Design I"
[2]: https://ocw.mit.edu/courses/3-080-economic-environmental-issues-in-materials-selection-fall-2005/0a9684aa33bdabd205be6eb0635d6dcf_lec_ms2.pdf "MIT Materials Selection for Mechanical Design II"
[3]: https://ntrs.nasa.gov/api/citations/20030059016/downloads/20030059016.pdf "NASA Composite Durability and Damage Tolerance Technical Memorandum"
[4]: https://store.astm.org/e0399-22.html "ASTM E399-22 Fracture Toughness Test Method"
[5]: https://store.astm.org/e0466-21.html "ASTM E466-21 Axial Fatigue Test Practice"
[6]: https://ocw.mit.edu/courses/2-994-madm-with-applications-in-material-selection-and-optimal-design-january-iap-2007/ "MIT 2.994 Material Selection and Optimal Design"
