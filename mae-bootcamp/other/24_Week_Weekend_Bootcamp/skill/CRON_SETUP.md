# Cron Jobs Setup — 24-Week Weekend Bootcamp

## Purpose and operating boundary / 用途與操作界線

This guide configures OpenClaw reminders for the 24-week weekend bootcamp. It covers the Saturday weekly prompt, Sunday reflection prompt, optional weekday review, and manual progress logging. It is an operations guide, not a course note. / 本指南說明如何為 24 週週末訓練營設定 OpenClaw 提醒，包括星期六週計劃、星期日回顧、可選的平日複習，以及手動記錄進度。這是操作指南，不是課程講義。

The configured bootcamp start date in the existing helper scripts is **Saturday 2026-06-13**. Week 24 starts on **Saturday 2026-11-21** and ends on **Sunday 2026-11-22**. The cycle has passed. Do not treat the commands below as a fresh run plan: recurring jobs would continue firing, while the helper scripts would report the bootcamp as completed. To run a new cohort, update and test its dates and event handling first. / 現有輔助腳本設定的訓練營開始日是 **2026-06-13（星期六）**。第 24 週由 **2026-11-21（星期六）**開始，並於 **2026-11-22（星期日）**結束。這一期已結束。不要把以下命令當作新一期的直接啟動計劃：週期工作會持續觸發，而輔助腳本會回報訓練營已完成。新一期開始前，先更新並測試日期及事件處理方式。

OpenClaw cron stores a schedule and a payload. A `--system-event` payload wakes the owning agent's main session; it does **not** invoke a Python file by itself. The agent must already have instructions for handling `bootcamp_weekly`, `bootcamp_sunday_summary`, and `bootcamp_daily`, or the job will only raise an event. [1] [2] / OpenClaw cron 儲存排程及 payload。`--system-event` 會喚醒所屬 agent 的主 session，**不會**自行執行 Python 檔案。Agent 必須已有處理 `bootcamp_weekly`、`bootcamp_sunday_summary` 及 `bootcamp_daily` 的指示，否則工作只會送出事件。[1] [2]

## Schedule and week boundaries / 排程與週次邊界

All times below use the IANA timezone `Asia/Hong_Kong` (UTC+08:00). The five-field cron expressions mean 09:00 every Saturday, 20:00 every Sunday, and 20:00 Monday through Friday. OpenClaw evaluates `--tz` cron schedules in the named timezone. [1] / 以下時間均使用 IANA 時區 `Asia/Hong_Kong`（UTC+08:00）。五欄 cron 表達式分別代表每星期六 09:00、星期日 20:00，以及星期一至五 20:00。OpenClaw 會按 `--tz` 指定時區計算排程。[1]

| Job / 工作 | Cron | Local time / 本地時間 | Event / 事件 | Status / 狀態 |
|---|---|---|---|---|
| `24Week_Bootcamp_Weekly` | `0 9 * * 6` | Saturday 09:00 | `bootcamp_weekly` | Core / 基本 |
| `Bootcamp_Sunday_Summary` | `0 20 * * 0` | Sunday 20:00 | `bootcamp_sunday_summary` | Core / 基本 |
| `Bootcamp_Daily_Review` | `0 20 * * 1-5` | Mon–Fri 20:00 | `bootcamp_daily` | Optional / 可選 |

For the 2026-06-13 start date, phase-start weeks are 1, 7, 13, and 19. Their Saturdays are 2026-06-13, 2026-07-25, 2026-09-05, and 2026-10-17. This matches the phase boundaries in `skill/bootcamp_weekly.py` and the bootcamp map's six-week phase structure. The 24th Saturday is 2026-11-21; the original note of 2026-11-28 was one week late. / 以 2026-06-13 為開始日，第 1、7、13、19 週是階段起始週；對應星期六為 2026-06-13、2026-07-25、2026-09-05、2026-10-17。這與 `skill/bootcamp_weekly.py` 的階段邊界及訓練營地圖每階段六週的安排一致。第 24 個星期六是 2026-11-21；舊文件所寫的 2026-11-28 晚了一週。

```mermaid
flowchart LR
  Sat[Saturday 09:00 HKT<br/>bootcamp_weekly] --> Main[Owning agent main session]
  Sun[Sunday 20:00 HKT<br/>bootcamp_sunday_summary] --> Main
  Weekday[Mon-Fri 20:00 HKT<br/>bootcamp_daily optional] --> Main
  Main --> Handler{Matching event handler configured?}
  Handler -->|Yes| Skill[Run or compose the intended reminder]
  Handler -->|No| EventOnly[Event arrives; no Python is run]
```

## Check prerequisites / 檢查先決條件

Run these commands in the environment that hosts the OpenClaw Gateway. The CLI requires a running Gateway and the caller needs `operator.admin` authority for schedule changes. [2] / 請在運行 OpenClaw Gateway 的環境執行以下命令。CLI 需要 Gateway 正在運行；修改排程需要 `operator.admin` 權限。[2]

```bash
openclaw --version
openclaw cron --help
openclaw cron list --all
```

