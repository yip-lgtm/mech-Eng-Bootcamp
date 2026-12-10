# MAEG4010 Computer-Integrated Manufacturing

**Phase 4 | Priority: ★★★★ | 24-Week Weekend Bootcamp**  
**Course guide / 課程指南：整合產品資料、製程規劃、設備控制與品質回饋**

MAEG4010 covers concurrent engineering, CIM models, rapid prototyping, CAM, NC/CNC, PLCs, computer-aided process planning, scheduling and quality assurance, with hands-on experiments and projects, as described by the [CUHK MAE course page][1]. This guide turns those topics into a warehouse-to-production integration case. The existing warehouse demo remains a teaching system, not a claim that it already implements an industrial CIM architecture.

本指南沿用 Phase 4 的倉庫機械人 demo，將它當作「感測—決策—搬運—追溯」的縮小整合案例。讀者應在課程結束時能畫出資料與物料流、解讀一個簡化 CNC 程式、設計 PLC 狀態流程、比較排程選擇，並提出可驗證的品質與安全方案。

## Learning outcomes / 學習成果

完成本指南後，學習者能夠：

1. Explain how CAD product definition, process planning, CAM, CNC, PLC, scheduling and quality records exchange information. / 說明 CAD 產品定義、製程規劃、CAM、CNC、PLC、排程及品質記錄如何交換資料。
2. Select a suitable production arrangement using demand, cycle time, changeover and flexibility evidence. / 以需求、節拍、換線時間及彈性選擇生產配置。
3. Convert a simple part operation into a documented route, a CNC motion plan and a PLC-controlled cell sequence. / 將簡單零件工序轉成有文件依據的路線、CNC 運動計畫及 PLC 單元順序。
4. Calculate throughput, utilization and a basic finite-capacity schedule. / 計算產出率、利用率及基本有限產能排程。
5. Define measurable quality feedback, traceability and a risk-based robot-cell safety boundary. / 制定可量測品質回饋、追溯方式及以風險為本的機器人單元安全界線。

## 5MM — five mental models / 五個核心心智模型

### 1. CIM is a closed information-and-material loop / CIM 是物料與資訊閉環

**EN.** Integration is not simply connecting machines to a network. A product revision must propagate into planning, NC program selection, setup instructions, inspection characteristics and the lot genealogy. A measured defect must travel back to a process decision. NIST’s manufacturing integration work describes interface specifications as a way to improve interoperability among independently developed systems; it emphasizes scoped scenarios, requirements, validation and consensus rather than assuming that one protocol solves every interface [2].

**中.** 整合不只是讓機台連上網路。產品版本必須傳到製程規劃、NC 程式選擇、裝夾指示、檢驗特性與批次履歷；量測到的缺陷也必須回到製程決策。NIST 的製造整合工作把介面規格視為改善異質系統互通的方法，並要求界定情境、需求、驗證與共識，而非假設單一協定能處理所有介面 [2]。

**Quantitative check / 數量檢查.** For one part, suppose the route is 2.0 min milling + 0.5 min inspection + 0.5 min handling. The touch-time lower bound is 3.0 min/part, or 20 parts/h before downtime and queueing: `60 / 3.0 = 20`. This is a theoretical rate, not a promised line output.

### 2. Capacity is governed by the bottleneck / 瓶頸決定系統產能

**EN.** For a serial line with reliable steady flow, throughput cannot exceed the capacity of its slowest station. If stations take 40 s, 55 s and 35 s per part, the bottleneck capacity is `3600/55 = 65.45 parts/h`; balancing downstream stations does not remove the 55 s constraint. Eliyahu M. Goldratt and Jeff Cox introduced the Theory of Constraints to a broad audience in *The Goal* (1984) [6]; use the bottleneck as a diagnostic hypothesis and verify it with observed queues and utilization, not as a slogan.

**中.** 在穩定串聯系統中，產出率不可能高於最慢工站的能力。若三站週期分別為 40、55、35 秒，瓶頸能力是 `3600/55 = 65.45 件/小時`；只平衡下游站不能消除 55 秒限制。Eliyahu M. Goldratt 與 Jeff Cox 在《The Goal》（1984）普及限制理論；瓶頸應是可用現場排隊與利用率檢驗的診斷假設，不是口號。

