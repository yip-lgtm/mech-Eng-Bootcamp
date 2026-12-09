# 24-Week Bootcamp — Full Course Folder Structure

> **文件用途｜Purpose:** 這是 24 週週末自學營的課程地圖與 repo 導覽，不是單科講義，也不是 CUHK 官方課表。四階段、週次與自學順序是本 bootcamp 的編排；CUHK 課程名稱與代碼則以官方 MAEG 2024–25 課程清單為參照。[1] [2]
>
> **適用範圍｜Scope:** Mechanical & Automation Engineering foundations、mechanics、design/manufacturing、thermal/fluid sciences、control、robotics、integration/FYP。課程清單可能按學年調整；註冊及畢業要求須以 CUHK 當期 Student Handbook 為準。[1]

## Repo map

```text
24_Week_Weekend_Bootcamp/
├── phase1_foundations/                    # Weeks 1–6: engineering foundations
│   ├── README.md                           # Phase outcomes, prerequisites, checkpoints
│   ├── ENGG1110_Programming/
│   ├── ENGG1120_Linear_Algebra/
│   ├── ENGG1130_Multivariable_Calculus/
│   ├── MATH1510_Calculus/
│   ├── PHYS1110_Engineering_Physics/
│   ├── MAEG2020_Engineering_Mechanics/
│   ├── MAEG3010_Mechanics_of_Materials/
│   ├── MAEG2030_Thermodynamics/
│   ├── EEEN3030_Engineering_Materials/
│   ├── ELEG2202_Electric_Circuits/
│   ├── ENGG2720_Complex_Variables/
│   └── ENGG2740_Differential_Equations/
│
├── phase2_mechatronics_control/           # Weeks 7–12: components and control
│   ├── README.md
│   ├── MAEG3050_Intro_to_Control_Systems/
│   ├── MAEG3020_Manufacturing_Technology/
│   ├── MAEG3030_Fluid_Mechanics/
│   ├── MAEG3040_Mechanical_Design/
│   ├── MAEG4030_Heat_Transfer/
│   ├── MAEG4040_Mechatronic_Systems/
│   ├── MAEG1020_Computational_Design/
│   ├── MAEG2601_Tech_Society/
│   └── MAEG2602_Practicum/
│
├── phase3_robotics_advanced/              # Weeks 13–18: robotics and advanced methods
│   ├── README.md
│   ├── MAEG3060_Intro_to_Robotics/
│   ├── MAEG2050_Robot_Development_in_Practice/
│   ├── MAEG4050_Modern_Control_Systems/
│   ├── MAEG3080_Machine_Intelligence/
│   ├── MAEG5080_Smart_Materials/
│   ├── ENGG2020_Digital_Logic/
│   ├── ENGG5404_MEMS/
│   ├── ENGG5402_Advanced_Robotics/
│   ├── ENGG5403_Linear_System_Theory/
│   ├── BMEG3420_Medical_Robotics/
│   └── Soft_Robotics/
│
├── phase4_integration_fyp/                # Weeks 19–24: integration and capstone
│   ├── README.md
│   ├── MAEG4998_FYP_I/
│   ├── MAEG4999_FYP_II/
│   ├── MAEG4010_Computer_Integrated_Manufacturing/
│   ├── MAEG4020_FEA/
│   ├── MAEG5060_Computational_Intelligence/
│   ├── MAEG5070_Nonlinear_Control/
│   ├── MAEG5110_Quantum_Control/
│   ├── ENGG5405_Theory_of_Engineering_Design/
│   ├── MAEG5090_Topics_in_Robotics/
│   ├── EEEN_Energy_Electives/
│   └── SEEM_Business_Electives/
│
├── demos/                                 # Shared simulations and demo notes
├── skill/                                 # OpenClaw cron skills used by this repo
├── builds/                                # Physical builds, BOMs, test records
└── progress.md                            # Weekly completion and evidence log
```

**路徑名稱與官方課名的差別｜Folder labels vs. catalog titles:** 資料夾名稱沿用 repo 現有慣例，便於穩定連結；它們未必逐字等同課程目錄正式名稱。比如 MAEG3050 的官方課名是 *Introduction to Control Systems*，MAEG3060 是 *Introduction to Robotics*，MAEG4040 是 *Mechatronic Systems*。MAEG4050 是 *Modern Control Systems Analysis and Design*。ENGG5405 是 *Theory of Engineering Design*。[1] 個別資料夾 README 應在首頁列出正式課名、課程清單適用年度與本地資料夾別名。

## 24-week study map