The current repository stores the scripts in `mae-bootcamp/other/24_Week_Weekend_Bootcamp/skill/`. The helper files are `bootcamp_weekly.py`, `bootcamp_sunday_summary.py`, and `bootcamp_log.py`. Their event names are not registered by cron itself. Verify how the owning agent maps each event to an action before creating jobs. / 本 repo 將腳本放在 `mae-bootcamp/other/24_Week_Weekend_Bootcamp/skill/`，包括 `bootcamp_weekly.py`、`bootcamp_sunday_summary.py` 及 `bootcamp_log.py`。Cron 本身不會替這些事件名稱註冊處理器。建立工作前，先確認所屬 agent 如何把各事件對應到動作。

The two Python progress helpers currently hard-code `/app/data-intelligence-architect/ire-bootcamp/24_Week_Weekend_Bootcamp/` for progress data. That is not this repository's location. The matching files in this repo are `mae-bootcamp/other/24_Week_Weekend_Bootcamp/progress.md` and `progress_log.txt`. Do not claim that a helper updated this repo unless its configured paths have been reconciled and a write test has passed. This guide does not change those scripts. / 兩個 Python 進度輔助程式目前把資料路徑寫死為 `/app/data-intelligence-architect/ire-bootcamp/24_Week_Weekend_Bootcamp/`，與本 repo 不同。本 repo 對應檔案是 `mae-bootcamp/other/24_Week_Weekend_Bootcamp/progress.md` 和 `progress_log.txt`。除非路徑已調整且寫入測試通過，否則不要宣稱輔助程式已更新本 repo。本指南不修改那些腳本。

## Add the three recurring jobs / 建立三項週期工作

The following commands reproduce the configured schedule. They create recurring jobs; they do not set an end date. Because the 2026 cycle is over, use them only after adapting the bootcamp date logic and confirming the event handler for the intended cohort. `openclaw cron` remains an alias for `openclaw automations`. [1] [2] / 以下命令重現已設定的排程。它們會建立沒有結束日期的週期工作。由於 2026 期已結束，只有在更新新一期的日期邏輯並確認事件處理器後才可使用。`openclaw cron` 仍是 `openclaw automations` 的別名。[1] [2]

```bash
openclaw cron add "0 9 * * 6" \
  --name "24Week_Bootcamp_Weekly" \
  --tz "Asia/Hong_Kong" \
  --system-event "bootcamp_weekly"

openclaw cron add "0 20 * * 0" \
  --name "Bootcamp_Sunday_Summary" \
  --tz "Asia/Hong_Kong" \
  --system-event "bootcamp_sunday_summary"

# Optional weekday review / 可選平日複習
openclaw cron add "0 20 * * 1-5" \
  --name "Bootcamp_Daily_Review" \
  --tz "Asia/Hong_Kong" \
  --system-event "bootcamp_daily"
```

OpenClaw's official quick start uses a positional schedule followed by payload options. `--tz` applies to cron schedules. The older `--wake now` option is not needed for these recurring jobs; the current documented interface treats system-event jobs as main-session events. Check the installed CLI's `--help` if its version differs from the online documentation. [1] [2] / OpenClaw 官方快速入門使用位置參數排程，後接 payload 選項；`--tz` 適用於 cron 排程。這些週期工作不需要舊命令中的 `--wake now`；現行文件把 system-event 工作定義為主 session 事件。若安裝版本與線上文件不同，請以該版本的 `--help` 為準。[1] [2]

Do not rerun `add` blindly: it can create duplicate schedules. Inspect existing jobs first. After adding, list jobs and verify the displayed name, enabled state, timezone, and next-run time. / 不要未檢查就重複執行 `add`，否則可能建立重複排程。先查看現有工作；建立後再次列出，核對名稱、啟用狀態、時區及下次執行時間。

```bash
openclaw cron list --all
```

## Test, inspect, and stop / 測試、檢查與停止

A manual run is useful for checking that a configured handler responds. It bypasses the schedule, so perform it only when an immediate event is safe. Use the job ID shown by `list`; the CLI accepts IDs for run and history commands. [3] / 手動執行可用來檢查已設定的處理器是否有回應。它會跳過排程，因此只有在立即送出事件安全時才執行。使用 `list` 顯示的工作 ID；CLI 的執行及歷史命令均使用 ID。[3]

```bash
openclaw cron run <job-id> --wait --wait-timeout 2m
openclaw cron runs <job-id> --limit 10
```

A queued or successful event is not proof that a Python script wrote to `progress.md`. Check the visible reminder, the run result, and the target file separately. If testing the progress helper, use a disposable copy or a deliberate test row and confirm the exact output path before allowing writes. / 事件已排入佇列或成功，不代表 Python 腳本已寫入 `progress.md`。請分別檢查提醒內容、執行結果及目標檔案。測試進度輔助程式時，使用暫存副本或明確的測試資料列，並在允許寫入前確認實際輸出路徑。

Pause a recurring job without deleting it, or remove it when it is no longer needed: [3] / 暫停週期工作但保留設定，或在不再需要時刪除：[3]