### 3. Flexibility has a measurable price / 彈性有可計量的代價

**EN.** A dedicated line often reduces cycle time but increases product-change cost; a flexible cell accepts more variants but may carry longer cycle time or programming overhead. Compare cost per good unit over the expected product mix. Example: Line A makes 100 units/h at 98% yield; cell B makes 72 units/h at 99% yield. Good output is 98 versus 71.28 units/h. The better choice depends on changeover, capital, demand mix and required response time, not yield alone.

**中.** 專用線通常縮短週期，但產品切換代價較高；柔性單元可接更多品種，卻可能週期較長或需要額外編程。應按預期產品組合比較每件良品成本。例：A 線每小時 100 件、良率 98%；B 單元每小時 72 件、良率 99%。良品產出為 98 與 71.28 件/小時。選擇取決於換線、資本、需求組合與回應時間，不能只看良率。

### 4. A digital thread needs identity and version discipline / 數位主線依賴身分與版本紀律

**EN.** Every job should bind a unique work-order/serial-or-lot identity to the product revision, route revision, NC program revision, machine, tool offset set and inspection result. A file existing in two systems is not proof that the two systems refer to the same approved revision. Joseph Harrington’s *Computer Integrated Manufacturing* (1973; catalogued as 1974 publication, copyright 1973) helped establish CIM as an integration agenda [5]; the practical lesson is to specify interfaces and ownership, not to treat integration as a single software purchase.

**中.** 每張工單都應把唯一工單／序號或批號，連到產品版本、路線版本、NC 程式版本、機台、刀具補正組及檢驗結果。兩個系統都存有檔案，不代表它們指向同一個核准版本。Joseph Harrington 的《Computer Integrated Manufacturing》（1973）推動 CIM 作為整合議題；實務要點是定義介面與資料責任，而不是把整合當成購買單一軟件。

### 5. Quality and safety are design inputs / 品質與安全是設計輸入

**EN.** Inspection is useful only when the measured characteristic, method, resolution, acceptance rule and response owner are defined. Robot-cell safety likewise belongs in cell design: ISO 10218-1:2025 addresses industrial robots as partly completed machinery, while ISO 10218-2:2025 addresses integration and robot applications/cells [3][4]. A robot’s built-in safety features do not certify the whole cell.

**中.** 只有在定義被測特性、方法、解析度、允收規則與異常責任人後，檢驗才有用。機器人單元安全也必須納入設計：ISO 10218-1:2025 涵蓋作為部分完成機械的工業機器人，ISO 10218-2:2025 涵蓋機器人應用與單元整合 [3][4]。機器人本體的安全功能不能代替整個單元的風險評估。

## 3DG — three consequential design disagreements / 三個重要設計分歧

### A. Fixed high-rate line or reconfigurable cell? / 專用高速線還是可重構單元？

**Fixed-line case.** When demand is stable and high, dedicated fixtures and short transfers may reduce unit cost and cycle time. **Cell case.** When variants change often, shared equipment and software can reduce changeover investment and preserve capacity across products. Decide with a product-mix forecast, takt, OEE assumptions, changeover observations and a break-even volume. A flexible system is not automatically economical if its utilization is low.

**專用線立場。** 需求穩定且量大時，專用夾具與短距離搬運可能降低單位成本及週期。**柔性單元立場。** 品種常變時，共享設備與程式可能減少換線投資，並讓多種產品共用產能。以產品組合預測、節拍、OEE 假設、換線觀察與損益平衡產量決定。低利用率下，柔性設備不會自動變得划算。

### B. Central scheduler or local autonomy? / 中央排程還是現場自主？

**Centralized case.** A central scheduler can coordinate shared tools, due dates and upstream material. **Distributed case.** Local controllers can keep safe operations running through a network interruption and respond to local sensor events quickly. A sound architecture centralizes goals and records while preserving bounded local interlocks and deterministic sequence control. Define stale-data behavior, authority to stop, restart rules and the authoritative job state before deployment. NIST’s integration programme treats interoperability as an explicit interface and validation problem [2].

