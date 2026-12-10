# 09 Project on Product Design and Management

> **文件用途 / Purpose.** 這是可由個人或小組執行的產品設計與管理自學專案指南，不是 CUHK 官方課程大綱，也不另行虛構課程代碼。以「可調式桌上型手機支架」為貫穿案例；使用者、負載、材料與成本數字均明確標作教學假設，學習者須以訪談、量測和報價取代假設。 / A self-study project guide for an individual or team, not an official CUHK syllabus; no course code is inferred. A configurable desktop phone stand is the running case. User, load, material, and cost figures are explicitly teaching assumptions and should be replaced with interview, measurement, and quotation data.

CUHK MAE 介紹涵蓋工程設計、創新、專案管理及智慧財產；其課程頁亦描述工程設計流程與工程專案。MIT 的產品設計開發課程以跨領域團隊構想、設計及製作實體原型為核心。[1] [2] 本指南將需求、概念、架構、設計製造、原型、專案經濟及管理串成可交付的設計循環。[3]

## 學習目標與 12 週路徑 / Outcomes and 12-week roadmap

完成本指南後，學生應能：把使用者證據轉成可測試的工程規格；提出並比較多個概念；以基本靜力學和成本模型檢查設計；計劃、製作及記錄原型測試；區分需求驗證與使用情境確認；維護風險、變更及決策紀錄；清楚報告設計取捨。 / By the end, students can translate user evidence into testable specifications, generate and compare concepts, check a design with basic statics and cost models, plan and document prototype tests, distinguish verification from validation, manage risks and changes, and communicate trade-offs.

| 週 / Week | 工作重點 / Focus | 可檢查交付物 / Evidence |
|---|---|---|
| 1 | 專案章程、利害關係人 / Charter and stakeholders | 一頁章程、角色表 / Charter and stakeholder map |
| 2 | 訪談與觀察 / Interviews and observation | 至少 5 次訪談紀錄、需求清單 / 5 interview records and need list |
| 3 | 規格與競品基準 / Specifications and benchmark | 帶單位的規格、競品比較 / Measurable specs and benchmark |
| 4 | 概念生成 / Concept generation | 3 個以上不同概念、草圖 / 3+ distinct concepts and sketches |
| 5 | 選擇與概念測試 / Selection and concept test | 加權矩陣、測試計畫 / Scoring matrix and test plan |
| 6 | 架構與初步計算 / Architecture and first calculations | 零件圖、負載路徑、計算表 / Part map, load path, calculations |
| 7 | 詳細設計與 DFM / Detail design and DFM | CAD/尺寸圖、製程與物料清單 / CAD/drawing, process and BOM |
| 8 | 原型 A 與風險檢查 / Prototype A and risk review | 可測原型、風險登錄表 / Testable prototype and risk register |
| 9 | 測試與迭代 / Test and iteration | 原始數據、問題單、修訂版 / Raw data, issue log, revision |
| 10 | 成本、環境及智慧財產 / Cost, environment, IP | 成本界線、生命週期假設、IP 檢索紀錄 / Cost boundary, life-cycle assumptions, IP search log |
| 11 | 驗證、確認與管理 / Verification, validation, management | 需求追蹤矩陣、變更紀錄 / Traceability and change log |
| 12 | 展示及反思 / Demo and reflection | 原型展示、技術報告、個人反思 / Demo, report, individual reflection |

**週節奏 / Weekly cadence:** 先更新任務負責人、估時及阻礙，再做設計或測試；每週結束保存版本、證據與下一週可驗收目標。日期依團隊起始日自行填入，不把空白追蹤表冒充成果。 / At each week's start, assign owners, estimates, and blockers. End with a saved revision, evidence, and an acceptance target for next week. Set calendar dates from the actual start date; do not treat an empty tracker as progress.

## 5MM：五個心智模型 / Five mental models

