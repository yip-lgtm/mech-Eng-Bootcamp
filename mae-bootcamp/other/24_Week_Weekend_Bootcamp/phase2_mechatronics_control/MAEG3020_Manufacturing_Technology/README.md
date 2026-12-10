# MAEG3020 Manufacturing Technology

**Phase 2｜Priority: ★★★★｜Course guide / 課程指南**

本指南把製程物理、材料、尺寸與量測連成一條設計決策鏈：從功能需求出發，選擇材料與製程，再把可製造性、變異和檢驗方法寫進零件定義。CUHK 將 MAEG3020 列為製造技術基礎課，課題包括工程材料、金屬與塑膠成形、3D printing、machining、micro-manufacturing and fabrication，並包含工業參訪及 hands-on labs。[1]

This guide connects process physics, materials, dimensions, and measurement into one design-decision chain: begin with function, select material and process, then specify manufacturability, variation, and inspection. CUHK describes MAEG3020 as a fundamentals course covering engineering materials, metal and plastic forming, 3D printing, machining, micro-manufacturing and fabrication, with industrial visits and hands-on labs.[1]

## 學習成果與使用方式｜Outcomes and use

完成本指南後，你應能為機械零件比較切削、成形與增材製程；用材料、幾何、批量、尺寸公差和表面要求說明取捨；計算簡單切削參數、材料去除率、公差鏈與製程能力；以基準和幾何公差表達功能；並提出可重現的檢驗計畫。把每項判斷記錄在 3R 機械臂或軟夾爪的 CAD、圖面、加工單和測量紀錄中。

By the end, you should be able to compare subtractive, formative, and additive processes; explain trade-offs using material, geometry, volume, tolerance, and surface needs; calculate basic cutting parameters, material-removal rate, tolerance stack, and capability; define functional datums and geometric controls; and propose a repeatable inspection plan. Record decisions in the CAD, drawing, traveler, and measurement log for the 3R arm or soft gripper.

## 5MM｜五個核心心智模型

### 1. 製程是材料—結構—性質的轉換

**EN.** A process does more than shape an outline. It changes microstructure, residual stress, surface condition, and therefore performance. A machined 6061-T6 plate retains a wrought product's starting properties only where machining has not altered the surface substantially; a welded or heat-treated part needs a different property assumption. Model the chain as process → structure → properties → function. Materials science connects processing, structure, and properties (Callister & Rethwisch, 2018).[2]

**中文。** 製程不只是把外形切出來；它會改變微結構、殘留應力與表面狀態，進而改變性能。加工 6061-T6 板件時，切削區以外仍可依原材料狀態估算；若零件經焊接或熱處理，就要重新判斷局部性質。用「製程→結構→性質→功能」追蹤假設。材料科學以加工、結構與性質的關係為核心（Callister 與 Rethwisch，2018）。[2]

### 2. 製程選擇受幾何、材料、批量與品質共同限制

**EN.** There is no universally best process. A one-off aluminium robot bracket with pockets may suit CNC milling; a thin-walled polymer housing at high volume may suit injection moulding; a one-off lattice duct may justify metal AM. The decision is a constrained comparison, not a ranking of technologies. ISO/ASTM 52900:2021 defines AM as building 3D geometry through successive addition of material; ISO confirmed this edition remains current in 2025.[3]

**中文。** 沒有一種製程對所有零件都最好。單件、帶口袋槽的鋁合金機械臂支架可用 CNC 銑削；大量薄壁聚合物外殼可考慮射出成形；少量複雜晶格導管才可能值得用金屬增材製造。製程選擇是多限制條件比較，不是技術排名。ISO/ASTM 52900:2021 將增材製造界定為逐次加料建立三維幾何；ISO 在 2025 年確認該版本仍有效。[3]

### 3. 公差描述功能邊界，也承載製造成本

**EN.** A tolerance should follow the function, not the number of decimal places available in CAD. For a bearing seat, fit and alignment may require close control; for a cable-cover edge, a loose profile may be adequate. If independent dimensions accumulate, the worst-case stack is the sum of absolute tolerances. A tighter limit can require a slower process, additional finishing, or more inspection; quantify the actual supplier/process effect rather than assume a universal cost multiplier.