此順序用先備知識銜接做安排；不代表 CUHK 官方授課學期、學分或先修要求。每週完成一個可檢視的產出，放入對應課程的 `exercises/`、`code/` 或 `builds/`，並在 `progress.md` 留下檔案連結。

| Week | Study focus | Repo destinations | Weekend evidence |
|---:|---|---|---|
| 1 | Python/C++ basics, version control, engineering units | `ENGG1110_Programming/` | 經測試的單位轉換與向量計算程式 |
| 2 | Calculus, vectors and linear algebra | `MATH1510_Calculus/`, `ENGG1120_Linear_Algebra/` | 微分、矩陣解線性方程的 notebook |
| 3 | Multivariable calculus and differential equations | `ENGG1130_Multivariable_Calculus/`, `ENGG2740_Differential_Equations/` | 一個二階系統的解析解與數值解比較 |
| 4 | Engineering physics and free-body diagrams | `PHYS1110_Engineering_Physics/`, `MAEG2020_Engineering_Mechanics/` | 靜力平衡題組，標出座標、力與單位 |
| 5 | Particle/rigid-body kinematics and dynamics | `MAEG2020_Engineering_Mechanics/` | 剛體運動分析與可重現解題 |
| 6 | Stress, strain, materials and failure modes | `MAEG3010_Mechanics_of_Materials/`, `EEEN3030_Engineering_Materials/` | 拉伸/彎曲計算與材料選擇備忘錄 |
| 7 | First and second laws, thermodynamic cycles | `MAEG2030_Thermodynamics/` | 控制體能量平衡與狀態圖 |
| 8 | Circuits, sensors and actuators | `ELEG2202_Electric_Circuits/`, `ENGG2020_Digital_Logic/` | 感測器讀值及電路計算測試 |
| 9 | Manufacturing processes and process selection | `MAEG3020_Manufacturing_Technology/` | 按材料、尺寸、公差及產量比較製程 |
| 10 | Mechanical design, loads and constraints | `MAEG3040_Mechanical_Design/`, `MAEG1020_Computational_Design/` | 一個有尺寸、載荷與製造約束的 CAD 設計 |
| 11 | Fluid statics, conservation laws and flow | `MAEG3030_Fluid_Mechanics/` | 壓降或管流模型，列明假設及單位 |
| 12 | Heat conduction, convection and radiation | `MAEG4030_Heat_Transfer/` | 熱阻網路及一個簡單數值驗算 |
| 13 | Feedback, transfer functions and stability | `MAEG3050_Intro_to_Control_Systems/` | 建立模型並以階躍響應量測超越量 |
| 14 | Sensors, actuators, embedded logic and integration | `MAEG4040_Mechatronic_Systems/`, `ENGG2020_Digital_Logic/` | 感測—控制—致動方塊圖與介面測試 |
| 15 | Robot frames, forward kinematics and workspace | `MAEG3060_Intro_to_Robotics/` | 2-link manipulator FK 程式與工作空間圖 |
| 16 | Inverse kinematics, Jacobian and trajectory | `MAEG3060_Intro_to_Robotics/` | 可行/不可行目標點測試和軌跡圖 |
| 17 | Robot prototyping and system testing | `MAEG2050_Robot_Development_in_Practice/`, `builds/` | 機構原型、BOM、風險清單與測試紀錄 |
| 18 | Modern control, state-space and estimation | `MAEG4050_Modern_Control_Systems/`, `ENGG5403_Linear_System_Theory/` | 狀態空間模型與閉迴路模擬 |
| 19 | FEA workflow, mesh and verification | `MAEG4020_FEA/` | 網格敏感度比較及手算基準解 |
| 20 | Design for manufacture and integrated production | `MAEG4010_Computer_Integrated_Manufacturing/` | 製造流程圖及追溯需求表 |
| 21 | Machine intelligence or nonlinear control elective | `MAEG3080_Machine_Intelligence/` or `MAEG5070_Nonlinear_Control/` | 選一條進階路徑並提交可重現實驗 |
| 22 | Robotics specialization / smart materials | `ENGG5402_Advanced_Robotics/`, `MAEG5080_Smart_Materials/`, `Soft_Robotics/` | 專題設計審查：需求、方案與取捨 |
| 23 | FYP scoping and proposal | `MAEG4998_FYP_I/` | 問題陳述、文獻矩陣、方法、里程碑 |
| 24 | Integration review and final demonstration | `MAEG4998_FYP_I/`, `MAEG4999_FYP_II/`, `builds/` | 可重現 demo、驗收結果、技術報告與口頭簡報 |

