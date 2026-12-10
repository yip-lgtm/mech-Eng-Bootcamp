# HEARTBEAT.md — PolyU MSc IRE weekly study-plan job

本文件是每週學習計劃工作流程的操作索引，不是 MAE 課程講義，也不代表排程已在此 repo 或伺服器啟用。PolyU 的 MSc IRE 指 **Master of Science in Intelligent Robotics Engineering**；官方課程範圍包括 embodied AI、robot mechanisms、motion planning 和 soft robotics。[1]

## 目的與觸發方式

- **用途 / Purpose:** 每週六香港時間上午 9:00 產生或整理一份 MSc IRE 學習計劃。
- **手動入口 / Manual entry:** 原始備忘錄列出 `/IRE`。只有部署環境提供此命令時才使用；它不是標準 shell 命令。
- **自動化狀態 / Automation status:** 本檔只記錄預定排程。部署者須先確認執行主機、腳本路徑、命令入口、時區和輸出位置，再安裝 crontab。不可單憑此檔推定工作目前正在執行。

## 排程設定

標準 crontab 的欄位順序為「分鐘 小時 月日 月份 星期」。星期欄位可用 `0–7`，其中 `0` 和 `7` 代表星期日；因此 `6` 是星期六。[2]

```cron
CRON_TZ=Asia/Hong_Kong
0 9 * * 6 /app/data-intelligence-architect/polyu_ire_skill.py
```

這是原始備忘錄中的腳本路徑，尚未由本 repo 或官方 PolyU 頁面證實。啟用前須由部署者確認該檔存在、可執行、使用正確的 interpreter，且其輸出目的地已設定。若 cron 實作不支援 `CRON_TZ`，應在主機層設定時區，並以實際 cron 文件核實行為。[2]

安裝前的最小檢查：

1. 在目標主機檢查 `command -v crontab`、`date` 及腳本檔案權限。
2. 以該主機的 cron 實作驗證排程；`crontab -T` 僅適用於支援此選項的版本。[2]
3. 先手動執行腳本，確認成功產生預期的週計劃，再安裝排程。
4. 將標準輸出與錯誤導向已確認可寫入的日誌位置，並確認失敗通知或監察方式。
5. 安裝後檢查 crontab 和下一次執行紀錄；修改此文件本身不會部署或觸發工作。

## 每週輸出檢查

每次產生的計劃應標明週次或日期，包含具體的學習目標、閱讀或練習項目，以及可檢查的完成成果。內容須對應 MSc IRE 的實際主題；例如機械人機構、運動規劃或具身智能。不要把這份 PolyU MSc 計劃誤寫成 repo 中 CUHK BEng MAE 的課程安排。[1]

值班檢查者應確認輸出有更新、日期與時區正確、內容非空，並檢視執行日誌中的錯誤。若工作失敗，先用手動入口 `/IRE`（僅限該環境已提供時）重試，再記錄故障與處置結果。

## 工作流程

```mermaid
flowchart TD
    A[星期六 09:00 Asia Hong Kong] --> B{部署端排程已設定?}
    B -->|否| C[不會自動執行；由管理者核實部署]
    B -->|是| D[執行學習計劃腳本]
    D --> E{腳本成功且輸出有效?}
    E -->|是| F[核對日期 主題與完成成果]
    E -->|否| G[檢查日誌與執行權限]
    G --> H[必要時使用已部署的 IRE 手動入口]
    H --> F
```

## 來源

[1]: https://www.polyu.edu.hk/me/study/taught-postgraduate-programmes/msc-in-intelligent-robotics-engineering/ "PolyU MSc in Intelligent Robotics Engineering"
[2]: https://man7.org/linux/man-pages/man5/crontab.5.html "Linux crontab manual page"
