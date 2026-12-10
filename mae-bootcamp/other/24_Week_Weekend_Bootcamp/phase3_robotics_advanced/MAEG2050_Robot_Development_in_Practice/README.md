# MAEG2050 Robot Development in Practice

**Phase 3｜24-Week Weekend Bootcamp｜機械人實作與系統整合**

本指南處理從零件到可重複展示的機械人系統工程。完成後，學員能定義可測需求、建立接口契約、分階段 bring-up、記錄實驗配置、定位跨領域故障，並以需求與使用情境驗證整機。此處的 MAEG2050 是本 bootcamp 索引標題；本頁不聲稱它是 CUHK 官方課程大綱。

## 學習成果與實作範圍

完成課程後，你應能：

1. 把「機械臂要夾起物件」改寫成可量度的需求，例如在指定負載及工作空間內完成 9/10 次抓取。
2. 對機械、電源、感測器、韌體與上層行為之間的接口列出方向、單位、時序、容差、失效狀態與負責人。
3. 依安全的能量與依賴次序進行通電及功能 bring-up，保留可追溯的測試證據。
4. 區分 verification（是否符合規格）與 validation（是否解決使用者任務）。NASA 系統工程手冊如此區分兩者。[1]
5. 使用故障假設、最小重現測試與版本紀錄，找出整合缺陷並判斷修復是否引入回歸。
6. 對 3R 機械臂與軟夾爪交付一份可重跑、可審查的示範包。

**建議先備：**基本工程力學、電路與 Python；熟悉 ROS 2 有幫助，但下列實驗只依賴 Python 標準函式庫。測試機械人時先卸除負載、設定急停、限制速度，並由人員監督；這些課堂練習不是安全認證或工業風險評估。

## 1. 五個核心心智模型（5MM）

### MM1 — 需求是可判定的預測

需求應指出條件、可觀察量和通過門檻。令一次任務成功為 Bernoulli 變數，執行 `n` 次成功 `k` 次，觀察成功率為 `p̂ = k/n`。若抓取 10 次成功 9 次，`p̂ = 0.90`；這只描述該批樣本，不能單獨證明所有情境的成功率至少 90%。需同時記錄物件、姿態、速度與試次數。NASA 將 verification 定義為證明符合需求，validation 則檢查預定用途與環境是否合適。[1]

### MM2 — 接口是可測試的契約

接口至少描述訊號/實體、方向、單位、量程、更新率、容差、連接器及失效行為。以 12 V 電源為例，若負載電流為 2.0 A，輸入功率 `P=VI=12×2=24 W`；線材、驅動器與電源須按峰值而非僅平均值核對。電機接口還包括軸鍵、安裝基準、扭矩方向與限位。Brooks 於 1985 年指出，多部件系統建造時必須關注接口；其分層行為架構把功能以可增量組合的行為層實作。[2]

### MM3 — 逐層增加能量與複雜度

依序驗證無電機械自由度、電源/急停、單一感測器、單一致動器、低階閉迴路、整體行為。一次只引入一個新變因，失敗時便能縮小假設空間。ROS 2 managed lifecycle 把節點生命週期分為受管理狀態與轉換，適合把資源設定、啟用、停用及清理明確化。[3]

### MM4 — 測試金字塔不等於「模擬就夠」

單元與模擬測試便宜且可重複，台架及整機測試則暴露摩擦、背隙、線材、供電跌落與環境光等真實效應。以 3R 臂的末端位置為例，仿真可檢查運動學方程，實機還要量測零位偏差與負載撓度。測試層級應互補，而非互相取代；NASA 的整合流程要求按計劃執行組裝、整合、驗證與確認。[1]

### MM5 — 可重現性需要配置基線

每次 run 綁定硬體修訂、韌體 commit、參數、校準、測試場景和結果。資料應能回答「哪個版本在甚麼條件下產生這個結果」。例如把配置雜湊寫入 CSV；沒有基線的「昨天有成功」無法作有效比較。NASA 手冊指出，基線及配置控制可降低後續修改造成的成本與性能問題。[1]

## 2. 三個根本分歧（3DG）

### DG1 — 模擬優先還是實機優先？

