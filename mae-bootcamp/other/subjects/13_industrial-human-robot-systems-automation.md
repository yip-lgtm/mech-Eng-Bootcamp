# 13 Industrial Human-Robot Systems and Automation

## 課程用途與學習成果

本指南以工業人機協作（human–robot collaboration, HRC）為主題，循序連結機械臂運動、任務設計、功能安全、控制架構與產線整合。完成後，學習者應能以座標變換描述機器人末端姿態，估算節拍與工作站產能，區分協作操作模式，按任務辨識危害並提出可驗證的風險降低措施，最後以 ROS-Industrial 的分層方式規劃一個安全的示範單元。

本自學路線以 12 週安排：第 1–3 週建立 HRI、運動學及風險評估；第 4–8 週在模擬器（例如 Webots 或 ROS 2/Gazebo）建立人機共站任務與狀態機；第 9–12 週完成整合、驗證及技術報告。週次是建議進度，不代表某大學正式課程編號或學期安排。

## 範圍與安全底線

工業人機系統不等於「裝上安全皮膚的機器人」。安全取決於整個應用：機器人、工具、工件、速度、空間、操作流程、感測器、停止功能及維護方式都會改變風險。ISO 10218-1:2025 對工業機器人本體提出安全要求；ISO 10218-2:2025 處理應用與機器人單元整合。[1] [2] ISO/TS 15066:2016 補充協作式工業機器人系統的安全要求，ISO 網頁記載該版於 2022 年確認仍有效。[3]

協作操作常以安全額定監控停止（SSM）、手動引導（HG）、速度與分離監控（S S M，英文縮寫 SSM）及功率與力限制（PFL）分類。模式名稱本身不是安全證明；必須針對實際任務、工具與人體接觸情境完成風險評估及驗證。OSHA 技術手冊要求依工作任務辨識危害、記錄評估、落實保護措施並在現場確認措施有效。[4] 本指南的算例用於學習，不是完整風險評估，也不構成合規認證。

## 五個核心心智模型（5MM）

### 1. 任務先於設備

以「誰在何時做哪個動作」定義自動化需求，再選機器人。瓶頸可能是零件定位、換型、夾具等待或品質檢查，而非機械臂速度。任務分解（task decomposition）至少列出物料、工具、人的介入點、共享空間及異常復原。Marvel、Falco 與 Marstio（2015）提出以任務為基礎描述製造業人機協作安全的方法，將工具、接觸性質與接觸時間納入設計階段評估。[5]

### 2. 運動學連接座標，不保證可達

對一個平面二連桿機械臂，末端位置為 $x=l_1\cos q_1+l_2\cos(q_1+q_2)$、$y=l_1\sin q_1+l_2\sin(q_1+q_2)$。若 $l_1=l_2=0.30\,\mathrm{m}$ 且 $q_1=0^\circ,q_2=90^\circ$，則 $(x,y)=(0.30,0.30)\,\mathrm{m}$。反向運動學另有關節限制、碰撞及奇異點問題；「幾何上到得了」不等於「工件姿態、安全距離與控制器限制都允許」。

### 3. 速度、距離與延遲共同決定安全裕度

在線性接近模型中，若人機相對接近速度為 $v_r$、感測與停止總延遲為 $T_r$，僅延遲期間的閉合距離已是 $d_r=v_rT_r$。例如 $v_r=1.6\,\mathrm{m/s}$、$T_r=0.12\,\mathrm{s}$，延遲距離為 $0.192\,\mathrm{m}$，尚未計入機器人制動距離、感測器誤差、人體伸展或安全裕度。實務的保護距離須依標準與系統實測計算，不能只套用此簡式。

### 4. 安全功能必須形成可測試的鏈

感測器看到人、控制器判斷距離、功能安全控制器發出停機、驅動器停止，這是一條端到端安全功能。每段的延遲、診斷覆蓋與失效行為都重要。普通 ROS 節點、網路訊息或視覺偵測器不可單獨當作安全額定保護裝置。ROS-Industrial 的定位是把 ROS 的高階感知與規劃連接工業硬體及控制器，不是取代工業控制器的低階可靠性與安全功能。[6]

### 5. 驗證的是整個工作循環

以名義狀態測試成功，不代表工作站安全或具生產力。測試要涵蓋上料、換型、卡料、工具故障、感測器遮蔽、急停、復歸、清潔及維護。產能也要以完整循環的限制工序計算。若取放、檢查、人的補料與等待總和大於機器人運動時間，單純提高機器人速度不會等比例提高產出。

