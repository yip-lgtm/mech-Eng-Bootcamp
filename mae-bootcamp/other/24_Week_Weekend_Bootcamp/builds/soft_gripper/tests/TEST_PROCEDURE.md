# 🧪 Week 3 — Complete Test Procedure

> **用途 / Purpose:** 執行軟體氣動夾爪、感測器、控制狀態機及 3R 機械臂的分階段驗收，並留下可重現紀錄。 / A staged acceptance procedure for the soft pneumatic gripper, sensors, controller state machine, and 3R arm.
>
> **預計時間 / Typical duration:** 2–3 hours, excluding repairs and cooldown. 任何未通過安全閘門的測試均不得繼續。 / Do not continue past a failed safety gate.
>
> **相關檔案 / Related files:** Firmware `hybrid_arm_gripper.ino`; build notes and pin assignment: project Week 3 documentation, including Section 15.4 where applicable; evidence directory: `builds/soft_gripper/photos/`.

## Test limits and safety rules / 測試界限與安全規則

本文件的測試只適用於受控的教學原型，不代表符合機械安全認證。先查明泵、管路、接頭、閥、致動器及感測器中最低的額定壓力；測試上限不得高於該值，也不得高於軟體／硬體既定限值。原始版本提及的 60 kPa、80 kPa、固定力閾值及「一秒洩壓」均不是已驗證的元件規格，因此本程序不把它們當作通用通過條件。若沒有可追溯的安全工作壓力或測試台防護，停止加壓測試。[1] [2]

隔離手臂的活動範圍，固定底座，使用眼部防護並讓操作者可立即切斷泵與電源。不得用手指堵住加壓管路或氣口；不得在壓力下拆管。測漏液只可用於已確認與材料相容的接頭外側，且須先洩壓再擦乾。軟體夾爪、Arduino 與一般按鈕不是人身安全防護裝置。ISO 13850 將急停視為補充性保護功能；復位不得自行啟動機器。[1] [2]

在物件搬運測試前，先完成低壓、無負載的功能確認。使用硬煮蛋只作為易碎物件示範，先以泡棉球或等效替代物調校；全程在托盤上方低高度測試，禁止手放在夾爪或連桿之間。任何裂痕、異常升壓、漏氣、失控運動、感測器飽和或急停失效，都要立即停止、卸壓、斷電並標記 FAIL。

### 測試前紀錄 / Pre-test record

| 欄位 / Field | 記錄 / Record |
|---|---|
| 日期、操作者 / Date, operator | ____________________ |
| 韌體版本或 Git commit / Firmware version or commit | ____________________ |
| 夾爪、泵、閥、感測器識別 / Gripper, pump, valve, sensor IDs | ____________________ |
| 壓力感測器量程與校正日期 / Pressure sensor range and calibration date | ____________________ |
| 最低額定壓力及來源 / Lowest component pressure rating and source | ____________________ |
| 設定測試上限 / Selected test ceiling | ____________________ kPa(g) |
| 3R 手臂供電與工作範圍確認 / Arm supply and workspace checked | ☐ Yes 是 ☐ No 否 |

**停止條件 / Stop conditions:** 額定壓力不明、急停不可用、管路或夾爪破損、地線未共接（若電路設計要求）、感測器讀值越界、手臂未固定，或任何人進入隔離範圍。不得以提高 `GRIP_TIMEOUT`、忽略告警或旁路急停來「修復」測試失敗。

## Test sequence / 測試順序

依序完成以下八項。每項都記錄原始讀值、單位、結果與韌體版本；FAIL 後先排除原因並重做該項及其下游受影響項目。四次升壓／降壓循環可用來觀察彈性體遲滯；Mak 等人於 2023 年的氣動軟致動器研究以穩態壓力—彎曲角量測、升降壓掃描及四個循環評估遲滯，說明只記錄單一壓力點不足以描述致動器行為。[3]

### 1. 斷電檢查與低壓啟動 / Unpowered inspection and low-pressure start