**中央式立場。** 中央排程器能協調共用刀具、交期與上游物料。**分散式立場。** 本地控制器在網絡中斷時仍可執行安全操作，並快速處理感測事件。合理架構可集中目標與記錄，同時保留受限的本地互鎖及確定性順序控制。部署前要定義資料過期行為、停止權限、復歸規則及工單狀態的權威來源。NIST 整合計畫把互通明確視為介面與驗證問題 [2]。

### C. Maximum automation or human-in-the-loop exception handling? / 全面自動化還是人員處理例外？

**Automation case.** Repetitive, stable tasks can gain consistency and reduce exposure to ergonomic hazards. **Human-in-the-loop case.** Humans can recover from unmodeled variation, perform maintenance and judge ambiguous defects. Evaluate task variability, exposure, recovery time, staffing and lifecycle cost. In either case, risk assessment must cover normal production, setup, jam clearing and maintenance; do not infer safety from “collaborative” branding. ISO’s 2025 robot standards separate robot-level requirements from application/cell integration [3][4].

**自動化立場。** 重複且穩定的任務可提升一致性，並降低人體工學暴露。**人員介入立場。** 人員能處理未建模變化、維修設備及判斷模糊缺陷。比較任務變異、暴露、復原時間、人力與生命週期成本。無論採哪方，都要評估正常生產、設定、排除卡料及維修；不能因產品標示「協作」便推定安全。ISO 2025 機器人標準區分本體要求與應用／單元整合 [3][4]。

## 10Q — questions that test integration thinking / 十個深度問題

1. Which product-definition fields must reach CAM before generating a valid toolpath, and which must be re-approved after an engineering change? / CAM 產生有效刀路前需要哪些產品定義欄位？工程變更後哪些欄位須重新核准？
2. For a line with 40 s, 55 s and 35 s stations, what is the theoretical upper throughput, and what shop-floor evidence could invalidate the estimate? / 40、55、35 秒工站的理論產能上限是多少？哪些現場證據會推翻估算？
3. How would you choose between a 100-unit/h dedicated line and a 72-unit/h flexible cell when their yields and changeover patterns differ? / 專用線與柔性單元產速及良率不同時，如何納入換線模式作選擇？
4. Which command/acknowledgement and revision fields should a MES pass to a CNC controller, and which machine-safety functions must remain local? / MES 應向 CNC 傳送哪些命令、確認與版本欄位？哪些機器安全功能必須留在本地？
5. Why can a correct G-code program still cut the wrong feature? / G-code 正確時，為何仍可能加工錯誤特徵？
6. How should a PLC behave when a part-present sensor disagrees with the robot’s gripper state? / 有料感測器與機械人夾爪狀態不一致時，PLC 應如何反應？
7. What data would you need to tell tool wear from fixture movement or measurement noise? / 需要哪些資料才能區分刀具磨耗、夾具移位與量測雜訊？
8. How do ISO 10218-1:2025 and ISO 10218-2:2025 divide robot-product and application/cell safety concerns? / ISO 10218-1:2025 與 ISO 10218-2:2025 如何區分機器人本體與應用／單元安全？
9. How can finite-capacity scheduling handle one shared tool, two due dates and a machine outage without hiding the trade-off? / 有共用刀具、兩個交期及機台停機時，有限產能排程如何呈現取捨？
10. For the warehouse demo, what is the minimum evidence that proves a tote was delivered to the correct station with the correct job identity? / 倉庫 demo 至少要保存甚麼證據，才能證明周轉箱送達正確工站且工單身分正確？

## 5DD — five deep dives / 五個深入主題

### 1. From CAD to a controlled manufacturing definition / 從 CAD 到受控製造定義

**EN.** CAD geometry alone is not a complete production instruction. A manufacturable definition also needs material, tolerances, datum scheme, surface requirements and revision status. Process planning maps those requirements to operations, resources and inspection points. CAM then uses geometry plus setup and tool data to calculate motion. Before release, verify units, work coordinate system, tool numbers, stock, collision envelope and postprocessor. A signed-off digital thread connects the released product and route to the exact executable program.

