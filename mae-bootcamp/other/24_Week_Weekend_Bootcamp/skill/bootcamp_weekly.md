# Bootcamp Weekly Skill — Deep Study Format

> **用途 / Purpose.** 本文是 24 週週末 bootcamp 的「每週內容技能」設計指南，不是 24 週課程地圖，也不聲稱描述尚未提供的生產程式碼。它說明如何把固定週次、MAE 學習主題、可觀察的實作和回饋組成可測試、可重播的週度交付。CUHK MAE 的機器人課涵蓋座標轉換、正逆運動學、Jacobian、奇異點及軌跡生成；原型課涵蓋機械結構、電路與程式。因此，下方範例以機械振動與機器人為代表，週次僅為排程模型示例。[1]

## 範圍與設計前提

「技能」在這裡指每週產生學習包的工作流程。若執行器每週觸發一次，輸出仍須處理重跑、漏跑、時區、重複交付及學員進度；這些是待設計的要求，不是已知實作特性。文中以 24 週、每階段 6 週、階段邊界於第 7、13、19 週為示例配置。起始日期應由課程負責人確認後寫入正式設定；原始日期若只作示例，不可當成已核定 cohort 日程。

### 週次與相位定義

給定日期時間 `now`、含時區的開始時刻 `start`，以及週長 `Δ = 7 days`，週次為：

\[
W(t)=\left\lfloor\frac{t-t_0}{\Delta}\right\rfloor+1,\qquad 1\leq W\leq24.
\]

當 `t < t₀` 時尚未開始；當 `W > 24` 時課程已結束。相位函數為

\[
\Phi(W)=\left\lfloor\frac{W-1}{6}\right\rfloor+1.
\]

相位 1–4 分別對應 W1–6、W7–12、W13–18、W19–24。此數學模型採用絕對經過時間週；若要求「香港星期六 09:00」的本地牆上時間，應以具名時區排程，不應假設每次觸發等於 UTC 固定加 604,800 秒。RFC 5545 將重複事件的起點、規則與時區資訊分開描述；Python 亦區分帶時區與不帶時區的 datetime。[2] [3]

## 5MM — Five Mental Models

### MM-1. 週度排程是有限狀態機

把課程看成有限狀態機，可把「尚未開始、W1–W24、已結束」的邊界明確化。由固定起點推算週次的單位檢查是 `秒 / (秒/週) = 週`；當 `t₀ = 2026-06-13T09:00:00+08:00`，W1 的本地起點是 2026-06-13 09:00，七日後才是 W2。這個日期是算例，不是對 cohort 日期的確認。

狀態轉換應以週次區間為準，不依賴執行次數。若工作因故在同一週執行兩次，兩次都應查到同一個 `W`；訊息交付仍須以唯一鍵去重。Lamport 於 1978 年分析的是分散式系統事件的「happened-before」偏序與邏輯時鐘，並非課程 cron 的直接設計規範；其有用啟示是不要把不同機器的事件先後簡化成未校準的本地時鐘。[4]

### MM-2. 排程觸發與日曆語意分離

觸發器負責何時醒來，日期解析器負責現在是哪個課程週，課程資料負責該週學甚麼，交付層負責可靠送達。四者分離可讓「補跑 W8」不等於「現在時間已進入 W8」。以 Asia/Hong_Kong 為服務時區時，程式應保存具時區時間；日曆重複事件也應明確帶上時區識別碼。RFC 5545 第 3.2.19 節要求非 UTC、非浮動時間的日期時間指定 `TZID`，並提醒缺少時區規則會導致不同解讀。[2] [3]

一週是 `7 × 24 × 60 × 60 = 604,800 s`。若課程契約定義為「固定 168 小時」，此常數可用；若契約定義為「每個本地星期六同一鐘點」，應由日曆規則求下一次，而非直接加 604,800 秒。香港目前不使用夏令時間，但可攜系統仍應把時區作明確資料，而非把 `UTC+8` 文字當成地區時區資料庫。[2] [3]

### MM-3. 週度學習包是需求追溯鏈