1. 關閉泵與電源。依電路圖逐線核對 Arduino、閥、泵、壓力感測器、力感測器及伺服器接線；確認伺服電源不由 Arduino 5 V 腳承擔，除非設計明確允許。確認訊號地參考方式符合線路設計。
2. 檢查管路沒有折扁、鬆脫或磨損，夾爪固定牢靠，手臂工作區清空。手動檢查急停裝置可觸及，按下後有機械保持／復位行為。
3. 先只開 Arduino 與序列監控。依韌體設定使用正確 baud rate；原程序預設 9600 baud，若韌體已改值，以程式設定為準。記錄啟動訊息、待機狀態及感測器零點。
4. 確認泵保持關閉、閥處於預期安全狀態、伺服器靜止。若上電即運動或輸出狀態不明，FAIL 並斷電。

**通過條件：** wiring 與 Section 15.4／實際電路圖相符；無上電意外動作；壓力零點在感測器精度與校正允差內；力感測器零點穩定並記錄其波動範圍。不得僅用「約等於零」代替量測允差。

| 項目 | 結果與觀察 |
|---|---|
| 待機狀態／錯誤訊息 | ____________________ |
| 壓力零點與波動 / kPa(g) | ____________________ |
| 力感測器零點與波動 / N | ____________________ |
| 通過 / Pass | ☐ PASS ☐ FAIL |

### 2. 氣路密封與壓力保持 / Pneumatic leak and pressure-hold test

使用不會使系統死端超壓的測試配置：夾爪出口依設計封閉，並確認有獨立壓力限制或受控洩壓路徑。若沒有此保護，不得封堵出口。將壓力控制在已核准測試上限以下，逐步加壓，記錄達到每個設定點的時間。到達設定點後隔離供氣，記錄 0、30、60 秒的壓力及室溫。

不得使用手指捏管。可視設計使用相容的檢漏液檢查外部接頭；見泡、壓力持續下降或異音即 FAIL。壓力衰減同時受到容積、溫度、感測器解析度及閥漏影響，所以需在本套裝置定義基線與允差，而非把固定 kPa 數字當作所有原型的標準。

以表壓表示的衰減率可用：

\[ r_{30} = \frac{P_0-P_{30}}{\max(|P_0|,P_{\min})}\times100\% \]

其中 \(P_0\) 是隔離時壓力、\(P_{30}\) 是 30 秒後壓力，\(P_{\min}\) 是避免零除的有效量測下限。若使用接近零的測試壓力，應改用絕對壓降 \(\Delta P=P_0-P_t\)，並依系統量測解析度訂允差。

| 讀值 | 結果 |
|---|---|
| 設定壓力／達壓時間 | ______ kPa(g) / ______ s |
| 隔離時 P₀ | ______ kPa(g) |
| 30 s 時 P₃₀ | ______ kPa(g) |
| 60 s 時 P₆₀ | ______ kPa(g) |
| 可見氣泡／異音 | ☐ No ☐ Yes，位置：________ |
| 通過 / Pass | ☐ PASS ☐ FAIL |

### 3. 彎曲、方向與遲滯 / Bending, direction, and hysteresis

將夾爪固定在有角度標記的背景前，放置尺或量角器作為尺度；攝影機固定，避免視差。以韌體支援的命令逐級增加壓力，壓力級距不得超過測試上限。每一級待角度穩定後記錄左右指尖角度；再按相同級距降壓。至少做四組完整升降壓循環，並記錄中間讀數，不只記最大值。

角度定義為每根指頭相對於卸壓直線位置的平面夾角。若兩側有不同基準，分別記錄基準，不要以肉眼假設 0°。升、降壓對應角度差可用 \(h_\theta=|\theta_{up}-\theta_{down}|/\max(|\theta_{up}|,\theta_{min})\times100\%\) 計算；在小角度區，改報絕對角差，避免百分比失真。軟致動器的壓力—角度曲線會受材料、幾何、負載與遲滯影響；本程序以本機實測曲線作為基線，不假定通用「20 kPa=30°」關係。[3]

| 循環 | 壓力 kPa(g) | 升壓左／右角度 ° | 降壓左／右角度 ° | 可見不對稱／異常 |
|---:|---:|---:|---:|---|
| 1 | ______ | ______ / ______ | ______ / ______ | ______ |
| 2 | ______ | ______ / ______ | ______ / ______ | ______ |
| 3 | ______ | ______ / ______ | ______ / ______ | ______ |
| 4 | ______ | ______ / ______ | ______ / ______ | ______ |