**中.** CAD 幾何本身不是完整生產指令。可製造定義還要包含材料、公差、基準方案、表面要求與版本狀態。製程規劃把要求映射到工序、資源與檢驗點。CAM 再結合幾何、裝夾與刀具資料計算運動。發布前核對單位、工件座標系、刀具號、毛坯、碰撞包絡及後處理器。受控數位主線把已發布產品與路線連到指定可執行程式。

### 2. NC/CNC motion is geometry plus machine context / NC/CNC 運動取決於幾何與機台脈絡

**EN.** A command such as `G01 X20 Y10 F200` specifies a linear move in a modal programming context; its meaning depends on active units, coordinate mode, work offset, tool length compensation and controller conventions. It is not a complete safe program. Simulation and prove-out must check the actual machine, stock, fixtures and tool. A feed of 200 mm/min is 3.33 mm/s; if the move length is 20 mm, ideal motion time is `20/3.33 = 6.0 s`, excluding acceleration and dwell.

**中.** `G01 X20 Y10 F200` 在模態程式脈絡下表示直線移動；實際含義取決於單位、座標模式、工件偏置、刀長補正及控制器慣例。它不是完整安全程式。模擬與試切要核對實際機台、毛坯、夾具與刀具。進給 200 mm/min 等於 3.33 mm/s；若路徑長 20 mm，理想運動時間為 `20/3.33 = 6.0 s`，不包括加減速與停留。

### 3. PLC sequence design makes failure states explicit / PLC 順序設計要明確表示故障狀態

**EN.** A useful sequence distinguishes idle, request, permissive check, action, confirmation, completion and fault. A command should not be mistaken for evidence that motion occurred: require a sensor or controller acknowledgement with a timeout. On timeout, inhibit the next hazardous action, preserve the job identity and request a defined recovery. Interlocks must be designed and validated for the actual risk; ordinary sequence logic is not a substitute for safety-rated control.

**中.** 可用的順序要分清待機、請求、許可檢查、動作、確認、完成與故障。發出命令不等於動作已發生：必須等待感測器或控制器回報，並設定逾時。逾時後禁止下一個危險動作，保留工單身分並進入指定復原流程。互鎖須按實際風險設計與驗證；一般順序邏輯不能代替安全額定控制。

### 4. Scheduling uses constraints, not just a priority list / 排程要處理限制，不只是排序

**EN.** A dispatch rule such as earliest due date is easy to explain but may ignore sequence-dependent setup, shared tools, alternate machines and outages. For a small shop, represent each operation with processing time, precedence, eligible machines and resource needs. Compare schedules using completion time, lateness and work-in-process. Report assumptions. A schedule is a decision aid; it must be updated when actual completion or equipment state changes.

**中.** 最早交期優先等派工規則容易解釋，卻可能忽略依序而變的換線、共用刀具、替代機台與停機。小型工場可為每工序記錄加工時間、先後關係、可用機台及資源需求。以完工時間、延遲及在製品比較方案，並公布假設。排程是決策輔助；實際完工或設備狀態改變時必須更新。

### 5. Quality assurance is a feedback loop with a defined reaction / 品質保證是帶明確反應的回饋迴路

**EN.** A control chart distinguishes routine process variation from signals that merit investigation; it does not itself prove a part conforms to specification. For a measured dimension, state the instrument resolution and calibration status, sampling plan, limits and disposition. Keep the result linked to lot, operation, machine and program revision. If a point exceeds a control limit, contain suspect output first, then investigate causes such as tool wear, fixture shift, material lot or measurement system.

**中.** 管制圖用來區分一般製程變異與值得調查的訊號；它本身不能證明零件符合規格。量測尺寸時要說明儀器解析度與校正狀態、抽樣計畫、界限及處置方式。結果應連到批次、工序、機台與程式版本。數據超出管制界限時，先隔離可疑產品，再調查刀具磨耗、夾具移位、材料批次或量測系統等原因。

## 10SL — worked solutions with runnable Python / 十題解答與可執行 Python

以下每題均可獨立複製執行，僅使用 Python 3 標準函式庫。數值是明示的教學假設，不是特定工廠的實測資料。

### SL1. Theoretical bottleneck throughput / 理論瓶頸產能