一份週度包由學習成果串接核心概念、任務、證據與回饋。例：成果「估算單自由度系統的阻尼比」→概念「自由衰減與對數衰減率」→任務「由量測峰值算 ζ」→證據「計算表與程式輸出」→評分規準「單位正確、模型假設明示、結果合理」。這與 NASA 系統工程手冊的需求管理、雙向追溯、驗證及驗收思路相容；手冊明確區分確認產品是否符合要求與確認產品是否符合利害關係人使用期待。[5]

設每週最多安排 `H = 4 h` 自學時間，單項活動估時為 `hᵢ`，則應先檢查 `Σhᵢ ≤ H`，再選內容。這不是通用學習定律，而是明示的資源約束；可用學員每週實際完成時間逐期修正估時。課程索引可保留較多候選內容，但交付包只列已對應到成果及完成證據的必做項。

### MM-4. 工程技能依「模型—計算—驗證」遞進

機械工程的週度活動應要求學員從物理假設建立模型，再做可重現計算，最後以極限情況、量綱或獨立方法檢查結果。以彈簧—質量—阻尼系統為例：

\[
m\ddot{x}+c\dot{x}+kx=F(t),\quad \omega_n=\sqrt{k/m},\quad \zeta=\frac{c}{2\sqrt{km}}.
\]

取 `m = 1.0 kg`、`k = 100 N/m`、`c = 2 N·s/m`，得 `ωₙ = 10 rad/s`、`ζ = 0.10`，為欠阻尼。MIT OpenCourseWare 的 Engineering Dynamics 單元以單自由度系統、靜平衡位置及阻尼響應為主題，適合作為延伸教材。[6] 學習階段可由辨識方程、套用數值、解釋模型誤差逐步提高要求；不要把任何特定學者的階段模型硬套成每位學員都必經的線性階梯。

### MM-5. 冪等內容計算不等於冪等交付

若內容函數 `g(week, version)` 只依週次與課程版本決定，重跑可得到同一份內容。冪等性定義是相同請求不重複改變狀態；例如出站紀錄以 `(cohort_id, week, version)` 作唯一鍵。僅僅「從日期重算週次」不能保證訊息不會重複送達，也不能保證學員進度不會被覆蓋。設計需分開保存課程版本、交付紀錄與學員完成狀態，並記錄重跑原因。

## 3DG — Three Design Disagreements

### DG-1. 固定節奏或掌握度推進

固定節奏讓小組同週做同一 lab，便於共用設備與同儕討論；掌握度推進則讓完成先修檢核的學員提早進階。兩者衝突在排程用途：若主要目標是共同週末實作，固定日曆較容易協調；若主要目標是個別補強，固定週次不應阻止重做前置單元。折衷做法是「共同主題週 + 個人補救路徑」：主題不跳週，診斷錯題則觸發短補充練習。課程團隊應比較重測表現與實作完成率，而非只看打卡數。

### DG-2. 單一週包或分散提醒

單一週包一次交代目標、閱讀、操作與提交格式，降低通知量，也讓學員掌握全週工作量。分散提醒可在週中安排短回想，減少所有活動擠在週末前。Karpicke 與 Blunt 於 2011 年比較提取練習與概念圖式精緻研讀，發現提取練習在其科學文本測驗情境中帶來較高的有意義學習；研究並沒有證明「每週必須發兩則訊息」或固定百分比效果。[7] 可測試一週包加一次週中提取題，並用延遲測驗比較，而不是預先宣稱最佳節奏。

### DG-3. 完全自動化或人工審核

自動選題可降低每週編輯成本，但錯誤映射會讓學員收到不符先修的作業。人工審核增加維護負擔，卻可檢查安全、設備可得性與課程時數。合理界線是自動生成「候選包」，在初次開課、課程來源更新或危險性實作變更時要求負責教師核准。每次核准應留下版本、來源、預估時數和變更紀錄；不可把生成文字直接視為實驗安全程序。

## 10Q — Ten Probing Questions

### Q1. 為何週次要從明確起點計算？

**答：**明確起點與 7 日週長使週次可由日期重算，避免一個遺失的 `current_week` 狀態永久造成偏移。公式只適用於定義清楚的起點與週界；課程管理者仍須確認時區和第一週起算規則。

