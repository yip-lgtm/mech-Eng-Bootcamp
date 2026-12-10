# Bootcamp Sunday Summary Skill

> **用途 / Purpose:** 本文件說明 24-Week Weekend Bootcamp 的星期日週結提醒、回覆格式、程式介面及 progress 變更驗收。它是技能操作指南，不是 MAEG 課程講義，也不會取代實際週次進度表。
>
> **目前排程 / Schedule:** 每星期日 20:00，時區 `Asia/Hong_Kong`；OpenClaw cron 為 `0 20 * * 0`。Cron 只負責觸發提醒。解析回覆及寫檔必須由呼叫端明確執行。

## 功能邊界與檔案位置

流程分成三件不同的事：OpenClaw 在排定時間送出提醒；使用者以週次、課程、模擬器進度、阻礙和感受分數回覆；Python 函式解析文字並嘗試更新進度檔。排程成功不代表訊息已送達，解析成功也不代表預期的 repo 檔案已被更新。

本技能的程式與設定位於 `mae-bootcamp/other/24_Week_Weekend_Bootcamp/skill/`：`bootcamp_sunday_summary.py` 是程式，`CRON_SETUP.md` 是 OpenClaw 排程範例。本 bootcamp 進度表位於 `mae-bootcamp/other/24_Week_Weekend_Bootcamp/progress.md`。請勿把它與 `mae-bootcamp/other/progress/Bootcamp_Progress.md` 混為一談；兩者用途和路徑不同。

目前 Python 檔的 `PROGRESS_MD` 常數仍指向另一個專案的 `/app/data-intelligence-architect/.../progress.md`。在部署環境確認該常數已指向實際目標檔之前，不可宣稱本 repo 的 `progress.md` 已由程式更新。這份技能指南只說明現有介面和驗證方式，不修改程式或 cron 設定。

## 星期日使用流程

1. 在 OpenClaw Gateway 確認名為 `Bootcamp_Sunday_Summary` 的工作已存在並啟用。`CRON_SETUP.md` 使用 `openclaw cron add` 別名，排程為 `0 20 * * 0`，時區為 `Asia/Hong_Kong`，system event 為 `bootcamp_sunday_summary`。
2. 週日提醒應指明週次和日期，並要求使用者只回報當週完成的內容。日期必須以 bootcamp 週表為準，不可僅以訊息傳送日推斷補課週次。
3. 收到回覆後確認 `Week N` 與待更新的週表列一致。若回覆未列週次，或週次超出 1–24，先請使用者澄清，不執行寫入。
4. 將原始回覆留存於對話或週記，再呼叫 `parse_user_summary(N, text)`。檢查回傳值為 `True`，並核對函式回報的路徑與目標檔案。
5. 開啟 `progress.md`，確認只有指定週次的狀態和備註改變；確認課程代碼、文字及狀態正確後才視為完成。寫入失敗時保留原回覆，改用人工更新並記錄原因。

### 流程圖 / Workflow

```mermaid
flowchart TD
    A[Sunday 20:00 HKT trigger] --> B[Send week-specific prompt]
    B --> C[Receive learner reply]
    C --> D{Week number is valid and confirmed?}
    D -->|No| E[Ask for clarification; do not write]
    D -->|Yes| F[Parse fields]
    F --> G{Progress path is the intended repo file?}
    G -->|No| H[Stop; record path mismatch]
    G -->|Yes| I[Update one weekly row]
    I --> J[Read back and verify row]
```

## 回覆格式與解析規則

使用下列格式。欄位可留空，但至少一項必須有內容；課程代碼請按實際修讀項目填寫。`Feeling` 使用 1–10 整數表示，並不是程式現行版本會驗證的範圍。

```text
Week 7 Done:
- Courses: MAEG3050
- Simulator: Compared two PID gains; saved step-response plot
- Blocker: Need to check motor model units
- Feeling: 7
```

`parse_user_summary(week_num, user_text)` 逐行尋找以 `Courses:`、`Simulator:`、`Blocker:`、`Feeling:` 開始的欄位名稱，不區分大小寫。欄位值會作為文字寫入備註。現有程式不會從文字讀取並核對 `Week N Done:` 標題，也不會驗證週次、感受分數、課程代碼或 Markdown 表格跳脫字元。因此呼叫前必須自行核對週次和資料內容；含有 `|` 的欄位值可能破壞 Markdown 表格欄位，應先改寫成逗號或斜線。