**Question.** Stations require 40, 55 and 35 s/part. Find the ideal line upper bound.

**解.** 瓶頸週期為 55 s，故 `3600/55 = 65.45 件/小時`。實際產量還會受停機、缺料與良率影響。

```python
cycle_s = [40, 55, 35]
rate_per_hour = 3600 / max(cycle_s)
print(f"{rate_per_hour:.2f} parts/h")
```

### SL2. Takt time and required parallel machines / 節拍與所需並聯機台

**Question.** Net available time is 7.5 h/day and demand is 450 good parts/day. A process takes 70 s/part and has 90% availability. Estimate the integer number of parallel machines from effective capacity.

**解.** 可用秒數為 27,000 s/day；需求節拍為 60 s/件。每台有效能力 `27000 × 0.90 / 70 = 347.14` 件/日，至少需 `ceil(450/347.14)=2` 台。這是容量初估，還須檢查良率與排隊。

```python
import math
available_s = 7.5 * 3600
demand = 450
process_s = 70
availability = 0.90
takt_s = available_s / demand
per_machine = available_s * availability / process_s
machines = math.ceil(demand / per_machine)
print(f"takt={takt_s:.1f}s, per_machine={per_machine:.1f}/day, machines={machines}")
```

### SL3. Good output after yield / 良率修正後的良品產出

**Question.** Compare 100 units/h at 98% yield with 72 units/h at 99% yield.

**解.** A 為 98 良品/小時，B 為 71.28 良品/小時。比較尚未納入切換與成本。

```python
options = {"dedicated line": (100, 0.98), "flexible cell": (72, 0.99)}
for name, (gross, yield_rate) in options.items():
    print(f"{name}: {gross * yield_rate:.2f} good parts/h")
```

### SL4. Unit conversion for feed / 進給單位換算

**Question.** A feed command is 200 mm/min. Find mm/s and ideal time for a 20 mm path.

**解.** 進給為 3.333 mm/s，理想移動時間為 6 s。控制器加減速會增加實際時間。

```python
feed_mm_min = 200
path_mm = 20
feed_mm_s = feed_mm_min / 60
time_s = path_mm / feed_mm_s
print(f"feed={feed_mm_s:.3f} mm/s, ideal_time={time_s:.2f} s")
```

### SL5. Coordinate-frame composition / 座標框架合成

**Question.** A fixture origin is translated +100 mm in X from machine origin. A feature lies +20 mm in fixture X. Find its machine X coordinate.

**解.** 對純平移且軸平行的情況，`x_machine = 100 + 20 = 120 mm`。旋轉或軸不平行時應使用齊次變換矩陣，不能只相加座標。

```python
machine_to_fixture_origin_mm = 100.0
feature_in_fixture_mm = 20.0
feature_machine_mm = machine_to_fixture_origin_mm + feature_in_fixture_mm
print(f"feature machine X = {feature_machine_mm:.1f} mm")
```

### SL6. PLC acknowledgement timeout / PLC 回報逾時

**Question.** A robot command gets no completion acknowledgement within 2.0 s. Define a safe sequence result.

**解.** 逾時應停在故障狀態、禁止後續搬運步驟並保留工單；復歸需依經驗證的安全程序執行。以下程式只示範一般狀態邏輯，並非安全 PLC 程式。

```python
def next_state(acknowledged: bool, elapsed_s: float, timeout_s: float = 2.0) -> str:
    if acknowledged:
        return "COMPLETE"
    if elapsed_s >= timeout_s:
        return "FAULT_HOLD"
    return "WAIT_ACK"

print(next_state(False, 2.1))
```

### SL7. First-order tool-wear compensation / 一階刀具磨耗補正

**Question.** A feature drifts from nominal 10.000 mm to 10.080 mm. If measured part size increases 1:1 with radial offset, calculate a first-order offset correction.

**解.** 尺寸偏差 +0.080 mm，依假設補正 −0.080 mm。實務上先確認量測與補正方向，再以試件驗證靈敏度；此例不應直接套用於實機。

```python
nominal_mm = 10.000
measured_mm = 10.080
sensitivity = 1.0
correction_mm = -(measured_mm - nominal_mm) / sensitivity
print(f"first-order offset correction = {correction_mm:.3f} mm")
```

