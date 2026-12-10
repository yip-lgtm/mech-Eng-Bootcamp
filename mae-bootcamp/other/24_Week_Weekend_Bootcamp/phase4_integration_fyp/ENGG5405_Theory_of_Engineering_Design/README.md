# ENGG5405 Theory of Engineering Design

**Phase 4 · Integration / FYP · Priority: ★★★**

本頁是課程導覽與混合系統設計工作台，不是逐週講義。它把需求、功能、概念生成、評選、驗證和設計理由串成可在 Phase 4 專題中使用的路徑。香港中文大學 MAE 官方課程資料將 ENGG5405 列為 *Theory of Engineering Design*；課程介紹涵蓋設計程序、創新與 TRIZ、公理化設計及自然啟發設計。[1] [2]

## 課程要能做成甚麼

完成本導覽後，應能把使用者需要轉成可驗證需求；把黑箱功能拆成子功能並形成不同原理的概念；以明示準則比較候選方案；說明為何選擇特定方案；用分析或原型處理最大的不確定性；把結果和修改理由留給下一位工程師。

## 五個專家共用的心智模型

1. **需求描述可驗收的結果，不預先指定方案。** 需求至少要有對象、條件和可量測的界線。例：夾爪在乾燥、平整的 0.30 kg 測試物上，閉合後須承受 5.0 N 切向負載而不滑脫。安全係數若取 2，設計驗證負載為 10.0 N；這是本頁教學案例的假設，不是 ENGG5405 官方規格。NASA 要求需求可量測、可驗證，並記錄其理由。[3]
2. **功能、行為、結構要分開描述。** 功能是「抓持物件」；行為是接觸後產生法向力並抵抗滑動；結構可以是柔性氣囊、連桿手指或吸盤。Gero 的 FBS 表示法把功能、預期行為、結構及其評估區分開，讓設計者看見方案如何實現需求。[4]
3. **先擴展方案，再以證據收斂。** 形態學表可逐個子功能組合不同原理；Pugh controlled convergence 以共同準則相對基準方案比較，並反覆改善、合併概念。它是非數值、迭代方法，不應被偽裝成精確機率或客觀排名。[5]
4. **設計耦合要及早暴露。** 公理化設計的獨立性公理要求功能需求盡量獨立；線性化關係可寫成 \(\{FR\}=[A]\{DP\}\)。對角矩陣通常代表解耦，非對角耦合提示一個設計參數會改變多個功能結果。Nam Pyo Suh 的《Axiomatic Design: Advances and Applications》由 Oxford University Press 於 2001 年出版。[6]
5. **選擇是帶不確定性的承諾，不是終點。** 設計要隨證據迭代；原型應回答具體問題，例如「10 N 下夾爪滑移是否低於 2 mm？」NASA 的系統設計流程也把需求、方案、分析、權衡與驗證視為反覆活動。[3]

## 三個根本分歧：甚麼情況用甚麼方法

### 結構化方法與專家直覺

Pahl 與 Beitz 的系統化設計及 TRIZ 可以幫團隊外顯假設、確保方案不只來自第一個念頭；熟練工程師仍會靠經驗快速辨認模式。兩者不必互斥：先用經驗提出假設，再用可追溯的需求、測試與反例檢驗。Altshuller 的 TRIZ 由專利分析發展；Russo 與 Spreafico 記述其早期來源並指出發明原理具有抽象性，使用時仍要由設計者轉化成實際方案。[7]

### 早期納入製造限制與保留設計空間

製造、材料、成本和維修限制若完全缺席，概念可能不可行；若太早把現有零件當唯一解，則會把「需求」誤寫成「做法」。先分清硬性約束和可交易目標，再保留至少兩種不同物理原理直到高風險假設有證據支持。

### 個人創造力與團隊流程

個人洞見可以開啟新方向；跨職能團隊能補上操作、安全、製造及維護知識。Pugh 方法要求準則由團隊同意，並記錄概念合併與迭代；若評選有分歧，應回到需求定義或概念差異，而不是以票數掩蓋假設。[5]

## 五張本課設計圖

### 從需要到驗證的迭代循環

