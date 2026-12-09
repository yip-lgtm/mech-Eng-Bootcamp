# CUHK BEng Mechanical & Automation Engineering — mae-bootcamp

> **課程導航與自學地圖｜Curriculum directory and self-study map**
> 本頁是 `mae-bootcamp` 的入口索引，不是單一課程講義。課程代碼、目錄與年度要求請以課程總索引及 CUHK 當屆 Student Handbook 為準。

## 從這裡開始｜Start here

- [四年自學路徑｜Study plan](STUDY_PLAN.md)：按年度安排先修知識與自學節奏。
- [課程總索引｜Course index](courses/COURSE_INDEX.md)：查找個別課程、課程代碼與文件。
- [Faculty Package](courses/faculty-package/)：ENGG1110、ENGG1120、ENGG1130、MATH1510、PHYS1110 等基礎課程。
- [Foundation](courses/foundation/)：MAE 專業的數學、物理、計算設計等先修基礎。
- [Major Required](courses/major-required/)：核心必修，包括工程力學、熱力學、材料力學、流體、設計、製造、控制及熱傳等主題。
- [Major Electives](courses/electives/)：依興趣探索設計與製造、機電、機械人與自動化等方向；個別選課規則依入學年度而異。
- [Research / FYP](courses/research/)：專題研究與最終設計項目相關資源。

本 repo 的課程數目會隨索引與課程文件整理而變動，因此本入口不固定宣稱總課數。官方課程安排也會因入學年度更新；自學者可用本 repo 建立知識路徑，正式修課要求則應查閱 [MAE 官方本科課程頁](https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/)及該屆學生手冊。[1]

## 學科如何連成工程能力｜How the subjects connect

MAE 把工程系統與物理世界的互動，和系統自行感測、決策及操作的能力放在同一個學科脈絡。CUHK 的課程介紹將基礎知識列為剛體力學、流體力學、熱力學，以及質量與能量守恆；機電、機械人與控制則支援系統自動運作。[1] [2]

對自學而言，可把核心內容讀成一條可反覆迭代的工程鏈：先用數學及物理描述系統，再用力學、熱流與材料建立模型，接著設計機構與製程，最後以感測、控制和測試確認系統表現。這是本 repo 的學習組織方式，不是 CUHK 的官方課程先修表。

```mermaid
flowchart LR
    A[數學、物理與程式<br/>Math, physics, coding] --> B[模型與守恆定律<br/>Models and conservation]
    B --> C[機械設計、材料與製造<br/>Design, materials, manufacturing]
    C --> D[感測、機電與控制<br/>Sensing, mechatronics, control]
    D --> E[原型、測試與專題<br/>Prototype, test, project]
    E -->|量測誤差與修正模型| B
```

## 依知識成熟度選路徑｜Choose a route by readiness

以下路徑是建議的自學順序；它不取代校方按入學年度公布的修讀次序。官方課程清單指出課程名稱與要求需配合學生手冊查閱，且清單適用於特定入學年度。[3]

```mermaid
flowchart TD
    S[開始：數學、物理、程式基礎<br/>Start: math, physics, coding] --> M[建立力學與熱力學模型<br/>Build mechanics and thermodynamics models]
    M --> G{想深化哪個工程問題？<br/>Which problem to pursue?}
    G -->|如何設計與製造零件？| DM[設計與製造<br/>Design and manufacturing]
    G -->|如何讓機構感測並動作？| ME[機電與控制<br/>Mechatronics and control]
    G -->|如何讓機械人自主完成任務？| RA[機械人與自動化<br/>Robotics and automation]
    DM --> P[整合選修與專題<br/>Integrate electives and project]
    ME --> P
    RA --> P
    P --> T[建模、實作、量測、修訂<br/>Model, build, measure, revise]
```

| 階段｜Stage | 建議先掌握｜Readiness check | 入口資料｜Repo entry |
|---|---|---|
| 基礎｜Foundations | 代數、微積分、向量、基本程式與力學記帳；能檢查單位與符號。 | [Faculty Package](courses/faculty-package/) · [Foundation](courses/foundation/) |
| 核心模型｜Core models | 能以自由體圖、能量平衡或質量守恆表達工程問題，並說明假設。 | [Major Required](courses/major-required/) |
| 專業深化｜Specialisation | 選擇設計製造、機電控制或機械人自動化方向，將模型用於具體裝置。 | [Major Electives](courses/electives/) |
| 綜合應用｜Integration | 以專題界定需求、建立模型、完成實作、驗證結果並清楚報告。 | [Research / FYP](courses/research/) |