**模擬優先：**安全、快速、可重複，適合驗證幾何、狀態邏輯及邊界案例。**實機優先：**早些揭露摩擦、電磁干擾、電池內阻與接頭鬆脫等模型外效應。**判斷：**對高能量或昂貴硬體，先在模擬和限能台架排除可預見問題，再用受控實機測試驗證模型假設。模擬通過不構成實機安全證據。NASA V&V 以規格和預定操作情境分別安排驗證與確認。[1]

### DG2 — 模組化接口還是緊密整合？

**穩定接口、分組測試：**可並行開發，也能用 mock 隔離故障。**緊密整合、共同調參：**對低延遲控制與機電耦合問題較直接，避免抽象層遮蔽真實限制。**判斷：**先定義最小必要接口，對有明顯耦合的力控、夾爪接觸與柔順控制保留跨層聯調。Brooks 1985 的行為層架構展示另一種拆分方式，不代表任何單一架構適合所有機械人。[2]

### DG3 — 自製還是採購現成模組？

**自製：**可針對重量、工作空間或成本最佳化，但設計、測試及維修責任全由團隊承擔。**現成品：**縮短整合時間，通常有既定規格，但可能帶來封閉韌體、交期及接口限制。**判斷：**若差異化不在該模組，先採購並驗證規格；若接口或性能直接決定研究問題，再自製。選擇以總風險和可測性比較，不能只比較單價。

## 3. 十個深度問題（10Q）

1. 「抓取成功」需要列出哪些條件，才能成為可驗收需求？
2. 為甚麼「軟件啟動正常」不足以證明急停功能正常？
3. 若編碼器讀值跳動，如何區分機械鬆動、供電噪聲與解碼錯誤？
4. verification 與 validation 各自需要甚麼測試證據？
5. 同一程式昨天成功、今天失敗，應先比較哪些配置欄位？
6. 哪些故障可以在 mock 測試發現，哪些必須上台架或整機？
7. 對 3R 臂與軟夾爪，如何定義可量測的接口契約？
8. 甚麼證據足以支持「換新感測器」而非「重做校準」？
9. 若模組單獨通過但系統失敗，怎樣用分割測試定位交界？
10. 哪個接口最可能令你的示範失敗？你要在何時、用甚麼試驗降低該風險？

## 4. 五個深度拆解（5DD）

### DD1 — 需求、verification 與 validation

**English.** Verification asks whether the built item satisfies an approved requirement. Validation asks whether the item serves the intended user need in its intended context. For a gripper, “close within 0.8 s” is verifiable with a timed test; “securely handles the target parcel” requires a representative parcel, approach pose, payload, and success criterion. Keep separate evidence because a fast-closing gripper can still fail the real task. NASA explicitly distinguishes compliance with “shall” requirements from suitability for intended use.[1]

**中文。** Verification（驗證）問成品是否符合已批准的需求；validation（確認）問產品是否在預定情境解決使用者需要。對夾爪而言，「0.8 秒內閉合」可用計時測試驗證；「穩妥處理目標包裹」則須指定代表性包裹、接近姿態、負載和成功門檻。兩種證據要分開保存，因為閉合很快仍可能抓不住實際物件。[1]

### DD2 — 接口與故障傳播

**English.** An interface defect is often a mismatch of assumptions: one module reports millimetres while another assumes metres, or the motor controller interprets positive torque in the opposite direction. A contract test should check units, valid range, timing, connector pinout, startup value, timeout response, and error state. In a hybrid 3R arm, the gripper command must also state whether position means finger opening, motor angle, or normalized command. Brooks’s discussion of multi-part systems emphasizes interfaces as a design concern; the lesson is to make assumptions inspectable, not to adopt one architecture blindly.[2]

**中文。** 接口故障常源於假設不一致：一個模組輸出毫米，另一個卻按米解讀；或電機控制器把正扭矩定義成相反方向。接口測試要核對單位、有效範圍、時序、腳位、啟動值、逾時反應和錯誤狀態。混合式 3R 臂的夾爪命令還須說明位置代表手指開度、馬達角度，還是正規化指令。Brooks 對多部件系統提出接口關注；實務重點是令假設可檢查，而非盲目套用某架構。[2]

### DD3 — 分層 bring-up 與安全停機