### Q2. 開始日若是星期六，如何證明？

**答：**用日期函式檢查 `weekday() == 5`，因 Python 的 `date.weekday()` 以星期一為 0、星期日為 6。`2026-06-13` 回傳 5。這只驗證日曆星期，不證明此日期已獲 cohort 核准。[3]

### Q3. 為何不直接用 UTC 時間戳相減處理所有週度事件？

**答：**時間戳相減適合固定經過時長；本地固定鐘點的日曆週則需時區規則。IETF RFC 5545 的重複事件模型將 `DTSTART`、`RRULE` 與 `TZID` 分開指定，避免把日曆意圖藏在秒數常數裡。[2]

### Q4. 如何定義週包的完成？

**答：**使用可觀察證據，而非閱讀時間。例如交付一份振動計算 notebook，含模型參數、自然頻率、阻尼比與單位檢查。NASA 手冊將驗證要求與驗收產品連結；課程也應把每項成果連至評量證據。[5]

### Q5. 何謂可重現的工程練習？

**答：**資料、參數、公式、程式版本和預期輸出都可取得，另一位學員能重做並得到同一數值（在明示的數值容差內）。若要求隨機模擬，必須固定並記錄亂數種子。

### Q6. 週次計算與學員進度應否放在同一變數？

**答：**不應。週次是 cohort 日曆狀態；進度是個人狀態。學員可在課程週次 W8 時補交 W6。資料模型應分別記錄 `scheduled_week` 與 `learner_completed_week`，以免補交被誤認成排程倒退。

### Q7. 技能重跑兩次，怎樣避免重複通知？

**答：**內容渲染應是純函數；發送前以 `(cohort, week, version)` 查交付日誌，並以唯一鍵或冪等 token 抑制重送。若需要重新發佈，建立新版本或明確的人工重播事件，不要偷偷覆蓋舊紀錄。

### Q8. 一個有效機械工程週任務應有哪些欄位？

**答：**至少包括先備知識、學習成果、設備或模擬器、輸入資料、操作步驟、預期量測、提交格式、安全要求和評分規準。CUHK MAEG3060 列出正逆運動學、Jacobian、奇異點及軌跡生成；MAEG2050 描述團隊機器人設計與原型技能，這些官方課程說明可用來校準主題範圍。[1]

### Q9. 如何判斷每週負荷超標？

**答：**將閱讀、推導、模擬、除錯及提交分別估時計時，計算總和 `H_week = Σhᵢ`，再用實際完成紀錄檢查偏差。若預估 4 小時而學員中位數耗時 7 小時，先刪減或拆分任務，再增加提醒。

### Q10. 週度技能成效要量甚麼？

**答：**至少量測延遲概念測驗、實作完成率、錯誤類型及實際耗時。提醒準時率只代表系統運作，不代表學習成效。若比較單包與分散提醒，兩組需用相同內容與評量，並報告樣本數及測量時間。

## 5DD — Five Deep Dives / 中英對照

### DD-1. 日曆週與時間間隔不是同一個規格

**EN.** A weekly job often hides two different requirements: “run every 168 hours” and “run every Saturday at 09:00 in the cohort’s local time.” The first is elapsed-time arithmetic. The second is a calendar recurrence tied to a time zone. Store a named zone and use a recurrence implementation that honors it. RFC 5545 specifies a time-zone identifier for local date-times and warns that omitting time-zone definitions can produce inconsistent interpretations. Python describes an aware datetime as one that can locate itself relative to other aware datetimes; a naive datetime cannot identify a unique instant without an external convention.[2] [3]

**中文.** 每週排程可能其實代表兩種要求：「每隔 168 小時執行」和「每個本地星期六 09:00 執行」。前者是經過時間運算，後者是綁定時區的日曆規則。設定應保存具名時區，並使用遵守時區的重複排程工具。RFC 5545 規定本地日期時間要有時區識別碼；Python 文件亦指出，帶時區時間可定位到明確時刻，不帶時區時間則需外部慣例解讀。[2] [3]

### DD-2. 週包應由可驗收成果驅動

