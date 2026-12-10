# SEEM* Business / Innovation Electives

**Phase 4 — Integration / FYP | Priority: ★★**  
**用途 / Purpose:** 選修主題索引與專題商業化學習地圖；本頁不是獨立課程講義，也不指定未載明的課程代碼或週次。  
A topic index and learning map for applying business and innovation tools to an engineering project. This is not a standalone course handout and does not assign an undocumented course code or week.

## 本頁涵蓋甚麼 / Scope

SEEM* 在本 bootcamp 中標示與商業、創新及創業相關的選修主題群，並非此 repo 已確認的正式課程代碼。Phase 4 的重點是把技術原型連到具體使用者、可行的交付方式和可檢驗的價值主張。ABET 的工程學習成果明確包括設計時考慮經濟等因素、有效溝通和團隊合作；NSF I-Corps 則以客戶探索訓練科研團隊評估技術的商業潛力。[1] [2]

SEEM* denotes a topic cluster in this bootcamp, not a verified formal course code. In Phase 4, connect a technical prototype to identifiable users, a feasible delivery model and a testable value proposition. ABET includes economic factors in engineering design outcomes, alongside communication and teamwork; NSF I-Corps uses customer discovery to help research teams assess commercial potential.[1] [2]

## 學習路徑 / Learning path

依次完成「問題與使用者 → 經濟性 → 驗證與交付 → 影響敘事」。每一站都要留下可供 FYP 評審閱讀的證據，而非只寫一個創業點子。圖中的流程可回退：若試用者不願改變流程或成本模型不成立，先修正假設，再決定是否繼續投入。

Work through problem and user definition, economics, validation and delivery, then an impact narrative. Each stage should leave evidence that an FYP reviewer can inspect. The path is reversible: if users will not change their workflow or the economics fail, revise assumptions before committing further effort.

```mermaid
flowchart LR
  P[Problem / 問題] --> U[User & buyer / 使用者與買方]
  U --> V[Value hypothesis / 價值假設]
  V --> T[Test / 測試]
  T --> E[Evidence / 證據]
  E --> D[Delivery model / 交付模式]
  E -->|weak evidence| V
  D --> I[Impact case / 影響論證]
```

## 五個核心模型 / Five core mental models

1. **價值由使用情境決定 / Value depends on use.** 工程規格只有在改善使用者重視的結果時才構成價值。把「抓取力 20 N」連到「每班少幾次人工重新定位」，再檢查客戶是否願意為改善付費。OECD《Oslo Manual 2018》把產品創新界定為已推出市場、相對於企業既有產品有顯著差異或改善的商品或服務；單有新技術不等於已實現產品創新。[3]

2. **現金流時間與使用量會改變投資判斷 / Timing and utilization shape the investment case.** 對期初成本 `C₀`、第 `t` 年淨效益 `Bₜ` 和折現率 `r`，淨現值為 `NPV = −C₀ + Σ[Bₜ/(1+r)ᵗ]`。只有在期數、幣值基準及風險假設一致時才比較方案。下方練習使用明示的假設值，不代表市場報價。

3. **創新是可觀察的導入，不只是點子 / Innovation requires implementation.** 可把技術假設拆成使用者問題、購買決策、採用條件和交付能力，再逐項測試。OECD 對商業流程創新的定義亦要求新流程已投入使用。[3]

4. **優勢來自系統而非單一元件 / Advantage comes from the system.** 機構設計可能被複製；安裝流程、可靠服務、整合能力、資料或專利與營業秘密的組合，則可能形成較難替代的方案。WIPO 指出 IP 可支持競爭優勢、授權收入與融資，但策略要連到企業資產和風險。[4]

5. **執行力是有紀錄的學習循環 / Execution is a documented learning loop.** 設定假設、測試和成功門檻，記錄結果後決定停止、轉向或擴大。Eric Ries 在 2009 年將 MVP 說明為以最少努力取得最多經驗證客戶學習的產品版本；這是學習設計，不是把不安全或無法工作的硬體提早交付。[5]

```mermaid
flowchart TD
  A[Engineering feature / 工程功能] --> B[User outcome / 使用者結果]
  B --> C{Observed and valued? / 有觀察到且受重視？}
  C -->|yes| D[Value hypothesis / 價值假設]
  C -->|no| E[Redefine use case / 重定使用情境]
  D --> F[Test willingness to adopt / 測試採用意願]
  F -->|evidence| G[Business case / 商業論證]
  F -->|no evidence| E
```