**通過條件：** 彎曲方向符合設計；沒有鼓包、層間剝離、漏氣或永久變形；左右差異在專案預先核准的角度公差內；四次曲線沒有持續漂移超出量測重複性。若專案尚無角度公差，先記錄結果並標為「需工程判定」，不可自行宣稱通過。

### 4. 力感測器校正 / Force-sensor calibration

力感測器需在實際安裝方向與接觸位置校正。用有校正資訊的砝碼或已知質量逐級施加負載，避免橫向力及偏載。記錄零點、上升序列及下降序列各至少三次。理想靜態力由 \(F=mg\) 得到；採用標準重力 \(g_n=9.80665\,m/s^2\) 時，50 g 對應 0.4903 N，100 g 對應 0.9807 N，200 g 對應 1.9613 N。換算質量必須以 kg 代入方程，並確認砝碼實際施力方向符合感測器軸向。

絕對百分誤差：\(e=|F_m-F_r|/F_r\times100\%\)，其中 \(F_r\) 為參考力、\(F_m\) 為量測力。零負載不計百分比誤差，另報零點偏移。若使用 FSR，輸出與力的關係通常需按實際組裝校正；不得把單一電阻公式或原程式中的冪次係數當作通用材料常數。研究型軟致動器量測也以校正後的負載元件對已知質量作校準，再量測輸出力。[3]

| 質量 g | 參考力 N | 量測力 N | 絕對誤差 % |
|---:|---:|---:|---:|
| 0 | 0 | ______ | — |
| 50 | 0.4903 | ______ | ______ |
| 100 | 0.9807 | ______ | ______ |
| 200 | 1.9613 | ______ | ______ |
| 500 | 4.9033 | ______ | ______ |

**通過條件：** 在專案定義的力工作範圍內，誤差、零點漂移及重複性符合需求；無飽和、反向或間歇跳值。允差未定義時先用測得誤差建立工程判定，不沿用原始文件的 ±15% 作為未證實規格。

### 5. 狀態機與命令 / State machine and commands

先在低壓、無物件、手臂安全停放時測試命令。實際狀態名稱、轉換條件和命令字符以目前 `hybrid_arm_gripper.ino` 為準；若韌體與下列預期不同，記錄差異並先確認設計，不可硬套原稿中的 `A/G/R/Z` 或閾值。

| 測試 | 操作 | 預期觀察 | 結果 |
|---|---|---|---|
| 待機 | 上電／安全復位 | IDLE；泵未啟動 | ☐ PASS ☐ FAIL |
| 接近 | 發送韌體指定 approach 命令 | 進入 APPROACH，動作受限 | ☐ PASS ☐ FAIL |
| 接觸 | 用受控、低力接觸物件／測試墊 | SOFT_CONTACT 僅在感測器條件成立後出現 | ☐ PASS ☐ FAIL |
| 抓取與保持 | 發送抓取流程 | GRIP 後進 HOLD；壓力與力皆受限 | ☐ PASS ☐ FAIL |
| 釋放 | 發送 release 命令 | RELEASE；確認壓力回到安全狀態後 IDLE | ☐ PASS ☐ FAIL |
| 異常超時 | 在允許的測試條件中阻止預期轉換 | 告警並進入已定義安全狀態 | ☐ PASS ☐ FAIL |

記錄完整序列、轉換觸發條件及耗時。不得以手去碰運轉中的夾爪觸發接觸狀態。每一轉換至少重複三次；若轉換依賴力或壓力閾值，先以校正值確認比較基準與單位。

### 6. 抓取保持與滑移 / Grasp hold and slip response

先用泡棉或無尖角、低質量測試物。選取已驗證不會損傷物件的夾持設定，將物件置於接盤上方低高度。連續記錄壓力與力至少 10 秒，觀察物件是否滑落、感測器是否漂移、是否有自動補壓。以固定外力或可重複的垂直位移模擬滑移，不以手直接拉扯夾持中的物件。

滑移偵測條件必須按韌體實作記錄，包括訊號方向、門檻、持續時間及補償上限。原稿所列「小於 0.5 N 持續 500 ms」與每次增加 10 kPa 僅可視為待驗證的舊設定，不是本程序的安全標準。任何自動補壓都不能超出已核准上限。記錄觸發時間、補壓幅度、恢復後力值及是否有連續振盪。

