# 10 Autonomous Vehicles

本頁是 12 週自主車輛自學路線與資源索引，不是單一學分課程講義。完成後，學習者應能在模擬器中建立車輛、處理感測資料、估計狀態、規劃可行路徑、閉迴路控制，並以可重現的測試報告交付小型自駕專題。內容以機械與自動化工程為主，程式採 Python 與 ROS 2；全程使用 SI 單位。[1] [2]

## 學習成果與先修

完成路線後，學習者可以：

1. 區分自動化駕駛任務、運作設計範圍與 SAE J3016 自動化層級，並指出層級描述的是啟用中的駕駛功能，而不是車輛品牌標籤。[3]
2. 以自行車運動學模型描述低速車輛，估算轉向、曲率與煞停距離。
3. 在 ROS 2 中建立節點、topic、launch 與 rosbag 工作流程，並在 Webots 車輛世界中執行感知—規劃—控制閉迴路。[1] [2]
4. 比較相機車道線、LiDAR 距離量測與輪速／IMU 的觀測限制，說明時間同步、座標框架與不確定度如何影響決策。[4]
5. 用測試場景、量化指標與故障案例說明系統限制，不把模擬成功誤稱為道路安全證明。

先修建議：基本力學與三角函數、向量與矩陣、微積分、Python 函式／陣列、命令列與 Git。缺少 ROS 2 經驗者先完成官方 beginner tutorials；不要求在真車道路上測試。[1]

## 系統地圖：由感測器到安全行為

自主車不是單一 AI 模型，而是受車輛動力學與可用感測限制的閉迴路系統。感知與定位產生帶不確定度的環境狀態；規劃器在道路、障礙物和車輛可行性限制下選擇軌跡；控制器再用回授追蹤軌跡。任一層的延遲、座標錯誤或失效都會沿資料鏈影響車輛行為。[2] [4]

低速自行車模型的前輪轉角為 `δ`、軸距為 `L`、車速為 `v`、航向角為 `ψ`，其簡化運動學為：

$$\dot{x}=v\cos\psi,\quad \dot{y}=v\sin\psi,\quad \dot{\psi}=\frac{v}{L}\tan\delta$$

曲率為 `κ = tan(δ)/L`。例如 `L = 2.7 m`、`δ = 0.10 rad` 時，`κ ≈ 0.0371 m⁻¹`，轉彎半徑 `R = 1/κ ≈ 27.0 m`。這是低側向滑移的運動學近似，不包含輪胎側偏、懸吊或極限操駕動力學。[5]

在平路、恆定減速度 `a_b > 0` 的理想條件下，反應前行駛與煞車距離可估作 `d = v t_r + v²/(2a_b)`。以 `v = 10 m/s`、`t_r = 0.5 s`、`a_b = 4 m/s²` 計算，`d = 17.5 m`。此估算沒有包含坡度、輪胎抓地變化與感測／致動器延遲，適合作為基本檢查，不是道路安全保證。[5]

## 12 週自學路線

每週預留約 4–6 小時。週次是建議順序，不對應 CUHK MAE 正式課程代碼或學期安排。

