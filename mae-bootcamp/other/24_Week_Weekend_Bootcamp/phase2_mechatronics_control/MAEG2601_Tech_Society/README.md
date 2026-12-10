# MAEG2601 Technology, Society and Engineering Practice

**Phase 2 | Priority: ★★ | 2 units**

本指南把 MAEG2601 的技術、社會與工程實務主題，落到本 bootcamp 的倉庫機械人示範。CUHK 課程介紹涵蓋工程設計與創新、工程專案管理、知識產權、實地了解設計與製造，以及工程師分享當前議題、職涯與終身學習。[1] 本頁是學習指南，不是 CUHK 正式 syllabus；具體授課安排以課程教師公布為準。

## 學習成果 / Learning outcomes

完成本頁活動後，你應能：

1. 以可檢查的方式界定工程系統、使用情境與受影響群體。
2. 用危害、暴露與後果推理安全風險，並依風險評估流程提出控制措施。
3. 分析設計如何分配權力、工作、隱私及利益，而不把技術視為價值中立。
4. 說明工程師對公眾、僱主、客戶與同事的責任，以及法規遵循和倫理判斷的差別。
5. 交付一份倉庫機械人影響與風險簡報，附證據、假設、責任人及可追蹤的緩解措施。

## 5MM — 五個核心心智模型

### 1. 風險不是單一「安全分數」

**Risk is scenario-based, not a single score.** ISO 12100:2010 把機械安全工作組織為機器限制、危害識別、風險估計／評價及風險降低，並要求在相關生命週期階段檢視與記錄。[2] 可用教學用簡化量表：`R = S × L`，其中嚴重度 `S` 與可能性 `L` 各取 1–5；它只用於排序，不是 ISO 公式，也不能取代標準規定的判斷。

例：搬運車可能撞到行人，若 `S=4`、`L=3`，教學分數為 `R=12/25`。若加上速度限制及分區掃描後，估計 `L=1`，則分數變 `4/25`；仍須測試失效狀況與殘餘風險，不能只憑分數宣稱安全。

### 2. 系統邊界決定誰被看見

**The system boundary determines who counts.** 倉庫機械人系統不只包括機體，也包括貨架、地面、充電器、網路、操作員、維修流程與承包商。界定邊界時若只列「顧客與機械人」，夜班清潔人員、維修技師與臨時工可能被漏掉。Stakeholder map 應記下每組人的接觸方式、決策權與可提出申訴的途徑。

### 3. 設計決策會分配權力

**Design choices distribute power.** Langdon Winner 在 1980 年討論技術物件與系統如何承載權力與權威；分析重點不是把每件物品說成有意圖，而是追問其配置會讓哪些行動容易、哪些群體承擔代價。[3] 若倉庫機械人持續記錄工人位置，資料保存時間、可存取者與績效用途都是設計決策。

### 4. 專業責任以公眾安全為先

**Professional duty begins with public safety.** NSPE《工程師倫理守則》把公眾安全、健康與福祉列為首要原則，並要求工程師在能力範圍內執業、如實陳述。[4] 守則是專業倫理參考，不會自動替代香港法例、僱傭責任或個案中的判斷。工程師應保留測試紀錄，清楚說明未解風險；若內部處理失效，依適用法律與機構程序升級通報。

### 5. 自動化的分配結果要用證據評估

**Automation has distributional effects.** Acemoglu 與 Restrepo 對美國通勤區 1990–2007 年工業機械人暴露的研究，估計每千名工人多一部機械人，與就業人口比率降低 0.2 個百分點、工資降低 0.42% 相關；這是該研究設計與期間的估計，不可直接當作香港倉庫的預測值。[5] 評估本地專案時應分別量度安全、產能、工作任務變化、培訓機會與收益分配。

## 3DG — 三項根本分歧

### 分歧一：工程教育要納入多少社會分析？

**A — 社會分析是工程能力的一部分。** 倉庫系統部署後會改變風險暴露、監控與工作安排；不會分析這些影響的工程師難以完整定義需求。Winner 的技術政治性分析支持把權力關係放回設計檢視。[3]

**B — 工程課程必須保住技術深度。** 有限學分若過度擴張倫理討論，可能壓縮控制、機械設計與測試訓練；社會政策也未必能由工程師單獨決定。

**可辯護的立場：** 不把社會科學變成取代技術，而是將影響分析嵌進需求、危害分析、驗證與交付文件。學生用同一個機械人案例同時呈現性能證據與社會影響證據。

### 分歧二：個人問責還是制度改革？

**A — 個人有不可轉讓的專業責任。** 工程師不能把明知的安全問題藏在「公司決定」背後；NSPE 要求把公眾安全列為首要考量。[4]

**B — 只要求個人勇敢會忽略組織誘因。** 交期、績效指標、採購及外判安排可能使問題反覆發生；必須設計獨立審查、回報保護與清楚的停止作業權。