## 三個設計分歧（3DG）

### 分歧一：隔離式高速單元，還是共享工作空間？

隔離式設計把人員排除在機器人危險區，常以圍籬、門鎖及安全停止管理；共享工作空間可以縮短搬運距離並支援人機互補，但增加感知、速度限制及任務變化的驗證負擔。合理選擇取決於產品變異、節拍、工件危害、維護頻率及風險評估，不是「協作機器人必定更安全」。ISO 10218-2:2025 的範圍涵蓋機器人應用及單元整合，說明安全問題不能只看本體。[2]

### 分歧二：用預先設計的安全程序，還是以即時感知適應？

固定軌跡較容易測試、重現與界定；視覺導引與即時規劃能處理多品種製造，卻引入感測不確定性、模型偏差及軟體狀態空間。ROS-Industrial 描述其軟體可支援感知、路徑規劃及跨硬體介面，同時將高階功能與工業控制器分層。[6] 對安全相關停止，適應性規劃必須受獨立且經驗證的安全層約束。

### 分歧三：以碰撞力限制為主，還是避免接觸為主？

PFL 允許在經評估的接觸條件下限制力量與壓力；SSM 則以保持分離距離避免接觸。PFL 對手工具協作有吸引力，但工具尖角、夾壓點及人體部位會改變傷害程度；SSM 仰賴偵測區域、停止距離與延遲。ISO/TS 15066:2016 涵蓋協作工業機器人系統，但模式選擇仍需依應用危害評估。[3] [4]

## 深度問題（10Q）

1. 描述工件上料任務時，為何要列出人的介入步驟，而不是只寫機器人軌跡？
2. 平面二連桿在 $q_2=0$ 附近的雅可比矩陣有何特性？對末端速度控制有何影響？
3. 感測器週期 40 ms、控制器判斷 20 ms、停止輸出延遲 30 ms，$v_r=1.2\,\mathrm{m/s}$ 時延遲閉合距離是多少？尚缺哪些項目才能算保護距離？
4. 為何用「協作機器人」產品標籤不能代替應用風險評估？
5. 如何區分安全額定停止與一般軟體的暫停命令？
6. 一條線有 6 s 機器人取放、8 s 人工檢查及 2 s 交接，理想循環時間為何？哪一項是瓶頸？
7. 共享工位出現遮擋時，感測不確定性應如何影響安全狀態設計？
8. ROS-Industrial 在控制架構中適合負責什麼，不適合取代什麼？
9. 要驗證安全停止時間，應測試哪些負載、姿態與狀態？
10. 當換型頻率升高時，怎樣同時衡量彈性、換線時間與風險控制成本？

## 雙語深度解析（5DD）

### DD1 — 任務分析與人體工學

**English.** A collaborative task is defined by the work sequence and the human's role, not by the robot model. Map each step, hand-off, reach, grasp, and recovery action. This reveals pinch points and awkward postures that a robot-only trajectory misses. Marvel, Falco, and Marstio (2015) formalized a task-based safety perspective for manufacturing collaboration.[5]

**中文。** 協作任務由工作順序及人的角色定義，不由機器人型號定義。逐步記錄交接、伸手、抓取及故障復原，才能看到只檢視機器人軌跡時會漏掉的夾壓點與不良姿勢。Marvel、Falco 與 Marstio（2015）將任務式安全評估用於製造業人機協作。[5]

### DD2 — 運動學與奇異姿態

**English.** The manipulator Jacobian maps joint rates to end-effector velocity: $\dot{x}=J(q)\dot{q}$. Near a singular configuration, one Cartesian direction may require very large joint rates. The planner should identify singularity margins and enforce joint-rate and collision constraints rather than trusting a reachable pose alone.

**中文。** 機械臂雅可比矩陣把關節速度映射到末端速度：$\dot{x}=J(q)\dot{q}$。接近奇異姿態時，某一笛卡兒方向可能需要很大的關節速度。規劃器應檢查奇異裕度，並同時限制關節速度及碰撞，不能只確認目標點可達。

### DD3 — 安全距離與停止時間

**English.** A protective separation distance is not just robot speed multiplied by a guessed reaction time. It depends on human approach, robot stopping performance, sensor and controller delays, measurement uncertainty, and the safety architecture. Validate stopping time under the relevant payload and configuration. The simplified distance exercise below illustrates only delay travel, not a certified protective-distance calculation.[3] [4]