| 測試物／質量 | 初始壓力 kPa(g) | 初始力 N | 偵測時間 s | 補壓 kPa | 10 s 後狀態 |
|---|---:|---:|---:|---:|---|
| __________ | ______ | ______ | ______ | ______ | ______ |

**通過條件：** 設計要求的滑移情境能被偵測；補償保持在壓力上限內；抓持恢復且不反覆振盪；未觸發時不得自行加壓。無明確滑移規格時，報告實際反應曲線而不虛構通過門檻。

### 7. 急停及復位 / Emergency stop and reset

先在低能量、無物件情境驗證急停輸入與輸出。確認急停按下後優先於一般命令，使危險動作按設計方式停止；記錄泵、閥、伺服器與壓力的實際狀態。急停復位必須是刻意的人為動作，復位本身不得使機器重新啟動。ISO 13850:2015 將急停定義為由單一人為動作啟動的功能，並要求其保持至手動復位、復位不啟動機器，且不能取代其他防護措施。[1]

不要預設「所有閥關閉」或「壓力一秒內歸零」就是安全狀態。對氣動系統，關閥可能困住壓力；需依風險評估決定停泵、隔離或受控洩壓的安全輸出。不得在未確認夾爪與手臂不會因洩壓而造成落物／夾傷前測試自動洩壓。

| 驗證點 | 實測與結果 |
|---|---|
| 按下急停至動作停止時間 | ______ ms |
| 泵／閥／伺服器輸出實際狀態 | ____________________ |
| 急停保持期間一般命令是否被拒絕 | ☐ Yes ☐ No |
| 釋放／復位後是否保持停止，需另發啟動命令 | ☐ Yes ☐ No |
| 壓力安全處置及最終壓力 | ____________________ kPa(g) |
| 通過 / Pass | ☐ PASS ☐ FAIL |

任一急停測試失敗，立即停止所有機械臂整合及物件抓取測試。急停僅是補充保護；仍須以防護、隔離、低能量測試及安全工作程序處理風險。[1] [2]

### 8. 3R 手臂整合與易碎物件示範 / 3R arm integration and fragile-object demonstration

ISO 9283:1998 列出工業機器人姿勢準確度、重複性及路徑等測試方法，也指出比較結果需在測試立方體、負載、速度、路徑、循環及環境等條件一致時才可比較。[4] 本教學 3R 臂的簡化循環不是 ISO 9283 認證測試；本項只確認整合功能及本機重複性。

1. 在夾爪未加壓時，確認底座固定、連桿無干涉、工作區有實體隔離。以低速、無負載逐一測試各軸；先核對實際 IDLE 與安全姿勢，不採信原稿中的固定伺服角度作為通用位置。
2. 用泡棉測試物執行 approach—grip—hold—lift—release。低高度慢速運行，記錄每個狀態的關節角、壓力與力。設定軟體行程界限，確認鬆脫或失電時物件落在接盤內。
3. 無故障後，進行至少三次相同條件循環，記錄起始姿勢、負載、速度及終點偏差。若手臂定位只靠伺服器命令角度而無外部位置量測，結果只能描述命令重複性，不能聲稱末端位置準確度。
4. 易碎物件測試僅在前面全部通過後執行。使用室溫硬煮蛋並置於接盤上，從最低可行高度開始；每次一個循環，檢查蛋殼與夾爪。出現裂紋即停止，記錄發生時的壓力、力及姿勢，不以提高壓力或重複碰撞尋找極限。

| 循環 | 物件 | 起始／終點姿勢 | 最大壓力 kPa(g) | 最大力 N | 滑移／損傷 |
|---:|---|---|---:|---:|---|
| 1 | ______ | ______ | ______ | ______ | ______ |
| 2 | ______ | ______ | ______ | ______ | ______ |
| 3 | ______ | ______ | ______ | ______ | ______ |

**通過條件：** 軌跡無碰撞或抖動，夾爪保持物件至受控釋放，手臂回到確認過的安全姿勢；在事先核准的測試條件下完成三次循環。易碎物件保持完整是該示範的結果，不是夾持力校正的替代品。

## 計算與資料檢查 / Calculation and data checks

以下 Python 3 程式可直接執行，計算參考重力、校正誤差、壓力衰減及遲滯；輸入值是示例資料，不是本夾爪的驗收限值。