**先備關係｜Prerequisite logic:** 數學與程式支援建模和模擬；靜力學、動力學與材料支援機械設計；電路、控制與製造支援機電系統；機器人、控制及驗證方法匯入整合專題。MIT OCW 的工程動力學課程也將運動學、力—動量、功—能、Lagrange 方程、線性化與振動列為相連主題。[3] CUHK 的 MAE 課程概覽則涵蓋 mechanics/materials、thermodynamics、control、manufacturing、electronics，並列出 robotics、mechatronics 等進階領域。[2]

## Course folder contract

每個課程目錄使用相同的可維護骨架。`README.md` 是課程導覽和學習成果，不應只貼教科書摘要。若該目錄已是完整 Deep Study 課程指南，依 repo README 使用 5MM/3DG/10Q/5DD/10SL/5MR；本索引文件本身不套用單科講義格式。

```text
MAEGXXXX_Course_Name/
├── README.md          # Scope, outcomes, prerequisites, sources, study route
├── notes.md           # Derived notes with units and assumptions
├── exercises/         # Problems, solutions, rubrics and test data
└── code/              # Runnable Python / Arduino / simulation files
```

課程 README 最少說明：正式課名和官方目錄年份、學習目標、先備知識、關鍵方程及 SI 單位、練習或實作入口、引用來源、完成判準。若包含程式，記下 Python/套件版本與執行指令；結果要能由原始輸入重現。設計與實驗記錄須附上假設、儀器或模型設定、誤差/不確定度，以及安全注意事項。

## Learning outcomes and progress evidence

24 週結束時，學習者應能：

1. 用數學、科學和工程原理建立並求解機械工程問題，檢查維度與邊界條件。
2. 從需求出發提出設計，說明安全、製造、成本、環境或使用限制如何影響方案。
3. 建立至少一個力學、熱流、控制或機器人模型，並比較分析解、數值解或量測結果。
4. 製作可追溯的計算、程式、測試紀錄和技術說明，讓他人可重現結果。
5. 在小組專題中分工、溝通、規劃測試並按驗收條件完成交付。

這些成果與 ABET 工程教育 2025–26 學生成果的問題解決、設計、溝通、專業責任、團隊、實驗與持續學習能力相呼應；ABET 對課程的規定是成果與內容領域，而不是指定此處的週程或單一課程清單。[4]

`progress.md` 每週記錄日期、完成課程、交付物相對路徑、測試/驗收結果、阻礙與下一步。完成不以觀看影片或閱讀頁數判定，而以可檢查的解題、程式、設計或實驗證據判定。

## Recommended fill order

先補足能解鎖最多後續工作的核心課程，再擴展選修。CUHK 2024–25 清單中，MAEG2020、MAEG2030、MAEG3010、MAEG3020、MAEG3030、MAEG3040、MAEG3050 與 MAEG4030 列在 major required courses；MAEG3060、MAEG4040、MAEG4050 等則列於選修清單，不能把「bootcamp 優先次序」誤當成官方必修分類。[1]

1. `MAEG2020_Engineering_Mechanics/` — 靜力與動力學基礎。
2. `MAEG3010_Mechanics_of_Materials/` 和 `EEEN3030_Engineering_Materials/` — 強度、變形與材料選擇。
3. `MAEG2030_Thermodynamics/`、`MAEG3030_Fluid_Mechanics/`、`MAEG4030_Heat_Transfer/` — 熱流分析。
4. `MAEG3040_Mechanical_Design/`、`MAEG3020_Manufacturing_Technology/`、`MAEG1020_Computational_Design/` — 設計落地與製造。
5. `ELEG2202_Electric_Circuits/`、`MAEG3050_Intro_to_Control_Systems/`、`MAEG4040_Mechatronic_Systems/` — 機電控制整合。
6. `MAEG3060_Intro_to_Robotics/`、`MAEG4050_Modern_Control_Systems/` — 機器人與進階控制。
7. `MAEG4020_FEA/` 和 `MAEG4998_FYP_I/`、`MAEG4999_FYP_II/` — 驗證分析、研究及整合交付。
8. 按興趣選修 `Soft_Robotics/`、`ENGG5402_Advanced_Robotics/`、`MAEG5080_Smart_Materials/` 或專題需要的其他課程。`Soft_Robotics/` 是本 repo 的擴展主題路徑，不宣稱為該官方清單中的同名課程。

## Design choices and useful disagreements

不同方法的分歧會改變解題、驗證或取捨，不是互斥的信仰。每個課程資料夾應用具體例子比較其適用範圍。