1. **需求是可追溯的假設鏈 / A need is a traceable hypothesis chain.** 使用者說「看得清楚」不是規格。先記錄情境與痛點，再定義可量測輸出。例如教學假設：支架承載 0.25 kg 手機，俯仰角可在 20°–70°調整；兩項都須由實際使用研究與試驗確認。規格追蹤可寫成「需求 → 設計特徵 → 測試」三欄。[3] / “Easy to see” is not a specification. Record context and pain, then define measurable output. Teaching assumptions: support a 0.25 kg phone and allow 20°–70° tilt; validate both with user evidence and tests. Trace each need to a design feature and a test.

2. **設計是多目標取捨 / Design is a multi-objective trade-off.** 低成本、穩定、輕巧、可調整不會同時自動最佳。以加權分數作初篩：若概念分數為 4、3、5，權重為 0.40、0.35、0.25，則總分為 \(S=0.40(4)+0.35(3)+0.25(5)=3.95\)。分數是團隊判斷，不是客觀真理；改權重做敏感度分析。[3] / Low cost, stability, portability, and adjustability do not optimize themselves. A weighted score is a screening aid: weights 0.40, 0.35, 0.25 and scores 4, 3, 5 give \(S=3.95\). Scores encode judgment; test whether the ranking changes when weights change.

3. **原型是為了降低特定不確定性 / A prototype should reduce a named uncertainty.** 泡棉模型適合人體尺度和姿勢；紙板鉸鏈可比較角度；金屬承力樣件適合驗證滑移與彎曲。不要把外觀模型當成承載證據。每個原型先寫問題、量測量、通過條件及停止條件。[2] [5] / A foam mock-up can answer fit and posture questions; a cardboard hinge can compare angles; a load-bearing metal specimen can test slip and bending. An appearance model is not load evidence. State the question, metric, pass threshold, and stop condition first.

4. **早期整合可減少下游返工 / Integrate constraints early.** 使用者需求、結構尺寸、製程、採購、維修與安全互相牽動。架構或介面改動會令多個零件和測試同步變更；在設計凍結前評估其影響範圍。Ulrich、Eppinger 與 Yang 的產品開發方法涵蓋需求、規格、概念、架構、DFM、原型和專案管理。[3] / User needs, geometry, process, sourcing, maintenance, and safety interact. An architecture or interface change can propagate into parts and tests; assess the change before design freeze. The product-development text by Ulrich, Eppinger, and Yang spans needs, specifications, concepts, architecture, DFM, prototyping, and project management.

5. **證據分清符合規格與適用情境 / Separate conformance from fitness for use.** 驗證（verification）問「產品是否符合規格？」確認（validation）問「產品是否滿足預期用途與使用者？」例如支架在 0.25 kg 靜載 60 秒不滑，是一項驗證；使用者在指定桌面上能否舒適調角、看清畫面，則是情境確認。NASA 手冊分列產品驗證及產品確認流程。[5] / Verification asks whether the product meets specified requirements. Validation asks whether it serves intended use and users. Holding a 0.25 kg static load for 60 seconds without slipping is a verification test; comfortably positioning it on the intended desk is a use-context validation. NASA treats product verification and validation as distinct processes.

## 3DG：三個有根據的設計分歧 / Three grounded design tensions

1. **需求主導 vs. 技術推動 / Need-led vs. technology-led.** Ulrich 等人的程序先識別使用者需求及規格，再生成概念；這適合有明確使用者與市場情境的產品。[3] 但 Pugh 的總體設計論述亦把設計核心連到製造、銷售和設計管理，提醒團隊技術與生產能力會塑造可行概念。[4] 判斷方法：同時列出需求證據與技術假設；若先有新機構或材料，找出其可驗證的使用價值，不以「新」代替需求。 / Ulrich et al. place needs and specifications before concept generation, useful when users and context are identifiable. Pugh's integrated design framework links the core design activity to manufacture, selling, and design management. Record both user evidence and technology assumptions; a novel mechanism must demonstrate user value.

2. **加權矩陣 vs. 支配關係與否決門檻 / Weighted score vs. dominance and gates.** 加權矩陣使偏好透明，卻可能讓極差的安全或穩定性被低價高分抵銷。先設硬性安全及尺寸門檻，再以矩陣比較達標概念；同時做權重敏感度測試。這是決策程序選擇，不是某種算法永遠最佳。 / A weighted matrix makes preferences visible but can let a poor safety score be offset by low cost. Apply safety and envelope gates first, then score feasible concepts and test weight sensitivity. No single ranking method is universally best.