```mermaid
flowchart LR
    N[Need 需要] --> R[Measurable requirements 可量測需求]
    R --> F[Function structure 功能結構]
    F --> C[Concepts 概念發散]
    C --> E[Trade study 概念權衡]
    E --> P[Prototype or analysis 原型或分析]
    P --> V{Pass requirements? 符合需求？}
    V -- Yes --> D[Record decision 記錄決策]
    V -- No --> R
    P -->|new evidence 新證據| C
```

### 需求—功能—行為—結構追溯

```mermaid
flowchart TD
    U[User need 使用者需要] --> FR[Functional requirement 功能需求]
    FR --> F[Function 功能: hold object 抓持]
    F --> B[Behaviour 行為: normal force 法向力]
    B --> S1[Structure A 柔性氣囊]
    B --> S2[Structure B 連桿手指]
    S1 --> T[Test: slip under 10 N 測試滑移]
    S2 --> T
    T -->|measured evidence 實測證據| FR
```

### 形態學組合表的概念空間

```mermaid
flowchart LR
    A[Contact 接觸] --> A1[Compliant pad 柔性墊]
    A --> A2[Parallel fingers 平行手指]
    B[Actuation 驅動] --> B1[Pneumatic 氣動]
    B --> B2[Servo electric 伺服電動]
    C[Sensing 感測] --> C1[Pressure 壓力]
    C --> C2[Motor current 馬達電流]
    A1 --> X[Combine one choice per function 每功能選一項]
    B2 --> X
    C1 --> X
```

### Pugh 收斂不是自動決策

```mermaid
flowchart TD
    G[Generate alternatives 產生替代方案] --> K[Agree criteria 同意準則]
    K --> M[Compare vs datum 與基準比較]
    M --> R[Review evidence 檢查證據]
    R -->|weak evidence 證據弱| T[Targeted test 針對性測試]
    T --> M
    R -->|concepts can improve 可改善| I[Combine or revise 合併或修正]
    I --> M
    R -->|defensible choice 可辯護選擇| L[Log rationale 記錄理由]
```

### FYP 設計評審的證據關卡

```mermaid
stateDiagram-v2
    [*] --> Need
    Need --> Requirements
    Requirements --> Concepts
    Concepts --> Selection
    Selection --> EvidenceTest
    EvidenceTest --> Selection: evidence changes ranking
    EvidenceTest --> DesignReview: all critical tests pass
    DesignReview --> Requirements: change request
    DesignReview --> Build: approved baseline
    Build --> [*]
```

## 十個由淺入深的檢核問題

1. 需求和概念各自回答甚麼問題？
2. 怎樣把「抓得穩」改寫成可驗證的要求？
3. 功能、行為、結構在軟夾爪例子中分別是甚麼？
4. 形態學表如何避免把第一個概念誤當唯一解？
5. 一組好的夾爪評選準則如何同時涵蓋性能、風險和維護？
6. Pugh 的 `+ / S / −` 如何用來找出改良方向，而不是冒充量化效益？
7. 甚麼樣的設計矩陣會顯示兩個功能需求互相耦合？
8. 何時該凍結概念？你需要哪些通過門檻與未解風險？
9. 原型、模擬和分析各自能降低哪一種不確定性？
10. 你在混合系統專題中見過甚麼流程失誤？用需求、介面測試或設計理由記錄，怎樣預防重演？

## 五個深度閱讀入口

### 1. 需求是可以驗證的工程承諾

**EN.** A requirement needs an observable acceptance test. “As accurately as possible” has no pass/fail boundary. “The gripper shall hold a 0.30 kg test object against a 10.0 N tangential load for 10 s with slip below 2 mm” defines a measurable test. The numerical values here form an exercise, not a course or product specification. NASA recommends measurable, verifiable requirements and rationale records.[3]

**繁中。** 需求必須能對應觀察得到的驗收測試。「盡可能穩」沒有通過界線；「夾爪須在 10.0 N 切向負載維持 10 s，且滑移小於 2 mm」則可直接測試。這些數值只屬練習設定，不是課程或產品規格。NASA 建議需求可量測、可驗證，並記錄理由。[3]

### 2. 功能、行為和結構各自承擔不同描述

**EN.** “Hold an object” states the function. Contact pressure and resistance to slip describe behaviour. A pneumatic membrane or a linkage is structure. The distinction lets the team preserve the required function while changing the mechanism. Gero’s FBS work describes design as transformations among function, behaviour and structure, including evaluation.[4]