**EN.** A topic title is not a learning outcome. “Study vibration” does not tell the learner what evidence to produce. A measurable outcome is: “Given measured peaks from a free-decay trace, estimate the logarithmic decrement and damping ratio, report units, and compare the estimate with the model.” The trace links the outcome to the task and acceptance criteria. NASA’s Systems Engineering Handbook treats requirements management as traceability across product realization and distinguishes verification from validation; a bootcamp can use the same discipline at smaller scale.[5]

**中文.** 主題名稱不是學習成果。「研習振動」沒有說明要交甚麼證據。可量度的成果可以是：「由自由衰減曲線的峰值估算對數衰減率與阻尼比，列出單位，並與模型比較。」追溯鏈把成果、任務和通過準則連在一起。NASA《Systems Engineering Handbook》將需求管理與產品實現中的追溯相連，並區分驗證與確認；bootcamp 可按小型課程規模採用這種做法。[5]

### DD-3. 機械振動是由物理模型到數值結果的練習

**EN.** For a linear single-degree-of-freedom oscillator, `m ẍ + c ẋ + kx = F(t)`. With `m = 1 kg`, `c = 2 N·s/m`, and `k = 100 N/m`, the undamped natural frequency is `ωₙ = √(k/m) = 10 rad/s`; the damping ratio is `ζ = c/(2√(km)) = 0.10`. The units check: `√(N/m ÷ kg) = √(kg·m/s²/m/kg) = 1/s`, equivalent to rad/s. MIT OpenCourseWare’s Engineering Dynamics course includes the SDOF equation of motion, free response, and damping-ratio estimation as mechanical-vibration topics.[6]

**中文.** 線性單自由度振子滿足 `m ẍ + c ẋ + kx = F(t)`。取 `m = 1 kg`、`c = 2 N·s/m`、`k = 100 N/m`，無阻尼自然角頻率為 `ωₙ = √(k/m) = 10 rad/s`，阻尼比為 `ζ = c/(2√(km)) = 0.10`。量綱檢查為 `√(N/m ÷ kg) = √(kg·m/s²/m/kg) = 1/s`，即 `rad/s`。MIT OCW 的 Engineering Dynamics 振動單元涵蓋單自由度運動方程、自由響應及阻尼比估算。[6]

### DD-4. 提取練習應檢查理解，不應附會成效量值

**EN.** Karpicke and Blunt’s 2011 Science study compared retrieval practice with elaborative studying using concept maps. They reported greater meaningful learning from retrieval practice for the science texts and tests in their experiments, including comprehension and inference questions. That finding supports asking a learner to reconstruct a model from memory before consulting notes. It does not establish a universal percentage gain, nor does it identify one optimal notification schedule.[7]

**中文.** Karpicke 與 Blunt 於 2011 年在《Science》比較提取練習與使用概念圖的精緻研讀。他們在其科學文本與測驗條件中發現，提取練習帶來較高的有意義學習表現，題目包括理解與推論。這支持先要求學員憑記憶重建模型，再查看筆記；研究沒有給出適用所有情境的固定提升百分比，也沒有證明唯一最佳通知節奏。[7]

### DD-5. 冪等重跑要有明確的資料邊界

**EN.** Recomputing a week number from a date makes the schedule reproducible only if the start date, time zone, week-boundary rule, and curriculum version remain fixed. A delivery side effect is separate: sending the same message twice is still a duplicate even if its text is identical. Use a stable key such as `(cohort_id, week_number, curriculum_version)` for the delivery record. Keep learner progress in a separate record so that backfills and retries cannot silently overwrite completion history.

**中文.** 由日期重算週次，只有在起始時間、時區、週界規則和課程版本固定時才可重現。訊息傳送屬於另一種副作用：即使文字相同，送兩次仍是重複交付。交付紀錄可用 `(cohort_id, week_number, curriculum_version)` 作穩定鍵。學員進度應另存，避免補跑或重試無聲覆蓋完成紀錄。

## 10SL — Ten Self-Test Solutions

每個 Python 範例都可獨立用 `python3` 執行。程式只用 Python 標準函式庫；數值驗收以明確輸出或 assertion 表達。