**中文。** 公差應由功能決定，不應由 CAD 可輸入幾位小數決定。軸承座可能需要控制配合與同軸度；線材護蓋邊緣則可能只需較寬鬆的輪廓要求。若尺寸彼此獨立，最壞情況公差鏈為各公差絕對值相加。收緊公差可能要降低加工速度、增加精加工或檢驗；成本影響應以實際製程與供應商資料估算，不要假定通用倍率。

### 4. 製程能力是穩定製程對規格的比較

**EN.** For a stable, approximately normal process, NIST defines population indices as \(C_p=(USL-LSL)/(6\sigma)\) and \(C_{pk}=\min[(USL-\mu)/(3\sigma),(\mu-LSL)/(3\sigma)]\). \(C_p\) measures spread relative to the tolerance width; \(C_{pk}\) also penalizes a process mean shifted toward a limit. Capability indices do not prove stability, and NIST notes the assumptions and sample-size limits.[4]

**中文。** 對穩定且近似常態的製程，NIST 定義母體指數：\(C_p=(USL-LSL)/(6\sigma)\)，以及 \(C_{pk}=\min[(USL-\mu)/(3\sigma),(\mu-LSL)/(3\sigma)]\)。\(C_p\) 比較製程散布與公差帶寬；\(C_{pk}\) 也會懲罰平均值偏向規格界限的情況。能力指數本身不能證明製程穩定，使用時須檢查其假設與樣本量限制。[4]

**數值例｜Numerical example.** 軸承孔規格為 20.00 ± 0.05 mm，故 LSL=19.95 mm、USL=20.05 mm；若穩定製程 \(\mu=20.01\) mm、\(\sigma=0.010\) mm，則 \(C_p=0.10/(6×0.010)=1.667\)，而 \(C_{pk}=\min(0.04/0.03,0.06/0.03)=1.333\)。偏心使實際能力低於潛在散布能力。這個例值是教學計算，不代表通用驗收門檻。

### 5. 量測是設計閉環的一部分

**EN.** A feature is useful only when its function can be verified with an appropriate measurement method. Choose the instrument, datum setup, sampling plan, and uncertainty before releasing a drawing. A caliper cannot reliably establish every datum relationship or small positional error. NIST's AM test artifact links measured geometric errors to process and machine capability, illustrating why test design and process improvement belong together (Moylan et al., 2014).[5]

**中文。** 零件特徵必須能用合適方法驗證，才有工程意義。出圖前先選定量具、基準架設、抽樣計畫與量測不確定度。卡尺不能可靠判定所有基準關係或微小位置誤差。NIST 的增材製造測試件把幾何誤差連回製程及設備能力，說明測試設計與改善應一起考慮（Moylan 等，2014）。[5]

## 3DG｜三個值得辨析的分歧

### 分歧一：增材製造還是傳統製程作為預設？

增材製造的支持論點是幾何自由度、整合零件與按需生產；傳統切削或成形的支持論點是成熟材料路徑、可預測表面與大量生產經濟性。兩方都不能只憑「複雜形狀」或「單價便宜」下結論。先計算整件成本：材料利用率、支撐與後處理、檢驗、設備利用率及批量。ISO/ASTM 的術語標準描述技術範圍，不替特定零件作經濟性判斷。[3]

The AM case emphasizes geometric freedom, part consolidation, and on-demand production. The conventional-process case emphasizes established material routes, predictable surfaces, and volume economics. Neither “complex geometry” nor “low unit price” settles the choice. Compare total part cost, including material use, supports and post-processing, inspection, machine utilization, and lot size. ISO/ASTM defines AM terminology, not the best process for a particular part.[3]

### 分歧二：先學製程物理，還是先學統計製程控制？

先教製程物理，能解釋刀具磨耗、熱變形與成形流動；先教統計，則能讓學員及早看見變異、漂移與抽樣誤判。較有力的課程安排是交錯教學：每學一種製程，就先辨識主要變異源，再用控制圖與能力指標分析穩定資料。NIST 將能力比較建立在受控製程之上，支持先檢查穩定性再談能力。[4]