**繁中。** 「抓持物件」是功能；接觸壓力和抗滑能力屬行為；氣動薄膜或連桿則是結構。分清三者，才能在保留功能的前提下更換機構。Gero 的 FBS 研究把設計描述為功能、行為、結構及評估之間的轉換。[4]

### 3. 發散要產生有差異的物理原理

**EN.** Three concepts that differ only in material are weak alternatives if all use the same contact and actuation principle. A useful set might compare a compliant pneumatic cup, a parallel-jaw linkage and vacuum suction. TRIZ can prompt a search for contradiction-resolving directions, but an abstract principle is not itself a design; it must become a buildable mechanism and test.[7]

**繁中。** 若三個概念都用同一接觸方式與驅動原理，只改材料，便不是有力的替代方案。可以比較柔性氣動吸盤、平行夾爪連桿和真空吸附。TRIZ 可提示如何處理技術矛盾，但抽象原理本身不是設計，仍須轉成可製作的機構和測試。[7]

### 4. 評選矩陣服務討論，不代替判斷

**EN.** In Pugh controlled convergence, a team compares concepts against a datum using agreed criteria and records better, same or worse judgments. The team can combine strengths and repeat with a revised datum. Cambridge IfM explicitly describes the method as non-numeric and iterative; a net plus-minus count is a discussion aid, not a probability or proof of optimality.[5]

**繁中。** Pugh controlled convergence 讓團隊以共識準則對照基準方案，記錄較好、相同或較差，並可合併優點後再比較。劍橋 IfM 明確把它描述為非數值、迭代方法；正負號總數只是討論工具，不是機率，也不能證明最優。[5]

### 5. 用耦合檢查功能需求是否互相干擾

**EN.** A simplified linear model writes \(\{FR\}=[A]\{DP\}\), where FR denotes functional requirements and DP design parameters. If \(A=\begin{bmatrix}2&0\\0&3\end{bmatrix}\), changing either parameter affects only its paired requirement. If \(A=\begin{bmatrix}2&1\\1&3\end{bmatrix}\), both parameters affect both requirements. The coefficients are illustrative, dimensionless exercise values; a real design must define units and derive the relationships from analysis or test. Suh’s 2001 book develops axiomatic design as a design framework.[6]

**繁中。** 簡化線性模型寫成 \(\{FR\}=[A]\{DP\}\)，FR 是功能需求，DP 是設計參數。若 \(A=\begin{bmatrix}2&0\\0&3\end{bmatrix}\)，每個參數只影響配對需求；若 \(A=\begin{bmatrix}2&1\\1&3\end{bmatrix}\)，兩個參數都會影響兩項需求。係數是無單位的示範值；實際設計須定義單位，並以分析或測試建立關係。Suh 的 2001 年著作系統闡述公理化設計。[6]

## 混合系統實作：比較三種夾爪概念

### 情境和假設

假設 FYP 混合系統需要抓取質量 0.30 kg 的物件，摩擦係數暫取 \(\mu=0.50\)，重力加速度取 \(g=9.81\ \mathrm{m/s^2}\)。簡化對稱夾持下，兩側法向力各為 \(N\)，總摩擦力為 \(2\mu N\)。若靜態安全係數取 2，則

\[
N_{\min}=\frac{2mg}{2\mu}=\frac{2(0.30\ \mathrm{kg})(9.81\ \mathrm{m/s^2})}{2(0.50)}=5.886\ \mathrm{N}.
\]

每側至少約 5.89 N 法向力。此估算忽略接觸面變形、加速度、物件姿態和摩擦係數離散；實測須校核這些因素。NASA 的需求示例強調以明確界線代替「盡可能」等模糊措辭。[3]

候選方案為 A 柔性氣動手指、B 伺服平行夾爪、C 真空吸盤。先用 Pugh 相對方案 B 作基準。以下評分是練習假設，`+1` 表示較佳、`0` 相同、`−1` 較差，不能替代原型數據。