**可辯護的立場：** 個人記錄具體證據並升級處理，管理制度則提供不受報復的通道、明確決策權與可稽核的風險接受程序。

### 分歧三：自動化是工作替代還是工作重組？

**A — 自動化可降低重複工作及人員暴露。** 若機器接手搬運，人員可能轉向監督、維修與異常處理；預期效益須以部署前後任務與傷害資料驗證。

**B — 效益不會自動公平分配。** Acemoglu 與 Restrepo 的美國研究發現局部就業與工資負向估計，提醒我們技術收益與轉型成本可能落在不同群體。[5]

**可辯護的立場：** 專案評估同時列出生產力受益者、任務消失者、技能轉換成本與申訴管道，並先規劃培訓和人力轉調，再宣稱「人機協作」。

## 10Q — 深度問題

1. 你的倉庫機械人預期用途、限制與非預期用途分別是甚麼？誰有權改變操作模式？
2. 當機械人撞擊推車或行人時，請列出危害、危險事件、暴露者及可能傷害，並說明各項證據來源。
3. 對搬運路線的危害評分為 `S=4`、`L=3`。採用速度上限後 `L=2`，剩餘分數是多少？還有哪些證據不足以接受風險？
4. 若相機用於避障，也能辨識員工身份，怎樣把資料最小化、限制用途並提供告知？
5. Winner 的論點如何幫助你檢查「誰能看見誰」及「誰能覆寫自動決策」？[3]
6. 僱主要求在未完成安全測試前展示系統。工程師應記錄甚麼、向誰升級？
7. 法規符合性、標準符合性與倫理上可接受，在本案例中各要哪些不同證據？
8. Acemoglu 與 Restrepo 的美國地區估計，為何不能直接預測本地倉庫的員工數變化？[5]
9. 若自動化減少搬運傷害但加快揀貨節拍，如何比較健康效益與新的工作強度？
10. 為混合系統專案寫一項可在部署前驗收的社會影響要求，列明指標、基線、責任人及失敗處置。

## 5DD — 五段深度導讀

### DD1：機械安全從使用情境開始 / Safety starts with the use context

**English.** A hazard is not the same as harm. Begin with the machine’s intended use and reasonably foreseeable misuse, then describe a sequence that can expose a person to a hazard. For a mobile robot, “collision” is too broad: specify whether the person is crossing an aisle, reaching into a blind corner, or servicing a stopped vehicle. ISO 12100:2010 calls for identifying hazards across relevant life-cycle phases, estimating and evaluating risk, reducing risk, and documenting verification.[2]

**中文。** 危害不等於傷害結果。先界定預期用途與可合理預見的誤用，再寫出人如何暴露於危害的事件序列。對移動機械人而言，「碰撞」太籠統；要說清楚是行人穿越巷道、從盲角伸手，還是技師維修停機車輛。ISO 12100:2010 要求在相關生命週期識別危害、估計與評價風險、降低風險，並記錄驗證。[2]

### DD2：技術設計承載制度選擇 / Technical design carries institutional choices

**English.** Winner’s 1980 essay asks how artifacts and systems can embody forms of power and authority.[3] A warehouse robot that logs worker proximity may improve incident reconstruction, but access permissions and retention periods determine whether the same records become productivity surveillance. The ethical review therefore belongs in requirements and data architecture, not only in a post-launch policy.

**中文。** Winner 在 1980 年的論文追問技術物件與系統如何承載權力與權威。[3] 倉庫機械人記錄員工接近事件，可能有助事故調查；但存取權限與保留期限，會決定同一批資料是否轉成產能監控。因此倫理檢視要進入需求及資料架構，不能只留到上線後寫政策。

### DD3：守則不是替代判斷的清單 / A code guides judgment but does not replace it

**English.** The NSPE Code, revised in July 2019, names public safety, health, and welfare as paramount and sets duties concerning competence and truthful statements.[4] A code does not tell an engineer whether a particular scanner placement is safe. The engineer still needs a defensible risk assessment, validated performance data, clear documentation, and escalation when evidence conflicts with schedule or commercial pressure.

**中文。** NSPE 守則於 2019 年 7 月修訂，將公眾安全、健康與福祉列為首要原則，並列明能力及如實陳述等責任。[4] 守則不會直接告訴工程師某個掃描器位置是否安全。工程師仍需可辯護的風險評估、經驗證的性能資料與清楚紀錄；若證據與進度或商業壓力衝突，還要啟動升級處理。

### DD4：自動化效果取決於地點與任務 / Automation effects depend on place and task