## 三個有根據的分歧 / Three useful disagreements

### 1. 技術推動還是市場拉動 / Technology push or market pull?

技術推動從新能力出發，可能打開原先不存在的用途；市場拉動從已知痛點出發，較容易找到訪談對象和採購理由。兩者不是互斥定律。要比較的是各自尚未驗證的假設：前者要證明誰需要新能力，後者要證明現有方案確實不足且新技術能改善它。NSF I-Corps 對科研成果採用客戶探索，正是把技術潛力帶到市場假設的檢驗中。[2]

Technology push starts from a new capability and may reveal a use that did not previously exist. Market pull starts from an observed need and can make the buyer hypothesis easier to test. Neither is a universal rule. Test whether a new capability has a real user, or whether the proposed technology improves an inadequately served need.

### 2. MVP 快速學習還是硬體前期設計 / Fast MVP learning or more upfront hardware design?

快速測試能及早淘汰錯誤假設；但承載、夾傷、電氣、可靠性與法規風險不能靠未受控的客戶試用來學習。先用訪談、離線資料、非承載展示件或受控測試驗證需求，再按危害分析和必要的安全措施決定原型成熟度。MVP 的目標是學習，不是最低成本地忽略安全。[5]

Fast tests can reject weak assumptions early. But load, pinch, electrical, reliability and regulatory risks cannot be delegated to uncontrolled customer trials. Use interviews, offline data, non-load-bearing mock-ups or controlled tests first; choose prototype maturity according to hazard analysis and safeguards. An MVP is a learning instrument, not permission to bypass safety.[5]

### 3. 開放分享還是排他保護 / Open sharing or exclusive protection?

開放設計能降低採用門檻並邀請社群改善；排他權可能支持授權、融資或回收研發投入。團隊須先確認誰擁有背景 IP、何者可公開、何者須保密，以及採用的授權條款。WIPO 把專利、商標、設計、著作權與營業秘密視為不同工具，不能以「開源」一詞代替逐項判斷。[4]

Open design can lower adoption barriers and invite community contributions. Exclusive rights may support licensing, financing or recovery of development costs. First identify background IP ownership, what can be disclosed, what must remain confidential and which license applies. WIPO describes patents, marks, designs, copyright and trade secrets as distinct tools; “open source” does not settle each question.[4]

```mermaid
flowchart LR
  A[New technical capability / 新技術能力] --> B[Identify use / 找用途]
  C[Observed workflow pain / 已觀察流程痛點] --> D[Specify outcome / 定義改善結果]
  B --> E[Test assumptions / 測試假設]
  D --> E
  E --> F{Evidence / 證據}
  F -->|strong| G[Build and validate / 建置及驗證]
  F -->|weak| H[Reframe user or use / 重設使用者或用途]
  H --> E
```

## 十個討論問題 / Ten questions

1. 哪一類倉庫作業者最常遇到目標問題？你會觀察甚麼行為，而不是只問「喜不喜歡」？ / Which warehouse role encounters the problem most? What behavior would you observe rather than asking only whether they like the idea?
2. 使用者、預算持有人、採購者和安全批准者是否為同一人？如何確認？ / Are the user, budget owner, purchaser and safety approver the same person? How would you verify?
3. 機器人夾爪產品的低量單位成本應包括哪些零件、組裝、測試、報廢、包裝與售後項目？ / Which parts, assembly, testing, scrap, packaging and support costs belong in a low-volume gripper unit cost?
4. 原型、受控試點與可銷售產品的驗收證據分別是甚麼？ / What evidence is required for a prototype, a controlled pilot and a saleable product?
5. 當每月使用次數下降一半時，回收期如何變化？關鍵假設是甚麼？ / How does payback change if monthly utilization halves, and which assumptions drive it?
6. 哪些測試能在不讓客戶承擔未控風險下驗證需求？ / Which tests can validate demand without exposing customers to uncontrolled risk?
7. 專利、營業秘密、著作權和開放授權分別保護甚麼？誰有權作決定？ / What do patents, trade secrets, copyright and open licenses protect, and who can decide?
8. 競爭者若複製夾爪本體，哪一項服務或整合能力仍能創造價值？ / If a competitor copies the gripper, what service or integration capability still creates value?
9. FYP 評審應看哪些領先指標與結果指標，才能區分技術可行和商業可行？ / Which leading and outcome indicators help an FYP reviewer distinguish technical feasibility from commercial viability?
10. 甚麼證據會令團隊停止、轉向或擴大這個專題？ / What evidence would make the team stop, pivot or scale the project?