```python
from math import isclose

G = 9.80665  # standard gravity, m/s^2

def force_from_mass_g(mass_g):
    return (mass_g / 1000.0) * G

def percent_error(reference_n, measured_n):
    if reference_n <= 0:
        raise ValueError("reference force must be positive")
    return abs(measured_n - reference_n) / reference_n * 100.0

def pressure_drop_percent(p0_kpa, pt_kpa):
    if p0_kpa <= 0:
        raise ValueError("use absolute pressure drop near zero gauge pressure")
    return (p0_kpa - pt_kpa) / p0_kpa * 100.0

def hysteresis_percent(angle_up_deg, angle_down_deg):
    scale = max(abs(angle_up_deg), abs(angle_down_deg))
    if scale == 0:
        return 0.0
    return abs(angle_up_deg - angle_down_deg) / scale * 100.0

assert isclose(force_from_mass_g(100), 0.980665, rel_tol=1e-9)
assert isclose(percent_error(1.0, 1.1), 10.0)
assert isclose(pressure_drop_percent(60.0, 57.0), 5.0)
assert isclose(hysteresis_percent(30.0, 27.0), 10.0)
print("100 g reference force: {:.4f} N".format(force_from_mass_g(100)))
print("Calibration error: {:.1f}%".format(percent_error(1.0, 1.1)))
print("30 s pressure drop: {:.1f}%".format(pressure_drop_percent(60.0, 57.0)))
print("Angle hysteresis: {:.1f}%".format(hysteresis_percent(30.0, 27.0)))
```

## 故障處置 / Troubleshooting

| 症狀 | 安全處置與檢查 |
|---|---|
| 壓力無法建立或下降過快 | 停泵並受控卸壓；核對管路、接頭、閥方向、泵供電及感測器量程；低壓重做密封測試。 |
| 力值為零、飽和或反向 | 停止接觸測試；查核供電、地線、分壓器／放大器及 ADC 量程，再用已知負載校正。不可帶著異常讀值抓物。 |
| 彎曲方向錯誤或左右差異增大 | 解除壓力後檢查約束層、腔體阻塞、材料損傷及裝配方向；重做完整升降壓曲線。 |
| 狀態機卡住／反覆切換 | 停止動作並記錄序列輸出；核對閾值單位、感測器雜訊、超時與狀態轉換條件。不得直接放寬安全閾值。 |
| 伺服抖動或手臂失控 | 急停、切斷運動電源；檢查供電能力、共地方式、負載及機械干涉。確認安全前不重新抓取。 |
| 急停不能阻止動作或復位自動啟動 | 隔離整套設備並標示禁止操作；修正安全控制電路與邏輯後，由負責人重新驗證。 |

## 結果總表與簽核 / Results and sign-off

| 編號 | 測試 | 結果 | 失敗／偏差紀錄 |
|---:|---|---|---|
| 1 | 斷電檢查與低壓啟動 | ☐ PASS ☐ FAIL | ____________________ |
| 2 | 氣路密封與壓力保持 | ☐ PASS ☐ FAIL | ____________________ |
| 3 | 彎曲、方向與遲滯 | ☐ PASS ☐ FAIL | ____________________ |
| 4 | 力感測器校正 | ☐ PASS ☐ FAIL | ____________________ |
| 5 | 狀態機與命令 | ☐ PASS ☐ FAIL | ____________________ |
| 6 | 抓取保持與滑移 | ☐ PASS ☐ FAIL | ____________________ |
| 7 | 急停及復位 | ☐ PASS ☐ FAIL | ____________________ |
| 8 | 3R 整合與物件示範 | ☐ PASS ☐ FAIL | ____________________ |

**總結 / Disposition:** ☐ 全部通過，可進入 Week 4 / All pass, proceed to Week 4 ☐ 有失敗，保持停用並修正 / Failed, keep disabled pending correction ☐ 工程判定待決 / Engineering disposition required

偏差／維修單號：____________________　操作者簽名：____________________　覆核者：____________________　日期：____________________

所有照片與影片存入 `builds/soft_gripper/photos/`，檔名包含日期、測試編號及循環。保存序列監控紀錄、韌體版本、實際壓力／力曲線、校正砝碼資料與失敗事件。不得只保留剪輯過的成功影片。