| 準則 | 權重 | A 氣動 | B 平行夾爪 | C 真空 |
|---|---:|---:|---:|---:|
| 可抓取不規則物 | 3 | +1 | 0 | −1 |
| 夾持力可控 | 3 | 0 | 0 | 0 |
| 電源失效時安全保持 | 2 | −1 | +1 | −1 |
| 製作與維修容易 | 2 | 0 | +1 | 0 |

初輪不加權 Pugh 淨值為 A = 0、B = 0、C = −2；加權和則 A = 1、B = 4、C = −5。這些結果依賴假設準則和序位評分。應把「電源失效保持」改成測試，並比較各方案的滑移、取放時間和失效模式，再決定是否凍結概念。Pugh 方法建議反覆比較、改善及反思準則品質。[5]

### 可執行 Python：計算需求力與概念排序

```python
from math import isclose

mass_kg = 0.30
mu = 0.50
gravity_m_s2 = 9.81
safety_factor = 2.0

# Two symmetric contacts: total friction capacity = 2 * mu * N
normal_force_per_contact_n = safety_factor * mass_kg * gravity_m_s2 / (2 * mu)
assert isclose(normal_force_per_contact_n, 5.886, rel_tol=1e-9)

# Pugh exercise: +1 better, 0 same, -1 worse than datum B.
weights = {"irregular_objects": 3, "force_control": 3,
           "power_loss_hold": 2, "serviceability": 2}
scores = {
    "A_pneumatic": {"irregular_objects": 1, "force_control": 0,
                    "power_loss_hold": -1, "serviceability": 0},
    "B_parallel_jaw": {"irregular_objects": 0, "force_control": 0,
                        "power_loss_hold": 1, "serviceability": 1},
    "C_vacuum": {"irregular_objects": -1, "force_control": 0,
                 "power_loss_hold": -1, "serviceability": 0},
}
weighted = {
    concept: sum(weights[k] * ratings[k] for k in weights)
    for concept, ratings in scores.items()
}
print(f"Minimum normal force per contact: {normal_force_per_contact_n:.3f} N")
print("Illustrative weighted Pugh scores:", weighted)
```

預期輸出：`Minimum normal force per contact: 5.886 N`，加權分數為 `A_pneumatic: 1`、`B_parallel_jaw: 4`、`C_vacuum: -5`。評分僅是啟動團隊討論的示範；不能把序位權重解讀為測得性能。

## 專題交付物與完成檢查

將這個導覽轉成一頁可評審的設計紀錄：需求表含量值、條件、驗收方法與理由；至少三個不同原理的概念草圖；形態學表或功能結構；具名基準方案與明確準則的概念比較；一項用來處理最高風險假設的分析或原型測試；測試結果、未解風險、決策理由和版本日期。接口或安全相關改動須列出受影響子系統，並安排整合測試。

- [ ] 能把主觀需要寫成可驗證需求。
- [ ] 能指出概念背後的功能、行為和結構。
- [ ] 能解釋評選準則及其證據來源。
- [ ] 已用計算、模擬或測試處理最大不確定性。
- [ ] 已記錄選擇、取捨和下一個驗證步驟。

## References

[1]: https://dev.cuhk-mae.hkrnd.com/mechanical-and-automation-engineering/ "CUHK Mechanical and Automation Engineering programme"
[2]: https://www4.mae.cuhk.edu.hk/wp-content/uploads/2020/07/MAEG_Course-List_20200706.pdf "CUHK MAEG course list for 2020-21"
[3]: https://ntrs.nasa.gov/api/citations/20150018081/downloads/20150018081.pdf "NASA Goddard Systems Engineering course material"
[4]: https://doi.org/10.1609/aimag.v11i4.854 "John S. Gero, Design prototypes: a knowledge representation schema for design, 1990"
[5]: https://www.ifm.eng.cam.ac.uk/research/dmg/tools-and-techniques/controlled-convergence/ "University of Cambridge IfM controlled convergence"
[6]: https://global.oup.com/academic/product/axiomatic-design-9780195134667 "Nam Pyo Suh, Axiomatic Design: Advances and Applications, 2001"
[7]: https://www.designsociety.org/download-publication/35181/fbs_ontology_to_extend_the_efficacy_of_40_triz_inventive_principles "Davide Russo and Christian Spreafico, FBS ontology to extend the efficacy of 40 TRIZ inventive principles, 2014"