**中文。** 保護分離距離不能只用機器人速度乘上估計反應時間。它取決於人的接近速度、機器人制動性能、感測及控制延遲、量測不確定性與安全架構。須在相關負載及姿態下驗證停止時間。以下簡式只計算延遲期間的移動距離，不能代替標準要求的完整計算。[3] [4]

### DD4 — 安全與功能分層

**English.** High-level perception and task planning can improve flexibility, while safety functions need an independently validated path to the stop mechanism. ROS-Industrial explicitly combines ROS capabilities with the low-level reliability and safety of an industrial robot controller rather than replacing it.[6] This separation limits the consequences of a planner crash or stale network message.

**中文。** 高階感知與任務規劃可以提升彈性，安全功能則需要通往停止機構的獨立驗證路徑。ROS-Industrial 說明其設計是結合 ROS 能力與工業機器人控制器的低階可靠性及安全性，而非取代控制器。[6] 這種分層可降低規劃器故障或網路訊息過期造成的後果。

### DD5 — 自動化價值與工作設計

**English.** Automation changes the allocation of work; it does not eliminate system-level work. Loading, replenishment, quality decisions, exception handling, and maintenance remain part of the production process. Evaluate throughput, ergonomic exposure, recovery time, and operator workload together. A cycle-time improvement that increases unsafe reach-ins or recovery burden is not a successful design.

**中文。** 自動化改變工作分配，並不會消除系統層級的工作。上料、補料、品質判斷、異常處理及維護仍屬生產流程。應一併評估產能、人體工學暴露、復原時間及操作員負荷。若縮短節拍卻增加不安全伸手或復原負擔，便不是成功設計。

## Worked solutions and executable Python（10SL）

以下每題均附可用 Python 3 執行的計算片段。安全距離例子只展示算術，不是合規設計工具。

### SL1 — 二連桿正向運動學

給定 $l_1=l_2=0.30\,\mathrm{m}$、$q_1=0^\circ$、$q_2=90^\circ$，計算末端位置。答案為 $(0.30,0.30)\,\mathrm{m}$。

```python
import math
l1 = l2 = 0.30
q1, q2 = math.radians(0), math.radians(90)
x = l1*math.cos(q1) + l2*math.cos(q1+q2)
y = l1*math.sin(q1) + l2*math.sin(q1+q2)
print(f"x={x:.3f} m, y={y:.3f} m")
```

中文說明：先把角度轉成弧度，再按連桿向量相加。結果不含工具偏置及基座座標轉換。

### SL2 — 延遲閉合距離

題 3 的延遲總和為 $0.040+0.020+0.030=0.090\,\mathrm{s}$。若相對速度為 $1.2\,\mathrm{m/s}$，延遲期間距離為 $0.108\,\mathrm{m}$。

```python
sensor, controller, output = 0.040, 0.020, 0.030
relative_speed = 1.2
reaction = sensor + controller + output
delay_distance = relative_speed * reaction
print(f"reaction={reaction:.3f} s, distance={delay_distance:.3f} m")
```

中文說明：此值未納入制動距離及安全裕度，因此不能用來設定實際防護區。

### SL3 — 產線限制節拍

機器人取放 6 s、人工檢查 8 s、交接 2 s。若三者串行，循環時間為 16 s，理論產能為 $3600/16=225$ 件/小時。人工檢查是最長工序。

```python
steps = {"robot_pick_place": 6.0, "human_inspection": 8.0, "handoff": 2.0}
cycle_s = sum(steps.values())
print(f"cycle={cycle_s:.1f} s, theoretical={3600/cycle_s:.1f} parts/hour")
```

中文說明：實際產能還會受休息、故障、品質剔除及上游供料影響。流水平行作業時需按瓶頸站計算。

### SL4 — 由末端目標求二連桿肘角

用餘弦定理計算 $l_1=l_2=0.30\,\mathrm{m}$ 到目標 $(0.30,0.30)\,\mathrm{m}$ 的 $q_2$。結果有肘上、肘下兩個分支；此程式輸出其中一個正角解。

```python
import math
l1 = l2 = 0.30
x, y = 0.30, 0.30
c2 = (x*x + y*y - l1*l1 - l2*l2) / (2*l1*l2)
q2 = math.acos(max(-1.0, min(1.0, c2)))
q1 = math.atan2(y, x) - math.atan2(l2*math.sin(q2), l1+l2*math.cos(q2))
print(f"q1={math.degrees(q1):.1f} deg, q2={math.degrees(q2):.1f} deg")
```

中文說明：數值截斷避免浮點誤差使 `acos` 執行失敗。還須檢查關節界限與碰撞。

### SL5 — 估算安全停機測試樣本