## 五個深度討論 / Five focused discussions

### 1. 誰的價值、誰的成本 / Whose value and whose cost?

**English.** A robot can save operator time while adding integration, guarding, maintenance and training costs. The buyer may value uptime, while the operator values reduced repetitive handling. State the stakeholder and the measured outcome for every benefit. Do not count the same saved labor as both a productivity gain and a cash saving unless staffing or output actually changes.

**中文。** 機械人可能節省操作時間，卻增加整合、防護、維修和培訓成本。買方可能重視正常運作時間，操作員則重視減少重複搬運。每項效益都要寫明對象及量度結果。除非人手或產量真的改變，不能把同一筆節省工時同時計作生產力改善和現金節省。

### 2. 從規格到採用 / From specification to adoption

**English.** A torque, payload or cycle-time target is an engineering measure. Adoption also depends on installation time, compatibility, training, failure recovery and purchasing rules. Link the specification to a workflow observation and a buyer decision. The Oslo Manual distinguishes a product made available to users from an idea still under development.[3]

**中文。** 扭矩、負載或循環時間是工程量度。採用還取決於安裝時間、相容性、培訓、故障復原和採購規則。把規格連到實際流程觀察和買方決策。《Oslo Manual》將已提供給使用者的產品與仍在開發的構想區分。[3]

### 3. 小批量成本不是量產成本 / Low-volume cost is not mass-production cost

**English.** A one-off prototype may use hand fabrication, purchased modules and engineer time. A repeatable unit also needs assembly instructions, inspection fixtures, yield tracking, supplier quotes and warranty assumptions. Report the batch size and include labor and overhead explicitly. NIST’s manufacturing cost guide documents cost categories and data sources for estimating U.S. manufacturing costs; local quotes are still needed for a Hong Kong project.[6]

**中文。** 單件原型可能依靠手工加工、購買模組和工程師工時。可重複製造的單位還需要裝配指引、檢測治具、良率追蹤、供應商報價和保固假設。報告必須註明批量，並把人工及間接成本列出。NIST 指南整理美國製造成本分類與估算資料；香港專題仍須取得本地報價。[6]

### 4. 硬體 MVP 的安全邊界 / Safety boundaries for a hardware MVP

**English.** Reduce the scope of the experiment, not the required safety controls. A mock-up can test reach and workflow; an instrumented bench test can test force; an on-site trial requires a hazard review, controlled operating envelope and an agreed stop procedure. Record what the experiment cannot establish, such as long-term reliability.

**中文。** 可以縮小實驗範圍，但不能刪掉必要安全措施。外形模型可測試可達性和流程；有感測器的台架測試可測力；現場試點則須先做危害檢視、限定操作範圍並同意停止程序。也要記錄測試不能證明的事項，例如長期可靠度。

### 5. 知識產權作為設計選擇 / IP as a design choice

**English.** Map each asset to an owner, disclosure date and protection route. A patent may require disclosure; a trade secret depends on keeping information confidential. An open hardware release needs a clear license and a check of third-party components. WIPO’s SME resources frame IP as a business asset that can support licensing and partnerships, not as a substitute for customer evidence.[4]

**中文。** 為每項成果列出權利人、公開日期和保護方式。專利申請涉及披露；營業秘密則依賴保密。開放硬體發布需要清楚授權，並檢查第三方元件的條款。WIPO 的中小企業資源將 IP 視為可支援授權與合作的商業資產，而非客戶需求證據的替代品。[4]

## 十項可交付練習 / Ten practical exercises