### SL-1. 由具時區日期時間計算週次

**題目 / Given.** 起點為 2026-06-13 09:00 HKT；計算七日後的週次。

\[
W=\left\lfloor\frac{t-t_0}{604800\,s}\right\rfloor+1=2.
\]

```python
from datetime import datetime, timedelta, timezone

hkt = timezone(timedelta(hours=8))
start = datetime(2026, 6, 13, 9, 0, tzinfo=hkt)
now = start + timedelta(days=7)
week = (now - start) // timedelta(days=7) + 1
print(week)
assert week == 2
```

**答案 / Answer.** 輸出 `2`。本例使用固定 UTC+8 算術；生產日曆排程宜使用 `zoneinfo.ZoneInfo("Asia/Hong_Kong")` 的具名時區。[3]

### SL-2. 將週次映射到 6 週相位

**題目 / Given.** `W = 18`，求相位。

\[
\Phi=\lfloor(18-1)/6\rfloor+1=3.
\]

```python
def phase(week: int) -> int:
    if not 1 <= week <= 24:
        raise ValueError("week must be in 1..24")
    return (week - 1) // 6 + 1

print(phase(18))
assert [phase(w) for w in (1, 6, 7, 12, 13, 18, 19, 24)] == [1, 1, 2, 2, 3, 3, 4, 4]
```

**答案 / Answer.** W18 屬第 3 階段；邊界測試涵蓋四個階段的首尾週。

### SL-3. 驗證課程開始日星期幾

**題目 / Given.** 驗證示例日期 2026-06-13 是否星期六。

```python
from datetime import date

epoch = date(2026, 6, 13)
print(epoch.strftime("%A"), epoch.weekday())
assert epoch.weekday() == 5  # Monday=0, Saturday=5
```

**答案 / Answer.** `Saturday 5`。日期正確不等於排程已獲核准；兩者是不同檢查。

### SL-4. 由質量與剛度求自然角頻率

**題目 / Given.** `m = 1 kg`、`k = 100 N/m`，求 `ωₙ`。

\[
\omega_n=\sqrt{k/m}=10\,rad/s,\qquad f_n=\omega_n/(2\pi)=1.592\,Hz.
\]

```python
from math import pi, sqrt

m = 1.0       # kg
k = 100.0     # N/m
omega_n = sqrt(k / m)
f_n = omega_n / (2 * pi)
print(f"omega_n={omega_n:.3f} rad/s; f_n={f_n:.3f} Hz")
assert abs(omega_n - 10.0) < 1e-12
assert abs(f_n - 1.592) < 0.001
```

**答案 / Answer.** `ωₙ = 10 rad/s`，`fₙ ≈ 1.592 Hz`。角頻率和頻率不能混用。

### SL-5. 求阻尼比並分類自由響應

**題目 / Given.** `m = 1 kg`、`k = 100 N/m`、`c = 2 N·s/m`。

\[
\zeta=\frac{c}{2\sqrt{km}}=0.10<1.
\]

```python
from math import sqrt

m, k, c = 1.0, 100.0, 2.0
zeta = c / (2 * sqrt(k * m))
kind = "underdamped" if zeta < 1 else "critical" if zeta == 1 else "overdamped"
print(f"zeta={zeta:.3f}; {kind}")
assert abs(zeta - 0.1) < 1e-12
assert kind == "underdamped"
```

**答案 / Answer.** `ζ = 0.10`，系統欠阻尼；分類係數需使用同一套線性黏性阻尼模型。[6]

### SL-6. 求阻尼自然角頻率與週期

**題目 / Given.** 使用 SL-4、SL-5 數值，求 `ω_d` 與週期 `T_d`。

\[
\omega_d=\omega_n\sqrt{1-\zeta^2}=9.950\,rad/s,\quad T_d=2\pi/\omega_d\approx0.6315\,s.
\]

```python
from math import pi, sqrt

omega_n, zeta = 10.0, 0.1
omega_d = omega_n * sqrt(1 - zeta**2)
period = 2 * pi / omega_d
print(f"omega_d={omega_d:.3f} rad/s; T_d={period:.4f} s")
assert abs(omega_d - 9.949874) < 1e-5
assert abs(period - 0.6315) < 0.001
```