若驗證計畫對每種組態測 5 次，分別考慮 3 種負載及 4 個姿態，最少有 60 個組態測試點（不含故障注入或統計擴充）。

```python
loads = 3
poses = 4
repeats = 5
print("minimum test points:", loads * poses * repeats)
```

中文說明：這是測試計畫規模算例，不表示 5 次足以滿足任何標準。測試方案須由風險、量測不確定度及適用標準決定。

### SL6 — 狀態機故障安全性

設計簡化狀態：`IDLE`、`RUN`、`PROTECTIVE_STOP`。在 `RUN` 偵測到保護區侵入必須轉停機狀態；感測器故障不得默認為無人。

```python
def transition(state, intrusion=False, sensor_ok=True, reset=False):
    if not sensor_ok:
        return "PROTECTIVE_STOP"
    if state == "RUN" and intrusion:
        return "PROTECTIVE_STOP"
    if state == "PROTECTIVE_STOP" and reset:
        return "IDLE"
    return state

assert transition("RUN", intrusion=True) == "PROTECTIVE_STOP"
assert transition("RUN", sensor_ok=False) == "PROTECTIVE_STOP"
assert transition("PROTECTIVE_STOP", reset=True) == "IDLE"
print("state-transition checks passed")
```

中文說明：此 Python 狀態機只是一般應用邏輯範例，不是安全控制器或安全認證程式。

### SL7 — 二連桿工作空間檢查

兩支長度各 0.30 m 的連桿，理想無障礙工作半徑介於 0 與 0.60 m。目標距離 0.70 m 超出可達範圍。

```python
import math
l1 = l2 = 0.30
x, y = 0.50, 0.20
r = math.hypot(x, y)
reachable = abs(l1-l2) <= r <= l1+l2
print(f"r={r:.3f} m, reachable={reachable}")
```

中文說明：幾何可達仍未考慮工作空間障礙、姿態、負載與關節限位。

### SL8 — 工具偏置的安全影響

若工具從法蘭向外伸出 0.12 m，機械臂法蘭離人 0.45 m，沿同一直線朝人時工具距離為 0.33 m。

```python
flange_distance = 0.45
tool_extension_toward_person = 0.12
closest_tool_distance = flange_distance - tool_extension_toward_person
print(f"tool distance={closest_tool_distance:.2f} m")
```

中文說明：工具尖端及工件形狀會改變碰撞接觸條件，不能只用機器人法蘭作距離判斷。

### SL9 — 計算設備綜合效率的示例

以可用率 $A=0.95$、性能率 $P=0.90$、良率 $Q=0.98$ 示範 OEE 乘積，結果為 0.8379，即 83.79%。

```python
availability, performance, quality = 0.95, 0.90, 0.98
oee = availability * performance * quality
print(f"OEE={oee:.4f} ({100*oee:.2f}%)")
```

中文說明：OEE 是生產績效指標，不是安全指標。不可用高 OEE 推論工作站安全。

### SL10 — 多段延遲的單元測試

將延遲距離公式寫成函式，並以已知輸入測試，避免單位或加總錯誤。

```python
def delay_travel(speed_m_s, delays_s):
    if speed_m_s < 0 or any(d < 0 for d in delays_s):
        raise ValueError("speed and delays must be non-negative")
    return speed_m_s * sum(delays_s)

assert abs(delay_travel(1.2, [0.04, 0.02, 0.03]) - 0.108) < 1e-12
print("unit test passed: 0.108 m")
```

中文說明：量綱檢查為 $(\mathrm{m/s})(\mathrm{s})=\mathrm{m}$。程式只對延遲移動距離作計算。

## Mermaid 系統圖（5MR）

### 圖 1：課程概念圖

```mermaid
mindmap
  root((Industrial HRI))
    Task design
      Human role
      Cycle time
      Ergonomics
    Robot mechanics
      Frames
      Kinematics
      Tooling
    Safety
      Hazard analysis
      Protective separation
      Power and force limiting
    Integration
      Safety controller
      ROS Industrial
      Verification
```

### 圖 2：安全功能架構

```mermaid
flowchart LR
  H[Human enters shared zone] --> S[Safety sensor]
  S --> F[Safety-rated logic]
  F --> D[Drive stop function]
  D --> R[Robot stops]
  P[ROS task planner] --> C[Industrial robot controller]
  C --> D
  F -. independent safety path .-> D
```

### 圖 3：工件協作任務序列