### SL8. Earliest-due-date sequencing / 最早交期排序

**Question.** One machine has three independent jobs with due times at hours 8, 5 and 7. Apply earliest-due-date order and calculate completion times, assuming processing times 2, 3 and 1 h respectively.

**解.** 依交期排序為 B、C、A；完工時間為 3、4、6 h。這只適用於本題單機、無先後限制的簡化情況。

```python
jobs = [("A", 2, 8), ("B", 3, 5), ("C", 1, 7)]  # name, processing h, due h
clock = 0
for name, processing, due in sorted(jobs, key=lambda job: job[2]):
    clock += processing
    print(f"{name}: completion={clock}h, due={due}h, lateness={max(0, clock-due)}h")
```

### SL9. Defect rate and sample evidence / 缺陷率與樣本證據

**Question.** Eight defects occur in 400 inspected units. Calculate the observed defect fraction and DPM (defects per million opportunities, assuming one opportunity per unit).

**解.** 觀察缺陷率為 2%，即 20,000 DPM。這是樣本描述，不代表製程長期能力已獲證明。

```python
defects = 8
units = 400
fraction = defects / units
dpm = fraction * 1_000_000
print(f"defect_fraction={fraction:.3%}, DPM={dpm:.0f}")
```

### SL10. Job traceability completeness / 工單追溯完整性

**Question.** Check that a production record has a job ID, product revision, route revision, NC program revision, machine ID and inspection result.

**解.** 只有所有關鍵欄位均存在才標為完整；實際資料模型還須驗證格式、核准狀態及時間戳。

```python
record = {
    "job_id": "WO-2048",
    "product_rev": "C",
    "route_rev": "2",
    "nc_program_rev": "7",
    "machine_id": "CNC-03",
    "inspection_pass": True,
}
required = {"job_id", "product_rev", "route_rev", "nc_program_rev", "machine_id", "inspection_pass"}
missing = required - record.keys()
print("COMPLETE" if not missing else f"INCOMPLETE: {sorted(missing)}")
```

## 5MR — five course-specific diagrams / 五張本課專屬圖

### MR1. Product-to-production digital thread / 產品到生產的數位主線

```mermaid
flowchart LR
    CAD[CAD product definition] --> CAPP[Process plan / CAPP]
    CAPP --> CAM[CAM toolpath]
    CAM --> REV[Approved NC revision]
    REV --> CNC[CNC machine]
    MES[MES work order and identity] --> CNC
    MES --> PLC[PLC cell sequence]
    PLC --> ROBOT[Robot handling]
    CNC --> INSPECT[Inspection result]
    ROBOT --> INSPECT
    INSPECT --> QMS[Quality record]
    QMS --> CAPP
    QMS --> MES
```

### MR2. Bottleneck and throughput reasoning / 瓶頸與產能推理

```mermaid
flowchart TD
    A[Measure each station cycle time] --> B{Find maximum cycle time}
    B --> C[Compute ideal cap = 3600 / bottleneck seconds]
    C --> D[Measure downtime, starvation and blocking]
    D --> E[Estimate realized output and good yield]
    E --> F{Does observed queue stay upstream?}
    F -->|Yes| G[Validate bottleneck hypothesis]
    F -->|No| H[Check variability, downtime and downstream constraint]
    G --> I[Improve constraint and remeasure]
    H --> I
```

### MR3. CNC release gate / CNC 程式發布關卡

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Simulated: Toolpath generated
    Simulated --> Reviewed: Units, offsets, tools checked
    Reviewed --> ProvedOut: Setup and safe dry run approved
    ProvedOut --> Released: Revision authorized
    Released --> InProduction: MES selects matching job revision
    InProduction --> Quarantined: Mismatch or abnormal result
    Quarantined --> Draft: Corrective change creates new revision