沒有任何非空資料時，解析器回傳 `False` 和格式提示。至少一個欄位有資料時，程式會嘗試更新該週列，並把狀態設為 `✅`。目前不存在依「部分完成」自動設定 `🟡` 的邏輯；不要把舊文件中提到的狀態轉換視為已實作功能。

## 程式介面與手動觸發

從技能資料夾執行以下命令，會輸出當前日期、推算週次、階段狀態及提醒文字。現有 `main()` 使用主機本地日期，不會自行指定 `Asia/Hong_Kong`。若主機時區不正確，這項輸出便可能在香港時間午夜附近落入錯誤日期。

```bash
cd /app/skills
python3 bootcamp_sunday_summary.py
```

在互動式 Python 或受控測試中可直接使用函式。不要在未核實 `PROGRESS_MD` 的環境呼叫會寫檔的 `parse_user_summary`。

```python
from bootcamp_sunday_summary import (
    get_current_week,
    get_phase,
    generate_summary_prompt,
)

print(get_current_week())
print(get_phase(7))
print(generate_summary_prompt(7))
```

函式介面如下：`get_current_week(today=None)` 回傳 `(week_num, status)`；`get_phase(week_num)` 回傳 `(phase_num, phase_name)`；`generate_summary_prompt(week_num)` 產生開始前、進行中或結束後的訊息；`parse_user_summary(week_num, user_text)` 解析並呼叫寫檔函式；`update_progress_md(...)` 直接修改由 `PROGRESS_MD` 指定的檔案。`update_progress_md` 以整份檔案讀取後再寫回，沒有原子替換、備份或並行寫入保護。正式使用前需確認部署路徑、備份策略及單一寫入者安排。

## 週次與階段定義

程式常數設定 `BOOTCAMP_START = 2026-06-13`、`TOTAL_WEEKS = 24`。週次以相隔七日的區間推算：

\[
N = \left\lfloor \frac{(d-d_0).days}{7} \right\rfloor + 1
\]

其中 `d` 是主機本地日期，`d₀` 是 2026-06-13。早於開始日回傳週次 `0` 與 `not_started`；第 1 至 24 週回傳 `active`；從 2026-11-28 起回傳 `25` 與 `completed`。階段界線為第 1–6 週 Phase 1、第 7–12 週 Phase 2、第 13–18 週 Phase 3、第 19–24 週 Phase 4。程式中的階段名稱依序為 Foundations、Mechatronics & Control、Robotics & Advanced、Integration & FYP。

本 repo 的 `progress.md` 列出 Week 1 日期為 2026-06-13，Week 24 起始日為 2026-11-21。按程式的七日分段，2026-11-22 至 2026-11-27 仍是 Week 24，2026-11-28 起才超過 24 週。進度表另行說明原先寫成 2026-11-28 的結束日期比第 24 週起始日晚一週。這份進度表是自學安排，不代表 CUHK 正式課程要求。若排程遲送或使用者補課，仍以 progress 表列出的週次和實際完成日記錄，不要為配合觸發日期而重新編號。

## 時區及排程核對

`Asia/Hong_Kong` 是排程指定的 IANA 時區。Cron 的五欄 `0 20 * * 0` 表示星期日 20:00；時區由 OpenClaw 工作的 `--tz` 選項指定。Linux cron 實作亦有自己的 `CRON_TZ` 行為，不能假設所有 scheduler 都使用相同時區設定方式。[1] OpenClaw 文件把 `--tz <iana>` 列為 cron 排程的時區選項，並將排程管理交由 Gateway scheduler。[2]

程式層的日期判定與 scheduler 是兩套時鐘：`datetime.date.today()` 讀取執行主機的本地日期，而 cron 的 `--tz` 不會自動改變 Python 程序的時區。Python 文件指出 naive 日期時間不足以唯一定位瞬間；`zoneinfo.ZoneInfo` 可使用 IANA 時區資料表示具時區的日期時間。[3] [4] 因而在測試及執行紀錄中應同時保存觸發時間、時區、計算所得日期和週次。香港無夏令時間的事實不應被當作其他地區或其他部署環境的排程保證。