## 測試流程圖 / Test workflow diagrams

### 1. 安全閘門 / Safety gate
```mermaid
flowchart TD
    A[開始 / Start] --> B{額定壓力與風險控制已確認?}
    B -->|否 / No| X[停止並隔離設備 / Stop and isolate]
    B -->|是 / Yes| C{急停可用且工作區隔離?}
    C -->|否 / No| X
    C -->|是 / Yes| D[斷電檢查與低壓啟動 / Inspect and power up]
    D --> E{無異常動作或讀值?}
    E -->|否 / No| X
    E -->|是 / Yes| F[進入測試序列 / Enter test sequence]
```

### 2. 測試狀態轉移 / Test state transitions
```mermaid
stateDiagram-v2
    [*] --> Isolated
    Isolated --> Idle: wiring and checks pass
    Idle --> Approach: approved command
    Approach --> SoftContact: validated contact signal
    SoftContact --> Grip: force condition met
    Grip --> Hold: pressure and force stable
    Hold --> Release: release command
    Release --> Idle: safe pressure confirmed
    Approach --> Fault: timeout or sensor fault
    SoftContact --> Fault: limit exceeded
    Grip --> Fault: pressure limit or slip fault
    Hold --> Fault: slip or instability
    Fault --> Isolated: stop, depressurize, investigate
```

### 3. 感測與控制回路 / Sensing and control loop
```mermaid
sequenceDiagram
    participant Op as Operator
    participant MCU as Arduino controller
    participant P as Pressure sensor
    participant F as Force sensor
    participant V as Pump and valves
    Op->>MCU: approved command
    MCU->>P: read pressure
    MCU->>F: read contact force
    P-->>MCU: calibrated kPa(g)
    F-->>MCU: calibrated N
    MCU->>MCU: check limits and state conditions
    alt within limits
        MCU->>V: bounded output command
        V-->>P: pneumatic response
    else fault or limit exceeded
        MCU->>V: defined safe output
        MCU-->>Op: fault indication
    end
```

### 4. 升降壓特性量測 / Pressure-sweep characterization
```mermaid
flowchart LR
    A[Zero and record baseline] --> B[Increase pressure one step]
    B --> C[Wait for steady angle]
    C --> D[Record pressure, angle, force]
    D --> E{At approved ceiling?}
    E -->|No| B
    E -->|Yes| F[Decrease pressure in same steps]
    F --> G[Record steady readings]
    G --> H{Four cycles complete?}
    H -->|No| B
    H -->|Yes| I[Compare repeatability and hysteresis]
```

### 5. 故障處置與重測 / Fault handling and retest
```mermaid
flowchart TD
    A[異常或 FAIL / Fault or FAIL] --> B[停止命令、隔離能源 / Stop command and isolate energy]
    B --> C[安全卸壓並固定手臂 / Depressurize safely and secure arm]
    C --> D[記錄讀值、韌體及事件 / Log readings, firmware, event]
    D --> E{根因已修正並覆核?}
    E -->|否 / No| F[保持停用 / Keep disabled]
    E -->|是 / Yes| G[重做受影響測試 / Repeat affected tests]
    G --> H{通過?}
    H -->|否 / No| A
    H -->|是 / Yes| I[簽核並保存證據 / Sign off and archive evidence]
```

## References

[1]: https://cdn.standards.iteh.ai/samples/59970/06ad76004ab746ff90b82cf44a8b0752/ISO-13850-2015.pdf "ISO 13850:2015 Emergency stop function"
[2]: https://www.cencenelec.eu/media/CEN-CENELEC/Areas%20of%20Work/CENELEC%20sectors/Mechanical%20and%20Machines/Documents/Quicklinks/eniso12100relationmachinerydirective.pdf "CEN-CENELEC guidance on EN ISO 12100 risk assessment and risk reduction"
[3]: https://pmc.ncbi.nlm.nih.gov/articles/PMC10050439/ "Mak et al. Adaptive control of a soft pneumatic actuator using experimental characterization"
[4]: https://cdn.standards.iteh.ai/samples/22244/d058a9d8bacf41cd85def67ab70afc87/ISO-9283-1998.pdf "ISO 9283:1998 Manipulating industrial robots performance criteria and test methods"