Teaching process physics first explains tool wear, thermal distortion, and material flow. Teaching statistics first makes variation, drift, and sampling error visible early. A stronger sequence alternates them: after each process, identify its main variation sources, then analyze stable data with control charts and capability indices. NIST frames capability relative to an in-control process, so stability must be addressed before capability claims.[4]

### 分歧三：DFMA 應由設計團隊內化，還是交給供應商？

供應商掌握設備與現場加工條件，能指出刀具、夾具和報價的限制；設計團隊掌握系統功能與介面，必須對基準、公差和裝配順序負責。有效分工不是把製造知識外包，而是由設計端定義功能與可驗收要求，供應商回饋製程方案，雙方共同驗證樣件。ASME Y14.5 提供圖面及數位產品定義中 GD&T 的共同語言。[6]

Suppliers know their equipment and shop-floor constraints, including tooling, fixturing, and quotation drivers. Designers know system function and interfaces, and must own datums, tolerances, and assembly sequence. The useful division is not to outsource manufacturing knowledge: designers define function and acceptance requirements, suppliers propose a process route, and both validate a sample. ASME Y14.5 supplies a shared GD&T language for drawings and digital product definitions.[6]

## 10Q｜深度問題

1. 若支架材料由 6061-T6 改為 3D 列印鋁合金，哪些性質與驗收項目不能直接沿用？
2. 為什麼同一尺寸的 CNC 銑削平面與射出成形塑膠面，不能只用相同公差數字比較？
3. 何時以最壞情況法計算公差鏈，何時以統計法合理？各自需要什麼假設？
4. 若 \(C_p=1.67\) 而 \(C_{pk}=1.33\)，製程散布和中心偏移分別告訴你什麼？
5. 鑽孔、銑槽與車削在切削速度、刀具接觸和排屑方面有何差別？
6. 為什麼增材製程的支撐、方向、熱處理和表面加工會改變零件成本與性能？
7. 薄板折彎後角度回彈，材料屈服強度、彈性模數、厚度及內半徑如何影響補償？
8. 如何為機械臂底板建立可重複的 3-2-1 定位與基準檢驗？
9. 軟夾爪模具的分模線、澆口、排氣與固化方式如何影響成品尺寸和壁厚？
10. 一個螺絲固定的機器人支架若要改成免工具裝配，你會如何比較零件數、裝配時間、可靠性與維修性？

1. If a bracket changes from 6061-T6 to additively manufactured aluminium, which properties and acceptance tests cannot be carried over unchanged?
2. Why should a CNC-milled face and an injection-moulded polymer face not be compared using only the same tolerance number?
3. When is worst-case tolerance stacking appropriate, and when is statistical stacking defensible? What assumptions differ?
4. If \(C_p=1.67\) but \(C_{pk}=1.33\), what do spread and centering tell you separately?
5. How do cutting speed, tool engagement, and chip evacuation differ in drilling, milling, and turning?
6. Why can supports, orientation, heat treatment, and finishing change AM cost and performance?
7. After sheet-metal bending, how do yield strength, elastic modulus, thickness, and inside radius affect springback compensation?
8. How would you define a repeatable 3-2-1 setup and datum inspection for a robot base plate?
9. How do parting line, gate, venting, and cure route in a soft-gripper mould affect dimensions and wall thickness?
10. How would you compare part count, assembly time, reliability, and serviceability when replacing a screw-fastened robot bracket with a tool-free joint?

## 5DD｜五個深度解析

### DD1｜製程選擇與性能鏈

**English.** Start with function and failure mode. A 3R arm link may need bending stiffness, low mass, bearing-seat alignment, and fatigue resistance. Convert those into measurable responses: deflection under a stated load, mass, bore position, and surface condition. Then screen process routes. CNC machining starts from wrought stock and removes material, so it suits accurate interfaces but may waste material around deep pockets. AM forms geometry through successive material addition under ISO/ASTM 52900:2021; it may consolidate features, but the build direction and post-process route become design variables.[3] The process decision is complete only after test method and acceptance limits are stated.

