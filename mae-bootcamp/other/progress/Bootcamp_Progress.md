# PolyU MSc IRE Bootcamp Progress

本頁是 MSc Intelligent Robotics Engineering（IRE）自學 bootcamp 的進度索引，不是 PolyU 官方修課紀錄。現存紀錄截至 2026-06-07：已記錄第 1、2 週完成；之後進度尚未在本檔更新。PolyU 官方課程頁列出六門核心科目，包括 Embodied Robot Intelligence、Principles of Robotic Mechanisms、Robot Motion Planning、Soft Robotics、Advanced Control Technology 和 Advanced Product Mechatronics。[1]

## 進度紀錄 | Progress log

| Bootcamp 週次 | 記錄日期 | 主題 | 狀態 | 已記錄成果 |
|---|---|---|---|---|
| 1 | 2026-05-15 | Embodied Robot Intelligence | 完成 | Gary 倉庫機械人示範；感知—行動迴路概念 |
| 2 | 2026-06-07 | Principles of Robotic Mechanisms；Advanced Product Mechatronics | 完成 | 3R 機械臂、agent loop、感測器融合、致動器選擇 |
| 3 | 日期未記錄 | Soft Robotics | 待開始（依舊紀錄的下一目標） | 未有完成紀錄 |

## 計數與下一步 | Count and next action

- **已記錄完成：** 2 週。
- **原進度紀錄所用規劃分母：** 12 週；據此計算為 2/12 = 16.7%。這是 bootcamp 內部進度算法，不是 PolyU 學位要求。[1]
- **依原分母尚餘：** 10 週。這個數字只反映上次記錄，並非本日確認的實際進度。
- **下一個記錄目標：** 第 3 週 Soft Robotics。完成後補上日期、成果連結與狀態。
- **待延續的 demo 工作：** LLM-based thinking、force sensor、path planning；這些是原紀錄中的建置方向，尚未列為已完成成果。

PolyU 的官方 MSc 路徑另有 coursework 與 dissertation 要求；本頁的週次、12 週分母和 demo 任務只管理自學 bootcamp，不代替官方學位進度。[1]

## 檔案導覽 | Repository map

倉庫 README 將自學課程、示範、每週計劃和科目筆記分開管理。[2]

- [`mae-bootcamp/other/subjects/`](../subjects/) — 主題筆記。
- [`mae-bootcamp/other/demos/`](../demos/) — 機械人示範與截圖。
- [`mae-bootcamp/other/week-plans/`](../week-plans/) — 每週計劃。
- [`mae-bootcamp/other/memory/`](../memory/) — 日誌與工作記錄。
- `mae-bootcamp/other/progress/` — 本進度索引。
- [倉庫 README](../../../README.md) — 自學課程及目錄導覽。

## 重要連結 | Project links

- [PolyU MSc Intelligent Robotics Engineering 官方課程頁](https://www.polyu.edu.hk/me/study/taught-postgraduate-programmes/msc-in-intelligent-robotics-engineering/)
- [課程示範網站](https://yip-lgtm.github.io/Master-of-Science-in-Intelligent-Robotics-Engineering/demos/index.html)
- [IRE 專案 GitHub](https://github.com/yip-lgtm/Master-of-Science-in-Intelligent-Robotics-Engineering)

## 進度更新流程 | Update procedure

1. 只在有日期或可連結成果的證據時，把週次改為完成。
2. 將新成果放到相應的 `subjects/`、`demos/` 或 `week-plans/` 目錄，再由本頁連結；避免把完整技術筆記複製到進度索引。
3. 更新完成週數與分母時，說明分母的來源。不要把自學週數寫成官方學位學分或修課狀態。
4. 保留舊週次紀錄；若改動過往資料，加入日期與更正理由。

## 五個進度視圖 | Progress views

### 1. Bootcamp 概念路徑

```mermaid
flowchart LR
    A[Embodied intelligence] --> B[Robot mechanisms]
    B --> C[Product mechatronics]
    C --> D[Soft robotics]
    D --> E[Motion planning and control]
    E --> F[Integrated robot demo]
```

### 2. 目前狀態

```mermaid
stateDiagram-v2
    [*] --> Week1
    Week1 --> Week2: recorded complete
    Week2 --> Week3: next target
    Week3 --> Week3Complete: evidence added
    Week3Complete --> NextWeek: update tracker
```

### 3. 每週成果回圈

```mermaid
flowchart TD
    A[Choose weekly subject] --> B[Read and plan]
    B --> C[Build or solve]
    C --> D{Evidence saved?}
    D -->|Yes| E[Link result and date]
    D -->|No| C
    E --> F[Update progress count]
```

### 4. 成果存放位置

```mermaid
flowchart LR
    A[Weekly work] --> B[Subject notes]
    A --> C[Demo and snapshots]
    A --> D[Week plan]
    B --> E[Progress index]
    C --> E
    D --> E
```

### 5. 自學進度與官方課程的界線

```mermaid
flowchart TD
    A[Bootcamp tracker] --> B[Weeks and project evidence]
    C[PolyU programme requirements] --> D[Official subjects and graduation route]
    B -. does not certify .-> D
```

## References

[1]: https://www.polyu.edu.hk/me/study/taught-postgraduate-programmes/msc-in-intelligent-robotics-engineering/ "PolyU MSc in Intelligent Robotics Engineering"
[2]: ../../../README.md "Mech Eng Bootcamp repository README"