**English.** Bring-up is a sequence of evidence gates, not a single power-on event. Start with a mechanically safe configuration; verify supply polarity and emergency stop; then test one sensor and one actuator at bounded speed. Add feedback loops only after open-loop direction and limits are understood. A safe stop must be tested under the relevant fault, such as communication loss, rather than inferred from a software status light. NIST’s 2015 task-based study treats collaborative robot safety as a task-specific risk assessment involving tooling and expected contact, so a generic “cobot” label is not a substitute for task analysis.[4]

**中文。** Bring-up 是逐關取得證據，不是一次按下電源。先確保機械狀態安全，再確認電源極性與急停，然後以受限速度測一個感測器和一個致動器。只有在開迴路方向及行程界限已確認後才加入回授。安全停機要在相關故障下實測，例如通訊中斷；不能由軟件狀態燈推斷。NIST 的 2015 年研究按任務評估協作機械人風險，納入工具及預期接觸；「協作機械人」名稱不能代替任務分析。[4]

### DD4 — 診斷與可重現實驗

**English.** Debugging should reduce uncertainty with discriminating tests. If an encoder count is noisy, log raw counts, supply voltage, motor command, timestamp, and mechanical load. Change one factor at a time when practical. Preserve the failing case before altering wiring or parameters. A run record should include hardware and software revisions, calibration, ambient conditions, trial definition, and outcome. This turns a subjective symptom into a comparison that another engineer can repeat.

**中文。** 除錯要用能區分假設的測試降低不確定性。若編碼器計數跳動，記錄原始計數、供電電壓、馬達命令、時間戳及機械負載。可行時一次只改一個因素。改線或改參數前，先保存失敗現場。每次 run 記錄硬件和軟件修訂、校準、環境、試次定義及結果，才能讓另一位工程師重現比較。

### DD5 — 從單體成功到整體交付

**English.** A demo is a system-level claim. The acceptance test must include setup, operator actions, payload, workspace, number of trials, pass threshold, and recovery behavior after a fault. Record both failures and successful runs. Brooks’s 1985 layered controller illustrates incremental competence: lower-level behavior remains active while higher-level behaviors are added. For a course prototype, the corresponding practice is to preserve a known-good baseline and add one capability at a time, while still testing end-to-end behavior.[2]

**中文。** 示範其實是對整個系統作出主張。驗收測試要列明架設方式、操作員動作、負載、工作空間、試次數、通過門檻及故障後恢復方式。成功和失敗都要記錄。Brooks 於 1985 年的分層控制器以漸進方式增加能力，較低層行為在加入較高層後仍可運作。課程原型可採取相應做法：保留已知可用基線，每次只加一項能力，同時測試端到端行為。[2]

## 5. 十個 worked solutions（10SL）

每題均含計算或可執行 Python。例子數值是教學假設，不是任何特定設備額定值。執行程式須使用限能、受監督的台架；程式本身不直接控制硬件。

### SL1 — 從任務寫出通過率

需求：10 次指定物件抓取至少 9 次成功。`p̂=9/10=0.90`。這是觀察值；正式驗收仍須固定物件、姿態、負載和成功定義。

```python
trials = 10
successes = 9
rate = successes / trials
print(f"observed success rate = {rate:.2f}")
assert rate >= 0.90
```

### SL2 — 估算直流負載輸入功率

供電 12 V、電流 2.0 A 時，`P=VI=24 W`。須另查電源瞬態及熱額定，不能把平均計算值當成峰值設計值。

```python
voltage_v, current_a = 12.0, 2.0
power_w = voltage_v * current_a
print(f"input power = {power_w:.1f} W")
assert power_w == 24.0
```

### SL3 — 用 3R 平面臂算末端位置

平面三連桿長度 `L=(0.30, 0.25, 0.10) m`，角度 `q=(30°, -20°, 45°)`。末端座標為逐節累加角度後各桿向量之和。

```python
import math
L = (0.30, 0.25, 0.10)
q_deg = (30.0, -20.0, 45.0)
a = 0.0
x = y = 0.0
for length, deg in zip(L, q_deg):
    a += math.radians(deg)
    x += length * math.cos(a)
    y += length * math.sin(a)
print(f"x={x:.4f} m, y={y:.4f} m")
assert 0.45 < x < 0.60 and 0.25 < y < 0.30
```

### SL4 — 檢查取樣頻率與週期