| 週次 | 主題與閱讀 | 動手練習 | 完成證據 |
|---|---|---|---|
| 1 | 自動化駕駛任務、ODD 與 SAE 層級；閱讀 SAE J3016 摘要及 NHTSA 說明。[3] | 為一輛假想園區接駁車寫出道路、速度、天候與接管條件。 | 一頁 ODD 與風險假設。 |
| 2 | 車輛座標系、軸距、轉向幾何與自行車模型。[5] | 用 Python 畫出 5 秒直線與定轉角軌跡。 | 單位一致的模型筆記與圖。 |
| 3 | ROS 2 節點、topic、service、action、launch 與 rosbag。[1] | 把車速與轉向命令拆成 publisher/subscriber 節點。 | 可重播的 topic 記錄與 README。 |
| 4 | Webots 汽車範例、camera lane following、模擬世界與 SUMO 交通。[2] | 先運行 City Traffic 範例，再改變車速或感測器設定。 | 基準影片／截圖與配置差異。 |
| 5 | 相機投影、道路線索、影像雜訊與光照限制；參照 MIT VNAV 課程筆記及 lab。[4] | 以可見車道中心誤差產生橫向偏差訊號。 | 兩種光照條件下的測試紀錄。 |
| 6 | LiDAR 點雲、距離量測、遮擋與稀疏性。 | 以最近障礙物距離設定速度上限，不追求完整物件辨識。 | 距離—速度曲線與邊界案例。 |
| 7 | 輪速／IMU 里程計、座標轉換、時間戳與 EKF 概念；閱讀 Thrun、Burgard 與 Fox 的機率機器人學。[6] | 比較單用輪速與加上 IMU 航向的累積漂移。 | 漂移圖與誤差來源說明。 |
| 8 | 融合不是把數字平均：量測模型、共變異數、關聯與延遲。 | 寫一個一維常速度 Kalman filter，加入不同量測雜訊。 | 殘差與估計不確定度圖。 |
| 9 | 路徑規劃：A* 格網、碰撞檢查與可行性。LaValle 規劃教科書涵蓋離散搜尋、運動規劃與不確定下規劃。[5] | 比較最短路徑與加入轉向代價後的路徑。 | 至少 3 張障礙布局測試圖。 |
| 10 | 軌跡追蹤與控制：Pure Pursuit、PID、速度與轉向飽和。 | 在相同路線比較兩個前視距離的追蹤誤差。 | RMS 橫向誤差、最大誤差及解讀。 |
| 11 | 系統整合、失效偵測、資料記錄與回歸測試。 | 注入感測器逾時或障礙物，確認車輛停止或進入安全狀態。 | 測試表、rosbag 與已知限制。 |
| 12 | 專題展示與工程審查。 | 完成下方專題，重跑固定場景與一個未見場景。 | 程式、設定、短片、量化結果及風險說明。 |

### 每週進度

| 週次 | 日期 | 狀態 | 證據／備註 |
|---|---|---|---|
| 1–4 | 自行填寫 | ☐ | ODD、模型、ROS 2 節點、模擬基線 |
| 5–8 | 自行填寫 | ☐ | Camera/LiDAR/IMU 測試、融合估計 |
| 9–12 | 自行填寫 | ☐ | 規劃、控制、整合測試、專題展示 |

## 資源索引