```bash
openclaw cron disable <job-id>
openclaw cron enable <job-id>
openclaw cron remove <job-id>
```

Since this cohort ended on 2026-11-22, disable or remove any jobs still running for that cohort. If the original scripts continue to calculate weeks from 2026-06-13, simply re-enabling them will not create a new cohort; the scripts and progress storage need a separately reviewed update. / 這一期於 2026-11-22 結束；若仍有該期工作的排程，請停用或刪除。若原腳本仍以 2026-06-13 計算週次，重新啟用不會建立新一期；腳本及進度儲存路徑須另行檢視與更新。

```mermaid
sequenceDiagram
  participant Op as Operator
  participant CLI as OpenClaw CLI
  participant GW as Gateway scheduler
  participant Agent as Owning agent
  participant File as Bootcamp progress file
  Op->>CLI: add cron schedule and system event
  CLI->>GW: persist recurring job
  GW-->>CLI: job ID and next run
  GW->>Agent: deliver event at scheduled time
  Agent->>Agent: resolve configured event handler
  Agent->>File: write only if handler and path are valid
  Op->>CLI: inspect job and run history
```

## Manual progress logging / 手動記錄進度

The repository copy of `bootcamp_log.py` documents quick and detailed modes. The examples below describe its interface, but the current hard-coded paths point outside this repo. Do not run a write-producing example until the path issue is resolved in the intended runtime. `--show` also reads from that configured external path. / Repo 中的 `bootcamp_log.py` 說明了快速及詳細模式。以下例子展示其介面，但目前硬編碼路徑指向本 repo 以外。未在預定執行環境解決路徑問題前，不要執行會寫入的例子。`--show` 同樣會從該外部路徑讀取。

```bash
# Quick note; logs to the helper's configured progress_log.txt
python3 mae-bootcamp/other/24_Week_Weekend_Bootcamp/skill/bootcamp_log.py \
  "Week 3: MAEG3050 PID tuning; record the test result"

# Detailed fields supported by the script
python3 mae-bootcamp/other/24_Week_Weekend_Bootcamp/skill/bootcamp_log.py \
  --week 3 \
  --courses MAEG3050,MAEG2020 \
  --sim "PID tuning" \
  --blocker "model response is oscillatory" \
  --feeling 8 \
  --status "🟡"

# Display recent entries from the configured log
python3 mae-bootcamp/other/24_Week_Weekend_Bootcamp/skill/bootcamp_log.py --show
```

`--feeling` is recorded as text in a `/10` field; the script does not validate a 1–10 range. `--status` is inserted into the progress row. The script does not accept a documented `--quick` option even though its usage text mentions one. Use the positional quick-note form above, or verify the installed script before using any other option. / `--feeling` 會以 `/10` 文字格式記錄；腳本不會驗證數值是否在 1–10 之間。`--status` 會寫進進度表列。雖然 usage 說明提到 `--quick`，腳本實際上沒有處理這個選項。請使用上述純文字快速記錄格式，或先檢查實際安裝的腳本再用其他參數。

## Troubleshooting / 故障排除

- **No job appears:** run `openclaw cron list --all`; confirm that the CLI connects to the intended running Gateway and that the creating account has admin authority. / **列表沒有工作：** 執行 `openclaw cron list --all`；確認 CLI 連到預期的 Gateway，且建立者有管理權限。
- **Job runs but no message appears:** inspect `openclaw cron runs <job-id> --limit 10`, then check the owning agent's main-session event handling and its delivery configuration. A `system-event` does not itself choose or execute a Python script. [2] [3] / **工作已執行但沒有提醒：** 檢查 `openclaw cron runs <job-id> --limit 10`，再檢查所屬 agent 的主 session 事件處理及訊息傳送設定。`system-event` 本身不會選擇或執行 Python 腳本。[2] [3]
- **Wrong run time:** confirm the job has `Asia/Hong_Kong` as its cron timezone. Cron without `--tz` uses the Gateway host timezone. [1] / **執行時間錯誤：** 確認 cron 時區是 `Asia/Hong_Kong`。未指定 `--tz` 時會使用 Gateway 主機時區。[1]
- **Progress does not change:** verify the actual helper path, row format, week number, and write permissions. The current helper's absolute path targets a different repository. / **進度沒有更新：** 檢查輔助程式實際路徑、資料列格式、週次及寫入權限。目前輔助程式的絕對路徑指向另一個 repo。
- **Old cohort keeps sending completion reminders:** disable or remove its recurring jobs. The weekly helper reports completion after week 24 but does not disable the cron schedule. / **舊一期持續傳送完成提醒：** 停用或刪除其週期工作。每週輔助程式在第 24 週後會回報完成，但不會停用 cron 排程。

## References

[1]: https://docs.openclaw.ai/automation/cron-jobs/schedules "OpenClaw Automation schedules"
[2]: https://docs.openclaw.ai/automation/cron-jobs/payloads "OpenClaw Automation payloads"
[3]: https://docs.openclaw.ai/automation/cron-jobs/managing-jobs "OpenClaw Manage automations"