**English.** Acemoglu and Restrepo’s 2020 article studies industrial robots in US commuting zones over 1990–2007. Their reported estimate is a 0.2 percentage-point fall in the employment-to-population ratio and a 0.42% wage decline for one additional robot per thousand workers.[5] These are local exposure estimates from a particular period and setting. For a Hong Kong warehouse, measure task-level changes, new roles, overtime, injury exposure, and training rather than importing that coefficient as a forecast.

**中文。** Acemoglu 與 Restrepo 的 2020 年論文研究 1990–2007 年美國通勤區的工業機械人。他們報告每千名工人增加一部機械人，與就業人口比率下降 0.2 個百分點、工資下降 0.42% 相關。[5] 這些是特定時期與地點的暴露估計。分析香港倉庫時，應量度工作任務、新職位、加班、傷害暴露與培訓，而不是把該係數當成預測。

### DD5：可信任部署需要可追責證據 / Trustworthy deployment needs accountable evidence

**English.** Trust is earned through observable controls and a route to challenge decisions. For the bootcamp robot, keep a versioned operating envelope, hazard log, test record, incident route, and named owner for each mitigation. Explain what the system senses, what it does not infer, and who can stop it. These artifacts connect design intent to practice and make later review possible.

**中文。** 可信任部署要有可觀察的控制措施，也要有提出異議的途徑。Bootcamp 機械人應保留有版本的操作邊界、危害紀錄、測試結果、事故回報路徑，以及每項緩解措施的負責人。說明系統感測甚麼、不推斷甚麼，以及誰能停機。這些交付物把設計意圖連到實際操作，也讓日後審查有據可查。

## 10SL — 十個可執行解題與交付練習

以下程式只展示透明、可重現的教學模型。它們不是安全認證工具，也不取代實地量測、標準或法律要求。每段程式可獨立以 Python 3 執行。

### SL1：計算教學用風險排序值

給定 `S=4`、`L=3`，教學分數為 12；降低可能性至 1 後為 4。

```python
severity, likelihood = 4, 3
before = severity * likelihood
after = severity * 1
print(before, after)
assert (before, after) == (12, 4)
```

### SL2：風險控制後的殘餘評分

```python
def risk(severity, likelihood):
    if not (1 <= severity <= 5 and 1 <= likelihood <= 5):
        raise ValueError("scores must be integers from 1 to 5")
    return severity * likelihood

print(f"initial={risk(4, 3)}/25; residual={risk(4, 1)}/25")
```

### SL3：按總分排序危害紀錄

數字只是練習輸入。實務排序需交代情境及不確定性。

```python
hazards = [("blind-corner collision", 4, 3),
           ("battery charging heat", 3, 2),
           ("camera privacy misuse", 2, 4)]
for name, severity, likelihood in sorted(
        hazards, key=lambda h: h[1] * h[2], reverse=True):
    print(name, severity * likelihood)
```

### SL4：列出利益相關者與受影響面

```python
stakeholders = {
    "picker": ["collision exposure", "pace monitoring"],
    "maintenance technician": ["stored-energy isolation", "repair access"],
    "warehouse manager": ["throughput", "incident response"],
    "contract cleaner": ["unfamiliar routes", "after-hours access"],
}
for person, impacts in stakeholders.items():
    print(f"{person}: {', '.join(impacts)}")
```

### SL5：用資料最小化規則篩選感測欄位

```python
fields = {"distance_m", "worker_face_image", "robot_speed_m_s",
          "worker_name", "emergency_stop"}
allowed = {"distance_m", "robot_speed_m_s", "emergency_stop"}
selected = fields & allowed
print(sorted(selected))
assert "worker_face_image" not in selected
```

### SL6：估算研究係數對假設暴露的算術結果

下列只重現論文所報係數的乘法示範；不是對本地工作的預測。[5]

```python
robots_per_1000 = 2
employment_pp_per_robot = -0.2
wage_pct_per_robot = -0.42
print("employment change (percentage points):",
      robots_per_1000 * employment_pp_per_robot)
print("wage change (percent):", robots_per_1000 * wage_pct_per_robot)
```

### SL7：把需求寫成可測試條件

```python
requirements = {
    "speed_limit_m_s": 0.5,
    "stop_distance_m_max": 0.8,
    "manual_stop_available": True,
}
measured = {"speed_limit_m_s": 0.48,
            "stop_distance_m": 0.72,
            "manual_stop_available": True}
passed = (measured["speed_limit_m_s"] <= requirements["speed_limit_m_s"]
          and measured["stop_distance_m"] <= requirements["stop_distance_m_max"]
          and measured["manual_stop_available"])
print("acceptance test:", "PASS" if passed else "FAIL")
```

### SL8：以蒙地卡羅模擬估計停機失效頻率

假設各項失效機率獨立，且數字為假設值；現場需用測試或可靠性資料替代。