### 排程與寫入的責任界線 / Responsibility sequence

```mermaid
sequenceDiagram
    participant G as OpenClaw Gateway
    participant S as Sunday summary script
    participant U as Learner
    participant P as Progress file
    G->>S: Trigger Sunday event at 20:00 Asia/Hong_Kong
    S->>S: Read host-local date and compute week
    S-->>U: Send prompt with week and fields
    U->>G: Reply with weekly summary
    G->>S: Caller passes week number and reply text
    S->>P: Attempt row update at configured path
    P-->>S: Updated content or path/row failure
    S-->>G: Return success flag and message
    G->>P: Read back intended file and verify row
```

## 進度表寫入驗收

現有寫檔函式以週次及表格列格式尋找一列，接受原狀態 `⬜`、`🟡` 或 `✅`，再將該列狀態改為 `✅` 並寫入備註。找不到檔案或找不到相符列時會回傳失敗。程式未將 progress 表格改寫成結構化資料，也未保證只改一列；每次更新都必須檢查實際 diff。

驗收時依次確認：

- `PROGRESS_MD` 的實際值指向 `mae-bootcamp/other/24_Week_Weekend_Bootcamp/progress.md`，而不是其他 bootcamp 的同名檔。
- 呼叫回傳 `success=True`，訊息列出正確的 Week N。
- 目標檔只有該週狀態與備註按預期改變；其他週次、欄位、日期、課程代碼未改動。
- 課程、Simulator、Blocker、Feeling 值與原始回覆一致；空白欄位不被誤當成「已回答」。
- 重新讀取檔案後，Markdown 表格結構仍有效，狀態符號只有一個，並保留必要備份或版本控制差異。

## 安全測試例與已知限制

以下只測試純函式，不會寫入 progress 檔。依程式目前常數，2026-06-13 是 Week 1，2026-06-20 是 Week 2，2026-11-21 是 Week 24，2026-11-22 已超出 24 週。`get_phase` 以 7、13、19 週作為新階段起點。

```python
import datetime
from bootcamp_sunday_summary import get_current_week, get_phase

assert get_current_week(datetime.date(2026, 6, 12)) == (0, "not_started")
assert get_current_week(datetime.date(2026, 6, 13)) == (1, "active")
assert get_current_week(datetime.date(2026, 6, 20)) == (2, "active")
assert get_current_week(datetime.date(2026, 11, 21)) == (24, "active")
assert get_current_week(datetime.date(2026, 11, 22)) == (25, "completed")
assert get_phase(1) == (1, "Phase 1: Foundations")
assert get_phase(7) == (2, "Phase 2: Mechatronics & Control")
assert get_phase(13) == (3, "Phase 3: Robotics & Advanced")
assert get_phase(19) == (4, "Phase 4: Integration & FYP")
print("week and phase checks passed")
```

現有程式另有以下明確限制：`get_phase` 沒有拒絕 0 或 25 等界外輸入；`generate_summary_prompt` 對大於 24 的值回傳完成訊息；`main()` 和預設 `get_current_week()` 使用主機本地日期；解析器不檢查回覆標頭；感受分數未校驗；寫入路徑硬編碼；寫檔不是原子操作。遇到其中任何一項與當次操作相關時，採取人工覆核，不要以「Cron 已設定」推定整條流程正確。

### 故障定位 / Failure routing

```mermaid
flowchart LR
    A[No reminder] --> B{OpenClaw job exists and enabled?}
    B -->|No| C[Check CRON_SETUP and Gateway]
    B -->|Yes| D[Inspect schedule, timezone, and run history]
    E[Reply not recorded] --> F{Parser found any fields?}
    F -->|No| G[Ask learner to resend labeled fields]
    F -->|Yes| H{Target file and Week N row match?}
    H -->|No| I[Stop; correct deployment path or row manually]
    H -->|Yes| J[Read back file and inspect diff]
```

## 參考資料 / References

[1]: https://man7.org/linux/man-pages/man5/crontab.5.html "Linux crontab manual page"
[2]: https://docs.openclaw.ai/cli/cron "OpenClaw automations CLI reference"
[3]: https://docs.python.org/3/library/datetime.html "Python datetime documentation"
[4]: https://docs.python.org/3/library/zoneinfo.html "Python zoneinfo documentation"