**中文。** 從功能與失效模式開始。3R 機械臂連桿可能要求抗彎剛度、低質量、軸承座對位與疲勞耐久。把要求轉成可測量的輸出，例如指定載荷下的撓度、質量、孔位及表面狀態，再篩選製程。CNC 從鍛軋材料去除材料，適合精密介面，但深口袋可能造成材料浪費。AM 依 ISO/ASTM 52900:2021 逐次加料成形，可能整合多個特徵，但建造方向與後處理也變成設計變數。[3] 必須同時寫明測試方法與驗收界限，製程決策才算完成。

### DD2｜公差、基準與量測

**English.** A dimension controls size; a datum reference establishes how a part is oriented and located for manufacture or inspection. For a base plate, choose the mounting face as primary datum A, a machined side as B, and a perpendicular end as C when those surfaces reproduce the assembly contacts. A 3-2-1 fixture constrains six rigid-body degrees of freedom with three, two, and one contacts. The drawing should control functional hole patterns relative to that frame, not scatter unrelated coordinate dimensions. ASME Y14.5-2018 (R2024) defines the GD&T design language and is the edition ASME lists as reaffirmed in 2024.[6]

**中文。** 尺寸控制大小；基準參考則定義零件在加工或檢驗時如何定位與定向。底板可把安裝面設為主基準 A，把加工側面設為 B，並以垂直端面作 C，前提是這些面重現實際裝配接觸。3-2-1 夾具以三、二、一個接觸限制剛體六個自由度。圖面應相對此基準系控制功能孔群，而非散布互不相關的座標尺寸。ASME 列出的 Y14.5-2018 (R2024) 是 GD&T 設計語言，並於 2024 年重新確認有效。[6]

### DD3｜能力指數不等於品質保證

**English.** Capability summarizes a stable process against specification limits; it does not replace process control or product inspection. NIST states that the common \(C_p\), \(C_{pk}\), and \(C_{pm}\) definitions assume normally distributed data, and notes that estimates generally need about 50 independent observations to be considered large enough.[4] A small robot-batch sample may be inadequate for a confident index. First plot the data over time, investigate special causes, check measurement repeatability, and report the sample and assumptions with the estimate. A high index cannot rescue an unstable process or a biased gauge.

**中文。** 製程能力是穩定製程相對規格界限的摘要，不能取代製程管制或產品檢驗。NIST 指出常用 \(C_p\)、\(C_{pk}\)、\(C_{pm}\) 定義假設資料為常態，並提到通常約需 50 個獨立觀測值才算足夠樣本。[4] 小批量機器人零件可能不足以支持有把握的能力估計。先按時間繪圖、調查特殊原因、檢查量測重複性，再連同樣本與假設報告指數。高指數無法補救不穩定製程或有偏差的量具。

### DD4｜金屬切削與 Taylor 刀具壽命關係

**English.** Cutting speed is the relative surface speed between tool and workpiece. For turning, \(V=\pi DN/1000\) when diameter \(D\) is in mm, spindle speed \(N\) in rev/min, and speed \(V\) in m/min. Taylor's tool-life relation is commonly written \(VT^n=C\), where \(T\) is tool life and constants depend on tool/work material and cutting conditions. Taylor's 1907 address “On the Art of Cutting Metals” is a historical source for systematic cutting-speed and tool-life study.[7] The relation is empirical: do not transfer its constants across materials or tooling without evidence.

**中文。** 切削速度是刀具與工件接觸處的相對表面速度。車削時，直徑 \(D\) 用 mm、主軸轉速 \(N\) 用 rev/min，則 \(V=\pi DN/1000\)，單位為 m/min。Taylor 刀具壽命關係常寫為 \(VT^n=C\)，其中 \(T\) 為刀具壽命，常數取決於刀具、工件材料和切削條件。Taylor 於 1907 年發表的演講〈On the Art of Cutting Metals〉是系統研究切削速度與刀具壽命的歷史來源。[7] 此關係是經驗式，沒有資料支持時不可把常數跨材料或刀具照搬。

### DD5｜DFMA 與裝配功能

**English.** A part-count reduction is not automatically an improvement. An integrated printed bracket may remove fasteners but become harder to inspect or replace after damage. A snap-fit may speed assembly but need controlled deflection and fatigue life. Evaluate handling, insertion, access, orientation, joining, service, and failure consequences against the real product. Boothroyd, Dewhurst, and Knight's *Product Design for Manufacture and Assembly* (2011) presents systematic DFA/DFM methods; use a documented comparison rather than treating “fewer parts” as the only metric.[8]