| # | Exercise / 練習 | 完成證據 / Evidence |
|---|---|---|
| 1 | **問題陳述 / Problem statement:** 指定一個角色、一項工作和一個可觀察痛點。 / Name one role, task and observable pain. | 一句問題陳述及觀察紀錄 / One-sentence statement and observation notes |
| 2 | **角色地圖 / Stakeholder map:** 分開使用者、買方、批准者、維修者。 / Separate user, buyer, approver and maintainer. | 有責任人和待驗證假設的地圖 / Map with owners and assumptions |
| 3 | **客戶探索 / Customer discovery:** 設計訪談，詢問過往行為及目前替代方案。 / Ask about past behavior and current workarounds. | 去識別化訪談紀錄；不得虛構訪談結果 / Anonymized notes; no invented findings |
| 4 | **價值主張 / Value proposition:** 寫出「為誰、何種改善、如何量度」。 / State for whom, what improvement and how measured. | 指標、基準和目標 / Metric, baseline and target |
| 5 | **成本模型 / Cost model:** 用下方假設練習，再以供應商報價替換。 / Run the worked assumptions below, then replace them with quotes. | 單位成本表與假設清單 / Unit-cost sheet and assumption list |
| 6 | **NPV 情境 / NPV scenarios:** 比較效益 0.5×、1×、1.5×，保持其他假設可追蹤。 / Compare benefit at 0.5×, 1× and 1.5×. | 現金流表、折現率與結論 / Cash-flow table, discount rate and conclusion |
| 7 | **MVP 測試 / MVP test:** 選擇低風險方式驗證最重要假設。 / Choose a low-risk test for the most important assumption. | 假設、門檻、結果和下一步 / Assumption, threshold, result and next action |
| 8 | **競爭替代方案 / Alternatives:** 比較現行人工流程、現成設備和自製方案。 / Compare current manual work, off-the-shelf equipment and custom build. | 同口徑比較：成本、整合、風險 / Like-for-like comparison of cost, integration and risk |
| 9 | **IP 決策紀錄 / IP decision record:** 列出背景成果、第三方元件及發布決策。 / List background work, third-party components and release decisions. | 權利與授權清單；必要時交由校方 IP 職能確認 / Rights and license list; refer ownership questions to the institution |
| 10 | **影響敘事 / Impact narrative:** 用證據描述問題、設計、限制、結果及下一步。 / Describe problem, design, limits, results and next step using evidence. | 一頁作品集摘要；明確區分已測與預測 / One-page portfolio brief separating measured results from projections |

## 單位經濟與 NPV 練習 / Unit economics and NPV worked example

以下是假設練習，不是市場報價：小批量夾爪每台材料與外購件 HK$2,400，直接裝配 6 小時、每小時 HK$180，測試與包裝 HK$420。單位直接成本為 `2,400 + 6×180 + 420 = HK$3,900`。若售價假設 HK$6,500，未扣管理、保固、銷售、稅項和資本成本前的單位貢獻為 HK$2,600，貢獻率為 `2,600/6,500 = 40%`。這不是淨利。

Assumed exercise values, not market quotes: a small-batch gripper has HK$2,400 in materials and bought-in parts, 6 assembly hours at HK$180/hour, and HK$420 for test and packaging. Direct unit cost is `2,400 + 6×180 + 420 = HK$3,900`. At an assumed HK$6,500 selling price, contribution before overhead, warranty, sales, tax and capital cost is HK$2,600, or `2,600/6,500 = 40%`. This is not net profit.

再假設設備投資 `C₀ = HK$50,000`，每年淨節省 `B = HK$22,000`，年末收取、期限 3 年、折現率 `r = 8%`，不計殘值及稅項：

Assume equipment investment `C₀ = HK$50,000`, net annual savings `B = HK$22,000`, received at each year-end for 3 years, and discount rate `r = 8%`, with no salvage value or tax:

`NPV = −50,000 + 22,000/1.08 + 22,000/1.08² + 22,000/1.08³ = HK$6,696` (rounded to nearest HK dollar).

此正 NPV 只代表在列明假設下的結果。若節省金額下降、導入延遲或維護成本增加，結果會改變。以下 Python 可直接執行，並列印精確至元的 NPV；要作真實決策，應補上替換週期、停機、殘值及不確定性。

This positive NPV holds only under the stated assumptions. Lower savings, delayed deployment or added maintenance would change it. The Python below runs directly and prints NPV rounded to the nearest dollar. A real decision should add replacement cycles, downtime, salvage value and uncertainty.