3. **快速迭代 vs. 變更控制 / Rapid iteration vs. change control.** 低成本原型階段宜快速改動，避免把早期猜測凍結；介面穩定或開始採購、製作後，無紀錄的改動會破壞測試可重現性。採用階段式規則：探索期記錄版本與學習；驗證期以變更申請記錄理由、受影響需求、零件、測試與核准者。ISO 56002 原則強調以系統實驗學習並管理不確定性，並不規定一套唯一工具。[6] / Rapid changes suit cheap exploratory prototypes; after interfaces, purchasing, or fabrication stabilize, undocumented changes undermine repeatability. Log versions and learning during exploration; during verification, record affected needs, parts, tests, rationale, and approval. ISO 56002 promotes learning through experimentation and managing uncertainty without prescribing one tool.

## 10Q：由理解到判斷 / Ten questions

1. 為何「使用者想要更穩」不足以成為可驗收規格？ / Why is “users want more stability” not an acceptance-ready requirement?
2. 如何區分觀察到的行為、受訪者的意見和設計團隊的推論？ / How do you separate observed behaviour, stated opinion, and team inference?
3. 若承載質量加倍，支架底座的抗傾覆要求如何變化？ / How does the anti-tip requirement change if supported mass doubles?
4. 何時應以硬性門檻淘汰概念，而不是放入加權矩陣？ / When should a hard gate eliminate a concept rather than enter a weighted matrix?
5. 你的原型要消除哪一項最大不確定性？ / Which largest uncertainty is your prototype meant to reduce?
6. 如何用測量結果區分驗證與確認？ / How would measured evidence distinguish verification from validation?
7. 改用較便宜材料後，哪些規格、測試和風險須重新檢查？ / Which specifications, tests, and risks must be revisited after a material change?
8. 若兩個概念分數相近，哪些新證據最可能改變選擇？ / If two concepts score similarly, what evidence could change the decision?
9. 如何讓維修、拆解或回收需求在早期影響架構？ / How can service, disassembly, or recycling needs shape architecture early?
10. 當進度落後但安全測試失敗時，專案經理應如何調整範圍與里程碑？ / When behind schedule with a failed safety test, how should a project manager revise scope and milestones?

## 5DD：五個核心深讀 / Five deep dives

### 1. 從訪談到工程規格 / From interviews to engineering specifications

**English.** Begin with concrete episodes: where the phone is placed, what task is being done, what fails, and what workaround the person uses. Do not turn every preference into a requirement. Translate an evidenced need into a measurable attribute, a target or acceptable interval, and a method of verification. Keep a trace from the source note to the specification and test. Ulrich, Eppinger, and Yang organize product development around needs, specifications, concept work, and testing; the sequence is useful because it exposes unsupported assumptions before detailed design.[3]

**中文。** 訪談要問具體事件：手機放在哪裏、當時做甚麼、何處失效、使用者如何補救。不要把每個偏好都直接當規格。把有證據支持的需要轉成量測屬性、目標值或容許範圍，以及驗證方法。保留來源筆記至規格再至測試的追蹤關係。Ulrich、Eppinger 與 Yang 將需求、規格、概念及測試納入產品開發流程；這有助於在細節設計前暴露未證實假設。[3]

### 2. 概念生成與選擇 / Concept generation and selection

**English.** Generate alternatives before evaluating them. The stand might use a weighted base, a clamp, or a folding tripod; each changes stability, desk compatibility, portability, and manufacture. Use screening criteria to remove infeasible options, then compare the survivors with criteria linked to user needs. State weight definitions and evidence quality. If a small weight change reverses the winner, do not report a falsely precise result; identify the trade-off and run a discriminating test.[3] [4]