**中文。** 零件數減少不必然代表設計更好。整合式列印支架可能省掉螺絲，卻使檢查困難或損壞後無法單獨更換。卡扣可加快裝配，但要控制變形與疲勞壽命。應依實際產品比較取放、插入、工具可達性、方向判別、接合、維修及失效後果。Boothroyd、Dewhurst 與 Knight 的《Product Design for Manufacture and Assembly》（2011）整理了系統化 DFA/DFM 方法；用可追溯的比較取代只看「零件更少」的判斷。[8]

## 10SL｜十個解題與可執行 Python 練習

以下每段程式均可獨立用 Python 3 執行，標準函式庫以外不需安裝套件。答案與方法一併列出；範例數值為教學假設，實際製程參數應依設備、材料和刀具資料表確認。

Each code block runs independently with Python 3 and the standard library only. Answers are included. Example values are teaching assumptions; confirm real process parameters against the machine, material, and tool data.

### SL1｜車削切削速度與轉速

**問題｜Problem.** 工件直徑 20 mm，指定切削速度 120 m/min，求轉速。使用 \(N=1000V/(\pi D)\)。

```python
import math
D_mm = 20.0
V_m_min = 120.0
N_rpm = 1000 * V_m_min / (math.pi * D_mm)
print(f"{N_rpm:.1f} rev/min")
assert round(N_rpm) == 1910
```

**答案｜Answer.** 約 1909 rev/min。實際選擇機台可用轉速時須依機床級距與夾持安全調整。

### SL2｜銑削材料去除率

**問題｜Problem.** 端銑寬 12 mm、切深 2 mm、進給 300 mm/min。求理論材料去除率 \(Q=wdv_f\)。

```python
width_mm, depth_mm, feed_mm_min = 12.0, 2.0, 300.0
Q_mm3_min = width_mm * depth_mm * feed_mm_min
print(f"{Q_mm3_min:.0f} mm^3/min")
assert Q_mm3_min == 7200
```

**答案｜Answer.** \(Q=7200\) mm³/min。這是幾何進給率估算，未計刀具進出與非切削時間。

### SL3｜最壞情況尺寸鏈

**問題｜Problem.** 兩段串接尺寸各為 40.00 ±0.10 mm 與 25.00 ±0.05 mm。求總尺寸及最壞公差。

```python
nominal = 40.00 + 25.00
worst_tolerance = 0.10 + 0.05
print(f"{nominal:.2f} +/- {worst_tolerance:.2f} mm")
assert abs(nominal - 65.0) < 1e-12 and abs(worst_tolerance - 0.15) < 1e-12
```

**答案｜Answer.** 65.00 ±0.15 mm。此法保證各尺寸同時落在界限時仍滿足範圍，通常較保守。

### SL4｜統計公差鏈示例

**問題｜Problem.** 延續 SL3，假設兩尺寸獨立且隨機變異可用標準差估計，每段標準差分別為 0.10/3 與 0.05/3 mm。求 RSS 合成標準差與 ±3σ 範圍。

```python
import math
sigmas = [0.10 / 3, 0.05 / 3]
sigma_total = math.sqrt(sum(s * s for s in sigmas))
print(f"sigma={sigma_total:.5f} mm; +/-3sigma={3*sigma_total:.5f} mm")
assert abs(3 * sigma_total - math.sqrt(0.10**2 + 0.05**2)) < 1e-12
```

**答案｜Answer.** ±3σ 約 ±0.1118 mm。RSS 依獨立性與分布假設，不是最壞情況保證。

### SL5｜計算 \(C_p\) 與 \(C_{pk}\)

**問題｜Problem.** 規格 10.00 ±0.10 mm，製程平均 10.02 mm，標準差 0.02 mm。求兩指數。

```python
LSL, USL, mu, sigma = 9.90, 10.10, 10.02, 0.02
Cp = (USL - LSL) / (6 * sigma)
Cpk = min((USL - mu) / (3 * sigma), (mu - LSL) / (3 * sigma))
print(f"Cp={Cp:.3f}, Cpk={Cpk:.3f}")
assert abs(Cp - 1.667) < 0.001 and abs(Cpk - 1.333) < 0.001
```