```mermaid
sequenceDiagram
  participant O as Operator
  participant V as Vision
  participant P as Task planner
  participant R as Robot controller
  participant S as Safety system
  O->>V: Place workpiece
  V->>P: Pose estimate
  P->>R: Validated pick goal
  S->>R: Permit motion
  R-->>O: Present inspected part
  O->>S: Request access
  S->>R: Protective stop when required
```

### 圖 4：任務風險評估循環

```mermaid
flowchart TD
  A[Define task and people] --> B[Identify hazards]
  B --> C[Estimate exposure and risk]
  C --> D[Choose risk reduction]
  D --> E[Implement safeguards]
  E --> F[Validate under real task conditions]
  F --> G{Effective after changes?}
  G -->|Yes| H[Train and operate]
  G -->|No| B
  H --> I[Observe and review]
  I --> B
```

### 圖 5：工作站狀態機

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> AutoRun: start and safety ready
  AutoRun --> ProtectiveStop: intrusion or safety fault
  ProtectiveStop --> ManualRecovery: authorized reset
  ManualRecovery --> Idle: area checked and reset
  AutoRun --> Fault: process fault
  Fault --> ManualRecovery: diagnose and isolate
```

## 12 週自學路線與交付物

| 週次 | 主題 | 可檢查的交付物 |
|---|---|---|
| 1 | 工業機器人構成、自由度與座標框架 | 一頁工作站邊界圖 |
| 2 | 正向/反向運動學與雅可比 | 可執行的二連桿 Python 檔 |
| 3 | 任務分解、人體工學與危害辨識 | 任務步驟及危害清單 |
| 4 | 協作模式及風險降低層級 | 模式選擇理由與假設 |
| 5 | Webots 或 ROS 2 模擬工作站 | 可重現的場景與機器人路徑 |
| 6 | 狀態機、互鎖與異常復原 | 狀態圖及單元測試 |
| 7 | 視覺定位與工具偏置 | 三組定位誤差測試紀錄 |
| 8 | ROS-Industrial 分層架構 | 節點、控制器與安全介面方塊圖 |
| 9 | 循環時間、瓶頸與 OEE | 含假設的產能計算表 |
| 10 | 安全驗證與故障注入 | 測試案例、預期結果及實際紀錄 |
| 11 | 人因、可維護性與換型 | 操作員走查及改善記錄 |
| 12 | 整合示範與技術報告 | 模擬影片、程式、風險分析及結論 |

每週日期由學習者按開始日填寫，狀態欄自行更新。所有實體機器人試驗須由具資格人員在受控環境執行；自學者可先以模擬器完成設計與測試。

## 建議資源

- [ISO 10218-1:2025 — Industrial robots](https://www.iso.org/standard/73933.html)：機器人本體安全要求及範圍。[1]
- [ISO 10218-2:2025 — Industrial robot applications and robot cells](https://www.iso.org/standard/73934.html)：應用與機器人單元整合安全。[2]
- [ISO/TS 15066:2016 — Collaborative robots](https://www.iso.org/standard/62996.html)：協作工業機器人系統補充要求。[3]
- [OSHA Technical Manual, Chapter 4](https://www.osha.gov/otm/section-4-safety-hazards/chapter-4)：工業機器人危害與風險評估實務指引。[4]
- [NIST: Characterizing Task-Based Human-Robot Collaboration Safety in Manufacturing](https://www.nist.gov/publications/characterizing-task-based-human-robot-collaboration-safety-manufacturing)：Marvel、Falco、Marstio（2015）的任務式協作安全研究。[5]
- [ROS-Industrial project description](https://rosindustrial.org/about/description)：ROS 高階功能與工業控制器分層的專案說明。[6]

## References

[1]: https://www.iso.org/standard/73933.html "ISO 10218-1:2025 Robotics — Safety requirements — Part 1: Industrial robots"
[2]: https://www.iso.org/standard/73934.html "ISO 10218-2:2025 Robotics — Safety requirements — Part 2: Industrial robot applications and robot cells"
[3]: https://www.iso.org/standard/62996.html "ISO/TS 15066:2016 Robots and robotic devices — Collaborative robots"
[4]: https://www.osha.gov/otm/section-4-safety-hazards/chapter-4 "OSHA Technical Manual: Industrial Robot Systems and Industrial Robot System Safety"
[5]: https://www.nist.gov/publications/characterizing-task-based-human-robot-collaboration-safety-manufacturing "Marvel, Falco, and Marstio, Characterizing Task-Based Human-Robot Collaboration Safety in Manufacturing, 2015"
[6]: https://rosindustrial.org/about/description "ROS-Industrial Description"