感測器以 50 Hz 更新，週期 `T=1/f=0.020 s=20 ms`。逾時門檻應考慮抖動與允許延遲，不能只設為恰好一個週期。

```python
frequency_hz = 50.0
period_s = 1.0 / frequency_hz
print(f"period = {period_s * 1000:.1f} ms")
assert abs(period_s - 0.020) < 1e-12
```

### SL5 — 確認量測容差

位置需求為 `100 ± 2 mm`。讀值 101.4 mm 在範圍 `[98,102] mm` 內，通過此項 verification，但不證明任務有效。

```python
reading_mm = 101.4
lower_mm, upper_mm = 98.0, 102.0
passed = lower_mm <= reading_mm <= upper_mm
print("PASS" if passed else "FAIL")
assert passed
```

### SL6 — 定位接口單位錯誤

模組 A 發送 `250 mm`，模組 B 把數值當成米，造成 250 m 指令。契約轉換應明確處理單位。

```python
position_mm = 250.0
position_m = position_mm / 1000.0
print(f"command = {position_m:.3f} m")
assert position_m == 0.25
```

### SL7 — 估算重複測試時間

每次動作 4.0 s，復位 6.0 s，共測 12 次；預估 `12×(4+6)=120 s`，不含記錄及人工檢查時間。

```python
trials, motion_s, reset_s = 12, 4.0, 6.0
planned_s = trials * (motion_s + reset_s)
print(f"planned cycle time = {planned_s:.0f} s")
assert planned_s == 120.0
```

### SL8 — 對感測器資料做範圍檢查

若量程是 0–1000 mm，讀到 1200 mm 應標為無效，不可直接送入控制器。

```python
def valid_range(value_mm, low=0.0, high=1000.0):
    return low <= value_mm <= high
value = 1200.0
print("valid" if valid_range(value) else "reject")
assert not valid_range(value)
```

### SL9 — 記錄可追溯 run 記錄

run ID 要能連到版本、參數、環境與結果。此示例以標準庫 JSON 輸出，便於納入版本管理或實驗檔案。

```python
import json
run = {
    "run_id": "arm-grip-001",
    "hardware_rev": "A",
    "firmware_commit": "demo-01",
    "payload_g": 120,
    "success": True,
}
text = json.dumps(run, sort_keys=True)
print(text)
assert json.loads(text)["payload_g"] == 120
```

### SL10 — 以故障注入驗證逾時安全狀態

假設命令每 100 ms 更新，連續 300 ms 未更新則進入停止狀態。這只是軟件邏輯測試；真實急停與能量隔離仍需硬件測試。

```python
def command_state(age_ms, timeout_ms=300):
    return "STOP" if age_ms >= timeout_ms else "RUN"
assert command_state(299) == "RUN"
assert command_state(300) == "STOP"
print("timeout transition checks passed")
```

## 6. 五張課程專屬圖（5MR）

### MR1 — 從需求到驗收的證據鏈

```mermaid
flowchart LR
    Need[使用者任務] --> Req[可量度需求]
    Req --> Interface[接口契約]
    Interface --> Build[分層實作]
    Build --> Verify[Verification：符合規格？]
    Verify -->|通過| Validate[Validation：任務有效？]
    Verify -->|失敗| Fix[故障定位與修正]
    Fix --> Build
    Validate -->|不合用| Need
    Validate -->|合用| Release[凍結配置並交付證據]
```

### MR2 — 3R 臂與軟夾爪接口圖

```mermaid
flowchart LR
    Planner[任務規劃器\n目標姿態] -->|q1 q2 q3, rad| Controller[關節控制器]
    Controller -->|限速命令| Drivers[馬達驅動器]
    Drivers -->|扭矩| Arm[3R 機械臂]
    Encoder[關節編碼器] -->|角度, rad| Controller
    Controller -->|開度/力上限| Gripper[軟夾爪]
    Contact[接觸/壓力感測] -->|量測與有效旗標| Controller
    EStop[急停與電源隔離] -.->|獨立安全鏈| Drivers
```

### MR3 — 受控 bring-up 狀態機