## 交叉領域的設計抉擇｜A cross-domain design decision

以移動機械人為例，較大的輪徑可越過較高障礙，卻會提高同一扭矩下所需的接地牽引力；增加減速比可提高輪端扭矩，卻降低輪速。此抉擇同時連結機構設計、動力學、馬達選型與控制，不宜只用單一課程的指標決定。

**數值例｜Numerical check.** 假設機械人質量為 `12 kg`，單一驅動輪半徑為 `0.06 m`，目標加速度為 `0.5 m/s²`，忽略滾阻、坡度、輪慣性及傳動損失。平地所需合力為 `F = ma = 12 × 0.5 = 6 N`。若兩個驅動輪平均分擔，單輪所需輪端扭矩為 `τ = (F/2)r = 3 × 0.06 = 0.18 N·m`。這是理想下限；實際設計須加入阻力、坡度、加速轉動慣量和安全裕度。

```mermaid
flowchart LR
    R[需求：加速度、坡度、續航<br/>Acceleration, slope, runtime] --> F[估算牽引力<br/>Estimate traction]
    F --> T[輪端扭矩與輪速<br/>Wheel torque and speed]
    T --> M[馬達與減速器<br/>Motor and gearbox]
    M --> C[控制器與感測器<br/>Controller and sensors]
    C --> V[實測：速度、電流、溫升<br/>Measure speed, current, temperature]
    V -->|更新負載與效率假設| R
```

## 可執行的初步計算｜Runnable first-pass calculation

以下 Python 3 範例重現上面的理想估算。它會檢查輸入，並以 SI 單位輸出合力與每個驅動輪的輪端扭矩。這段程式不是馬達選型工具，因為它不含阻力、坡度、轉動慣量或傳動效率。

```python
from math import isfinite

mass_kg = 12.0
acceleration_m_s2 = 0.5
wheel_radius_m = 0.06
driven_wheels = 2

values = (mass_kg, acceleration_m_s2, wheel_radius_m)
if not all(isfinite(value) for value in values):
    raise ValueError("Inputs must be finite numbers")
if mass_kg <= 0 or wheel_radius_m <= 0 or driven_wheels <= 0:
    raise ValueError("Mass, wheel radius, and driven wheel count must be positive")

traction_n = mass_kg * acceleration_m_s2
wheel_torque_nm = (traction_n / driven_wheels) * wheel_radius_m

print(f"Total traction force: {traction_n:.2f} N")
print(f"Torque per driven wheel: {wheel_torque_nm:.3f} N·m")
```

預期輸出｜Expected output:

```text
Total traction force: 6.00 N
Torque per driven wheel: 0.180 N·m
```

## 自學成果檢核｜Self-study checkpoints

- **模型｜Model:** 能畫出自由體圖，列出質量、力、力矩與邊界條件，並說明哪些效應被忽略。
- **計算｜Calculation:** 能用一致單位推導結果，並以量綱或極端情況檢查答案是否合理。
- **工程取捨｜Trade-off:** 能比較至少兩種方案，說明性能、製造、能源或安全要求如何改變選擇。
- **實驗｜Test:** 能記錄測量值及不確定因素，區分模型預測與實際觀測。
- **溝通｜Communication:** 能以圖、方程、程式及清楚的中英文術語解釋設計決定。

## 資料來源｜References

[1]: https://www4.mae.cuhk.edu.hk/mechanical-and-automation-engineering/ "CUHK MAE Mechanical and Automation Engineering"
[2]: https://www.jupas.edu.hk/en/programme/cuhk/JS4408/ "JUPAS CUHK Mechanical and Automation Engineering JS4408"
[3]: https://www4.mae.cuhk.edu.hk/wp-content/uploads/2023/06/MAEG_Course-List_20230315.pdf "CUHK MAEG Course List for 2023–24 Entry"