**答案 / Answer.** 阻尼角頻率約 `9.950 rad/s`，阻尼振動週期約 `0.6315 s`。

### SL-7. 由相鄰峰值估算對數衰減率

**題目 / Given.** 相鄰同方向峰值 `x₁ = 10 mm`、`x₂ = 7.30 mm`。

\[
\delta=\ln(x_1/x_2)=0.3155,\quad \zeta=\frac{\delta}{\sqrt{4\pi^2+\delta^2}}\approx0.0501.
\]

```python
from math import log, pi, sqrt

x1, x2 = 10.0, 7.30  # mm; ratio is dimensionless
log_dec = log(x1 / x2)
zeta = log_dec / sqrt((2 * pi)**2 + log_dec**2)
print(f"delta={log_dec:.4f}; zeta={zeta:.4f}")
assert abs(zeta - 0.0501) < 0.001
```

**答案 / Answer.** 對數衰減率約 0.3155，阻尼比約 0.0501。兩峰需為相鄰同方向峰值。

### SL-8. 求彈簧儲能並作量綱檢查

**題目 / Given.** `k = 200 N/m`、壓縮量 `x = 0.10 m`。

\[
U=\tfrac12kx^2=1.00\,J.
\]

```python
k, x = 200.0, 0.10
energy = 0.5 * k * x**2
print(f"U={energy:.2f} J")
assert abs(energy - 1.0) < 1e-12
```

**答案 / Answer.** 儲能為 `1.00 J`；`(N/m)·m² = N·m = J`。

### SL-9. 平面 2R 機械臂正運動學

**題目 / Given.** 連桿長 `L₁ = 0.30 m`、`L₂ = 0.20 m`，關節角 `θ₁ = 30°`、`θ₂ = 60°`。求末端座標。

\[
x=L_1\cos\theta_1+L_2\cos(\theta_1+\theta_2)=0.2598\,m,
\]
\[
y=L_1\sin\theta_1+L_2\sin(\theta_1+\theta_2)=0.3500\,m.
\]

```python
from math import cos, radians, sin

L1, L2 = 0.30, 0.20
t1, t2 = radians(30), radians(60)
x = L1 * cos(t1) + L2 * cos(t1 + t2)
y = L1 * sin(t1) + L2 * sin(t1 + t2)
print(f"x={x:.4f} m; y={y:.4f} m")
assert abs(x - 0.2598076) < 1e-6
assert abs(y - 0.35) < 1e-12
```

**答案 / Answer.** 末端位置約 `(0.2598, 0.3500) m`。關節角採弧度輸入三角函式。[1]

### SL-10. 用等時間步長求平均機械功率

**題目 / Given.** 轉軸扭矩 `τ = 2.0 N·m`，角速度 `ω = 150 rpm`。求功率。

\[
\omega=150\frac{2\pi}{60}=5\pi\,rad/s,\qquad P=\tau\omega=31.42\,W.
\]

```python
from math import pi

torque = 2.0            # N m
speed_rpm = 150.0
omega = speed_rpm * 2 * pi / 60
power = torque * omega
print(f"omega={omega:.3f} rad/s; P={power:.2f} W")
assert abs(power - 31.4159) < 0.001
```

**答案 / Answer.** 軸功率約 `31.42 W`。此值假設給定扭矩與轉速同時成立且忽略傳動損失。

## 5MR — Five Mermaid Diagrams

### MR-1. Flowchart — 從觸發到可驗收週包

```mermaid
flowchart TD
    A[排程觸發] --> B[讀取時區與 cohort 起點]
    B --> C{週次在 1 到 24 之內？}
    C -- 否 --> D[回報未開始或已結束]
    C -- 是 --> E[查詢週成果與前置條件]
    E --> F[組成概念、實作、交付證據]
    F --> G{交付鍵已存在？}
    G -- 是 --> H[記錄重跑並避免重複通知]
    G -- 否 --> I[發送並寫入交付紀錄]
    I --> J[學員提交可驗收證據]
    J --> K[回饋與進度分開更新]
```