```python
materials_hkd = 2400
assembly_hours = 6
labor_hkd_per_hour = 180
test_pack_hkd = 420
price_hkd = 6500

unit_cost = materials_hkd + assembly_hours * labor_hkd_per_hour + test_pack_hkd
contribution = price_hkd - unit_cost
contribution_margin = contribution / price_hkd

initial_cost = 50000
annual_savings = 22000
rate = 0.08
years = 3
npv = -initial_cost + sum(annual_savings / (1 + rate) ** year
                          for year in range(1, years + 1))

print(f"Direct unit cost: HK${unit_cost:,.0f}")
print(f"Contribution: HK${contribution:,.0f}; margin: {contribution_margin:.0%}")
print(f"3-year NPV: HK${npv:,.0f}")
assert unit_cost == 3900
assert contribution == 2600
assert round(npv) == 6696
```

```mermaid
flowchart TD
  A[Direct materials / 直接材料] --> C[Direct unit cost / 單位直接成本]
  B[Labor hours × rate / 工時 × 工資] --> C
  X[Test and packaging / 測試與包裝] --> C
  C --> D[Price − direct cost / 售價 − 直接成本]
  D --> E[Contribution / 單位貢獻]
  E --> F[Subtract overhead, warranty, sales / 扣間接、保固、銷售]
  F --> G[Net operating result / 營運結果]
```

## 與 Phase 4 hybrid system 專題連結 / Link to the Phase 4 hybrid-system project

把此索引用於倉庫機械人 hybrid-system demo：先寫出目標工作和使用者，再用基準資料比較現行流程與原型。可記錄每小時成功搬運件數、人工介入次數、循環時間、失敗率及安全停機次數。對照組、測試時長和負載條件都要寫清楚。若尚未做現場測試，作品集應標示為模擬或台架數據，不可描述為客戶成果。

Apply this index to the warehouse-robot hybrid-system demo. Define the task and user, then compare the current workflow with the prototype using a baseline. Candidate measures include successful transfers per hour, operator interventions, cycle time, failure rate and safety stops. State the control condition, test duration and load. Label simulated or bench data as such; do not present it as a customer result.

```mermaid
sequenceDiagram
  participant Team as Project team / 專題組
  participant User as Operator / 操作員
  participant Buyer as Buyer / 買方
  participant System as Hybrid system / 混合系統
  Team->>User: Observe task and constraints / 觀察工作與限制
  User-->>Team: Workflow evidence / 流程證據
  Team->>System: Run controlled test / 執行受控測試
  System-->>Team: Performance and safety data / 效能與安全數據
  Team->>Buyer: Present cost and outcome / 提交成本與結果
  Buyer-->>Team: Adoption criteria / 採用條件
  Team->>Team: Revise assumptions / 修訂假設
```

## 完成標準 / Completion criteria

- [ ] 一頁問題—使用者—價值假設已完成，且標出哪些是觀察、哪些是推測。 / One-page problem, user and value hypothesis distinguishes observation from assumption.
- [ ] 成本表列出批量、人工、零件、測試及排除項目；NPV 標明時間點、折現率與金額單位。 / Cost sheet states batch size, labor, parts, tests and exclusions; NPV states timing, discount rate and currency.
- [ ] 至少一項低風險測試有事前成功門檻及事後結果。 / At least one low-risk test has a pre-set threshold and recorded result.
- [ ] IP／授權與安全邊界已列入專題紀錄。 / IP/licensing and safety boundaries appear in project records.
- [ ] 作品集敘事分清楚量測結果、假設與下一步。 / Portfolio narrative separates measured results, assumptions and next steps.

## References

[1]: https://www.abet.org/accreditation/accreditation-criteria/criteria-for-accrediting-engineering-programs-2025-2026/ "ABET Criteria for Accrediting Engineering Programs 2025–2026"
[2]: https://www.nsf.gov/funding/initiatives/i-corps/about-i-corps "NSF I-Corps: About the Program"
[3]: https://www.oecd.org/en/publications/2018/10/oslo-manual-2018_g1g9373b/full-report/component-9.html "OECD Oslo Manual 2018: Concepts and Definitions for Measuring Business Innovation"
[4]: https://www.wipo.int/sme/en/ "WIPO: Intellectual Property for Small and Medium-Sized Enterprises"
[5]: https://www.startuplessonslearned.com/2009/08/minimum-viable-product-guide.html "Eric Ries: Minimum Viable Product, a Guide"
[6]: https://www.nist.gov/publications/manufacturing-cost-guide-primer-version-10 "Douglas Thomas: The Manufacturing Cost Guide, 2020"