**中文。** 先產生多個概念再評估。支架可採重底座、桌夾或摺疊三腳架；它們對穩定性、桌面相容性、攜帶性與製造方式的影響不同。先以門檻剔除不可行方案，再用連結使用者需求的準則比較可行方案。說明權重定義及證據可信度。若微調權重便令勝出方案改變，應揭示取捨並設計能區分方案的測試，不要報出虛假的精確度。[3] [4]

### 3. 靜力、穩定性與安全餘度 / Statics, stability, and margin

**English.** For a simplified tipping check, compare the restoring moment from the base with the overturning moment from the phone: \(M_r=mg b\), \(M_o=Fh\), where \(b\) is the horizontal distance from the pivot to the base centre of mass and \(h\) is the force height. A 0.25 kg phone gives weight \(W=0.25(9.81)=2.45\,\mathrm N\). If its centre of mass is 0.08 m beyond the pivot, \(M_o=0.196\,\mathrm{N\,m}\). A 0.60 kg base with its centre 0.06 m inside the pivot gives \(M_r=0.353\,\mathrm{N\,m}\); the idealized ratio is 1.80. This is not a safety certification: friction, geometry, impacts, joint play, and surface slope require tests and suitable design criteria.

**中文。** 簡化抗傾覆檢查可比較底座恢復力矩與手機造成的傾覆力矩：\(M_r=mg b\)、\(M_o=Fh\)，其中 \(b\) 是支點到底座重心的水平距離，\(h\) 是力臂高度。0.25 kg 手機的重量為 \(W=0.25(9.81)=2.45\,\mathrm N\)。若手機重心超出支點 0.08 m，\(M_o=0.196\,\mathrm{N\,m}\)。0.60 kg 底座的重心在支點內側 0.06 m，則 \(M_r=0.353\,\mathrm{N\,m}\)，理想化比值為 1.80。這不是安全認證；摩擦、幾何、衝擊、關節間隙與桌面傾斜仍須透過測試及適用準則處理。

### 4. 原型、驗證及使用情境確認 / Prototypes, verification, and use validation

**English.** A prototype is an instrument, not merely a miniature final product. A fit mock-up can reveal reach and visibility; a load rig can reveal slip or deformation; a pilot user session can reveal awkward adjustment. Verification compares measured output with a stated requirement. Validation evaluates whether the device works for its intended users and operating context. NASA's systems engineering handbook treats product verification and validation as distinct processes, which supports planning them as separate evidence streams.[5]

**中文。** 原型是取得證據的工具，不只是縮小版成品。尺寸模型可檢查觸及與視線；負載治具可量測滑移或變形；小規模使用測試可發現調整不便。驗證是把量測結果與明確規格比較；確認則評估產品是否適合預定使用者和情境。NASA 系統工程手冊將產品驗證與確認分為不同流程，因此應分別規劃證據。[5]

### 5. 專案管理與價值實現 / Project management and value realization

**English.** A project plan is a forecast that must change when evidence changes. Track deliverables, owner, duration, dependencies, and acceptance evidence; use a risk log for uncertain events and a decision log for consequential choices. Do not equate “prototype completed” with “value created.” ISO/TC 279 describes innovation management as realizing financial or non-financial value through adoption and impact of new or changed solutions; it also identifies insight, experimentation, and adaptation among its principles.[6] For this student project, define a modest outcome such as reduced setup time or fewer observed slips, then measure it against a baseline.

**中文。** 專案計畫是預測，證據改變時就要更新。追蹤交付物、負責人、工期、相依關係及驗收證據；用風險表記錄不確定事件，用決策紀錄保存重大選擇。不可把「完成原型」等同「創造價值」。ISO/TC 279 將創新管理的價值描述為新方案或改良方案被採用並產生影響後形成的財務或非財務價值；其原則亦包括洞察、實驗及適應。[6] 學生專案可定義較有限的成果，例如縮短設置時間或減少觀察到的滑動，並與基準比較。

## 10SL：十個 worked examples 與可執行 Python / Worked examples and runnable Python

以下每段程式均可單獨用 Python 3 執行。數字是支架案例的教學數據，不代表認證門檻。 / Each block runs independently in Python 3. Values are teaching data, not certification thresholds.