**答案｜Answer.** \(C_p≈1.667\)、\(C_{pk}≈1.333\)。在確認穩定及假設適用後才解讀。

### SL6｜板金折彎內側弧長初估

**問題｜Problem.** 板厚 \(t=1.5\) mm，內半徑 \(R=3.0\) mm，折彎角 90°。中性軸係數取教學假設 \(K=0.33\)，計算彎曲餘量 \(BA=\theta(R+Kt)\)，\(\theta\) 用弧度。

```python
import math
t, R, K, angle_deg = 1.5, 3.0, 0.33, 90.0
theta = math.radians(angle_deg)
BA = theta * (R + K * t)
print(f"BA={BA:.3f} mm")
assert abs(BA - 5.490) < 0.002
```

**答案｜Answer.** 彎曲餘量約 5.490 mm。K 值受材料、工具與幾何影響，應以試折或供應商資料校正；此式不直接預測回彈角。

### SL7｜基本量測偏差

**問題｜Problem.** 校正標準為 10.000 mm，量具讀值為 10.012 mm。計算偏差與相對偏差百分比。

```python
reference, reading = 10.000, 10.012
bias = reading - reference
percent = 100 * bias / reference
print(f"bias={bias:+.3f} mm ({percent:+.3f}%)")
assert abs(bias - 0.012) < 1e-12
```

**答案｜Answer.** 偏差 +0.012 mm，即 +0.12%。單次讀數不能估計重複性或量測不確定度。

### SL8｜圓孔面積與列印方向資料

**問題｜Problem.** 一個 6 mm 直徑孔的名義截面積是多少？製造方向可能改變孔壁品質；此計算只給幾何基準。

```python
import math
diameter_mm = 6.0
area = math.pi * (diameter_mm / 2) ** 2
print(f"{area:.3f} mm^2")
assert abs(area - 28.274) < 0.001
```

**答案｜Answer.** 約 28.274 mm²。增材列印實孔需依方向、材料與後加工另行量測，不能把名義值當成實測值。

### SL9｜加工節拍與批量時間

**問題｜Problem.** 一件加工時間 7.5 min，裝夾與換件 1.5 min，每批 8 件；估算不含換刀及停機的總時間與平均節拍。

```python
parts, cut_min, handling_min = 8, 7.5, 1.5
cycle = cut_min + handling_min
total = parts * cycle
print(f"total={total:.1f} min; average={total/parts:.1f} min/part")
assert total == 72.0
```

**答案｜Answer.** 72 min，平均 9 min/件。此粗估未含首件設定、刀具更換、檢驗及設備停機。

### SL10｜檢驗抽樣的隨機索引

**問題｜Problem.** 對 30 件試製件，以固定亂數種子抽 5 個件號作示範抽樣，確保練習可重現。這不是正式抽樣標準。

```python
import random
random.seed(3020)
lot = list(range(1, 31))
sample = sorted(random.sample(lot, 5))
print("sample item IDs:", sample)
assert len(sample) == 5 and len(set(sample)) == 5
```

**答案｜Answer.** 程式會輸出一組可重現的五個件號。正式檢驗須依風險、批量、客戶要求及適用抽樣標準訂計畫。

## 5MR｜五張本課專屬 Mermaid 圖

### MR1｜設計需求到製程驗證

```mermaid
flowchart TD
    A[功能與失效模式] --> B[材料與性能需求]
    B --> C[候選製程路線]
    C --> D[幾何、公差與表面要求]
    D --> E[樣件與製程參數]
    E --> F[量測與驗收]
    F --> G{符合功能？}
    G -- 否 --> H[修改設計或製程]
    H --> C
    G -- 是 --> I[凍結圖面與檢驗計畫]
```

### MR2｜機器人底板的基準建立與檢驗

```mermaid
flowchart LR
    P[底板零件] --> A[主基準 A：安裝面]
    A --> B[次基準 B：加工側面]
    B --> C[第三基準 C：端面]
    C --> F[3-2-1 定位架設]
    F --> H[量測孔群位置與方向]
    H --> R{裝配功能合格？}
    R -- 否 --> I[查找加工或基準偏差]
    I --> P
    R -- 是 --> O[記錄結果與量測方法]
```