- **Newton–Euler vs. Lagrange mechanics:** Newton–Euler 形式直接呈現力和反力，便於自由體圖與支承力分析；Lagrange 形式以能量及廣義座標處理多自由度約束較精簡。兩者描述同一物理系統，可用相同模型交叉驗證。[3]
- **解析模型 vs. numerical simulation:** 解析式能揭示尺度與參數關係；數值模型能處理幾何、邊界和非線性複雜度。數值精度不會自動證明模型正確，必須用守恆、極限情形、網格/時間步收斂或獨立基準解檢查。
- **性能最佳化 vs. 可製造/安全設計:** 輕量化或高頻寬可能與成本、耐久、維護、安全及製程能力衝突。設計記錄應寫出需求權重、限制、失效模式和取捨，而非只報單一最佳數字。[4]

## Questions that guide the map

1. 如何用單位與量級檢查找出錯誤的模型或計算？
2. 自由體圖中的力與力矩如何轉成平衡方程？
3. 何時能用剛體近似，何時必須考慮變形？
4. 能量法何時比逐項列力更有效？
5. 材料的強度、剛度、韌性與可製造性如何共同影響選擇？
6. 熱力學控制體的能量收支如何與流體質量/動量守恆相接？
7. 控制器在模型誤差、飽和與延遲下會如何改變穩定性和性能？
8. 機器人座標轉換、Jacobian 與奇異點如何限制可達運動？
9. 有限元素結果應用哪些獨立檢查建立可信度？
10. 專題如何將需求、風險、測試、數據與結論串成可重現的證據鏈？

## Five bootcamp-specific maps

### 1. Learning dependency map

```mermaid
flowchart LR
    M[Math and programming] --> F[Engineering foundations]
    F --> S[Mechanics and materials]
    S --> D[Mechanical design and manufacturing]
    F --> T[Thermal and fluid sciences]
    D --> E[Electronics and control]
    T --> E
    E --> R[Robotics and mechatronics]
    R --> C[Integrated project and FYP]
    D --> C
    T --> C
```

### 2. Four-phase weekend sequence

```mermaid
flowchart TD
    P1[Weeks 1-6<br/>Foundations] --> G1{Model and solve a baseline problem}
    G1 --> P2[Weeks 7-12<br/>Mechatronics and control]
    P2 --> G2{Test a designed subsystem}
    G2 --> P3[Weeks 13-18<br/>Robotics and advanced methods]
    P3 --> G3{Demonstrate an integrated prototype}
    G3 --> P4[Weeks 19-24<br/>Integration and FYP]
    P4 --> G4[Reproducible final evidence package]
```

### 3. Course folder information flow

```mermaid
flowchart LR
    A[Official course identity and scope] --> B[README outcomes and prerequisites]
    B --> C[notes: assumptions, derivations, units]
    B --> D[exercises: problem and rubric]
    C --> E[code: executable model]
    D --> F[solution and validation]
    E --> F
    F --> G[progress log: evidence and next step]
```

### 4. Model validation loop

```mermaid
flowchart TD
    A[Define engineering question] --> B[State assumptions and units]
    B --> C[Build analytical or numerical model]
    C --> D[Check dimensions and limiting cases]
    D --> E{Independent evidence agrees?}
    E -->|No| F[Inspect assumptions, inputs, discretization]
    F --> C
    E -->|Yes| G[Record uncertainty and domain of validity]
    G --> H[Use result in design decision]
```

### 5. Capstone delivery and review gates

```mermaid
flowchart LR
    R[Requirements and constraints] --> H[Hazards and risk review]
    H --> A[Concept and analysis]
    A --> P[Prototype or simulation]
    P --> V[Verification against acceptance tests]
    V --> D{All critical tests pass?}
    D -->|No| A
    D -->|Yes| X[Report, demo, data and reproducibility bundle]
```

## References

[1]: https://www4.mae.cuhk.edu.hk/wp-content/uploads/2024/07/MAEG_Course-List_20240724.pdf "CUHK MAEG Course List Applicable for Students Admitted in 2024–25"
[2]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK Mechanical and Automation Engineering Programme"
[3]: https://ocw.mit.edu/courses/2-003sc-engineering-dynamics-fall-2011/ "MIT OpenCourseWare 2.003SC Engineering Dynamics Fall 2011"
[4]: https://www.abet.org/accreditation/accreditation-criteria/criteria-for-accrediting-engineering-programs-2025-2026/ "ABET Criteria for Accrediting Engineering Programs 2025–2026"