```mermaid
stateDiagram-v2
    [*] --> MechanicalCheck
    MechanicalCheck --> PowerCheck: 固定/手動行程檢查通過
    PowerCheck --> SensorCheck: 極性/急停/電壓通過
    SensorCheck --> ActuatorCheck: 單一感測器合理
    ActuatorCheck --> LowLevelLoop: 限速方向與限位正確
    LowLevelLoop --> IntegratedTest: 閉迴路測試通過
    IntegratedTest --> DemoReady: 端到端驗收通過
    PowerCheck --> FaultSafe: 異常
    SensorCheck --> FaultSafe: 異常
    ActuatorCheck --> FaultSafe: 異常
    LowLevelLoop --> FaultSafe: 異常
    IntegratedTest --> FaultSafe: 異常
    FaultSafe --> MechanicalCheck: 解除故障並重新檢查
```

### MR4 — 由故障症狀到可區分測試

```mermaid
flowchart TD
    Symptom[末端位置偏差] --> Repro[固定姿態/負載重現]
    Repro --> Log[記錄命令/編碼器/電壓/時間戳]
    Log --> Split{偏差來源假設}
    Split -->|空載也偏| Zero[檢查零位與單位轉換]
    Split -->|負載才偏| Mech[檢查背隙/撓度/夾持]
    Split -->|時間間歇跳變| Elec[檢查接頭/供電/訊號噪聲]
    Zero --> Retest[只改一項並重跑基線測試]
    Mech --> Retest
    Elec --> Retest
    Retest -->|改善且無回歸| Record[記錄根因與版本]
    Retest -->|仍失敗| Split
```

### MR5 — 實驗資料與配置追溯

```mermaid
sequenceDiagram
    participant Op as 操作員
    participant Config as 配置紀錄
    participant Robot as 機械人
    participant Log as 測試日誌
    Op->>Config: 記錄硬件/韌體/參數/校準
    Config-->>Op: 建立 run ID
    Op->>Robot: 執行指定場景與試次
    Robot-->>Log: 回報感測/命令/故障時間戳
    Op->>Log: 記錄負載、環境、成功判準
    Log-->>Config: 綁定結果與配置雜湊
    Config-->>Op: 可重現的驗收證據包
```

## 7. 交付物與評分

### 交付物：3R 臂＋軟夾爪整合證據包

1. **需求與驗收表：**至少 5 條帶條件、量度、門檻的需求；其中至少 1 條是使用者任務層級 validation。
2. **接口契約：**標明機械基準、電源額定、訊號單位/方向、更新率、逾時行為及安全狀態。
3. **Bring-up 清單：**按 MR3 次序列出操作者、前置條件、通過證據與失敗處置。
4. **測試紀錄：**至少 10 次同一任務 run，保存配置修訂、校準、負載、結果及失敗觀察。
5. **故障報告：**描述一個重現的接口或整合問題、競爭假設、區分測試、根因證據與回歸測試。
6. **示範包：**啟動說明、操作步驟、限制、急停位置、影片或現場驗收結果。

**建議評分（100 分）：**需求與量度 20；接口與風險 20；測試設計及 V&V 證據 25；配置追溯與除錯 20；安全操作及示範可重現性 15。若急停未經測試、配置不可識別或只交成功片段，整體示範不得判為通過。

### 最小 run CSV 欄位

`run_id, timestamp_utc, hardware_rev, firmware_commit, parameter_hash, calibration_id, payload_g, scenario, trial, success, failure_code, notes`

可用 `python3 -m json.tool` 檢查 SL9 輸出；圖中 `\n` 是 Mermaid 標籤換行。急停、保護罩或安全額定元件必須按實際設備及適用標準另行驗證，課程清單不構成標準符合性聲明。[4]

## 參考資料

[1]: https://www.nasa.gov/wp-content/uploads/2018/09/nasa_systems_engineering_handbook_0.pdf "NASA Systems Engineering Handbook"
[2]: https://people.csail.mit.edu/brooks/papers/AIM-864.pdf "Rodney A. Brooks, A Robust Layered Control System for a Mobile Robot, 1985"
[3]: https://design.ros2.org/articles/node_lifecycle.html "ROS 2 Managed Nodes Design"
[4]: https://www.nist.gov/publications/characterizing-task-based-human-robot-collaboration-safety-manufacturing "Marvel, Falco, and Marstio, Characterizing Task-Based Human-Robot Collaboration Safety in Manufacturing, 2015"