### 1. 重力載荷 / Gravity load

\(F=mg\)。對 0.25 kg 手機，取 \(g=9.81\,\mathrm{m/s^2}\)，得 \(F=2.4525\,\mathrm N\)。 / A 0.25 kg phone weighs 2.4525 N.
```python
m, g = 0.25, 9.81
force = m * g
print(f"Weight = {force:.4f} N")
assert abs(force - 2.4525) < 1e-9
```

### 2. 傾覆力矩 / Overturning moment

\(M=Fd\)。2.4525 N 作用於 0.08 m 力臂時，\(M=0.1962\,\mathrm{N\,m}\)。 / A 0.08 m lever arm gives 0.1962 N·m.
```python
force, arm = 0.25 * 9.81, 0.08
moment = force * arm
print(f"Overturning moment = {moment:.4f} N m")
assert abs(moment - 0.1962) < 1e-9
```

### 3. 靜態力矩比 / Static moment ratio

取 0.60 kg 底座、恢復力臂 0.06 m，\(M_r/M_o=0.35316/0.1962=1.80\)。只作初步比較。 / For a 0.60 kg base with 0.06 m restoring arm, the ratio is 1.80; this is only a first check.
```python
base_mass, g, restoring_arm = 0.60, 9.81, 0.06
phone_mass, overturning_arm = 0.25, 0.08
restoring = base_mass * g * restoring_arm
overturning = phone_mass * g * overturning_arm
ratio = restoring / overturning
print(f"Restoring={restoring:.5f} N m; ratio={ratio:.2f}")
assert round(ratio, 2) == 1.80
```

### 4. 簡支懸臂近似應力 / Simplified cantilever stress

矩形截面懸臂近似 \(\sigma=6FL/(bt^2)\)。若 \(F=2.45\,N,L=0.12\,m,b=0.03\,m,t=0.004\,m\)，應力約 3.68 MPa。此估算忽略應力集中、材料方向與接頭。 / The rectangular cantilever estimate is about 3.68 MPa; it omits stress concentrations, material orientation, and joints.
```python
F, L, width, thickness = 2.45, 0.12, 0.03, 0.004
sigma_pa = 6 * F * L / (width * thickness**2)
sigma_mpa = sigma_pa / 1e6
print(f"Nominal bending stress = {sigma_mpa:.2f} MPa")
assert round(sigma_mpa, 2) == 3.68
```

### 5. 規格容許區間 / Specification tolerance interval

若目標角度 45°、容許 ±3°，量測 47°符合範圍 \([42°,48°]\)。 / A measured 47° falls within a 45° ±3° requirement.
```python
target, tolerance, measured = 45.0, 3.0, 47.0
lower, upper = target - tolerance, target + tolerance
passed = lower <= measured <= upper
print(f"Allowed [{lower:.1f}, {upper:.1f}] deg; pass={passed}")
assert passed
```

### 6. 加權概念評分 / Weighted concept score

權重穩定性 0.45、便攜 0.25、成本 0.30；方案分數 4、3、5，得 4.05/5。 / Stability, portability, and cost weights produce a score of 4.15/5.
```python
weights = {"stability": 0.45, "portability": 0.25, "cost": 0.30}
scores = {"stability": 4, "portability": 3, "cost": 5}
assert abs(sum(weights.values()) - 1.0) < 1e-12
total = sum(weights[k] * scores[k] for k in weights)
print(f"Weighted score = {total:.2f} / 5")
assert abs(total - 4.05) < 1e-12
```

### 7. 目標成本與貢獻額 / Target cost and contribution

假設售價 HK$180、變動成本 HK$72，單件貢獻額為 HK$108，貢獻率 60%。未計固定成本、稅項或通路費。 / Assumed HK$180 price and HK$72 variable cost give HK$108 contribution and 60% contribution margin, before fixed costs, tax, or channel fees.
```python
price_hkd, variable_cost_hkd = 180.0, 72.0
contribution = price_hkd - variable_cost_hkd
margin = contribution / price_hkd
print(f"Contribution=HK${contribution:.2f}; margin={margin:.0%}")
assert contribution == 108 and margin == 0.60
```