### MR-2. State diagram — 24 週排程狀態

```mermaid
stateDiagram-v2
    [*] --> 未開始
    未開始 --> W1_W6: 到達課程起點
    W1_W6 --> W7_W12: 完成六週日曆區間
    W7_W12 --> W13_W18: 完成十二週日曆區間
    W13_W18 --> W19_W24: 完成十八週日曆區間
    W19_W24 --> 已結束: 超過第二十四週
    已結束 --> [*]
    state W1_W6 {
        [*] --> Phase1
        Phase1: 基礎建模與量綱
    }
    state W7_W12 {
        [*] --> Phase2
        Phase2: 感測、致動與控制
    }
    state W13_W18 {
        [*] --> Phase3
        Phase3: 機器人運動學與模擬
    }
    state W19_W24 {
        [*] --> Phase4
        Phase4: 系統整合與驗證
    }
```

### MR-3. Sequence diagram — 去重與重播

```mermaid
sequenceDiagram
    participant Clock as 日曆觸發器
    participant Skill as Weekly Skill
    participant Calendar as 時區與週次服務
    participant Store as 交付紀錄
    participant Learner as 學員
    Clock->>Skill: 執行一次或重試
    Skill->>Calendar: 查 cohort 的本地時間與週次
    Calendar-->>Skill: 週次、相位、課程版本
    Skill->>Store: 查詢 cohort-week-version 鍵
    alt 已交付
        Store-->>Skill: 已存在
        Skill-->>Clock: 不重複發送並記錄重跑
    else 尚未交付
        Store-->>Skill: 無紀錄
        Skill->>Learner: 發送週包
        Skill->>Store: 寫入交付時間與唯一鍵
    end
```

### MR-4. Class diagram — 資料責任分界

```mermaid
classDiagram
    class Schedule {
        +timezone_id
        +start_at
        +week_number(now)
        +phase(week)
    }
    class CurriculumWeek {
        +week_number
        +version
        +outcomes
        +activities
        +evidence
    }
    class DeliveryRecord {
        +cohort_id
        +week_number
        +version
        +sent_at
        +idempotency_key
    }
    class LearnerProgress {
        +learner_id
        +completed_items
        +evidence_uri
        +feedback
    }
    Schedule --> CurriculumWeek : selects
    CurriculumWeek --> DeliveryRecord : renders
    LearnerProgress ..> CurriculumWeek : demonstrates
    DeliveryRecord ..> LearnerProgress : does_not_overwrite
```

### MR-5. Requirement traceability — 目標到評量證據

```mermaid
flowchart LR
    A[成果：估算阻尼比] --> B[概念：自由衰減模型]
    B --> C[活動：量測相鄰峰值]
    C --> D[計算：對數衰減率]
    D --> E[程式：重算與單位檢查]
    E --> F[證據：表格、程式輸出、假設]
    F --> G{評量準則通過？}
    G -- 是 --> H[標記成果達成]
    G -- 否 --> I[針對錯誤類型補練]
    I --> C
```

## References

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK Department of Mechanical and Automation Engineering Programme and Course Descriptions"
[2]: https://datatracker.ietf.org/doc/html/rfc5545 "RFC 5545 Internet Calendaring and Scheduling Core Object Specification"
[3]: https://docs.python.org/3/library/datetime.html "Python datetime Basic Date and Time Types"
[4]: https://dl.acm.org/doi/10.1145/359545.359563 "Lamport Time Clocks and the Ordering of Events in a Distributed System"
[5]: https://www.nasa.gov/wp-content/uploads/2018/09/nasa_systems_engineering_handbook_0.pdf "NASA Systems Engineering Handbook"
[6]: https://ocw.mit.edu/courses/2-003sc-engineering-dynamics-fall-2011/pages/mechanical-vibration/ "MIT OpenCourseWare Engineering Dynamics Mechanical Vibration"
[7]: https://pubmed.ncbi.nlm.nih.gov/21252317/ "Karpicke and Blunt Retrieval Practice Produces More Learning Than Elaborative Studying with Concept Mapping"