```

### MR4. PLC-managed robot handoff / PLC 管理的機械人交接

```mermaid
sequenceDiagram
    participant MES
    participant PLC
    participant Robot
    participant Sensor
    MES->>PLC: Job ID, station, approved recipe
    PLC->>PLC: Check permissives and cell state
    PLC->>Robot: Pick request with part identity
    Robot->>Sensor: Execute pick and verify grip
    Sensor-->>PLC: Part-present and grip confirmation
    alt Confirmed before timeout
        PLC-->>MES: Handoff complete with job ID
    else Missing or inconsistent confirmation
        PLC->>PLC: Hold sequence and latch fault
        PLC-->>MES: Exception with job ID and fault code
    end
```

### MR5. Quality containment and feedback / 品質隔離與回饋

```mermaid
flowchart LR
    OP[Operation produces part] --> MEAS[Measure defined characteristic]
    MEAS --> CHECK{Within control and spec rules?}
    CHECK -->|Yes| RELEASE[Release lot status]
    CHECK -->|No| HOLD[Contain suspect units]
    HOLD --> TRACE[Trace lot, machine, tool and program revision]
    TRACE --> CAUSE[Investigate process and measurement system]
    CAUSE --> CHANGE[Approved corrective action]
    CHANGE --> VERIFY[Trial run and verification sample]
    VERIFY --> OP
```

## Warehouse demo integration exercise / 倉庫 demo 整合練習

Treat the demo as a single material-handling cell feeding two workstations. Define a job record with `job_id`, `tote_id`, `destination`, `product_rev` and `status`. The state sequence is `RECEIVED → QUEUED → RESERVED → IN_TRANSIT → DELIVERED`; a sensor mismatch or timeout transitions to `EXCEPTION_HOLD`. Every transition should carry a timestamp and event reason.

把 demo 設定為向兩個工站供料的單一搬運單元。工單記錄包括 `job_id`、`tote_id`、`destination`、`product_rev` 及 `status`。狀態依序為 `RECEIVED → QUEUED → RESERVED → IN_TRANSIT → DELIVERED`；感測不一致或逾時轉入 `EXCEPTION_HOLD`。每次轉換都記錄時間戳與事件原因。

**Deliverables / 交付物：** (1) one-page system boundary and material/information-flow map; (2) interface field list for MES-to-cell job release and cell-to-MES completion; (3) PLC state diagram with timeout and recovery; (4) capacity calculation using measured demo cycle times; (5) traceability test with at least 10 simulated jobs, including one sensor failure; and (6) a short risk review identifying safeguarding, emergency-stop and maintenance-access questions for a qualified integrator. Do not claim industrial safety certification from a desktop demo.

**Acceptance checks / 驗收：** Every simulated tote retains one job identity from reservation through delivery. A stale or mismatched revision is rejected. A missing acknowledgement cannot silently advance the sequence. Calculated capacity states its units and assumptions. The report distinguishes measured values from design targets.

## Suggested 24-week placement / 建議 24 週安排

This guide belongs to **Phase 4 integration and FYP**; the weeks below are a suggested local study sequence, not official CUHK teaching-week numbers.

| Bootcamp week | Focus and evidence / 主題與證據 |
|---|---|
| 19 | CIM boundary, product/material/information flow; draw MR1. |
| 20 | Concurrent engineering, CAD/CAPP/CAM handoff; define a part and route. |
| 21 | CNC coordinates, tooling, feeds and simulation; complete SL4–SL5. |
| 22 | PLC sequence, sensors and exceptions; implement a simulated state machine. |
| 23 | Scheduling, bottleneck and quality; complete SL1–SL3 and SL8–SL9. |
| 24 | Integrate warehouse demo, traceability, risk review and final report; complete acceptance checks. |

## References

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK Mechanical and Automation Engineering course descriptions"
[2]: https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=821138 "NIST Systems Integration for Manufacturing Applications Technical Program Plan"
[3]: https://www.iso.org/standard/73933.html "ISO 10218-1:2025 Robotics Safety Requirements Part 1"
[4]: https://www.iso.org/standard/73934.html "ISO 10218-2:2025 Robotics Safety Requirements Part 2"
[5]: https://search.library.wisc.edu/catalog/999693947402121 "University of Wisconsin-Madison Libraries catalog for Harrington CIM"
[6]: https://northriverpress.com/30th-anniversary-edition-of-the-goal-published/ "North River Press on the first publication of The Goal"