- **官方課程：** MIT OpenCourseWare [16.485 Visual Navigation for Autonomous Vehicles, Fall 2020](https://ocw.mit.edu/courses/16-485-visual-navigation-for-autonomous-vehicles-vnav-fall-2020/) 提供課綱、課堂筆記、程式作業及實驗。課程聚焦視覺導航、幾何視覺、定位與建圖；它是研究所課程，選讀時先補齊數學基礎。[4]
- **機器人中介軟體：** [ROS 2 Humble Tutorials](https://docs.ros.org/en/humble/Tutorials.html) 依序涵蓋 CLI、nodes、topics、services、parameters、actions、Python client library、launch、tf2、測試與 rosbag。Humble 文件目前標示為較舊但仍受支援版本；新環境應按 ROS 官方支援矩陣選擇發行版，避免把特定版本教學當成永遠最新。[1]
- **車輛模擬：** [Webots 汽車文件](https://cyberbotics.com/doc/automobile/index)；[City Traffic 世界](https://cyberbotics.com/doc/automobile/city-traffic) 以車載相機沿道路中央線行駛，並由 SUMO 生成交通流，適合從單車道循線擴展到交通互動。[2]
- **自動化定義：** [SAE J3016:2021 官方頁](https://www.sae.org/standards/j3016_202104-taxonomy-definitions-terms-related-driving-automation-systems-road-motor-vehicles) 說明 0–5 六級分類與動態駕駛任務；該頁現已列為歷史版本。J3016 是分類與定義，不是系統安全認證或設計規格。實際引用時確認最新版本。[3]
- **工程參考書：** Steven M. LaValle, *Planning Algorithms* (2006)，作者網站提供全文與路徑規劃章節。[5] Sebastian Thrun, Wolfram Burgard, Dieter Fox, *Probabilistic Robotics* (2005)，MIT Press 介紹涵蓋不確定下的感知與控制。[6]

## 五張自主車輛流程圖

### 1. 感測至致動的閉迴路

```mermaid
flowchart LR
  S[Camera / LiDAR / IMU / wheel speed] --> T[Timestamp and frame checks]
  T --> E[State and environment estimate]
  E --> P[Behavior and path planner]
  P --> C[Steering and speed controller]
  C --> A[Vehicle actuators]
  A --> S
  E --> M[Uncertainty and health monitor]
  M -->|degraded| F[Slow down or stop]
  F --> C
```

### 2. ROS 2 節點與訊息路徑

```mermaid
flowchart LR
  CAM[Camera driver] -->|image topic| PER[Lane perception]
  ODOM[Wheel / IMU] -->|odometry topic| LOC[State estimator]
  PER -->|lane feature| PLAN[Local planner]
  LOC -->|pose topic| PLAN
  PLAN -->|trajectory topic| CTRL[Controller]
  CTRL -->|drive command| SIM[Webots vehicle]
  SIM -->|sensor topics| CAM
  SIM -->|sensor topics| ODOM
  BAG[rosbag record / replay] -. captures .-> PER
  BAG -. captures .-> LOC
```

### 3. 12 週能力遞進

```mermaid
flowchart TD
  A[Weeks 1-2: task and vehicle model] --> B[Weeks 3-4: ROS 2 and simulation]
  B --> C[Weeks 5-8: perception and state estimation]
  C --> D[Weeks 9-10: planning and control]
  D --> E[Week 11: safety and regression tests]
  E --> F[Week 12: integrated project review]
  E -->|failure found| C
```

### 4. 感測融合的時間與座標檢查

```mermaid
flowchart TD
  A[Camera, LiDAR, IMU measurements] --> B{Valid timestamps?}
  B -->|no| X[Reject stale sample and log]
  B -->|yes| C{Known frame transform?}
  C -->|no| Y[Flag calibration fault]
  C -->|yes| D[Transform to vehicle frame]
  D --> E[Update state estimate with noise model]
  E --> F[Publish state and covariance]
  F --> G[Planner checks uncertainty]
```

### 5. 安全測試與回歸循環

```mermaid
stateDiagram-v2
  [*] --> Ready
  Ready --> Running: sensors healthy
  Running --> Degraded: stale or inconsistent data
  Degraded --> MinimalRisk: stop / safe speed
  Running --> Pass: scenario complete
  Pass --> Regression: save metrics and bag
  Regression --> Ready: rerun baseline
  MinimalRisk --> Regression: record failure
```

## 可執行練習：Pure Pursuit 幾何

Pure Pursuit 以車輛座標下前視點 `(x_L, y_L)` 計算曲率 `κ = 2y_L / L_d²`，其中 `L_d = √(x_L²+y_L²)`。前輪轉角為 `δ = atan(L κ)`。例：軸距 `L=2.7 m`，前視點 `(8.0, 1.0) m`，則 `L_d²=65 m²`、`κ≈0.0308 m⁻¹`，`δ≈0.0830 rad`（約 `4.75°`）。此處採車體座標、前視點在車前方，正 `y_L` 代表向左偏。[7]

```python
import math

wheelbase_m = 2.7
lookahead_x_m = 8.0
lookahead_y_m = 1.0
lookahead_sq_m2 = lookahead_x_m**2 + lookahead_y_m**2
curvature_per_m = 2.0 * lookahead_y_m / lookahead_sq_m2
steering_rad = math.atan(wheelbase_m * curvature_per_m)
steering_deg = math.degrees(steering_rad)

assert math.isclose(curvature_per_m, 2.0 / 65.0, rel_tol=1e-12)
assert 0.082 < steering_rad < 0.084
print(f"curvature = {curvature_per_m:.4f} 1/m")
print(f"steering = {steering_rad:.4f} rad = {steering_deg:.2f} deg")
```

執行方式：`python3 pure_pursuit_example.py`。改變 `lookahead_y_m` 的正負值，檢查轉向方向是否符合座標慣例。較大的前視距離通常會平滑但削弱緊彎追蹤；實際效果仍須在相同速度與路線下量測。

## 十個自我檢核問題

1. **辨識：** SAE Level 2 與 Level 3 的人類角色有何差別？請用「誰執行 DDT、誰負責監控或接管」回答。
2. **辨識：** 為何相機、LiDAR 與 IMU 資料必須帶時間戳和座標框架？
3. **計算：** `L=2.8 m`、`δ=0.12 rad`，用自行車模型估算曲率及轉彎半徑。小角度近似下 `tan δ≈δ`。
4. **計算：** 車速 `8 m/s`、反應時間 `0.4 s`、理想減速度 `3.2 m/s²`，估算反應加煞車距離。
5. **建模：** 若輪速積分的里程逐步漂移，增加 IMU 航向量測可以約束哪一種誤差？它仍有哪些偏差來源？
6. **設計：** 在 Webots 中比較白天與低照度車道追蹤，選兩項有意義的效能指標並定義計算方法。
7. **分析：** 為何「選擇最短路徑」不等於「選擇可安全追蹤的軌跡」？列出至少兩種車輛限制。
8. **比較：** Pure Pursuit 的前視距離調大後，追蹤行為可能如何改變？用量測結果支持判斷。
9. **故障處置：** LiDAR 資料停更而相機仍正常時，系統要如何限制速度或進入安全狀態？寫出可測試條件。
10. **驗證：** 哪些模擬測試結果能支持功能正確性？為何它們不足以單獨證明真實道路安全？

### 檢核答案要點

1. Level 2 系統可同時持續執行橫向與縱向控制，駕駛仍須監督駕駛環境；Level 3 在其運作條件內執行完整動態駕駛任務，使用者須可在系統要求時接管。[3]
2. 時間戳用於配對同一時刻的觀測；框架變換把量測轉到一致座標。錯誤會讓融合狀態偏移或使用過時狀態。
3. `κ≈tan(0.12)/2.8≈0.0431 m⁻¹`，`R≈23.2 m`。
4. `d=8(0.4)+8²/(2×3.2)=3.2+10=13.2 m`，不含執行延遲、坡度與附著差異。
5. IMU 航向可抑制純輪速積分的航向／姿態誤差影響，但 IMU bias、振動與輪胎打滑仍會造成偏差；需估測偏差並量化不確定度。
6. 可用 RMS 車道中心橫向誤差與越線次數；固定路線、速度、相機曝光與起點，重複相同條件。
7. 最短路徑可能曲率過大、加速度不可行，或留給障礙物的安全距離不足；規劃需納入動力學與碰撞限制。
8. 前視點更遠可能降低高頻轉向與振盪，卻可能切彎、增加橫向誤差。方向須由同場景資料判定。
9. 例如 LiDAR 超過指定逾時門檻即限速並停止；逾時值須由系統更新率與風險分析設定，測試注入逾時是否觸發狀態轉移及記錄。
10. 固定場景回歸、邊界測試、資料重播與安全狀態測試可支持軟體行為符合預期。它們不涵蓋真實感測器、道路、天候與人車交互的完整變異。

## 專題交付物：模擬園區接駁車

建立一個 Webots 場景，讓車輛沿標線行駛，在前方障礙物或感測器資料失效時減速或停止。使用 ROS 2 節點分離感知、狀態估計、規劃與控制；以 rosbag 記錄至少一段正常運行與一段故障測試。[1] [2]

提交內容包含：

- `README.md`：安裝版本、啟動命令、場景設定、座標系與可重現步驟。
- 架構圖、ODD 定義和已知限制；清楚說明本模擬不代表任何 SAE 自動化層級認證。
- 至少三個情境：標準循線、障礙物停車、感測器逾時。每個情境記錄成功條件與實際結果。
- 數據：橫向 RMS 誤差（m）、最大誤差（m）、停止距離（m）、故障偵測延遲（s）及測試成功率（%）。說明樣本數與計算區間。
- 一段不超過 3 分鐘的模擬展示、程式碼、設定檔及測試 rosbag。禁止在公共道路上測試自製控制器。

## References

[1]: https://docs.ros.org/en/humble/Tutorials.html "ROS 2 Humble Tutorials"
[2]: https://cyberbotics.com/doc/automobile/city-traffic "Webots City Traffic Documentation"
[3]: https://www.sae.org/standards/j3016_202104-taxonomy-definitions-terms-related-driving-automation-systems-road-motor-vehicles "SAE J3016 2021 Taxonomy and Definitions"
[4]: https://ocw.mit.edu/courses/16-485-visual-navigation-for-autonomous-vehicles-vnav-fall-2020/ "MIT OpenCourseWare 16.485 Visual Navigation for Autonomous Vehicles"
[5]: https://lavalle.pl/planning/ "Steven M. LaValle, Planning Algorithms"
[6]: https://mitpress.mit.edu/9780262201629/probabilistic-robotics/ "Thrun, Burgard, and Fox, Probabilistic Robotics"
[7]: https://www.ri.cmu.edu/pub_files/pub3/coulter_r_craig_1992_1/coulter_r_craig_1992_1.pdf "R. Craig Coulter, Implementation of the Pure Pursuit Path Tracking Algorithm, 1992"