### 8. 任務關鍵路徑 / Task critical path

三項相依工作「需求 2 日 → 概念 3 日 → 測試 2 日」的最短串行工期為 7 日。 / A dependent 2-day, 3-day, and 2-day chain lasts 7 days.
```python
tasks = [("needs", 2), ("concept", 3), ("test", 2)]
project_days = sum(duration for _, duration in tasks)
print(f"Critical-path duration = {project_days} days")
assert project_days == 7
```

### 9. 失效模式優先排序 / Failure-mode priority ranking

教學風險分數取嚴重度、發生度、可探測度相乘：\(6×3×4=72\)。此排序值供小組排序討論，不是標準化安全判定。 / A teaching risk priority product of 6×3×4 is 72; use it to prompt review, not as a safety certification.
```python
severity, occurrence, detectability = 6, 3, 4
priority = severity * occurrence * detectability
print(f"Screening priority score = {priority}")
assert priority == 72
```

### 10. 測試樣本平均與極差 / Test mean and range

五次角度量測 44°, 45°, 46°, 45°, 44°，平均 44.8°、極差 2°。樣本小，不足以推斷量產能力。 / Five readings have a mean of 44.8° and range of 2°; five trials do not establish production capability.
```python
readings = [44, 45, 46, 45, 44]
mean = sum(readings) / len(readings)
spread = max(readings) - min(readings)
print(f"Mean={mean:.1f} deg; range={spread} deg")
assert abs(mean - 44.8) < 1e-12 and spread == 2
```

## 5MR：五張課程專屬 Mermaid 圖 / Five course-specific diagrams

### 圖 1：由使用者證據至規格 / From user evidence to specification
```mermaid
flowchart LR
    A[Interview and observation] --> B[Evidence notes]
    B --> C[User need]
    C --> D[Measurable attribute]
    D --> E[Target and tolerance]
    E --> F[Verification method]
    F --> G[Prototype data]
    G --> H{Need met in context?}
    H -->|No| C
    H -->|Yes| I[Validated requirement]
```

### 圖 2：支架概念比較流程 / Stand concept comparison
```mermaid
flowchart TD
    A[Generate concepts] --> B{Safety and envelope gates}
    B -->|Fail| C[Record reason and reject]
    B -->|Pass| D[Score user-linked criteria]
    D --> E[Change weights and test sensitivity]
    E --> F{Ranking robust?}
    F -->|No| G[Plan discriminating test]
    G --> H[Update evidence]
    H --> D
    F -->|Yes| I[Select concept with rationale]
```

### 圖 3：原型學習與設計迭代 / Prototype learning and iteration
```mermaid
stateDiagram-v2
    [*] --> QuestionDefined
    QuestionDefined --> PrototypePlanned
    PrototypePlanned --> Built
    Built --> Tested
    Tested --> EvidenceReviewed
    EvidenceReviewed --> RequirementUpdated: evidence changes need
    RequirementUpdated --> QuestionDefined
    EvidenceReviewed --> DesignRevised: defect or risk found
    DesignRevised --> PrototypePlanned
    EvidenceReviewed --> Accepted: criteria met
    Accepted --> [*]
```

### 圖 4：需求、零件與測試的追蹤關係 / Traceability between needs, parts, and tests
```mermaid
graph LR
    N1[Need: adjustable viewing angle] --> R1[Spec: 20 to 70 degrees]
    R1 --> P1[Hinge and locking feature]
    P1 --> T1[Angle range test]
    N2[Need: remain stable] --> R2[Spec: no tip under defined load]
    R2 --> P2[Base and contact pads]
    P2 --> T2[Static tip and slip test]
    T1 --> E[Evidence record]
    T2 --> E
    E --> D[Design review decision]
```