### MR3｜穩定性到能力評估

```mermaid
flowchart TD
    S[收集按時間排序的量測資料] --> C[控制圖檢查穩定性]
    C --> Q{製程受控？}
    Q -- 否 --> X[找特殊原因並改善]
    X --> S
    Q -- 是 --> D[核對分布與量測系統]
    D --> E[計算 Cp 與 Cpk]
    E --> L[連同樣本量、假設與規格報告]
```

### MR4｜製程路線篩選

```mermaid
flowchart TD
    N[零件需求與批量] --> G{幾何可由刀具接近？}
    G -- 是 --> M{材料與公差適合切削？}
    M -- 是 --> CNC[CNC 車削或銑削]
    M -- 否 --> F{可由模具成形且批量足夠？}
    G -- 否 --> F
    F -- 是 --> FORM[金屬或塑膠成形]
    F -- 否 --> AM{增材與後處理可滿足驗收？}
    AM -- 是 --> ADD[增材製造與後加工]
    AM -- 否 --> R[重新設計幾何或拆分零件]
```

### MR5｜軟夾爪模具的製造與回饋

```mermaid
sequenceDiagram
    participant D as 設計者
    participant M as 模具製作者
    participant P as 聚合物加工
    participant I as 檢驗與測試
    D->>M: CAD、分模線、尺寸與功能需求
    M->>D: 可加工性與排氣／澆口回饋
    D->>M: 核准模具方案
    M->>P: 交付模具與加工條件
    P->>I: 試製軟夾爪
    I->>I: 量壁厚、外形並測試夾持
    I-->>D: 尺寸、變形與抓取結果
    D->>M: 需要時更新幾何或模具
```

## Hybrid system 實作交付

為 3R 機械臂底板或連桿選一個零件，交付一頁製程決策紀錄：功能與失效模式、材料牌號與狀態、候選製程比較、批量與加工順序、關鍵尺寸及基準圖、檢驗工具與抽樣方法、首件數據及變更理由。若選軟夾爪，附上模具分模線、試製參數、壁厚量測點及抓取測試結果。不可只寫「選 CNC」或「選 3D 列印」；要用幾何、成本因素與驗收數據支撐決定。

For one 3R arm base plate or link, deliver a one-page process-decision record: function and failure mode, material grade and condition, candidate-route comparison, batch and operation sequence, critical dimensions and datum sketch, inspection tools and sampling, first-article data, and change rationale. For a soft gripper, include the mould parting line, trial settings, wall-thickness measurement points, and grip-test results. “Choose CNC” or “choose 3D printing” alone is not a supported decision; connect the route to geometry, cost drivers, and acceptance data.

## References

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK MAE course descriptions including MAEG3020"
[2]: https://www.wiley.com/en-us/Materials+Science+and+Engineering%3A+An+Introduction%2C+10th+Edition-p-9781119405498 "Callister and Rethwisch Materials Science and Engineering An Introduction"
[3]: https://www.iso.org/standard/74514.html "ISO ASTM 52900 2021 Additive manufacturing fundamentals and vocabulary"
[4]: https://www.itl.nist.gov/div898/handbook/pmc/section1/pmc16.htm "NIST Engineering Statistics Handbook process capability"
[5]: https://www.nist.gov/publications/additive-manufacturing-test-artifact "Moylan et al 2014 An Additive Manufacturing Test Artifact"
[6]: https://www.asme.org/codes-standards/find-codes-standards/y14-5-dimensioning-tolerancing "ASME Y14.5 Dimensioning and Tolerancing"
[7]: https://onlinebooks.library.upenn.edu/webbin/book/lookupname?key=Taylor%2C%20Frederick%20Winslow%2C%201856%2D1915 "Frederick Winslow Taylor On the Art of Cutting Metals 1907"
[8]: https://www.routledge.com/Product-Design-for-Manufacture-and-Assembly/Boothroyd-Dewhurst-Knight/p/book/9781420089271 "Boothroyd Dewhurst and Knight Product Design for Manufacture and Assembly"