```python
import random
random.seed(2601)
runs = 100_000
sensor_fail = 0.002
brake_fail = 0.001
unsafe = sum(random.random() < sensor_fail and
             random.random() < brake_fail for _ in range(runs))
print(f"simulated joint failures: {unsafe}/{runs} = {unsafe/runs:.6f}")
```

### SL9：寫出可稽核的緩解措施紀錄

```python
mitigation = {
    "hazard": "pedestrian enters robot path",
    "control": "speed limit plus protective stop",
    "verification": "test at marked approach points",
    "owner": "controls lead",
    "evidence": "test log and dated video record",
}
assert all(mitigation.values())
for key, value in mitigation.items():
    print(f"{key}: {value}")
```

### SL10：計算簡單基線與部署後事故率

每 10,000 工作小時的事件率，用相同分母比較才有意義。

```python
def rate(events, hours):
    return events / hours * 10_000

baseline = rate(events=3, hours=60_000)
after = rate(events=1, hours=50_000)
print(f"baseline={baseline:.3f}; after={after:.3f} events/10,000 h")
```

**交付任務 / Deliverable.** 為倉庫機械人製作一頁影響與風險簡報。至少納入系統邊界圖、四類利益相關者、三項危害情境、風險控制及驗證證據、監控資料用途、工作任務變化、未解問題與責任人。用部署前基線與部署後同口徑指標評估，不以單一總分取代說明。簡報應指出安全責任的決策人，並提供員工回報及停機途徑。

## 5MR — 五張本課專屬 Mermaid 圖

### MR1：風險評估循環

```mermaid
flowchart TD
    A[界定機器與使用情境] --> B[辨識危害與暴露者]
    B --> C[估計風險]
    C --> D{風險可接受？}
    D -- 否 --> E[消除危害或降低風險]
    E --> F[驗證控制措施]
    F --> B
    D -- 是 --> G[記錄殘餘風險與操作限制]
```

### MR2：倉庫機械人利害關係人

```mermaid
flowchart LR
    R[移動機械人] --> P[揀貨員：碰撞與節拍]
    R --> M[維修員：隔離與檢修]
    R --> C[清潔承包商：夜間路線]
    R --> W[倉庫管理：產能與責任]
    R --> D[資料管理者：影像與存取]
    P --> F[申訴及停機通道]
    M --> F
    C --> F
```

### MR3：倫理升級與停機決策

```mermaid
flowchart TD
    A[發現安全或倫理疑慮] --> B[保存測試與事件證據]
    B --> C{是否存在迫近的嚴重危險？}
    C -- 是 --> D[依程序停止或隔離設備]
    C -- 否 --> E[向設計責任人及主管升級]
    D --> E
    E --> F{風險已控制並經驗證？}
    F -- 否 --> G[維持停用並啟動獨立審查]
    F -- 是 --> H[記錄批准、限制及通知對象]
```

### MR4：利益與成本的分配流

```mermaid
flowchart LR
    I[自動化投資] --> P[產能與交付速度]
    I --> T[任務重新分配]
    T --> S[技能培訓需求]
    T --> J[部分工作替代風險]
    P --> B[企業與客戶收益]
    J --> C[員工轉職成本]
    S --> O[員工新職務機會]
```

### MR5：工程影響審查的證據鏈

```mermaid
sequenceDiagram
    participant Eng as 工程師
    participant Ops as 操作員
    participant Safe as 安全負責人
    participant Mgr as 專案主管
    Eng->>Ops: 說明用途、限制與資料收集
    Ops->>Eng: 回報路線與工作情境
    Eng->>Safe: 提交危害分析及測試證據
    Safe->>Eng: 指出殘餘風險與驗證條件
    Eng->>Mgr: 提交成本、影響與未解問題
    Mgr->>Ops: 公布決策、限制及申訴路徑
```

## 參考資料 / References

[1] [CUHK Department of Mechanical and Automation Engineering, programme course descriptions](https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/). 官方系系頁列出 MAEG2601 課程介紹及 2 units。

[2] [ISO 12100:2010, Safety of machinery — General principles for design — Risk assessment and risk reduction](https://www.iso.org/standard/51528.html). ISO 官方頁列明標準範圍、方法與現行狀態。

[3] Langdon Winner, “Do Artifacts Have Politics?” *Daedalus*, 109(1), 1980, pp. 121–136. [Cornell-hosted text](https://nissenbaum.tech.cornell.edu/papers/Winner.pdf).

[4] [National Society of Professional Engineers, Code of Ethics for Engineers](https://www.nspe.org/resources/ethics/code-ethics). 網頁列明守則為 2019 年 7 月修訂版。

[5] Daron Acemoglu and Pascual Restrepo, “Robots and Jobs: Evidence from US Labor Markets,” *Journal of Political Economy*, 128(6), 2020, pp. 2188–2244. [DOI and abstract](https://doi.org/10.1086/705716).