### 圖 5：專案治理與變更控制 / Project governance and change control
```mermaid
flowchart TD
    A[Weekly status and evidence] --> B{Risk, defect, or scope change?}
    B -->|No| C[Continue planned work]
    C --> A
    B -->|Yes| D[Log issue and affected requirements]
    D --> E[Assess cost, schedule, safety, and tests]
    E --> F{Authorized to change?}
    F -->|No| G[Keep baseline and document rationale]
    G --> A
    F -->|Yes| H[Approve revision and owner]
    H --> I[Update drawings, BOM, and test plan]
    I --> J[Re-test affected requirements]
    J --> A
```

## 可交付成果與評分建議 / Deliverables and suggested assessment

最終提交一份可追溯的設計檔案：專案章程；訪談與需求證據；規格和追蹤矩陣；至少三個概念及選擇理由；初步計算與 CAD/尺寸圖；物料與成本假設；原型測試方案、原始數據及修訂紀錄；風險和變更紀錄；展示與個人反思。把每項數值標為「量測」「來源」「估算」或「假設」。 / Submit a traceable design dossier: charter; interview and need evidence; specifications and traceability; at least three concepts and selection rationale; calculations and CAD/dimensioned drawing; BOM and cost assumptions; prototype plan, raw data, and revision log; risks and changes; demo and individual reflection. Label every value as measured, sourced, estimated, or assumed.

建議評分：需求與證據 20%；概念比較及取捨 20%；工程計算與可製造性 20%；原型、測試及迭代 20%；專案管理、文件與展示 20%。分數衡量可檢查的工作成果，不以外觀或簡報取代工程證據。 / Suggested weighting: needs and evidence 20%; concepts and trade-offs 20%; engineering calculations and manufacturability 20%; prototype, tests, and iteration 20%; project management, records, and presentation 20%. Assess inspectable work, not appearance or presentation in place of engineering evidence.

### 每週設計審查檢核 / Weekly design-review checklist

在每週檢討時，逐項回答「通過」「未通過」或「尚未測試」，並附上檔案、量測或觀察紀錄。未測項目須指定負責人及日期。 / For each review, mark each item pass, fail, or not tested and attach a drawing, measurement, or observation. Assign an owner and date to every untested item.

- 需求是否連回訪談或觀察證據？ / Is each need traceable to an interview or observation?
- 本週新增的數值是否標示為量測、來源、估算或假設？ / Is each new value labelled as measured, sourced, estimated, or assumed?
- 關鍵規格是否有量測方法和通過條件？ / Does each critical specification have a measurement method and pass criterion?
- 概念選擇是否保留未選方案及淘汰理由？ / Are rejected concepts and reasons retained?
- 計算是否寫明單位、邊界條件與簡化假設？ / Do calculations state units, boundary conditions, and simplifications?
- 原型是否針對一個明確問題，而非只供展示？ / Does the prototype answer a defined question rather than serve only as a display?
- 失敗測試是否連到缺陷、風險或設計修訂？ / Is a failed test linked to an issue, risk, or design change?
- 圖紙、物料清單與實物是否使用同一版本？ / Do drawings, BOM, and hardware use the same revision?
- 本週進度是否更新依賴工作、阻礙和剩餘工期？ / Are dependencies, blockers, and remaining durations updated?
- 下一個里程碑是否有可驗收的完成定義？ / Does the next milestone have an observable acceptance definition?

## 參考資料 / References

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK Mechanical and Automation Engineering programme and course descriptions"
[2]: https://ocw.mit.edu/courses/15-783j-product-design-and-development-spring-2006/ "MIT OpenCourseWare Product Design and Development"
[3]: https://mitmgmtfaculty.mit.edu/eppinger/books/ "Steven Eppinger MIT faculty page: Product Design and Development editions and chapter topics"
[4]: https://searchworks.stanford.edu/view/669498 "Stanford SearchWorks catalog record for Stuart Pugh, Total Design, 1991"
[5]: https://www.nasa.gov/wp-content/uploads/2018/09/nasa_systems_engineering_handbook_0.pdf "NASA Systems Engineering Handbook, SP-2016-6105 Rev. 2"
[6]: https://committee.iso.org/sites/tc279/home/projects/published/published-2.html "ISO/TC 279: ISO 56002 innovation management principles"
